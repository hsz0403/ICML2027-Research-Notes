# 最新研究摘要

[总览](README.md) · [历史记录，至 2026-12-28](ARCHIVE_20261228.md) · [数据表](TABLES.md)

**[2027-01-01 · 四项目增量](UPDATE_20270101_01_07_04_02.md)**　01 校准失败，更新 0 次。07 审计 27/27，继续封存。04 同系数连续 77/2560，硬选 1512/2560。02 合成回放完成。 [前版](DISCUSSION_20270101_07_04_02.md)

[01 · 16 题与 96 题对比](projects/01/experiments/V331A-vs-V321-v1.md) · [新结果](projects/01/experiments/V331A-D96-v1.md)　完整、共享、八步微调答对 83、70、71 题。微调转对 15，转错 14。

[01 · 双向救回与交互](projects/01/experiments/V306-V311-selection-v1.md) · [同前缀训练与得分](projects/01/experiments/V321-objectives-v1.md)　1024 题部署交互 +0.49 个百分点，区间跨零。训练 KL 更低的 O 只对 11/16，H 对 13/16。

[01 · V321 训练监督与分歧题](projects/01/experiments/V321-supervision-v1.md) · [八步实验](projects/01/experiments/V321-eight-steps-v1.md)　E、H 均 13/16，四道完整独对题恢复 2、3 题。

|方向|已有证据|还不能推出什么|
|---|---|---|
|[01 长推理冻结对照](projects/01/experiments/V316-long-v1.md)|16 题完整、共享、末轮分别答对 9、8、0 题。|区间跨零。|
|[02 更新误差](projects/02/experiments/E299-E301-v1.md)|两次修正相对串行节省 81.80%，三例位移误差仍有 46–66%，通过 0/3。|比直接并行多花 41.94%。未测实际训练加速。|
|[04 组合推理](projects/04/README.md)|冻结单轮模型时，首选词与软词表传递都答对 1536/1536。40 个身份拟合后换身份只对 31/1536。|未证实无中间信息。|
|[07 多教师蒸馏](projects/07/experiments/G1-dev-r168.md)|加接手后，保住旧题多排对 8/52 对，新增答对只多 0.5/50 对。|四选一少答对 79 题次。|

[研究数据库、逐项索引与审计](RESEARCH_DATA_AUDIT.md) · [勘误](CORRECTIONS.md)

[02 原生参照](projects/02/experiments/E098-recovery-v1.md)　B 例两词排序恢复，原生首选仅排第 430。

[04 冻结实验六组计数](projects/04/experiments/P473-recovery-v2.md)。岭回归换来源双对 0/768。

[01 勘误](projects/01/experiments/V305-failure-v2.md)　旧 32 题和新 384 题分别用 200、217 槽，成绩不变。

[01 概率复核](projects/01/experiments/V294-baselines-v6.md)　四批动作比值越界 6.31%，按文献阈值整条剔除 0/256。第四步缺极值，未测逐词加权。

[07 三种子复核](projects/07/experiments/F1-r171.md)　[六项计时](projects/07/experiments/F1-r177.md)已补齐，16 份终态仍未找到。

[01 旧档补表](projects/01/experiments/early-updates-v1.md)　2222 单步概率校正没有复原位移。V292 主试验中断。
