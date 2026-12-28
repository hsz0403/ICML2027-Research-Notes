# 最新研究摘要

[总览](README.md) · [历史记录，保留至 2026-12-28 02:11 UTC](ARCHIVE_20261228.md) · [数据表](TABLES.md)

2026-12-28 UTC 开发记录。[01 三次运行共计 1.2768 卡时](projects/01/experiments/V305-timing-v3.md)。

|方向|已有证据|还不能推出什么|
|---|---|---|
|[01 共享 KV 和强化学习](projects/01/experiments/V303-frozen-v1.md)|共享采样，训练五步。384 道开发题上，完整学习器与共享学习器在共享部署答对 334 和 315 题，完整部署答对 350 和 334 题。|只在首批共用轨迹。一个训练种子，两种部署下的组间差接近，不能断定匹配更差。|
|[02 缓存恢复](projects/02/experiments/E098-recovery-v1.md)|四例 2222 历史仅改最终读取，首词恢复 0/4。[1222 对照](projects/02/experiments/E100.md)能复现四例完整短答，严格正确仅 1/4。|四例无驱逐，无法据此判断总体加速。|
|[04 组合推理](projects/04/README.md)|冻结单轮模型时，首选词与软词表传递都答对 1536/1536。仅靠已知 40 个身份拟合的连续映射，在另外 24 个身份上仅答对 31/1536。|这限制了当前映射。不能直接推断模型缺少中间信息，也不能把没有运行的条件算成失败。|
|[07 多教师蒸馏](projects/07/experiments/G1-dev-r168.md)|补齐九任务转移表。加接手后，保住旧题多排对 8/52 对，新增答对只多 0.5/50 对。|保留排序只比教师历史多 1.5 对。四选一少答对 79 题次。|

[01 早期控制](projects/01/README.md) · [02 回滚计时](projects/02/README.md)

[研究数据库、逐项索引与审计](RESEARCH_DATA_AUDIT.md) · [勘误](CORRECTIONS.md)

[01 先导 A、B](projects/01/experiments/V294-baselines-v1.md) · [C](projects/01/experiments/V294-baselines-v2.md)

[01 同题四格表](projects/01/experiments/V294-baselines-v3.md)　B、C 分歧仅 4 和 5 题，未分胜负。

[02 原生参照](projects/02/experiments/E098-recovery-v1.md)　B 例两词排序恢复，原生首选仅排第 430。

[04 冻结实验六组计数](projects/04/experiments/P473-recovery-v2.md)。同一末操作换来源，岭回归的 737 对双错中有 717 对输出不同，双对仍为 0/768。原运行补录，无新增训练。

[01 勘误](projects/01/experiments/V305-failure-v2.md)　旧 32 题和新 384 题分别用 200、217 槽，成绩不变。

[01 概率复核](projects/01/experiments/V294-baselines-v6.md)　四批动作比值越界 6.31%，按文献阈值整条剔除 0/256。第四步缺极值，未测逐词加权。

[07 三种子复核](projects/07/experiments/F1-r171.md)　两组复核数与原表一致，16 份终态未找到，两臂有推理差分。

[01 版本核验](projects/01/experiments/V303-inputs-v2.md)　七项输入摘要匹配，开发题序 384/384 可复原。

[01 梯度核验](projects/01/experiments/V294-baselines-v7.md)　同布局逐词与并行相对误差均低于 0.0000046，仅一条短段。
