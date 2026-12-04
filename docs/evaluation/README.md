# 实验评估与证据索引

| 核查报告 | 实验口径 | 汇总指标 |
|---|---|---|
| [八条件恢复](Restoration_Results.md) | 320×180、GOP10、逐条件训练、理想 GT Key | [CSV](data/window_v3_final_metrics.csv) |
| [五档模拟 v2 恢复](Analog_Restoration_Results.md) | 320×240、100–500 kSPS、GOP5/10/20、多速率共享模型、理想 GT Key | [CSV](data/analog_v3_metrics.csv) |

两组为相同 REDS 源视频的不同真实接收批次，CSV 是图表汇总指标，不是逐帧原始结果。

## 上游固定证据

- [hybrid_receive @ 03732398](https://github.com/RBzhang/hybrid_receive/tree/03732398b6572008e4c1e0dc5b243fcd4def0e54)：接收协议、IQ、真实模拟链路 Stage 1–5 分析。
- [hybrid_compansation main @ d9583def](https://github.com/RBzhang/hybrid_compansation/tree/d9583defe74efa640375aec5bd0f450b14769793)：八条件训练、网络及评估。
- [hybrid_compansation feat/analog-v3 @ bf0f8514](https://github.com/RBzhang/hybrid_compansation/tree/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56)：五档速率、GOP、消融与配对统计。

论文实验入口：[Evaluation.tex](../../paper/Section/Evaluation.tex)。真实数字 Key、系统能效与资源优势仍需独立证据。
