# Xiph 跨视频来源恢复：八折实验核查（2026-12-08）

固定上游提交：[57b733d](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/docs/ANALOG_ADAPTATION.md) §7.4。接收分析仓库及八条件恢复 main 未更新；REDS 五档主模型与退化感知结果不变。

## 数据与评价协议

2026-12-08：新增 Xiph CIF/SIF 独立采集数据，32 条序列、17,294 源帧，五档共 86,470 个模拟接收帧记录。八折按序列标识划分（每折 26/2/4 条训练/验证/测试），各折独立训练 NAFNet 与 BurstK6 base32 并重建缓存。L=10 输入/先验/融合平均 PSNR 为 23.21/25.65/29.84 dB，融合较先验提升约 4.19 dB，八折均为正；L=5 融合 30.36 dB、SSIM 0.904，较自身输入提升约 7.15 dB。L=10 训练权重在 L=5 下为 30.35 dB。不同参考间隔的测试帧集合不同，不能把跨间隔均值差称为同帧配对增益。仍是理想数字参考、离线双向恢复；同源视频版本未按内容族隔离，非零样本泛化。

- 五档 100/200/300/400/500 kSPS，320×240 灰度；与 REDS 使用相同模拟接收机及协议，另行采集不同来源的视频。
- 每折单帧 NAFNet base32，12k steps、batch16、crop128、seed1234；随后重建本折恢复/对齐缓存。BurstK6 base32，六邻居（±1/2/3），12k 初训、续训至16k SSIM 阶段，batch8、crop128；配置 EMA 关闭，评估 best.pt。
- 每条序列按其标识恰好被留出一次是上游划分脚本的设计与断言；未获取实际 xiph_folds.json，fold0 的逐帧导出缺失，其余28条序列名称已归档。Mobile、Stefan 的不同版本跨折，尚需按内容族分组重新验证。
- L=10 每档测试15561帧，L=5 每档13833帧（五档分别77805、69165帧条件记录）；不计数字参考帧。五速率及八折等权平均，非全帧加权；折间样本标准差不是置信区间。

## 当前正式统计口径

| 配置 | PSNR（dB，均值 ± 折间 SD） | SSIM |
|---|---:|---:|
| 输入，L=10 | 23.21 ± 2.25 | — |
| NAFNet，L=10 | 25.65 ± 2.39 | — |
| BurstK6，L=10 | 29.84 ± 2.70 | 0.890 ± 0.024 |
| L=10训练，L=5测试 | 30.35 ± 2.63 | — |
| BurstK6，L=5 | 30.36 ± 2.46 | 0.904 ± 0.020 |

| kSPS | 输入 L10 | 先验 L10 | 融合 L10 | 输入 L5 | 融合 L5 | L5 SSIM | L5 Tier C |
|---:|---:|---:|---:|---:|---:|---:|---:|
|100|25.06|27.84|32.34|25.06|32.86|0.939|93.5%|
|200|23.81|26.37|30.99|23.81|31.58|0.926|88.5%|
|300|23.01|25.42|29.97|23.00|30.56|0.913|81.5%|
|400|22.42|24.75|28.84|22.42|29.37|0.894|62.5%|
|500|21.76|23.87|27.07|21.76|27.42|0.848|30.2%|

## 核查与结论边界

L=10 的先验增益2.436455 ± 0.287448 dB，融合增益4.194587 ± 0.492882 dB（直接保留两位小数为4.19 dB，上游正文写4.20）；各折样本数与输入均值相符，未独立逐帧核验身份。L=5 输入至融合的均值差约7.15 dB。上游 L=5 相对 L=10 先验 +4.71 ± 0.32 dB 是不同帧集合的描述性均值差，不能称为严格配对增益。L=5/10 互比亦是不同样本；L=10训练模型与L=5专训模型同在L=5下的均值差约0.0075 dB，未做等效性检验。

逐序列诊断（fold0 缺导出，仅28条）中，L=10融合相对先验的序列均值差平均3.87 dB，28/28为正。L=5 与 L=10 先验的序列均值差4.44 dB、28/28为正，仅描述性，不是逐帧配对。高运动 football、bus 的 L=10 增益分别约0.64/0.73 dB，news约6.74 dB。运动错配是可能解释，尚无独立因果消融。Tier C 为既有工程阈值，不等同于主观视觉质量。

旧18/7/7划分（7条测试序列）报告 L=5融合32.26 dB、相对先验均值差6.00 dB，仅为历史探索。训练划分与样本口径不同，不能将差值变化归因于单一因素。其参考槽替换不等于清除所有数字参考派生输入；Oracle 不是真实通信结果。本次不纳入其消融主表。

## 证据与复现

- [数据集分析](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/runs/xiph_analysis/summary.json)
- [八折汇总](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/runs/xiph_cv_summary.json) / [逐序列诊断](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/runs/xiph_cv_paired.json)
- [划分](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/make_xiph_folds.py) / [逐折训练](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/run_xiph_fold.ps1) / [汇总](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/summarize_xiph_cv.py) / [逐序列统计](https://github.com/RBzhang/hybrid_compansation/blob/57b733dace645293891dd180d29f25750e93f3d6/analyze_xiph_cv.py)
- 主仓库归档：[逐速率 CSV](data/xiph_cv_rates_20261208.csv)、[逐折 CSV](data/xiph_cv_folds_20261208.csv)、[原始汇总 JSON](data/xiph_cv_summary_20261208.json)、[原始逐序列 JSON](data/xiph_cv_paired_20261208.json)。
- 逐档指标由24份固定提交下的原始评估 JSON（8折×先验/L10融合/L5融合）重新聚合；另一个训练间隔交叉评估采用上游汇总 JSON，未重新运行推理。真实数字参考无线闭环、同源内容族隔离、L5匹配先验、完整逐帧导出及独立种子待补。无需改变固定周期系统设计。
