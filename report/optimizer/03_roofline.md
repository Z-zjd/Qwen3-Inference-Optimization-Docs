# 性能建模：带宽测量与 Roofline 分析

## 1. 对象与输入

对象为实验三的 **Qwen3-1.7B Q4_K_M**（本地转换权重，文件 1,282,445,408 字节 = 1223.0 MiB），比较 `pp256` 与 `tg64` 两个阶段。模型配置取自 Qwen 官方 `Qwen/Qwen3-1.7B` 的 `config.json` 固定版本 `70d244c`：`L=28`、`d=2048`、`f=6144`、`H=16`、`H_kv=8`、`D=128`、`V=151936`、`tie_word_embeddings=true`（Apache-2.0）。观测吞吐来自只读 `data/backends-20261220-200541/runs.csv` 的三轮均值（CPU 322.747 / 36.247、Vulkan 665.444 / 55.385、CUDA 2532.714 / 61.103 token/s）；权重字节数取自 `data/quant-20261220-194812/manifest.json`。

完整参数表见 [`analysis/optimizer/roofline/model_inputs.csv`](../../analysis/optimizer/roofline/model_inputs.csv)，峰值与状态见 [`peak_inputs.csv`](../../analysis/optimizer/roofline/peak_inputs.csv)，阶段模型见 [`phase_model.csv`](../../analysis/optimizer/roofline/phase_model.csv)，结果见 [`roofline_results.csv`](../../analysis/optimizer/roofline/roofline_results.csv)。

## 2. 运算量与访存量估算假设

**运算量（FLOPs）**：

* 每层线性投影参数：`q,o` 各 `d×d`，`k,v` 各 `d×d_kv`，MLP 三个矩阵各 `d×f`，即 `2d² + 2d·d_kv + 3df = 50,331,648`；`lm_head` 与嵌入共享权重，参数 `d·V = 311,164,928`。每 token 有效线性参数 `1,720,451,072`，按乘加 2 FLOPs 计 `3,440,902,144 FLOPs/token`。
* 注意力按每层 `QK^T + AV = 4·S²·d` 计。pp256 的 `S=256`，完整上界 `15.03 GFLOP`（未按因果掩码折半）；tg64 第 k 步上下文长度为 k（k=0..63），累计 `0.462 GFLOP`。
* pp256 总运算量 `895.90 GFLOP`（假设 lm_head 对 256 个 token 都计算；若只算最后 token 则约少 17.8%，不改变受限区域判断）；tg64 总运算量 `220.68 GFLOP`。LayerNorm、RoPE、softmax、解量化、采样等未计。

**访存量（Bytes）**：

* **权重读取与批量复用**：pp256 的 256 个 token 共享一次权重读取，权重字节 `1.282 GB`（每 token 仅 `5.01 MB`）；tg64 逐 token 生成，每步重读全部有效权重，64 步共 `82.08 GB`。这是两阶段算术强度差异的主因。
* **KV cache**：按 F16，每 token 每层 `K+V = 2×1024×2 = 4,096 B`，28 层共 `114,688 B/token`。pp256 计入 KV 写入 `29.36 MB` 与按因果长度累计的注意力 KV 读取 `3.77 GB`（朴素逐查询读取上界，分块/Flash Attention 复用会降低实际 DRAM 流量）；tg64 计入 64 步写入 `7.34 MB` 与上下文累计读取 `231.21 MB`，相对权重流量很小。
* **激活**：层间隐状态读写按 `2·S·d·2 B × L` 粗估（pp256 `58.7 MB`、tg64 `14.7 MB`），忽略 FFN 中间激活、算子融合缓存与解量化中间量。

合计：pp256 约 `5.143 GB`，算术强度 `I = FLOPs/Bytes = 174.19 FLOP/B`；tg64 约 `82.330 GB`，`I = 2.68 FLOP/B`。

## 3. 同机带宽测量

2026-12-21 22:26（UTC+8），Windows 11 26200，Python 3.12.4，AMD Ryzen 7 7745HX，2 × 8 GiB，系统报告内存配置速率 4800 MT/s，未单独验证通道模式。RTX 4060 Laptop，驱动 531.61。插电，Windows 平衡方案。测试前后均显示 PCIe Gen4 ×8，GPU 温度 47 → 48 °C，状态 P8 → P0，开始前 GPU 利用率 2%。未隔离后台进程，快照不代表全程负载。

每项预热 10 次、独立计时 31 次。表中 GB/s 按单次逻辑字节数除以中位秒数再除以 10⁹ 计算。范围列为当次采样的最小值与最大值。详见[原始 248 条计时](../../analysis/optimizer/roofline/bandwidth_raw.json)与[测量表](../../analysis/optimizer/roofline/bandwidth_measurements.csv)。

|操作|计入流量 MiB|中位耗时 ms|带宽 GB/s|范围 GB/s|
|---|---:|---:|---:|---:|
|CPU 复制|512|12.353400|43.459|41.409–47.690|
|CPU 写|256|5.654600|47.472|43.462–47.977|
|CPU 读|512|11.191400|47.972|44.887–50.449|
|显存读|256|1.111744|241.454|234.896–245.453|
|显存复制|512|2.473856|217.018|206.983–223.482|
|显存写|256|1.297088|206.952|192.474–207.557|
|PCIe 主机 → GPU|64|5.022976|13.360|13.300–13.366|
|PCIe GPU → 主机|64|5.090080|13.184|13.091–13.185|

- CPU 在单个调用线程上使用 msvcrt。每块缓冲区 256 MiB，memcmp 完整比较两块相等缓冲区，memcpy 计读写总量，memset 计写入量。结果反映这些操作的有效速率。
- 无需 nvcc。NVIDIA 驱动即时编译 PTX 7.0，CUDA 事件计时。512 个线程块，每块 256 线程，每线程遍历 128 个 16 字节向量。读内核额外写 512 KiB 校验和，耗时包含该操作，分子仅计读取。计时外检查校验和、复制内容和写入模式。
- PCIe 每方向使用 64 MiB 页锁定主机缓冲区，逐次同步，往返内容校验通过。单向传输分开测量，不相加。按 H2D 中位速率估计，一次传输整个 1.282 GB 模型约需 96 ms，未计加载、分配或初始化。权重常驻显存时无需逐词重传整个模型，因此不把 PCIe 速率代入显存带宽项。

## 4. 使用实测带宽重算 Roofline

采用读取中位数作为权重流式读取的参考。算力与带宽边界分别为峰值 FLOP/s 除以每 token 运算量、读取字节速率除以每 token 访存量。GPU 取两者较小值。GPU FP32 标称峰值沿用 14.56 TFLOP/s，未测量量化内核算力峰值。CPU 无可核验算力峰值，只报告带宽参考线。观测列沿用实验三三轮均值。

|后端|阶段|观测 token/s|模型边界 token/s|观测占比|
|---|---|---:|---:|---:|
|CPU|pp256|322.747|2387.733|13.52%|
|CPU|tg64|36.247|37.292|97.20%|
|VULKAN|pp256|665.444|4160.449|15.99%|
|VULKAN|tg64|55.385|187.697|29.51%|
|CUDA|pp256|2532.714|4160.449|60.88%|
|CUDA|tg64|61.103|187.697|32.55%|

![GPU Roofline](../../analysis/optimizer/roofline/roofline_gpu.svg)

![吞吐与模型边界](../../analysis/optimizer/roofline/bandwidth_boundary.svg)

GPU 拐点从标称输入下的 56.88 移至 60.30 FLOP/B。pp256 的 174.19 高于拐点，模型仍取算力边界。tg64 的 2.68 低于拐点，模型取带宽边界。使用实测读取带宽后，CUDA tg64 的观测占比从 30.70% 调整到 32.55%。改变的是参照值，推理吞吐仍为 61.103 token/s。

CPU tg64 的 97.20% 以单线程 memcmp 为参照，而实验三使用 8 线程。该比值不能证明内存控制器已经饱和。同理，CUDA 生成阶段的差距还可能受解量化、同步、缓存复用与算子调度影响。没有硬件计数器证据，不能仅凭模型确定实际瓶颈。CUDA 和 Vulkan 共用同一块显卡的微基准读带宽。

## 5. 复现

在两个仓库的共同父目录运行。采集版本为 `eea64b3`，建模版本为 `d6d1690b1`。脚本和报告由 AI 辅助完成，已复核八项中位数与六个阶段边界。复算使用归档计时，新采样另存。

```powershell
$env:PYTHONPATH = (Resolve-Path "llama.cpp/course-qwen").Path
$docs = "Qwen3-Inference-Optimization-Docs"
$py = ".venv/Scripts/python.exe"
& $py -m optimizer.roofline --data-root "$docs/data" --measurements "$docs/analysis/optimizer/roofline/bandwidth_raw.json" --out roofline_replay --code-commit d6d1690b1
# 重新采样需使用新文件名
& $py -m optimizer.measure_machine bandwidth_new.json
& $py -m optimizer.roofline --data-root "$docs/data" --measurements bandwidth_new.json --out roofline_new --code-commit (git -C llama.cpp rev-parse --short=9 HEAD)
```
