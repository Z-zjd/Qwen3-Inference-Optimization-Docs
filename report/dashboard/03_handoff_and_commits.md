# 交接说明与建议提交

更新日期：2026-12-22

本文件按任务书“发给组长的交接模板”整理，供组员二本人检查后向组长交接。两个仓库已按任务书建议提交顺序完成 11 个交付节点的本地提交并逐节点推送，且已创建内部 PR。提交使用项目公开账号 `wonderful-7` 的身份完成，不涉及任何私人账号或隐私信息。

## 1. 身份、分支与提交信息

| 项目 | 当前值 |
|---|---|
| 本人 GitHub 用户名 | `wonderful-7` |
| 核心仓库分支 | `feature/dashboard`（本地克隆自 `Z-zjd/llama.cpp`，起点提交 `d6d1690b`） |
| 资料仓库分支 | `docs/dashboard`（本地克隆自 `Z-zjd/Qwen3-Inference-Optimization-Docs`，起点提交 `8f7fbd9a`） |
| 核心仓库内部 PR 链接 | https://github.com/Z-zjd/llama.cpp/pull/2 |
| 资料仓库内部 PR 链接 | https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/2 |
| 关键提交号 | 核心：`f090a33` → `4d13f80` → `bd19486` → `a771ef5` → `176df7c` → `cd44dcf` → `3496f87` → `707558f`；资料：`dfb65cb` → `2785669` → `af69bde` |
| 当前状态 | 两个功能分支已按节点推送并创建内部 PR；工作区干净；未修改全局 git / Streamlit / pip 配置 |

目标仓库与分支核对（创建 PR 时手动选择）：

- 核心仓库：base repository 选 `Z-zjd/llama.cpp`，base 选 `master`，compare 选 `feature/dashboard`。
- 资料仓库：base repository 选 `Z-zjd/Qwen3-Inference-Optimization-Docs`，base 选 `main`，compare 选 `docs/dashboard`。

## 2. 已完成模块、改动文件与输入数据

### 2.1 核心仓库 `course-qwen/dashboard/`

| 文件/目录 | 内容 |
|---|---|
| `app.py`、`.streamlit/config.toml` | 离线平台入口、侧边栏导航、数据源切换、默认绑定 `127.0.0.1`、关闭统计上报与首次提示 |
| `requirements.txt`、`README.md` | 锁定依赖版本；安装、启动、环境变量、页面、口径、接口、索引、测速、测试与局限说明 |
| `services/errors.py`、`storage.py`、`paths.py`、`io_utils.py`、`stats.py` | 统一错误类型、数据目录只读访问、路径解析、JSON/CSV 读取容错、统计口径 |
| `services/quant.py`、`threads.py`、`backends.py`、`offload.py`、`kv.py`、`scale.py`、`preexperiment.py` | 六组正式实验与预实验解析、数据性质标记、原始行追溯 |
| `services/index.py` | SQLite 本地索引、来源哈希去重、更新替换、删除清理、筛选与 CSV 导出 |
| `services/optimizer_adapter.py` | 封装组员一 `optimizer.api.recommend`，校验请求/响应，隔离真实接口与模拟预览 |
| `services/monitor.py` | psutil 读取 CPU/内存，`nvidia-smi` 读取 GPU，缺失或失败时明确降级 |
| `services/runner.py` | 受控测速白名单、预检、输出目录隔离、缓存目录级跨会话/跨进程单任务锁、任务历史恢复、稳定随机 owner 与任务取消 |
| `views/` | 首页、六组实验、归档、推荐、监控、执行、预实验共 12 个页面 |
| `tests/` | 65 项 `unittest`，含 AppTest 页面测试 |

### 2.2 资料仓库

| 文件/目录 | 内容 |
|---|---|
| `platform/plan.md` | 任务边界、数据来源、页面导航线框、六组字段映射、完成标准与交付清单 |
| `platform/operation-manual.md` | 安装启动、页面操作、标准验收演示顺序、组长同机 RTX 4060 验证步骤、常见问题 |
| `report/dashboard/README.md` | 章节索引、截图索引、交付状态与 AI 说明 |
| `report/dashboard/01_platform_implementation.md` | 系统实现章节：结构、口径、索引、接口适配、监控、测速、测试、局限 |
| `report/dashboard/02_acceptance_record.md` | 实际验收记录：环境、命令、数值、错误路径、失败修复与待验证项 |
| `report/dashboard/03_handoff_and_commits.md` | 本文件：交接信息与建议提交 |
| `report/dashboard/screenshots/` | 13 张实际界面截图，均为中性演示路径，无个人隐私 |
| `slides/dashboard/slides_draft.md` | 答辩 PPT 草稿与现场演示脚本 |

### 2.3 输入数据及来源

- 六组正式归档：`data/quant-20261220-194812`、`data/threads-20261220-195526`、`data/backends-20261220-200541`、`data/offload-20261220-200939`、`data/kv-20261220-201622`、`data/scale-20261220-204428`。
- 预实验：`data/20261216-195346`，在平台中单列，不进入正式索引与六组统计。
- 数据来源均为资料仓库既有归档，只读解析；平台未修改 `data/`、`optimizer/` 或上游推理源码。

## 3. 安装、运行与测试情况

在同时包含两个仓库的父目录执行（PowerShell，路径为占位符）：

```powershell
$code = "llama.cpp"
$docs = "Qwen3-Inference-Optimization-Docs"
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install -r "$code/course-qwen/dashboard/requirements.txt"
$env:QWEN_DATA_ROOT = (Resolve-Path "$docs/data").Path
& $py -m unittest discover -s "$code/course-qwen/dashboard/tests" -v
& $py -m streamlit run "$code/course-qwen/dashboard/app.py" --server.address 127.0.0.1
```

实测结果：

- `pip install`：全部依赖已满足，退出码 0。
- `unittest`：`Ran 65 tests in 8.453s`，`OK`，覆盖六组数值、缺失/损坏数据、索引、接口契约、监控降级、受控执行（含跨会话/跨进程单任务锁、历史恢复与并发启动）与页面 AppTest。
- Streamlit：在独立 profile 下首次启动会遇到 Streamlit 自身的可选 `Email:` 询问，直接回车即可；追加 `--server.headless true` 可跳过；默认 `8501` 端口健康接口返回 `200 ok`，首页返回 `200`。截图阶段在 `8765` 端口启动并逐页检查，生成 13 张截图。

异常案例（均有测试与实际输出证据）：

- 推荐接口预算传入 `-1`、`True`、`1.0`、字符串 `"1400"`、缺失字段或多余字段，均返回 `INVALID_REQUEST`，不返回旧结果。
- 空数据目录返回 `DATA_MISSING`；复制 offload 数据并删掉 `runs.csv` 最后一行返回 `DATA_INVALID`。
- `optimizer` 不可导入时页面显示“真实接口（不可用）”，默认不展示共享样例；只有显式切到模拟预览才展示样例并禁用启动。
- 缺少 `runtime/llama-bench.exe`、`cuda124/llama-bench.exe` 或模型文件时，执行页显示逐条预检错误并禁用启动，不启动进程。

详见 `report/dashboard/02_acceptance_record.md`。

## 4. 对共享接口的影响

- 未修改组员一的 `optimizer/` 代码与返回契约，仅在 `services/optimizer_adapter.py` 中通过 `from optimizer.api import recommend` 调用。
- 适配层校验请求类型和返回字段：decode 预算 0 → CPU/ngl 0；1024 → CUDA/8；1380 → CUDA/20；1381/1400 → CUDA/24；prompt 1536 → CUDA/29；balanced 1400 → CUDA/24。
- 真实接口失败时清空上一次结果；接口不可用时默认停在不可用状态，不回退模拟样例；模拟样例仅用于显式预览且禁止启动。
- 合并最新 `master` 后，请组长与组员一复核 `optimizer.api.recommend` 的签名、目标/预算字段与返回字段是否仍一致，并重跑 65 项测试。

## 5. 组长在 RTX 4060 上执行的具体命令与预期

准备：按课程 README 将 `runtime/llama-bench.exe`、`cuda124/llama-bench.exe` 放到核心仓库 `llama.cpp` 同级的对应目录，模型放到 `gguf17/Q4_K_M.gguf` 与 `Qwen3-0.6B-Q8_0.gguf`（或设置 `QWEN_WORKSPACE_ROOT` 指向准备好的父目录）。

命令：

```powershell
$py = ".\.venv\Scripts\python.exe"
$env:QWEN_DATA_ROOT = (Resolve-Path "$docs/data").Path
& $py -m unittest discover -s "$code/course-qwen/dashboard/tests" -v
& $py -m streamlit run "$code/course-qwen/dashboard/app.py" --server.address 127.0.0.1 --server.headless true
```

预期输出与页面结果：

1. 自动化测试 65 项全部通过（约 8–10 s）。
2. 浏览器打开 `http://127.0.0.1:8501`，首页显示本机实时 CPU/内存/GPU（RTX 4060 Laptop 8 GB）。
3. 六组实验打开正常，核对：量化 CPU F16 12.05、Q4_K_M 36.51（3.03×）、体积节省 68.5%；线程输入峰值 16 线程 409.48、生成峰值 4 线程 39.05；后端 CUDA 相对 CPU 7.85×/1.69× 等。
4. 推荐页真实接口 decode 预算 1400 得到 CUDA、ngl = 24、pp256 = 2097.55、tg64 = 60.246、观测显存增量 1381，来源为 offload 归档。
5. 执行页选择 CPU 与 CUDA 后参数预览分别包含 `-dev none -ngl 0` 与 `-dev CUDA0 -ngl 24`，固定 `-p 256 -n 64 -r 3 -o json`；预检通过后显式点击启动，只生成一个 `<cache>/runs/job-…/` 目录，完成后状态为“已完成”、退出码 0。运行中在新标签页/新会话确认同一任务显示为运行中且重复启动被阻止，可取消本人任务；重启平台后确认历史任务恢复显示。
6. 断开 GPU 或模拟缺少 `nvidia-smi` 时，监控页显示“GPU 监控不可用”，其余归档页面仍可用。

真实 RTX 4060 上的测速结果在本轮本地环境因缺少运行包与权重未执行，属于待组长同机验证项；请勿把测试替身结果当作 RTX 4060 实测数据。

## 6. 报告章节、截图、局限与 AI 使用记录

- 报告章节：`report/dashboard/01_platform_implementation.md`；验收记录：`02_acceptance_record.md`；索引与状态：`report/dashboard/README.md`。
- 截图：`report/dashboard/screenshots/` 下 13 张（首页、六组实验、归档、推荐真实/模拟、监控、执行、预实验）。截图中均为中性演示路径，无个人账号、邮箱、学号或本机私人目录。
- 答辩材料：`slides/dashboard/slides_draft.md`（PPT 结构与现场演示脚本）。
- 已知局限：
  - 真实 RTX 4060 的 CPU/CUDA `llama-bench` 测速待组长同机验证；
  - 组员一接口基于当前克隆基线验证，合并最新主分支后需复核；
  - 平台仅本机单用户使用（随机本机 owner 标识不是账号体系）；若平台重启时任务进程已退出而无法取得退出码，会明确标记失败并附状态说明；
  - 模型聊天页与复杂实时曲线属于任务书增强项，本平台未实现，未额外扩展范围。
- AI 使用：代码、测试、文档初稿与截图脚本在 AI 编程助手辅助下完成；本人/组长需按第 3、5 节命令独立复跑，检查 `git status`、`git diff`、页面截图与文档数值后再提交。AI 未读取个人隐私目录，未修改全局配置；代码、测试与文档由 AI 辅助起草，经核对后按本人授权完成提交、推送与内部 PR。

## 7. 建议 Commit 序列与文件分组

任务书给出的 11 个提交节点如下，已按此分组完成全部提交、逐节点推送并创建内部 PR；每次只暂存已核对的组员二目录文件，未拆空提交。测试文件跨多个实验组，按文件归属随对应模块提交并在说明中注明。

| 序号 | 仓库 | 建议 Commit 信息 | 建议包含文件 | 验收依据 |
|---:|---|---|---|---|
| 1 | 资料 | `docs: 设计页面导航和六组数据字段映射` | `platform/plan.md` | 线框、数据字典 |
| 2 | 核心 | `feat: 建立离线平台入口和数据目录配置` | `app.py`、`.streamlit/config.toml`、`requirements.txt`、`README.md`、`services/__init__.py`、`errors.py`、`storage.py`、`paths.py`、`io_utils.py`、`stats.py`、`views/__init__.py`、`common.py`、`home.py` | 无显卡可启动 |
| 3 | 核心 | `feat: 解析量化、线程和后端实验` | `services/quant.py`、`threads.py`、`backends.py`、对应 `views/` 页面、`tests/_support.py` | 前三组数值测试 |
| 4 | 核心 | `feat: 解析卸载、KV 与规模实验` | `services/offload.py`、`kv.py`、`scale.py`、`preexperiment.py`、对应 `views/` 页面、`tests/test_acceptance.py`、`test_missing_and_invalid.py` | 后三组数值测试，可作首个内部 PR 节点 |
| 5 | 核心 | `feat: 实现实验索引、去重和 CSV 导出` | `services/index.py`、`views/archive.py`、`tests/test_index.py` | 重复导入计数不变 |
| 6 | 核心 | `feat: 增加六组对比图与原始记录追溯` | `views/quant.py`、`threads.py`、`backends.py`、`offload.py`、`kv.py`、`scale.py`、`archive.py` 中图表与筛选相关改动（若已在前述提交按最终版本提交，则本节点可与前项合并并在说明中注明） | 筛选联动，单位完整 |
| 7 | 核心 | `feat: 接入推荐接口并区分模拟和真实状态` | `services/optimizer_adapter.py`、`views/recommend.py`、`tests/test_optimizer_adapter.py`、`tests/test_pages.py` | 共享样例、预算边界和错误路径 |
| 8 | 核心 | `feat: 显示本机资源并支持无显卡降级` | `services/monitor.py`、`views/monitor.py`、`tests/test_monitor.py` | 断开 GPU 仍可查看归档 |
| 9 | 核心 | `feat: 实现受控测速、状态展示与任务取消` | `services/runner.py`、`views/runner.py`、`tests/test_runner.py` | 参数校验和无重复运行测试 |
| 10 | 资料 | `docs: 归档平台截图、使用手册与复现结果` | `platform/operation-manual.md`、`report/dashboard/README.md`、`report/dashboard/screenshots/` 下 13 张截图 | 实际截图与对应提交号 |
| 11 | 资料 | `docs: 编写系统实现章节及答辩演示草稿` | `report/dashboard/01_platform_implementation.md`、`02_acceptance_record.md`、`03_handoff_and_commits.md`、`slides/dashboard/slides_draft.md` | 章节、PPT 与演示脚本 |

提交前检查清单：

1. 两个仓库分别执行 `git status -sb` 与 `git diff --stat`，确认只包含本人允许目录内的文件。
2. 确认没有权重、运行包、`.venv`、缓存数据库、`.cache*`、`__pycache__`、日志、个人路径、姓名、邮箱、学号或账号信息进入暂存区。
3. 不提交 `data/`、`optimizer/`、上游源码改动；不修改既有作者，不强推主分支，不替组长提交上游 PR。
4. 提交后把关键提交号、PR 链接填入本文件第 1 节，并把实际同机验证结果补充到验收记录第 9 节；未验证前保持“待组长同机验证”标注。