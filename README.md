# Qwen3 量化与 CPU/GPU 推理优化

[核心仓库](https://github.com/Z-zjd/llama.cpp) · [上游项目](https://github.com/ggml-org/llama.cpp)

本项目研究量化精度、CPU 线程数和 GPU 卸载层数对输入处理与逐词生成速度的影响。两阶段分别计时，固定模型、软件版本和输入长度后比较。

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
