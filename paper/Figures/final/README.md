# 最终恢复实验图表

上游固定版本 [analog](https://github.com/RBzhang/hybrid_compansation/tree/b9fa785ef6feea3d94fdb65adf58bebc929ead7d/runs/paper_figures_final_20261210) / [wired7](https://github.com/RBzhang/hybrid_compansation/tree/9aaaa941596803d9839d37f695c0c4d1c47a793a/runs/paper_figures_wired7_final_20261210)。14个原PDF复制时逐个核对Git blob SHA。主实验另用PGFPlots同数据重绘以区分SFP-12k/24k，旧PDF保留。图表数据见 [最终证据报告](../../../docs/evaluation/Final_Experiment_Results_20261210.md)。

| 文件 | 上游 | 使用 |
|---|---|---|
| flow_source.pdf | F-A1_flow_source | 预对齐 |
| main_restoration.tex / .pdf | F-A2_main、a2_gates、A2R/summary | tex为正文，PDF原图 |
| joint_gates.pdf | F-A2_gates | 每档2160 |
| main_qualitative.pdf | 第一轮A2/qualitative | 真实主实验 |
| reference_density.pdf | F-A3_density | 公共目标密度 |
| six_degradations.pdf | F-A4_degradation | 六类失真 |
| xiph_motion.pdf | F-A5_motion | 内容变化 |
| digital_ablation.pdf | F-A6_gt_free | 数字参考 |
| source_degradation.pdf | F-A8_absolute | 补充 |
| source_flow_pair.pdf | F-A8_paired | 估流路径 |
| wired7_three_panel.pdf | fig_w1_final_three_panel | 七档三联 |
| wired7_qualitative.pdf | fig_w2_final_four_groups | 四组真实样本 |
| wired7_mismatch.pdf | fig_w4_final_mismatch | 错配 |
| wired7_scene_gain.pdf | [2026-12-11 全七档 fig_w6_final_scene_gain](https://github.com/RBzhang/hybrid_compansation/tree/7faa8d72e9976111849199f542a307a4c2e03afc/runs/paper_figures_wired7_full_conditions_20261211) | 正文单栏：七档各27场景，189个场景–条件组合；实际衰减横轴、纵向场景CI |
| wired7_scene_rho.pdf | 同一提交 fig_w6_final_rho | 补充分析：七档Pearson相关系数 |
| wired7_scene_ecdf.pdf | 同一提交 fig_w6_final_ecdf | 补充分析：七档场景收益ECDF |
| wired7_scene_correlation_selected.pdf | 同一提交 fig_w6_final_correlation | 补充分析：明确标注0/50/60/70 dB四档代表性分面，非全部档位 |

物理自变量数值横轴，纵向非对称CI；正衰减30dB无观测。热图、ECDF与分类不机械转置。历史图保留但不再重复引用。上游figure_index.csv部分子图字段未正确转义，故此处采用独立映射。实际版面须编译视觉验收。
