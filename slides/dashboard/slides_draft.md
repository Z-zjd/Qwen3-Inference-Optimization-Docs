# 答辩 PPT 草稿与现场演示脚本

主题：基于 llama.cpp 的 Qwen3 大语言模型量化与异构推理性能优化研究——离线实验管理与可视化平台（组员二）

说明：以下为逐页 PPT 草稿，可直接据此制作幻灯片。截图均位于 `report/dashboard/screenshots/`，使用中性演示数据路径，不含个人账号或本机私人目录。所有数值来自资料仓库归档的只读解析与 `report/dashboard/02_acceptance_record.md`；真实 RTX 4060 测速尚未在本轮环境执行，相关页面注明“待组长同机验证”。

## 第 1 页 封面

- 标题：基于 llama.cpp 的 Qwen3 量化与异构推理性能优化研究
- 副标题：离线实验管理与可视化平台
- 汇报人：组员二【姓名待本人填写】
- 日期：2026-12-22

演讲提示：今天汇报我负责的平台部分：把六组已有实验归档变成可查、可对比、可追溯、可受控复现的本机工具。算法与模型优化由组员一负责，我这边不重写推荐算法，只做数据管理、可视化和运行边界。

## 第 2 页 问题与目标

- 已有实验数据分散在 `data/` 下六组目录，格式包含 JSON、CSV 与日志，人工翻文件效率低、口径易混。
- 平台目标：
  - 无 GPU、无权重、无组员一代码也可离线启动并查看六组实验；
  - 只读原始归档，图表由解析结果动态生成，可下钻到原始记录；
  - 本地索引、去重、筛选与 CSV 导出；
  - 共享推荐接口适配，严格区分真实调用与模拟样例；
  - 本机资源监控与受控测速：默认不启动进程，白名单参数、显式点击。
- 边界：只改 `course-qwen/dashboard/` 与资料仓库指定目录，不改 `optimizer/`、`data/` 与上游源码。

演讲提示：先说明“为什么要做平台”而不是重跑实验：六组数据已经由组长产出，平台解决的是读取、核对、对比、追溯和受控执行问题。强调原始数据只读和默认不启动推理进程这两条边界。

## 第 3 页 硬件与运行环境

- 统一复测硬件：Ryzen 7 7745HX、NVIDIA GeForce RTX 4060 Laptop 8 GB、Windows 11。
- 平台环境：Python 3.12.13；Streamlit 1.68.0、Plotly 7.2.0、pandas 3.1.2、psutil 7.2.2；SQLite 使用标准库 `sqlite3`。
- 依赖锁定于 `requirements.txt`；仅监听 `127.0.0.1`，关闭 Streamlit 统计上报。
- 本机页面监控实际识别到 RTX 4060 Laptop GPU；真实 CPU/CUDA `llama-bench` 测速因当前副本缺少运行包与权重，保持“待组长同机验证”。

演讲提示：这里不要把监控识别到的 GPU 和真实推理测速混为一谈。监控是实时读数；执行页的 llama-bench 同机测速要等组长在带运行包与权重的环境完成。

配图建议：`report/dashboard/screenshots/home.png`、`report/dashboard/screenshots/monitor.png`。

## 第 4 页 系统结构

- 数据层：资料仓库 `data/` 六组正式实验 + 预实验单列，只读访问。
- 服务层 `services/`：
  - 六组解析：`quant`、`threads`、`backends`、`offload`、`kv`、`scale`，另有 `preexperiment`、`stats`；
  - `index.py`：SQLite 索引、哈希去重、更新与删除清理、CSV 导出；
  - `optimizer_adapter.py`：调用组员一 `optimizer.api.recommend`，校验请求与响应；
  - `monitor.py`：psutil + `nvidia-smi`，不可用时明确降级；
  - `runner.py`：白名单预检、目录隔离、缓存目录级跨会话/跨进程单任务锁、任务历史恢复、owner 隔离、取消任务。
- 展示层 `views/`：12 个页面，首页、六组实验、归档、推荐、监控、执行、预实验。
- 缓存：索引库、导出 CSV、测速输出均写本地缓存目录，不写回资料仓库。

演讲提示：用“数据只读进入、服务层统一口径、页面展示、缓存单独落盘”一句话串起来。可以说明每个实验页面都展示数据性质徽标和原始记录追溯入口。

## 第 5 页 实验设计与六组数据口径

| 实验 | 关注变量 | 主要指标与口径 |
|---|---|---|
| 量化 `quant` | F16 / Q8_0 / Q6_K / Q5_K_M / Q4_K_M | 吞吐（token/s）、磁盘占用（MiB）、quiz 通过数、GPU 标记 |
| 线程 `threads` | 线程档位、对照 A/B | 输入/生成吞吐、耗时 `sum_mean`、stdout SHA、异常轮排除但保留原始行 |
| 后端 `backends` | CPU / Vulkan / CUDA | pp/tg 吞吐、显存中位数 |
| 卸载 `offload` | 0–29 层、9 档 × 2 轮 | pp/tg、观测显存增量、placement 一致性、预算口径 |
| KV `kv` | F16 / Q8_0 / Q4_0、槽位数 | summary/capacity 行数、槽位容量与体积节省 |
| 规模 `scale` | Qwen3 0.6B / 1.7B / 4B | decode 吞吐、按 size+round 去重后的显存中位数、quiz 原提示与 no-example 对照 |
| 预实验 | 单列 | 独立页面展示，不进入正式索引和六组统计 |

演讲提示：强调口径在 `platform/plan.md` 中固化，并由 `test_acceptance.py` 对照原始文件验证；比如显存中位数按 size+round 只计一次，offload 的预算口径把 0 层记 0 而原始 delta 仍可追溯。

## 第 6 页 关键结果一：量化与线程

- 量化（CPU）：
  - F16 tg64 = 12.05 token/s，Q4_K_M tg64 = 36.51 token/s，约 3.03×；
  - 文件体积 3881.1 → 1223 MiB，节省 68.5%；
  - Q4_K_M pp = 315.04；quiz 通过数 F16 4、Q8_0 6、Q6_K 5、Q5_K_M 4、Q4_K_M 8（满分 16）。
- 线程：
  - 共 6 档；输入最快 16 线程（409.48 token/s），生成最快 4 线程（39.05 token/s），两者最优档位不同；
  - 对照 A/B：`sum_mean` 2967.23 → 2790.13 ms，下降 5.97%（177.10 ms），提示耗时下降 18.92%、解码下降 4.59%，stdout SHA 一致；
  - `run=13` 作为异常轮排除，原始 13 行仍可展开追溯。

演讲提示：量化页重点讲“吞吐提升与体积下降不是同一维度，quiz 通过数也不是越高越好”；线程页讲输入和生成对线程数敏感度不同，所以平台把两类峰值分开呈现，并保留异常轮记录。

配图建议：`report/dashboard/screenshots/quant.png`、`report/dashboard/screenshots/threads.png`。

## 第 7 页 关键结果二：后端与卸载

- 后端对比：
  - CPU：pp 322.75、tg 36.25；
  - Vulkan：pp 665.44、tg 55.38，显存中位数 1255 MiB；
  - CUDA：pp 2532.71、tg 61.10，显存中位数 1514 MiB；
  - CUDA 相对 CPU：pp 7.85×、tg 1.69×。
- 卸载九档 × 两轮 18 行：
  - 24 层：pp 2097.55、tg 60.246、`delta_max` = 1381 MiB；
  - 29 层：pp 2424.67、tg 60.59、delta = 1527 MiB；
  - 0 层 CPU：pp 309.6、tg 36.62，原始 delta 11.5 但预算口径记 0；
  - placement 一致：24 层 CUDA0 = 24、CPU = 5；29 层 mapped = 28 + output = 1。

演讲提示：说明 1381 这个边界是后面推荐接口的核心：预算 1380 只能选 20 层，1381 及以上可选 24 层。29 层虽然更快但显存增量 1527，超出平台预算口径时不会被推荐。

配图建议：`report/dashboard/screenshots/backends.png`、`report/dashboard/screenshots/offload.png`。

## 第 8 页 关键结果三：KV 缓存与模型规模

- KV 缓存（summary/capacity 各 21 行）：
  - 8448 槽位：F16 924.00 MiB → Q8_0 490.88 MiB（-46.87%）→ Q4_0 259.88 MiB（-71.87%）。
- 模型规模（1024 输入 decode）：
  - 0.6B 115.29 token/s，显存中位数 953 MiB；
  - 1.7B 55.47 token/s，显存中位数 1611 MiB；
  - 4B 25.83 token/s，显存中位数 3043 MiB；
  - quiz 通过数：原提示 2 / 4 / 10，no-example 0 / 4 / 6。

演讲提示：KV 页体现“内存换体积”的取舍；规模页体现模型越大吞吐越低、显存越高，并且 quiz 原提示与无示例提示的差异需要保留为数据事实，不替数据下主观结论。

配图建议：`report/dashboard/screenshots/kv.png`、`report/dashboard/screenshots/scale.png`。

## 第 9 页 数据管理与可追溯

- SQLite 索引首次：120 条记录、16 个来源文件（quant 10 文件 20 条、threads 13、backends 9、offload 18、kv 42、scale 18）。
- 幂等：二次重建 `inserted=0`、`unchanged_sources=16`、`total=120`。
- 单组更新替换：offload 修改哈希后 `inserted=18`、`total=18`，旧 key 消失；删除文件后 `removed=18`、`total=0`。
- 导出 CSV：`utf-8-sig` 带 BOM，含 `unique_key, experiment, model, backend, round, source, record_no, config_json, metrics_json`。
- 页面按 quant → threads → backends → offload → kv → scale 顺序展示；每个实验页可展开逐轮与原始行。

演讲提示：强调“同一归档重复导入不会膨胀索引，文件更新和删除会同步清理”，以及导出列保留来源文件与记录序号，方便报告引用时回溯。

配图建议：`report/dashboard/screenshots/archive.png`。

## 第 10 页 推荐接口与边界验证

- 适配层调用组员一 `optimizer.api.recommend`，不重写算法：
  - decode：预算 0 → CPU/ngl 0；1024 → CUDA/8；1380 → CUDA/20；1381/1400 → CUDA/24；
  - 预算 1400：pp256 = 2097.55、tg64 = 60.246、观测显存增量 1381，来源 `offload-20261220-200939/runs.csv`；
  - prompt 1536 → CUDA/29；balanced 1400 → CUDA/24。
- 错误路径：
  - 预算 `-1`、`True`、`1.0`、字符串 `"1400"`、缺失字段、未知字段、非法 objective、非法 version 均返回 `INVALID_REQUEST`；
  - 空数据目录 `DATA_MISSING`；删掉 offload 最后一行 `DATA_INVALID`。
- 真实与模拟隔离：
  - 真实接口失败清空旧结果；不可用时默认显示“真实接口（不可用）”，不自动回退模拟样例；
  - 只有用户显式切换“模拟预览（共享样例）”才展示共享样例，并醒目标注“非实时结果”、禁用启动按钮。

演讲提示：这一页是组员二与组员一交付的接口边界，重点讲“预算 1400 得到 24 层”的链路和“模拟不冒充真实”的状态机。

配图建议：`report/dashboard/screenshots/recommend-real.png`、`report/dashboard/screenshots/recommend-simulated.png`。

## 第 11 页 本机监控与受控测速

- 监控页：psutil 读取 CPU/内存，`nvidia-smi` 读取 GPU 利用率、显存与温度；CPU 采样使用 0.15 s 窗口避免首帧为 0；缺驱动或命令失败时显示“GPU 监控不可用”。
- 执行页：
  - 仅允许已登记后端、模型和枚举值：CPU `runtime/llama-bench.exe`（`-dev none`）；CUDA `cuda124/llama-bench.exe`（`-dev CUDA0`）；
  - 固定参数 `-p 256 -n 64 -r 3 -o json`；线程 `(1,2,4,8,12,16)`，CUDA ngl `(4,8,12,16,20,24,28,29)`；
  - `subprocess.Popen(参数列表, shell=False, stdin=DEVNULL)`，输出隔离到 `<cache>/runs/job-…/`（`run.log`、原子写入的 `job.json`）；
  - `<cache>/runs/.state.lock` 组合线程锁与 OS 文件锁，实现跨标签页/新会话/跨进程的单运行任务锁；本地随机 `local-<32hex>` owner 存于 `<cache>/runner_owner`，不含个人信息，取消仅限本人任务；
  - 任务历史从 `job.json` 恢复，新会话/刷新/服务重启后仍可见；平台重启后按 PID+创建时间识别存活进程，无法取得退出码的已退出任务明确标失败并附状态说明；
  - 取消先 terminate，3 秒后 kill；启动失败清理本次任务目录；
  - 当前副本无运行包与模型，执行页只展示参数预览、预检错误与禁用启动按钮；真实 RTX 4060 测速待组长同机验证。

演讲提示：明确“受控”体现在没有任意命令输入框、参数全部来自白名单、只有显式点击才启动、同一时间只允许一个运行任务。

配图建议：`report/dashboard/screenshots/monitor.png`、`report/dashboard/screenshots/runner.png`。

## 第 12 页 测试、截图与异常案例

- 65 项 `unittest` 全部通过（约 8.5 s）：
  - `test_acceptance` 19、`test_missing_and_invalid` 9、`test_index` 4、`test_optimizer_adapter` 7、`test_monitor` 8、`test_runner` 14、`test_pages` 4。
- 页面检查：12 个页面与推荐页两种状态，归档 13 张截图；首页/监控页展示实时本机信息。
- 实际修复的典型问题：
  - 归档表格整数/空字符串混排触发 Arrow 告警 → 统一字符串显示；
  - 推荐接口不可用时不应默认展示样例 → 改为显式选择模拟预览，并补 AppTest；
  - Windows 下 venv 启动器派生子进程导致取消测试临时目录清理报错 → 测试改用基础解释器启动替身，服务层逻辑不变；
  - Streamlit 全新 profile 首次启动 `Email:` 提示 → 配置 `headless = true` 与使用说明，复测 8501 健康接口 `200 ok`；
  - 复查发现单任务锁/任务历史仅限 `st.session_state`，新标签页可绕过 → 升级为缓存目录级文件锁 + `job.json` 恢复 + 稳定匿名 owner，并补跨会话、并发与真实跨进程测试。
- 缺失/损坏数据、无效预算、无模型场景均有可读提示而非堆栈崩溃。

演讲提示：这一页用于说明测试不是只测 happy path，而是覆盖了异常、降级和页面渲染；同时坦诚记录发现的问题和修正方式。

## 第 13 页 现场演示脚本（建议 5–7 分钟）

1. **启动与首页**（约 40 s）：展示启动命令与 `http://127.0.0.1:8501`，首页说明离线解析边界、数据源路径、本机 CPU/内存/GPU 实时卡片。
2. **六组实验快速核对**（约 2 min）：
   - 量化页读 F16 12.05、Q4_K_M 36.51（3.03×）、体积节省 68.5%；
   - 线程页读输入最快 16 线程、生成最快 4 线程，展开原始记录指出 run=13 被排除但仍可追溯；
   - 后端页读 CUDA 相对 CPU 7.85×/1.69×；
   - 卸载页读 24 层 2097.55 / 60.246 / 1381，29 层 1527，0 层预算记 0。
3. **筛选、追溯与导出**（约 40 s）：进入归档页，按实验组筛选、查看原始记录追溯，点击导出 CSV，展示带 BOM 的列结构。
4. **推荐接口验证**（约 1 min）：进入参数推荐，保持真实接口、decode、预算 1400，点击“获取真实推荐”，确认 CUDA、ngl 24、pp 2097.55、tg 60.246、观测显存增量 1381 与来源文件；再显式切到模拟预览，指出“非实时”标注与禁用按钮；展示无效预算 `-1` 的报错测试或输出。
5. **监控与受控测速**（约 1 min）：进入监控页展示实时 GPU；进入执行页展示参数预览、固定参数与白名单、当前缺少运行包/模型时的预检错误和禁用启动；说明同机准备运行包后由组长实测并记录。
6. **预实验单列与局限**（约 30 s）：进入预实验页说明单列原因；收束到“离线可启动、只读可追溯、接口不重写、真实测速待同机验证”。

演示注意：不要点击任何不在白名单的启动入口（界面也不存在任意命令输入框）；不把模拟预览或测试替身结果说成 RTX 4060 实测结果。

## 第 14 页 已知局限与下一步

- 待组长同机验证：在具备 `runtime/llama-bench.exe`、`cuda124/llama-bench.exe` 与模型权重的 RTX 4060 环境完成 CPU/CUDA 单次测速，确认预检、输出日志、状态、重复启动阻止与取消任务。
- 待合并复核：把最新 `master` 合入 `feature/dashboard` 后复核组员一 `optimizer.api.recommend` 签名与返回字段，重跑 65 项测试。
- 范围外/增强项未做：模型聊天页与复杂实时曲线属于任务书增强项，本平台未实现。
- 交付状态：两个仓库已按 11 个节点提交、逐节点推送并创建内部 PR（核心：https://github.com/Z-zjd/llama.cpp/pull/2；资料：https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/2）。

## 第 15 页 总结

- 平台把六组归档实验变成统一口径、可追溯、可筛选导出的离线工作台；
- 共享推荐接口以预算边界和错误路径验证，真实与模拟严格隔离；
- 监控与受控测速遵守本机、白名单、显式点击、跨会话单任务与历史可恢复边界；
- 65 项测试与 13 张截图提供可复现依据，真实 RTX 4060 测速交由组长同机完成。

致谢与问答。

演讲提示：结尾只重申已完成的证据与明确的待验证项，不补造实测结果或会议历史。AI 辅助生成代码、测试和文档初稿，人工核验方式为逐项运行测试、实际启动页面检查、对照原始归档与截图；详见 `report/dashboard/01_platform_implementation.md` 与 `02_acceptance_record.md`。