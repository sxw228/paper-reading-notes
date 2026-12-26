# A Review of Recent Best Practices in the Development of Real-Time Power System Simulators from a Simulator Manufacturer’s Perspective

**作者**：Kati Sidwall, Paul Forsyth
**出处**：Energies, 15, 1111 (Review)
**年份**：2022
**DOI**：10.3390/en15031111
**Zotero key**：NQV723Z7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
逆变器型电源（IBR）高比例并网、交通电气化与变电站数字化使均方根（RMS）相量模型难以捕捉次周期暂态与底层控制，行业亟需高效电磁暂态（EMT）分析与硬件在环（HIL）测试 [pdf:p1–p2 Sec.1]。本文从 RTDS Technologies Inc. 厂商视角，综述 RTDS® Simulator 在电力电子建模、IEC 61850 Ed. 2.0/2.1 接口及 RSCAD FX 图形界面的近期最佳实践 [pdf:p1 Abstract] [pdf:p3 Sec.1]。

### 方法机制
1. **中央多核集成与电力电子建模**：采用定制 IBM POWER8® 无 OS 裸机多核运行，全部电力电子模型均直接驻留中央处理器而非外挂 FPGA 链路 [pdf:p3 2.1.1]。建模经四阶段演进：① 1999 LCC 在常规步长配 10 ns 采样 6 位脉冲延迟校正 [pdf:p4 2.1.2]；② 2005 小步长 VSC 提供恒电导 L/C ADC（免逐拍重分解，但高开关频下人工损耗大、振荡且带宽受限）及行波解耦开关电阻模型（受人工寄生 L/C 与内存开关数约束）[pdf:p4–p5 2.1.3]；③ 2017 基于 POWER8 多速率核间整数倍步长交互推出无解耦预测开关固定拓扑电阻模型，库内并保留平均值模型（AVM）[pdf:p5–p6 2.1.4]；④ 2021 推出非解耦描述符状态空间（DSS）通用变流器模型（UCM，支持两电平、NPC/T 型三电平、Boost、Buck、飞跨电容 6 类固定拓扑），解锁态用无延迟双侧受控源保稳定与功率平衡、闭锁态用预测开关；其“Improved Firing”高分辨率捕获脉冲并算步长内导通占比以支持单步多次通断，消除了 Lian 时间平均法 1 步长延迟隐患且无需缩步长 [pdf:p6–p7 2.1.6]。
2. **IEC 61850 接口与配置**：在双 FPGA 的 GTNETx2 外引入专用 FPGA 支持 IEC 61850-9-2-LE 与 IEC 61869-9 采样率（含 96/250 kHz）、12 项 SV 字段篡改（VLAN 优先级/ID、AppID、包长、Reserved 1/2、ASDU 数、配置版本、样本计数、目的/源 MAC、流标识）及 5 种流扰动（Stop/resume、Duplicate、Swap、Delay、Jitter）[pdf:p9–p11 2.2.1]。同步卡支持 3 种 PTP 配置档 [pdf:p11 2.2.2]。面向 Ed. 2.1 的 GSEv7（经 GTNETx2）支持 IEC 61850-7-4 全输出 LN 类、Simulation Flag 逻辑隔离与订阅监视；独立工具 ICT 实现单窗口多组件配置、信号绑定、CID/SCL 读写、纠错与旧版自动升级 [pdf:p11–p13 2.2.3]。
3. **RSCAD FX GUI**：优化大算例速度与编译耗时，提供可拆分/双画布拖放布局、自定义进制/字母枚举器自动命名与展平及快捷键 Wire Mode 母线绘制 [pdf:p13–p14 2.3]。

### 精确边界条件
- **已验证范围**：Table 1 实测对比 NPC 变流器功率损耗 [pdf:p5 Table 1]；Fig. 1–2 展示两电平 UCM STATCOM 阶跃波形 [pdf:p8 Fig.1–2]；IEC 61850 与 GUI 为特性综述 [pdf:p9–p14 2.2]。
- **显式前置条件**：① 限定 RTDS 单一品牌，他厂不在范围 [pdf:p3 Sec.1] [pdf:p15 Sec.3]；② 预测开关与 UCM 限固定拓扑 [pdf:p5–p6 2.1.4]；③ UCM 常规脉冲与 150 kHz 需子网步长 <10 µs [pdf:p6 2.1.6]；④ 多速率步长须成整数倍且受单核节点上限约束 [pdf:p5 2.1.4]；⑤ 250 kHz SV 禁 Duplicate/Jitter [pdf:p10–p11 2.2.1]。
- **本文未涵盖或未报告**：① 未给 DSS UCM、预测开关及 Improved Firing 方程、内部采样分辨率、单核变流器上限或核负载 [pdf:p5–p7 2.1.6]；② Table 1 未报 NPC 步长、功率等级与开关阻值 [pdf:p5 Table 1]；③ Fig. 1–2 未报 STATCOM 容量、开关频率、滤波器参数及 THD/RMSE 误差 [pdf:p7–p8 2.1.6]；④ 未报 SV/GSEv7 实测时延、实物 IED 测试波形及编译耗时对应算例规模 [pdf:p9–p14 2.2]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与定义口径
全文属工程综述，**无编号数学公式或方程推导** [pdf:p1–p17 全文]。仅给三项定量口径：① Dommel 硬实时要求单步计算耗时 $\le \Delta t$ [pdf:p2 Sec.1]；② Table 1 脚注定义损耗为直流入与交流出功率差（%）[pdf:p5 Table 1]；③ Improved Firing 按步长内导通占比配无延迟 DSS 实现等效离线插值，推导引手册 Ref. 16 [pdf:p6–p7 2.1.6]。

### 实验与硬件配置
NovaCor 机箱（IBM POWER8®）经光纤接 GTSYNC（接 GPS 1 PPS/IRIG-B/IEEE 1588）与 GTNETx2（Port A/B 经交换机接外部 IED 与上位机），高速 SV 由 GTFPGA-SV-V3 承担 [pdf:p9 2.2.1] [pdf:p11 Fig.4] [pdf:p17 Ref.25]。两电平 UCM STATCOM 施加交流参考 1.0→1.1 pu 阶跃，约 0.033–0.052 s 窗内绘 6 通道（±30 kV 电网电压、滤波前后电压/电流与稳态 1.2 kV 直流电压）：5 µs 对比 Improved Firing 与常规脉冲，50 µs 下前者保留滤波前开关纹波而调制波平滑无纹波 [pdf:p7–p8 Fig.1–2]。

### 核心量化表

**表 1：NPC 变流器功率损耗对比（原文 Table 1）** [pdf:p5 Table 1]

| PWM 频率 (Hz) | 预测开关电阻模型（Substep） | L/C ADC 模型（直流入—交流出差） |
| --- | --- | --- |
| 1260 | 0.18% | 3.0% |
| 3060 | 0.22% | 6.5% |

**表 2：RTDS Simulator 核心量化指标汇总** [pdf:p2 Sec.1] [pdf:p4–p7 2.1] [pdf:p9–p14 2.2]

| 能力项 | 原文披露量化指标 |
| --- | --- |
| 常规 HIL / LCC | 步长 30–60 µs（电力电子常需 1–3 µs）；LCC 6 位脉冲 10 ns 采样 [pdf:p2 Sec.1] [pdf:p4 2.1.2] |
| 早期 VSC（2005） | 步长 1.4–3.75 µs；L/C 3–5 kHz 损耗过大 [pdf:p4 2.1.3] |
| 预测开关（2017） | 步长 ≤10 µs；30–50 kHz 无人工损耗；多速率例 30 µs + 3 µs [pdf:p5 2.1.4] |
| 平均值模型 AVM | 步长 1–50 µs；无 PWM 脉冲级测试与开关谐波 [pdf:p5–p6 2.1.5] |
| 通用变流器 UCM | 调制波 1–50 µs；常规脉冲 <10 µs（30–50 kHz）；Improved Firing：<10 µs 至 150 kHz，30–50 µs 达 2–3 kHz [pdf:p6–p7 2.1.6] |
| IEC 61850 SV | 步长 1–50 µs；含 96/250 kHz；12 字段篡改 + 5 流操纵（Jitter 分辨率 10 ns）[pdf:p9–p11 2.2.1] |
| PTP 同步配置档 | IEC/IEEE 61850-9-3、IEEE C37.238-2011、IEEE C37.238-2017 [pdf:p11 2.2.2] |
| GSEv7（Ed. 2.1） | 全 61850-7-4 输出 LN；LD/LN 无硬限；数据集 32（旧 5）；发 ≤16/收 ≤32 流；512 数据项；MMS RCB 16（旧 1）[pdf:p11–p12 2.2.3] |
| RSCAD FX GUI | 典型编译 5–10 s；十/十六进制与大小写枚举自动命名及展平 [pdf:p13–p14 2.3] |

- **原稿口径微差注记**：① 正文泛称 POWER8/同步卡/专用 FPGA，Fig. 4 标 `NovaCor Chassis`/`GTSYNC card`，Ref. 25–26 标 `GTFPGA-SV-V3` [pdf:p3 2.1.1] [pdf:p11 Fig.4] [pdf:p17 Ref.25]；② 常规步长 p2/p4 记 30–60 µs，p6–p7 记 30–50 µs [pdf:p2 Sec.1] [pdf:p6 2.1.6]；③ Fig. 1–2 曲线前缀 `WT1`–`WT4`，正文称 STATCOM [pdf:p8 Fig.1–2]；④ p7 印 `Defour`/`converted models`，p16 Ref. 19 会议日 2021-11-24 而访问日印 2021-01-20 [pdf:p7 2.1.6] [pdf:p16 Ref.19]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节 / 资产 | 核心内容 | 直看场景 |
| --- | --- | --- | --- |
| [pdf:p1 首页] | 题录、Abstract、Sec.1 | 原题、RTDS 归属、DOI、摘要 | 核题录立场 |
| [pdf:p2 导论] | Sec.1 续 | RMS vs. EMT、Dommel 与步长 | 查步长口径 |
| [pdf:p3 架构] | Sec.1、2.1.1 | 单品牌声明；POWER8 vs. FPGA | 查硬件立场 |
| [pdf:p4 演进] | 2.1.1–2.1.3 | LCC 10 ns；VSC L/C 与解耦缺陷 | 查早期瓶颈 |
| [pdf:p5 表1] | 2.1.3–2.1.5、**Table 1** | 多速率预测开关、**Table 1** 损耗 | 核表 1 脚注 |
| [pdf:p6 模型] | 2.1.5–2.1.6 | AVM；DSS UCM 6 拓扑与三输入 | 核 UCM 规格 |
| [pdf:p7 对比] | 2.1.6 续 | UCM 与 Dufour/Lian 对比及优势 | 核无延迟论 |
| [pdf:p8 图1–2] | **Figure 1**、**Figure 2** | STATCOM 6 通道阶跃（5/50 µs） | 比对纹波 |
| [pdf:p9 SV] | 2.2、2.2.1 | IEC 61850、FPGA、96/250 kHz | 查 SV 硬件 |
| [pdf:p10 图3] | 2.2.1、**Figure 3** | SV 篡改字段、5 流操纵与 **Fig. 3** | 看五种扰动 |
| [pdf:p11 图4] | 2.2.1–2.2.3、**Figure 4** | 250 kHz 例外、PTP、**Fig. 4** 接线 | 核物理接线 |
| [pdf:p12 GSE] | 2.2.3–2.2.4 | GSEv7 容量、Simulation Flag、ICT | 查 GSE 指标 |
| [pdf:p13 GUI] | 2.2.4、2.3–2.3.3 | ICT 兼容；RSCAD FX 编译与布局 | 查编译耗时 |
| [pdf:p14 命名] | 2.3.3–2.3.4 | 枚举自动命名/展平、Wire Mode | 查命名工具 |
| [pdf:p15 结论] | Sec.3–4、Suppl. | 讨论、结论、知识库与他厂清单 | 核补充清单 |
| [pdf:p16 文献] | COI、Ref.1–22 | 利益冲突及电力电子/RTDS 文献 | 追 UCM 源 |
| [pdf:p17 文献] | Ref.23–32 | IEC 61850、GTFPGA、RSCAD FX | 追 SV 论文 |
