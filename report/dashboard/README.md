# 组员二报告章节索引与交接说明

本目录只新增 `report/dashboard/` 下的平台实现章节、验收记录、交接清单与界面截图，供组长总装报告与答辩使用；资料仓库其余目录（`data/`、`analysis/optimizer/`、`report/optimizer/` 等）未改动。所有数字与截图来自核心仓库 `course-qwen/dashboard/` 对只读归档的实际运行结果。

## 章节

|文件|内容|
|---|---|
|[01_platform_implementation.md](01_platform_implementation.md)|平台目标与约束、分层结构、六组数据口径、页面与数据性质区分、SQLite 索引、共享推荐接口适配、本机监控、受控测速执行、测试与局限|
|[02_acceptance_record.md](02_acceptance_record.md)|本机验收环境、命令与结果、六组验收数值、推荐边界与错误路径、索引幂等、缺失/损坏案例、页面检查、失败与修复记录、待组长同机验证项|
|[03_handoff_and_commits.md](03_handoff_and_commits.md)|交接模板、文件清单、建议 Commit 与文件分组、组长同机验证命令与预期输出|
|[screenshots/](screenshots/)|13 张实际界面截图（见下表）|

配套方案与手册位于 `platform/`：`plan.md`（任务、导航线框、数据字典、完成标准、待组长条件）、`operation-manual.md`（安装、页面操作、演示顺序、同机验证、常见问题）。答辩草稿位于 `slides/dashboard/slides_draft.md`。

## 界面截图索引

|截图|页面 / 状态|
|---|---|
|[screenshots/home.png](screenshots/home.png)|首页：项目与数据来源、六组入口、预实验单列、功能入口、本机设备环境|
|[screenshots/quant.png](screenshots/quant.png)|实验一 · 量化精度与质量：两阶段吞吐、文件大小、16 题小测、逐题明细、来源|
|[screenshots/threads.png](screenshots/threads.png)|实验二 · CPU 多线程：六档折线、独立验证柱状图与 6 行验证表、限制|
|[screenshots/backends.png](screenshots/backends.png)|实验三 · 三后端对比：三轮均值、显存中位数（CPU 为“—”）、原始记录|
|[screenshots/offload.png](screenshots/offload.png)|实验四 · CUDA 卸载层数：九档双轴图、显存增量、逐层核对表与 placement 日志|
|[screenshots/kv.png](screenshots/kv.png)|实验五 · 上下文与 KV 缓存：流式指标曲线、`capacity.csv` 单独成图、两个表格标签页|
|[screenshots/scale.png](screenshots/scale.png)|实验六 · 模型规模：三种规模吞吐与显存、提示敏感性补测、逐题折叠区|
|[screenshots/archive.png](screenshots/archive.png)|归档索引与导出：120 条记录、筛选、CSV 导出、对照与单条原始记录|
|[screenshots/recommend-real.png](screenshots/recommend-real.png)|参数推荐：真实接口 `decode / 1400 MiB → CUDA 24 层` 成功结果与来源|
|[screenshots/recommend-simulated.png](screenshots/recommend-simulated.png)|参数推荐：显式模拟预览共享样例、黄色提示与禁用启动按钮|
|[screenshots/monitor.png](screenshots/monitor.png)|本机监控：psutil CPU/内存与 nvidia-smi GPU 实测；异常降级由测试覆盖|
|[screenshots/runner.png](screenshots/runner.png)|执行任务：参数选择、命令预览、缺少运行包/权重预检提示与禁用启动；任务列表与单任务锁跨会话恢复说明|
|[screenshots/preexperiment.png](screenshots/preexperiment.png)|预实验（单列）：`20261216-195346` CPU/Vulkan 数据，不混入六组|

截图使用中性演示路径与独立浏览器临时上下文截取；平台截图中的归档来源路径为相对数据源根目录的路径，不包含个人姓名、账号、邮箱或本机私人目录。`monitor.png` 中的 GPU/CPU 数值为截图时刻本机瞬时测量值。

## 交付状态摘要

- 核心仓库：`course-qwen/dashboard/` 下服务层、视图层、入口、依赖清单、README 与 65 项测试已完成；**已按 8 个节点提交并推送至 `feature/dashboard`，并创建内部 PR：https://github.com/Z-zjd/llama.cpp/pull/2**。
- 资料仓库：`platform/`、`report/dashboard/`、`slides/dashboard/` 已新增并按 3 个节点提交、推送至 `docs/dashboard`，已创建内部 PR：https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/2；其余目录未改动。
- 本机验证：`python -m unittest discover -s course-qwen/dashboard/tests -v` 65 项通过；Streamlit 启动并逐页检查，13 张截图已归档。
- 两个 PR 均已合并。上面为组员提交时的快照，后续实机测试与新增页面详见[合并后集成验收](04_integration.md)。

## AI 辅助与核验说明

平台使用 AI 辅助开发和测试，截图保留组员交接版本。新版实测数据与验证范围以集成验收为准。
