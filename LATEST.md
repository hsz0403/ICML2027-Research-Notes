# 最新研究摘要

[总览](README.md) · [历史记录，至 2026-12-28](ARCHIVE_20261228.md) · [数据表](TABLES.md)

[01 · V321 训练监督与分歧题](projects/01/experiments/V321-supervision-v1.md) · [八步实验](projects/01/experiments/V321-eight-steps-v1.md)　E、H 均 13/16，四道完整独对题恢复 2、3 题。

[01 同字节对照](projects/01/experiments/V315-history-v1.md) · [合批成本](projects/01/experiments/V313-cost-v1.md) · [二十步](projects/01/experiments/V306-endpoint-v1.md)。

|方向|已有证据|还不能推出什么|
|---|---|---|
|[01 长推理冻结对照](projects/01/experiments/V316-long-v1.md)|16 题完整、共享、末轮分别答对 9、8、0 题。三次分出胜负，输方均触顶。|共享峰值少 24 GiB，总时间多约 90 秒。区间跨零，未测训练收益。|
|[02 更新误差](projects/02/experiments/E299-E301-v1.md)|两次修正相对串行节省 81.80%，三例位移误差仍有 46–66%，通过 0/3。|比直接并行多花 41.94%。未测实际训练加速。|
|[04 组合推理](projects/04/README.md)|冻结单轮模型时，首选词与软词表传递都答对 1536/1536。仅靠已知 40 个身份拟合的连续映射，在另外 24 个身份上仅答对 31/1536。|这限制了当前映射。不能推断模型缺少中间信息。|
|[07 多教师蒸馏](projects/07/experiments/G1-dev-r168.md)|补齐九任务转移表。加接手后，保住旧题多排对 8/52 对，新增答对只多 0.5/50 对。|保留排序只比教师历史多 1.5 对。四选一少答对 79 题次。|


[研究数据库、逐项索引与审计](RESEARCH_DATA_AUDIT.md) · [勘误](CORRECTIONS.md)

[01 先导 A、B](projects/01/experiments/V294-baselines-v1.md) · [C](projects/01/experiments/V294-baselines-v2.md)


[02 原生参照](projects/02/experiments/E098-recovery-v1.md)　B 例两词排序恢复，原生首选仅排第 430。

[04 冻结实验六组计数](projects/04/experiments/P473-recovery-v2.md)。同一末操作换来源，岭回归的 737 对双错中有 717 对输出不同，双对仍为 0/768。原运行补录，无新增训练。

[01 勘误](projects/01/experiments/V305-failure-v2.md)　旧 32 题和新 384 题分别用 200、217 槽，成绩不变。

[01 概率复核](projects/01/experiments/V294-baselines-v6.md)　四批动作比值越界 6.31%，按文献阈值整条剔除 0/256。第四步缺极值，未测逐词加权。

[07 三种子复核](projects/07/experiments/F1-r171.md)　[六项计时](projects/07/experiments/F1-r177.md)已补齐，16 份终态仍未找到。

[01 版本核验](projects/01/experiments/V303-inputs-v2.md)　七项输入摘要匹配，开发题序 384/384 可复原。

[01 旧档补表](projects/01/experiments/early-updates-v1.md)　2222 单步概率校正没有复原位移。V292 主试验中断。
