# A Semi-Implicit Parallel Leapfrog Solver With Half-Step Sampling Technique for FPGA-Based Real-Time HIL Simulation of Power Converters

**作者**：Jialin Zheng, Yangbin Zeng, Zhengming Zhao, Weicheng Liu, Han Xu, and Shiqi Ji
**出处**：IEEE Transactions on Industrial Electronics, Vol. 71, No. 3, pp. 2454–2464, March 2024
**年份**：2024
**DOI**：10.1109/TIE.2023.3265042
**Zotero key**：9ELPM74G
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

高频变换器 FPGA RT-HIL 每步须采样门极，常规步长需为开关周期 1/50–1/100 [pdf:p1 Sec. I]。DRV 时变求逆开销大，ADC 高频易振荡失真，顺序求解器每步仅单次采样 [pdf:p1–p2 Sec. I]。本文提出带半步采样（HST）的半隐式并行蛙跳（SPL）求解器 [pdf:p2 Sec. I]：
- **分层并行等效（HPE）**：分开关层与系统层 [pdf:p2–p3 Fig. 1]。半桥在 CCM 下以受控源 $E,J$ 与 $R_{\text{on}}$ 等效，借一拍历史值解耦为独立源，使系统矩阵 $A$–$F$ 恒定并离线预处理，两层无迭代并行求解 [pdf:p3 Fig. 2, Sec. II-B]。
- **交替隐式积分（AII）**：将状态分电容电压 $x_C$ 与电感电流 $x_L$，步长 $T$ 分 $[t_n,t_{n+1/2}]$ 与 $[t_{n+1/2},t_{n+1}]$ 交替显/隐式离散 $(x_C,h_v)$ 与 $(x_L,h_i)$，消元得整步更新 $x_C$、半步更新 $x_L$ 的蛙跳递推 [pdf:p3–p4 Eq. (6)–(11)]。
- **半步采样（HST）与 FPGA 架构**：开关层 VSS/CSS 与系统层 CVS/ICS 组成两组交替使能实体，整/半步交替采样 $S_w$，采样步长减半至 $T/2$ [pdf:p4–p6 Fig. 3, IV-B]。MVM 展开为单周期并行点积单元；全核 64 位定点（24 位整数），经 Vitis HLS 与 Vivado 实现 [pdf:p5–p6 Sec. IV-A–C, Fig. 4]。

**边界与未报告项**：HPE 仅限 CCM（`10`/`01`），不支持含死区/闭锁的 DCM（需引入二极管模型）[pdf:p3 Sec. II-B]；理想开关不能复现过零振荡，也不能算损耗与功率 [pdf:p8 Sec. V-C]；AII 不直接支持互感（称需作非线性等效源，无算例）[pdf:p5 Sec. III-C]；无自动生成与 Simulink 接口 [pdf:p9 Sec. V-D]。仅验证 DAB（8 开关/4 半桥，拆 3 子系统）：VC707 实现 25 ns 步长、12.5 ns 采样（400 kHz），报 1/5/10 台（120 开关）资源，对标 ode45、单步 EMTP、20 kHz 物理 DAB（±20 kW）及 OP5700 [pdf:p6–p9 Sec. V]。未报 FPGA 主频、流水线周期、5/10 台耗时与最高 $f_s$（Table III 未单列）、HLS 指令及闭环延迟 [pdf:p6–p9]。

## 2. 关键公式、实验配置与核心量化表

- **公式** [pdf:p3–p5 Eq. (2)–(15), Table I]：$v_E(t_n)=k_E v_J(t_{n-1}),i_J(t_n)=k_J i_E(t_{n-1})$（`[1,0]` 取 `(1,-1)`，`[0,1]` 取 `(0,0)`）；$h(t_n)=K_{n-1}y_s(t_{n-1})$；$\dot{x}=Ax+Bu+Eh,y_s=Cx+Du+Fh$。AII：$x_C^{n+1}=P_-P_+x_C^n+TP_-f_c,x_L^{n+1/2}=Q_-Q_+x_L^{n-1/2}+TQ_-f$（$P_\mp=(I\mp A_{11}T/2)^{\mp 1},Q_\mp=(I\mp A_{22}T/2)^{\mp 1}$）；开关层：$y_s^{n+1/2}=C_1x_C^n+C_2x_L^{n+1/2}+Du^{n+1/2}+F_1h_v^n,h_v^{n+1}=K_vy_s^{n+1/2}$，$y_s^n,h_i^{n+1/2}$ 交替更新。
- **DAB 微差** [pdf:p6–p7 Eq. (16)–(18)]：Eq. (16) $v_{E,2}$ 时刻印 $t_{n-n-1/2}$、$v_{E,3},v_{E,4}$ 系数均印 $k_{E,1}$；Eq. (17) 将 $t_{n+1/2}$ 印 `integral-step moment`；Eq. (18) 求和印 $\sum_{i=0}^4 v_{E,i}(t_n)$ 且未含 $L_m$。
- **硬件与参数** [pdf:p6–p10 Fig. 4–5, 10, Table IV]：VC707（`XC7VX485T-2FFG1761C`），14-bit `ADS4449`（250 MSPS）与 16-bit `DAC34H84`（1.25 GSPS）经 FMC/DDR-LVDS/FIFO 互联，TI DSP、Tektronix、DL850；对标 OP5700（Virtex-7 485T）。DAB：$U_{\text{DC1}}=600$V，$U_{\text{DC2}}=400\text{–}600$V，$P_{\max}=30$kW，$f_s=20$kHz，$L_k=42\mu$H，$L_m=2.49$mH，$C_H=1000\mu$F，$C_L=250\mu$F，`CAS300M12BM2`，$R_I=R_O=0.001\Omega$。

**表 1：单台 DAB 耗时与资源（Table II）** [pdf:p7 Table II]

| 指标 | SPL+HPE | SPL无HPE | Mod. EMTP |
|---|---|---|---|
| Time/Reg | 10.7ns / 3651(4.8%) | 18.2ns / 6842(9.0%) | 22.3ns / 16182(21.3%) |
| LUT/BRAM/DSP | 1483(0.4%)/64.5(6.3%)/72(2.6%) | 2152(0.7%)/36.5(3.5%)/172(6.1%) | 6285(2.1%)/142(13.7%)/476(17%) |

**表 2：SPL 与 OP5700 对比（Table III）** [pdf:p9 Table III]

| 指标 | SPL | OP5700 |
|---|---|---|
| 步长；$f_{s,\max}$；规模 | 25ns（采样12.5ns）；400kHz；120开关 | 145ns[28]（实测200ns）；200kHz[28]；56开关 |
| Reg/LUT (1/5/10台) | 4.8/24.2/51.2% \| 0.4/2.7/4.4% | 8.7/51.6/—% \| 5.2/26.3/—% |
| BRAM/DSP (1/5/10台) | 6.3/33.1/59.8% \| 2.6/12.4/27.8% | 13.7/67.5/—% \| 7.2/41.8/—% |

**表 3：精度、实物及高频结果** [pdf:p8–p10 Fig. 6–9, 11, Table V]

| 工况 | 定量事实与核对 | 定位 |
|---|---|---|
| 跌落(600→500V,ode45) | 高频电流误差 0.164 A；直流 0.0022 A（Fig. 6(f) 纵轴误标 V） | [pdf:p8 Fig. 6] |
| 20kHz 实物(±20kW,2s) | +50A/+3.5μs：SPL 406.24/405.65V、56.000A vs 实测 409.33/404.00V、58.000A；-50A/-3.5μs：SPL 408.67/404.67V、57.667A vs 实测 413.52/407.14V、59.334A | [pdf:p8 Fig. 7] |
| 200/400kHz vs EMTP | 200kHz：SPL 2.08% vs EMTP 4.32%；400kHz：SPL 2.23% vs EMTP 7.79%，移相 1.8° | [pdf:p8–p9 Fig. 8] |
| 5–400kHz 扫频(微差) | Fig. 9：Half-Step 1.8%–2.23%、One-Step 3.3%–7.79%；Table V 两列相反（400kHz One-step 2.23、Half-step 7.79），左栏 20–160kHz Half-step 列错填 20..160（20kHz 重复） | [pdf:p9–p10 Fig. 9, Table V] |
| OP5700 200ns vs SPL | 20kHz 均正常；400kHz 商用显混叠振荡，SPL 正常 | [pdf:p9 Fig. 11] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 核心内容 |
|---|---|---|
| [pdf:p1] | 首页, I | 题名作者、TIE 2024 元数据、RT-HIL 采样与 DRV/ADC |
| [pdf:p2] | I–II-A, Fig.1 | 并行综述、贡献、HPE 框图 Fig.1、Eq.(1) |
| [pdf:p3] | II-B, Fig.2, Tab.I | 半桥等效、开关系数、Eq.(2)–(5)、CCM/DCM 局限 |
| [pdf:p4] | III-A, Eq.(6)–(11), Fig.3 | 分块方程、AII 离散、蛙跳递推、半步时序 |
| [pdf:p5] | III-B–IV-B, Eq.(12)–(15) | 开关半步更新、互感/精度讨论、实体与 MVM |
| [pdf:p6] | IV-B–V-A, Fig.4, Eq.(16)–(17) | FPGA 架构、64/24 位定点、HLS、Eq.(16)–(17) 微差 |
| [pdf:p7] | V-A–B, Fig.5, Eq.(18), Tab.II | DAB 分块与实物照、Eq.(18)、板卡、Tab.II |
| [pdf:p8] | V-C–D, Fig.6–7 | 母线跌落 Fig.6、20kHz 实物录波 Fig.7、无损耗声明 |
| [pdf:p9] | V-D, Fig.8–11, Tab.III | 200/400kHz Fig.8、扫频 Fig.9、OP5700、Fig.11、Tab.III |
| [pdf:p10] | VI, Tab.IV–V, Ref.[1]–[19] | 结论、DAB 参数 Tab.IV、扫频表 Tab.V（列互换/错行） |
| [pdf:p11] | Ref.[20]–[28], 简介 | 参考文献（含 OPAL-RT [28]）与作者履历 |
