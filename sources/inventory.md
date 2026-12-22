# 输入、软件与许可核验

2026-12-22 在组长实验机读取文件并重算 SHA-256，23 项与既有清单相同。以下以清单固定版本为依据，哈希一致仅证明文件与清单相符。复现时从发布者取得原文件，仓库只收录脚本、统计与日志。

|使用位置|来源与许可依据|核验对象|
|---|---|---|
|预实验|[Qwen3-0.6B-GGUF](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a)，Apache-2.0|1 个 Q8_0 权重，对照核心库 course-qwen/check_qwen.py|
|实验一至五|[Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B/tree/70d244cc86ccca08cf5af4e1e306ecf908b1ad5e)，Apache-2.0，见[下载路径](qwen17.md)|11 项源文件含 LICENSE、分词器与两个 BF16 分片，对照 [source.json](https://github.com/Z-zjd/llama.cpp/blob/5cae842/course-qwen/source.json)|
|同源转换|llama.cpp 转 F16 后生成四档量化，模型沿用原许可|5 个 GGUF，对照[实验一清单](../data/quant-20261220-194812/manifest.json)|
|实验六|下列 Unsloth 发布的 Q4_K_M，模型卡许可记录见[清单](../data/scale-20261220-204428/scale_models.json)|3 个 GGUF，核对两个仓库清单和本机文件。不同来源的 1.7B 分开比较|
|推理运行包|[ggml-org/llama.cpp b13369](https://github.com/ggml-org/llama.cpp/releases/tag/b13369)，[源码 MIT](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE)|3 个压缩包。Vulkan 见[环境说明](environment.md)，CUDA 12.4 及 cudart 见[运行包表](https://github.com/Z-zjd/llama.cpp/blob/b50ba06/course-qwen/README.md)。第三方运行库按各自许可使用|

- [unsloth/Qwen3-0.6B-GGUF](https://huggingface.co/unsloth/Qwen3-0.6B-GGUF/tree/50968a4468ef4233ed78cd7c3de230dd1d61a56b)，apache-2.0，文件 `Qwen3-0.6B-Q4_K_M.gguf`。
- [unsloth/Qwen3-1.7B-GGUF](https://huggingface.co/unsloth/Qwen3-1.7B-GGUF/tree/d7f544eead698dbd1f15126ef60b45a1e1933222)，apache-2.0，文件 `Qwen3-1.7B-Q4_K_M.gguf`。
- [unsloth/Qwen3-4B-GGUF](https://huggingface.co/unsloth/Qwen3-4B-GGUF/tree/22c9fc8a8c7700b76a1789366280a6a5a1ad1120)，apache-2.0，文件 `Qwen3-4B-Q4_K_M.gguf`。

## 自编与合成输入

- 前四组以 llama-bench 合成负载为主。线程策略另用独立文本验证。第五、六组使用本机服务和固定 token 序列，参数与轮次见各数据目录 README。
- 计组问答为 16 道自编题，跨模型和提示复用，共 176 条回答，并非 176 道独立问题。[人工复核](../report/optimizer/02_quality.md)不改写原始模型输出。
- 八项带宽来自[本机计时](../analysis/optimizer/roofline/bandwidth_raw.json)。理论算力与实测带宽分别记录。平台依赖版本见[清单](https://github.com/Z-zjd/llama.cpp/blob/b50ba06/course-qwen/dashboard/requirements.txt)，安装时由包管理器获取。
- 在 PowerShell 用 `Get-FileHash -Algorithm SHA256 -LiteralPath 文件路径` 对照上表。档案没有模型时仍可运行 replay，但该模式不会验证机器上未提供的权重。
