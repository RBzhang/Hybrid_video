# Hybrid Video — 单节点混合数字–模拟反向散射视频

> 论文当前评价口径（2026-12-10）：补充批次仅展示七档受控有线衰减（0、−10、−20、−40、−50、−60、−70 dB），189,000接收记录、17,010模拟测试帧。沿用原八条件混合训练的同一PRAF-S权重，不重训、不重新选权重；完整八条件数据、旧图和诊断保留为历史归档，不计入论文七档结果。七档等权均值：输入21.507、单帧先验29.616、专用31.432、FiLM共享31.359、PRAF-S 31.352 dB；PRAF-S相对匹配先验+1.736 dB（1.311–2.338），比专用低0.080 dB，SSIM .921，Q25 77.8%。专用增益+1.815 dB。受控有线衰减不代表实际无线传播环境。

> 术语口径（2026-12-08）：固定周期分配数字参考帧（Digital Reference Frame）与模拟观测帧（Analog Observation Frame），参考间隔记为 L；完整周期数字参考帧比例为 1/L。调度仅依据帧序号，不进行内容重要性判断或自适应选帧。历史代码、实验文件和字段中的 Key/GOP 保留原名，分别映射为数字参考帧/参考间隔。当前恢复仍使用理想 GT 数字参考或独立预对齐参考槽扰动，非实际数字无线解码。Xiph 八折评估结果已归档（2026-12-08）；按视频序列标识留出、逐折重训，不等同于同源内容族隔离或零样本泛化。

**当前版本 v2.7（2026-12-09）：** 单节点采集—反向散射—接收/播放闭环已实现，环形器结构改善移频时的相位范围压缩；五档真实模拟 v2 数据与分析已归档。取消多节点设想，聚焦单节点电路、模拟链路、数字参考帧和混合恢复。2026-12-06 最新：五档早融合 BurstK6 base64/52k EMA 主单模型 L=5/10 平均30.65/29.34 dB（L=5 相对原始+9.58 dB、SSIM .916），两次训练的 EMA/raw 四成员集成30.83/29.49 dB；L=20 仅有历史 base48 的27.84 dB。七档有线衰减测试的原无FiLM共享模型平均31.352 dB，较专用模型低0.080 dB，相对匹配NAFNet平均配对+1.736 dB（沿用原八条件训练权重）。两批仍为理想 数字参考 双向离线测试；meta_gate 仍存在，且无独立数字参考槽的 Burst 仍可能获得真值 数字参考。实际数字支路与系统资源收益待验证。 数字 数字参考 的完整无线性能、资源和能量优势仍待量化。


2026-12-07：五档分支新增退化感知训练（base64/52k EMA），完整 L=10 干净 数字参考 29.340→29.153 dB，代价0.187 dB；同种子2000帧/每参考周期的独立已预对齐 数字参考 槽扰动下，30 dB 像素噪声的恢复损失 L=5/10 从2.22/1.58降至0.36/0.30 dB，20 dB 噪声同条件收益5.21/4.00 dB。仍可能存在干净 数字参考 派生邻居，非完整数字无线鲁棒性。理想 数字参考 主模型及八条件共享结果不变。

2026-12-08：新增 Xiph CIF/SIF 独立采集数据，32 条序列、17,294 源帧，五档共 86,470 个模拟接收帧记录。八折按序列标识划分（每折 26/2/4 条训练/验证/测试），各折独立训练 NAFNet 与 BurstK6 base32 并重建缓存。L=10 输入/先验/融合平均 PSNR 为 23.21/25.65/29.84 dB，融合较先验提升约 4.19 dB，八折均为正；L=5 融合 30.36 dB、SSIM 0.904，较自身输入提升约 7.15 dB。L=10 训练权重在 L=5 下为 30.35 dB。不同参考间隔的测试帧集合不同，不能把跨间隔均值差称为同帧配对增益。仍是理想数字参考、离线双向恢复；同源视频版本未按内容族隔离，非零样本泛化。

2026-12-09：Xiph 同一八折、同折 NAFNet 先验，新增 L=20 训练的 BurstK6 base32，测试 L=20/10/5 的平均 PSNR 为 29.49/29.97/30.44 dB，SSIM 为 0.878/0.891/0.903；相同测试间隔下与 L=10/5 专训模型接近。固定 L=20 训练权重，测试间隔从20缩至10/5，32条序列等权均值分别提高0.54/1.03 dB，32/32条为正（非同帧配对）。第0折逐帧导出已由上游补齐，逐序列统计覆盖全部32条；L=10专训融合相对匹配先验的序列均值增益为3.78 dB，32/32为正。该结果支持已测三档参考间隔的共享权重部署（每折一个模型）；仍为理想数字参考的离线评估，未验证同源内容族隔离、严格同帧密度消融、真实数字无线闭环或系统资源收益。

![单节点系统架构](docs/figures/system/fig01_hybrid_video_node.svg)

| 文档 | 内容 |
|---|---|
| [研究资料目录](docs/README.md) | 系统、硬件、实验评估与研究图表分层索引 |
| [实验依据与指标](docs/evaluation/README.md) | REDS 两组及 Xiph 八折实验核查、CSV 汇总及固定证据 |
| [TMC 中文 LaTeX 论文工程](paper/README.md) | 正式写作入口，IEEEtran journal 双栏、XeLaTeX、章节骨架和实验溯源 |
| [研究主文档](docs/system/Research_Draft.md) | 研究动机、当前系统、L=17、真实测量、最新恢复结果和实验路线 |
| [HTML 版研究稿](docs/system/Research_Draft.html) | 与 Markdown 同步，图片相对路径 |
| [Backscatter 电路设计](docs/hardware/Backscatter_Hardware.md) | 原串联结构、ADG901 对照、环形器优化、证据边界 |
| [单节点频率计划](docs/hardware/frequency_synthesis_local_feedback_design.md) | 硬件 RF 移频、数字 IF、像素率、接收采样率 |
| [main 分支恢复核查](docs/evaluation/Restoration_Results.md) | 完整八条件历史归档；论文采用[七档受控衰减](docs/evaluation/Wired7_Paper_Results.md) |
| [模拟 v2 恢复核查](docs/evaluation/Analog_Restoration_Results.md) | 五档 320×240、AnalogWindowV3、L=5/10/20、负结果及缓存核查 |
| [Xiph 八折核查](docs/evaluation/Xiph_Cross_Validation_Results.md) | 跨视频来源、逐折/逐档恢复、证据边界 |
| [feat/analog-v3 训练与测试](https://github.com/RBzhang/hybrid_compansation/blob/d4b683914f0ee9e732a2b9bb6c93ba865ef0d815/README.md) | 与 main 独立的实测数据/模型 |
| [main 训练与测试](https://github.com/RBzhang/hybrid_compansation/blob/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd/README.md) | 320×180、L=10、理想 数字参考；独立于当前五档实验 |
| [真实模拟链路分析仓库](https://github.com/RBzhang/hybrid_receive/tree/03732398b6572008e4c1e0dc5b243fcd4def0e54) | 接收机、协议、135,000 帧、75 IQ、Stage 1–5 结果 |

旧版多节点预算、10 MHz 倍频/VCO 候选及 L=10 离线实验的历史原稿可通过 [旧提交](https://github.com/RBzhang/Hybrid_video/tree/384e9b13638520a55d94c8b872e6e9be3e32030a) 查看；旧离线数值以修正后的主结果为准。未重新计算原始实测数据或修改硬件/接收机。

## 项目结构

- `paper/`：正式中文 TMC LaTeX 工作稿、章节与投稿图表。
- `docs/system/`：总体研究稿（Markdown / HTML）。
- `docs/hardware/`：电路设计与频率计划。
- `docs/evaluation/`：实验核查及 `data/` 汇总指标。
- `docs/figures/`：按系统、硬件、链路、重建与历史资料分类的研究图源。

原始分析与训练代码由上游仓库维护；正式论文与研究记录分开维护。

补充：五档分支 `e5b6379` 已归档独立 数字参考 槽退化扫描，L=5/10 各2000个模拟观测帧；参见论文鲁棒性章节及[五档核查](docs/evaluation/Analog_Restoration_Results.md)。
