# 最终恢复实验图表

> 2026-12-15：U1正式主模型，十条件三间隔、共同目标与完整视频均已补齐；固定10%参考的完整视频SSIM .9043、聚合PSNR 28.788 dB。新SFP元数据与补采窗口审计已完成；历史数组仍不可复读。Evaluation按总体系统→影响因素→消融组织。 [最新核查报告](../../../docs/evaluation/U1_System_Evaluation_20261215.md)

> 2026-12-14：统一320×240蛇形扫描；新增300 kSPS五档衰减与原五档速率共270,000条接收记录。U1十条件L=10融合29.549 dB、较匹配SFP +5.124 dB（场景CI [4.532,5.803]）；A1/U1密度均值已纠正，尚有缓存/元数据与共同目标审计待补。 [最新核查报告](../../../docs/evaluation/Attenuation_Unified_Results_20261214.md)

上游固定版本 [analog](https://github.com/RBzhang/hybrid_compansation/tree/b9fa785ef6feea3d94fdb65adf58bebc929ead7d/runs/paper_figures_final_20261210)。原PDF复制时逐个核对Git blob SHA。主实验另用PGFPlots同数据重绘以区分SFP-12k/24k，旧PDF保留。图表数据见 [最终证据报告](../../../docs/evaluation/Final_Experiment_Results_20261210.md)。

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

## 完整视频系统对照（2026-12-11）

| 文件 | 固定上游 | 用途 |
|---|---|---|
| system_ratio_quality.pdf | [F-S1](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 正文完整视频SSIM、Q25/Q30、数字载荷 |
| system_rate_quality.pdf | [F-S2](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 补充五档速率 |
| system_reference_only.pdf | [F-S4](https://github.com/RBzhang/hybrid_compansation/tree/0d78900a454c160ac572b485e65228d3b69e641d/runs/system_baselines_20261211) | 补充仅参考低成本生成 |

保留PDF复制时Git blob SHA一致。主实验F-S3沿用原四列图及裁剪，重标注PDF留在上游，不重复加入高大通栏图。完整视频和模拟目标分开；GT不设有限PSNR。未重新编译。

## 2026-12-14 十条件统一模型

- `attenuation_u1_psnr.pdf`：U1 L10五档衰减恢复图，正文引用。
- `attenuation_u1_gates.pdf`、`attenuation_u1_fullvideo.pdf`：L10联合达标率、完整视频归档。均来自固定上游 ec10256，未重绘。

- `u1_system_overview.tex`：Evaluation首图，完整系统四指标、固定10%参考。
- `u1_condition_effects.tex`：第二组图，固定L10速率/衰减PSNR和SSIM。
- `F-REV1_u1_density.pdf`：三参考比例；`F-REV2_source_ablation.pdf`、`D3_aligned_key_psnr_by_distance.pdf`、`F-AT5_qualitative_low_gain.pdf`为上游归档（A1样例不能充当U1）。
