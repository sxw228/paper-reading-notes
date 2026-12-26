# Real-Time Simulation Technologies for Power Systems Design, Testing, and Analysis

**作者**：IEEE PES Task Force on Real-Time Simulation of Power and Energy Systems（M. O. Faruque, T. Strasser, G. Lauss, V. Jalili-Marandi, P. Forsyth, C. Dufour, V. Dinavahi, A. Monti, P. Kotsampopoulos, J. A. Martinez, K. Strunz, M. Saeedifard, X. Wang, D. Shearer, M. Paolone, R. Brandl, M. Matar, A. Davoudi, and R. Iravani；通信作者：T. Strasser）
**出处**：IEEE Power and Energy Technology Systems Journal, Vol. 2, No. 2, pp. 63–73
**年份**：2015
**DOI**：10.1109/jpets.2015.2427370
**Zotero key**：Z36387C2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本 IEEE PES 特别工作组综述面向电力系统及装备设计、分析与测试，梳理数字实时仿真（DRTS）概念、硬件、OS、通信、I/O、建模求解机制及主流工业与学术平台特征；工程应用另文阐述 [pdf:p1 Abstract] [pdf:p8 Sec. VI]。

### 方法机制
- **DRTS 分类**：分全数字实时仿真（MIL、SIL、PIL，无外部 I/O）与硬件在环（HIL）两类 [pdf:p2 Sec. II]。HIL 接入被测实物（HuT），分无功率交换的 CHIL（含快速控制原型，经 A/D、D/A 交换控制与反馈信号）与含功率吞吐的 PHIL（经 D/A、功放、传感器、A/D 闭环并接功率源或负载）；继电保护 HIL 配放大器仅采样不换功 [pdf:p2 Fig. 2]。
- **演进与共性**：由 DSP、RISC、CISC（1991 RTDS、DTNA）演进至通用多核集群（ARENE、NETOMAC、OPAL-RT、dSPACE、HYPERSIM）及 FPGA、GPU 辅助平台 [pdf:p2–p3 Sec. III]。多数 DRTS 共含并行多核目标机、离线建模编译监控宿主机、I/O 终端及分离的机间与宿靶通信网 [pdf:p3 Sec. V.A]。
- **算力权衡与解耦**：固定算力下节点数与每秒步数反比；快慢动态采用多速率联合仿真，跨机架并行借行波延时大于单步长的输电线解耦，并用共享内存或高速总线降延迟 [pdf:p3 Fig. 3] [pdf:p5 Sec. V.B]。
- **三类详述架构**：Type-A（RTDS）以定制 RISC 机架、RSCAD 与 Dommel EMTP 实时导纳分解衔接多步长及 FPGA 子网，支持 PSS/E 导入与混合仿真；Type-B（eMEGAsim）以商用多核 CPU、FPGA、核心屏蔽 OS 及 MATLAB/Simulink 配 ARTEMiS-SSN（预计算伴随矩阵、在线重分解、开关插值）支持 EMT、相量与混合仿真；VTB-RT 采用 DSP + 伴随 FPGA 集群与 C 代码生成器适配 DSP 或 Linux 集群 [pdf:p4–p8 Sec. V]。

### 精确边界条件
- **已覆盖范围**：1991–2015 年工业与学术 DRTS；Table 1 汇编 8 类平台 [pdf:p7 Table 1]，Section V 详述 RTDS、eMEGAsim、VTB-RT [pdf:p4–p8 Sec. V]。
- **显式前置条件**：实时运行须 $T_e \le t_n$，超步即退化为离线仿真 [pdf:p1 Fig. 1]；行波解耦须线路延时大于单步长 [pdf:p3 Sec. IV]；ARTEMiS-SSN 有效于 <100 条三相母线 [pdf:p6 Sec. V.B]；RTDS ≥3 机架同步需全局总线集线器，>7 机架需 IRC 交换机（上限 60 机架）[pdf:p4–p5 Sec. V.B]。
- **本文未涵盖或未报告**：无独立实验波形、误差或基准吞吐实测；无应用案例（另文发表）[pdf:p1 Abstract] [pdf:p8 Sec. VI]；无编号公式推导；未报告成本与 FPGA 资源占用；Table 1 多项以 `---` 留空 [pdf:p7 Table 1]。

## 2. 关键公式、实验配置与核心量化表

### 核心判据与架构配置（无编号公式，综述无独立实测）
- **实时性与算力定义**：$T_e \le t_n$（具 Idle time）为实时，任一步 $T_e > t_n$ 为 Overrun（非实时）[pdf:p1 Fig. 1]；$\text{Computing capability} = \text{节点或母线数} \times \text{每秒步数}$ [pdf:p3 Fig. 3]。
- **RTDS 配置**：Win 宿主（RSCAD）经 10/100 MB/s 以太网连 GTWIF（PPC405，VxWorks）；单机架并行背板最多 6 块 PB5 卡（12 颗 PowerPC RISC，专有裸机 OS），单卡至多 72 节点、单机架至多 2 个 72 节点网络解；GTIO 经 2-GB/s 光口拉远 ~75 m；配 GTSYNC、GTNET、GTFPGA（20–100 kHz）[pdf:p4–p6 Fig. 4]。
- **eMEGAsim 配置**：Win/Linux 宿主，Xeon/AMD 多核目标机 + PCIe + 200 MHz FPGA（光耦 DIN/DOUT、AO/AI）；目标 OS 为 RedHawk、RedHat 或 QNX（1 核调度、余核免中断）；靶内共享内存，靶间 Dolphin SCI、InfiniBand、GbE、PCIe，宿靶 TCP/IP；I/O 分辨率 10 ns（单步多事件）[pdf:p4–p6 Fig. 5]。
- **VTB-RT 配置**：处理器板含 1 颗 DSP、本地内存与伴随 FPGA（4×1-bit 串行、GbE、DIO & SYNC；DSP 具 4-bit 串行）；接口板含 8AI、8AO、16DIO 与 FPGA；背板配 FPGA 与 USB 宿主口，已演示数微秒级电力电子仿真 [pdf:p6–p8 Fig. 6]。

### 核心量化表

**表 2.1：仿真层级、规模与步长需求** [pdf:p2–p6 Fig. 3]

| 仿真层级 | 节点或频率规模 | 步长或分辨率 | 页码 |
|---|---|---|---|
| 超大网暂态稳定 | ~1000+ 节点（相量 >10 000 母线/核） | 1–10 ms | [pdf:p3 Fig. 3] [pdf:p6 Sec. V.B] |
| 大型网络 EMT（50/60 Hz） | ~100–1000 节点（DTNA 至 3 kHz） | <100 µs（正文 ~≤50 µs） | [pdf:p2–p3 Fig. 3] [pdf:p5 Sec. V.B] |
| 小网与开关电路 EMT | ~10–100 节点（SSN <100 三相母线） | <20 µs（RTDS 1–4 µs；VTB 数 µs） | [pdf:p3 Fig. 3] [pdf:p5–p8 Sec. V] |
| 高频电路 EMT（FPGA） | ~10 节点级（RTDS 20–100 kHz） | <1 µs（百 ns；时钟 1 µs–10 ns；I/O 10 ns） | [pdf:p3–p6 Sec. IV–V] |

**表 2.2：8 类实时仿真器特性总览（译自嵌入图 Table 1；8 者 Host OS 均为 Windows）** [pdf:p7 Table 1]

| 平台 | 硬件、目标 OS 与软件 | 通信协议与 I/O | 建模与求解 | 应用与扩展 |
|---|---|---|---|---|
| **RTDS** [13,14,36] | PB5 PowerPC RISC、GTFPGA；VxWorks；RSCAD | 光纤、背板、全局总线、GbE、DNP3、IEC61850、TCP/IP、C37.118、GTNET | EMTP 库、小步长模型、Dommel 节点法 | 电网、电力电子、控制、HIL；多速率 |
| **eMEGAsim** [23,38] | 多核 CPU、FPGA、商用主板；Linux 基（QNX、RedHat）；Simulink、RT-LAB | 共享内存、GbE、Dolphin、IEC61850、C37.118、DNP3、FPGA 与第三方 I/O | Simulink 与自研库、S-function（C、C++、Matlab、Fortran）、ARTEMIS-SSN | 电力电子、电网、汽车、多域、HIL；多速率、ePHASORsim、FPGA EMT [48] |
| **HYPERSIM** [27,29] | CPU + SGI NUMAlink（至 2500 核），可接 FPGA；Linux 基；Hypersim | GbE、IEC 61850、PCIe 配 DSP 基 A/D 与 D/A | GUI 库；多积分规则状态空间法 | 含电力电子电网、控制、HIL；小网跑 eMEGAsim、自动任务映射 |
| **dSPACE** [26] | CPU；QNX ROS | GbE、PCIe、专有协议、IOCNET | Simulink、Stateflow、AUTOSAR、C | 汽车、航电、工控实时控制与快速原型；Other `---` |
| **VTB** [49–52] | DSP 集群或多核 CPU/FPGA；Linux | 原表 `---` | 修正阻性伴随法 | 电力系统；可多物理场 |
| **xPC Target** [53] | CPU、FPGA；优化实时内核 | PMC、PCI、PCIe、cPCI、PC104、串口、TCP、UDP、CAN、J1939、ARINC 429、MIL-STD-1553 | Simulink、Stateflow、Simulink 与 HDL Coder、C | 快速原型、实时测试、HIL；多物理场 |
| **rtX (ADI)** [54] | CPU；QNX RTOS；AdvantageDE | PCI、PXI、PCIe、PMC 等 | Advantage DE 接 Simulink、SystemBuild、C、Fortran、ADEPT、ALTIA | 航电、海事、飞行器、舰船电力；Other `---` |
| **Typhoon RTDs** [55,56] | FPGA；目标 OS 写 FPGA | FPGA 模拟与数字 I/O、IEEE 1284C、RJ45 | Typhoon 原理图、SpiceShuttle、Matlab | 电力电子控制器测试；Other `---` |

### 原稿口径微差注记
- **详述数目**：Conclusion 称详述“三种”却括列 RTDS、eMEGAsim、HYPERSIM、VTB 四项 [pdf:p8 Sec. VI]，而 Section V 仅详述前二者与 VTB-RT，HYPERSIM 仅见沿革与 Table 1 [pdf:p3 Sec. III] [pdf:p7 Table 1]。
- **目标 OS**：RTDS 正文与 Fig. 4 区分 GTWIF（VxWorks）与 PB5（专有裸机 OS）[pdf:p4–p5 Fig. 4]，Table 1 仅列 VxWorks [pdf:p7 Table 1]；eMEGAsim 正文并列 RedHawk、RedHat、QNX [pdf:p5 Sec. V.B]，Table 1 记 `Linux based (QNX, RedHat)` [pdf:p7 Table 1]。
- **标注与引文**：Fig. 5 现 `L3 chache` 拼写微差且题写 `eMEGASIM` [pdf:p5 Fig. 5]；Fig. 6 `8 analog OUT` 框亦印 `ADC` [pdf:p6 Fig. 6]；RTDS 光口均写 `2-GB/s`（未分 B 与 b）[pdf:p4 Fig. 4] [pdf:p6 Sec. V.B]；单核 >10 000 母线相量仿真引文 [43] 实为 GPU 暂态稳定论文 [pdf:p6 Sec. V.B] [pdf:p9 Refs]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 节次与资产 | 展示内容与关键证据 | 建议直看场景 |
|---|---|---|---|
| 1 [pdf:p1 Fig. 1] | 题名、Sec. I | 19 人工作组脚注、通信作者、$T_e, t_n$；Fig. 1 实时与超步时序 | 核对署名、分册声明与实时判据 |
| 2 [pdf:p2 Fig. 2] | Sec. II–III | 全数字与 HIL 分类；Fig. 2 CHIL 与 PHIL 框图；1991 RTDS、DTNA | 引用 CHIL 与 PHIL 接口拓扑 |
| 3 [pdf:p3 Fig. 3] | Sec. III–V.A | PC 集群与 FPGA/GPU；Fig. 3 等算力曲线与节点—步长四档图；四大共性 | 直看 Fig. 3(b) 缺失刻度映射 |
| 4 [pdf:p4 Fig. 4] | Sec. V.B.1–2 | Type-A/B 硬件概述；Fig. 4 RTDS 机架（GTWIF、6×PB5、GTSYNC、IRC、GTIO） | 核查 RTDS 互联与同步架构 |
| 5 [pdf:p5 Fig. 5] | Sec. V.B.2–4 | Fig. 5 eMEGASIM（CPU、PCIe、200 MHz FPGA、Dolphin SCI）；核心屏蔽与建模库 | 核查 eMEGAsim 硬件与多步长子网 |
| 6 [pdf:p6 Fig. 6] | Sec. V.B.4–V.C | Dommel 与 ARTEMiS-SSN、混合/相量、I/O（75 m、10 ns）；Fig. 6 VTB-RT 架构 | 核查求解器、I/O 规格与 VTB-RT 图 |
| 7 [pdf:p7 Table 1] | Sec. V.C | 8 类实时仿真器 7 维横向对比整页嵌入图（文本层完全缺失表内文字） | **必看原图页**：核对 Table 1 原文 |
| 8 [pdf:p8 Sec. VI] | Sec. V.C–VI、Refs [1–7] | VTB-RT 微秒级仿真与 C 生成器、结论预告、19 人单位邮箱及前 7 篇文献 | 核对结论微差与成员单位 |
| 9 [pdf:p9 Refs] | Refs [8–42] | 早期 DSP/集群、RTDS、OPAL-RT、HYPERSIM、FPGA/GPU 与 SSN 文献 | 追引平台与求解算法原论文 |
| 10 [pdf:p10 Refs] | Refs [42–56]、传记 1–15 | GPU 暂态、多开关、VTB、xPC、ADI、Typhoon 文献与前 15 人传记 | 追溯 VTB/Typhoon 与主席背景 |
| 11 [pdf:p11 Bio] | 传记 16–19 | 末 4 位作者传记及印刷末页 73 | 确认全文收尾无附录遗漏 |
