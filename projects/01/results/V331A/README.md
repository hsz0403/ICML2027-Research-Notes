# V331A · 96 道新题的结果和两次评估的对比数据

[新旧结果为何不同](../../experiments/V331A-vs-V321-v1.md) · [96 题实测](../../experiments/V331A-D96-v1.md) · [旧 16 题](../../experiments/V321-eight-steps-v1.md)

先看 [matched.csv](compare-D16-v1/matched.csv)。共享模型训练前为 S0，八步硬标签微调后为 H8。旧 16 题里，原来答错的 7 题有 4 道转对，原来答对的 9 题没有丢。新 96 题里对应数字为 15/26 和 14/70。两个面板共享 H8 权重，题目与生成随机流均不同。

## V331A-Run · 一次冻结评估，8 张表

每题每组一次生成，F0、S0、H8 回答相同题目。总计 288 条回答。汇总和分档使用相同记录，不能把两者相加。开发面板的匿名行号从 0 开始。

| 文件 | 行数 | 如何读 |
|---|---:|---|
| [per_seed](v1/per_seed.csv) | 9 | 三组分别给出全体和两个难度档。strict 是严格答对数，ended 是自然停止数，end_correct 要求两者同时成立。think_closed 只要求结束思考。 |
| [paired_strict](v1/paired_strict.csv) | 9 | 甲减乙的严格正确率差。a_only 和 b_only 为各自独对题数。pp、low、high 以百分点计，exact 为双侧精确 McNemar 检验值。 |
| [joint_strict](v1/joint_strict.csv) | 8 | 每个三位组合按 F0、S0、H8 顺序，1 表示该组严格答对。八行计数之和为 96。 |
| [eos_pairs](v1/eos_pairs.csv) | 13 | F0 对 S0 和 H8 对 S0 的非空分组。strict_diff 是甲减乙的对错差，0 表示同对或同错。 |
| [cuts](v1/cuts.csv) | 15 | 三组各五个截点。每格分母 96。重读同一条生成，在更短预算下未另行采样。 |
| [candidates_summary](v1/candidates_summary.csv) | 3 | 各列为轨迹数量。first_correct 指任意位置有正确数值框，first_correct_post 仅计思考结束后出现的正确框。 |
| [examples](v1/examples.csv) | 18 | 六个匿名例子，每例三组各一行。think_end 是首次结束思考的位置，missing 表示未收录。 |
| [cost_by_arm](v1/cost_by_arm.csv) | 3 | 各组词元数、耗时、吞吐和存储。process_s 含启动与加载。history_bytes、prompt_bytes、peak 和 reserved 以字节计。 |

sample_seed、draw_seed 和 bootstrap_seed 分别用于抽题、生成和统计重抽。三种用途不构成三个独立训练种子。

## V331A-Run.compare-D16.v1 · 既有数据复算，5 张表

| 文件 | 行数 | 如何读 |
|---|---:|---|
| [matched](compare-D16-v1/matched.csv) | 6 | 两套题各有总体和两个难度档。gain 为错转对，loss 为对转错。条件比例用对应的原错题数和原对题数作分母。net_pp 的分母是该行全部题。 |
| [by_eos](compare-D16-v1/by_eos.csv) | 8 | 两套题各按 H8 和 S0 是否自然停止分成四格。未控制停止原因，不能据此推断因果。 |
| [joint](compare-D16-v1/joint.csv) | 8 | 两套题在三组正确组合上的计数。D16 和 D96 使用不同的题。 |
| [old_methods](compare-D16-v1/old_methods.csv) | 3 | 旧题上的 E、O、H 相对 S0 的转对、转错题号。H 即本次的 H8。E、O 未在 D96 评估。 |
| [finite_subsets](compare-D16-v1/finite_subsets.csv) | 291 | 对各档无放回取 8 题的组合数精确枚举。分别以 D96 为固定总体，或把两套题按档重分做可交换性敏感性检查。 |

枚举表每行的 probability 为 ways 除以同一模式的 total。组合数很大，重算时请按整数读取。D96_only 模式下对 net 至少为 4 的行求和得到 4.71%。另一模式令 k 为抽出的 16 题净增数，比较 k/16 与 (5−k)/96 的绝对差，达到原观察差值 4/16−1/96 的比例为 13.51%。这是事后检查，不能给出一次训练成功的概率。
