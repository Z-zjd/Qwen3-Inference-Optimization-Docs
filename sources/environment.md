# Windows 11 实验机
Ryzen 7 7745HX（8 核 16 线程），16 GB 内存，RTX 4060 Laptop 8 GB，驱动 531.61。目录布局为工作目录下并列放置 llama.cpp、runtime、模型和资料仓库。
# Qwen3 推理实验环境

在本目录打开 PowerShell，执行下列命令。无需激活虚拟环境。

```powershell
.\.venv\Scripts\python.exe .\llama.cpp\course-qwen\check_qwen.py
```

脚本先核对模型 SHA-256 和显卡顺序，再用同一个官方程序分别运行纯 CPU 和 RTX 4060 Vulkan 测试。每次写入独立的 results 子目录，保留设备列表、日志及 JSON。pp256 是 256 个输入 token 的处理速度，tg64 是连续生成 64 个 token 的速度。每项重复三次，单位为 token/s。使用合成输入，只验证吞吐，不评价回答质量。正式测量时接通电源，停止编译及其他高负载任务。

## 来源

- [llama.cpp Windows Vulkan x64 b13369](https://github.com/ggml-org/llama.cpp/releases/tag/b13369)，MIT。运行包 vk.zip 的 SHA-256 为 50d710aa1286c886586e8548b64f9c7d251babab5c20200aefb9ac81a057b471。
- [Qwen3-0.6B-Q8_0.gguf](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a)，Apache-2.0。校验值见 check_qwen.py。
- [上游源码](https://github.com/ggml-org/llama.cpp/commit/571cefa) 位于 llama.cpp，浅克隆的远端名为 upstream。origin 指向[小组 Fork](https://github.com/Z-zjd/llama.cpp)，master 跟踪 origin/master。[资料仓库](https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs) 位于同级目录 Qwen3-Inference-Optimization-Docs，使用 main 分支。源码版与发布版提交不同。

## CPU 源码构建

使用本机 MinGW GCC 16.1、Python 3.12、cmake 4.5.1、ninja 1.13.2。

```powershell
$env:PATH="$PWD\.venv\Scripts;$env:PATH"
cmake -S llama.cpp -B build-cpu -G Ninja -DCMAKE_BUILD_TYPE=Release -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_SERVER=OFF -DLLAMA_CURL=OFF -DGGML_NATIVE=ON
# MinGW windres 无法读取含中文的绝对路径，每次重新配置后改用相对路径
Set-Content build-cpu/win-app-manifest.rc '1 24 "../llama.cpp/common/win-app.manifest"' -Encoding ascii
cmake --build build-cpu --target llama-bench -j 6
.\build-cpu\bin\llama-bench.exe -m .\Qwen3-0.6B-Q8_0.gguf -ngl 0 -t 8 -p 256 -n 64 -r 3
```

本地 CPU 构建未启用 HTTPS，使用已下载的本地权重。GPU 测试使用 runtime 下的预编译程序，无需 CUDA Toolkit。

## 正式实验建议

固定模型和后端，先扫描 1、2、4、8、16 线程，再扫描 GPU 卸载层数。分别选择提示处理和生成的最佳配置，并在独立输入长度上复测。量化对照应采用同一基础权重的不同精度版本，记录来源并加入质量评估。不要把权重、虚拟环境、构建目录或运行包提交到 Git。

