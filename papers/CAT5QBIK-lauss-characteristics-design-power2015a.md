# Characteristics and Design of Power Hardware-in-the-Loop Simulations for Electrical Power Systems

**作者**：Georg F. Lauss, M. Omar Faruque, Karl Schoder, Christian Dufour, Alexander Viehweider, and James Langston
**出处**：IEEE Transactions on Industrial Electronics, Vol. 63, No. 1, pp. 406–417（2015-08 在线）
**年份**：2016
**DOI**：10.1109/TIE.2015.2464308
**Zotero key**：CAT5QBIK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子与分布式电源接入使纯软件仿真受制于受试硬件（HUT/DUT）模型缺失，全实物试验受成本与安全限制 [pdf:p1 Sec. I] [pdf:p4 Sec. III-C]。功率硬件在环（PHIL）借功率放大器（PA）与功率接口（PI）闭环耦合数字实时仿真器（DRTS）与实物，引入延迟、带宽受限、失稳与大功率安全隐患；本文综述其平台、器件、接口算法（IA）、稳定性、安全与光伏案例 [pdf:p1–p2 Sec. I] [pdf:p5–p6 Sec. III-D–III-E]。
- **方法机制**：
  - **DRTS 与求解器**：分 PC 多核（RT-Linux/QNX+FPGA I/O）、PowerPC（VxWorks）、超算（SGI，自动任务分配）与 FPGA 四类；对比 CNA（梯形离散+在线 LU）、SSN（状态空间提支路、L-stable 与无延迟并行）及 Pejovic/ADC（开关作小电感/电容、恒导纳矩阵），综述 CPU–FPGA 与无人工延迟线多 FPGA 架构 [pdf:p2–p3 Sec. II]。
  - **PA、IA、稳定与安全**：对比开关、线性、发电机三类 PA [pdf:p3 Sec. III-A]；梳理压/流型 ITM、PCD、DIM（含自适应 Modified DIM）与滤波/多速率（MR）/dq 增强 [pdf:p3–p4 Sec. III-B, Table I]。以混合模型与延迟框图分析稳定，归纳 5 途径（限参数域、加硬件、软滤波/IA、MR/HUT 特性、自适应 IA），提硬件隔离/独立 SOA 监控 + DRTS 软保护（输出归零非普适安全态）两级安全与 9 步流程 [pdf:p5–p6 Sec. III-D–III-E]。
- **精确边界**：
  - **已验证与前提**：经低压双逆变器（Case A）与 500 kW 逆变器（Case B）两套光伏 PHIL 验证 [pdf:p7–p9 Sec. IV]。前提含 DRTS 无超时 [pdf:p1–p2 Sec. I]、Pejovic 极小步长 [pdf:p2 Sec. II] 及常规稳定分析的线性或静态非线性（Popov 判据）HUT 假设 [pdf:p5–p6 Sec. III-D]。
  - **未涵盖/未报告**：非线性时变/不确定 HUT 通用 IA、MIMO 非线性稳定与误差分离法仍未解 [pdf:p4 Sec. III-C] [pdf:p6–p7 Sec. III-D–III-F]。两案例均未报 DRTS 步长，Case A 未报型号，Case B 短路/孤岛未示波形（引 [36]），均无定量误差表 [pdf:p7–p9 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：源压 $U_0$、阻抗 $Z_1,Z_2,Z_{12},Z^*$（简记 $Z_i=Z_i(s)$；原稿未单列 $T_{VA},T_{CA},T_V,T_C,T_s$ 符号表），六类 IA 传函 $F_0(s)=G(s)e^{-sT_s}$ 主体 $G(s)$ 为 [pdf:p1 Fig. 1] [pdf:p4 Table I]：
- **ITM**：压型 $-T_{VA}T_C\frac{Z_1}{Z_2}$；流型 $-T_{CA}T_V\frac{Z_2}{Z_1}$
- **PCD**：压型 $-T_{VA}T_V\frac{Z_1Z_2}{(Z_1+Z_{12})(Z_2+Z_{12})}$；流型 $-T_{CA}T_C\frac{Z_{12}^2}{(Z_1+Z_{12})(Z_2+Z_{12})}$
- **DIM**：压型 $-T_{VA}\frac{Z_1(T_VZ_2-T_CZ^*)}{(Z_1+Z^*+Z_{12})(Z_2+Z_{12})}$；流型 $-T_{VA}\frac{Z_{12}^2(T_CZ^*-T_VZ_2)}{(Z_1Z^*+Z_{12}Z^*+Z_1Z_{12})(Z_2+Z_{12})}$
- **连续延迟近似**：Fig. 5 以 $e^{-sT_D}$ 近似 DRTS 离散与计算开销，引 [48] 取 $T_D=2T_s$ [pdf:p5 Fig. 5]。

**表 1：DRTS 求解器/平台与 PA 参数** [pdf:p2–p3 Sec. II, III-A]

|对象|方案/类型|步长或带宽|边界与特征|
|---|---|---|---|
|求解器|SSN [10][11]；Pejovic [8][12]|SSN 未单列；Pejovic <3 μs|SSN 并行 >600 节点；Pejovic 恒导纳|
|DRTS|PC+FPGA [2]；RISC [3]|FPGA 0.1–1/CPU 10–50 μs；[3] 1–4/主网 ~50 μs|低延迟 1 μs [13]、12.5 ns [14]；[3] 2/3 电平 <2 kHz、定 2 电平 ~10 kHz，2 μs 子网桩线 <4 μs [15]|
|DRTS|多 FPGA [16]|12–36 μs|无人工延迟线，含频变线性/非线性|
|PA|开关；线性；发电机|开关 2–10 kHz；线性 ≤20 kHz；发电机未报|开关至 MW 级；线性死区小难达 MW；发电机限平衡三相中小功率|

**表 2：两项光伏 PHIL 实验配置与参数** [pdf:p7–p9 Sec. IV]

|项目|Case A（低压多电源网）[pdf:p7–p8 Fig. 6]|Case B（500 kW 逆变器）[36] [pdf:p8–p9 Fig. 9]|
|---|---|---|
|DUT|INV 1：4.6 kVA 1φ（A/L1）；INV 2：10 kVA 3φ（B/L123）|500 kW 3φ，额定 AC 200 V，DC 320–500 V|
|DRTS/步长|型号与步长未报告|RTDS [3]；步长未报告|
|直流源|双线性 PV 模拟器（均匀/遮阴），3 kHz|2.5 MW/1 kV VVS-DC（流控）+ 2.6 Ω $R_s$ + 二极管|
|交流 PA|3×10 kVA 线性（50 Hz，$t_{\text{delay}}=4\ \mu\text{s}$，>52 V/μs，30 kHz）|2.5 MW/4.16 kV VVS-AC（~1.2 kHz）+ 1.5 MVA 480 V/4.16 kV 变|
|虚拟网|四线：$Z_A=0.25+0.15j,Z_{A,N}=0.15+0.10j$（IEC 60725）；$Z_B=0.5+1.05j,Z_{B,N}=0.4+0.6j$|SCE 馈线；负荷 5 s、PV 2 s 更新（低/中/高）|
|IA/带宽|ITM（MIMO 1 kHz）；MR（2–5 kHz）；0.8 kHz 滤波|dq 压型 ITM，d/q 电流 10 Hz 低通（基频）|
|工况/结论|VVC $Q(U)$ 与 L1-N 畸变；THD/FRT >1 kHz（20 次），PQ 0.2–0.5 kHz|0.84 滞后功率因数跟踪与限流；短路/孤岛未示|

**原稿微差**：(1) Table I 流型 DIM 首项印 $-T_{VA}(s)$（同列 ITM/PCD 为 $-T_{CA}(s)$）；两 DIM 含 $Z_{12}(s)$，正文称不要求 $Z_{12}$（$Z_{12}=0$）[pdf:p3 Sec. III-B] [pdf:p4 Table I]。(2) Fig. 4 上支路印 `D/A`–`T_F4`–`A/D`–`S&H`，下支路 `D/A`–`T_F1`–`T_F2,F3`–`A/D_{S&H}`；Fig. 5 负载 `-1/Z_2(s)` 且反馈同负 [pdf:p5 Fig. 4–Fig. 5]。(3) Case A 功放 30 kHz 高于 III-A 的 ≤20 kHz [pdf:p3 Sec. III-A] [pdf:p7 Sec. IV-A]；阻抗无单位，标准印 `IEC60725 60320-2-2`（Ref. 56 为 `CEI IEC TR 60725`），1 kHz 引 `[9]` [pdf:p7 Sec. IV-A] [pdf:p11 Ref. 56]。(4) Case B 变压器 p. 8 左称 `480 V/4.16 kV step-up`、右称 `step-down`（p. 9 明 VVS 降压配 200 V）；Fig. 10 纵轴印 `(kW),(kvar)` 刻度 `-0.2`–`0.4`，与 500 kW 及 Fig. 11 `Power (MVA)`（0.2–0.5）差千倍 [pdf:p8–p9 Sec. IV-B, Fig. 10–Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|Sec. I, Fig. 1|元数据、DOI、PHIL 软硬件电路|刊期及 Fig. 1 极性|
|[pdf:p2]|Sec. II, Fig. 2|DRTS 架构/求解器；节点 vs 步长|Phasor/EMT/Pejovic 域|
|[pdf:p3]|Sec. II, III-A–B|CPU–FPGA/多 FPGA 步长；PA 与 IA|步长、PWM 与 PA 带宽|
|[pdf:p4]|Table I, Fig. 3|6 套 IA 电路与 $F_0(s)$；频率 vs 难度|高清核 Table I 公式|
|[pdf:p5]|Fig. 4, Fig. 5|PI 器件链；连续近似框图；途径 1–3|Fig. 4 次序与 Fig. 5 符号|
|[pdf:p6]|Sec. III-D–F|途径 4–5、非线性/MIMO、安全、9 步流程|安全原则与 9 步清单|
|[pdf:p7]|Sec. IV-A, Fig. 6–7|Case A 双逆变器拓扑与 $Q(U)$ 轨迹|接线节点与 VVC 对比|
|[pdf:p8]|Fig. 8, IV-B, Fig. 9|Case A 畸变与带宽；Case B 500 kW 框图|Fig. 8 畸变及 Fig. 9 拓扑|
|[pdf:p9]|Fig. 10–12, Sec. V|Case B 跟踪、限流与三相瞬时波形；结论|Fig. 10 误标与 Fig. 12 畸变|
|[pdf:p10–p12]|Ack., Refs., Bios|结论尾、致谢、69 篇文献与作者简介|溯源文献与 IEC 60725|
