# Hardware-in-the-Loop Simulation of ANPC Based on Modified Predictor–Corrector Method

**作者**：Xin Gao, Yuanyuan Huang, Shaojie Li, Changxing Liu and Zhongqing Sang
**出处**：Symmetry 2025, 17, 2121
**年份**：2025
**DOI**：10.3390/sym17122121
**Zotero key**：S6VU8IS7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
3L-ANPC 开关与状态数多、矩阵维数高，整网建模导致 FPGA 资源与步长剧增；串行解耦引入一拍延时并引发数值振荡，前向欧拉求解精度与稳定性受限 [pdf:p1]、[pdf:p3]、[pdf:p8]。本文结合无延迟并行分区、滞后一拍改进预测-校正法与分相并行 FCS-MPC，在 Speedgoat 平台实现 60 ns 以内 HIL 实时仿真 [pdf:p1]、[pdf:p14–p16]。

### 方法机制
1. **ANPC 拓扑与换流**：单相 6 开关（$S_{x1}\text{–}S_{x6}$）配电容 $C_1,C_2$，定义 6 状态：P（$U_{dc}/2$）、冗余零态 OV1/OV2/OW1/OW2（0）及 N（$-U_{dc}/2$），梳理正负电流下 8 条双向换流路径 [pdf:p4–p5 Fig.1–Fig.2, Table 1]。
2. **并行无延迟分区**：在母线电容与三相并联电感处分为 Sub I（电源）、Sub II（变流器，拆成三相 X.II）与 Sub III（负载）[pdf:p8–p9 Fig.5–Fig.7]。假设负载中性点 $n$ 并补偿中性点电压，按 KVL/KCL 独立求解各相电感电流，并行耗时由最大子系统决定 [pdf:p8–p9]。
3. **滞后一拍改进预测-校正求解器**：预测步滞后一拍，校正步复用上拍预测值实现并行，小步长下耗时约减半；原文借 Lipschitz 连续性与 $dy/dt=Ky$（$\text{Re}(K)<0$）说明数值稳定性 [pdf:p9–p11 Eq.(5)–(11), Fig.8–Fig.9]。
4. **分相并行半桥 FCS-MPC**：以单相半桥为单元映射 3 电平，用 3 个三步并行单元替代 27 状态串行遍历，按二次电流误差代价函数选态 [pdf:p6–p7 Eq.(3)–(4), Fig.3]。

### 精确边界条件
- **已验证范围**：双机 Speedgoat IO324 闭环 HIL（CPU 控、Artix-7 FPGA 仿电路），800 V 母线与星形 RL 负载下的平衡稳态及单相电感加倍不平衡工况，$i_\alpha$ 对标 MATLAB SPS，及并/串行 HDL 资源与步长对比 [pdf:p11–p15 Table 2–Table 3]。
- **显式前置条件**：离散模型与滞后求解要求 $T_s$（$h$）足够小；隐式迭代收敛需 $hL<1$；分区依赖星形负载中性点 $n$ 与电压补偿假设 [pdf:p6]、[pdf:p8–p10]。
- **本文未涵盖或未报告**：明示不讨论开关/导通损耗与结温均衡 [pdf:p4]；未报告开关物理瞬态、开关频率/控制周期、动态阶跃、故障、中点电位波动及相电流 $i_a,i_b,i_c$；未报告 Vivado LUT/FF/DSP/BRAM 占比与主频、未给示波器实拍波形（均为 MATLAB 绘图），未标 Fig.13/14 误差纵轴单位及全局 RMS 误差 [pdf:p4]、[pdf:p11–p15]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按原页图核对）
- **RL 负载离散化与代价函数** [pdf:p6–p7 Eq.(1)–(4)]：
  $$U_x(t)=L\frac{di_x(t)}{dt}+R_x(t),\quad \frac{di_x(t)}{dt}\approx\frac{i_x(k+1)-i_x(k)}{T_z}$$
  $$i_x(k+1)=\frac{T_s}{L}U_x(k)+\left(1-\frac{T_s R_x}{L_x}\right)i_x(k),\quad \cos t=\left[i(k)+\frac{(U_{ab}-i(k)R)T_s}{L}-i_{\text{ref}}\right]^2$$
- **标准（Eq.8–9）与改进预测-校正步（Eq.10–11）** [pdf:p10]：
  $$\widehat{y}_{n+1}=y_n+h f(t_n,y_n),\quad y_{n+1}=y_n+\frac{h}{2}(f(t_n,\widehat{y}_{n+1})+f(t_n,y_n))$$
  $$\widehat{y}_n=y_{n-1}+h f(t_{n-1},y_{n-1}),\quad y_{n+1}=y_n+\frac{h}{2}(f(t_n,\widehat{y}_n)+f(t_n,y_{n+1}))$$
  > 印刷与文本层注记：Eq.(1) 缺 $i_x(t)$，Eq.(2) 分母印作 $T_z$（上下文为 $T_s$），Eq.(4) 左侧印作 $\cos t$；Eq.(9)(11) 时间项均印 $t_n$ 且 Eq.(11) 末项字面印 $f(t_n,y_{n+1})$；文本层将 $\widehat{y}_{n+1},\widehat{y}_n$ 误提为 byn+1/byn，已据 p10 页图复原 [pdf:p6–p7]、[pdf:p10]。

### 实验配置
- **平台**：两台 Speedgoat IO324（SN 8530 / 8767，i7 4.2 GHz 4 核 CPU + Xilinx Artix-7 FPGA）、上位机（MATLAB/Simulink 2022b + Simulink Real-Time + HDL Coder）、示波器与 AD-DA/DIO 板 [pdf:p11–p12 Fig.10–Fig.11]。Speedgoat (1) FPGA 仿电路经模拟口送电压电流，Speedgoat (2) CPU 跑 FCS-MPC 经数字口回传开关信号（Fig.11 第 (4) 项混写“internal FPGA control algorithms in the CPU environment” [pdf:p12]）。
- **参数（Table 2）**：$U_{dc}=800$ V、$C_x=4700$ μF（原表 4700 uF）、$f_s=50$ Hz、$R_l=8$ Ω、$L_l=2$ mH；不平衡工况一相电感加倍至 4 mH [pdf:p13–p14]。

### 核心量化表（Table 3 HDL 报告与误差）
| 指标项 | 并行（Parallel） | 串行（Serial） | 备注 |
| --- | --- | --- | --- |
| Multipliers / I/O Bits | 46 / 231 | 46 / 231 | 相同 [pdf:p15 Table 3] |
| Adders/Subtractors | 81 | 85 | 并行少 4 |
| Registers / 1-Bit Reg. | 63 / 780 | 60 / 732 | 并行多 3 组 / 48 位 |
| Multiplexers | 126 | 127 | 并行少 1 |
| Static / Dynamic shifts | 0 / 0 | 0 / 0 | 均为 0 |
| 最小延时路径步长 | 58.179 ns | 83.474 ns | 缩短 30.3%；正文 58/83 ns，摘要 <60 ns [pdf:p1]、[pdf:p14–p16] |
| $i_\alpha$ 对 SPS 误差 | 2.7%（0.002 s） | 未单列 | Fig.13/14 示 0–0.02 s 差值，无纵轴单位，并行幅值更小 [pdf:p13–p14] |

> 口径注记：① Table 3 为 HDL 算子与最小路径估算，非 Vivado 切片占比 [pdf:p15]；② 首页元数据载明 Accepted 27 Feb 2024、Published 10 Dec 2025 [pdf:p1]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 展示内容 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 首页、Abstract | 题名、5 作者、DOI、出版日期与摘要（<60 ns） | 核版本、DOI 与时间线 |
| [pdf:p2] | Sec.1（上） | ANPC 背景、PWM/FCS-MPC 对比、6 μs HIL 综述 | 查调制与早期 HIL 引文 |
| [pdf:p3] | Sec.1（下）、2.1 | FPGA 引文（500/50/5 ns）、LIM 延时、并行求解 | 核与引文 [17]–[21] 定位 |
| [pdf:p4] | Fig.1、Sec.2.1 | ANPC 拓扑（单相 6 开关接三相 RL，无标号） | 核拓扑与不计损耗声明 |
| [pdf:p5] | Fig.2(a)–(h)、Table 1 | 8 条换流路径图；单相 6 状态真值表 | 核 P/OV1–OW2/N 组合 |
| [pdf:p6] | Eq.(1)–(3)、Sec.2.3 | RL 离散方程与并行 3 状态半桥 FCS-MPC | 核 Eq.(1)–(3) 原稿符号 |
| [pdf:p7] | Fig.3、Eq.(4)、Fig.4 | 并行 FCS-MPC 框图、代价函数、SPWM/MPC 波形 | 核控制结构与波形对比 |
| [pdf:p8] | Sec.3.1、Fig.5 | 串行/解耦串行/解耦并行耗时；Sub I–III 划分 | 核并行解耦加速示意 |
| [pdf:p9] | Fig.6–7、Eq.(5)–(7) | 原始与等效电路（$V_{C1}^{k+1},V_{C2}^{k+1},i_a^{k+1},V_{a,b,c}k$） | 核接口变量与 $hL<1$ |
| [pdf:p10] | Eq.(8)–(11)、Fig.8 | 标准预测-校正时序与滞后一拍公式 Eq.(10)–(11) | 纠 byn 乱码并核下标 |
| [pdf:p11] | Fig.9、Sec.4.1 | 改进求解并行时序；Lipschitz；IO324 配置 | 核并行时序与 SN 8530/8767 |
| [pdf:p12] | Fig.10–11、Sec.4.2 | 双 Speedgoat 互联（Ethernet/DIO/AD-DA）与实拍 | 核架构与第 (4) 项口径 |
| [pdf:p13] | Table 2、Fig.12 | 参数表；平衡工况 $i_\alpha$ 三子图与 2.7% 误差 | 核参数真值与平衡波形 |
| [pdf:p14] | Fig.13–14、Sec.4.3 | 并/串行对 SPS 差值（无单位）；不平衡与步长 | 核误差尖峰与稳态带 |
| [pdf:p15] | Fig.15、Table 3、Sec.5 | 不平衡 $i_\alpha$ 三子图；Table 3 资源与步长表 | 核 Table 3 全值与 Fig.15 |
| [pdf:p16] | Sec.5、后记、Ref 1–8 | 结论、作者贡献、NPRI 基金、利益冲突、文献 1–8 | 核结论边界与资助声明 |
| [pdf:p17] | Ref 9–21、声明 | 文献 9–21（FPGA 并行解耦 [17]–[21]）与声明 | 追引前序并行解耦文献 |
