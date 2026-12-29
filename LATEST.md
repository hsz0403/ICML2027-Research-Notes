# 最新研究摘要

[总览](README.md) · [历史记录，保留至 2026-12-28 02:11 UTC](ARCHIVE_20261228.md) · [数据表](TABLES.md)

2026-12-29 15:15 UTC 核验。[01 合批与共享成本](projects/01/experiments/V313-cost-v1.md) · [换题复核](projects/01/experiments/V311-frozen-v1.md) · [二十步](projects/01/experiments/V306-endpoint-v1.md)。

|方向|已有证据|还不能推出什么|
|---|---|---|
|[01 共享 KV 和强化学习](projects/01/experiments/V313-cost-v1.md)|冻结同一权重，完整合批使耗时从 738.41 降至 556.55 秒。共享再降至 549.72 秒，峰值从 77.82 降至 53.82 GiB，命中从 926 降至 904/1024。|同并发吞吐只增 1.24%。新增 28 道混合题有 26 道原先全对。不能推断训练提速或学习改善。|
|[02 更新误差](projects/02/experiments/E299-E301-v1.md)|两次修正相对串行节省 81.80%，三例位移误差仍有 46–66%，通过 0/3。|比直接并行多花 41.94%。未测实际训练加速。|
|[04 组合推理](projects/04/README.md)|冻结单轮模型时，首选词与软词表传递都答对 1536/1536。仅靠已知 40 个身份拟合的连续映射，在另外 24 个身份上仅答对 31/1536。|这限制了当前映射。不能直接推断模型缺少中间信息，也不能把没有运行的条件算成失败。|
|[07 多教师蒸馏](projects/07/experiments/G1-dev-r168.md)|补齐九任务转移表。加接手后，保住旧题多排对 8/52 对，新增答对只多 0.5/50 对。|保留排序只比教师历史多 1.5 对。四选一少答对 79 题次。|


[研究数据库、逐项索引与审计](RESEARCH_DATA_AUDIT.md) · [勘误](CORRECTIONS.md)

[01 先导 A、B](projects/01/experiments/V294-baselines-v1.md) · [C](projects/01/experiments/V294-baselines-v2.md)


[02 原生参照](projects/02/experiments/E098-recovery-v1.md)　B 例两词排序恢复，原生首选仅排第 430。

[04 冻结实验六组计数](projects/04/experiments/P473-recovery-v2.md)。同一末操作换来源，岭回归的 737 对双错中有 717 对输出不同，双对仍为 0/768。原运行补录，无新增训练。

[01 勘误](projects/01/experiments/V305-failure-v2.md)　旧 32 题和新 384 题分别用 200、217 槽，成绩不变。

[01 概率复核](projects/01/experiments/V294-baselines-v6.md)　四批动作比值越界 6.31%，按文献阈值整条剔除 0/256。第四步缺极值，未测逐词加权。

[07 三种子复核](projects/07/experiments/F1-r171.md)　[六项计时](projects/07/experiments/F1-r177.md)已补齐，16 份终态仍未找到。

[01 版本核验](projects/01/experiments/V303-inputs-v2.md)　七项输入摘要匹配，开发题序 384/384 可复原。

[01 梯度核验](projects/01/experiments/V294-baselines-v7.md)　同布局逐词与并行相对误差均低于 0.0000046，仅一条短段。
