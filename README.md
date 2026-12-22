# Qwen3 量化与 CPU/GPU 推理优化

[核心仓库](https://github.com/Z-zjd/llama.cpp) · [上游项目](https://github.com/ggml-org/llama.cpp)

本项目研究量化精度、CPU 线程数和 GPU 卸载层数对输入处理与逐词生成速度的影响。两阶段分别计时，固定模型、软件版本和输入长度后比较。

[输入与许可核验](sources/inventory.md) · [项目决策与协作记录](meetings/decisions.md)

[六章项目报告（公开版）](report/project-report.md) · [干净副本与实机验收](report/reproduction.md)

## 快速核验

[双仓库安装与命令](https://github.com/Z-zjd/llama.cpp/tree/master/course-qwen) · [平台操作手册](platform/operation-manual.md) · [集成验收](report/dashboard/04_integration.md) · [优化分析](report/optimizer/README.md)

将两个仓库并列放置。Windows x64 与 Python 3.12 环境中，在共同父目录执行以下命令。第一条离线检查原始实验数据并重建分析。首次安装平台时需要网络，之后才运行完整测试和界面。

```powershell
$entry = ".\llama.cpp\course-qwen\reproduce.py"
python -X utf8 $entry replay
python $entry setup
python $entry test
python $entry dashboard
```

六组正式实验均保存在 data 下。analysis/optimizer 记录自动推荐、跨轮验证、人工复核和带宽原始计时。实机测量与已归档结果分开，原始大模型、二进制运行包和个人缓存不纳入 Git。无 GPU 也可核验历史数据。

## 环境预实验

使用 [Qwen3-0.6B Q8_0](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a)（Apache-2.0）和 [llama.cpp b13369](https://github.com/ggml-org/llama.cpp/releases/tag/b13369)（MIT）。8 线程，每项 3 次，单位为 token/s。

| 后端 | 输入处理 pp256 | 生成 tg64 |
| --- | ---: | ---: |
| Ryzen 7 7745HX | 413.55 | 63.51 |
| RTX 4060 Laptop Vulkan | 2490.80 | 109.80 |

数据仅用于验证运行环境。正式实验应保留原始结果并单独评估回答质量。

## 资料归档

每次实验在 data 下按日期和配置保存测量数据，在 logs 记录命令、版本和异常。讨论记录放在 meetings，参考资料与许可放在 sources，报告和演示稿分别放在 report 和 slides。组员使用本人账号提交，公开前检查个人信息及材料授权。

[实验方案](plan.md)

[环境与来源](sources/environment.md)

## 第一组正式实验 · Qwen3-1.7B

[结果表与生成速度图](data/quant-20261220-194812/summary.md) · [原始样本与逐题回答](data/quant-20261220-194812) · [输入来源与测法](sources/qwen17.md) · [复现代码](https://github.com/Z-zjd/llama.cpp/tree/b0879db/course-qwen)

- CPU 生成速度随权重缩小从 12.05 提高到 36.51 tokens/s。Q4_K_M 节省 68.5% 文件空间，生成吞吐为 F16 的 3.03 倍。这一趋势与逐词生成受权重读取开销影响的假设一致，同机读带宽与模型边界见 [Roofline 分析](report/optimizer/03_roofline.md)。
- GPU 处理 256 个输入 token 时 Q8_0 最快（854.20 tokens/s），但其生成速度仅为 F16 的 0.89 倍。Q4_K_M 生成最快（55.92 tokens/s），相对 F16 提高约 7.3%。不同阶段对批量计算、访存和解量化的需求不同，后续应按负载分别寻优。
- 16 题同时考查格式与答题。F16 首题给出 2^10，数学上与 1024 等价，但不满足纯数字要求。Q4_K_M 通过 8 题，F16 通过 4 题，不能据此推断量化提升模型能力。
- 实验二固定 Q4_K_M 与 CPU 后端，扫描 1、2、4、8、12、16 线程，交错运行并复测 8 线程基线。AI 辅助编写程序和分析，已通过逐次纳秒计时重算全部均值及标准差。

## 第二组正式实验 · CPU 多线程优化

[实验设计、数据与验证](data/threads-20261220-195526/README.md) · [线程曲线](data/threads-20261220-195526/summary.md)。在本机输入处理采用 16 线程、生成采用 4 线程，独立文本的两段平均计算耗时相对固定 8 线程减少 5.97%。

## 第三组正式实验 · 三后端对比

[实验方法、日志与解释](data/backends-20261220-200541/README.md) · [数据与图表](data/backends-20261220-200541/summary.md)。同一 Q4_K_M 模型、固定 8 线程，CUDA 的输入处理和生成吞吐分别为 CPU 的 7.85 倍与 1.69 倍。

## 第四组正式实验 · CUDA 卸载层数

[方法与逐层核验](data/offload-20261220-200939/README.md) · [九档结果和显存预算](data/offload-20261220-200939/summary.md)。全卸载输入速度最快。24 层平均生成速度比 29 层低约 0.6%，观测显存增量少 146 MiB。

## 第五组正式实验 · 上下文与 KV 缓存

[方法与结论](data/kv-20261220-201622/README.md) · [七档长度和三种缓存精度](data/kv-20261220-201622/summary.md)。固定 8448 槽位下 Q4_0 比 F16 节省 71.88% 的逻辑 KV 容量，8192 输入时 F16 的平均解码速度最高。

## 第六组正式实验 · 模型规模

[实验设计与提示敏感性](data/scale-20261220-204428/README.md) · [三种规模实测结果](data/scale-20261220-204428/summary.md)。固定 Q4_K_M、CUDA 全卸载和 F16 KV，0.6B 生成最快，4B 在两套提示下严格通过数最高。
