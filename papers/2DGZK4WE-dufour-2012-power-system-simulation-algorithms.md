# Power System Simulation Algorithms for Parallel Computer Architectures

**作者**：Christian Dufour, Vahid Jalili-Marandi, Jean Bélanger, Laurence Snider
**出处**：2012 IEEE Power and Energy Society General Meeting (PESGM)（页眉未印会议名，据 DOI 与 ©2012 IEEE 版权栏核实）
**年份**：2012
**DOI**：10.1109/pesgm.2012.6344986
**Zotero key**：2DGZK4WE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与背景**：论文从硬件、软件与算法三视角综述面向多核、多处理器并行架构的电力系统实时仿真，聚焦 OPAL-RT eMEGAsim 的电磁暂态（EMT）与暂态稳定（TS）求解器 [pdf:p1 Abstract, Sec. I]。电网高互联、重载通道中 HVDC/MMC/SVC/STATCOM 及异步可再生能源普及，使传统离线串行工具难以胜任宽频带实时动态安全评估（DSA）与硬件在环（HIL）闭环测试 [pdf:p1–p2 Sec. II]。
- **eMEGAsim 平台架构**：基于 COTS Intel/AMD 多核处理器、PC 集群与 FPGA [pdf:p2 Sec. III, Fig. 2]：宿主机经异步 TCP/IP 连接目标机；多目标机经低时延 Dolphin SCI PCIe 互联，单机内多 CPU/核心经共享内存通信 [pdf:p2–p3 Sec. III]。2-PC 集群框图（Fig. 2）示出单机含双 4 核 CPU（配 L3 缓存与主存）、PCIe 连接的 200 MHz FPGA（`mem`/`logic` 阵列）、I/O 与信号调理（AO/AI 转换器、光耦隔离 DIN/DOUT）及 IEC-61850、TCP/IP 接口 [pdf:p2–p3 Sec. III, Fig. 2]。软件采用带系统中断完全核心屏蔽的 RT-Linux（RT-LAB 称 XHP 模式），隔离 OS 调度核与仿真计算核，超时报告 overrun 次数 [pdf:p3 Sec. III]。
- **EMT 并行算法（ARTEMiS/SSN）**：ARTEMiS 在 Simulink 中覆盖非实时 SimPowerSystems 原生求解器，含全开关预计算状态空间与**状态空间节点法（SSN）**两类求解器 [pdf:p3 Sec. IV-A–IV-B]。SSN 引入未知节点电压 $v(\text{nodal})$ 将电路虚拟解耦为局部状态空间组，缩减预计算矩阵数与非零元，实现集总参数电路在多核上的**无人工延迟**并行计算 [pdf:p3–p4 Sec. IV-B, Fig. 3–Fig. 4]；亦支持输电线自然延迟解耦、模态/相域频变线路及晶闸管阀/强迫换相变流器插值 [pdf:p3 Sec. IV-B]。
- **TS 求解器（Phasor）**：综述 Kron 撕裂法（diakoptics）、空间/时间并行、波形松弛与 GPGPU 路线 [pdf:p4 Sec. V-B]，并介绍正序相量域实时 TS 工具（链接 MATLAB/Simulink，兼容 Linux/Windows，含同步机、负荷、励磁、PSS、原动机与调速器、双绕组变压器、线路模型）[pdf:p4–p5 Sec. V-C]，含：（1）**瞬时松弛法（IR）多核求解器**，撕裂电网并行求解并在步末交换边界，子系统用隐式梯形积分与 Newton-Raphson 迭代；并行加速接近理想，但隐式算法绝对速度对超大规模电网仍不充分 [pdf:p5 Sec. V-C, Fig. 5–Fig. 6]；（2）**直接法（Direct）单核求解器**，不撕裂网络，面向单核优化，用**显式欧拉积分**与稀疏矩阵求解节点方程，多处理器并行化在研 [pdf:p5–p6 Sec. V-C, Sec. VI]。
- **验证边界与原文未报告项**：实测数据仅覆盖 Phasor 工具（IR 多核 7000 节点；Direct 单核 4992–19968 节点）[pdf:p5 Sec. V-C, Table I, Fig. 6]。EMT/SSN 未提供本篇实测耗时、加速比或精度波形，仅转引 [14] 称 SSN 以 `< 50 µs` 步长实时仿真了含多组投切滤波器的双极 HVDC [pdf:p4 Sec. IV-B]。原文未报告：CPU/FPGA 具体型号、内存容量、FPGA 资源占用与 Dolphin SCI 实测延迟 [pdf:p2–p3 Sec. III, Fig. 2] [pdf:p5 Sec. V-C]；Fig. 6 与 Table I 的具体仿真步长、故障扰动算例、数值误差指标及显式欧拉法稳定边界 [pdf:p4–p5 Sec. V-A, Sec. V-C]；Direct 法多核并行结果 [pdf:p5–p6 Sec. V-C, Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

- **EMT 节点方程** [pdf:p3 Eq. (1)]：$[G][v(t)] = [i(t)] - [I]$（$[G]$ 节点电导矩阵，$[v(t)]$ 节点电压，$[i(t)]$ 注入电流源，$[I]$ 历史电流，由元件及梯形法则等离散格式确定）[pdf:p3 Sec. IV-A]。
- **SSN 分块解耦与并行流程** [pdf:p3–p4 Fig. 3, Fig. 4]：总状态 $x$、6 个耦合开关（Brk0、Brk1）下，全局状态空间 $x_{n+1}=A^k x_n + B^k u_{n+1}$ 需 $k=1\dots 64$ 组矩阵；SSN 分 2 组（各 $x/2$ 状态、3 开关）块对角化为 $\operatorname{diag}(A1^m, A2^n)$、$\operatorname{diag}(B1^m, B2^n)$（$m,n=1\dots 8$），节点解 $[G]v_{n+1} = \sum_{Gr=1}^{2}(i_{n+1} - I_n)_{Gr}$ [pdf:p3 Fig. 3]。并行流程：离线预计算各组开关离散矩阵与导纳 → 各组线程并行更新开关、选矩阵、局部 $CD_k$ 迭代验算开关电压、按需切换 $ABCD_k$ 并算节点注入 → 全局求解 $YV=I$ → 各组并行更新状态 [pdf:p4 Fig. 4]。
- **TS 微分代数方程** [pdf:p4 Eqs. (2)–(4)]：$\dot{x}(t) = f(x, V)$，$YV = I(x, V)$，$x(t_0) = x_0$（$x$ 状态向量，$V/I$ 母线电压/电流，$Y$ 节点导纳矩阵）；IR 第 $i$ 子系统为 $\dot{x}_i(t)=f(x_i,V_i)$、$YV_i=I(x_i,V)$ [pdf:p4–p5 Sec. V-A, Fig. 5]。
- **典型步长规范**：慢动态机械 1–10 ms（`<` 最小时间常数 5%–10%），含摩擦 100–500 µs [pdf:p1–p2 Sec. II, Fig. 1]；TS 相量域数 ms 至半周期（离线 PSS/E、EUROSTAG、ETAP、DIgSILENT；实时 Phasor 为 ms 级）[pdf:p2–p4 Sec. II, Sec. III, Sec. V-A]；常规 EMT（≤ 2 kHz）30–50 µs（离线 EMTP-RV、PSCAD、ATP、SimPowerSystems；实时 RTDS、Hypersim、eMEGAsim），≤ 10 kHz 约 10 µs，低压配网/电气化铁路等短线路网 `< 20 µs` [pdf:p2 Sec. II, Fig. 1]；10 kHz PWM 变流器无插值 `< 250 ns`、带插值 10 µs（eMEGAsim 中 FPGA EMT 可达数百 ns，CPU 典型至 50 µs）[pdf:p2–p3 Sec. II, Sec. III]。
- **Phasor 实测与指标**：**Time Factor** = 仿真耗时 / 实时时间（$\le 1$ 为实时或超实时）[pdf:p5 Sec. V-C]。**IR 多核实测**（两台 12 核目标机共 24 核；约 7000 节点、1800 发电机；步长未报告）：3 核时 Time Factor = 8，理想扩展至 24 核达 1；Fig. 6（3–12、20、24 核）实测紧贴理想曲线，24 核约 1 [pdf:p5 Sec. V-C, Fig. 6]。**Direct 单核实测（Table I）**（单核 3.3 GHz Intel CPU，10 s 仿真；显式欧拉 + 稀疏矩阵；步长与故障未报告）[pdf:p5 Sec. V-C, Table I]：

| 算例 | Bus | Generator | Controller | Other | Time Factor（单核） |
|---|---:|---:|---:|---:|---:|
| Case 1 | 4992 | 1280 | 2304 | 9144 | 0.2 |
| Case 2 | 7020 | 1800 | 3240 | 12860 | 0.3 |
| Case 3 | 19968 | 5120 | 9216 | 36820 | 0.8 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 内容概要 | 建议回查源页图场景 |
|---|---|---|---|
| [pdf:p1] | Title、Abstract、Sec. I–II | 作者单位、©2012 IEEE；电网特征、混合仿真器与步长法则 | 核对署名单位及 5%–10% 法则原话 |
| [pdf:p2] | Fig. 1、Sec. II–III、Fig. 2 | 1 kHz–1 MHz 算力/步长图；EMT/PWM 步长；2-PC 集群含 200 MHz FPGA 框图 | 核对 Fig. 1 频带分区或 Fig. 2 硬件层次 |
| [pdf:p3] | Sec. III–IV、Eq. (1)、Fig. 3 | XHP 核心屏蔽与 overrun；Dommel 方程；全局 64 矩阵 vs 2 组 SSN 图 | 核对 Fig. 3 开关拓扑与矩阵缩减式 |
| [pdf:p4] | Sec. IV-B、Fig. 4、Sec. V、Eqs. (2)–(4) | 并行 SSN 流程图；[14] 双极 HVDC `< 50 µs`；TS DAE、并行综述与 Phasor 库 | 核对 Fig. 4 同步点与局部 $CD_k$ 迭代 |
| [pdf:p5] | Sec. V-C、Table I、Fig. 5–Fig. 6、Sec. VI | IR 三子系统图；3–24 核实测/理想柱图；单核 Direct 三算例 Table I | 核对 Fig. 6 柱高与 Table I 完整原表 |
| [pdf:p6] | Sec. VI–VIII | 全文结论（Phasor 单核 20,000 节点与直接法并行在研）；21 篇文献与简历 | 追查 SSN（[11][14]）、IR（[5]）、GPGPU（[20]）文献 |
