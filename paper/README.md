# TMC 中文论文工作稿

基于用户提供的 XeLaTeX / IEEEtran journal 双栏中文模板，入口改为 [main.tex](main.tex)，正文按章节拆分，暂不代写论文。题目、作者、摘要均可编辑。本目录是正式写作入口；[研究主文档](../docs/system/Research_Draft.md) 继续作为研究记录和证据索引，不替换。

## 编译

安装 TeX Live 或 MiKTeX（含 IEEEtran、XeLaTeX、xeCJK、fontspec、latexmk、amsmath、graphicx、booktabs、hyperref）。上传模板中的 IEEEtran.cls 为标准 V1.8b，与本地 TeX Live 安装版本逐字节一致，因此直接使用发行版自带类文件，不重复存入仓库。Windows 默认沿用 Times New Roman、宋体、微软雅黑、楷体；没有这些字体的环境使用 Liberation Serif 和 Noto CJK（Serif/Sans/Mono SC）。不随项目分发字体。

在 VS Code 打开项目根目录或单独打开 paper 目录，安装 LaTeX Workshop，打开 main.tex 并使用默认 XeLaTeX 配方。若在其他编辑器中编译，请将编译器设为 XeLaTeX；pdfLaTeX 无法处理本稿的 xeCJK 和中文字符。也可运行：

```bash
cd paper
latexmk -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
```

输出 `paper/main.pdf`。用 `latexmk -c main.tex` 清理辅助文件。编译生成物默认不纳入 Git。主文件已启用 IEEEtran BibTeX；[references.bib](references.bib) 仅收录本研究实际引用的条目。

请从 `paper/` 目录运行完整的 `latexmk` 配方，而不是只运行一次 `xelatex main.tex`。目录中的 `.latexmkrc` 已将默认编译器设为 XeLaTeX，因此也可运行 `latexmk main.tex`。本稿已经启用 BibTeX；`latexmk` 会按需执行 XeLaTeX、BibTeX 和后续 XeLaTeX 轮次。引用新文献时，先在 `references.bib` 新增条目，再在正文写 `\cite{条目键}`，然后运行上述配方。首次编译或修改章节、引用后，单次 XeLaTeX 日志中的 `main.out has changed`、`Rerun to get outlines right`、未定义引用等提示表示辅助文件尚未收敛。确认结果时查看 `paper/main.log` 和 `paper/main.pdf`。VS Code 打开项目根目录或 `paper/` 目录时使用的 LaTeX Workshop 配方也输出到该路径。

## 正文与证据索引

| 正文 | 主要写作依据 |
|---|---|
| [引言](Section/Introduction.tex) | [研究主文档](../docs/system/Research_Draft.md)，先定问题、挑战与贡献 |
| [系统概述](Section/SystemOverview.tex) | [研究主文档](../docs/system/Research_Draft.md)，采用通用 GOP 长度变量 |
| [射频硬件](Section/HardwareDesign.tex) | [电路设计](../docs/hardware/Backscatter_Hardware.md)，区分历史测试和当前批次 |
| [模拟协议](Section/AnalogProtocol.tex) | [接收协议与实现](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/RECEIVER_IMPLEMENTATION.md)、[频率计划](../docs/hardware/frequency_synthesis_local_feedback_design.md) |
| [链路特性](Section/LinkCharacterization.tex) | [Stage 1](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_DATA_ANALYSIS_REPORT.md)、[Stage 2](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE2_REPORT.md)、[Stage 3](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE3_REPORT.md)、[Stage 4](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE4_REPORT.md)、[Stage 5](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/ANALOG_ANALYSIS_STAGE5_REPORT.md) |
| [视频重建](Section/Reconstruction.tex) | [五档模拟恢复核查](../docs/evaluation/Analog_Restoration_Results.md)、[八条件恢复核查](../docs/evaluation/Restoration_Results.md) |
| [实验评估](Section/Evaluation.tex) | 上述两组恢复报告及 [真实数据指南](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/RECEIVED_DATA_GUIDE.md) |
| [相关工作与讨论](Section/RelatedWorks.tex) | 待开展文献核验并整理 BibTeX |
| [结论](Section/Conclusion.tex) | 完成正文后凝练已验证贡献 |

## 论文口径

主实验为 320×240、100–500 kSPS 的真实模拟 v2 数据；320×180 八衰减条件是另一接收批次的补充验证，两组同源 REDS 视频。当前恢复使用理想 GT Key，GOP5/10/20 已测试，GOP17 尚未正式评估；不得把离线恢复写成真实数字 Key 的端到端性能。系统功耗、频谱资源、实际数字支路、在线延迟与公平基线待补；场景级置信区间及缓存完整性待复核。图表入口见 [Figures](Figures/README.md)。

这是中文工作稿，不是可直接提交 TMC 的英文终稿；正式投稿时需按目标期刊当期要求核对英文排版、页数及投稿政策。旧课题作者照片、图表、Reference.lib 与编译产物未纳入。


## 第二轮修订

[修订要求及验收清单](REVISION_PLAN.md) 记录已完成正文修订、图表重建计划及待补实验，保持真实模拟接收与理想 Key 评估的边界。


第二轮图表使用 TikZ 与 PGFPlots（compat 1.18），请安装相应 TeX Live/MiKTeX 包。`Figures/measured/` 保留上游实测分析 PDF 原文件与哈希索引。正文、图源、数据及训练配置溯源见 [修订计划](REVISION_PLAN.md) 和 [图表说明](Figures/README.md)。

2026-12-05：两分支最新证据见 [五档早融合核查](../docs/evaluation/Analog_Restoration_Results.md) 与 [八条件共享核查](../docs/evaluation/Restoration_Results.md)。原 V3 表作为可追溯基线保留；新数据和模型口径见 Reconstruction、Evaluation。严格无 Key 的实验需修复邻居槽替换后重测。

论文主结果现统一为五档 BurstK6 base48/34k、八条件共享 Window v3 27.5k；原始 V3 指标作为历史对照，不重复充当主结果。上游固定版本不变，未增加实验数据。

2026-12-06：主单模型更新为 base64/52k EMA，四成员集成单独列示；八条件最终权重为无 FiLM 27.5k（仍有 meta_gate），旧模型保留为历史对照。见 REVISION_PLAN.md。
