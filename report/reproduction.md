# 从干净检出到实机复测

2026-12-22，Windows 11 x64，Python 3.12.4。核心代码 1f8aa58，资料输入 0dbd26b。使用者可按[复现入口](https://github.com/Z-zjd/llama.cpp/blob/1f8aa58/course-qwen/README.md)执行。以下两条路径分别验证可移植性和硬件功能。

## 无模型副本

首次普通浅克隆传输中断，改在独立目录按下列方式从远端取得课程代码及资料。测试使用本机已有的 Git、Python 和 pip 下载缓存，新建虚拟环境，不复用项目已有 site-packages。副本没有模型、运行包或旧索引。

```powershell
git clone --depth 1 --filter=blob:none --sparse https://github.com/Z-zjd/llama.cpp.git
git -C llama.cpp sparse-checkout set course-qwen
git clone --depth 1 https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs.git
$env:QWEN_NO_PAUSE = "1"
.\llama.cpp\course-qwen\replay.cmd
.\llama.cpp\course-qwen\setup.cmd
.\llama.cpp\course-qwen\test.cmd
```

- 首次复算发现 Git 自动换行使人工复核 CSV 中 5 条多行回答变成 CRLF，JSON 读出仍为 LF。修复 1f8aa58 仅在身份匹配时统一换行，保留其他文字差异检测。副本快进至修复版本后重跑通过。
- 离线复算运行 53 项优化测试和 19 项六组数据验收，得到 24 层、1381 MiB，跨轮 45 项中 6 项超限，最终质量 72/176，人工待定 0，GPU 拐点 60.301 FLOP/B。这 19 项已包含在平台测试内，不重复累计。
- 安装完成后 pip check 通过。完整测试发现 124 项，123 项通过、1 项硬件联测按设计跳过。Streamlit 在临时回环端口启动，健康端点返回 ok，首页 HTTP 200。页面交互用 AppTest 检查。两份检出目录均保持 Git 干净。

## 硬件副本

在组长工作区新建 .venv-qwen，按相同 setup 安装后运行 `python llama.cpp/course-qwen/reproduce.py hardware`。53 项优化与 71 项平台测试均通过。模型为实验一 Q4_K_M，8 线程，单项 3 次。单位 token/s。

|设备与层数|pp256|tg64|
|---|---:|---:|
|CPU 0 层|365.033|38.120|
|CUDA 24 层|2100.819|61.924|

本次为启动器回归测试，数值随负载变化，不并入原六组实验或[前次平台验收](dashboard/04_integration.md)。没有重新下载权重或重新采集完整六组数据。模型与运行包另做[23 项文件核验](../sources/inventory.md)。
