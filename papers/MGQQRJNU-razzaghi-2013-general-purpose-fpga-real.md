# A General Purpose FPGA-based Real-Time Simulator for Power Systems Applications

**作者**：R. Razzaghi, M. Paolone, F. Rachidi
**出处**：2013 4th IEEE PES Innovative Smart Grid Technologies Europe (ISGT Europe)
**年份**：2013
**DOI**：10.1109/isgteurope.2013.6695318
**Zotero key**：MGQQRJNU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用实时仿真器（多核 CPU、GPP、DSP 或运行 QNX/实时 Linux 的 PC 集群如 RT-LAB/ARTEMiS）受串行执行限制，存在最小步长下界与硬件复杂问题，难以模拟变流器暂态或短线行波 [pdf:p1 Sec. I]。已有含输电线的 FPGA 仿真器 [11] 未采用恒定导纳矩阵法，需预计算全部开关状态的导纳矩阵 [pdf:p2 Sec. I]。本文集成改进节点分析（MNA）、恒定导纳矩阵节点法（FAMNM）与多导体输电线建模，构建单片 FPGA 实时仿真器 [pdf:p1 Abstract]、[pdf:p2 Sec. I]。

### 方法机制
1. **离散网络与积分**：定步长 MNA 配后向欧拉积分，契合 FPGA 固定时钟与定频采样，比梯形法对开关振荡阻尼更强；RLC 元件采用等效电阻并联历史电流源伴随模型 [pdf:p2 Sec. II-A–II-C]。
2. **多导体输电线路**：用常参数 Bergeron 模型与相模变换 $[T_v],[T_i]$ 在模域解耦电报方程 [pdf:p2–p3 Sec. II-C]；传播时间非步长整数倍（$p_m \notin \mathbb{N}$）时按 [25] 插值 [pdf:p3 Sec. II-E]。
3. **恒定导纳开关（FAMNM）**：将理想开关等效为恒定电导 $G_s$ 并联受控电流源 $J_s$，切换时仅更新电流源，维持节点矩阵不变 [pdf:p3 Sec. II-D / Fig. 1]。
4. **矩阵缩减与异构分工**：将相模变换并入 $[A]$，由 NI Compact-Rio 微控制器预求 $[A]^{-1}$ 并剔除右端 $h$ 个零元素对应的 $h$ 列，生成缩减矩阵 $[H]$ 及参数、开关状态下发 FPGA [pdf:p3 Sec. II-E / III-A]、[pdf:p4 Fig. 2]。
5. **FPGA 三阶段并行求解**：每步顺序执行三阶段（阶段内并行） [pdf:p4 Sec. III-B / Fig. 3]——Step 1 并行更新线路、独立源、集总元件与开关历史项形成 $[b]$；Step 2 将未知量分三组，由各元素独立计算单元 $CU(i)$ 并行算 $[H][b]$；Step 3 将线路变量存入 `DMA FIFO`（$1\dots n_1$）实现传播时延，将 $L/C$ 与开关变量存入移位寄存器（$1\dots n_2-n_1$）实现单步延迟，观测变量经 `DMA-FIFO Memory` 传回微控制器 [pdf:p4 Sec. III-A–III-B / Fig. 2–Fig. 3]。

### 精确边界条件
- **已验证范围**：单算例开环对比——30 km、230 kV 三导体常参数线末端 `a` 相零阻抗接地故障，左端测三相电压对比 EMTP-RV，含 I/O 与求解总执行时间 4 μs [pdf:p4 Sec. IV]、[pdf:p5 Fig. 5]。
- **显式前置条件**：定步长后向欧拉积分 [pdf:p2 Sec. II-A–II-B]；微控制器预求 $[A]^{-1}$ 下发 $[H]$ [pdf:p3 Sec. III-A]；开关引入人工电导 $G_s$ [pdf:p3 Sec. II-D]；算例为常参数线路与零故障阻抗 [pdf:p4 Sec. IV]。
- **本文未涵盖或未报告**：未展示变流器、电机、频变线路、多线网络或闭环 HIL 实测 [pdf:p4 Sec. IV]；未报告矩阵维数（$n,k,h,n_1,n_2$）、位宽、时钟、Virtex-5 资源占用（LUT/FF/DSP/BRAM）、$G_s$ 值、线路参数、步长 $\Delta t$ 与 4 μs 关系、EMTP-RV 步长/积分法及定量对比误差 [pdf:p3–p5 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿微差注记
- **MNA 与相模变换**：$[A_n][x_n]=[b_n]$ [pdf:p2 Eq. (1)]；$[v_p]=[T_v][v_m]$，$[i_p]=[T_i][i_m]$（相域 $p$、模域 $m$） [pdf:p3 Eq. (2)–(3)]。
- **FAMNM 开关电流源**：并联固定电导 $G_s$，导通时 $J_s^{n+1}=-i_s^n$，关断时 $J_s^{n+1}=G_s v_s^n$ [pdf:p3 Eq. (4) / Fig. 1]。
- **含时延方程与列缩减**：$[A][x]=[b]$ 右端为 $b_1(t-l\Delta t)\dots b_n(t-l\Delta t)$（注入源 $l=0$，集总元件 $l=1$，模式 $m$ 传播时间 $p_m\Delta t$，$p_m\in\mathbb{N}$；$p_m\notin\mathbb{N}$ 按 [25] 插值） [pdf:p3 Eq. (5)]。将 $[A]$ 分块为 $[a_{ii}]_{k\times n}$ 与 $[T_{v,i}]_{h\times n}$（右端 $[b_i]_{k\times 1}, [0]_{h\times 1}$），求逆并去对应零元素的 $h$ 列得 $[x_i]_{n\times 1}=[H]_{n\times(n-h)}\times[b_i]_{(n-h)\times 1}$ [pdf:p3 Eq. (6)–(8)]。
- **FPGA 并行点积**：$x(i)=\sum_{j=1}^{n-h} H(i,j)b(j)$，各 $CU(i)$ 含预定义乘加器并行求解 [pdf:p4 Eq. (9)]。
- **原稿微差注记**：(1) Sec. II-D 误印 `(see Fig. 4)`，实为 `Fig. 1` [pdf:p3 Sec. II-D / Fig. 1]；(2) Eq. (5) 右端为 $b_1(t-l\Delta t)\dots b_n(t-l\Delta t)$，正文却写线路时延 $l=p_m\Delta t$（称 $p_m\Delta t$ 为传播时间，$p_m\in\mathbb{N}$） [pdf:p3 Eq. (5)]；(3) Eq. (6) 向量下标印作 $k\times n, h\times n$（p4 沿用 $[b_i]_{k\times n}$），Eq. (7) 印作 $k\times 1, h\times 1$，Eq. (8) 左侧印作 $[x_i]_{n\times 1}$ [pdf:p3 Eq. (6)–(8)]、[pdf:p4 Sec. III-B]；(4) Sec. IV 称两端接 20 kΩ 且 `S3` 零阻抗接地，而 `Fig. 4` 左端标 $R_a=R_b=R_c=20\text{ k}\Omega$、右端 `S1`–`S3` 下各串联未标阻值接地电阻 [pdf:p4 Sec. IV / Fig. 4]。

### 实验配置与核心量化表
| 维度 / 指标 | 原文配置与数值 | 证据定位 |
|---|---|---|
| 硬件平台 | NI Compact-Rio；`NI cRIO Microcontroller 9023` | [pdf:p2 Sec. I]、[pdf:p3 Sec. III-A]、[pdf:p4 Fig. 2] |
| FPGA 芯片 | NI 9118 机箱；Xilinx Virtex-5 LX-110 | [pdf:p2 Sec. I]、[pdf:p3 Sec. III-A] |
| A/D 采样率 | 1 MHz 高速 A/D 转换模块 | [pdf:p3 Sec. III-A] |
| 线路算例 | 30 km、230 kV 三导体线 `L1`；两端 20 kΩ 电阻 | [pdf:p4 Sec. IV / Fig. 4] |
| 故障与观测 | 末端 `a` 相 `S3` 零阻抗接地；左端测 $V_a,V_b,V_c$（0.033–0.036 s） | [pdf:p4 Sec. IV]、[pdf:p5 Fig. 5] |
| 基线与精度 | EMTP-RV 常参数（CP）模型；波形视觉吻合（定量误差未报告） | [pdf:p4 Sec. IV]、[pdf:p5 Fig. 5] |
| 执行时间 | 4 μs（含读模拟输入、解节点方程、发输出） | [pdf:p4 Sec. IV] |
| 未报告项 | 时钟、LUT/FF/DSP/BRAM、位宽、$n,k,h$ 与 $G_s$ 值 | [pdf:p3–p4 Sec. III–IV] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 原文资产与章节 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名/摘要；Sec. I | 完整题名、EPFL 作者、ISGT Europe 2013 页眉脚标；商用仿真器局限与 FPGA 动机 | 核对出处与立论 |
| [pdf:p2] | Sec. I–II-C；Eq. (1) | 对比 [11] 引出集成方案与 cRIO/Virtex-5；MNA vs. SS、后向欧拉与 RLC/Bergeron 建模 | 核对积分选型与 Eq. (1) |
| [pdf:p3] | Sec. II-C–III-A；Eq. (2)–(8)；Fig. 1 | 相模变换、FAMNM 与 Fig. 1 开关电路、矩阵缩减（含 $p_m\in/\notin\mathbb{N}$）；NI 9118 与 1 MHz A/D | 核对开关模型与原稿微差 |
| [pdf:p4] | Sec. III-A–IV；Eq. (9)；Fig. 2–Fig. 4 | Fig. 2 cRIO 架构图；Eq. (9) 与 Fig. 3 CU/DMA FIFO/移位寄存器流程；Fig. 4 算例与 4 μs | 核对数据流与电路接线 |
| [pdf:p5] | Fig. 5；Sec. V；References [1]–[26] | Fig. 5 三相电压 $V_a,V_b,V_c$（pu，0.033–0.036 s）波形对比；结论与 26 篇引文 | 核查波形重合度与引文 |
