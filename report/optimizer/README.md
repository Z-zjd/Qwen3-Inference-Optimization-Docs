# 组员一报告章节索引与交接说明

本目录只新增 `report/optimizer/` 下的章节草稿，供组长总装报告；可复算数据、图表与脚本索引如下。原始 `data/` 归档未改动，所有数字由核心仓库 `course-qwen/optimizer/` 的脚本从只读输入重新计算。

## 章节

|文件|内容|
|---|---|
|[01_optimization.md](01_optimization.md)|共享接口 v1、预算过滤与三种目标、候选/排除原因、命令预览、实验二 CPU 分阶段建议、跨轮独立验证与 1280 MiB 超限案例|
|[02_quality.md](02_quality.md)|实验一/实验六数字问答复评规则、两组统计、0.6B 连续输出 3 分析、9 条待复核清单与限制|
|[03_roofline.md](03_roofline.md)|实验三 Qwen3-1.7B Q4_K_M 的 Roofline 运算量/访存量假设、峰值口径、观测与上界对比、带宽测量程序与局限|

## 分析数据与图表索引

|路径|说明|
|---|---|
|`analysis/optimizer/plan.md`|一页实施方案、口径、完成标准与待组长条件|
|`analysis/optimizer/validation/cross_round_validation.csv`|45 行跨轮验证（3 目标 × 15 预算），含固定 0 层对照、选参耗时、超预算、差距、代码提交号 `eb8bae93c`|
|`analysis/optimizer/validation/failure_cases.csv`|22 条失败/偏离案例（含 6 条预算超限记录，保留 1280 MiB 案例）|
|`analysis/optimizer/validation/summary.md`|跨轮验证可读汇总与复算命令|
|`analysis/optimizer/quality/quality_review.json` / `.csv`|176 条保留原字段并追加复评字段的结果，代码提交 `eb8bae93c`|
|`analysis/optimizer/quality/manual_review.csv`|9 条待复核样本，人工复核结论/复核人留空，状态“未复核”|
|`analysis/optimizer/quality/summary.md`|分组统计、0.6B 连续输出 3 分析、未复核项单列|
|`analysis/optimizer/roofline/model_inputs.csv`|模型结构、权重字节、token 数与 KV/激活假设|
|`analysis/optimizer/roofline/peak_inputs.csv`|标称算力、实测读带宽、状态与缺口|
|`analysis/optimizer/roofline/phase_model.csv`|pp256 / tg64 运算量、访存量与算术强度|
|`analysis/optimizer/roofline/roofline_results.csv`|6 行后端×阶段观测、上界与占比|
|`analysis/optimizer/roofline/roofline_gpu.svg`|GPU Roofline（标称峰值，观测点）|
|`analysis/optimizer/roofline/bandwidth_boundary.svg`|各阶段观测吞吐与上界/带宽边界|
|`analysis/optimizer/roofline/bandwidth_measurements.csv`|八项实测中位数，逐次计时见同目录 `bandwidth_raw.json`|
|`analysis/optimizer/roofline/summary.md`|Roofline 方法、结果、局限与复算命令|

## 关键提交

核心仓库 `feature/optimizer`（基于 `bcbaf1689`）：

* `99d0c4598` feat: 校验九档卸载数据并聚合两轮指标
* `ba0844e08` feat: 实现预算推荐接口、命令预览及 CPU 分阶段建议
* `6f2d9c7dc` test: 增加跨轮验证与预算超限检测
* `d8017767b` feat: 复评数字答案并标记歧义样本
* `232ea41bb` feat: 实现带宽测量与 Roofline 图表生成
* `1a8543e23` fix: 调整 Roofline 边界图标签避让

资料仓库 `docs/optimizer`（基于 `b5a5a06`）：

* `9b65ac6` docs: 明确寻优目标、预算口径与验证方案
* `faf634a` data: 保存寻优验证表与失败案例
* `35d094e` data: 归档两组问答复评与人工核验记录
* `a3ab903` data: 归档 Roofline 参数表、结果与带宽待测清单

## 复现命令

```powershell
$env:PYTHONPATH = (Resolve-Path "llama.cpp/course-qwen").Path
$env:QWEN_DATA_ROOT = (Resolve-Path "Qwen3-Inference-Optimization-Docs/data").Path
$py = ".\.venv\Scripts\python.exe"

# 组长复测环境为 Python 3.12.4，共 52 项
& $py -m unittest discover -s "llama.cpp/course-qwen/optimizer/tests" -v

# 共享接口 CLI（stdout 纯 JSON；加 --table 在 stderr 看候选表与排除原因）
& $py -m optimizer.cli --data-root "$env:QWEN_DATA_ROOT" --objective decode --budget-mib 1400
& $py -m optimizer.cli --data-root "$env:QWEN_DATA_ROOT" --objective decode --budget-mib 1400 --table

# CPU 分阶段建议
& $py -m optimizer.threads --data-root "$env:QWEN_DATA_ROOT"

# 重算资料仓库产物（把 <OUT> 换成 analysis/optimizer/...）
& $py -m optimizer.crossval --data-root "$env:QWEN_DATA_ROOT" --out "$env:QWEN_DATA_ROOT/../analysis/optimizer/validation" --code-commit eb8bae93c
& $py -m optimizer.quality  --data-root "$env:QWEN_DATA_ROOT" --out "$env:QWEN_DATA_ROOT/../analysis/optimizer/quality"    --code-commit eb8bae93c
& $py -m optimizer.roofline --data-root "$env:QWEN_DATA_ROOT" --out "$env:QWEN_DATA_ROOT/../analysis/optimizer/roofline"  --measurements "$env:QWEN_DATA_ROOT/../analysis/optimizer/roofline/bandwidth_raw.json" --code-commit d6d1690b1
```

## 内部 PR 与远端

本人 GitHub 用户名：`xue9961`。由于 `xue9961` 对 `Z-zjd` 两个仓库当前只有读取权限（`push: false`），已 fork 至 `xue9961` 并从 fork 发起内部 PR：

* 核心仓库 PR：https://github.com/Z-zjd/llama.cpp/pull/1 （base `Z-zjd/llama.cpp:master` ← compare `xue9961:feature/optimizer`）
* 资料仓库 PR：https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/1 （base `Z-zjd/Qwen3-Inference-Optimization-Docs:main` ← compare `xue9961:docs/optimizer`）

两个 PR 均已合并，保留原有提交。组长使用 AI 辅助修复评分与复核表保护（`08d5a55`）、补充跨轮对照和计时（`8988db8`）、修复 Roofline 参数标注（`eb8bae9`），再按上述命令复算。

## 交接状态与限制

* 共享接口 v1 与命令预览可在 Python 进程内直接调用，无 FastAPI/网络/GPU/SQLite 依赖；未执行任何 `llama-bench` 命令，只生成参数列表。
* 组长在 Python 3.12.4 上重跑 52 项测试，全部通过。组员交接时的验证记录如下。
* 已在本地以 Python 3.12.10（另用 3.13.14 复核）运行 50 项单元测试全部通过（含 `QWEN_DATA_ROOT` 真实数据集成测试）；组长仍应在实验机运行 `cuda124/llama-bench.exe` 核对 1400/1536 MiB 推荐配置的真实启动与卸载。
* 组长已完成同机八项带宽测量与实测读带宽建模，53 项测试通过。采集与复算见 [03_roofline.md](03_roofline.md)。GPU 算力仍用标称值。
* 质量复评的 9 条待复核项尚未人工核验；`manual_review.csv` 未填写复核人，不把 AI 初评冒充人工结论。
* AI 使用说明：AI 辅助编写数据校验、寻优、质量规则、带宽测量与 Roofline 脚本及文档草稿；组员首次提交前已执行 50 项单元测试、真实数据复算、输出抽查与 `git diff` 检查。组员一需在提交验收前自行复核上述结果并确认；未代签其他组员，未修改既有作者，未强推主分支，未替组长提交上游 PR。
