# Real-Time Simulation of a Neutral Point Clamped Dual Active Bridge Converter

**作者**：Karim Meddah, Téo Robert, Emmanuel Rutovic, Romain Monthéard, and Tarek Ould-Bachir
**出处**：2022 IEEE 1st Industrial Electronics Society Annual On-Line Conference (ONCON)
**年份**：2022
**DOI**：10.1109/oncon56984.2022.10127058
**Zotero key**：95A57B5X
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频（≫50 kHz）变换器实时仿真需 <100 ns 步长 [pdf:p1 Sec. I]。伴随离散电路（ADC）法矩阵恒定但高频有伪振荡；电阻开关更准但变矩阵占内存且二极管需迭代 [pdf:p2 Sec. II-B]。本文验证低成本 Eclypse Z7 以 32 ns 步长实时仿真 200 kHz NPC-DAB [pdf:p1 Abstract]。
- **方法机制**：
  1. **MANA 递推**：用改进增广节点分析（MANA）与隐式积分建模，消元转为更新历史项与输出的矩阵向量乘，预存矩阵 $H^\sigma$ [pdf:p1–p2 Sec. II-A–C]。
  2. **显式开关处理（ESH）**：由上一拍历史电流与开关状态判下一拍二极管通断，免迭代；允单步反流（$D_1$ 见 Algorithm 1）[pdf:p2 Sec. II-B–C]。
  3. **定点归一化与并行架构**：对角阵 $N_{iy}, D_z=N_z^{-1}$ 将 35-bit（32 小数位）结果约束在 [0–3] [pdf:p3 Sec. IV-A]；Zynq-7020 用 4 组 5 乘加 DP 单元并行算 $i_L^h, i_{C1}^h, i_{C2}^h, v_{out}$，5 块 ROM 存阵，Switch Update 由 $c(t), i_L^h$ 选址 [pdf:p3–p4 Sec. IV-B]。
- **精确边界条件**：
  - **已验证范围**：单台 200 kHz NPC-DAB 零初值阻性负载 0–2.5 ms 启稳态 [pdf:p2–p3 Sec. III]；32 ns 脚本对 SIMBA/SPS [pdf:p3 Table II]；XSG 定点对脚本 [pdf:p4 Table IV]；Eclypse Z7 + Zmod-AWG 配 Nexys A7 开环运行 [pdf:p4–p5 Sec. IV-C–D]。
  - **显式前置条件**：依赖极小固定步长抑二极管滞后误差（降步长可降 $i_L$ 误差）[pdf:p2–p3 Sec. II-C–III]；按幅值上限标定 $N_{iy}, N_z$ 防越出 [0–3] [pdf:p3 Sec. IV-A]；预计算矩阵须适配 BRAM [pdf:p2 Sec. II-B]。
  - **本文未涵盖或未报告**：未报隐式积分格式、$R_{on}/R_{off}$、变比 $n$ 及寄生参数 [pdf:p1–p2 Sec. II]；未列 $D_2$–$D_4$ 伪代码、开关组合数 $|\sigma|$、调制/移相、死区、归一化矩阵元素及符号位 [pdf:p2–p3 Sec. II-C–IV-A]；未报时钟频率、$\tau_{\min}$、$\ell_{\text{DP1}}$ 与 ROM 深度 [pdf:p4 Eq. (6)]；未做闭环 HIL（Nexys A7 单向回放 ROM 预存 SIMBA 序列 $T_1$–$T_8$）[pdf:p4 Sec. IV-C]；未报 DAC 标度、Fig. 8 实测误差及 SIMBA/SPS 耗时与容差 [pdf:p3 Sec. III] [pdf:p5 Sec. IV-D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与配置
- **方程与步长**：MANA 原式 $A^\sigma x(t)=B[u(t), i^h(t)]^T$ [pdf:p1 Eq. (1)]；递推 $[i^h(t+\Delta t), y(t)]^T=H^{\sigma(t)}[u(t), i^h(t)]^T$（简记 $[i^h, y]^T=H^\sigma z$）[pdf:p2–p3 Eq. (2)–(3)]；归一化 $[\hat{i}^h, \hat{y}]^T=N_{iy}H^\sigma D_z\hat{z}$（$D_z=N_z^{-1}$）[pdf:p3 Eq. (4)–(5)]；步长 $\Delta t_{\min}=\tau_{\min}(\max\{\ell_{\text{DP1}}\})$ [pdf:p4 Eq. (6)]。
- **Algorithm 1（$D_1$）** [pdf:p2 Algorithm 1]：若 $T_1=1$ 则 $D_1\leftarrow 0$；否则若 $T_2=1$ 且 $i_L^h<0$ 则 $D_1\leftarrow 1$，余置 $0$。
- **参数与平台**：Table I：$E_1=E_2=400$ V，$R_1=R_2=10$ Ω，$L=3.2$ μH，$R_3=R_4=1$ Ω，$C_1=C_2=10$ μF，$R_{out}=16.36$ Ω [pdf:p2 Table I]。离线 200 kHz/32 ns 对 SIMBA/SPS [pdf:p2–p3 Sec. III]；硬件为 XSG 求解器（Eclypse Z7 + Zmod-AWG）配 Nexys A7 单向激励与 Analog Discovery 采波 [pdf:p3–p5 Sec. IV-A–D]。

### 核心量化表

**表 1：2-范数相对误差（Table II & IV）** [pdf:p3 Table II] [pdf:p4 Table IV]

| 对比口径 | $i_L$ | $i_{out}$ | $v_{C1}$ | $v_{out}$ | 备注 |
|---|---:|---:|---:|---:|---|
| SIMBA vs. SPS | 1.37% | 0.30% | 0.36% | 0.30% | 变步长；SIMBA 加速 >84× [pdf:p3 Sec. III] |
| 脚本（32 ns）vs. SIMBA | 5.58% | 1.46% | 1.63% | 1.46% | 固定步长 ESH |
| XSG vs. 离线脚本 | 1.59% | 0.12% | 0.9% | 0.12% | 35-bit 定点 |

**表 2：Zynq-7020 资源与步长（Table III）** [pdf:p4 Table III] [pdf:p4 Sec. IV-C]

| 指标 | LUTs | FFs | IOBs | BRAM | DSP48E1s | 步长 $\Delta t$ |
|---|---:|---:|---:|---:|---:|---:|
| 占用 / 总量 | 1,808 / 53,200 | 2,057 / 106,400 | 51 / 200 | 62 / 140 | 86 / 220 | 32 ns |
| 占用率 | 3.40% | 1.93% | 25.5% | 44.28% | 39.09% | — |

### 原稿口径与图表注记
- **拓扑口径**：Sec. II-A 称“primary NPC bridge, secondary full bridge” [pdf:p1 Sec. II-A]，Fig. 1 实绘双侧对称 NPC 半桥（$T_1$–$T_8, D_1$–$D_4$ 与分裂电容 $C_1, C_2$）；图/表电感分记 $L_1/L$ [pdf:p2 Fig. 1]。
- **误差归纳**：Sec. III 末句称 Table II 中 $v_{C1}, v_{out}$ 误差常 <1%（吻合 SIMBA-SPS 行，Script-SIMBA 为 1.63%/1.46%）[pdf:p3 Table II]；Sec. IV-D 称 Table IV 输出误差均 <1%（$i_L$ 为 1.59%）[pdf:p4 Table IV] [pdf:p5 Sec. IV-D]。
- **符号与图注**：Sec. IV-A 称缩放“input ac voltage”，而 $E_1, E_2$ 为 400 V 直流 [pdf:p3 Sec. IV-A]；Sec. IV-B 历史项为 $i_L^h, i_{C1}^h, i_{C2}^h$，Fig. 4 标 $i_{Lh}, V_{C1}, V_{C2}$ [pdf:p4 Fig. 4]；Fig. 7 图注误写“$v_{out}$ current” [pdf:p4 Fig. 7]。
- **矢量图乱码**：Fig. 2–3 与 Fig. 6–7 文本层编码偏移，原图横轴 `Temps (s)`（0–2.5 ms），纵轴 `Amplitude iL (A)`/`Vout (V)` [pdf:p3 Fig. 2–3] [pdf:p4 Fig. 6–7]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产 | 展示内容与关键信息 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题、Abstract、Sec. I–II-A、Eq. (1) | 题名、三机构作者（Polytechnique Montréal/CEA/AESIM.Tech）、ONCON 2022 DOI、Eq. (1) | 核题录与拓扑文字 |
| [pdf:p2] | Fig. 1、Table I、Eq. (2)、Sec. II-B–C、Alg. 1 | 双侧 NPC 半桥接线、参数表、递推 Eq. (2)、开关对比与 $D_1$ 伪代码 | 对照 p1 核拓扑与 ESH |
| [pdf:p3] | Table II、Fig. 2–3、Sec. III–IV-B、Eq. (3)–(5) | 离线误差表；Matlab/SIMBA/SPS 波形与放大图；归一化与定点格式 | 看离线波形（乱码页） |
| [pdf:p4] | Fig. 4–7、Table III–IV、Eq. (6)、Sec. IV-B–D | 4-DP/5-ROM 框图；资源表；双板实拍 Fig. 5；XSG 波形与误差表 | 复核架构、实物与误差 |
| [pdf:p5] | Fig. 8、Sec. IV-D、Sec. V、Refs [1]–[11] | Analog Discovery 实拍波形 Fig. 8（橙 $i_L$ 呈 200 kHz、蓝 $v_{out}$）；结论与文献 | 看实拍示波与文献 |
