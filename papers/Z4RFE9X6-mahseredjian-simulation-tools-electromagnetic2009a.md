# Simulation Tools for Electromagnetic Transients in Power Systems: Overview and Challenges

**作者**：Jean Mahseredjian, Venkata Dinavahi, Juan A. Martinez（IEEE PES Task Force on Portable Data and Modeling Methods for Electromagnetic Transient Analysis Programs）
**出处**：IEEE Transactions on Power Delivery, Vol. 24, No. 3, pp. 1657–1669
**年份**：2009
**DOI**：10.1109/tpwrd.2008.2008480
**Zotero key**：Z4RFE9X6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
IEEE PES 特别工作组基于两篇 2007 年会议稿扩展本综述，梳理电磁暂态（EMT/EMTP 类）离线与实时仿真工具的建模、数值算法、硬件架构与挑战 [pdf:p1]。

### 方法机制与工具谱系
- **频段与分层建模**：EMT 在相域电路级求时域波形，涵盖特快速（GIS 重燃）、快速（雷电）、慢速（开关/故障）与暂时过电压，总带宽 dc–50 MHz（机电相量法 0–10 Hz），按频段分层建模 [pdf:p1–p2]。
- **通用架构（Fig. 1）**：含分层 GUI、参数化/统计模块、多相（谐波）潮流与稳态初始化、时域网络/控制求解及面向对象/DLL 接口 [pdf:p2–p5]。
  - **初始化**：同工具多相牛顿潮流→稳态相量于 $t=0$ 赋初值与历史项；控制尚无全自动法，常反向传播稳态量；电力电子可先用平均值模型启稳再切开关函数 [pdf:p3–p4]。
  - **积分与控制**：刚性电路用隐式法（主用梯形法）；定步长免矩阵重构与分布线变长缓存，变步长或预定义多步长（电弧纳秒降步、预存 2–3 矩阵）利非线性，断续振荡与步长内插值仍在研 [pdf:p5]。控制多与网络分离求解（顺序不动点迭代），部分工具可消一步延迟 [pdf:p5–p6]。
- **离线工具**：① **EMTP 类**（ATP、EMTDC、EMTP-RV，定步长梯形法；EMTP-RV 用非对称修正增广法），强在高压元件库 [pdf:p6]；② **电子电路类**（SPICE 修正节点法+变步长梯形法、SABER/MAST、VHDL），强在半导体器件库与非单调非线性，弱在高压电机/线路与交流初始化，呼吁建标准语言及 CIM 暂态扩展 [pdf:p3] [pdf:p6–p7]；③ **通用环境**（MATLAB/Simulink、SimPowerSystems），原型灵活，但大网状态空间组装慢且外挂非线性反馈易致数值问题 [pdf:p7]；④ **混合与频域法**：频/时混合初始化、电磁/机电分区、EMTP+FEM/优化耦合及傅里叶/拉普拉斯/Z 变换 [pdf:p7–p8]。
- **实时工具**：① **模拟 TNA**：支持 HIL，但造价高、重构数日且少量 $\pi$ 节难现行波 [pdf:p9]；② **实时数字仿真器**（HYPERSIM、RT-LAB、RTDS 及 PC 集群）：强制每步 $\Delta t$ 内完成计算与 I/O，用于 FACTS/HVDC 与继保闭环，步长内开关脉冲需插值补偿（如 ARTEMIS）；另指出 FPGA 计算引擎可达数纳秒级步长 [pdf:p9–p10]；③ **实时回放**：回放离线/录波波形，无规模限制但仅开环 [pdf:p10]。

### 精确边界条件
- **已验证范围**：离线 EMTP-RV 230 kV 网（合闸、铁磁谐振、故障稳定）与 PC 集群三电平 12 脉波矢量控制异步电机实时仿真 [pdf:p3–p4] [pdf:p8–p12]。
- **显式前置条件**：自动初始化须潮流收敛，快照须算例不变 [pdf:p4]；数字实时须单步加 I/O ≤ Δt [pdf:p9] [pdf:p12]；回放仅开环 [pdf:p10]。
- **未涵盖或未报告**：不穷举全部变体及频域细节 [pdf:p1] [pdf:p8]；离线未报 230 kV 全网参数、2 GHz CPU 型号与 Fig. 6–7 步长 [pdf:p8–p9]；实时未报控制框图、电机/滤波参数、离线定量误差及 10 μs 步长中除计算（5.35 μs）与空闲（2.49 μs）外 2.16 μs 去向 [pdf:p10–p12]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **通用方程** [pdf:p2]：$\mathbf{Ax}=\mathbf{b}$（Eq. 1），$\mathbf{x}$ 为电压/电流，$\mathbf{A}$ 含拓扑与元件方程（非线性转雅可比迭代）。
- **ODE 与梯形法** [pdf:p5]：$\frac{dx}{dt}=f(x,t),\; x(0)=x_0$（Eq. 2）；$x_t=\frac{\Delta t}{2}f_t+\frac{\Delta t}{2}f_{t-\Delta t}+x_{t-\Delta t}$（Eq. 3），$t-\Delta t$ 项为历史项。
- **节点导纳方程** [pdf:p6]：$\mathbf{Yv}=\mathbf{i}$（Eq. 4），$\mathbf{Y}$ 为实对称时变矩阵（改 $\Delta t$ 须重构）；EMTP-RV 扩为非对称修正增广形式（Eq. 1）。
- **状态空间方程** [pdf:p7]：$\dot{\mathbf{x}}=\mathbf{Ax}+\mathbf{Bu}$（Eq. 5），$\mathbf{y}=\mathbf{Cx}+\mathbf{Du}$（Eq. 6），用于 SimPowerSystems。

### 实验配置
- **离线 230 kV 网**：EMTP-RV [10]，含 SM4/6/8/11、SubofBUS1（SM3）、500 kV 子网、分布线、饱和变与 AVR_Gov/稳定器，同步机与网络联立 [pdf:p3–p4] [pdf:p8–p9]。
- **实时传动**：COTS PC 集群（双 3.0 GHz Xeon、DDR 共享内存、千兆 NIC、30 Gbps InfiniBand、10 ns FPGA I/O、A/D 与 D/A）+ 主机（Simulink + RTW 生成 C 代码） [pdf:p10]。三电平 12 脉波 IGBT 矢量控制异步电机拆为状态空间 `[A][B][C][D]`（电源、滤波、三绕组变、双整流桥）、Time-Stamped Bridge (TSB) 与 5th Order Park's Induction Machine Model，映射 Master/Slave/Console [pdf:p10–p11]。

### 核心量化表

| 算例 / 指标 | 条件与配置 | 原文量化结果 | 证据页 |
|---|---|---|---|
| 过电压频段 | 特快速/快速/慢速/暂时；EMT vs 稳定 | 100 kHz–50 MHz / 10 kHz–3 MHz / 工频–20 kHz / 0.1–1 kHz；dc–50 MHz vs 0–10 Hz | [pdf:p1–p2] |
| 初始化对比 | 频变线（Fig. 3）；多机（Fig. 4） | 无初始化线路衰减 > 100 ms；多机 5 s 未达稳态 | [pdf:p3–p4] |
| 230 kV 操作 | TLM_120mi 合闸；TLM_180mi 切线 | 2 ms 分、13 ms 重合模拟残压（Fig. 6）；先分 BUS9 后分 BUS2 致并抗铁磁谐振（Fig. 7） | [pdf:p8] |
| 230 kV 故障 | TLM_120mi 单相接地，50 μs，2 GHz | 100 ms 故障、0.2 s 切除、~0.5 s 重合（Fig. 8）；仿 5 s 耗约 18 s（含饱和）/ 12 s（无饱和） | [pdf:p8–p9] |
| 3 电平传动 | PWM 2.5 kHz，10 μs，稳态与 140 Nm 阶跃 | 稳态（Fig. 13）：线电压 1.62 kV Pk-Pk / 436 V RMS，线电流 130 A Pk-Pk / 42.3 A RMS；10 s 转速 120→160 rad/s，峰流 100 A（Fig. 14） | [pdf:p11] |
| 单步耗时 | 3 电平传动，10 μs 无 overrun | 最大计算 5.35 μs，空闲 2.49 μs（其余 2.16 μs 未单列） | [pdf:p12] |

> **原稿口径微差**：① 50 μs 步长限制正文归因短线 TLM_120mi 时延 [pdf:p9]，而 Fig. 2 最短线为 TLM_10mi 与 TLM_15mi [pdf:p3]；② Sec. VII 与 Fig. 12 记述 Master/Slave 跑双目标节点 [pdf:p10–p11]，步长剖析段记单目标节点实现 10 μs 无超步 [pdf:p12]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | 抬头、Sec. I–II-A | PES 署名、DOI、离线/实时定义与四类过电压 |
| [pdf:p2] | Sec. II–III、Fig. 1、Eq. (1) | dc–50 MHz 对比、10 项应用、EMT 框图与 Eq. (1) |
| [pdf:p3] | Sec. III-A/B、Fig. 2–3 | 230 kV 电网（含 500 kV 子网与线长）彩图与初始化曲线 |
| [pdf:p4] | Sec. III-B–D、Fig. 4 | 多机 5 s 初始化曲线，潮流/谐波/电力电子/控制初始化 |
| [pdf:p5] | Sec. III-E/F、Eq. (2)–(3)、Fig. 5 | ODE/梯形法、步长与 BDF/Gear 对比、AVR_Gov 框图 |
| [pdf:p6] | Sec. III-F、IV-A/B、Eq. (4) | 控制/网络分离、Eq. (4)、EMTP 类与 SPICE 对比 |
| [pdf:p7] | Sec. IV-B–D、Eq. (5)–(6) | SABER/MAST 与 VHDL、状态空间、SimPowerSystems 及混合法 |
| [pdf:p8] | Sec. IV-E、V、Fig. 6–8 | 频域法与 230 kV 合闸、铁磁谐振、故障功率波形 |
| [pdf:p9] | Sec. V–VI-B | 50 μs 与 18/12 s 耗时（TLM_120mi）、TNA 与开关插值 |
| [pdf:p10] | Sec. VI-B–VII、Fig. 9 | PC 集群图与硬件规格、FPGA 纳秒趋势、回放与传动建模 |
| [pdf:p11] | Sec. VII、Fig. 10–14 | 3 电平主电路、SS/TSB/5 阶 Park、双节点图及示波器 |
| [pdf:p12] | Sec. VII–VIII、Ref. [1]–[30] | 单节点 10 μs 耗时（5.35/2.49 μs）、结论与引文 [1]–[30] |
| [pdf:p13] | Ref. [31]–[54]、作者简介 | 频域、HYPERSIM/RT-LAB/RTDS、开关补偿与 FPGA 引文 |
