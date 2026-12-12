# 最终恢复实验图表

> **2026-12-11 八档最新论文口径（替代下方历史七档）**：[八档核查报告](../../../docs/evaluation/Wired8_Paper_Results.md)。原始−30 dB存在，旧manifest白名单遗漏，现恢复27000帧。0/10/20/30/40/50/60/70 dB共216000接收记录、19440模拟测试目标、21600完整测试帧；27共同场景×8=216组合全正。PRAF-S 31.369 dB，配对+1.679 [1.4683,1.9147] dB，Q25 79.05%；完整Hybrid SSIM .928496（Raw .588199、SFP .882000），Q25 81.144%，未压缩数字载荷减少90%。原共享权重固定，新增30 dB匹配SFP及专用模型训练；八档专用均值31.435 dB，共享较其低0.066 dB；FiLM及错配仍为原七档选定条件；不含wireless。下方原七档数字及图作为历史记录，不用于新八档总体结论。

> **2026-12-11 系统对照更新**：新增完整视频四系统对照：五档20%参考Hybrid SSIM .932844（Raw .513412、SFP .697860），Q25 77.089%；未压缩数字有效载荷较理想全数字减少80%。七档10%参考Hybrid SSIM .928705（Raw .572338、SFP .879075），Q25 80.0265%，数字载荷减少90%。完整集包含参考，不能和原模拟目标统计混用；GT是理想无损假设，不是实际数字链路或总资源优势。 [完整报告](../../../docs/evaluation/System_Baseline_Results_20261211.md)。


上游固定版本 [analog](https://github.com/RBzhang/hybrid_compansation/tree/b9fa785ef6feea3d94fdb65adf58bebc929ead7d/runs/paper_figures_final_20261210) / [wired7](https://github.com/RBzhang/hybrid_compansation/tree/9aaaa941596803d9839d37f695c0c4d1c47a793a/runs/paper_figures_wired7_final_20261210)。14个原PDF复制时逐个核对Git blob SHA。主实验另用PGFPlots同数据重绘以区分SFP-12k/24k，旧PDF保留。图表数据见 [最终证据报告](../../../docs/evaluation/Final_Experiment_Results_20261210.md)。

| 文件 | 上游 | 使用 |
|---|---|---|
| flow_source.pdf | F-A1_flow_source | 预对齐 |
| main_restoration.tex / .pdf | F-A2_main、a2_gates、A2R/summary | tex为正文，PDF原图 |
| joint_gates.pdf | F-A2_gates | 原非参考质量门槛图，保留归档 |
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

物理自变量数值横轴，纵向非对称CI；正衰减当时实验清单未包含30 dB（非未采集）。热图、ECDF与分类不机械转置。历史图保留但不再重复引用。上游figure_index.csv部分子图字段未正确转义，故此处采用独立映射。实际版面须编译视觉验收。

## 完整视频系统对照（2026-12-11）

| 文件 | 固定上游 | 用途 |
|---|---|---|
| system_ratio_quality.pdf | [F-S1](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 正文完整视频SSIM、Q25/Q30、数字载荷 |
| system_wired7_quality.pdf | [W-S2](https://github.com/RBzhang/hybrid_compansation/tree/ccbe710521779911987b3f75fbd192f148b0e12f/runs/system_baselines_wired7_20261211) | 正文七档完整视频SSIM/MSE/Q25 |
| system_rate_quality.pdf | [F-S2](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 补充五档速率 |
| system_reference_only.pdf | [F-S4](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 补充仅参考低成本生成 |
| system_wired7_qualitative.pdf | [W-S3](https://github.com/RBzhang/hybrid_compansation/tree/ccbe710521779911987b3f75fbd192f148b0e12f/runs/system_baselines_wired7_20261211) | 归档重标注版本，正文沿用原拆分图 |

五个PDF复制时Git blob SHA一致。主实验F-S3沿用原四列图及裁剪，重标注PDF留在上游，不重复加入高大通栏图。完整视频和模拟目标分开；GT不设有限PSNR。未重新编译。

## 八档最新正文图

- wired8_three_panel.pdf ← fig_w1_wired8_panel.pdf
- wired8_scene_gain.pdf ← fig_w6_wired8_scene_gain.pdf
- system_wired8_quality.pdf ← fig_ws2_wired8_full_video.pdf

固定上游 [f0ec7e5](https://github.com/RBzhang/hybrid_compansation/tree/f0ec7e549827eec91c9cf9b8b4db0fcd18e2e643)，三图blob SHA逐一核对一致，原定性图仍按原viewport排版，W4仍为原七档selected。未完成完整PDF编译。

八档补充归档：wired8_joint_ci.pdf、wired8_scene_rho.pdf、wired8_scene_ecdf.pdf、wired8_scene_correlation.pdf、wired8_mismatch_selected7.pdf、system_wired8_qualitative_selected.pdf、system_wired8_neg30.png（seq262/frame68，中位收益）。全部与固定上游对应原图blob SHA一致；错配仅七档，定性为代表样本。正文保留原定性拆分布局，避免额外浮动页。

2026-12-12：三联图更新为完整八档Specialist对照，另同步W3/W6及W-S2重生成PDF，共7张，与上游 [f467e2f](https://github.com/RBzhang/hybrid_compansation/tree/f467e2fd558c479c3ecf35562ee4bce0b8f94752) blob SHA一致。旧七档图保留；W4及FiLM仍仅原七档。完整PDF尚未编译。
