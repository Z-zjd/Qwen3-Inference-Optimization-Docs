# 项目决策与协作记录

按已有提交、合并历史和实验记录回溯整理。时间与作者以 Git 记录为准，未补写会议或发言。项目以组长提交为准，无需自报贡献比例。

|阶段|做出的选择及依据|可查证记录|
|---|---|---|
|实验设计|固定同源 1.7B 权重，分别测输入和生成。线程、后端、卸载、缓存、规模依次改变，避免跨组串联加速比。|[方案](../plan.md)及核心库 5cae842、2a7d310、db7de9d、d61d52d、54a9d70、bcbaf16|
|接口分工|xue9961 实现预算推荐、质量复评与性能模型。wonderful-7 调用推荐接口并实现平台。组长负责实机采集、集成和复核。|[核心 PR 1](https://github.com/Z-zjd/llama.cpp/pull/1)、[资料 PR 1](https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/1)、[核心 PR 2](https://github.com/Z-zjd/llama.cpp/pull/2)、[资料 PR 2](https://github.com/Z-zjd/Qwen3-Inference-Optimization-Docs/pull/2)|
|寻优验收|保留第二轮超限案例，以固定 CPU 作为所有预算下的对照，增加查表耗时。采用实测读取带宽，PCIe 单列。|[验证表](../analysis/optimizer/validation/summary.md)、[带宽分析](../report/optimizer/03_roofline.md)|
|平台联调|切换数据源清除旧推荐，分离诊断日志与 JSON，实际启动 CPU 与 CUDA，单独验证无模型预检。|[集成验收](../report/dashboard/04_integration.md)|
|质量复核|组长确认按完整一致的输出判断，9 条均未通过，自动初评与最终统计分开。|[复核表](../analysis/optimizer/quality/manual_review.csv)、核心库 3eb761d|
|移交|将无 GPU 的归档复算、平台测试与需要模型的实机测试分开。提交重点为代码、证据与模板报告。|[统一入口](https://github.com/Z-zjd/llama.cpp/tree/b50ba06/course-qwen)|
