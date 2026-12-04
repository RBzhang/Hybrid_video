# 论文图表目录

这里存放正式论文采用的 PDF/PNG 矢量或位图，不继承旧课题图表和作者照片。项目已有 SVG 原图见 [docs/figures](../../docs/figures/)。建议从已有 SVG 按最终论文版式转换为 PDF 后放在本目录，保留原始 SVG 和数据溯源；正文使用相对路径，如 `\includegraphics[width=\columnwidth]{system_overview.pdf}`。不需要 shell-escape。

已转换为同名 PDF 的图源：
- [系统总体结构](../../docs/figures/system/fig01_hybrid_video_node.svg)
- [射频拓扑](../../docs/figures/hardware/fig09_backscatter_topology.svg)
- [GOP 调度与资源模型](../../docs/figures/system/fig10_gop_resource.svg)
- [实测模拟链路](../../docs/figures/link/fig11_measured_link.svg)
- [Window v3 网络](../../docs/figures/reconstruction/fig12_window_v3.svg)
- [八条件恢复结果](../../docs/figures/reconstruction/fig13_window_v3_results.svg)
- [五档模拟恢复结果](../../docs/figures/reconstruction/fig14_analog_restoration.svg)

硬件幅相原始曲线、实际平台照片、真实测试帧视觉对照与系统能耗/资源图待整理；不要用示意结果代替实测。


## 第二轮可编辑论文图（已接入正文）

新图由 TikZ/PGFPlots 直接编译为矢量图，不需要额外生成 PDF 或 shell-escape。旧的七幅汇报式 PDF 保留供历史对照，不再被正文引用。

| 图源 | 依据 |
|---|---|
| system_architecture.tex / gop_schedule.tex | SystemOverview，通用 GOP，区分理想 Key 与实际模拟 |
| rf_topology.tex | HardwareDesign，功能拓扑及准静态侧带模型，非网表 |
| protocol_structure.tex | hybrid_receive 固定协议、蛇形索引 |
| link_retention.tex | hybrid_receive @ 03732398 的 analysis/results/stage2/spatial_rate_bootstrap.csv（270 场景 CI） |
| network_architecture.tex | hybrid_compansation @ bf0f8514 的 analog_models.py、build_analog_warped_cache.py |
| gop5_performance.tex | 同上版本 runs/analog_v3_v1/test_best.json、paired_v3_vs_prior.json，先验及曲线端点按报告精度 |
| gop_tradeoff.tex | 同版本 README 的 GOP10 无遮挡+SSIM 同权重跨 GOP |
| eight_condition_gain.tex | hybrid_compansation @ d9583def 的 runs/paired_v3_final_vs_teacher JSON；区间按正文精度 |
| reference_diagnostics.tex | hybrid_receive Stage 2 GOP17 简单融合；analog-v3 GOP5 固定模型替换 |

图中颜色辅以标记和线型。新图源仍需整篇 XeLaTeX 编译、逐页检查实际浮动位置和尺寸。原始硬件 VNA 曲线、真实测试帧视觉对照与系统资源图待实测。
