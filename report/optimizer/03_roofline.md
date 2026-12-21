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

## 3. 峰值口径与性能上界

性能上界 `P = min(P_peak, B×I)`；换成 token/s 上界即 `min(P_peak / FLOPs_per_token, B / bytes_per_token)`。

|设备|用途|算力峰值|带宽|拐点|状态|
|---|---|---|---:|---:|---|
|RTX 4060 Laptop|CUDA / Vulkan|14.56 TFLOP/s（FP32）|256 GB/s|56.9 FLOP/B|**标称值，非实测**；带宽待组长复测|
|Ryzen 7 7745HX|CPU|**缺口**（未取得可核验峰值）|83.2 GB/s（假设）|—|CPU 算力峰值待确认；带宽为 DDR5-5200 双通道假设，非实测|

GPU FP32 峰值按 NVIDIA 规格 3072 CUDA cores × 2 FLOP/cycle × 2.37 GHz 标称上限计算；与本文 2×MAC 的 FLOP 口径一致。Q4_K_M 实际内核可能走整数/张量指令，因此该 FP32 算力上界不等同于内核可达峰值。CPU 在缺少可靠峰值时不编造算力上界，只给出带宽边界并明确标注缺口。

## 4. 结果与解释

|后端|阶段|I (FLOP/B)|上界 (token/s)|受限类型（按标称）|观测 (token/s)|有效 TFLOP/s（估算）|有效 GB/s|占上界|
|---|---|---:|---:|---|---:|---:|---:|---:|
|CPU|pp256|174.19|4141.2|仅带宽边界（算力缺口）|322.75|1.129|6.5|7.8%|
|CPU|tg64|2.68|64.7|仅带宽边界（算力缺口）|36.25|0.125|46.6|56.0%|
|Vulkan|pp256|174.19|4160.4|算力上界（Roofline）|665.44|2.329|13.4|16.0%|
|Vulkan|tg64|2.68|199.0|带宽上界（Roofline）|55.38|0.191|71.2|27.8%|
|CUDA|pp256|174.19|4160.4|算力上界（Roofline）|2532.71|8.864|50.9|60.9%|
|CUDA|tg64|2.68|199.0|带宽上界（Roofline）|61.10|0.211|78.6|30.7%|

![RTX 4060 Laptop Roofline（标称峰值，观测点）](../../analysis/optimizer/roofline/roofline_gpu.svg)

![各阶段观测吞吐与上界/带宽边界](../../analysis/optimizer/roofline/bandwidth_boundary.svg)

* **pp256**：算术强度约 174 FLOP/B，高于 GPU 标称拐点约 56.9 FLOP/B，按标称峰值落在算力受限侧；CUDA 观测 2532.7 token/s，约为 FP32 标称算力上界的 60.9%。批量输入复用了权重读取，故其有效算术强度远高于 tg64。
* **tg64**：算术强度约 2.68 FLOP/B，远低于拐点，按标称带宽落在带宽受限侧；CUDA 观测 61.1 token/s，仅相当于 256 GB/s 标称带宽上界 199.0 token/s 的 30.7%，有效带宽约 78.6 GB/s。与上界的差距可能来自 Q4_K_M 解量化、内核效率、逐 token 启动/同步、KV 访问及实际可达带宽低于标称等，**没有硬件计数器前不能把其中任何一项写成已确认瓶颈**。
* **CPU**：只有带宽边界可画；pp256 观测仅为带宽边界的 7.8%，很可能是算力/并行效率限制，但峰值缺口未补齐前不能量化；tg64 观测为带宽边界的 56.0%，使用 83.2 GB/s 假设值，必须等实测替换。
* 表中的“有效 TFLOP/s”由 `tokens/s × 估算 FLOPs/token` 得到；token/s 本身不是 FLOP/s，不能直接比较。

## 5. 带宽测量程序与待复测项

### CPU 主存（已交付，可直接运行）

```powershell
python -m optimizer.bandwidth --working-set-mib 256 --repeats 5 --warmup 1
```

程序用标准库 + `ctypes` 调用 C 运行库 `memcpy`（copy，2N 字节）、`memset`（write，N 字节）、`memcmp`（read，两块缓冲区 2N 字节）；每块 256 MiB、双缓冲共 512 MiB，大于常见 32 MiB L3；先预热再多轮重复；输出 JSON 含每轮耗时、中位/最小/最大、GB/s 与 GiB/s、字节计数、单位与环境。开发机仅用于验证程序可运行，**不把开发机数值当作实验机正式数据**。

### GPU 显存与 PCIe（待组长在 RTX 4060 复测）

源程序：`course-qwen/optimizer/gpu_bandwidth.cu`。在包含 `llama.cpp` 的父目录：

```powershell
nvcc -O3 -arch=sm_89 course-qwen/optimizer/gpu_bandwidth.cu -o gpu_bandwidth.exe
.\gpu_bandwidth.exe --working-set-mb 256 --repeats 5 --pcie-mb 64 --pcie-repeats 10
```

* 显存：`hbm_read`（读 N）、`hbm_copy`（2N）、`hbm_write`（写 N），256 MiB 工作集大于 32 MiB L2，预热后重复，CUDA event 计时；
* PCIe：页锁定主机内存的 H2D 与 D2H（各计 64 MiB），另重复一次 H2D 以降低热状态偏差；页锁定传输率不等于 PCIe 协议理论峰值；
* 输出 JSON 含 GPU 名称、计算能力、显存大小、驱动/CUDA 版本、字节计数、中位/最小/最大耗时与 GB/s。

[`analysis/optimizer/roofline/bandwidth_measurements.csv`](../../analysis/optimizer/roofline/bandwidth_measurements.csv) 列出 CPU 主存 copy/write/read、GPU 显存 read/copy/write、PCIe H2D/D2H 共 8 行模板，`measured_*` 实测栏留空、状态为“待组长复测”，并保留字节计数、预热/重复次数、运行命令与环境待填字段。没有 CUDA 工具链时也可使用 CUDA Samples `bandwidthTest.exe`，同样记录字节计数与环境，并注明工具版本。

## 6. 局限与复算

* 峰值与带宽目前均为标称/假设值，不是实测值；带宽实测回传后可用 `--gpu-bw-gbps`、`--cpu-bw-gbps`、`--cpu-flops-tflops` 等参数重算并替换图表与表格。
* 模型按 2×MAC 计线性 FLOPs，未计解量化/激活函数/采样开销；注意力按完整 `S²` 上界未折半；KV 读取为朴素上界，可能高估 DRAM 流量；激活仅粗略计层间隐状态。
* 仅覆盖实验三 Qwen3-1.7B Q4_K_M、pp256/tg64、8 线程；不适用于其他规模、上下文长度或批处理参数。
* 没有内核级计数器/带宽实测，无法把差距归因为单一瓶颈；文中“算力受限/带宽受限”仅是按标称 Roofline 的区域分类，不是已确认瓶颈。
* 复算命令：`python -m optimizer.roofline --data-root <DATA_ROOT> --out <OUT_DIR> --code-commit <SHORT_SHA>`；完整机器可读假设与结果见 `roofline_model.json` 与 `summary.md`。
* AI 辅助编写带宽程序和建模脚本；核验方式为 50 项单元测试中的阶段模型精确数值、SVG XML 解析、CPU 带宽契约测试，以及真实实验三 CSV 复算；所有待实测项明确标注，组员一需复核确认。

## 合并后复测

使用 200 GB/s 的 GPU 带宽、10 TFLOP/s 的 GPU 算力、60 GB/s 的 CPU 带宽和 1 TFLOP/s 的 CPU 算力进行参数传递测试，GPU 拐点为 50 FLOP/B。测试值仅用于校验图表和参数表。归档结果仍使用默认理论值，实测数据需另行采集。
