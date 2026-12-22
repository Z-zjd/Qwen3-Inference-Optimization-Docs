# 第 X 章 离线实验管理与可视化平台实现

> 本章为组员二交付的报告章节草稿，供组长总装。平台代码位于核心仓库 `course-qwen/dashboard/`，只读解析资料仓库 `data/` 六组归档数据；不修改 `optimizer/`、上游推理源码与原始数据。

## 1. 模块目标与设计约束

课程项目需要在同一台 8 GB 独显笔记本上比较量化精度、CPU 线程数、异构后端、CUDA 卸载层数、KV 缓存精度和模型规模的影响。六组实验已经由组长归档，但原始数据分散在目录、CSV、JSON 与逐层运行日志中，直接阅读难以横向比较，也不便于复现实验口径。本模块的目标是把归档数据转化为可追溯、可筛选、可对照的本机实验平台，并在不依赖 GPU、权重或组员一实现的前提下完成第一项离线交付。

设计遵循以下约束：

- **离线优先、只读解析**：所有图表与表格由 `services/` 直接解析 JSON/CSV 动态生成，界面不硬编码验收数值，不执行旧脚本，不写回归档目录。
- **数据性质显式区分**：归档实测、实时测量、模拟预览、缺失值分别用统一徽标与文字标注；缺失和故障不显示为 0，模拟样例不冒充实时推荐。
- **边界独立**：归档分析独立于 GPU、模型、数据库与 `optimizer`；共享推荐接口只在进程内 Python 调用；执行页只登记白名单脚本、模型和枚举值，默认不启动任何进程。
- **本地与安全**：仅绑定 `127.0.0.1`；索引库、测速输出与日志只写用户本地缓存目录；不提供任意命令输入框；不在界面重写推荐算法。
- **可复现**：依赖版本固定在 `requirements.txt`，业务逻辑与 UI 分离，测试覆盖六组验收数值、异常路径、索引幂等与页面渲染。

## 2. 系统总体结构

平台采用“入口与导航—页面视图—服务层—只读归档/本地缓存”的分层结构：

```text
app.py（Streamlit 入口、侧边栏导航、数据源切换、页面分发）
   │
   ├── views/        12 个页面：首页、六组实验、归档索引、参数推荐、本机监控、执行任务、预实验
   │      └── common.py：导航常量、数据性质徽标、错误展示、图表与表格样式
   │
   └── services/     无 Streamlit 依赖的业务与数据层
          ├── paths.py / errors.py / io_utils.py / stats.py / storage.py
          ├── quant.py / threads.py / backends.py / offload.py / kv.py / scale.py / preexperiment.py
          ├── index.py               （SQLite 本地索引与 CSV 导出）
          ├── optimizer_adapter.py   （组员一共享接口适配）
          ├── monitor.py             （psutil + nvidia-smi）
          └── runner.py              （受控单次测速 JobManager）
```

服务层可独立于 Streamlit 运行，便于单元测试与后续复用；页面层只负责参数收集、展示与状态隔离。核心文件职责如下：

|文件/目录|职责|
|---|---|
|`app.py`|页面配置、侧边栏导航、URL `?page=` 同步、数据源覆盖/恢复默认、页面分发|
|`views/common.py`|12 项导航与页面映射、四类数据性质徽标、`require_root`、错误位置与恢复提示、Plotly 统一样式、表格展示|
|`services/errors.py`|`DashboardDataError` 基类及 `DataMissing` / `DataInvalid`，携带 `message`、`path`、`hint`（默认恢复提示）|
|`services/paths.py`|六组固定目录名与前缀匹配、`resolve_data_root`（显式→`QWEN_DATA_ROOT`→仓库相对位置）、`discover_*`、`scan_experiments`、预实验单列常量|
|`services/io_utils.py`|UTF-8（含 BOM）文本读取、JSON 严格解析、CSV 表头精确校验、整数/浮点/正数/非负数解析|
|`services/storage.py`|`default_cache_dir()`：读取 `QWEN_DASHBOARD_CACHE_DIR`，否则 Windows `%LOCALAPPDATA%/qwen3-dashboard`、其他系统 `~/.cache/qwen3-dashboard`|
|`services/index.py`|SQLite `runs`/`meta` 表、文件哈希增量同步、筛选、对照、单条记录、UTF-8（BOM）CSV 导出|
|`services/optimizer_adapter.py`|共享接口导入与调用、错误码修复建议、显式模拟样例（副本）、不回退真实失败|
|`services/monitor.py`|psutil CPU/内存、`nvidia-smi` GPU 查询与超时/错误降级|
|`services/runner.py`|脚本/模型/枚举登记、参数校验、命令预览预检、缓存目录级单任务锁、任务历史恢复与取消|
|`tests/`|65 项 unittest：六组数值、异常路径、索引、接口适配、监控降级、执行器（含跨会话/跨进程锁与历史恢复）与 Streamlit AppTest 页面测试|

数据源解析顺序为：显式传入路径 → 环境变量 `QWEN_DATA_ROOT` → 从代码位置及当前工作目录向上查找 `Qwen3-Inference-Optimization-Docs/data` 或 `data`。页面侧边栏也支持手动输入本地数据目录并应用；该路径仅保存在当前 Streamlit 会话状态中，不写任何配置文件。

## 3. 六组归档解析与口径实现

六组解析均遵循“目录发现 → 文件存在性检查 → 表头/结构校验 → 数值合法性校验 → 口径聚合 → 保留来源与原始行”的流程。若目录、文件或字段不符合要求，服务层抛出携带路径和恢复建议的异常，由页面渲染为“数据不可用 + 文件位置 + 恢复方法”。各组实现要点：

|实验|服务模块|实现口径与关键处理|
|---|---|---|
|实验一 量化精度与质量|`services/quant.py`|读取 `manifest.json` 五档 `bytes` 与 `sha256`；对每档 CPU/GPU 文件按 `n_prompt`/`n_gen` 区分输入与生成阶段并取 `avg_ts`；校验阶段不重复、非正/非有限数值报错；GPU 实际后端标注为 Vulkan（读取 `backends`/`devices` 字段）；相对 F16 计算吞吐加速与字节节省；小测独立解析 16 题并统计 `correct`，不参与速度聚合|
|实验二 CPU 多线程|`services/threads.py`|校验 `runs.csv` 13 行与唯一 `run`；排除末次 8 线程漂移复测 `run=13`，六档各聚合 2 轮均值与样本标准差（ddof=1）；独立验证 `validation/timings.csv` 6 行按 A(8/8)、B(tb=16,t=4) 分组，校验返回配置并计算提示/解码/合计均值、下降百分比与 stdout SHA-256 一致性|
|实验三 三后端对比|`services/backends.py`|校验 9 行（3 后端 × 3 轮）与轮次唯一性；吞吐取三轮均值与样本标准差；显存取中位数；CPU 显存中位数置 `None`，页面显示“—”，同时保留原始 `gpu_delta_raw_median/min/max`；计算相对 CPU 加速|
|实验四 CUDA 卸载层数|`services/offload.py`|校验 18 行九档（0/4/8/12/16/20/24/28/29）× 两轮，逐行校验 `round`、`ngl`、非法数值及 `mapped_repeating + output = ngl`；按 ngl 聚合 pp/tg 均值、SD、两轮最大 `delta_MiB`、`buffer_MiB` 最大与峰值温度；0 层按 CPU 备选，预算口径显存记 0，原始整卡波动保留；解析 `placement/nglXX.txt` 统计 CUDA0/CPU 层号并校验与 ngl 一致|
|实验五 上下文与 KV 缓存|`services/kv.py`|校验 `summary.csv` 与 `capacity.csv` 各 21 行，覆盖 7 档长度 × 3 种 KV（f16/q8_0/q4_0）全部组合且无重复；校验非负/正数；从 `capacity.csv` 中筛选 `allocated_cells=8448` 的三种格式计算相对 F16 节省百分比；流式汇总与容量核验分别保存与展示|
|实验六 模型规模|`services/scale.py`|校验 18 行（3 规模 × 3 轮 × 2 长度）；规模标签按字符串 `0.6B/1.7B/4B` 处理（不转浮点）；同一 `size+round` 的 256/1024 两条记录必须显存一致，按会话只计一次后再取三轮中位数，避免重复计显存；主目录与 `no-example/` 各解析 16 题并分开统计|
|环境预实验（单列）|`services/preexperiment.py`|只识别目录 `20261216-195346`，解析 `cpu.json`/`gpu.json` 两阶段 `avg_ts` 与 `README.md`；不进入六组 `EXPERIMENTS` 列表、导航与索引|

缺失与损坏处理方面，`read_csv_records` 要求表头与期望列完全一致并跳过全空行，行内列数不符或非法数字均抛出 `DataInvalid`；`read_json` 将解析失败转为带行列信息的 `DataInvalid`。页面 `render_data_error` 统一显示错误消息、文件位置与默认恢复提示。对于只缺少一组实验的数据目录，`scan_experiments` 仍列出六组并标记存在性，其余页面照常打开。

## 4. 页面组织与数据性质区分

入口侧边栏包含 12 个页面：首页、六个正式实验、归档索引与导出、参数推荐（实验四）、本机监控、执行任务（受控测速）、预实验（单列）。页面通过 `common.page_header(title, badge, subtitle)` 在标题下方固定展示数据性质：

- **🟦 归档实测（只读）**：实验一至六、归档索引、预实验；
- **🟩 实时测量（本机）**：本机监控、首页设备环境；
- **🟨 模拟预览（共享样例，非实测、非实时推荐）**：参数推荐页显式切换后的模拟状态；
- **⬜ 缺失值**：目录缺失、文件损坏、GPU 不可用或执行页预检未通过时以警告/错误说明展示。

首页首屏给出项目名称、数据源路径、四类数据性质图例、六个实验入口卡片（含发现状态与实际/预期路径）、预实验单列卡片、四个平台功能入口以及 psutil/nvidia-smi 探得的本机设备环境。即使没有 GPU 或数据源缺失，首页仍可渲染并给出路径或提示。对应截图见 [screenshots/home.png](screenshots/home.png)。

六个实验页统一按照“研究问题 → 关键结果 → 图表（由原始数据动态生成、可缩放）→ 数据表 → 原始记录/逐题明细 → 限制 → 来源”组织：

- **实验一**：五档精度 × 两阶段吞吐柱状图（CPU/Vulkan 分组）、量化文件大小、16 题小测答对数三组图；汇总表单位完整（token/s、SD、文件 MiB、节省百分比、加速比）；小测通过下拉框单独查看某档 16 题的题面、标准答案、模型输出与判定，避免把样本质量与吞吐混为一个结论。见 [screenshots/quant.png](screenshots/quant.png)。
- **实验二**：输入处理与逐词生成的六档折线带误差棒并标出最快线程竖线；独立验证用分组柱状图展示三次平均提示/解码/合计耗时；验证表逐行列出 A/B 六次记录与 SHA，说明仅排除 `run=13` 后的六档结果用于结论。见 [screenshots/threads.png](screenshots/threads.png)。
- **实验三**：三后端并列柱状图展示 pp256、tg64 与显存增量中位数；CPU 显存显示“—”，并注明 CPU 组使用 Vulkan 发行包的 CPU 路径，整卡显存波动不代表 GPU 卸载。见 [screenshots/backends.png](screenshots/backends.png)。
- **实验四**：双轴图同时展示 pp256 柱状（左轴）与 tg64 折线（右轴），单独柱状图展示两轮观测显存最大增量（0 层按 0 MiB 预算、原文标注原始波动 11.5 MiB）；九档聚合表包含 buffer_MiB（注明非实测峰值）；逐层核对表列出 `reported_repeating`、`mapped_repeating`、`output`、CUDA0/CPU 层数与一致性，并可下拉查看每档 placement 日志。见 [screenshots/offload.png](screenshots/offload.png)。
- **实验五**：流式汇总用三个标签页展示首 token 延迟、输入处理与生成吞吐随输入长度（对数刻度）的曲线与误差棒；`capacity.csv` 的独立窗口容量核验单独成图；下方两个标签页分别展示 21 行流式汇总与 21 行容量表，强调合成 token ID 流式测试不能评价回答质量。见 [screenshots/kv.png](screenshots/kv.png)。
- **实验六**：柱状图展示 256/1024 两档输入的生成吞吐（带误差棒）与显存中位数；汇总表列出三轮均值与 SD；显存口径核对表按轮展示每个 size+round 只计一次后的中位数；提示敏感性补测用原提示与 no-example 对照图及表格展示严格通过数，三个规模的逐题回答折叠区分开。见 [screenshots/scale.png](screenshots/scale.png)。

环境预实验页仅展示目录 `20261216-195346` 的 Qwen3-0.6B Q8_0 CPU/Vulkan 两行预实验数据、独立柱状图与限制说明，醒目声明不计入六组正式实验；见 [screenshots/preexperiment.png](screenshots/preexperiment.png)。

## 5. 本地 SQLite 索引与导出

索引是只读归档之上的本地派生数据，写入 `QWEN_DASHBOARD_CACHE_DIR/index.sqlite3`，不写资料仓库。`runs` 表字段为：

`id, unique_key, experiment, model, backend, config_json, metrics_json, source, round, record_no, file_hash, relative_path, imported_at`，另有 `meta` 表保存 `data_root` 与 `last_sync`。

记录规范化来源为六组性能文件：quant 十个测量 JSON（5 精度 × 2 后端 × 2 条 = 20 条）、threads `runs.csv`（13 条，保留 `excluded_drift_check` 标记）、backends `runs.csv`（9 条）、offload `runs.csv`（18 条）、kv `summary.csv` 与 `capacity.csv`（42 条）、scale `runs.csv`（18 条），共 120 条。预实验、逐题 JSON 与 placement 文本不进入索引。

增量同步算法如下：

1. 读取当前数据源下全部可索引来源文件；缺失的实验记入 `missing_experiments`，单个文件解析失败记入 `errors` 并跳过该来源，其余继续。
2. 若 `meta.data_root` 与当前数据源路径不同，清空旧记录并更新 `data_root`，避免不同数据源的相对路径冲突。
3. 对每个来源文件计算 SHA-256，并查询该 `source` 已有行数与文件哈希：若哈希一致且行数等于当前解析条数，标记为 `unchanged_sources` 并跳过。
4. 若来源曾存在记录但哈希或条数变化，先删除该 `source` 旧记录，再以 `unique_key = sha256(f"{相对路径}|{文件哈希}|{记录编号}")` 插入新记录，并计入 `replaced_sources`。
5. 删除数据库中已不存在于当前来源集合的陈旧 `source` 记录，计入 `removed`；更新 `last_sync` 后返回统计。

因此重复导入相同数据不会增加行数；源文件内容更新会替换整个来源的旧记录（旧唯一键不再存在）；源文件删除会清理陈旧记录。所有写操作在本地 SQLite 连接中完成，原始归档目录只读。实际数据首次同步 `total=120`、`inserted=120`；第二次同步 `inserted=0`、`unchanged_sources=16`、`total=120`。

归档页面首次进入自动同步并显示统计，提供按实验/模型/后端与关键词筛选、最多 4 条并排对照、单条原始 JSON 查看以及 `utf-8-sig`（含 BOM）CSV 导出；导出列为 `unique_key, experiment, model, backend, round, source, record_no, config_json, metrics_json`。见 [screenshots/archive.png](screenshots/archive.png)。

## 6. 共享推荐接口适配

`services/optimizer_adapter.py` 封装组员一提供的 `recommend(request: dict, *, data_root: Path) -> dict`。真实模式只做进程内 Python 调用，不需要网络、GPU 或 SQLite；导入失败时先尝试 `from optimizer.api import recommend`，若 `PYTHONPATH` 未包含 `course-qwen`，则把 dashboard 同级的 `course-qwen` 插入 `sys.path` 后重试一次。

适配层返回统一信封 `{mode, ok, result, error, suggestion}`，其中 `mode` 为 `real` / `unavailable`；模拟样例 `simulation_payload()` 只在显式请求时返回共享样例的深拷贝，带 `label="模拟预览（共享样例，非实时推荐）"`。关键行为：

- **请求构造与展示**：界面固定 `version=1`，`objective` 下拉为 `prompt/decode/balanced`，`budget_mib` 为非负整数步进控件；结果区域显示本次请求的目标与预算、推荐层数、pp256、tg64、观测显存增量、完整推荐配置、原因、数据来源与口径说明。
- **边界与错误处理**：成功返回透传原响应；失败返回 `INVALID_REQUEST` / `DATA_MISSING` / `DATA_INVALID` 的错误码、message 与修复建议；无法导入模块时返回 `OPTIMIZER_UNAVAILABLE`。适配层不会在真实调用失败时改用模拟样例。
- **防旧结果**：每次成功或失败结果都与发起时的请求对象一起存入会话状态；若用户随后更改目标或预算但未重新点击按钮，页面只显示“输入已变更，请重新点击”，不展示与当前输入不一致的旧结果；新的失败调用会覆盖旧成功结果。
- **显式模拟与禁用启动**：只有用户在单选框显式选择“模拟预览（共享样例）”后，页面才展示请求/响应样例、黄色非实测提示与禁用启动按钮；若模块不可用，默认停在“真实接口（不可用）”说明页，不自动展示样例，切到模拟预览后同样禁用启动。
- **结果衔接受控测速**：真实成功结果的模型/权重、后端、线程与 ngl 可带入执行页参数选择，但执行页仍需再次显式点击启动。

真实与模拟界面分别见 [screenshots/recommend-real.png](screenshots/recommend-real.png) 与 [screenshots/recommend-simulated.png](screenshots/recommend-simulated.png)。

## 7. 本机资源监控

`services/monitor.py` 的 `collect_system()` 使用 psutil 读取 CPU 使用率（0.15 s 采样）、逻辑/物理核心数、内存总量/已用/可用/百分比，并换算为 MiB；`collect_gpu(timeout)` 以固定参数列表调用：

```text
nvidia-smi --query-gpu=name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader,nounits
```

`subprocess.run(..., capture_output=True, text=True, timeout=timeout, check=False)` 捕获异常：`FileNotFoundError`、`TimeoutExpired`、`OSError`、非零退出码、空输出、字段数不足或数值解析失败均返回 `{"available": False, "gpus": [], "message": "GPU 监控不可用：…"}`，不构造任何 0 值 GPU 指标；温度字段为 `N/A` 等非数值时设为 `None`，页面显示“不可用”。监控页提供超时（默认 3 秒）、刷新间隔（2/5/10/30 秒）、自动刷新（`st.fragment(run_every=...)`）与手动“刷新一次”控件，GPU 采集只在本机进行，不写归档或数据库。见 [screenshots/monitor.png](screenshots/monitor.png)。异常分支通过注入假 runner 的单元测试覆盖，不依赖本机驱动状态。

## 8. 受控单次测速执行

执行层采用“登记—校验—预览—预检—显式启动—单任务管理”的结构，核心安全边界如下：

1. **白名单登记**：`DEFAULT_REGISTRY` 只登记 CPU（`runtime/llama-bench.exe`，`-dev none`）与 CUDA（`cuda124/llama-bench.exe`，`-dev CUDA0`）两个脚本；模型仅登记 `Qwen3-1.7B Q4_K_M → gguf17/Q4_K_M.gguf` 与 `Qwen3-0.6B Q8_0 → Qwen3-0.6B-Q8_0.gguf`；线程枚举 `(1,2,4,8,12,16)`；CUDA ngl 枚举 `(4,8,12,16,20,24,28,29)`，CPU 固定 ngl=0。
2. **参数校验**：`validate_spec` 拒绝缺失字段、未知字段、非字典、未知后端/模型、非法线程/ngl、布尔与浮点等；页面没有任意命令文本框。
3. **预览与预检**：`build_preview` 只生成参数列表、工作目录、输出基目录与问题列表，不创建目录、不启动进程；缺失可执行文件或模型文件时给出具体路径与准备提示，页面禁用启动按钮。固定参数 `-p 256 -n 64 -r 3 -o json` 与用户选择项统一组装为参数列表。
4. **显式启动与全局单任务锁**：`JobManager.start(spec, owner)` 在 `<cache>/runs/.state.lock` 上组合“进程内线程锁 + 操作系统文件锁”（Windows `msvcrt` / POSIX `fcntl`）形成跨线程、跨进程互斥临界区；进入临界区后先读取全部 `runs/job-*/job.json` 并核对运行中任务（PID + 进程创建时间），存在运行中任务即抛出带“阻止重复启动”说明的错误。预检不通过直接拒绝且不创建目录；通过后创建隔离输出目录 `<cache>/runs/job-<YYYYMMDD-HHMMSS>-<8位随机>/`，以 `subprocess.Popen(参数列表, cwd=工作目录, shell=False, stdin=subprocess.DEVNULL, stdout=log, stderr=STDOUT)` 启动，并用临时文件 + `os.replace` 原子写入 `job.json`（含 owner、spec、command、status、pid、pid_create_time、server_pid 等）；启动或元数据写入失败会终止子进程并清理本次任务目录。
5. **页面会话共享与“本人”标识**：`views/runner.py` 按缓存目录路径在 Streamlit 服务进程内共享同一个 `JobManager`，保留 `Popen` 句柄以回收退出码；页面首次进入执行页时在 `<cache>/runner_owner` 原子创建随机 `local-<32位十六进制>` 标识（不含姓名、账号等个人信息），后续新标签页、新会话与重启均读取同一标识，因此“本人启动的任务”可跨会话查看和取消。
6. **状态、历史恢复与取消**：`_refresh` 从 `job.json` 恢复历史任务并回收状态：自己的子进程由 `Popen.poll()` 更新 `completed/failed`；无本地句柄的运行中任务按 PID 与创建时间判断存活，若启动它的另一个服务进程仍存活则保持“运行中”由该进程回收退出码，若进程已退出且无法取得退出码则标记为失败并附 `status_note` 说明，不伪造成完成。`list_jobs(owner)` 返回当前本机 owner 的历史任务与日志末尾；`cancel(job_id, owner)` 先校验任务存在与 owner 一致，持有本地句柄时直接 terminate/kill，跨会话取消时通过 `psutil` 按 PID + 创建时间终止，等待 3 秒未退出再 kill，状态置为 `cancelled` 并持久化 `job.json`，原会话管理器不会将已取消任务覆盖成失败。`snapshot` 提供日志末尾用于页面展示。
7. **输出隔离**：测速目录、日志与元数据只写本地缓存目录，不写归档；默认工作目录由 `QWEN_WORKSPACE_ROOT` 或核心仓库父目录决定；课程仓库不提交权重与运行包。

执行页默认状态见 [screenshots/runner.png](screenshots/runner.png)：本机无运行包/权重时显示完整参数预览、两条预检未通过原因与禁用启动按钮，任务列表为空。实际 llama-bench 执行与 RTX 4060 性能结果属于待组长同机验证项，未在本机声称完成。

## 9. 测试与质量保障

测试套件共 65 项 `unittest`，覆盖服务逻辑与页面渲染：

|测试文件|数量|覆盖内容|
|---|---:|---|
|`tests/test_acceptance.py`|19|六组关键验收数值、预实验单列、目录扫描与口径细节（如 `run=13` 排除、显存只计一次、0 层 CPU 约定、placement 一致）|
|`tests/test_missing_and_invalid.py`|9|空目录缺全部数据、仅含单组实验、缺行、重复轮次、`mapped+output≠ngl`、`run=13` 缺失、损坏 JSON、缺少 `no-example/`、非法 KV 值|
|`tests/test_index.py`|4|120 条首次同步、重复同步幂等、来源哈希更新替换、陈旧来源删除、不写数据目录、多条件筛选、`records_by_ids`、CSV BOM 与列校验、重建索引|
|`tests/test_optimizer_adapter.py`|7|共享样例副本隔离、真实接口 0/1024/1380/1381/1400/1536 MiB 与三目标、非法请求集合、`DATA_MISSING` / `DATA_INVALID` / `OPTIMIZER_UNAVAILABLE` 不静默回退、建议文案|
|`tests/test_monitor.py`|8|psutil 系统指标、GPU 解析成功、`N/A` 温度、缺命令、超时、非零退出、空/畸形输出降级|
|`tests/test_runner.py`|14|参数白名单校验、预览命令与缺失文件提示、环境变量覆盖、测试替身进程完成/日志/`job.json`/owner 过滤、运行中阻止重复启动、取消本人任务与拒绝他人取消；跨会话管理器共享状态与取消、新管理器恢复历史、并发启动仅一个成功、真实跨进程锁与取消、孤儿运行记录回收、稳定匿名本地 owner、启动失败目录清理|
|`tests/test_pages.py`|4|12 个页面 AppTest 无异常渲染；推荐真实流程、输入变更防旧结果、预算 0 层、显式模拟与禁用启动；模块不可用时需显式选择模拟；缺失数据页面显示错误、位置与恢复方法|

测试运行命令：

```powershell
$env:QWEN_DATA_ROOT = (Resolve-Path "$docs/data").Path
& $py -m unittest discover -s "$code/course-qwen/dashboard/tests" -v
```

实际运行 65 项全部通过（约 8.5 s，详见 `02_acceptance_record.md`）。除自动化测试外，使用 Streamlit 实际启动并逐页检查 12 个页面与推荐页两种状态，截取 13 张截图归档至 `report/dashboard/screenshots/`。

## 10. 局限与待验证项

- **执行页同机实测待完成**：本机没有 `runtime/llama-bench.exe`、`cuda124/llama-bench.exe` 与 GGUF 权重，只验证了参数预览、预检错误、登记校验以及测试替身进程下的启动、阻止重复、取消与 owner 校验；实际 CPU/CUDA llama-bench 运行与性能输出需组长在 RTX 4060 同机环境验证并回填。
- **推荐接口合并后复核**：当前工作区的 `optimizer.api.recommend` 已通过契约和边界测试；组员一接口正式合并到最新 `master` 后仍需按任务书示例与预算边界做一次最终联调复核。
- **范围限制**：第一轮推荐仅覆盖实验四显存预算；执行页仅支持单次 CPU/CUDA 测速，未实现模型聊天与复杂实时曲线；监控依赖 `nvidia-smi`，无 NVIDIA 驱动时仅显示不可用；平台仅本机单用户使用，不提供账号体系或远程部署。同一缓存目录的跨标签页、跨会话、跨进程单任务锁与历史恢复已实现；若平台重启时任务进程已退出而无法取得退出码，会明确标记为失败并给出状态说明。
- **归档写入边界**：平台不修改归档，但也不会把执行页的实时测速结果自动写回六组正式数据，避免未审核的运行结果混入归档。

## 11. AI 辅助与核验说明

本模块的代码、测试与文档初稿由 AI 编程助手辅助生成。核验方式为：逐项运行 65 项单元测试与 AppTest 页面测试；实际启动 Streamlit 并逐页检查渲染、数值、错误状态与截图；对照资料仓库六组原始文件核验口径与结果。截图使用中性演示数据路径与独立浏览器临时上下文，文档与截图不含个人姓名、邮箱、账号或本机私人目录。提交与最终同机验收由本人/组长按 `02_acceptance_record.md` 与 `03_handoff_and_commits.md` 执行并回填。