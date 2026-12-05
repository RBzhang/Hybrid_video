# 实验评估与证据索引

| 核查报告 | 实验口径 | 汇总指标 |
|---|---|---|
| [八条件恢复](Restoration_Results.md) | 320×180、GOP10、专用与八条件共享、理想 GT Key | [专用 CSV](data/window_v3_final_metrics.csv) / [共享 CSV](data/window_v3_shared_latest_metrics.csv) |
| [五档模拟 v2 恢复](Analog_Restoration_Results.md) | 320×240、100–500 kSPS、GOP5/10/20、多速率共享模型、理想 GT Key | [V3 CSV](data/analog_v3_metrics.csv) / [早融合 CSV](data/analog_burst_latest_metrics.csv) |

两组为相同 REDS 源视频的不同真实接收批次，CSV 是图表汇总指标，不是逐帧原始结果。

## 上游固定证据

- [hybrid_receive @ 03732398](https://github.com/RBzhang/hybrid_receive/tree/03732398b6572008e4c1e0dc5b243fcd4def0e54)：接收协议、IQ、真实模拟链路 Stage 1–5 分析。
- [hybrid_compansation main @ d9583def](https://github.com/RBzhang/hybrid_compansation/tree/d9583defe74efa640375aec5bd0f450b14769793)：八条件训练、网络及评估。
- [hybrid_compansation feat/analog-v3 @ bf0f8514](https://github.com/RBzhang/hybrid_compansation/tree/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56)：五档速率、GOP、消融与配对统计。

论文实验入口：[Evaluation.tex](../../paper/Section/Evaluation.tex)。真实数字 Key、系统能效与资源优势仍需独立证据。

## 2026-12-05 当前证据

2026-12-05 最新：五档模拟 v2 的 BurstNAFNet 早融合（6 邻居+2 Key、base48、34k）同权重 GOP5/10/20 平均30.34/29.05/27.84 dB；八条件共享 Window v3（FiLM+蒸馏+重损伤微调27.5k）平均31.27 dB，相对八专用模型有符号差−0.038 dB（绝对差0.116）。两组同源不同接收批次，仍为理想 Key 离线结果。burst 无独立 Key 槽的实验仍可能从邻居槽获得真值 Key，不能称为纯模拟无 Key 基线。

- [main @ 3cdee39](https://github.com/RBzhang/hybrid_compansation/tree/3cdee39b218b256d5c922dbc56e3ca9454542d5b)
- [feat/analog-v3 @ 621954a](https://github.com/RBzhang/hybrid_compansation/tree/621954a33797a89794114f275adbaf7196dd2742)
