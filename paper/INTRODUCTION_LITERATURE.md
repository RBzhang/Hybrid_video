# 引言文献调研与叙事依据

本轮针对引言开展专题检索，覆盖反向散射视觉系统、模拟感知、混合通信及异构参考恢复。下列链接供作者复查设计细节，并非穷尽式综述或新颖性查新。用户附件 BBC (NSDI 2026) 仅用于参考叙事结构，不作为本研究技术结论的依据。

| 文献 | 已核对的设计 | 与本文的区别 |
|---|---|---|
| [WISPCam, RFID 2015](https://doi.org/10.1109/RFID.2015.7113088) | RFID 供能摄像与数字图像传输 | 早期低功耗无线视觉基础 |
| [BackCam, IPSN 2019](https://www.cjosephson.net/pubs/pubIPSN/) | WiFi backscatter、摄像头数据流水线、压缩与功率管理 | 重点为数字传输与视觉感知 |
| [Hermit Crab, GLOBECOM 2020](https://doi.org/10.1109/GLOBECOM42002.2020.9322447) | 导频相位差分解码、单符号编码提高环境 WiFi 吞吐 | 不等于模拟像素传输 |
| [VideoBack, ACM TIOT](https://doi.org/10.1145/3758325) | JPEG、非受控环境 WiFi 分组、相位跟踪与纠错 | 保持数字编码路线；在线发布日期 2025 年 11 月 |
| [Mighty, TMC 2025, Sec. V & Fig. 9](https://zjugxz.github.io/WiNet-Lab/research/mighty-drone-backscatter/paper.pdf) | 兴趣帧选择、低分辨率数字传输、链路感知超分及插帧 | 最直接的对照之一；未发送帧的内容由插帧推断，而本文非关键帧保留真实模拟观测 |
| [Towards Battery-Free HD Video Streaming, NSDI 2018](https://www.usenix.org/conference/nsdi18/presentation/naderiparizi) | 直接模拟像素、PWM、前端处理卸载；ASIC 仿真与 COTS 原型分别报告 | 本文不声称去除 ADC 或无电池 |
| [Leggiero, ToN 2025](https://doi.org/10.1109/TON.2025.3582020) | 变容二极管连续相位调制、WiFi CSI | 连续调相有先例；本文关注移频/调相兼容及视频恢复 |
| [FS-Backscatter, SIGCOMM 2016](https://doi.org/10.1145/2934872.2934901) | 频域分离激励与回波 | 不声称移频创新 |
| [Hybrid analog-digital backscatter, WiSNet 2013](https://doi.org/10.1109/WiSNet.2013.6488614) | 数字寻址/控制、模拟音频感知 | 混合反向散射有先例；本文按视频帧功能分工 |
| [SoftCast, Allerton 2010](https://dspace.mit.edu/entities/publication/240be309-0eb0-4dd0-a55e-6ab892778a8f) / [HDA, TCSVT 2018](https://www.microsoft.com/en-us/research/publication/practical-hybrid-digital-analog-scheme-wireless-video-transmission/) | 连续表示与数字/模拟源编码，资源优化 | 不声称首次混合视频通信 |
| [NeuriCam, MobiCom 2023](https://doi.org/10.1145/3570361.3592523) | 低分辨率灰度帧、稀疏高分辨率彩色帧、接收端参考恢复 | 必须正面引用；区别在于无线模拟观测及硬件链路退化，而非仅使用关键帧 |
| [KH-CVS, Optics Express 2022](https://doi.org/10.1364/OE.471754) | 未编码短曝光关键帧与长曝光编码帧、光流/融合 | 光学编码退化，不同于 RF 链路；关键帧辅助本身非首创 |

## 证据口径

前半部分的研究缺口是上述路线之间的比较与本文的研究问题，不是宣称整个领域都未做过某项技术。Mighty 的 Fig. 9 明确显示兴趣帧降采样、超分与插帧；NeuriCam 说明稀疏高质量参考并非新概念。后续应补充与这些方案匹配条件的实验基线，并继续检索相邻专利（如 US11212479B2 的多种帧表示/调制方案）。引言末尾选取射频相位保持与 GOP5/GOP20 配对增益，数字支路仍用理想关键帧条件限定。未开展新实验。
