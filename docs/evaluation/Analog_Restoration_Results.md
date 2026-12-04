# 模拟 v2 真实接收数据恢复：feat/analog-v3 核查

源提交：[bf0f8514](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/README.md)。与 [main 分支恢复核查](Restoration_Results.md) 并列，不是同一模型或同一接收数据的版本替换。

两分支均为真实反向散射采集，源视频均为 REDS 270 场景，采用同一场景划分（216/27/27）；不属于两个完全独立的源视频集。main 为 320×180 顺序扫描、八个衰减条件；feat/analog-v3 为第3节的 320×240 蛇形扫描、五档像素速率数据。两组是不同接收批次和不同模型，均已完成理想 GT Key 的离线恢复。GOP、参考数量、训练预算与损伤类型不同，不能以绝对 PSNR 差推断哪个架构更优，也不能将衰减标签换算为 SNR 或像素率。

依据 [独立分支固定版本](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/docs/ANALOG_ADAPTATION.md)，本组直接使用总体研究稿第3节的 receivedImage（135,000 接收帧，320×240），不是将 main 权重迁移到新数据：所有模型从零训练。场景 000–215/216–242/243–269 分别为训练/验证/测试，五档共享划分。训练 batch16、crop128、seed1234，验证可用中心 crop128，最终全帧评估；仅 No-Key。GOP5/10/20 每档分别 2160/2430/2565 帧，总计 10800/12150/12825 帧。所有 Key 来自 GT，双向未来参考需缓冲。未验证实际数字 Key 错误、端到端延迟或视频时序一致性。

网络沿用预对齐与三级融合，新增速率/版式五通道（速率、行列、组号、奇偶行）、12维元数据 FiLM、参考类型感知门控、HF-L1；Key 与 prior 比光度一致性，邻居与 noisy 比。初始 AnalogNAFNet 1.68M、AnalogWindowV3 2.84M，四参考（t±1 和两 Key）；增强版 24k 先验加 FFT 幅度损失，六参考（t±1/±2、两 Key），融合 12k + 4k SSIM 微调。五速率共享一套模型；逐率微调专家为可选对照。没有使用原始 IQ 或逐帧解码 JSON 作为模型输入。

![图7：两组实测数据及模拟 v2 恢复结果](../figures/reconstruction/fig14_analog_restoration.svg)

## 初始 GOP5，12k 先验 + 12k 四参考融合

| kSPS | 接收 PSNR | 12k 条件化 NAFNet | AnalogWindowV3 | 对先验增益 | SSIM | Tier C |
|---:|---:|---:|---:|---:|---:|---:|
| 100 | 23.78 | 27.03 | 30.49 | +3.46 | 0.915 | 72.5% |
| 200 | 21.64 | 24.74 | 28.97 | +4.23 | 0.888 | 43.6% |
| 300 | 20.61 | 23.61 | 28.07 | +4.47 | 0.865 | 27.5% |
| 400 | 19.91 | 22.78 | 27.06 | +4.29 | 0.841 | 13.9% |
| 500 | 19.42 | 22.24 | 26.16 | +3.92 | 0.817 | 4.0% |

五档输入平均21.07、先验24.077、融合28.151 dB；同一10,800帧配对增益+4.074 dB，胜率99.935%，各档95%逐帧配对 CI 均为正。与同预算 vanilla NAFNet（24.219 dB）相比+3.932 dB；条件化先验反而比 vanilla 低0.142 dB，不能宣称条件通道提升了单帧性能。500 kSPS 的参考替换压力测试：正常26.16、全部替换22.01、仅替换 Key 23.53、仅替换邻居26.10 dB，支持理想 Key 的主要作用，但不是重新训练的 Key-only 因果消融。

## 增强配方及大 GOP

| kSPS | 24k 先验 (GOP5 子集) | GOP10 遮挡+SSIM PSNR / SSIM | Tier C | GOP20 专训+SSIM PSNR / SSIM | Tier C |
|---:|---:|---|---:|---|---:|
| 100 | 27.49 | 30.28 / 0.911 | 65.6% | 29.64 / 0.894 | 44.4% |
| 200 | 25.00 | 28.43 / 0.873 | 32.7% | 27.46 / 0.841 | 15.6% |
| 300 | 23.80 | 27.35 / 0.845 | 20.1% | 26.26 / 0.804 | 9.1% |
| 400 | 22.94 | 26.37 / 0.819 | 10.7% | 25.34 / 0.773 | 5.3% |
| 500 | 22.36 | 25.56 / 0.795 | 4.8% | 24.61 / 0.747 | 2.7% |

上表各模型按自身 GOP 的完整 No-Key 测试集合报告；24k 先验列来自 GOP5 子集，不可直接相减当配对增益。GOP10 遮挡+SSIM（共享模型，均值27.596 dB）相对24k先验在公共10,800帧上+3.353 dB、胜率99.88%；GOP20 专训+SSIM（均值26.662 dB）在同一公共子集上+2.403 dB、胜率99.82%。GOP10 无遮挡+SSIM 模型（27.563 dB）与遮挡版仅差+0.034 dB。

同一 GOP10 无遮挡+SSIM 权重换用 GOP5/10/20，交叉评测如下（各自 No-Key 集合）：

| kSPS | GOP5 | GOP10（训练） | GOP20 |
|---:|---:|---:|---:|
| 100 | 31.07 | 30.18 | 29.27 |
| 200 | 29.54 | 28.43 | 27.35 |
| 300 | 28.43 | 27.32 | 26.26 |
| 400 | 27.37 | 26.35 | 25.36 |
| 500 | 26.45 | 25.54 | 24.64 |
| 五档平均 | 28.57 | 27.56 | 26.58 |

每翻倍平均下降约0.9–1.0 dB是描述性趋势，并非完全相同测试帧上的严格配对；不要把 GOP20 专训的+2.403 dB 配对增益误归到 GOP10 权重交叉测试。GOP17 尚未测试，不外推其精确性能。逐率专家比共享 GOP10 无遮挡+SSIM 高0.09–0.37 dB，但需要五份融合权重。

## 关键机制与负结果

- 参考对齐后可用性随时间距离下降：原始模拟目标估流的 Key 对齐 PSNR（距2/3/5帧）22.7/20.8/19.7 dB，未对齐16.3/15.6/14.2 dB；oracle 使用干净目标仅作诊断。
- 末轮实验在同一12,150帧上：遮挡掩码+0.034 dB（200档帧级CI跨零）；学习式流虽然提升 Key 对齐+0.30～0.68 dB，却使恢复−0.822 dB；监督门控−0.0215 dB；联合 flow+融合−0.271 dB。不能据此证明所有对齐方案已达上限；当前配方下继续堆叠这些模块收益有限。
- 13500份测试场景 JSON 中与10,800个No-Key配对的全局解码特征，对老师恢复增益的速率内线性拟合R²=0.0187，对输入PSNR为0.109。pilot均值与输入PSNR为负相关−0.300，不是“同步越好画质越好”的证据。仅说明这些统计量的线性解释力弱，不能排除逐像素 IQ 或非线性先验价值。
- self-reference（目标 GT 替代全部参考）为刻意泄漏的 oracle，100/500档34.68/35.39 dB，不能用于实际系统主结果。观察支持参考质量重要，但不证明模型容量或对齐不存在其他瓶颈。

完整指标、源码检查和证据链接见 本文。



## 核查发现与复现要求

1. 读取实际 test_best.json 与 paired JSON，核对五档均值和计数；GOP5 配对 +4.073744 dB，GOP10 遮挡+SSIM 公共子集 +3.352569 dB，GOP20 专训+SSIM 公共子集 +2.402707 dB。后两者配对帧数10800而非各模型完整测试集12150/12825。分支文档“GOP20 +2.40”与同权重扫描相邻排版容易误读，本文分开。
2. analog_data.py 固定场景划分，key_indices 将未来 Key 截断到最后真实 Key 并标记 next_valid；训练/测试目标只选非 Key。六参考加载按当前 GOP 替换落在合法 Key 的邻居槽；teacher-only 缓存是跨 GOP 正确性前提。需核实本地缓存生成参数、覆盖率、教师checkpoint与每个 GOP 的 Key/掩码/邻居缓存指纹，防止旧 GOP5 clean Key 缓存被跨 GOP 复用为未授权 GT。代码存在 --scenes 部分写入选项；不可仅凭数组形状判断完整性。main 的 clean 初始化风险另见主分支核查。
3. paired_analog.py 按 (scene,frame,rate) 取交集，逐帧重采样，不考虑同源视频内及跨速率相关；正式论文建议按27场景联合重采样。未提交逐帧 dump、checkpoint、原始图像或实际缓存，无法独立检查 GT 泄漏、逐帧重算、共同子集筛选或训练过程。单种子、部分验证裁剪，建议在论文锁定模型前记录完整验证选择协议。
4. 两组源视频相同，不能作为独立跨数据集泛化；本组已完成五档真实数据恢复，但尚缺 GOP17、实际数字 Key、视频时间一致性、在线延迟/吞吐与匹配资源/能耗基线。GOP5/10/20 的 Key 比例为20/10/5%，不是系统完整时频开销。
5. main 的八个配对 JSON 和 audit_report.txt 在 feat/analog-v3 中 blob 完全一致（9项），但两组实验主表不合并。报告中“消除行尾干扰”仅是蛇形改善行间空间邻接，不代表无链路记忆；“不可逆丢失”与“门控榨干”均应保守表述为已观察的高频失真与当前方案负结果。

## 固定证据链接

- [适配报告](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/docs/ANALOG_ADAPTATION.md)；[汇总](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_summary.md)；[数据代码](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/analog_data.py)；[模型](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/analog_models.py)；[评测](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/evaluate_analog.py)；[配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/paired_analog.py)；[先验缓存](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/build_analog_restored_cache.py)；[预对齐](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/build_analog_warped_cache.py)。
- [GOP5 v3](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_v1/test_best.json) · [配对12k老师](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_v1/paired_v3_vs_prior.json) · [vanilla](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_nafnet_vanilla_v1/test_best.json) · [24k先验](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_nafnet_24k_fft_v1/test_best.json)。
- [GOP10 遮挡+SSIM](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/test_best.json) · [公共子集配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/paired_vs_prior24.json) · [GOP20 专训](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop20_6ref_ssim_v1/test_best.json) · [公共子集配对](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop20_6ref_ssim_v1/paired_vs_prior24.json)。
- 同权重：[GOP5](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/cross_gop5.json) · [GOP10](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/test_best.json) · [GOP20](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_6ref_ssim_v1/cross_gop20.json)。
- 配对负结果：[遮挡](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_occ_ssim_v1/paired_vs_gop10_ssim.json) · [学习式流](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_flow_ssim_v1/paired_vs_occ_ssim.json) · [监督门控](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3_gop10_rel_ssim_v1/paired_vs_occ_ssim.json) · [联合训练](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_v3j_gop10_ssim_v1/paired_vs_occ_ssim.json) · [JSON统计](https://github.com/RBzhang/hybrid_compansation/blob/bf0f8514d2f754b7ae9ce0fd8e928760ee540b56/runs/analog_iq_prior_analysis.json)。

本次只核查已提交文件，不修改训练仓库，不执行新训练，不更改接收机。 
