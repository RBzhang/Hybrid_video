# TMC 投稿适配性审查：混合数字–模拟反向散射视频

审查对象：[main.tex](../main.tex) 及 `Section/` 下 9 个章节（当前编译 21 页，有 3 处未定义引用）。

## 一、总体结论

**当前版本还不适合投 TMC。** 主要原因不在语言或排版，而在**论文声称的贡献和已有证据对不上**：

| 标题/摘要的说法 | 现有证据 |
|---|---|
| “混合数字–模拟反向散射**系统**” | 数字支路没有实现，也没有测量；所有恢复结果都用理想 GT 参考帧（oracle） |
| “为资源受限节点提供新的设计空间”（隐含：省能耗/频谱/算力） | 没有功耗测量、没有全数字基线，式 (resource_advantage) 也没有代入任何数值 |
| “移频–调相分离结构缓解相位压缩” | 环形器方案只有“历史记录、基本恢复、未归档数值”，没有曲线 |
| 面向移动计算的视频系统 | 没报告通信距离、发射功率、部署场景；帧率 1–5 fps（320×240 灰度）；参考窗口双向，需要等未来帧 |

TMC 审稿人通常是做系统/网络的人。一篇“系统”论文如果核心支路是 oracle、没有端到端测量、也没有和全数字方案对比，**大概率会以 “incomplete system / unfair evaluation” 为由直接拒稿或大修**。

好在**物理层表征和恢复部分的实验量已经很扎实**（13.5 万帧真实接收、75 组原始 IQ、八条件、Xiph 八折）。问题主要是**补齐系统闭环 + 重新组织叙事**。

---

## 二、致命问题（P0，不解决不建议投稿）

### 1. 数字参考支路缺失
- 必须至少实现一种数字反向散射参考帧传输（如 OOK/FSK + JPEG/WebP 压缩参考帧），测量 BER/丢包、实际码率与发送时长 $T_D$。
- 用**真实解码的参考帧**（带压缩失真、偶发错误）跑一遍主实验。现在的退化感知训练正好可以作为“应对真实参考失真”的设计，叙事会很顺。
- 如果短期确实做不了：至少用实测数字反向散射 BER 加真实 JPEG 码流做**trace-driven 仿真**，并在标题/摘要中如实降级（见第五节方案 B）。

### 2. 缺少“为什么需要模拟支路”的关键对照
审稿人第一个问题会是：**只用数字支路传稀疏关键帧 + 接收端插帧/超分（即 Mighty 路线），是否已经够用？** 需要在**相同空口时间（或相同能耗）**下比较：
- (a) 全数字：JPEG/H.264-intra 逐帧传输，按可达帧率/画质；
- (b) 稀疏数字关键帧 + 视频插帧（如 RIFE）——Mighty 风格；
- (c) 纯模拟 + 单帧/多帧恢复（**严格无 GT 泄漏**——REVISION_PLAN 中记录的 `analog_data.py` 邻居槽替换 bug 必须先修）；
- (d) 本文混合方案。

(b) vs (d) 的差距才是“模拟观测帧有自身时刻的信息”这一核心论点的直接证据。现有“直接重复参考帧 / 高低频融合”的诊断太弱，不能代替 (b)。

### 3. 节点功耗与资源
- 实测分模块功耗（DAC、MCU/FPGA、开关、变容偏置、图像传感器读出），给出 $E_G$ 与全数字 $E_{D,\text{base}}$ 的对比。
- 系统概述里已经推出 $C_H$、$E_G$ 等公式，但评估中一个数值都没给，审稿人会觉得是在“画饼”。**要么填数据，要么删掉这些公式。**

### 4. 硬件证据
- 补上环形器方案在 1/5/20 MHz 移频下的**实测相位跨度曲线**（VNA 或无线），以及串联结构的同条件对照。表 1 里“基本恢复（未见明显衰减）”这种写法不能出现在期刊稿中。
- 补硬件实物照片、环形器插损/隔离度、偏置网络。
- 测量的串联两状态 S 参数，用来验证式 (serial_sideband)；这样硬件那条贡献才是“建模 + 验证”，而不只是“定性解释”。

### 5. 实验场景描述缺失
- 主实验批次是有线还是无线？收发距离、发射功率、单站/双站、室内环境，都需要明确写出来。
- 需要**距离/位置扫描**（反向散射论文的标配），并说明画质随距离的变化。八条件批次中的 “−xx dB 衰减” 应换算成接收 SNR 或等效距离。

---

## 三、重要问题（P1，强烈建议在投稿前解决）

### 6. 写作风格像实验日志，不像期刊论文
这是全文最突出的写作问题。正文里有大量**内部工程信息与防御性限定语**：
- 版本/实现细节：`base48/34k`、`base64/52k EMA`、`seed2024 的 batch 为 4`、`上游记录`、`源码`、`Stage 3/4/5`、`2026-11-25 协议修正`、`DISTILL_TEACHERS`、`meta_gate(meta)`、`仓库定义的 Tier`、`历史 V3`。
- 几乎每段都有“不宣称……/尚需核验……/不能据此……/仅为描述性……”。

**建议：**
- 正文只保留**一个最终方法、一个名字**（例如 *PriorAlign-Fusion*），其余变体放到消融表中，用 “w/o X” 的形式命名。
- 把所有限定条件**集中**到 Evaluation 开头的 “Methodology” 段和最后的 “Limitations and Discussion” 一节，正文陈述要干脆。
- 删掉 commit hash、日期、文件路径、种子/批大小差异等信息（需要的话放补充材料或开源仓库）。

### 7. 方法与模型版本太多，主线不清
目前出现的模型有：AnalogNAFNet、AnalogWindowV3、Window v3、Burst、BurstK4、BurstK6（base32/48/64）、四成员集成、共享 V3（FiLM / no-FiLM）+ 蒸馏、退化感知（DA）版本。而且**主批次用早融合，八条件批次用 V3**，两组结果不在同一个方法上。
- 用同一方法跑全部数据集（五档、八条件、Xiph）。
- 贡献 3 现在写的是“异构观测的门控融合”，但实验显示简单早融合优于显式门控，叙事是自相矛盾的。建议把贡献改写为：**(i) 恢复先验引导的对齐（有量化证据：对齐 PSNR 24.69→26.54 dB，远参考对齐提升 6 dB 左右）；(ii) 面向真实参考失真的退化感知训练；(iii) 单一模型适配多种参考间隔/速率。** V3 门控作为“更复杂但无收益”的对照。
- 集成、残差精修器、十邻居、逐率专家这类边际结果可以压缩成一行或删掉。

### 8. 恢复基线不足
需要在**同一数据、同一参考条件**下重训至少 2 个通用视频恢复/参考型方法：
- 多帧恢复：BasicVSR++ / EDVR / RVRT 之一；
- 参考帧/关键帧方法：NeuriCam 风格的关键帧 VSR 或参考型 SR（如 TTSR / C2-Matching）。

否则审稿人会认为“任何多帧网络都能达到这个效果”。

### 9. 统计口径
- 主表改为以**场景为单位的 bootstrap CI**（27 个测试场景），逐帧 CI 会被认为夸大了显著性。
- 多种子（≥3）报告均值 ± 标准差，替代目前“第二种子 batch 不同”的情况。

### 10. 时延与因果性
双向参考意味着最多要等待 $(L-1)T_A$：以 $L=10$、100 kSPS 为例，约 9 s。这必须正面讨论：
- 补充**因果（只用过去参考）模式**的结果；
- 报告端到端时延（缓冲 + 先验 + 光流 + 融合），并结合目标应用（监控/巡检等可容忍时延的场景）给出合理定位。

### 11. 相关工作过薄
目前约 15 篇参考文献，TMC 通常有 40–60 篇。至少补齐以下几类：
- 模拟/混合反向散射：如 Battery-free cellphone（Talla 等, MobiCom'17）等模拟音频反向散射、LoRa/长距离反向散射、毫米波/可见光低功耗视频传输；
- 混合数字–模拟与深度 JSCC 视频：SoftCast 后续（DCAST、ParCast 等）、DeepJSCC、DeepWiVe；
- 视频恢复/插帧/参考型超分：BasicVSR++、RVRT、RIFE、TTSR 等；
- 低功耗相机与边缘视觉系统。

另外建议做一次 novelty 检索（包括专利），确认没有“稀疏数字关键帧 + 模拟帧”的反向散射先例。

### 12. 篇幅与格式
- 目前编译为 21 页（中文）。TMC 常规稿有页数上限，超出部分收费（请以投稿时官网 Author Guidelines 为准，通常在 14–18 页双栏量级）。参数表、负结果、八条件详表都可以移到补充材料。
- 修复 3 处未定义引用（`subsec:xiph_cv`、`tab:xiph_cv_summary`、`tab:xiph_cv_rates`，可能只需再编译一次）。
- 最终稿必须是英文。表格统一用 booktabs（Xiph 两张表目前用的是 `\hline` 和竖线）。

---

## 四、优点（应保留并放大）

1. **链路表征很有价值**：低频相关 0.967–0.995、高频相关 0.43–0.80、帧差相关下降、等效 9.85 kHz 一阶响应、上升/下降沿不对称。这是“为什么需要混合”的**最佳 motivation**，建议提前到第 2 节作为 measurement study。
2. **“简单融合会变差”的负结果**（重复参考 14.46 dB < 原始 19.17 dB）很有说服力，可以作为挑战 3 的动机图。
3. 数据规模大（13.5 万帧真实接收 + Xiph 八折），而且有跨来源验证。
4. 串联与环形器侧带模型推导干净（式 serial_sideband 与 circulator_sideband 的对比），补上测量后可以成为扎实的硬件贡献。
5. 单一模型适配 $L\in\{5,10,20\}$、退化感知训练这两点对系统部署有实际意义。

---

## 五、建议的论文定位（二选一）

### 方案 A（推荐，适合 TMC）：完整混合系统论文
> 标题示例：*HyBack: Hybrid Digital-Analog Backscatter for Low-Power Video Streaming with Reference-Assisted Reconstruction*

前提：完成 P0-1～P0-5。核心卖点是“**同等空口/能耗下，比全数字和关键帧+插帧有更高画质或更高帧率**”。

### 方案 B（数字支路短期做不出来时）：模拟反向散射视频 + 参考辅助恢复
- 标题和摘要中**去掉“混合系统”的定位**，改为 “analog backscatter video with sparse high-quality references”，把数字参考说成**接收端可得的辅助信息**（可由任意可靠链路提供），并用 trace-driven 的真实压缩/误码模型来评估。
- 投 TMC 仍有风险；可以考虑 IEEE IoT Journal、TWC（侧重物理层建模）或 TCSVT（侧重恢复）。

---

## 六、建议的章节结构（英文稿）

| # | 章节 | 内容与来源 |
|---|---|---|
| 1 | Introduction | 保留现有“文献驱动 → 核心问题 → 基本思想 → 3 个挑战 ↔ 3 个贡献”的结构；结果段只放端到端系统结果 + 1–2 个恢复数字 |
| 2 | Background & Measurement Study | 把 LinkCharacterization 的空间/时间保留分析 + 简单融合失败提前到这里，作为 motivation |
| 3 | System Overview | 帧分配、调度、时延/资源模型（只保留评估中会用到的公式） |
| 4 | RF Front-End Design | 串联压缩建模 → 环形器分离 → 实测验证 |
| 5 | Analog Video Protocol & Receiver | 帧结构、蛇形扫描、同步、频偏、校准 |
| 6 | Digital Reference Link | **新增**：调制、压缩、码率、BER |
| 7 | Reference-Assisted Reconstruction | 单一最终方法：先验 → 先验引导对齐 → 早融合 → 退化感知训练 |
| 8 | Implementation | 硬件、SDR、训练细节（压缩成一张表） |
| 9 | Evaluation | 9.1 方法与设置；9.2 端到端（vs 全数字 / 关键帧+插帧 / 纯模拟）；9.3 距离与 SNR；9.4 参考间隔与资源权衡；9.5 消融；9.6 参考失真鲁棒性；9.7 跨来源泛化；9.8 功耗与时延 |
| 10 | Discussion & Limitations | 集中放所有限定条件：彩色、分辨率、多节点、因果性等 |
| 11 | Related Work | 4 个小节，40+ 篇 |
| 12 | Conclusion | |

---

## 七、摘要改写示例（英文，按方案 A，方括号内为待补数据）

> Backscatter offers an ultra-low-power uplink for wireless cameras, yet digital backscatter video must trade on-node compression cost against airtime, while purely analog backscatter loses fine details under realistic link dynamics. We present **[Name]**, a hybrid digital–analog backscatter video system that sends sparse, periodically scheduled digital reference frames and dense analog observation frames, and shifts video reconstruction to the receiver. Our measurement study on a real analog backscatter link shows that analog frames retain coarse spatial structure (correlation ≥ 0.96) but lose most high-frequency texture, which motivates using references to restore what the link discards. Building [Name] requires (i) a circulator-based front-end that decouples continuous phase modulation from frequency shifting, avoiding the [40°→<10°] phase-span compression of serial designs; (ii) an analog video protocol with group-wise synchronization and in-frame gray-level calibration; and (iii) a prior-guided alignment and fusion network trained to tolerate degraded references. We implement a prototype at 400 MHz and evaluate it on [X] video sequences over [distances]. Compared with all-digital backscatter under the same airtime, [Name] improves PSNR by [x] dB [or raises frame rate by x×] at [y] µW node power; against keyframe-plus-interpolation it improves PSNR by [z] dB on high-motion content.

---

## 八、写作层面的小问题（随手修）

- 术语混用：“数字参考 槽”“GOP”“Key”“Tier C” → 统一为 *reference frame / reference slot / reference interval L / success rate @25 dB & SSIM 0.9*。
- 主表中同时有 V3、base48、base64、集成四列 → 只保留 Raw / Single-frame prior / 基线方法 / Ours。
- 图注中的“非实测”“仅为示意”“上游原图”等说明可以删掉，或者统一写一句 “Illustrative.”。
- 系统概述的 $L=17$ “拟定基线”没有结果，建议删除。
- 第 3 节反复强调“不涉及多节点”，在 Limitations 中说明一次即可。
- 摘要中的数字过多（6 组），保留 2–3 个最能说明系统价值的即可。

---

## 九、建议的执行顺序

1. 修复严格纯模拟基线的 bug，并重跑（成本低、收益高）。
2. 跑 “关键帧 + 插帧” 和 “BasicVSR++ / 参考型 SR” 基线（只需要 GPU）。
3. 补充环形器实测曲线、照片、距离扫描（需要硬件，但工作量可控）。
4. 实现数字参考支路，完成端到端实验并测量功耗（最关键，也最耗时）。
5. 统一成一个方法，在全部数据集上重跑，改为场景级 CI + 多种子。
6. 按第六节的结构撰写英文稿，把限定条件集中处理，并压缩篇幅。
