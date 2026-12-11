# 模拟 v2 真实接收数据恢复：feat/analog-v3 核查

> **2026-12-11 系统对照更新**：新增完整视频四系统对照：五档20%参考Hybrid SSIM .932844（Raw .513412、SFP .697860），Q25 77.089%；未压缩数字有效载荷较理想全数字减少80%。七档10%参考Hybrid SSIM .928705（Raw .572338、SFP .879075），Q25 80.0265%，数字载荷减少90%。完整集包含参考，不能和原模拟目标统计混用；GT是理想无损假设，不是实际数字链路或总资源优势。 [完整报告](System_Baseline_Results_20261211.md)。


> **2026-12-10 最终论文口径**：[最终证据报告](Final_Experiment_Results_20261210.md)。当前主实验 L=5：Raw 21.0702、SFP-12k 24.0773、匹配SFP-24k+FFT 24.3196、PRAF 30.6530 dB；配对+6.3335 [5.7893,6.9235]、+9.5829 [9.0231,10.1521]。27场景CI、10800同目标、两项胜率100%。Q25 71.361%、Q30 24.852%为联合门槛。L10估流替换收益1.9107 dB，L5全数字派生槽替换损失5.6404 dB，均固定权重。公共目标参考比例5/10/20%：28.1851/29.4391/30.6530 dB。源一致退化直接配对CI已归档，真实整链时延未验收。 以下旧报告保留历史，冲突时以最终证据报告为准。


> **当前更新见下文 2026-12-06 章节**；原报告作为 2026-12-04 V3 基线保留。

源提交：[bf0f8514](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/README.md)。与 [main 分支恢复核查](Restoration_Results.md) 并列，不是同一模型或同一接收数据的版本替换。

两分支均为真实反向散射采集，源视频均为 REDS 270 场景，采用同一场景划分（216/27/27）；不属于两个完全独立的源视频集。main 为 320×180 顺序扫描、八个衰减条件；feat/analog-v3 为第3节的 320×240 蛇形扫描、五档像素速率数据。两组是不同接收批次和不同模型，均已完成理想 GT 数字参考 的离线恢复。参考周期、参考数量、训练预算与损伤类型不同，不能以绝对 PSNR 差推断哪个架构更优，也不能将衰减标签换算为 SNR 或像素率。

依据 [独立分支固定版本](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/docs/ANALOG_ADAPTATION.md)，本组直接使用总体研究稿第3节的 receivedImage（135,000 接收帧，320×240），不是将 main 权重迁移到新数据：所有模型从零训练。场景 000–215/216–242/243–269 分别为训练/验证/测试，五档共享划分。训练 batch16、crop128、seed1234，验证可用中心 crop128，最终全帧评估；仅 模拟观测。L=5/10/20 每档分别 2160/2430/2565 帧，总计 10800/12150/12825 帧。所有 数字参考 来自 GT，双向未来参考需缓冲。未验证实际数字 数字参考 错误、端到端延迟或视频时序一致性。

网络沿用预对齐与三级融合，新增速率/版式五通道（速率、行列、组号、奇偶行）、12维元数据 FiLM、参考类型感知门控、HF-L1；数字参考 与 prior 比光度一致性，邻居与 noisy 比。初始 AnalogNAFNet 1.68M、AnalogWindowV3 2.84M，四参考（t±1 和两 数字参考）；增强版 24k 先验加 FFT 幅度损失，六参考（t±1/±2、两 数字参考），融合 12k + 4k SSIM 微调。五速率共享一套模型；逐率微调专家为可选对照。没有使用原始 IQ 或逐帧解码 JSON 作为模型输入。

![图7：两组实测数据及模拟 v2 恢复结果](../figures/reconstruction/fig14_analog_restoration.svg)

## 初始 L=5，12k 先验 + 12k 四参考融合

| kSPS | 接收 PSNR | 12k 条件化 NAFNet | AnalogWindowV3 | 对先验增益 | SSIM | Tier C |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 23.78 | 27.03 | 30.49 | +3.46 | 0.915 | 72.5% |
| 200 | 21.64 | 24.74 | 28.97 | +4.23 | 0.888 | 43.6% |
| 300 | 20.61 | 23.61 | 28.07 | +4.47 | 0.865 | 27.5% |
| 400 | 19.91 | 22.78 | 27.06 | +4.29 | 0.841 | 13.9% |
| 500 | 19.42 | 22.24 | 26.16 | +3.92 | 0.817 | 4.0% |

五档输入平均21.07、先验24.077、融合28.151 dB；同一10,800帧配对增益+4.074 dB，胜率99.935%，各档95%逐帧配对 CI 均为正。与同预算 vanilla NAFNet（24.219 dB）相比+3.932 dB；条件化先验反而比 vanilla 低0.142 dB，不能宣称条件通道提升了单帧性能。500 kSPS 的参考替换压力测试：正常26.16、全部替换22.01、仅替换 数字参考 23.53、仅替换邻居26.10 dB，支持理想 数字参考 的主要作用，但不是重新训练的 Key-only 因果消融。

## 增强配方及大 参考周期

| kSPS | 24k 先验 (L=5 子集) | L=10 遮挡+SSIM PSNR / SSIM | Tier C | L=20 专训+SSIM PSNR / SSIM | Tier C |
|---:|---:|---|---:|---|---:|
| 100 | 27.49 | 30.28 / 0.911 | 65.6% | 29.64 / 0.894 | 44.4% |
| 200 | 25.00 | 28.43 / 0.873 | 32.7% | 27.46 / 0.841 | 15.6% |
| 300 | 23.80 | 27.35 / 0.845 | 20.1% | 26.26 / 0.804 | 9.1% |
| 400 | 22.94 | 26.37 / 0.819 | 10.7% | 25.34 / 0.773 | 5.3% |
| 500 | 22.36 | 25.56 / 0.795 | 4.8% | 24.61 / 0.747 | 2.7% |

上表各模型按自身 参考周期 的完整 模拟观测 测试集合报告；24k 先验列来自 L=5 子集，不可直接相减当配对增益。L=10 遮挡+SSIM（共享模型，均值27.596 dB）相对24k先验在公共10,800帧上+3.353 dB、胜率99.88%；L=20 专训+SSIM（均值26.662 dB）在同一公共子集上+2.403 dB、胜率99.82%。L=10 无遮挡+SSIM 模型（27.563 dB）与遮挡版仅差+0.034 dB。

同一 L=10 无遮挡+SSIM 权重换用 L=5/10/20，交叉评测如下（各自 模拟观测 集合）：

| kSPS | L=5 | L=10（训练） | L=20 |
|---:|---:|---:|---:|
| 100 | 31.07 | 30.18 | 29.27 |
| 200 | 29.54 | 28.43 | 27.35 |
| 300 | 28.43 | 27.32 | 26.26 |
| 400 | 27.37 | 26.35 | 25.36 |
| 500 | 26.45 | 25.54 | 24.64 |
| 五档平均 | 28.57 | 27.56 | 26.58 |

每翻倍平均下降约0.9–1.0 dB是描述性趋势，并非完全相同测试帧上的严格配对；不要把 L=20 专训的+2.403 dB 配对增益误归到 L=10 权重交叉测试。L=17 尚未测试，不外推其精确性能。逐率专家比共享 L=10 无遮挡+SSIM 高0.09–0.37 dB，但需要五份融合权重。

## 关键机制与负结果

- 参考对齐后可用性随时间距离下降：原始模拟目标估流的 数字参考 对齐 PSNR（距2/3/5帧）22.7/20.8/19.7 dB，未对齐16.3/15.6/14.2 dB；oracle 使用干净目标仅作诊断。
- 末轮实验在同一12,150帧上：遮挡掩码+0.034 dB（200档帧级CI跨零）；学习式流虽然提升 数字参考 对齐+0.30～0.68 dB，却使恢复−0.822 dB；监督门控−0.0215 dB；联合 flow+融合−0.271 dB。不能据此证明所有对齐方案已达上限；当前配方下继续堆叠这些模块收益有限。
- 13500份测试场景 JSON 中与10,800个模拟观测配对的全局解码特征，对老师恢复增益的速率内线性拟合R²=0.0187，对输入PSNR为0.109。pilot均值与输入PSNR为负相关−0.300，不是“同步越好画质越好”的证据。仅说明这些统计量的线性解释力弱，不能排除逐像素 IQ 或非线性先验价值。
- self-reference（目标 GT 替代全部参考）为刻意泄漏的 oracle，100/500档34.68/35.39 dB，不能用于实际系统主结果。观察支持参考质量重要，但不证明模型容量或对齐不存在其他瓶颈。

完整指标、源码检查和证据链接见 本文。



## 核查发现与复现要求

1. 读取实际 test_best.json 与 paired JSON，核对五档均值和计数；L=5 配对 +4.073744 dB，L=10 遮挡+SSIM 公共子集 +3.352569 dB，L=20 专训+SSIM 公共子集 +2.402707 dB。后两者配对帧数10800而非各模型完整测试集12150/12825。分支文档“L=20 +2.40”与同权重扫描相邻排版容易误读，本文分开。
2. analog_data.py 固定场景划分，key_indices 将未来 数字参考 截断到最后真实 数字参考 并标记 next_valid；训练/测试目标只选非 数字参考。六参考加载按当前 参考周期 替换落在合法 数字参考 的邻居槽；teacher-only 缓存是跨参考间隔 正确性前提。需核实本地缓存生成参数、覆盖率、教师checkpoint与每个 参考周期 的 Key/掩码/邻居缓存指纹，防止旧 L=5 clean 数字参考 缓存被跨参考间隔 复用为未授权 GT。代码存在 --scenes 部分写入选项；不可仅凭数组形状判断完整性。main 的 clean 初始化风险另见主分支核查。
3. paired_analog.py 按 (scene,frame,rate) 取交集，逐帧重采样，不考虑同源视频内及跨速率相关；正式论文建议按27场景联合重采样。未提交逐帧 dump、checkpoint、原始图像或实际缓存，无法独立检查 GT 泄漏、逐帧重算、共同子集筛选或训练过程。单种子、部分验证裁剪，建议在论文锁定模型前记录完整验证选择协议。
4. 两组源视频相同，不能作为独立跨数据集泛化；本组已完成五档真实数据恢复，但尚缺 L=17、实际数字 数字参考、视频时间一致性、在线延迟/吞吐与匹配资源/能耗基线。L=5/10/20 的 数字参考 比例为20/10/5%，不是系统完整时频开销。
5. main 的八个配对 JSON 和 audit_report.txt 在 feat/analog-v3 中 blob 完全一致（9项），但两组实验主表不合并。报告中“消除行尾干扰”仅是蛇形改善行间空间邻接，不代表无链路记忆；“不可逆丢失”与“门控榨干”均应保守表述为已观察的高频失真与当前方案负结果。

## 固定证据链接

- [适配报告](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/docs/ANALOG_ADAPTATION.md)；[汇总](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_summary.md)；[数据代码](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/analog_data.py)；[模型](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/analog_models.py)；[评测](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/evaluate_analog.py)；[配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/paired_analog.py)；[先验缓存](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/build_analog_restored_cache.py)；[预对齐](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/build_analog_warped_cache.py)。
- [L=5 v3](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_v1/test_best.json) · [配对12k老师](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_v1/paired_v3_vs_prior.json) · [vanilla](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_nafnet_vanilla_v1/test_best.json) · [24k先验](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_nafnet_24k_fft_v1/test_best.json)。
- [L=10 遮挡+SSIM](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/test_best.json) · [公共子集配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/paired_vs_prior24.json) · [L=20 专训](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop20_6ref_ssim_v1/test_best.json) · [公共子集配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop20_6ref_ssim_v1/paired_vs_prior24.json)。
- 同权重：[L=5](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/cross_gop5.json) · [L=10](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/test_best.json) · [L=20](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/cross_gop20.json)。
- 配对负结果：[遮挡](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/paired_vs_gop10_ssim.json) · [学习式流](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_flow_ssim_v1/paired_vs_occ_ssim.json) · [监督门控](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_rel_ssim_v1/paired_vs_occ_ssim.json) · [联合训练](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3j_gop10_ssim_v1/paired_vs_occ_ssim.json) · [JSON统计](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_iq_prior_analysis.json)。

本次只核查已提交文件，不修改训练仓库，不执行新训练，不更改接收机。 


## 2026-12-05 更新：多帧早融合与宽模型（当前最佳已归档结果）

固定提交 [621954a](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/docs/ANALOG_ADAPTATION.md)，较前次增加 4 个提交。原 V3 结果保留为历史基线，不再称为当前最优。所有结果仍是同一 REDS 场景划分、真实模拟接收、理想 GT 数字参考、双向离线评估。

### 架构与实验演进

`BurstNAFNet` 直接拼接当前观测、单帧先验、Farneback 预对齐的邻居和可选两个 数字参考、五个位置平面，再通过 NAFNet 编解码器预测相对于 noisy 的残差；没有显式参考门控、FiLM 特征调制或独立参考编码器。4 邻居+2 数字参考 为 13 通道，6 邻居+2 数字参考 为 15 通道。位置平面仍存在，不能声称整个模型完全无元数据。参考 [analog_models.py](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/analog_models.py)、[train_analog.py](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/train_analog.py)。

| L=10 模型 | 100 | 200 | 300 | 400 | 500 | 平均 PSNR |
|---|---:|---:|---:|---:|---:|---:|
| V3 遮挡+SSIM（历史） | 30.28 | 28.43 | 27.35 | 26.37 | 25.56 | 27.60 |
| burst（无独立 数字参考 槽）+SSIM | 29.41 | 27.25 | 26.06 | 25.10 | 24.36 | 26.44 |
| burstk 4 邻居+SSIM | 30.27 | 28.66 | 27.60 | 26.68 | 25.92 | 27.82 |
| burstk6 base32+SSIM | 30.72 | 28.99 | 27.85 | 26.88 | 26.07 | 28.10 |
| burstk6 base48 30k | 31.73 | 29.80 | 28.58 | 27.54 | 26.71 | 28.87 |
| burstk6 base48 34k+SSIM | 31.95 | 29.99 | 28.75 | 27.69 | 26.86 | 29.05 |

每档 2430 帧，共12150。burstk6 vs V3 同帧 +0.502728 dB（93.79%胜率）；vs 4 邻居 +0.275412 dB（88.58%）；base48 vs base32 +0.949299 dB（99.967%胜率，而非严格100%；各档帧级95% CI 均为正）。宽度、步数、batch、参考增强及验证配置同时改变，不可将全部增益归因于容量。base48 配置为 30k+4k、batch8、crop128、seed1234、HF .1/FFT .05，SSIM 微调 .3，lr 2e-4→5e-5；四种参考扰动概率均为0，遮挡关闭，验证最多200 batch。约3.73M融合参数（上游报告，未独立计数），不含先验与缓存。base32约1.67M。

**关键核查：burst 并非严格无 数字参考。** [analog_data.py](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/analog_data.py) 的 `__getitem__` 在 prealigned 分支先按当前 参考周期 将命中 prev/next 数字参考 的邻居槽替换成 warped GT 数字参考，再在 `use_clean_keys=False` 时清空独立 keys 张量。train/evaluate 的 burst 均走该分支。因此 +2.271929 dB（公共10800帧 vs 24k先验、胜率99.73%）只能称为无独立 数字参考 槽模型增益，不能证明纯模拟邻居独立贡献或严格 analog-only 性能。必须在禁用 数字参考 时同时禁止邻居替换，验证 teacher-only cache 并重训/重测；已合法提供 数字参考 的 burstk 不因此被判为目标 GT 泄漏，但仍需缓存核验。早融合优于 V3 的结果支持联合处理策略，不单独证明亚像素反卷积机制。

### 同权重跨参考间隔：base48 34k（L=10 训练）

| kSPS | L=5 PSNR/SSIM | L=10 PSNR/SSIM | L=20 PSNR/SSIM | L=5/10/20 Tier C |
|---:|---:|---:|---:|---:|
| 100 | 33.17 / 0.949 | 31.95 / 0.933 | 30.90 / 0.915 | 97.5% / 87.4% / 69.9% |
| 200 | 31.38 / 0.929 | 29.99 / 0.903 | 28.73 / 0.871 | 83.8% / 59.3% / 35.6% |
| 300 | 30.12 / 0.911 | 28.75 / 0.879 | 27.45 / 0.839 | 69.1% / 42.1% / 22.8% |
| 400 | 28.98 / 0.892 | 27.69 / 0.856 | 26.44 / 0.811 | 51.7% / 27.4% / 13.8% |
| 500 | 28.03 / 0.874 | 26.86 / 0.836 | 25.67 / 0.788 | 33.7% / 17.1% / 8.9% |
| 均值 PSNR | 30.34 | 29.05 | 27.84 | — |

每档 L=5/10/20 分别2160/2430/2565帧，模拟观测帧集合不同，不能作跨参考间隔 配对。L=5 的 matched raw 均值21.070（约+9.27 dB，包含单帧和多帧及 数字参考 的全部增益，不是纯 数字参考 增益）；相对同 参考周期 旧 V3 28.151 为描述性+2.19 dB，不是匹配预算消融。L=20 旧 base32 4邻居专训均值27.049，不能与 base48 交叉测试混为同权重实验。L=17未测。

其他结果：4邻居 burstk vs 24k prior 公共10800帧 +3.582623 dB（99.84%胜率）；数字参考 遮挡筛选版微调后 vs 原始 数字参考 −0.065467 dB（32.44%胜率），不建议默认采用；逐率专家仅+0.04～0.17 dB（上游报告），保留共享模型优先。当前未提供 base48 对匹配24k先验的逐帧配对文件；不可把描述性均值差写为配对 CI。

### 源文件与核查差异

- [base48 34k 全帧](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_ssim_v1/test_best.json)、[L=5](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_ssim_v1/cross_gop5.json)、[L=20](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_ssim_v1/cross_gop20.json)、[配对](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_ssim_v1/paired_vs_base32.json)、[配置](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_ssim_v1/config.json)。
- [30k 未微调 JSON](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_base48_30k_v1/test_best.json) 五档算术均值 **28.873**，上游文字28.73有误；微调均值29.048，增益0.175 dB（描述性）。
- [burst 配对](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burst_gop10_ssim_v1/paired_vs_prior24.json)、[burstk 配对](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk_gop10_ssim_v1/paired_vs_prior24.json)、[六邻居 vs V3](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_gop10_ssim_v1/paired_vs_v3.json)、[vs 四邻居](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_gop10_ssim_v1/paired_vs_burstk4.json)、[掩码对照](https://github.com/RBzhang/hybrid_compansation/blob/621954a33797a89794114f275adbaf7196dd2742/runs/analog_burstk6_masked_gop10_ssim_v1/paired_vs_raw.json)。
- [最新汇总 CSV](data/analog_burst_latest_metrics.csv)。未重新运行模型，未获取实际缓存/权重/逐帧文件；正式投稿需场景级CI、独立种子、真实数字参考、缓存覆盖与因果窗口、推理时延。


## 2026-12-06 最新：base64 EMA 与集成

固定证据：[报告](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/docs/ANALOG_ADAPTATION.md)；[主模型结果](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/runs/analog_burstk6_base64_48k_ssim_v1/test_best_ema.json)、[L=5](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/runs/analog_burstk6_base64_48k_ssim_v1/cross_gop5.json)、[四成员集成 L=5](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/runs/analog_ensemble_seeds_gop5.json)、[L=10](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/runs/analog_ensemble_seeds_gop10.json)、[CSV](data/analog_base64_20261206.csv)。

| kSPS | base64 L=5 | base64 L=10 | seed2024 L=10 | 集成 L=5 | 集成 L=10 |
|---:|---:|---:|---:|---:|---:|
| 100 | 33.54 | 32.32 | 32.39 | 33.74 | 32.50 |
| 200 | 31.70 | 30.30 | 30.35 | 31.87 | 30.45 |
| 300 | 30.42 | 29.02 | 29.08 | 30.59 | 29.16 |
| 400 | 29.28 | 27.95 | 28.01 | 29.44 | 28.09 |
| 500 | 28.33 | 27.11 | 27.16 | 28.49 | 27.25 |
| 均值 | 30.65 | 29.34 | 29.40 | 30.83 | 29.49 |

主模型约6.59M融合参数（报告值），48k+4k SSIM、crop160、batch3、EMA .999；第二seed微调batch4，并非严格只改随机种子。base64较base48 +.29 dB（训练预算/crop/EMA不同）；base32 10邻居相对6邻居配对 +.047734 dB，12150帧，胜率66.65%；[配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/0935d3d65eb3468877675e5f4c0088050c6348d8/runs/analog_burstk10_gop10_ssim_v1/paired_vs_n6.json)。追加8k精修均值差+.002 dB，异构容量集成较单模型差约.07/.09 dB（L=10/5）。不把负结果解释为理论上限。四成员同容量集成不是单模型。未归档base64 L=20/17。`analog_data.py` 仍在禁用数字参考张量前替换邻居槽，严格纯模拟基线仍无效；未复跑权重或缓存。


## 2026-12-06 补充：数字参考 槽退化敏感性

[源码](https://github.com/RBzhang/hybrid_compansation/blob/e5b6379a270f35a263eb4a776ecef030b9646bd0/evaluate_analog_key_robustness.py) / [L=5 JSON](https://github.com/RBzhang/hybrid_compansation/blob/e5b6379a270f35a263eb4a776ecef030b9646bd0/runs/key_robustness_gop5.json) / [L=10 JSON](https://github.com/RBzhang/hybrid_compansation/blob/e5b6379a270f35a263eb4a776ecef030b9646bd0/runs/key_robustness_gop10.json)。各档测试集顺序前400帧，固定 base64 EMA，非全测试集、随机扰动未固定种子。按五档均值重算，不直接复用报告中单一 数字参考 PSNR 列。

| 扰动 | 数字参考 PSNR L=5 | L=5 PSNR | Δ5 | 数字参考 PSNR L=10 | L=10 PSNR | Δ10 |
|---|---:|---:|---:|---:|---:|---:|
| clean | 100.0 | 30.46 | 0.00 | 100.0 | 29.02 | 0.00 |
| noise40 | 40.0 | 30.10 | -0.36 | 40.0 | 28.78 | -0.24 |
| noise35 | 35.1 | 29.50 | -0.96 | 35.0 | 28.36 | -0.66 |
| noise30 | 30.1 | 28.25 | -2.22 | 30.1 | 27.44 | -1.58 |
| noise25 | 25.2 | 26.30 | -4.17 | 25.2 | 25.91 | -3.10 |
| noise20 | 20.4 | 24.04 | -6.42 | 20.4 | 24.04 | -4.98 |
| quant8b | 100.0 | 30.46 | 0.00 | 100.0 | 29.02 | 0.00 |
| quant6b | 46.8 | 30.38 | -0.09 | 46.8 | 28.96 | -0.06 |
| quant4b | 34.3 | 29.36 | -1.10 | 34.3 | 28.25 | -0.77 |
| quant3b | 27.7 | 27.71 | -2.76 | 27.7 | 27.08 | -1.94 |
| drop5pct | 19.6 | 29.82 | -0.64 | 19.5 | 28.46 | -0.56 |
| drop10pct | 16.6 | 29.24 | -1.22 | 16.5 | 27.97 | -1.05 |
| drop20pct | 13.6 | 28.26 | -2.21 | 13.5 | 27.17 | -1.85 |
| drop30pct | 11.8 | 27.46 | -3.00 | 11.7 | 26.57 | -2.45 |
| shift1px | 23.9 | 29.23 | -1.23 | 23.9 | 28.27 | -0.75 |
| shift2px | 20.0 | 28.45 | -2.01 | 20.0 | 27.64 | -1.38 |
| rot0.5deg | 25.7 | 29.30 | -1.16 | 25.7 | 28.28 | -0.73 |
| rot1.0deg | 21.6 | 28.36 | -2.11 | 21.5 | 27.55 | -1.46 |
| occ10pct | 21.8 | 29.89 | -0.57 | 22.0 | 28.53 | -0.49 |
| occ25pct | 17.8 | 28.92 | -1.55 | 17.8 | 27.79 | -1.23 |
| occ40pct | 15.7 | 28.09 | -2.38 | 15.8 | 27.15 | -1.87 |
| key=prior | 21.9 | 24.49 | -5.97 | 18.8 | 24.50 | -4.52 |

只扰动已经预对齐的独立 数字参考 槽，邻居槽仍可能含干净 数字参考，不等同于真实数字误码、严格无 数字参考 或重估流实验。1px 平移的 L=5 损失超过1 dB，不可宣称该门槛保证损失小于1 dB；各单项损失也不能推出组合退化保证。


## 2026-12-07 最新核查：参考帧退化感知训练

固定源 [6e768c6](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/docs/ANALOG_ADAPTATION.md) §6.22；八条件 main 与接收分析仓库未更新。基线与 DA 均 base64/52k EMA、L=10训练、seed1234、batch3、crop160、同损失及 clean 验证 PSNR 选择。增强分六族：遮挡(.2,5–30%)、块置零(.3,0–25%)、噪声(.5,20–40 dB)、量化(.3,3–7 bit)、四方向1px循环平移(.3)、归一化仿射旋转(.2,±0.5°)。按样本触发，量化位宽按 batch 共享，其他强度按样本；训练与测试共用算子。额外固定30 dB验证用于记录而非checkpoint选择。没有新骨干或额外融合前向。

完整 L=10 clean 测试每档2430帧、合计12150（上游文字2160为笔误），均值 PSNR 29.339780→29.153245（−0.186535 dB），SSIM .887197→.884017，Tier C .506255→.485267。另在 L=5/10 各2000帧固定种子1234扫描22条件（含clean与prior替换），220个条件×速率×参考周期组合均核对400帧且新旧平均数字参考 PSNR完全一致。以下为同条件聚合均值差，非带CI的逐帧配对检验。

| 条件 | L=5 Base | L=5 DA | Δ5 | L=10 Base | L=10 DA | Δ10 |
|---|---:|---:|---:|---:|---:|---:|
| clean | 30.46 | 30.17 | -0.30 | 29.02 | 28.90 | -0.12 |
| noise40 | 30.10 | 30.09 | -0.02 | 28.78 | 28.83 | 0.06 |
| noise35 | 29.50 | 29.98 | 0.48 | 28.36 | 28.75 | 0.39 |
| noise30 | 28.25 | 29.80 | 1.56 | 27.44 | 28.60 | 1.15 |
| noise25 | 26.29 | 29.56 | 3.26 | 25.91 | 28.36 | 2.45 |
| noise20 | 24.04 | 29.25 | 5.21 | 24.04 | 28.04 | 4.00 |
| quant8b | 30.46 | 30.17 | -0.30 | 29.02 | 28.90 | -0.12 |
| quant6b | 30.38 | 30.14 | -0.24 | 28.96 | 28.88 | -0.08 |
| quant4b | 29.36 | 29.88 | 0.52 | 28.25 | 28.67 | 0.41 |
| quant3b | 27.71 | 29.43 | 1.72 | 27.08 | 28.24 | 1.16 |
| drop5pct | 29.81 | 30.10 | 0.29 | 28.45 | 28.82 | 0.37 |
| drop10pct | 29.24 | 30.03 | 0.79 | 27.98 | 28.75 | 0.77 |
| drop20pct | 28.26 | 29.89 | 1.64 | 27.17 | 28.60 | 1.43 |
| drop30pct | 27.47 | 29.75 | 2.29 | 26.57 | 28.45 | 1.88 |
| shift1px | 29.23 | 29.88 | 0.65 | 28.27 | 28.71 | 0.43 |
| shift2px | 28.45 | 29.05 | 0.60 | 27.64 | 27.98 | 0.34 |
| rot0.5deg | 29.30 | 29.73 | 0.43 | 28.28 | 28.59 | 0.30 |
| rot1.0deg | 28.36 | 29.16 | 0.80 | 27.55 | 28.05 | 0.50 |
| occ10pct | 29.90 | 30.00 | 0.11 | 28.54 | 28.72 | 0.19 |
| occ25pct | 28.94 | 29.75 | 0.81 | 27.79 | 28.40 | 0.60 |
| occ40pct | 28.11 | 29.50 | 1.40 | 27.15 | 28.09 | 0.94 |
| key=prior | 24.49 | 26.10 | 1.61 | 24.50 | 25.24 | 0.74 |

30 dB噪声相对各自clean损失 L=5/10 为 2.217/1.575→0.363/0.300 dB；20 dB噪声增益5.208/4.000 dB；30%块置零增益2.287/1.881 dB；2px平移仍损失1.120/.916 dB。上游重复结论称27.44为L=10 clean，实为30 dB噪声基线；clean为29.019，DA在20 dB下28.040低于该clean值。不能把不同参考周期子集视为同帧对照，不能由单项试验推出联合退化保证。训练/测试只修改独立预对齐数字参考槽，未同步修改已经替换为GT 数字参考的邻居槽，也未重新估流；数字参考=prior不等于无数字参考。仅一个训练种子、一个测试扰动种子、前400帧/档，无场景级CI。保留旧clean模型作为理想参考基线，DA作为受损参考候选，不以不同测试口径替换主表。

源文件：[增强算子](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/analog_key_augment.py)、[训练](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/train_analog.py)、[评估](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/evaluate_analog_key_robustness.py)、[48k配置](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/analog_burstk6_base64_48k_deg_v1/config.json)、[52k配置](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/analog_burstk6_base64_48k_deg_ssim_v1/config.json)、[clean对照](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/analog_burstk6_deg_compare.json)、[L=5对照](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/key_robustness_gop5_compare.json)、[L=10对照](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/key_robustness_gop10_compare.json)；[逐档扫描CSV](data/analog_key_degrade_20261207.csv)、[完整clean CSV](data/analog_key_degrade_clean_20261207.csv)。

存储清理：[上游记录](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/docs/CLEANUP_2026-12-06.md) 报告删除约242GB历史缓存和权重、保留代码及归档指标，并进行了缓存头部、数据集构建、主权重加载及少量帧复跑核验；本次未独立检查本地文件或复跑模型。清理文档称base48用4邻居，与实际 [config](https://github.com/RBzhang/hybrid_compansation/blob/6e768c62b04a28d3b21e68b418b5decbf845c1cc/runs/analog_burstk6_base48_30k_ssim_v1/config.json) 六邻居不一致，以配置为准；L=5和L=10 数字参考缓存构建时的先验版本不同亦须保留复现记录。历史权重删除后需要重训才能重新计算相应基线。

## 2026-12-08：跨视频来源补充验证

2026-12-08：新增 Xiph CIF/SIF 独立采集数据，32 条序列、17,294 源帧，五档共 86,470 个模拟接收帧记录。八折按序列标识划分（每折 26/2/4 条训练/验证/测试），各折独立训练 NAFNet 与 BurstK6 base32 并重建缓存。L=10 输入/先验/融合平均 PSNR 为 23.21/25.65/29.84 dB，融合较先验提升约 4.19 dB，八折均为正；L=5 融合 30.36 dB、SSIM 0.904，较自身输入提升约 7.15 dB。L=10 训练权重在 L=5 下为 30.35 dB。不同参考间隔的测试帧集合不同，不能把跨间隔均值差称为同帧配对增益。仍是理想数字参考、离线双向恢复；同源视频版本未按内容族隔离，非零样本泛化。

详见 [Xiph 八折独立核查](Xiph_Cross_Validation_Results.md)。本报告 REDS 主实验数据保持不变。

## 2026-12-09：Xiph 参考间隔适配

2026-12-09：Xiph 同一八折、同折 NAFNet 先验，新增 L=20 训练的 BurstK6 base32，测试 L=20/10/5 的平均 PSNR 为 29.49/29.97/30.44 dB，SSIM 为 0.878/0.891/0.903；相同测试间隔下与 L=10/5 专训模型接近。固定 L=20 训练权重，测试间隔从20缩至10/5，32条序列等权均值分别提高0.54/1.03 dB，32/32条为正（非同帧配对）。第0折逐帧导出已由上游补齐，逐序列统计覆盖全部32条；L=10专训融合相对匹配先验的序列均值增益为3.78 dB，32/32为正。该结果支持已测三档参考间隔的共享权重部署（每折一个模型）；仍为理想数字参考的离线评估，未验证同源内容族隔离、严格同帧密度消融、真实数字无线闭环或系统资源收益。

详见 [Xiph 独立核查](Xiph_Cross_Validation_Results.md)。REDS 本报告数值不变。
