# 七档受控有线衰减：论文最终展示口径

固定上游 [main @ 9aaaa94](https://github.com/RBzhang/hybrid_compansation/tree/9aaaa941596803d9839d37f695c0c4d1c47a793a/runs/paper_figures_wired7_final_20261210)。[完整最终实验报告](Final_Experiment_Results_20261210.md)。

仅展示七档受控有线衰减；正值A=0/10/20/40/50/60/70 dB，对应原condition 0/−10/−20/−40/−50/−60/−70 dB。189,000接收记录，17,010模拟目标（L10每档2430），27共同测试场景。沿用原八条件混合训练的无FiLM PRAF-S权重，不重训或重选；原八条件结果作为历史归档。

| A (dB) | Raw | SFP | 专用 | PRAF-S | 增益 | 场景级95% CI | SSIM | Q25 |
|---:|---:|---:|---:|---:|---:|---|---:|---:|
|0|23.007|31.895|33.399|33.425|1.530|[1.359,1.717]|.9598|98.02%|
|10|23.043|31.829|33.270|33.322|1.494|[1.315,1.689]|.9571|97.04%|
|20|23.301|31.868|33.390|33.179|1.311|[1.150,1.487]|.9565|97.24%|
|40|23.235|31.532|33.021|32.892|1.360|[1.189,1.549]|.9534|97.28%|
|50|22.984|29.845|31.793|31.653|1.808|[1.611,2.027]|.9374|94.86%|
|60|20.056|27.213|29.635|29.525|2.312|[2.041,2.619]|.8951|53.33%|
|70|14.923|23.132|25.514|25.470|2.338|[1.956,2.782]|.7862|6.87%|
|均值|21.507|29.616|31.432|31.352|1.736|[1.5225,1.9732]|.9208|77.81%|

Q25为PSNR≥25且SSIM≥.90。七档联合CI按相同27场景跨条件联合抽样；不是平均各档CI端点。189个场景×条件均正，场景均值范围.7093–5.7309 dB；原场景CSV独立复算1.7360201058 dB。配对胜率92.0–98.7%。专用模型平均增益1.815 dB；原FiLM共享31.359 dB。

新三联图使用真实数值衰减横轴、纵向非对称场景CI，30dB无测量点：[PDF](../../paper/Figures/final/wired7_three_panel.pdf)。[四组定性图](../../paper/Figures/final/wired7_qualitative.pdf)；[错配](../../paper/Figures/final/wired7_mismatch.pdf)；[七档完整场景收益分布](../../paper/Figures/final/wired7_scene_gain.pdf)。

数据入口：[七档逐档指标](data/final_20261210/wired7/w1r_data.csv)、[189场景记录](data/final_20261210/wired7/w3r_scene_stats.csv)、[联合CI](data/final_20261210/wired7/w3r_summary.json)。旧window_v3_wired7_*.csv及历史图为此前快照，不用于当前CI。

单参考空间平移损失.087–.222 dB，整组错配1.048–1.887 dB；60dB诊断Q25 53.3→9.96%。在线对齐与预计算在同缓存先验、同源条件下逐像素一致；不含SFP重算，不采用绝对整链计时。此实验不是实际无线传播/数字支路验证。


2026-12-11：[完整条件修订来源](https://github.com/RBzhang/hybrid_compansation/tree/7faa8d72e9976111849199f542a307a4c2e03afc/runs/paper_figures_wired7_full_conditions_20261211)。七档各27共同场景的189条场景统计均纳入正文图（30 dB未测）。原CSV与既有归档一致，直接复算均值1.7360201058 dB；原置信区间不变。补充图：[七档相关系数](../../paper/Figures/final/wired7_scene_rho.pdf)、[七档ECDF](../../paper/Figures/final/wired7_scene_ecdf.pdf)、[四档代表性相关分面](../../paper/Figures/final/wired7_scene_correlation_selected.pdf)。数据见 [完整条件快照](data/wired7_full_conditions_20261211/)。
