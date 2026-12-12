# TMC 中文论文工作稿

> **2026-12-11 八档最新论文口径（替代下方历史七档）**：[八档核查报告](../docs/evaluation/Wired8_Paper_Results.md)。原始−30 dB存在，旧manifest白名单遗漏，现恢复27000帧。0/10/20/30/40/50/60/70 dB共216000接收记录、19440模拟测试目标、21600完整测试帧；27共同场景×8=216组合全正。PRAF-S 31.369 dB，配对+1.679 [1.4683,1.9147] dB，Q25 79.05%；完整Hybrid SSIM .928496（Raw .588199、SFP .882000），Q25 81.144%，未压缩数字载荷减少90%。原共享权重固定，新增30 dB匹配SFP及专用模型训练；八档专用均值31.435 dB，共享较其低0.066 dB；FiLM及错配仍为原七档选定条件；不含wireless。下方原七档数字及图作为历史记录，不用于新八档总体结论。

> **2026-12-11 系统对照更新**：新增完整视频四系统对照：五档20%参考Hybrid SSIM .932844（Raw .513412、SFP .697860），Q25 77.089%；未压缩数字有效载荷较理想全数字减少80%。七档10%参考Hybrid SSIM .928705（Raw .572338、SFP .879075），Q25 80.0265%，数字载荷减少90%。完整集包含参考，不能和原模拟目标统计混用；GT是理想无损假设，不是实际数字链路或总资源优势。 [完整报告](../docs/evaluation/System_Baseline_Results_20261211.md)。


## 2026-12-11 第二轮：消除正文中的图表专页

依据新版21页 PDF：第3、10、14、16、17页为无正文的图表专页，第13页下部明显留白。其中第17页仅有一张四组定性图，大片空白是浮动队列提前清空，并非原图数据不足。第一轮 placeins/FloatBarrier 和 [p] 许可已撤销（共七处屏障）；正文宽图采用 [!tb]，单栏图表采用 [!htb]，保留 stfloats 允许双栏底部放置，避免在有正文时主动生成图表专页。宽图按首次论证靠前声明，允许跨相邻小节自然排版，不再强制每组结尾清空。双栏顶图数量2、浮动页占比阈值.85。未改页边距/正文字号。

将高而窄的主实验四行定性图按原样本分为两个单栏图（中位、最低收益），并将四组有线定性图按原左右列分成两个单栏图（0/60 dB高收益组、50/60 dB近零收益组）。依据用户PDF内嵌的原矢量/图像对象BBox和实际图片边界确定viewport，仅裁空白、标题/脚注（图注重述），所有原始图像区域和样本保留；在本地IEEEtran XeLaTeX实测裁剪，确认四行、四组无缺失。Gated-Fusion架构与参考周期调度重画为单栏，原图源码保留；不改算法或实验结果。当前正文实验评估通栏图表由10减至8，全篇通栏数减少4；独立补充材料保持第一轮五张表不变。

完整稿仍需使用 `latexmk -xelatex -gg -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex` 多轮编译、逐页视觉验收。同步环境无法通过Git网络检出完整工程，不能声称已经获得最终页数或完整PDF验证。本次实际验收限于源码静态检查与本地裁剪/绘图测试。旧第一轮方案在下方仅作历史记录。


## 2026-12-11 双栏浮动体排版修订

根据24页旧稿的第18–24页积压现象，启用 stfloats 与 placeins，允许页顶/页底及浮动页的调度；不改变 IEEEtran 的版心和字号。评估按论证组设置少量 FloatBarrier，避免越过讨论、结论及参考文献。大尺寸图限制高宽且保持宽高比，单面板源退化估流改单栏。五张完整数值表移入独立 [supplement.tex](supplement.tex)，正文保留关键数值和补充表S1–S5索引，原表数据不变。需要 TeX Live/MiKTeX 安装 stfloats、placeins。

从 paper/ 运行全量重编译（避免旧 aux 标签及图号）：

```bash
latexmk -xelatex -gg -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
latexmk -xelatex -gg -interaction=nonstopmode -file-line-error -halt-on-error supplement.tex
```

验收：图表应接近首次引用，实验图表不应跨入讨论、结论或参考文献；检查页内空白、字号及主文/补充材料图表编号。当前远程修改仅静态检查与本地浮动策略最小测试，未完整编译主稿，最终页数不作承诺。


> **2026-12-10 第三轮整合（历史七档）**：[最终实验结果与证据索引](../docs/evaluation/Final_Experiment_Results_20261210.md)。以下旧版本描述保留为历史记录；冲突时以最终报告及最新论文为准。

[最终图表目录](Figures/final/README.md) 包含上游PDF快照及可编辑主实验三联图。论文已写入场景CI、公共目标、固定权重数字参考及估流消融；正式双栏排版与实际数字端到端证据仍需验收。


> 历史七档评价口径（2026-12-10）：补充批次仅展示七档受控有线衰减（0、−10、−20、−40、−50、−60、−70 dB），189,000接收记录、17,010模拟测试帧。沿用原八条件混合训练的同一PRAF-S权重，不重训、不重新选权重；完整八条件数据、旧图和诊断保留为历史归档，不计入论文七档结果。七档等权均值：输入21.507、单帧先验29.616、专用31.432、FiLM共享31.359、PRAF-S 31.352 dB；PRAF-S相对匹配先验+1.736 dB（联合27场景重采样95% CI [1.5225,1.9732] dB；各档均值增益范围1.311–2.338 dB），比专用低0.080 dB，SSIM .921，Q25 77.8%。专用增益+1.815 dB。受控有线衰减不代表实际无线传播环境。

[七档实验数据与核查](../docs/evaluation/Wired7_Paper_Results.md)；下方旧版本记录保留供追溯。

> 术语口径（2026-12-08）：固定周期分配数字参考帧（Digital Reference Frame）与模拟观测帧（Analog Observation Frame），参考间隔记为 L；完整周期数字参考帧比例为 1/L。调度仅依据帧序号，不进行内容重要性判断或自适应选帧。历史代码、实验文件和字段中的 Key/GOP 保留原名，分别映射为数字参考帧/参考间隔。当前恢复仍使用理想 GT 数字参考或独立预对齐参考槽扰动，非实际数字无线解码。Xiph 八折评估结果已归档（2026-12-08）；按视频序列标识留出、逐折重训，不等同于同源内容族隔离或零样本泛化。

基于用户提供的 XeLaTeX / IEEEtran journal 双栏中文模板，入口改为 [main.tex](main.tex)，正文按章节拆分，正文已组织为十一节中文工作稿。题目、作者、摘要均可编辑。本目录是正式写作入口；[研究主文档](../docs/system/Research_Draft.md) 继续作为研究记录和证据索引，不替换。

## 编译

安装 TeX Live 或 MiKTeX（含 IEEEtran、XeLaTeX、xeCJK、fontspec、latexmk、amsmath、graphicx、booktabs、hyperref）。上传模板中的 IEEEtran.cls 为标准 V1.8b，与本地 TeX Live 安装版本逐字节一致，因此直接使用发行版自带类文件，不重复存入仓库。Windows 默认沿用 Times New Roman、宋体、微软雅黑、楷体；没有这些字体的环境使用 Liberation Serif 和 Noto CJK（Serif/Sans/Mono SC）。不随项目分发字体。

在 VS Code 打开项目根目录或单独打开 `paper/` 目录，安装 LaTeX Workshop，打开 `main.tex`（章节文件也已标注主文件），点击 LaTeX Workshop 的“Build LaTeX project”按钮即可更新 `paper/main.pdf`。VS Code 的默认构建任务（`Ctrl+Shift+B`）执行相同的完整构建。两个工作区都只提供一个默认配方：`latexmk` 使用 XeLaTeX、BibTeX 和必要的后续轮次；`-gg` 会在每次点击时重新生成辅助文件，避免拉取更新后沿用旧引用数据。自动保存编译已关闭，构建由按钮触发。若在其他编辑器中编译，请使用同等的 `latexmk` 命令；pdfLaTeX 无法处理本稿的 xeCJK 和中文字符。命令行等效操作：

```bash
cd paper
latexmk -xelatex -gg -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
```

输出 `paper/main.pdf`。用 `latexmk -c main.tex` 清理辅助文件。编译生成物默认不纳入 Git。主文件已启用 IEEEtran BibTeX；[references.bib](references.bib) 仅收录本研究实际引用的条目。

请从 `paper/` 目录运行完整的 `latexmk` 配方，而不是只运行一次 `xelatex main.tex`。目录中的 `.latexmkrc` 已将默认编译器设为 XeLaTeX。本稿已经启用 BibTeX；引用新文献时，先在 `references.bib` 新增条目，再在正文写 `\cite{条目键}`。最终结果以 `paper/main.log` 和 `paper/main.pdf` 为准；编译完成后日志不应有 `Missing $ inserted`、`Citation ... undefined` 或 `Reference ... undefined`。

**远端提交约定：** 修改 `paper/main.tex`、`paper/Section/`、`paper/Figures/` 或 `paper/references.bib` 的提交者，应在提交前从 `paper/` 运行上面的完整构建，确认退出码为 0、引用和交叉引用已收敛。TeX 文本中的 `_`、`%`、`&` 等特殊字符须转义；代码标识符可写成 `\texttt{DISTILL\_TEACHERS}`。仅运行一轮 XeLaTeX 可能生成带 `[?]` 的 PDF，不能作为验收依据。PDF、`.aux`、`.bbl` 和日志等编译产物由本地生成，不提交到 GitHub。若 VS Code 已打开且刚拉取了本次工作区配置，首次需要执行一次 “Developer: Reload Window” 让编辑器载入新设置；之后拉取正文更新直接点击编译按钮即可。

## 正文与证据索引

| 正文 | 主要写作依据 |
|---|---|
| [引言](Section/Introduction.tex) | [研究主文档](../docs/system/Research_Draft.md)，先定问题、挑战与贡献 |
| [系统概述](Section/SystemOverview.tex) | [研究主文档](../docs/system/Research_Draft.md)，采用通用 数字参考间隔变量 |
| [射频硬件](Section/HardwareDesign.tex) | [电路设计](../docs/hardware/Backscatter_Hardware.md)，区分历史测试和当前批次 |
| [模拟协议](Section/AnalogProtocol.tex) | [接收协议与实现](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/RECEIVER_IMPLEMENTATION.md)、[频率计划](../docs/hardware/frequency_synthesis_local_feedback_design.md) |
| [链路特性](Section/LinkCharacterization.tex) | [Stage 1](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_DATA_ANALYSIS_REPORT.md)、[Stage 2](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE2_REPORT.md)、[Stage 3](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE3_REPORT.md)、[Stage 4](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE4_REPORT.md)、[Stage 5](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE5_REPORT.md) |
| [视频重建](Section/Reconstruction.tex) | [五档模拟恢复核查](../docs/evaluation/Analog_Restoration_Results.md)、[八条件恢复核查](../docs/evaluation/Restoration_Results.md) |
| [实验评估](Section/Evaluation.tex) | 上述两组恢复报告及 [真实数据指南](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/RECEIVED_DATA_GUIDE.md) |
| [相关工作](Section/RelatedWorks.tex) | 已扩展为引言后的独立章节，按视觉反向散射、连续模拟射频结构、HDA/JSCC、异构参考恢复及研究定位组织；新增文献已落到技术正文，既有条目仍需投稿前书目终审 |
| [结论](Section/Conclusion.tex) | 完成正文后凝练已验证贡献 |

## 论文口径

主实验为 320×240、100–500 kSPS 的真实模拟 v2 数据；320×180 八衰减条件是另一接收批次的补充验证，两组同源 REDS 视频。当前恢复使用理想 GT 数字参考，L=5/10/20 已测试，L=17 尚未正式评估；不得把离线恢复写成真实数字 数字参考 的端到端性能。系统功耗、频谱资源、实际数字支路、在线延迟与公平基线待补；场景级置信区间及缓存完整性待复核。图表入口见 [Figures](Figures/README.md)。

这是中文工作稿，不是可直接提交 TMC 的英文终稿；正式投稿时需按目标期刊当期要求核对英文排版、页数及投稿政策。旧课题作者照片、图表、Reference.lib 与编译产物未纳入。


## 第二轮修订

[修订要求及验收清单](REVISION_PLAN.md) 记录已完成正文修订、图表重建计划及待补实验，保持真实模拟接收与理想 数字参考 评估的边界。


第二轮图表使用 TikZ 与 PGFPlots（compat 1.18），请安装相应 TeX Live/MiKTeX 包。`Figures/measured/` 保留上游实测分析 PDF 原文件与哈希索引。正文、图源、数据及训练配置溯源见 [修订计划](REVISION_PLAN.md) 和 [图表说明](Figures/README.md)。

2026-12-05：两分支最新证据见 [五档早融合核查](../docs/evaluation/Analog_Restoration_Results.md) 与 [八条件共享核查](../docs/evaluation/Restoration_Results.md)。原 V3 表作为可追溯基线保留；新数据和模型口径见 Reconstruction、Evaluation。严格无 数字参考 的实验需修复邻居槽替换后重测。

论文主结果现统一为五档 BurstK6 base48/34k、八条件共享 Window v3 27.5k；原始 V3 指标作为历史对照，不重复充当主结果。上游固定版本不变，未增加实验数据。

2026-12-06：主单模型更新为 base64/52k EMA，四成员集成单独列示；八条件最终权重为无 FiLM 27.5k（仍有 meta_gate），旧模型保留为历史对照。见 REVISION_PLAN.md。

2026-12-07：五档新增退化感知训练及固定种子鲁棒性对照；理想参考主模型不变，受损参考采用DA候选。详见 [核查报告](../docs/evaluation/Analog_Restoration_Results.md) 和 Reconstruction/Evaluation。当前同步环境无法检出全仓库完成构建，尚待本地按上述完整编译命令验收。

## 2026-12-08 Xiph 八折同步

2026-12-08：新增 Xiph CIF/SIF 独立采集数据，32 条序列、17,294 源帧，五档共 86,470 个模拟接收帧记录。八折按序列标识划分（每折 26/2/4 条训练/验证/测试），各折独立训练 NAFNet 与 BurstK6 base32 并重建缓存。L=10 输入/先验/融合平均 PSNR 为 23.21/25.65/29.84 dB，融合较先验提升约 4.19 dB，八折均为正；L=5 融合 30.36 dB、SSIM 0.904，较自身输入提升约 7.15 dB。L=10 训练权重在 L=5 下为 30.35 dB。不同参考间隔的测试帧集合不同，不能把跨间隔均值差称为同帧配对增益。仍是理想数字参考、离线双向恢复；同源视频版本未按内容族隔离，非零样本泛化。

[实验核查与数据](../docs/evaluation/Xiph_Cross_Validation_Results.md)。

## 2026-12-09 Xiph 参考间隔适配

2026-12-09：Xiph 同一八折、同折 NAFNet 先验，新增 L=20 训练的 BurstK6 base32，测试 L=20/10/5 的平均 PSNR 为 29.49/29.97/30.44 dB，SSIM 为 0.878/0.891/0.903；相同测试间隔下与 L=10/5 专训模型接近。固定 L=20 训练权重，测试间隔从20缩至10/5，32条序列等权均值分别提高0.54/1.03 dB，32/32条为正（非同帧配对）。第0折逐帧导出已由上游补齐，逐序列统计覆盖全部32条；L=10专训融合相对匹配先验的序列均值增益为3.78 dB，32/32为正。该结果支持已测三档参考间隔的共享权重部署（每折一个模型）；仍为理想数字参考的离线评估，未验证同源内容族隔离、严格同帧密度消融、真实数字无线闭环或系统资源收益。

[实验核查与数据](../docs/evaluation/Xiph_Cross_Validation_Results.md)。

## 2026-12-10 写作结构修订

按 [写作修改方案](review/Writing_Revision_Plan.md) 重构正文：测量研究前置，PRAF 方法与实现分离，实验十节组织，讨论与局限独立。具体落实及待补证据见 [修订记录](review/Writing_Revision_Implementation.md)。本轮不修改原始实验数据，未完成全稿构建。

### 2026-12-11 文献与相关工作更新

独立相关工作移至引言后；原未核定的跨系统数值表替换为设计机制对照。新增 BibTeX 包括低功耗反向散射基础、SoftCast 完整会议论文、微波网络与同步/DSP、SSIM、场景聚类 bootstrap、Xiph 原始测试集、视频对齐/插帧、频谱监督、退化增强、条件调制和优化器。所有新条目均由正文实际引用；外部算法仅作相关工作或待测基线，未声称已运行对照。原始实验数据和图表不变。需在完整 XeLaTeX/BibTeX 编译后检查新增引用和浮动表布局。
