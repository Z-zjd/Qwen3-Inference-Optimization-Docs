# Qwen3-1.7B 实验输入与测法

## 可核验的输入

- [Qwen 官方仓库固定版本](https://huggingface.co/Qwen/Qwen3-1.7B/tree/70d244cc86ccca08cf5af4e1e306ecf908b1ad5e)，Apache-2.0。第一分片经 [ModelScope 官方镜像](https://www.modelscope.cn/models/Qwen/Qwen3-1.7B) 获取，第二分片与配置来自 Hugging Face。两分片 SHA-256 均与固定版本一致。
- [源文件清单及转换脚本](https://github.com/Z-zjd/llama.cpp/tree/5cae842/course-qwen)。源为 BF16，使用 llama.cpp 571cefa 的转换逻辑输出 F16，再用官方 b13369 的 llama-quantize 分别生成各档，8 线程。生成文件校验值见数据目录 manifest.json。
- [环境及运行包](environment.md)。用同一个 b13369 的 llama-bench 比较两种后端，不混用本机编译版。输入由基准程序合成，非真实聊天记录。题目为自编的计组基础题，含进制转换、寻址、CPI 和加速比。

## 控制变量与局限

按 F16、Q8_0、Q6_K、Q5_K_M、Q4_K_M 顺序，每档先 CPU 再 Vulkan0，8 线程。CPU 指定 none、0 层，GPU 指定 Vulkan0、99 层请求全卸载。保留默认预热。pp256 和 tg64 分项各测 3 次，剔除加载耗时。JSON 的 samples_ns 和 samples_ts 为原始样本。固定顺序可能受温度和后台负载影响，不能从微小差距判断优劣。

nvidia-smi 以 200 ms 为目标间隔记录整张独显用量，实际间隔见 CSV。先启动采样，1.5 秒后启动测速。显存增量可能受其他应用及加载过程影响，不代表纯权重占用。

问答独立运行，Vulkan0 全卸载，关闭思考，温度 0，seed 42，最多输出 24 tokens。只接受数值相等的纯数字字符串，包含单位或额外解释计错。16 题仅作回归检查，不外推通用能力。提示词在 0.6B 试跑后加入一道格式示例，所有 1.7B 精度使用同一提示。
