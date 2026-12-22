# 组员二实施方案｜实验管理与可视化平台

本文为组员二任务的一页实施方案：明确本人任务、数据来源、页面导航与数据字典、完成标准和待组长提供的条件。平台代码位于核心仓库 `course-qwen/dashboard/`，原始数据始终只读。

## 1. 本人任务与边界

|范围|内容|
|---|---|
|交付 A：离线平台|Streamlit 入口、页面导航、数据源配置、归档分析、归档索引与 CSV 导出、六组实验页面与数据性质标识|
|交付 B：六组解析|quant、threads、backends、offload、kv、scale 六组只读解析与验收数值，预实验目录 `20261216-195346` 单列|
|交付 C：推荐、监控与执行|`services/optimizer_adapter.py` 适配共享接口；psutil/nvidia-smi 监控；受控单次 CPU/CUDA 测速与任务取消|
|交付 D：文档与截图|`platform/` 方案与操作手册、`report/dashboard/` 实现章节/验收记录/交接与建议 Commit、`slides/dashboard/` 答辩草稿，`report/dashboard/screenshots/` 实际界面截图|
|不做|不修改 `optimizer/`、上游推理源码或 `data/` 原始归档；不在界面重写推荐算法；不提交权重、运行包、虚拟环境、缓存数据库或日志；不做远程部署|

修改范围仅限：核心仓库 `course-qwen/dashboard/`；资料仓库 `platform/`、`report/dashboard/`、`slides/dashboard/`。

## 2. 数据来源与读取原则

- 数据源优先取环境变量 `QWEN_DATA_ROOT`（指向资料仓库 `data/`，不是其父目录）；页面侧边栏可手动输入其他本地目录并应用。
- 仅识别六组已知目录名（精确目录名优先，不存在时接受同前缀 `YYYYMMDD-HHMMSS` 的最新目录）。
- 直接解析 JSON/CSV，不执行旧脚本；字段通过严格表头与类型校验；缺失或损坏抛出带文件位置和恢复方法的错误，不显示为 0。
- 所有图表由解析结果动态生成，不在界面硬编码验收数值。

|实验|目录|主要读取与计算|关键验收点|
|---|---|---|---|
|实验一 量化精度与质量|`quant-20261220-194812`|`manifest.json` 字节；五档 `*-cpu.json`/`*-gpu.json` 按 `n_prompt`/`n_gen` 区分阶段取 `avg_ts`；GPU 实测后端为 Vulkan；小测 `*-quiz.json` 单独统计|CPU Q4_K_M tg64≈36.51，较 F16≈3.03×|
|实验二 CPU 多线程|`threads-20261220-195526`|`runs.csv` 13 行，排除 `run=13` 后六档各 2 轮；`validation/timings.csv` 按 A(8/8)、B(tb=16,t=4) 聚合|6 档；输入最快 16 线程、生成最快 4 线程；分阶段总耗时下降≈5.97%|
|实验三 三后端对比|`backends-20261220-200541`|`runs.csv` 9 行，每后端 3 轮；吞吐均值与样本 SD，显存中位数|CUDA pp256≈2532.71、tg64≈61.10；CPU 显存显示“—”|
|实验四 CUDA 卸载层数|`offload-20261220-200939`|`runs.csv` 18 行九档×两轮；pp/tg 均值；预算显存取 `delta_MiB` 两轮最大；`placement/nglXX.txt` 核对逐层放置|18 行 9 档；24 层显存增量 1381 MiB|
|实验五 上下文与 KV 缓存|`kv-20261220-201622`|`summary.csv` 21 行、`capacity.csv` 21 行；7 档长度×3 种 KV；容量验证单独成图|8448 槽位 F16 924.00、Q4_0 259.88 MiB|
|实验六 模型规模|`scale-20261220-204428`|`runs.csv` 18 行；同一 `size+round` 两条显存必须一致并只计一次；主目录与 `no-example/` 小测分开|1024 输入 decode≈115.29/55.47/25.83；`0.6B` 为字符串标签|
|环境预实验（单列）|`20261216-195346`|`cpu.json`、`gpu.json`、`README.md`|单列页面与首页卡片，不进入六组导航、索引和推荐计算|

## 3. 页面导航线框

```text
┌───────────────────────────┬──────────────────────────────────────────────────────────────┐
│ 实验平台导航              │ 顶层标题 + 数据性质徽标（归档实测 / 实时测量 / 模拟预览 / 缺失）│
│ ○ 首页 · 总览             ├──────────────────────────────────────────────────────────────┤
│ ○ 实验一 · 量化精度       │ 研究问题 → 关键结果 → 图表（Plotly 可缩放）→ 数据表          │
│ ○ 实验二 · CPU 多线程     │ → 原始记录/逐题明细 → 限制 → 来源（只读路径）                │
│ ○ 实验三 · 三后端对比     │                                                              │
│ ○ 实验四 · CUDA 卸载层数  │  归档分析页（实验一~六）仅依赖只读文件，无 GPU/模型/optimizer │
│ ○ 实验五 · 上下文与 KV    │  也可打开。                                                  │
│ ○ 实验六 · 模型规模       │                                                              │
│ ○ 归档索引与导出          ├──────────────────────────────────────────────────────────────┤
│ ○ 参数推荐（实验四）      │ 归档索引：筛选(实验/模型/后端/关键词) → 记录表 → CSV 导出    │
│ ○ 本机监控                │ → 最多 4 条对照 → 单条原始记录 JSON                          │
│ ○ 执行任务（受控测速）    ├──────────────────────────────────────────────────────────────┤
│ ○ 预实验（单列）          │ 参数推荐：模式(真实接口/模拟预览) → 目标+预算 → 结果/错误    │
│ ───────────────────────── ├──────────────────────────────────────────────────────────────┤
│ 数据源（只读）            │ 本机监控：超时/刷新间隔/自动刷新 → CPU/内存 → GPU 或降级提示 │
│ [本地数据目录________]    ├──────────────────────────────────────────────────────────────┤
│ [应用数据目录] [恢复默认] │ 执行任务：参数选择 → 参数预览与预检 → 显式启动 → 本人任务列表 │
│ 当前数据源：……            │ 与取消按钮（默认不启动）                                     │
│ 仅绑定 127.0.0.1          └──────────────────────────────────────────────────────────────┘
└───────────────────────────┴──────────────────────────────────────────────────────────────┘
```

### 数据性质与降级规则

|标识|含义|降级/禁止规则|
|---|---|---|
|🟦 归档实测|来自资料仓库六组原始数据的只读重算|缺失或损坏时显示错误原因、文件位置、恢复方法，不显示 0|
|🟩 实时测量|本机 psutil / nvidia-smi|`nvidia-smi` 缺失、超时、非零退出、空输出或解析失败时显示“GPU 监控不可用”，GPU 区不填 0|
|🟨 模拟预览|任务书共享样例，仅用于联调界面|必须用户显式选择后展示；标注“非实时推荐”；启动按钮禁用；真实调用失败不回退模拟|
|⬜ 缺失值|文件或目录不存在|保留其余实验正常显示；预实验缺失不影响六组正式实验|

## 4. 数据字典

### 4.1 本地索引（SQLite，`runs` 表）

|字段|类型|说明|
|---|---|---|
|`id`|INTEGER PRIMARY KEY AUTOINCREMENT|本地记录号，用于页面选择与对照|
|`unique_key`|TEXT NOT NULL UNIQUE|`sha256(相对路径 \| 文件哈希 \| 记录编号)`|
|`experiment`|TEXT|`quant` / `threads` / `backends` / `offload` / `kv` / `scale`|
|`model`|TEXT|如 `Qwen3-1.7B`、`Qwen3-0.6B`、`Qwen3-4B`|
|`backend`|TEXT|`cpu` / `vulkan` / `cuda`|
|`config_json`|TEXT|该条记录的配置字段 JSON（精度/阶段/轮次/线程/ngl/tokens/kv 等）|
|`metrics_json`|TEXT|该条记录的指标字段 JSON（avg_ts、pp256、tg64、delta_MiB、kv_MiB 等）|
|`source`|TEXT|相对数据源根目录的来源文件路径|
|`round`|INTEGER NULL|可解析时的轮次，无轮次为 NULL|
|`record_no`|INTEGER|来源文件内记录序号（从 0 开始）|
|`file_hash`|TEXT|来源文件 SHA-256|
|`relative_path`|TEXT|同 `source`，相对路径|
|`imported_at`|TEXT|ISO 8601 本地时区导入时间|

`meta` 表保存 `data_root` 与 `last_sync`。索引记录共 120 条：quant 20、threads 13、backends 9、offload 18、kv 42（summary 21 + capacity 21）、scale 18。CSV 导出列为 `unique_key, experiment, model, backend, round, source, record_no, config_json, metrics_json`，编码 `utf-8-sig`。

同步策略：按 `source` 比较 `file_hash` 与当前记录条数——文件未变则跳过；文件变化则删除该来源旧记录后重插，`unique_key` 随文件哈希变化；源文件删除后清除陈旧来源；`data_root` 变化时清空重建。索引库位于 `QWEN_DASHBOARD_CACHE_DIR`（默认 Windows `%LOCALAPPDATA%/qwen3-dashboard`，其他系统 `~/.cache/qwen3-dashboard`），不写归档目录。

### 4.2 共享推荐接口 v1

|方向|字段|规则|
|---|---|---|
|请求|`version`|整数 `1`|
|请求|`objective`|`prompt` / `decode` / `balanced`|
|请求|`budget_mib`|非负整数，允许 0；拒绝负数、布尔、浮点、字符串、缺字段、未知字段|
|响应（成功）|`version, ok, config, metrics, source, reason`|同任务书成功样例；`config` 含 model/weight/backend/threads/ngl；`metrics` 含 pp256/tg64/gpu_delta_mib|
|响应（失败）|`version, ok, error{code,message}`|错误码 `INVALID_REQUEST` / `DATA_MISSING` / `DATA_INVALID`；模块不可用由适配层单独报 `OPTIMIZER_UNAVAILABLE`|

调用方式：`services/optimizer_adapter.py` 进程内调用 `from optimizer.api import recommend`，不联网、不运行命令、不写文件。数据口径按 ngl 分组：pp256/tg64 两轮均值，显存取 `delta_MiB` 两轮最大；0 层按 CPU 备选（backend=cpu、gpu_delta_mib=0 为预算约定，原始整卡波动保留）；先用 ≤ 预算过滤，再按目标降序、平局优先更小显存、再选较少层；balanced 分母为过滤前全集。`reason`/`message` 仅展示，不参与解析。

### 4.3 受控测速登记表

|项|登记值|
|---|---|
|脚本|`cpu` → `runtime/llama-bench.exe`（`-dev none`）；`cuda` → `cuda124/llama-bench.exe`（`-dev CUDA0`）|
|模型|`Qwen3-1.7B Q4_K_M` → `gguf17/Q4_K_M.gguf`；`Qwen3-0.6B Q8_0` → `Qwen3-0.6B-Q8_0.gguf`|
|线程 `-t`|1、2、4、8、12、16|
|卸载层数 `-ngl`|CPU 固定 0；CUDA 4、8、12、16、20、24、28、29|
|固定参数|`-p 256 -n 64 -r 3 -o json`|
|执行约束|参数列表、`shell=False`、`stdin=DEVNULL`、输出写 `<cache>/runs/job-<时间戳>-<8位随机>/`；`<cache>/runs/.state.lock` 与各任务 `job.json` 保存跨会话/跨进程单任务锁和任务历史；随机本机标识存 `<cache>/runner_owner`（无个人信息），仅本人可取消；默认不启动|

### 4.4 环境变量

|变量|含义|
|---|---|
|`QWEN_DATA_ROOT`|资料仓库 `data/` 根目录|
|`QWEN_DASHBOARD_CACHE_DIR`|本地索引与测速输出缓存目录|
|`QWEN_WORKSPACE_ROOT`|执行页预检的可执行文件与模型权重父目录；默认核心仓库 `llama.cpp` 的父目录|

## 5. 完成标准

1. 干净虚拟环境安装 `course-qwen/dashboard/requirements.txt`（实测版本写入清单），`python -m unittest discover -s course-qwen/dashboard/tests -v` 全通过，`python -m streamlit run course-qwen/dashboard/app.py --server.address 127.0.0.1` 可在无 GPU、无权重环境启动。
2. 六组页面均含研究问题、关键结果、动态图表、表格、来源与限制；三个验收数值可核对（quant 36.51/3.03×、threads 5.97%/16/4 线程、backends 2532.71/61.10、offload 24 层 1381 MiB、kv 8448 槽位 F16 924/Q4_0 259.88、scale 1024 输入 115.29/55.47/25.83）。
3. 预实验单列且不入索引；缺失单组其余照常；缺文件、空数据、无效预算、无模型都有可读提示与恢复建议。
4. 索引首次 120 条，重复导入不增行；源文件更新替换对应记录，CSV 为 `utf-8-sig`。
5. 推荐真实接口成功样例与边界、非法请求、缺失/损坏数据、模块不可用均按契约处理；模拟预览显式标注且禁用启动；失败后不显示上一次成功结果。
6. 监控无驱动时显示“GPU 监控不可用”；执行页默认不启动、预检缺失文件禁用启动、参数校验/重复启动阻止/取消本人任务通过自动化测试；单任务锁与任务历史跨标签页、新会话和平台重启生效，并通过跨会话/跨进程测试；实际 RTX 4060 测速待组长同机验证。
7. 交付 13 张实际界面截图、操作手册、实现章节、验收记录、答辩草稿与建议 Commit 清单。

## 6. 待组长提供或确认的条件

- 确认组员一 `optimizer.api.recommend` 已合并到最新 `master` 并与本平台 `services/optimizer_adapter.py` 的共享样例、预算边界一致（当前本地工作区已可导入并实测通过，合并后仍需复核）。
- 在同机 RTX 4060 环境提供运行包与权重：`runtime/llama-bench.exe`（CPU 测速）与 `cuda124/llama-bench.exe`、`gguf17/Q4_K_M.gguf`（或 `Qwen3-0.6B-Q8_0.gguf`），执行页同机验证命令与预期输出见操作手册与验收记录。
- 审核截图与报告章节，提交后回填实际提交号与内部 PR 链接；实际同机测速结果回填至验收记录的“待验证”栏。
- 按实际讨论在报告中确认算法/理论结论归属；本模块不代替组员一确认推荐算法理论结果。

## 7. 交付物清单

|路径|内容|
|---|---|
|`course-qwen/dashboard/app.py`、`views/`、`services/`、`tests/`、`requirements.txt`、`README.md`|离线平台与 65 项测试|
|`platform/plan.md`|本方案：任务、导航线框、数据字典、完成标准、待组长条件|
|`platform/operation-manual.md`|安装、运行、页面操作、异常处理、演示步骤与同机验证|
|`report/dashboard/README.md`|章节索引与交付说明|
|`report/dashboard/01_platform_implementation.md`|系统实现章节|
|`report/dashboard/02_acceptance_record.md`|本机验收命令、结果、失败/修复与待验证项|
|`report/dashboard/03_handoff_and_commits.md`|交接模板内容、建议 Commit 与文件分组|
|`report/dashboard/screenshots/*.png`|13 张实际界面截图（首页、六组实验、归档、推荐真实/模拟、监控、执行、预实验）|
|`slides/dashboard/slides_draft.md`|答辩 PPT 草稿与现场演示脚本|

## 8. AI 辅助与核验方式

开发过程使用 AI 编程助手辅助完成代码起草、测试用例编写、文档与截图脚本整理。核验方式为：逐项运行 `unittest`（含 Streamlit AppTest 页面测试）、实际启动 Streamlit 并逐页检查、对照原始归档文件核对页面数值与错误路径。报告与提交由本人检查 `git status`、`git diff` 与测试输出后完成；实际 RTX 4060 测速与合并后的最终联调保留为待验证，不提前填写结果。