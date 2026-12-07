# 实验评估与证据索引

| 核查报告 | 实验口径 | 汇总指标 |
|---|---|---|
| [八条件恢复](Restoration_Results.md) | 320×180、GOP10、专用与八条件共享、理想 GT Key | [专用 CSV](data/window_v3_final_metrics.csv) / [历史共享 CSV](data/window_v3_shared_latest_metrics.csv) / [最终无 FiLM CSV](data/window_v3_nofilm_20261206.csv) |
| [五档模拟 v2 恢复](Analog_Restoration_Results.md) | 320×240、100–500 kSPS、GOP5/10/20、多速率共享模型、理想 GT Key | [V3 CSV](data/analog_v3_metrics.csv) / [历史早融合 CSV](data/analog_burst_latest_metrics.csv) / [base64及集成 CSV](data/analog_base64_20261206.csv) |

两组为相同 REDS 源视频的不同真实接收批次，CSV 是图表汇总指标，不是逐帧原始结果。

## 上游固定证据

- [hybrid_receive @ 03732398](https://github.com/RBzhang/hybrid_receive/tree/03732398b6572008e4c1e0dc5b243fcd4def0e54)：接收协议、IQ、真实模拟链路 Stage 1–5 分析。
- [hybrid_compansation main @ d9583def](https://github.com/RBzhang/hybrid_compansation/tree/d9583defe74efa640375aec5bd0f450b14769793)：八条件训练、网络及评估。
- [hybrid_compansation feat/analog-v3 @ bf0f8514](https://github.com/RBzhang/hybrid_compansation/tree/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56)：五档速率、GOP、消融与配对统计。

论文实验入口：[Evaluation.tex](../../paper/Section/Evaluation.tex)。真实数字 Key、系统能效与资源优势仍需独立证据。

## 2026-12-05 历史证据

2026-12-05 最新：五档模拟 v2 的 BurstNAFNet 早融合（6 邻居+2 Key、base48、34k）同权重 GOP5/10/20 平均30.34/29.05/27.84 dB；八条件共享 Window v3（FiLM+蒸馏+重损伤微调27.5k）平均31.27 dB，相对八专用模型有符号差−0.038 dB（绝对差0.116）。两组同源不同接收批次，仍为理想 Key 离线结果。burst 无独立 Key 槽的实验仍可能从邻居槽获得真值 Key，不能称为纯模拟无 Key 基线。

- [main @ 3cdee39](https://github.com/RBzhang/hybrid_compansation/tree/3cdee39b218b256d5c922dbc56e3ca9454542d5b)
- [feat/analog-v3 @ 621954a](https://github.com/RBzhang/hybrid_compansation/tree/621954a33797a89794114f275adbaf7196dd2742)

## 2026-12-06 当前证据

2026-12-06 最新：五档早融合 BurstK6 base64/52k EMA 主单模型 GOP5/10 平均30.65/29.34 dB（GOP5 相对原始+9.58 dB、SSIM .916），两次训练的 EMA/raw 四成员集成30.83/29.49 dB；GOP20 仅有历史 base48 的27.84 dB。八条件最终无 FiLM 27.5k共享融合模型平均31.266 dB，较专用模型低0.045 dB，相对匹配NAFNet平均配对+1.800 dB。两批仍为理想 Key 双向离线测试；meta_gate 仍存在，且无独立Key槽的 Burst 仍可能获得真值 Key。实际数字支路与系统资源收益待验证。

- [feat/analog-v3 @ 0935d3d](https://github.com/RBzhang/hybrid_compansation/tree/0935d3d65eb3468877675e5f4c0088050c6348d8)
- [main @ b56d58c](https://github.com/RBzhang/hybrid_compansation/tree/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd)

- [Key 槽退化扫描 @ e5b6379](https://github.com/RBzhang/hybrid_compansation/tree/e5b6379a270f35a263eb4a776ecef030b9646bd0)：固定 base64、GOP5/10 各2000帧，独立已预对齐 Key 槽扰动，见五档核查报告与论文。

## 2026-12-07 当前证据

2026-12-07：五档分支新增退化感知训练（base64/52k EMA），完整 GOP10 干净 Key 29.340→29.153 dB，代价0.187 dB；同种子2000帧/每GOP的独立已预对齐 Key 槽扰动下，30 dB 像素噪声的恢复损失 GOP5/10 从2.22/1.58降至0.36/0.30 dB，20 dB 噪声同条件收益5.21/4.00 dB。仍可能存在干净 Key 派生邻居，非完整数字无线鲁棒性。理想 Key 主模型及八条件共享结果不变。

[源版本](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/docs/ANALOG_ADAPTATION.md) · [退化扫描 CSV](data/analog_key_degrade_20261207.csv) · [完整 clean CSV](data/analog_key_degrade_clean_20261207.csv)。前一次无种子扫描保留为历史记录，论文采用新固定种子对照。
