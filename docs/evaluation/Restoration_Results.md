# main 分支：320×180 实测数据恢复核查

> **2026-12-11 八档最新论文口径（替代下方历史七档）**：[八档核查报告](Wired8_Paper_Results.md)。原始−30 dB存在，旧manifest白名单遗漏，现恢复27000帧。0/10/20/30/40/50/60/70 dB共216000接收记录、19440模拟测试目标、21600完整测试帧；27共同场景×8=216组合全正。PRAF-S 31.369 dB，配对+1.679 [1.4683,1.9147] dB，Q25 79.05%；完整Hybrid SSIM .928496（Raw .588199、SFP .882000），Q25 81.144%，未压缩数字载荷减少90%。原共享权重固定，新增30 dB匹配SFP及专用模型训练；八档专用均值31.435 dB，共享较其低0.066 dB；FiLM及错配仍为原七档选定条件；不含wireless。下方原七档数字及图作为历史记录，不用于新八档总体结论。

> **2026-12-10 最终论文口径**：[最终证据报告](Final_Experiment_Results_20261210.md)。论文仅评价七档受控有线衰减、沿用原八条件训练权重。PRAF-S 31.3522 dB，相对匹配SFP +1.736020 [1.5225,1.9732] dB（联合27场景CI），Q25 77.81%；189/189场景×条件正收益，非189个独立视频。旧八条件结果仅作训练及历史记录。 以下旧报告保留历史，冲突时以最终证据报告为准。


> 历史完整八条件实验归档。历史七档评价口径（2026-12-10）：补充批次仅展示七档受控有线衰减（0、−10、−20、−40、−50、−60、−70 dB），189,000接收记录、17,010模拟测试帧。沿用原八条件混合训练的同一PRAF-S权重，不重训、不重新选权重；完整八条件数据、旧图和诊断保留为历史归档，不计入论文七档结果。七档等权均值：输入21.507、单帧先验29.616、专用31.432、FiLM共享31.359、PRAF-S 31.352 dB；PRAF-S相对匹配先验+1.736 dB（联合27场景重采样95% CI [1.5225,1.9732] dB；各档均值增益范围1.311–2.338 dB），比专用低0.080 dB，SSIM .921，Q25 77.8%。专用增益+1.815 dB。受控有线衰减不代表实际无线传播环境。 论文数据入口：[七档结果](Wired7_Paper_Results.md)。

> **当前更新见下文 2026-12-06 章节**；原报告为专用模型基线。

**核查基线：** [hybrid_compansation @ d9583def](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/README.md)，最新主结果日期 2026-12-02。此文服务于 [总体研究稿](../system/Research_Draft.md)，不修改训练仓库。第二组五档真实模拟数据及独立模型见 [feat/analog-v3 核查](Analog_Restoration_Results.md)。

## 1 数据、任务与当前系统的关系

第一组：main 分支 [hybrid_compansation 固定提交](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/README.md) 的 MetaIoT 数据集为 270 序列×100 帧×8 条件（0、−10、−20、−40、−50、−60、−70 dB、wireless，共 216,000 manifest 记录），序列级 216/27/27 划分。训练 crop=128、batch=16，最终测试全帧 320×180；L=10，每条件 2,430 个 模拟观测 测试帧。主模型各条件独立训练，七个 NAFNet 老师为 10k 步，wireless 为 20k；v3 最终 18k–22k 步。所有参考 数字参考 来自 clean GT，非实际数字无线接收结果。模型使用前后两个 数字参考 和 t±1、t±2 四个邻居，属于双向离线评估，需要等待未来帧。

两分支均为真实反向散射采集，源视频均为 REDS 270 场景，采用同一场景划分（216/27/27）；不属于两个完全独立的源视频集。main 为 320×180 顺序扫描、八个衰减条件；feat/analog-v3 为第3节的 320×240 蛇形扫描、五档像素速率数据。两组是不同接收批次和不同模型，均已完成理想 GT 数字参考 的离线恢复。参考周期、参考数量、训练预算与损伤类型不同，不能以绝对 PSNR 差推断哪个架构更优，也不能将衰减标签换算为 SNR 或像素率。

## 2 网络及机制

![图5：window v3 参考辅助恢复](../figures/reconstruction/fig12_window_v3.svg)

单帧 NAFNet (1.67 M) 先修复当前帧及邻居，数字参考 保留 GT；用修复目标与各参考估计 Farneback 光流并预对齐，v3 将当前接收帧与单帧先验联合编码、六个参考共享编码，在 1/4、1/2、1/1 尺度做残差对齐、基于相似度/分歧/方差/光度一致性与元数据的逐像素 softmax 门控及融合，预测相对接收帧的残差。来源：[结构代码](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/window_models_v3.py)、[预对齐缓存](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/build_warped_reference_cache.py)、[v3 方法](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/docs/WINDOW_V3_PREALIGNED_2026-11-28.md)。预对齐脚本默认 flow-scale=0.5，实际缓存配置以本地记录为准；每条件预对齐缓存约 8.7 GiB。不是仅一个网络的一次前向。

## 3 最终全帧结果（逐条件匹配 NAFNet）

| 条件 | 输入 PSNR | NAFNet | window v3 | ΔPSNR | 帧级配对 95% CI | 胜率 | SSIM | Tier B | Tier C |
|---|---:|---:|---:|---:|---|---:|---:|---:|---:|
| 0 dB | 23.007 | 31.895 | 33.399 | +1.504 | [1.477, 1.530] | 98.4% | 0.9601 | 89.8% | 98% |
| −10 dB | 23.043 | 31.829 | 33.270 | +1.441 | [1.415, 1.468] | 98.8% | 0.9569 | 87.1% | 97.1% |
| −20 dB | 23.301 | 31.868 | 33.390 | +1.522 | [1.495, 1.550] | 99.8% | 0.9588 | 88.1% | 97.4% |
| −40 dB | 23.235 | 31.532 | 33.021 | +1.489 | [1.462, 1.517] | 99.4% | 0.9527 | 79.6% | 97.4% |
| −50 dB | 22.984 | 29.845 | 31.793 | +1.948 | [1.912, 1.985] | 98.6% | 0.9381 | 40.3% | 95.3% |
| −60 dB | 20.056 | 27.213 | 29.635 | +2.422 | [2.372, 2.471] | 97.8% | 0.8975 | 4.1% | 56.6% |
| −70 dB | 14.923 | 23.132 | 25.514 | +2.382 | [2.303, 2.463] | 92.7% | 0.7896 | 0.3% | 6.3% |
| wireless | 20.042 | 28.413 | 30.466 | +2.053 | [2.006, 2.098] | 97.9% | 0.9167 | 12.6% | 80.5% |

![图6：最终恢复 PSNR 与相对 NAFNet 增益](../figures/reconstruction/fig13_window_v3_results.svg)

八条件等权平均配对增益 +1.845 dB，范围 +1.441～+2.422 dB。八份配对 JSON 与八份最终 test_best.json 的模型均值、帧数一致；配对脚本按 (sequence_id, frame) 连接，5,000 次逐帧重采样，CI 均为正、逐帧胜率 92.7–99.8%。帧间相关性未纳入该 CI，论文宜再按 27 个测试序列做 cluster bootstrap。Tier A/B/C 是仓库定义的逐帧联合 PSNR/SSIM 门槛（35/0.98、30/0.95、25/0.90），不是主观无损或通用应用验收标准。Tier A 最高仅 4.8%，重损伤下 Tier C 仅 56.6%/6.3%；不声称所有场景可用。

wireless：输入 20.042 → NAFNet 28.413 → v3 30.466 dB，SSIM 0.5290 → 0.8708 → 0.9167；相对单帧 +2.053 dB、+0.04585 SSIM，Tier C 从 15.8% 到 80.5%，Tier B 从 0 到 12.6%。该增益属于多参考、预对齐和融合的整体增量，不是仅数字 数字参考 的独立贡献。0 至 −40 dB 即使使用强单帧先验仍有 +1.44～+1.52 dB；重损伤增益总体更大但绝非严格单调。

## 4 机制、鲁棒性与修正后的历史对照

- wireless 早期诊断中，用噪声目标估流的对齐参考 PSNR 24.69 dB，改用修复目标为 26.54 dB；干净目标/干净邻居 oracle 为 30.80 dB（仅诊断）。固定旧 v2 权重，预对齐修复邻居使 28.920→29.560 dB、Tier C 30.3%→65.7%。这些支持预对齐设计，不是最终 v3 的独立模块因果消融。
- 全八条件最终模型使用序列错配增强；整组参考错配使 PSNR 下降 1.04–2.09 dB（wireless 30.470→28.719，Tier C 80.5%→19.8%）。该压力测试不是实际数字包错误率/丢包测量，仍有明显退化。
- wireless seed 2024 14k：30.594 dB/0.9207；主表 seed 1234 20k：30.466/0.9167；双模型集成 30.651/0.9204、Tier C 83.9%。保留预定主表，不把不同步数或集成替换为单模型主结果。−70 dB SSIM-heavy 微调无益（−0.12 dB），保留原 18k。
- 2026-11-25 已修正尾部未来 数字参考 泄漏（旧 manifest 错用 frame 99，可能把目标 GT 当参考）；修正后无真实未来 数字参考 时标记无效并回退最后真实 数字参考。早期裁剪结果不再作为主结果。−70 dB 的 Warp 10k 在修正 manifest 重训，L=5/10/20 相对 N0 分别 +1.675/+0.969/+0.203 dB（全帧，2160/2430/2565 模拟观测 帧）；子集不同，不能插值得到 L=17 增益，更不是 v3 的 参考周期 消融。

## 5 核查范围及后续衔接

详细 本页。本次核查依据提交的结果 JSON、配对 JSON、配置样例、源码和报告，没有原始训练图像、逐帧 dump、实际缓存及 checkpoint，不能重新执行推理、验证缓存覆盖或重算帧级 CI。尤其修复缓存脚本默认用 clean 初始化整个数组，未写入的非 数字参考 会保留 GT；需在本机确认每条件 27,000 帧完整覆盖、非 数字参考 均由老师推理写入并记录哈希，再作最终论文复现。未发现已提交汇总数字矛盾，不等于独立排除所有数据泄漏风险。

main 的 Window v3 是第一组数据主模型；第二组的 AnalogWindowV3 已在最新五档真实模拟数据上完成训练及测试，见独立专项报告。后续应验证 L=17、实际数字 数字参考、未来参考等待与真实联合系统指标，不能声称尚未开展五档恢复训练。


## 6. 逐条件结果溯源

| 条件 | 最终评测与配对统计 |
|---|---|
| 0 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/0dB.json) |
| −10 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg10.json) |
| −20 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg20.json) |
| −40 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg40.json) |
| −50 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg50.json) |
| −60 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg60.json) |
| −70 dB | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/neg70.json) |
| wireless | [配对 JSON](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/paired_v3_final_vs_teacher/wireless.json) |

- [最终指标审计报告](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/audit_report.txt)；[验收统计](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/acceptance_v3_final.json)；[配对脚本](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/paired_from_samples.py)。
- [最终训练/测试总结](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/docs/NETWORK_AND_RESULTS_SUMMARY.md)；[v3 机理与负结果](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/docs/WINDOW_V3_PREALIGNED_2026-11-28.md)。
- [修正 manifest](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/docs/PROTOCOL_FIX_2026-11-25.md)；[参考周期 正式重训](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/docs/GOP_RETRAIN_2026-11-27.md)。
- [wireless 最终测试](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/window_v3_nafnet_wireless_ssim_20k/test_best.json)；[NAFNet 基线](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/nafnet_wireless_v2_20k/test_best.json)；[错配压力测试](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/diagnostics/v3_robustness_final_wireless_20k.json)。
- [第二种子](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/window_v3_nafnet_wireless_seed2024_ssim_v1/test_best.json)；[集成](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/runs/window_v3_nafnet_wireless_ensemble/test_best.json)。
- [缓存生成](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/build_restored_cache.py)；[预对齐](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/build_warped_reference_cache.py)；[结果审计脚本](https://github.com/RBzhang/hybrid_compansation/blob/d9583defe74efa640375aec5bd0f450b14769793/audit_final_results.py)。

## 7. 复现与研究边界

建议本地保留数据/manifest/缓存/checkpoint 指纹、逐帧预测指标和序列级配对 CI；保证 teacher 不接触测试标签（允许的 GT 数字参考 除外），检查每个缓存有效标记。五档真实数据恢复已在 feat/analog-v3 完成；L=17 及真实数字 数字参考 验证仍需独立证据。所有引用固定到训练仓库提交；本次未运行训练或推理。


## 2026-12-05 更新：单融合模型覆盖八条件

固定提交 [3cdee39](https://github.com/RBzhang/hybrid_compansation/blob/3cdee39b218b256d5c922dbc56e3ca9454542d5b/docs/PROJECT_SUMMARY.md)，较前次增加11个提交。原八套专用模型及其配对 CI 保留为基线。共享模型使用同一数据与 L=10、每条件2430模拟观测帧、理想 数字参考。一个融合 checkpoint 替代八个，但仍使用条件匹配的单帧先验、预对齐缓存（上游约8.7 GiB/条件），不是完整接收端仅一个模型或已经验证跨未知条件泛化。

| 条件 | 专用 V3 | 共享22k | 共享24k | 共享26k | 共享27.5k | SSIM（27.5k） | Tier C | Δ vs 专用 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 33.399 | 33.393 | 33.393 | 33.479 | 33.442 | 0.9599 | 98.0% | 0.043 |
| -10 | 33.270 | 33.232 | 33.252 | 33.336 | 33.331 | 0.9572 | 97.0% | 0.061 |
| -20 | 33.390 | 33.153 | 33.275 | 33.249 | 33.179 | 0.9565 | 97.2% | -0.211 |
| -40 | 33.021 | 32.816 | 32.982 | 32.933 | 32.896 | 0.9534 | 97.3% | -0.125 |
| -50 | 31.793 | 31.461 | 31.573 | 31.580 | 31.661 | 0.9374 | 94.9% | -0.132 |
| -60 | 29.635 | 29.317 | 29.412 | 29.426 | 29.528 | 0.8951 | 53.3% | -0.107 |
| -70 | 25.514 | 25.194 | 25.346 | 25.344 | 25.471 | 0.7863 | 6.9% | -0.043 |
| wireless | 30.466 | 30.542 | 30.556 | 30.589 | 30.671 | 0.9218 | 84.8% | 0.205 |

27.5k 平均PSNR 31.273 dB，相对专用模型平均有符号差 -0.038 dB，平均绝对差 0.116 dB；相对旧匹配NAFNet均值差约 +1.81 dB（非新逐帧配对）。wireless 30.671/.9218、Tier C 84.8%，专用30.466/.9167、80.5%；−60 Tier C 53.3%仍低于专用56.6%，−70仅6.9%。

训练：22k混合数据按条件分组 batch；从22k加零初始化的 target FiLM，使用8个冻结专用V3教师的输出蒸馏（0.5×Charbonnier），26k lr2e-5；27.5k从26k仅用−50/−60/−70续训1.5k（lr1e-5），重损伤验证选择，推理不需要八个蒸馏教师，但仍依赖相应先验。24k/26k差距说明继续训练配方有效，缺少同预算无蒸馏/无FiLM对照，不能证明增益唯一来自蒸馏或排除预算影响。A1三条件修改 condition id、SNR元数据的PSNR下降不超过0.034 dB（缓存与观测不变），不能据此宣称实际部署完全不需要条件或质量估计；无FiLM版本尚未验证。

七条件种子复跑（−70除外）上游报告平均绝对差0.075 dB、最大0.128 dB（wireless）；wireless第二seed使用14k，与20k比较并非严格同预算。专用模型单数字参考平移4px在0/−50/wireless下降约0.29/0.20/0.42 dB。三条件 temporal JSON 中 flicker 4.56/5.72/6.80（2160相邻非数字参考对/条件），不是共享模型结果；需与原始/单帧基线对照才可声称时序改善。脚本实际 warp flow 与注释需核对，JSON说明各序列自身估流；不要把 warp error ratio 当作公共同一flow指标。LPIPS未测。

证据：[训练总结](https://github.com/RBzhang/hybrid_compansation/blob/3cdee39b218b256d5c922dbc56e3ca9454542d5b/docs/WINDOW_V3_PREALIGNED_2026-11-28.md)、[27.5k配置](https://github.com/RBzhang/hybrid_compansation/blob/3cdee39b218b256d5c922dbc56e3ca9454542d5b/runs/window_v3_mixed_heavy_boost_275k/config.json)、[逐条件 JSON 目录](https://github.com/RBzhang/hybrid_compansation/tree/3cdee39b218b256d5c922dbc56e3ca9454542d5b/runs/window_v3_mixed_heavy_boost_275k)、[A1及时序](https://github.com/RBzhang/hybrid_compansation/tree/3cdee39b218b256d5c922dbc56e3ca9454542d5b/runs/diagnostics)、[蒸馏代码](https://github.com/RBzhang/hybrid_compansation/blob/3cdee39b218b256d5c922dbc56e3ca9454542d5b/train_window.py)、[FiLM代码](https://github.com/RBzhang/hybrid_compansation/blob/3cdee39b218b256d5c922dbc56e3ca9454542d5b/window_models_v3.py)、[CSV](data/window_v3_shared_latest_metrics.csv)。未重新推理或训练，无新模型场景级CI。


## 2026-12-06 最新：无 FiLM 最终权重

固定证据：[实验报告](https://github.com/RBzhang/hybrid_compansation/blob/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd/docs/PROJECT_SUMMARY.md)，[最终配置](https://github.com/RBzhang/hybrid_compansation/blob/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd/runs/window_v3_mixed_distill_nofilm_heavy_275k/config.json)，[配对目录](https://github.com/RBzhang/hybrid_compansation/tree/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd/runs/paired_final_single_vs_nafnet)，[CSV](data/window_v3_nofilm_20261206.csv)。

| 条件 | 专用 PSNR | FiLM PSNR | 无 FiLM PSNR | 配对 Δ | 95% CI | SSIM | Tier C |
|---|---:|---:|---:|---:|---|---:|---:|
| 0 | 33.399 | 33.442 | 33.425 | +1.530 | [1.501, 1.559] | 0.9598 | 98.0% |
| -10 | 33.270 | 33.331 | 33.322 | +1.494 | [1.463, 1.525] | 0.9571 | 97.0% |
| -20 | 33.390 | 33.179 | 33.179 | +1.311 | [1.283, 1.340] | 0.9565 | 97.2% |
| -40 | 33.021 | 32.896 | 32.892 | +1.360 | [1.330, 1.391] | 0.9534 | 97.3% |
| -50 | 31.793 | 31.661 | 31.653 | +1.808 | [1.772, 1.844] | 0.9374 | 94.9% |
| -60 | 29.635 | 29.528 | 29.525 | +2.312 | [2.263, 2.359] | 0.8951 | 53.3% |
| -70 | 25.514 | 25.471 | 25.470 | +2.338 | [2.262, 2.418] | 0.7862 | 6.9% |
| wireless | 30.466 | 30.671 | 30.665 | +2.252 | [2.206, 2.298] | 0.9217 | 84.7% |

平均31.266 dB，较FiLM低.006 dB，较专用低.045 dB（不是整体略优）；匹配先验配对+1.800 dB、胜率92.0–98.7%，帧级CI全部为正。两个蒸馏阶段 `distill_weight=.5`，`distill_teachers=null` 时源码使用 `distill_spec.DISTILL_TEACHERS` 默认映射，并非无教师。无FiLM仍有 `meta_gate(meta)`，不能宣称整个模型无元数据；先验仍按条件匹配。

最终权重压力测试：单数字参考平移损失.09–.24 dB，整组错配1.05–1.89 dB（诊断clean与正式JSON略异）；−60 Tier C 53.3→10.0%、wireless 84.7→30.6%。−60 FB不一致比例四分位失败率24.0/40.9/54.9/66.9%，相关.346，0 dB对照.024；非因果。SSIM .6 微调未改善−60。在线Farneback三条件聚合指标相同；上游报告缓存8.7→1.4 GiB/条件、额外70–120ms/帧，总141–195ms/帧，缺逐像素比对、计时日志/完整设备配置，不能独立证明位一致或实时系统。仍有未来参考和先验。真实示例及分位数说明：[上游图集](https://github.com/RBzhang/hybrid_compansation/blob/b56d58cdbb9270e6ecdcd0b5b2b02b31a7cce3fd/docs/figures/final/README.md)。未独立运行实验。
