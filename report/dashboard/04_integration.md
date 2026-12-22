# 平台合并后集成验收

2026-12-22，组长 Z-zjd 使用 AI 辅助完成。核心仓库 PR #2 合并为 46393b7，资料仓库 PR #2 合并为 aee07c1。后续代码提交 a301d9f、ca31b6f、0c512f4。以下记录补充组员交接时的验收，保留原始六组实验和旧版截图。

## 环境与结果

Windows，Python 3.12.4，Streamlit 1.68.0、Plotly 7.2.0、pandas 3.1.2、psutil 7.2.2。Ryzen 7 7745HX 和 RTX 4060 Laptop。平台 71 项通过（含硬件测试），优化模块 53 项通过。页面检查使用 Streamlit AppTest，未进行浏览器像素级验收。

|验收路径|结果|
|---|---|
|切换数据源|空目录清除 24 层推荐和跳转按钮，重新请求返回 DATA_MISSING|
|运行预检|独立的缺文件与有登记文件场景均通过，页面加载不触发任务|
|推荐到执行|decode，1400 MiB，带入 CUDA 24 层，再显式启动|
|输出解析|独立 result.json 解析出 pp256 和 tg64，每项三轮。run.log 保存诊断，job.json 保存状态|
|图表|各阶段均值与 JSON 一致。页面生成逐轮图，损坏结果有拒绝测试|
|Roofline|复算八项带宽并核对建模输入，CPU/GPU 读取 47.972 / 241.454 GB/s，GPU 拐点 60.30 FLOP/B。切换 tg64 和缺少配套归档均已测试|

## 本次集成测速

使用 Qwen3-1.7B Q4_K_M，8 线程，pp256 和 tg64，单位 token/s。下表记录最终一轮集成测试，均值取 llama-bench 的 avg_ts，逐轮值取 samples_ts。运行环境与负载会影响数值，不替换正式实验的归档均值。

|后端|阶段|第 1 轮|第 2 轮|第 3 轮|报告均值|
|---|---|---:|---:|---:|---:|
|CPU 0 层|pp256|364.214|367.645|346.013|359.290539|
|CPU 0 层|tg64|36.4775|33.7431|36.1532|35.457940|
|CUDA 24 层|pp256|1819.88|2112.16|2137.67|2023.235400|
|CUDA 24 层|tg64|60.783|58.126|52.2465|57.051834|

两项任务完成且退出码为 0。真实硬件测试在临时缓存中运行，未上传私人路径、任务标识及日志。取消、并发互斥等异常场景由测试替身覆盖。

## 复现

在双仓库父目录、已装好依赖的 Python 环境中运行。需要 runtime 和 cuda124 两套运行包及 gguf17/Q4_K_M.gguf。去掉硬件开关可做离线回归。

```powershell
$env:PYTHONUTF8 = "1"
$env:QWEN_DATA_ROOT = (Resolve-Path "Qwen3-Inference-Optimization-Docs/data").Path
$env:PYTHONPATH = (Resolve-Path "llama.cpp/course-qwen").Path
$env:QWEN_RUN_BENCH = "1"
try {
    python -m unittest discover -s llama.cpp/course-qwen/dashboard/tests -v
    python -m unittest discover -s llama.cpp/course-qwen/optimizer/tests -v
} finally {
    Remove-Item Env:QWEN_RUN_BENCH
}
```
