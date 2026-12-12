# 实验评估与证据索引

> **2026-12-11 八档最新论文口径（替代下方历史七档）**：[八档核查报告](Wired8_Paper_Results.md)。原始−30 dB存在，旧manifest白名单遗漏，现恢复27000帧。0/10/20/30/40/50/60/70 dB共216000接收记录、19440模拟测试目标、21600完整测试帧；27共同场景×8=216组合全正。PRAF-S 31.369 dB，配对+1.679 [1.4683,1.9147] dB，Q25 79.05%；完整Hybrid SSIM .928496（Raw .588199、SFP .882000），Q25 81.144%，未压缩数字载荷减少90%。原共享权重固定，新增30 dB匹配SFP及专用模型训练；八档专用均值31.435 dB，共享较其低0.066 dB；FiLM及错配仍为原七档选定条件；不含wireless。下方原七档数字及图作为历史记录，不用于新八档总体结论。

> **2026-12-11 系统对照更新**：新增完整视频四系统对照：五档20%参考Hybrid SSIM .932844（Raw .513412、SFP .697860），Q25 77.089%；未压缩数字有效载荷较理想全数字减少80%。七档10%参考Hybrid SSIM .928705（Raw .572338、SFP .879075），Q25 80.0265%，数字载荷减少90%。完整集包含参考，不能和原模拟目标统计混用；GT是理想无损假设，不是实际数字链路或总资源优势。 [完整报告](System_Baseline_Results_20261211.md)。


> **2026-12-11 文档口径澄清**：60 dB匹配SFP权重已用于全帧质量对照（[W-S1](System_Baseline_Results_20261211.md)），完整在线计时仍待验收；Xiph A3参考间隔的逐行折审计已完成，A5内容变化分析的独立折归属断言仍待完成（[最终报告](Final_Experiment_Results_20261210.md)）。七档总体场景CI与各档增益范围须分别报告。

> 2026-12-11：新增 [七档完整场景分布数据](data/wired7_full_conditions_20261211/)；[七档论文结果](Wired7_Paper_Results.md)已更新，原统计口径不变。

> **2026-12-10 第三轮整合（历史七档）**：[最终实验结果与证据索引](Final_Experiment_Results_20261210.md)。以下旧版本描述保留为历史记录；冲突时以最终报告及最新论文为准。


> 历史七档评价口径（2026-12-10）：补充批次仅展示七档受控有线衰减（0、−10、−20、−40、−50、−60、−70 dB），189,000接收记录、17,010模拟测试帧。沿用原八条件混合训练的同一PRAF-S权重，不重训、不重新选权重；完整八条件数据、旧图和诊断保留为历史归档，不计入论文七档结果。七档等权均值：输入21.507、单帧先验29.616、专用31.432、FiLM共享31.359、PRAF-S 31.352 dB；PRAF-S相对匹配先验+1.736 dB（联合27场景重采样95% CI [1.5225,1.9732] dB；各档均值增益范围1.311–2.338 dB），比专用低0.080 dB，SSIM .921，Q25 77.8%。专用增益+1.815 dB。受控有线衰减不代表实际无线传播环境。

[历史七档论文结果](Wired7_Paper_Results.md)；下列旧八条件统计为历史归档。

> 术语口径（2026-12-08）：固定周期分配数字参考帧（Digital Reference Frame）与模拟观测帧（Analog Observation Frame），参考间隔记为 L；完整周期数字参考帧比例为 1/L。调度仅依据帧序号，不进行内容重要性判断或自适应选帧。历史代码、实验文件和字段中的 Key/GOP 保留原名，分别映射为数字参考帧/参考间隔。当前恢复仍使用理想 GT 数字参考或独立预对齐参考槽扰动，非实际数字无线解码。Xiph 八折评估结果已归档（2026-12-08）；按视频序列标识留出、逐折重训，不等同于同源内容族隔离或零样本泛化。

| 核查报告 | 实验口径 | 汇总指标 |
|---|---|---|
| [八条件恢复](Restoration_Results.md) | 320×180、L=10、专用与八条件共享、理想 GT 数字参考 | [专用 CSV](data/window_v3_final_metrics.csv) / [历史共享 CSV](data/window_v3_shared_latest_metrics.csv) / [最终无 FiLM CSV](data/window_v3_nofilm_20261206.csv) |
| [五档模拟 v2 恢复](Analog_Restoration_Results.md) | 320×240、100–500 kSPS、L=5/10/20、多速率共享模型、理想 GT 数字参考 | [V3 CSV](data/analog_v3_metrics.csv) / [历史早融合 CSV](data/analog_burst_latest_metrics.csv) / [base64及集成 CSV](data/analog_base64_20261206.csv) |

两组为相同 REDS 源视频的不同真实接收批次，CSV 是图表汇总指标，不是逐帧原始结果。

## 上游固定证据

- [hybrid_receive @ 03732398](https://github.com/RBzhang/hybrid_receive/tree/03732398b6572008e4c1e0dc5b243fcd4def0e54)：接收协议、IQ、真实模拟链路 Stage 1–5 分析。
- [hybrid_compansation main @ d9583def](https://github.com/RBzhang/hybrid_compansation/tree/d9583defe74efa640375aec5bd0f450b14769793)：八条件训练、网络及评估。
- [hybrid_compansation feat/analog-v3 @ bf0f8514](https://github.com/RBzhang/hybrid_compansation/tree/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56)：五档速率、参考周期、消融与配对统计。

论文实验入口：[Evaluation.tex](../../paper/Section/Evaluation.tex)。真实数字 数字参考、系统能效与资源优势仍需独立证据。

## 2026-12-05 历史证据

2026-12-05 最新：五档模拟 v2 的 BurstNAFNet 早融合（6 邻居+2 数字参考、base48、34k）同权重 L=5/10/20 平均30.34/29.05/27.84 dB；八条件共享 Window v3（FiLM+蒸馏+重损伤微调27.5k）平均31.27 dB，相对八专用模型有符号差−0.038 dB（绝对差0.116）。两组同源不同接收批次，仍为理想 数字参考 离线结果。burst 无独立 数字参考 槽的实验仍可能从邻居槽获得真值 数字参考，不能称为纯模拟无 数字参考 基线。

- [main @ 3cdee39](https://github.com/RBzhang/hybrid_compansation/tree/3cdee39b218b256d5c922dbc56e3ca9454542d5b)
- [feat/analog-v3 @ 621954a](https://github.com/RBzhang/hybrid_compansation/tree/621954a33797a89794114f275adbaf7196dd2742)

## 2026-12-06 当前证据

2026-12-06 最新：五档早融合 BurstK6 base64/52k EMA 主单模型 L=5/10 平均30.65/29.34 dB（L=5 相对原始+9.58 dB、SSIM .916），两次训练的 EMA/raw 四成员集成30.83/29.49 dB；L=20 仅有历史 base48 的27.84 dB。八条件最终无 FiLM 27.5k共享融合模型平均31.266 dB，较专用模型低0.045 dB，相对匹配NAFNet平均配对+1.800 dB。两批仍为理想 数字参考 双向离线测试；meta_gate 仍存在，且无独立数字参考槽的 Burst 仍可能获得真值 数字参考。实际数字支路与系统资源收益待验证。

- [feat/analog-v3 @ 0935d3d](https://github.com/RBzhang/hybrid_compansation/tree/0935d3d65eb3468877675e5f4c0088050c6348d8)
- [main @ b56d58c](https://github.com/RBzhang/hybrid_compansation/tree/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd)

- [数字参考 槽退化扫描 @ e5b6379](https://github.com/RBzhang/hybrid_compansation/tree/e5b6379a270f35a263eb4a776ecef030b9646bd0)：固定 base64、L=5/10 各2000帧，独立已预对齐 数字参考 槽扰动，见五档核查报告与论文。

## 2026-12-07 当前证据

2026-12-07：五档分支新增退化感知训练（base64/52k EMA），完整 L=10 干净 数字参考 29.340→29.153 dB，代价0.187 dB；同种子2000帧/每参考周期的独立已预对齐 数字参考 槽扰动下，30 dB 像素噪声的恢复损失 L=5/10 从2.22/1.58降至0.36/0.30 dB，20 dB 噪声同条件收益5.21/4.00 dB。仍可能存在干净 数字参考 派生邻居，非完整数字无线鲁棒性。理想 数字参考 主模型及八条件共享结果不变。

[源版本](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/docs/ANALOG_ADAPTATION.md) · [退化扫描 CSV](data/analog_key_degrade_20261207.csv) · [完整 clean CSV](data/analog_key_degrade_clean_20261207.csv)。前一次无种子扫描保留为历史记录，论文采用新固定种子对照。

## 2026-12-08 当前证据：Xiph 八折

2026-12-08：新增 Xiph CIF/SIF 独立采集数据，32 条序列、17,294 源帧，五档共 86,470 个模拟接收帧记录。八折按序列标识划分（每折 26/2/4 条训练/验证/测试），各折独立训练 NAFNet 与 BurstK6 base32 并重建缓存。L=10 输入/先验/融合平均 PSNR 为 23.21/25.65/29.84 dB，融合较先验提升约 4.19 dB，八折均为正；L=5 融合 30.36 dB、SSIM 0.904，较自身输入提升约 7.15 dB。L=10 训练权重在 L=5 下为 30.35 dB。不同参考间隔的测试帧集合不同，不能把跨间隔均值差称为同帧配对增益。仍是理想数字参考、离线双向恢复；同源视频版本未按内容族隔离，非零样本泛化。

[独立核查](Xiph_Cross_Validation_Results.md) · [逐档 CSV](data/xiph_cv_rates_20261208.csv) · [逐折 CSV](data/xiph_cv_folds_20261208.csv) · [固定上游报告](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/docs/ANALOG_ADAPTATION.md)。

## 2026-12-09 当前证据：Xiph 参考间隔适配

2026-12-09：Xiph 同一八折、同折 NAFNet 先验，新增 L=20 训练的 BurstK6 base32，测试 L=20/10/5 的平均 PSNR 为 29.49/29.97/30.44 dB，SSIM 为 0.878/0.891/0.903；相同测试间隔下与 L=10/5 专训模型接近。固定 L=20 训练权重，测试间隔从20缩至10/5，32条序列等权均值分别提高0.54/1.03 dB，32/32条为正（非同帧配对）。第0折逐帧导出已由上游补齐，逐序列统计覆盖全部32条；L=10专训融合相对匹配先验的序列均值增益为3.78 dB，32/32为正。该结果支持已测三档参考间隔的共享权重部署（每折一个模型）；仍为理想数字参考的离线评估，未验证同源内容族隔离、严格同帧密度消融、真实数字无线闭环或系统资源收益。

[实验核查](Xiph_Cross_Validation_Results.md) · [训练/测试矩阵](data/xiph_cv_density_matrix_20261209.csv) · [逐档](data/xiph_cv_density_rates_20261209.csv) · [逐折](data/xiph_cv_density_folds_20261209.csv) · [32序列](data/xiph_cv_density_sequences_20261209.csv) · [固定上游报告](https://github.com/RBzhang/hybrid_compansation/blob/d4b683914f0ee9e732a2b9bb6c93ba865ef0d815/docs/ANALOG_ADAPTATION.md)。
