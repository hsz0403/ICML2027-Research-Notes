# 研究数据库 · 首轮公开范围核查

2026-12-28 UTC，基准版本 d839e54。只核已公开的历史资料。内部的运行清单、未公开研究与封存评测另行管理。

## 如何查找原数

|研究方向|运行索引|发现与反证|档案段落索引|本次结构化恢复|
|---|---|---|---|---|
|01|[索引](projects/01/EXPERIMENT_INDEX.csv)|[发现](projects/01/FINDINGS.md)|[107 段](projects/01/archive/d839e54-sections.csv)|[V45](projects/01/experiments/V45.md)、[V48](projects/01/experiments/V48.md)，各 32 题 × 2 次，共 128 行停止数据|
|02|[索引](projects/02/EXPERIMENT_INDEX.csv)|[发现](projects/02/FINDINGS.md)|[58 段](projects/02/archive/d839e54-sections.csv)|[E100](projects/02/experiments/E100.md) 的四会话 × 三布局，共 12 行|
|04|[索引](projects/04/EXPERIMENT_INDEX.csv)|[发现](projects/04/FINDINGS.md)|[99 段](projects/04/archive/d839e54-sections.csv)|[P68](projects/04/experiments/P68.md) 的七端点 × 两种检验，共 14 行|
|07|[索引](projects/07/EXPERIMENT_INDEX.csv)|[发现](projects/07/FINDINGS.md)|[14 段](projects/07/archive/d839e54-sections.csv)|[G1 开发](projects/07/experiments/G1-dev.md) 的九任务 × 三种子 × 五种教师，共 135 行，含监督量|

四份原项目正文逐段拼接与固定版本字节一致。段落索引标出起止行、标题、摘要值和文档版本，标题提及的编号只是检索提示。各项目索引内 artifact_path 与 source_table 以所在项目为根。archive 别名追踪历史面板或条件，不能把 147 条索引记录、289 行结果或 278 段文本当作独立实验数。原表没有的时间、单次卡时或代码版本保留 unknown 或 missing。recorded_utc 指此次恢复工作所属批次。详细实验材料继续保留在[历史长版](ARCHIVE_20261228.md)、[项目总览](README.md)和[已公开数据表](TABLES.md)。

## 版本与纠错

从首个可达提交到 d839e54 共 190 个提交，逐版核了 487 个文件版本事件、486 个不同内容对象。29 个文件首次出现。其余 458 次更新中，452 次在去除行首尾空白后保留所有非空旧行及其重复次数，6 次有旧行不再原样出现。包含摘要归档、标题变化及三处数值更正。没有发现文件删除，原提交中的旧值仍可读。不能据此保证服务器上所有中间产物都存在。

旧 LATEST 的 569330 字节与归档逐字相同。后续以新增记录保留更正及适用范围。参见[勘误和复算](CORRECTIONS.md)。本次恢复没有重跑模型，也没有开放独立确认结果。
