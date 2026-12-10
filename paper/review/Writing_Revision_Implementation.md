# 写作修改落实记录（2026-12-10）

修改依据：[Writing_Revision_Plan.md](Writing_Revision_Plan.md)；修订前固定版本 [8cce664](https://github.com/RBzhang/Hybrid_video/tree/8cce6646945ba8328f4c8a02ad3ff6314fe6a10f/paper)。原始实验数据、模型、接收协议及两个实验仓库不变。本轮为论文工作稿修订，不是正式投稿定稿。

| 修改依据 | 落实内容 |
|---|---|
| 1.1–1.2 | main.tex 定义 rf/af/praf/sfp 等术语宏；参考帧、模拟帧、参考间隔、Q25/Q30；PRAF、PRAF-DA、PRAF-S、Gated-Fusion 等命名；PRAF-S明确为门控实现，非主模型同骨干。 |
| 1.3–1.5 | 实现配置移入 Implementation；评价协议和 Discussion 集中限定；必要的结果口径保留在表注。 |
| 2.1–2.2 | 摘要、引言重写；仍保留一次无损参考限定，避免摘要独立阅读时被误认为完整无线数字闭环。 |
| 2.3–2.5 | 简化系统模型、保留串行时间预算；硬件机理陈述与协议表达精修；精确20 MHz分离跨度缺失，保留定性结果并标待补，不造数；数字支路为架构设计。 |
| 2.6–2.7 | 测量研究前置至第2节；新增直接融合失败、先验对齐两张定量图；主方法早融合，门控为对照；新增实现章节。 |
| 2.8 | 十个实验小节；主表、消融、密度、八条件共享、鲁棒性、Xiph、资源和附加分析；边际结果及原专用模型指标用附加表保留；场景级CI没有归档，现有逐帧CI仍按实际统计口径。 |
| 2.9–2.10 | 四类相关工作、初步系统对比表、增加DeepWiVe引用，讨论及局限单列；结论收敛到主设计。 |
| 3–4 | 新增两张可编辑PGFPlots动机图，更新现有图例；Xiph表改booktabs；核心PSNR和SSIM按2/3位展示。原始数值及未展示的更高精度值仍可追溯。 |

## 需要独立实验或素材的事项

- 20 MHz分离结构精确相位跨度、完整扫频、S参数、插损/隔离度、实物照片及功耗。
- 真实数字参考的链路、全数字/插帧基线、端到端资源/时延与因果模式；不得根据已有模拟时隙推断完整系统性能。
- 最新PRAF与24k SFP的严格同帧对照、两项外部恢复基线、纯模拟参考消融重训、去先验对齐的匹配恢复消融、场景级CI、多种子与共同目标帧密度对照。
- 主五档真实图像对照、实际端到端图；四张 measured PDF 仍保留原始测量图，缺少可直接重绘的逐点数据与视觉编译验收，本轮未伪造或重描曲线。相关工作对比表尚有未核定项。
- 旧八条件实验使用Gated-Fusion，不将它改写为PRAF早融合实测。实际数字误码与先验匹配等证据边界保留在评价方法与局限。
- 原文参考质量20种退化+两项对照的全部数值保留；不把L5/L20减去L10先验作为同帧增益。
- 修改依据给出的6.57 dB是当前主表的12k单帧对照差，不应改称与24k增强SFP的配对增益。
- 宏定义在本地最小XeLaTeX文档已通过冒烟编译；完整源码交叉引用、BibTeX键、数学定界符、环境与文件路径做静态检查。当前容器无法解析github.com，未检出完整工作树，因此未完成全稿latexmk及版式验收；需在本地完整构建后确认。

## 外部文献核查
- 模拟HD：[USENIX NSDI 2018 官方摘要](https://www.usenix.org/conference/nsdi18/presentation/naderiparizi)：720p、10 fps、16 ft为实物原型数据；ASIC模拟的功耗不与实物行混用。
- BackCam：[作者项目页面](https://www.cjosephson.net/pubs/pubIPSN/)：9.7 mW为最低功耗模式。
- Mighty：[作者单位出版记录](https://collaborate.princeton.edu/en/publications/mighty-towards-long-range-and-high-throughput-backscatter-for-dro/)：150 m为与无人机默认链路的吞吐对照距离。
- DeepWiVe：[原文](https://arxiv.org/abs/2111.13034)，[DOI](https://doi.org/10.1109/JSAC.2022.3191354)；新增BibTeX。
