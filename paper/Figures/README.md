# 论文图表目录

> 2026-12-15：U1正式主模型，十条件三间隔、共同目标与完整视频均已补齐；固定10%参考的完整视频SSIM .9043、聚合PSNR 28.788 dB。新SFP元数据与补采窗口审计已完成；历史数组仍不可复读。Evaluation按总体系统→影响因素→消融组织。 [最新核查报告](../../docs/evaluation/U1_System_Evaluation_20261215.md)

> 2026-12-14：统一320×240蛇形扫描；新增300 kSPS五档衰减与原五档速率共270,000条接收记录。U1十条件L=10融合29.549 dB、较匹配SFP +5.124 dB（场景CI [4.532,5.803]）；A1/U1密度均值已纠正，尚有缓存/元数据与共同目标审计待补。 [最新核查报告](../../docs/evaluation/Attenuation_Unified_Results_20261214.md)

> **2026-12-10 第三轮整合（当前）**：[最终实验结果与证据索引](../../docs/evaluation/Final_Experiment_Results_20261210.md)。以下旧版本描述保留为历史记录；冲突时以最终报告及最新论文为准。

这里存放正式论文采用的 PDF/PNG 矢量或位图，不继承旧课题图表和作者照片。项目已有 SVG 原图见 [docs/figures](../../docs/figures/)。建议从已有 SVG 按最终论文版式转换为 PDF 后放在本目录，保留原始 SVG 和数据溯源；正文使用相对路径，如 `\includegraphics[width=\columnwidth]{system_overview.pdf}`。不需要 shell-escape。

已转换为同名 PDF 的图源：
- [系统总体结构](../../docs/figures/system/fig01_hybrid_video_node.svg)
- [射频拓扑](../../docs/figures/hardware/fig09_backscatter_topology.svg)
- [参考周期 调度与资源模型](../../docs/figures/system/fig10_gop_resource.svg)
- [实测模拟链路](../../docs/figures/link/fig11_measured_link.svg)
- [五档模拟恢复结果](../../docs/figures/reconstruction/fig14_analog_restoration.svg)

硬件幅相原始曲线、实际平台照片、真实测试帧视觉对照与系统能耗/资源图待整理；不要用示意结果代替实测。

## 第二轮可编辑论文图（已接入正文）

新图由 TikZ/PGFPlots 直接编译为矢量图，不需要额外生成 PDF 或 shell-escape。旧的七幅汇报式 PDF 保留供历史对照，不再被正文引用。

| 图源 | 依据 |
|---|---|
| system_architecture.tex / gop_schedule.tex | SystemOverview，通用 参考周期，区分理想 数字参考 与实际模拟 |
| rf_topology.tex | HardwareDesign，功能拓扑及准静态侧带模型，非网表 |
| protocol_structure.tex | hybrid_receive 固定协议、蛇形索引 |
| link_retention.tex | hybrid_receive @ 03732398 的 analysis/results/stage2/spatial_rate_bootstrap.csv（270 场景 CI） |
| network_architecture.tex | hybrid_compansation @ bf0f8514 的 analog_models.py、build_analog_warped_cache.py |
| gop5_performance.tex | 同上版本 runs/analog_v3_v1/test_best.json、paired_v3_vs_prior.json，先验及曲线端点按报告精度 |
| gop_tradeoff.tex | 同版本 README 的 L=10 无遮挡+SSIM 同权重跨 参考周期 |
| eight_condition_gain.tex | hybrid_compansation @ d9583def 的 runs/paired_v3_final_vs_teacher JSON；区间按正文精度 |
| reference_diagnostics.tex | hybrid_receive Stage 2 L=17 简单融合；analog-v3 L=5 固定模型替换 |

图中颜色辅以标记和线型。新图源仍需整篇 XeLaTeX 编译、逐页检查实际浮动位置和尺寸。原始硬件 VNA 曲线、真实测试帧视觉对照与系统资源图待实测。

## 固定版本实测分析原图（已插入链路章节）

以下 PDF 从 hybrid_receive @ 03732398b6572008e4c1e0dc5b243fcd4def0e54 原样复制，blob SHA 与上游相同。它们是实际测量分析图，不是新绘的示意图；下一轮可依据上游绘图脚本统一字号和面板，不改变数据。

| 文件 | 原始来源 | Git blob |
|---|---|---|
| [iq_gray_amplitude_phase.pdf](measured/iq_gray_amplitude_phase.pdf) | [源图](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/analysis/results/stage3/figures/10_iq_gray_amplitude_phase_response.pdf) | `5ec25cf0c73bb8f8d095c35bd4e110159394b47e` |
| [iq_step_response.pdf](measured/iq_step_response.pdf) | [源图](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/analysis/results/stage4/figures/04_sample_level_barker_step_response.pdf) | `df6db44382c0069790d98dfae6be6d6bc9b9ae26` |
| [group_fir_response.pdf](measured/group_fir_response.pdf) | [源图](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/analysis/results/stage5/figures/04_group_continuous_bmp_model.pdf) | `9fc679fc40537ac8c6c23fab1b573c9a34efeb5c` |
| [ideal_measured_spectrum.pdf](measured/ideal_measured_spectrum.pdf) | [源图](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/analysis/results/stage2/figures/05_ideal_vs_measured_modulation_spectrum.pdf) | `9df558879396bd1056a67601cbc70bb427c562ba` |

- `receiver_pipeline.tex`：接收机实际数据流与滤波前 IQ 分流，依据 hybrid_receive @ 03732398 的 RECEIVER_IMPLEMENTATION.md / RECEIVED_DATA_GUIDE.md。

2026-12-05：`burst_early_fusion.tex` 依据 [BurstNAFNet 源码](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/analog_models.py)，`burst_gop_latest.tex` 依据该提交 `runs/analog_burstk6_base48_30k_ssim_v1/{test_best,cross_gop5,cross_gop20}.json`。旧 V3 图继续作为对照，不标为最新最优。尚未编译检查。

2026-12-05 论文叙事整合：`gop5_performance.tex` 改为 L=5 原始/先验/V3/BurstK6 与 L=10 base48 相对 base32 配对增益双面板；右图源自 `runs/analog_burstk6_base48_30k_ssim_v1/paired_vs_base32.json`。`gop_tradeoff.tex` 保留历史 V3 源，不再作为正文主图。旧表的匹配先验增益仍在正文报告。

2026-12-06：主图改用 base64 EMA 与四成员集成（0935d3d 的 test_best_ema/cross_gop5 与 analog_ensemble_seeds_gop*.json）；L=20 保留 621954a 的 base48 数据。

`key_quality_sweep.tex`：依据 [L=5](https://github.com/RBzhang/hybrid_compansation/blob/e5b6379a270f35a263eb4a776ecef030b9646bd0/runs/key_robustness_gop5.json) 和 [L=10](https://github.com/RBzhang/hybrid_compansation/blob/e5b6379a270f35a263eb4a776ecef030b9646bd0/runs/key_robustness_gop10.json) 五档均值计算相对同一子集 clean 的损失；只改独立已预对齐 数字参考 槽。未验证实际数字包错误。

2026-12-07：`key_quality_sweep.tex` 替换为同种子 Base/DA 四曲线，来源 6e768c62b04a28d3b21e68b418b5decbf845c1cc 的四个 key_robustness_gop{5,10}_{base,deg}.json；图中损失相对各自 clean，表中增益为同条件 DA−Base。原无种子数据保留在历史提交与报告。

新增 `measured/attenuation_raw_quality.pdf`、`measured/attenuation_flat_iq.pdf` 与 `final/attenuation_u1_*.pdf`，均为固定上游PDF快照，详见最新核查报告。
