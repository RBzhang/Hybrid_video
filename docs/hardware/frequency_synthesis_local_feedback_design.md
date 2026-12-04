# 单节点 RF 移频与接收中频计划

**日期：2026-12-04。** 当前仅研究单节点，取消原有节点编号、24 kHz 节点间隔及并发复用需求。此前 10 MHz 入射 CW 的 XOR 倍频、Clapp VCO、注入锁定与本地计数反馈是历史候选，未作为现有 400 MHz 系统已实现的电路；完整原文见 [历史设计附件](https://github.com/RBzhang/Hybrid_video/blob/384e9b13638520a55d94c8b872e6e9be3e32030a/docs/frequency_synthesis_local_feedback_design.md)。对应旧图仍可从该历史版本获取。

## 当前频率参数

| 参数 | 记录 / 定义 |
|---|---|
| 硬件开关移频 | 历史对照 1、5、20 MHz；环形器 20 MHz 时相位跨度基本恢复 |
| USRP TX/RX 中心 | 模拟 v2 GRC 400/405 MHz，TX CW 支路正向数字旋转 |
| 目标接收 IF | 每档实际 IQ 测得约 50/100/150/200/250 kHz；RX 负向旋转 |
| 像素发送率 | 100/200/300/400/500 kSPS |
| 原始 IQ | 5 MSPS，不是像素发送率 |
| 在线相位处理 | 固定 35 kHz 低通（20 kHz 过渡），抽取和重采样到 5×像素率 |

用 f_TX,c、f_RX,c、f_TX,IF、f_shift 表示两中心频率、发射数字频移及硬件周期性开关频率，理想第 m 侧带的接收数字偏移为

`f_IF,rx = f_TX,c + f_TX,IF + m f_shift − f_RX,c`。

实际另有频偏、时钟误差等。该关系用于核对频率计划，不能用历史 20 MHz 测试或接收 IF 唯一反推所有捕获的移频时钟。最新 200 kSPS 两类 IQ 均约 100 kHz，历史 20 kHz 仅适用于旧捕获。接收机当前默认值与历史实验设置不等价。

## 实现与验收边界

RF 结构采用 [环形器优化](Backscatter_Hardware.md)，保持当前单节点方案。具体频移时钟来源、器件型号、实际每批频率、上/下侧带、谐波、插损及功耗应以实物与记录为准。本地数字时钟计数只能验证时钟存在，不代表天线实际发射侧带；需要 RF/SDR 测量才能确认。现阶段不强制实现新的本地频率闭环、不引入旧倍频方案、不重新制板。

[返回总体设计](../system/Research_Draft.md) · [实际接收机与 IF](https://github.com/RBzhang/hybrid_receive/blob/03732398b6572008e4c1e0dc5b243fcd4def0e54/RECEIVER_IMPLEMENTATION.md)
