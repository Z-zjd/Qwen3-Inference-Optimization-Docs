# 可视化与实验管理平台验收记录

验收日期：2026-12-22

本记录对应组员二任务书中的离线实验管理与可视化平台，记录实际执行过的命令、结果、异常路径与尚未具备条件完成的同机实测项。所有验收均使用资料仓库 `data/` 的归档数据，平台只读访问数据源，测试缓存与截图使用独立临时目录，不修改原始数据、不写入全局配置。

## 1. 验收环境

| 项目 | 实际值 |
|---|---|
| 操作系统 | Windows 11 |
| 运行环境 | PowerShell 7，Python 3.12.13 |
| 虚拟环境 | 工作目录下独立 `.venv`，未改动系统 Python |
| Streamlit | 1.68.0 |
| Plotly | 7.2.0 |
| pandas | 3.1.2 |
| psutil | 7.2.2 |
| 浏览器 | 系统 Microsoft Edge（仅截图脚本使用 Playwright 驱动，Playwright 未写入 `requirements.txt`） |
| 实测硬件（监控页） | NVIDIA GeForce RTX 4060 Laptop GPU，约 8 GB 显存；宿主机 CPU 与内存由 psutil 实时读取 |
| 数据源 | 资料仓库 `data/`，包含 6 个正式实验目录与 1 个预实验目录 |

说明：平台运行依赖仅为 `requirements.txt` 中的四个包加标准库 `sqlite3`；截图工具链不进入运行依赖。截图与页面检查使用中性演示副本和独立浏览器 profile，页面中不出现个人姓名、账号、邮箱或本机私人路径。

## 2. 验收命令与结果

### 2.1 安装依赖

命令（在同时包含两个仓库的父目录执行，PowerShell）：

```powershell
& $py -m pip install --disable-pip-version-check -r "$code/course-qwen/dashboard/requirements.txt"
```

结果：退出码 0，输出全部为 `Requirement already satisfied`，无新增或降级包。`requirements.txt` 锁定版本与上表一致。

### 2.2 自动化测试

命令：

```powershell
$env:QWEN_DATA_ROOT = (Resolve-Path "$docs/data").Path
& $py -m unittest discover -s "$code/course-qwen/dashboard/tests" -v
```

结果：`Ran 65 tests in 8.453s`，`OK`。

| 测试文件 | 数量 | 覆盖内容 |
|---|---:|---|
| `test_acceptance.py` | 19 | 六组实验解析与任务书验收数值、预实验单列、图表数据 |
| `test_missing_and_invalid.py` | 9 | 缺失目录/文件、字段缺失、非法 JSON/CSV、空数据与错误提示 |
| `test_index.py` | 4 | SQLite 索引首次/二次幂等、CSV 导出、更新替换与删除清理 |
| `test_optimizer_adapter.py` | 7 | 共享推荐接口契约、边界值、非法请求、数据缺失/损坏、接口不可用 |
| `test_monitor.py` | 8 | CPU/内存采集、psutil 异常、GPU 存在/缺失/命令失败降级 |
| `test_runner.py` | 14 | 白名单配置、预检、事件启动/完成/失败/取消、单任务锁与 owner 隔离；跨会话取消与历史恢复、并发启动仅一个成功、真实跨进程锁与取消、孤儿任务回收、稳定匿名本地 owner、启动失败清理 |
| `test_pages.py` | 4 | Streamlit AppTest：核心页面渲染、导航、推荐模式切换、数据源不存在提示 |
| 合计 | 65 | 全部通过，无跳过、无 expected failure |

### 2.3 平台启动与健康检查

任务书给出的启动命令为：

```powershell
& $py -m streamlit run "$code/course-qwen/dashboard/app.py" --server.address 127.0.0.1
```

在隔离的全新 profile 下首次执行时，Streamlit 在加载应用前弹出自身首次运行的可选统计询问 `Email:`，未输入回车时会停在该提示、端口尚未监听，因此首次健康检查被拒绝。处理方式与验证结果：

- 按 Enter 留空即可跳过该提示，不需要填写邮箱；
- 或在命令末尾追加 `--server.headless true` 跳过询问；
- 追加 `--server.headless true` 在默认 `8501` 端口重新启动后，`GET http://127.0.0.1:8501/_stcore/health` 返回 `200`、正文 `ok`，`GET http://127.0.0.1:8501/` 返回 `200`；
- 演示截图阶段在 `8765` 端口启动同一应用，同样通过健康检查并完成逐页截图。

据此已在 `course-qwen/dashboard/.streamlit/config.toml` 中增加 `headless = true`，并在 `README.md` 与 `platform/operation-manual.md` 补充首次 `Email:` 提示的说明。若从 `course-qwen/dashboard/` 目录启动，项目配置生效；若从父目录运行，建议保留任务书命令并直接回车，或追加 `--server.headless true`。该项已在干净 profile 下复测通过。

## 3. 六组实验验收数值

以下数值均由页面动态解析归档得到，并由 `test_acceptance.py` 与原始文件核对；截图见 `report/dashboard/screenshots/`。

| 实验 | 验收要点 | 实测结果 |
|---|---|---|
| 量化（`quant`） | 量化档位对比、文件体积、quiz 通过数 | CPU F16：tg64 = 12.05 token/s；Q4_K_M：tg64 = 36.51 token/s（3.03×）；文件 3881.1 → 1223 MiB（节省 68.5%）；Q4_K_M pp = 315.04；quiz 通过数 F16 4、Q8_0 6、Q6_K 5、Q5_K_M 4、Q4_K_M 8（满分 16）；GPU 标记 Vulkan |
| 线程（`threads`） | 输入/生成吞吐峰值、对照验证、异常轮次排除 | 共 6 档；输入最快 16 线程（409.48 token/s），生成最快 4 线程（39.05 token/s）；对照验证 A `sum_mean` = 2967.23 ms、B = 2790.13 ms，下降 5.97%（177.10 ms），其中提示耗时下降 18.92%、解码下降 4.59%，两次 stdout SHA 一致；`run=13` 作为异常轮次排除，原始记录 13 行仍可追溯 |
| 后端（`backends`） | CPU / Vulkan / CUDA 吞吐与显存对比 | CPU：pp 322.75、tg 36.25；Vulkan：pp 665.44、tg 55.38，显存中位数 1255 MiB；CUDA：pp 2532.71、tg 61.10，显存中位数 1514 MiB；CUDA 相对 CPU 分别为 7.85× / 1.69× |
| 卸载（`offload`） | 9 档 × 2 轮 18 行、预算口径、层放置一致性 | 24 层：pp 2097.55、tg 60.246、`delta_max` = 1381；29 层：pp 2424.67、tg 60.59、delta = 1527；0 层 CPU：pp 309.6、tg 36.62，原始 delta 11.5 但预算口径记 0；placement 一致，24 层 CUDA0 = 24、CPU = 5；29 层 mapped = 28 + output = 1 |
| KV 缓存（`kv`） | summary/capacity 行数、槽位容量与体积节省 | summary 与 capacity 各 21 行；8448 槽位：F16 = 924.00 MiB、Q8_0 = 490.88 MiB（-46.87%）、Q4_0 = 259.88 MiB（-71.87%） |
| 规模（`scale`） | 三模型吞吐、显存中位数去重、quiz 对照 | 1024 输入 decode：0.6B = 115.29、1.7B = 55.47、4B = 25.83 token/s；显存中位数 953 / 1611 / 3043 MiB（每个 size + round 只计一次，有效轮次 3）；quiz 原提示 2 / 4 / 10，no-example 0 / 4 / 6 |
| 预实验（单列） | 不进入正式索引与六组统计 | CPU 413.55 / 63.51、Vulkan 2490.80 / 109.80 token/s；独立页面展示，索引中不收录 |

## 4. 共享推荐接口验收

通过 `services/optimizer_adapter.py` 调用本地 `optimizer.api.recommend`，真实接口与模拟预览严格隔离：

| 场景 | 输入 | 结果 |
|---|---|---|
| 边界值 | decode，budget = 0 | `backend=cpu`，`ngl=0` |
| 边界值 | decode，budget = 1024 | `backend=cuda`，`ngl=8` |
| 边界值 | decode，budget = 1380 | `backend=cuda`，`ngl=20` |
| 边界值 | decode，budget = 1381 | `backend=cuda`，`ngl=24` |
| 边界值 | decode，budget = 1400 | `backend=cuda`，`ngl=24`；pp256 = 2097.55、tg64 = 60.246、`gpu_delta_mib=1381`、来源 `offload-20261220-200939/runs.csv` |
| 边界值 | prompt，budget = 1536 | `backend=cuda`，`ngl=29` |
| 目标口径 | balanced，budget = 1400 | `backend=cuda`，`ngl=24` |
| 非法请求 | budget 为 -1 / True / 1.0 / `"1400"` / 缺失；包含未知字段；objective 非法；version 为 2 或 True | 均返回 `INVALID_REQUEST` |
| 数据缺失 | 空数据目录 | 返回 `DATA_MISSING` |
| 数据损坏 | 复制 offload 数据并删除 `runs.csv` 最后一行 | 返回 `DATA_INVALID` |
| 接口不可用 | `load_recommend` 失败 | 页面模式为 `unavailable`、错误码 `OPTIMIZER_UNAVAILABLE`，不自动回退到共享样例 |
| 模拟隔离 | 页面显式选择“模拟预览（共享样例）” | 展示任务书共享样例并醒目标注非实时结果，启动推理按钮禁用；默认不展示 |

页面默认以真实接口启动；接口不可用时默认显示不可用原因与修复建议，只有用户显式切换到模拟预览才展示共享样例。对应页面测试 `test_recommend_unavailable_requires_explicit_simulation_choice` 通过。

## 5. SQLite 索引与导出

| 检查项 | 结果 |
|---|---|
| 全量首次建索引 | `total=120`，`inserted=120`，来源 16 个文件 |
| 来源分布 | quant 10 文件 20 条、threads 13、backends 9、offload 18、kv 42、scale 18 |
| 二次无变更重建 | `inserted=0`，`unchanged_sources=16`，`total=120`（幂等） |
| 单组更新替换 | 仅修改 offload 的 `runs.csv` 后重建：`inserted=18`、`total=18`，旧 `unique_key` 全部消失 |
| 单组删除清理 | 删除 `runs.csv` 后重建：`removed=18`、`total=0` |
| 排序 | 归档表按 quant → threads → backends → offload → kv → scale 顺序展示 |
| CSV 导出 | `utf-8-sig` 带 BOM，列为 `unique_key, experiment, model, backend, round, source, record_no, config_json, metrics_json` |

索引数据库与导出的 CSV 均写入用户本地缓存目录（或 `QWEN_DASHBOARD_CACHE_DIR`），不写入原始数据目录。

## 6. 受控测速（执行页）

| 检查项 | 结果 |
|---|---|
| 后端与参数白名单 | CPU：`runtime/llama-bench.exe`，`-dev none`；CUDA：`cuda124/llama-bench.exe`，`-dev CUDA0`；固定 `-p 256 -n 64 -r 3 -o json` |
| 允许档位 | 线程 `(1,2,4,8,12,16)`；CUDA `ngl` `(4,8,12,16,20,24,28,29)`；模型 `Qwen3-1.7B Q4_K_M` 与 `Qwen3-0.6B Q8_0` |
| 当前仓库环境预检 | 工作区副本未携带 `runtime/`、`cuda124/` 可执行文件与模型权重，执行页逐条显示预检错误并禁用启动按钮，仅显示参数预览，不启动任何进程 |
| 任务登记与输出 | 每次任务创建 `runs/job-<时间戳>-<8位随机>/`，包含 `run.log` 与原子写入的 `job.json`（owner/spec/command/status/pid/pid_create_time/server_pid 等）；`subprocess.Popen(参数列表, shell=False, stdin=DEVNULL)`；启动失败清理任务目录 |
| 单任务锁 | `<cache>/runs/.state.lock` 组合进程内线程锁与 OS 文件锁（msvcrt/fcntl）；已有运行中任务时跨标签页、跨会话、跨进程均阻止重复启动；页面重渲染不触发启动 |
| 历史与恢复 | 新会话/新 `JobManager` 从 `job.json` 恢复任务列表与日志末尾；平台重启后按 PID + 创建时间识别仍存活任务；若子进程已退出且无法取得退出码，标记失败并附状态说明 |
| 本人标识 | 本机缓存目录随机 `local-<32位十六进制>` 标识存于 `<cache>/runner_owner`，不含个人信息；跨会话恢复后仍允许取消本人启动的任务，他人 owner 仍被拒绝 |
| 状态与取消 | 运行中/已完成/失败/已取消状态可见；本地句柄直接 terminate，跨会话/跨进程通过 psutil 按 PID+创建时间 terminate，3 秒未退出再 kill；跨会话取消不会被原会话覆盖为失败 |
| 自动化验证 | 14 项 `test_runner.py` 使用测试替身进程与真实子进程验证启动、完成、失败、取消、owner 隔离、跨会话/跨进程锁、并发启动、历史恢复、孤儿任务回收与失败清理，全部通过 |

说明：当前平台副本中未放置 llama.cpp 运行时与模型文件，上述为预检与测试替身验证。真实 RTX 4060 上的 CPU / CUDA `llama-bench` 测速属于待组长同机验证项，见第 9 节。

## 7. 本机监控

| 检查项 | 结果 |
|---|---|
| CPU / 内存 | psutil 实时采集，CPU 使用 `cpu_percent(interval=0.15)` 采样，避免首帧恒为 0；平台测试与截图中显示非零实时值 |
| GPU | 本机存在 `nvidia-smi` 与 NVIDIA GeForce RTX 4060 Laptop GPU，页面显示 GPU 名称、瞬时利用率、显存占用与温度 |
| 无 GPU 降级 | 单元测试通过 mock 覆盖 `nvidia-smi` 缺失、命令失败、输出异常时显示明确不可用说明，不抛异常 |
| 边界 | 监控只读本机状态，不启动测速任务、不修改任何配置 |

## 8. 页面、截图与异常状态检查

- 实际启动 Streamlit 后逐页检查 12 个页面与推荐页两种状态，截取 13 张截图归档于 `report/dashboard/screenshots/`：`home.png`、`quant.png`、`threads.png`、`backends.png`、`offload.png`、`kv.png`、`scale.png`、`archive.png`、`recommend-real.png`、`recommend-simulated.png`、`monitor.png`、`runner.png`、`preexperiment.png`。
- 截图使用中性演示副本（`data/` 只读副本、空缓存、独立 profile），截图中路径均为中性演示位置，无个人账号、邮箱或本机私人目录。
- 首页与监控页显示当前机器的实时 CPU/内存/GPU 信息；其余页面数值来自资料仓库归档副本，未硬编码。
- 推荐页真实成功状态与显式模拟预览状态分别截图；执行页显示参数预览、预检失败提示与禁用启动按钮；归档页展示索引表与 CSV 导出入口。
- 数据源不存在、字段缺失、JSON/CSV 损坏、空目录等异常状态均由 `test_missing_and_invalid.py` 覆盖，页面给出可读错误而不是堆栈崩溃。

### 过程中发现并修复的问题

| 问题 | 原因 | 修复 |
|---|---|---|
| 归档页表格出现 Arrow 类型转换告警 | “轮次”列同时含整数与空字符串占位 | 统一转为字符串展示，空值显示 `—` |
| 归档索引排序与任务书页面顺序不一致 | 查询默认未按实验组顺序排序 | `query_records` 改为按 quant → threads → backends → offload → kv → scale 排序 |
| 推荐接口不可用时页面可能默认展示共享样例 | 初始实现把样例当作缺省回退 | 默认停在“真实接口（不可用）”，仅显式切换模拟预览才展示样例并禁用启动；补充 AppTest 测试 |
| 监控页 CPU 首帧显示 0.0% | 首次非阻塞采样没有测量窗口 | 改为 `cpu_percent(interval=0.15)` |
| 实验一图例与右侧子图标题重叠 | 图例默认位于右上 | 图例移到图底部、调整高度与边距 |
| 取消任务的 Windows 测试偶发 `WinError 32` | 测试中 venv 的 `python.exe` 启动器派生真实解释器子进程，terminate 启动器不能终止子进程 | 测试改用基础解释器 `sys._base_executable` 启动替身脚本，服务层终止逻辑不变；重跑通过 |
| AppTest 定位模式单选框失败 | 侧边栏导航与页面模式均为 radio | 按 `label == "选择模式"` 精确定位 |
| 全新 profile 下首次启动停在 `Email:` 提示 | Streamlit 首次运行的可选统计询问 | 配置 `headless = true`，README 与操作手册补充回车或 `--server.headless true` 说明，并复测 8501 健康检查通过 |
| README 测试总数笔误为 57 | 新增页面测试后未同步 | 更正为 58，补齐本次测试后更新为 65 |
| 受控测速任务锁与历史原为会话级 | 初版 `JobManager` 放在 `st.session_state`，新标签页/新会话可绕过单任务限制，关闭会话后历史不可见 | 改为缓存目录级 `.state.lock` 文件锁 + `job.json` 历史恢复 + 稳定随机本机 owner + 服务进程内共享管理器；新增跨会话、并发启动、真实跨进程、历史恢复与孤儿记录测试 |
| `Popen` 启动失败遗留空任务目录 | 先创建输出目录，失败路径未清理 | 启动失败时关闭日志、终止子进程、删除 `run.log` 与空目录，并补测试 |

## 9. 待组长同机验证项

以下项目受当前工作副本缺少真实运行时/模型文件限制，未在本机执行，文档中均标注为“待组长同机验证”，不得当作已实测结果：

1. 在核心仓库具备 `runtime/llama-bench.exe`、`cuda124/llama-bench.exe` 与对应 GGUF 模型的同机环境，按 `platform/operation-manual.md` 第 5 节命令启动平台并进入执行页。
2. 依次执行 CPU 与 CUDA 受控测速，确认预检通过、只生成一个任务目录、`run.log` 为 llama-bench JSON、完成后状态为已完成、退出码 0；运行中在新标签页/新会话确认单任务锁生效且可取消本人任务，重启平台后确认历史恢复。
3. 用真实 RTX 4060 输出记录执行页与监控页新截图或验收备注，补充“实际测速已验证”结论。
4. 合并最新 `master` 后再次确认组员一 `optimizer.api.recommend` 接口签名与返回字段仍与适配层一致，并重跑 65 项测试。
5. 已按 `03_handoff_and_commits.md` 的提交序列完成 11 个节点的提交与逐节点推送，并创建内部 PR（核心：https://github.com/Z-zjd/llama.cpp/pull/2；资料：https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/2）；后续同机验证结果再回填验收记录。

## 10. 验收结论

- 离线解析、六组图表、数据性质标注、原始记录追溯、SQLite 索引与 CSV 导出、共享推荐接口适配与模拟隔离、本机监控、受控测速设计与预检均已实现；受控测速单任务锁与任务历史已升级为缓存目录级跨会话/跨进程实现；65 项自动化测试全部通过。
- 12 个页面均已实际启动检查并归档 13 张截图；异常与降级路径有测试覆盖。
- 真实 RTX 4060 同机测速与组员一最新分支合并后的接口复核待组长完成；其余组员二任务范围内容已可交付验收。
- 两个仓库已按 11 个节点完成本地提交、逐节点推送并创建内部 PR；未触碰用户全局 git/Streamlit/pip 配置，提交身份为项目公开账号 `wonderful-7`。
- 收尾已清理临时虚拟环境、截图脚本、测试缓存、Playwright 演示副本与 `__pycache__`，工作目录只保留两个仓库的代码、文档与截图。