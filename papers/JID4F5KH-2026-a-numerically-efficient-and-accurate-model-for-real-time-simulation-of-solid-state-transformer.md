# A Numerically Efficient and Accurate Model for Real-Time Simulation of Solid-State Transformer Using Implicit-Explicit Integration Methods

**作者**：Hengyu Li, Walid Hatahet, Jared J. Paull, Fei Zhang, Yuanshi Zhang, Liwei Wang, Wei Li
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 6, pp. 10067–10085 (June 2026)
**年份**：2026
**DOI**：10.1109/TPEL.2025.3650144
**Zotero key**：JID4F5KH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：面向输入串联输出并联（ISOP）两级多模块固态变压器（SST：Stage I 为三相级联全桥子模块 FBSM 链式 AC–DC，Stage II 为经中频变压器 MFT 隔离的双有源桥 DAB DC–DC，两级经 MVdc 电容 $C_1$ 耦合、低压侧并联至 LVdc 电容 $C_2$）[pdf:p1 Sec. I] [pdf:p6 Fig. 7]，传统详细模型（DM）与二值电阻型变电导矩阵模型（VG-DEM，单两级模块含 9 节点）因开关切换需频繁重分解电导矩阵 $G$ [pdf:p4 Sec. II-B.2, Fig. 4]；L/C 伴随开关模型存在虚假振荡与虚拟损耗 [pdf:p2 Sec. I]；现有 TR+FE 开关函数等效模型（SFB-DEM）受限于 FE 一阶精度与 TR 非 L 稳定振荡，切换至后向欧拉（TBE）又在高频开关下损失精度 [pdf:p2 Sec. I]。

**方法机制**：提出基于隐式-显式多步 Gear 法（ImEx-G2O/G3O）的 SFB-DEM 与步内开关插值 [pdf:p2–p3 Sec. I] [pdf:p5–p9 Sec. II-B.3, Sec. III]：
- **显隐混合解耦与常 $G$ 矩阵**：$C_1, C_2$ 电压用显式 Gear 2/3 阶（Ex-G2O/G3O）仅依赖历史步离散，实现两级解耦 [pdf:p5 Table IV] [pdf:p7–p8 Eqs. (3), (10), (21), (23)]；电感支路（$L_{ac}, L_{lk,prm}, L_{lk,sec}, L_m$）用隐式 Gear 2/3 阶（Im-G2O/G3O，即 BDF2/3）离散为常电阻与历史电流源并联诺顿等效 [pdf:p5 Table III] [pdf:p7–p8 Eqs. (9), (16)–(20), (22)]。
- **开关函数与闭锁等效**：FBSM 交流侧以正/负电压源 $V_p, V_n$ 串联反并联二极管建模，支持正投、负投、旁路与 IGBT 闭锁（二极管）模式 [pdf:p4 Fig. 3, Table II] [pdf:p5 Fig. 5, Table V]。化简 $RL$ 支路后单 DAB 仅余 1 个励磁节点 $v^i_{m,j}$，网络 $G$ 矩阵恒定 [pdf:p5 Sec. II-B.3] [pdf:p8 Eqs. (16)–(20)]。
- **步内开关插值**：按 $[t_{k-1}, t_k]$ 内调制波 $m$ 与载波 $C$ 关系求正向投入时间 $t_{on}$，用平均开关函数 $S^*=m_d=2t_{on}/\Delta t-1$ 替换 Stage I/II 原开关函数，减小大步长开关滞后误差 [pdf:p9 Sec. III-E, Table VI, Eq. (24), Figs. 11–12]。

**精确边界与未报告项**：
- **稳定域与阶次开销**：Ex-G2O/G3O 稳定域大于同阶 Adams-Bashforth 但随阶次收缩；Im-G2O 覆盖全左半平面（A/L 稳定），Im-G3O 覆盖左半平面大部分 [pdf:p16–p17 Fig. 29, Eqs. (26)–(31)]。作者明确指出，直流电容遇短路/直通等极快暂态时显式多步法可能失稳，须缩小步长或改用隐式法（如 TR）离散直流电容 [pdf:p17 Sec. VII]。ImEx-G3O 需存前 3 步历史值，复杂度与存储略高于 2 阶法 [pdf:p8 Sec. III-D.2]。
- **验证边界与未报告项**：离线验证在 Windows PC 上用 MATLAB m-file（DEM）对比 Simulink/Simscape Electrical（DM）[pdf:p9 Sec. IV]；CHIL 将 3 SM/相 ImEx-G2O 模型跑在 OPAL-RT OP5700 **CPU**（$T_s=20\ \mu\text{s}$），配 TI LAUNCHXL-F280025C 经数字 I/O 做电压外环 [pdf:p15 Sec. V, Fig. 24]；硬件验证用 OPAL-RT OP5707XG FPGA 作实时控制器驱动缩比单相 3 SM 样机（文中称 9 台、Fig. 26(a) 标 10 台 Imperix PEH4010，$f_{DAB}=2\text{ kHz}$，60→120 Hz 调频阶跃），与离线 DM/ImEx-G3O 波形叠加对比 [pdf:p15–p16 Sec. VI, Figs. 26–28]。未报告：CHIL/硬件/40 kHz/插值工况的定量误差指标、OP5700 单步实测执行时间、FPGA 端求解器实现与资源占用、VG-DEM 的 $R_{ON}/R_{OFF}$、MFT 励磁参数 $L_m/R_m$ 与绕组电阻值及硬件样机额定参数表 [pdf:p9–p17 Sec. IV–VII, Table IX]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 隐式电感诺顿等效 [pdf:p5 Table III]：Im-G2O 为 $R_{L,eq}=3L/(2\Delta t)$，$I_{L,his}=\frac{4}{3}i_L(t_k)-\frac{1}{3}i_L(t_{k-1})$；Im-G3O 为 $R_{L,eq}=11L/(6\Delta t)$，$I_{L,his}=\frac{18}{11}i_L(t_k)-\frac{9}{11}i_L(t_{k-1})+\frac{2}{11}i_L(t_{k-2})$。
- 显式电容更新 [pdf:p5 Table IV] [pdf:p7–p8 Eqs. (3), (10), (21), (23)]：Ex-G2O 为 $v_C(t_{k+1})=\frac{4}{3}v_C(t_k)-\frac{1}{3}v_C(t_{k-1})+\frac{2\Delta t}{3C}[2i_C(t_k)-i_C(t_{k-1})]$；Ex-G3O 为 $v_C(t_{k+1})=\frac{18}{11}v_C(t_k)-\frac{9}{11}v_C(t_{k-1})+\frac{2}{11}v_C(t_{k-2})+\frac{6\Delta t}{11C}[3i_C(t_k)-3i_C(t_{k-1})+i_C(t_{k-2})]$。
- Stage II 单节点电压 [pdf:p8 Eqs. (16)–(20)]：$v^i_{m,j}(t_{k+1})=(G_{prm,g2o}+G_{sec,g2o}+G_{m,g2o})^{-1}(I^i_{prm,his,j}-I^i_{sec,his,j}-I^i_{Lm,his,j}+G_{prm,g2o}V^i_{x,prm,j}+G_{sec,g2o}V^i_{x,sec,j})$。
- 开关插值与相对误差 [pdf:p9 Eq. (24)] [pdf:p12 Eq. (25)]：$S^*_I=m_{d,I}=2t_{on}/\Delta t-1$；$\varepsilon_r(\%)=[\sum|x_{DEM}(i)-\hat{x}(i)|/\sum|\hat{x}(i)|]\times100\%$。

**仿真平台与系统参数（Table IX）**[pdf:p9 Sec. IV] [pdf:p17 Table IX]：PC 为 Intel i9-12900K (3.20 GHz)/128 GB RAM/Win 11。公共参数：$v_{MVDC}=4\text{ kV}$，$v_{LVDC}=0.4\text{ kV}$，$N_{SM}=3$/相，$L_{ac}=250\text{ mH}$，$f_I=5\text{ kHz}$，$N_r=10$，$L_{lk,prm}=L_{lk,sec}=21\text{ mH}$。Case 1：$f_{DAB}=2\text{ kHz}$，$C_1=37.5\ \mu\text{F}$，$C_2=11.2\text{ mF}$，$P_{ref}=180\text{ kW}$，$R_{Load}=0.889\ \Omega$，$T_{s,ref}=1\ \mu\text{s}$，$T_s=10\ \mu\text{s}$（插值用 $5\ \mu\text{s}$）。Case 2：$f_{DAB}=40\text{ kHz}$，$C_1=187.5\ \mu\text{F}$，$C_2=0.56\text{ mF}$，$P_{ref}=450\text{ kW}$，$R_{Load}=0.3556\ \Omega$，$T_{s,ref}=200\text{ ns}$，$T_s=500\text{ ns}$。

**负载 0.5→1 p.u. 相对误差（基准 $1\ \mu\text{s}$ DM）[pdf:p12 Table VII]**：

| 步长 | $\varepsilon_{i_{arm}}$ BE+FE / G2O / G3O | $\varepsilon_{v_{C,\Sigma}}$ BE+FE / G2O / G3O | $\varepsilon_{v_{lvdc}}$ BE+FE / G2O / G3O |
| --- | --- | --- | --- |
| $2\ \mu\text{s}$ | 2.731% / 0.102% / 0.101% | 0.224% / 0.005% / 0.003% | 0.200% / 0.006% / 0.006% |
| $5\ \mu\text{s}$ | 7.257% / 0.464% / 0.440% | 0.306% / 0.037% / 0.032% | 0.458% / 0.033% / 0.027% |
| $10\ \mu\text{s}$ | 16.064% / 1.023% / 0.921% | 1.982% / 0.106% / 0.095% | 2.120% / 0.099% / 0.084% |

**CPU 执行时间（1 s 仿真，$T_s=1\ \mu\text{s}$，Stage I 用 NLC）[pdf:p14 Table VIII]**：

| 三相 SM 数 | DM (TR) | VG-DEM (TR) | BE+FE | ImEx-G2O | ImEx-G3O |
| --- | --- | --- | --- | --- | --- |
| 15 | 134.71 s | 44.69 s | 15.80 s | 15.97 s | 16.49 s |
| 30 | 571.67 s | 89.53 s | 18.21 s | 18.65 s | 19.18 s |
| 45 | 1589.44 s | 133.97 s | 20.64 s | 21.00 s | 21.45 s |
| 60 | 4065.89 s | 179.47 s | 23.18 s | 23.47 s | 23.76 s |

60 SM 时 ImEx-G3O 较 DM 加速 171 倍、较 VG-DEM 加速 7.5 倍；ImEx-G2O/G3O 较 BE+FE 增耗低于 3% [pdf:p14 Sec. IV-B.8]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码与定位 | 核心内容 | 回查场景 |
| --- | --- | --- |
| [pdf:p1 Title, Abstract, Sec. I] | 书目信息、60 SM 加速比摘要与术语表 | 核对卷期、单位与 DOI |
| [pdf:p2 Sec. I, Fig. 1] | 4 类 SST 拓扑及既有等效模型评述 | 核对 TR/TBE/FE 缺陷背景 |
| [pdf:p3 Sec. I, Table I, Sec. II-A, Fig. 2] | 9 种模型 6 维对比表、4 项贡献与 FB RSM | 核对文献特性对比与 3 节点 RSM |
| [pdf:p4 Sec. II-A.2–B.2, Fig. 3–4, Table II] | FB 四模式电路、等效源表、Eq. (1)–(2) 及 9 节点 VG-DEM | 核对闭锁等效源与 VG-DEM 结构 |
| [pdf:p5 Sec. II-B.3, Table III–V, Fig. 5–6] | 隐式诺顿表、显式电容表、两级 SFB-DEM 与 6 步流程 | 复现离散系数与解耦算法流程 |
| [pdf:p6 Sec. III-A–C, Fig. 7–9] | 多模块 ISOP SST、双级控制框图与 Stage I 等效图 | 核对 dq-PQ/LS-PWM/SPS 控制 |
| [pdf:p7 Sec. III-C, Eq. (3)–(14), Fig. 10] | ImEx-G2O Stage I/II 方程与 DAB T 型等效图 | 核对 ImEx-G2O 与闭锁电流方程 |
| [pdf:p8 Sec. III-C.2–D, Eq. (15)–(23)] | DAB 单节点化简 Eq. (19)–(20) 与 ImEx-G3O 方程 | 核对单节点电导与 3 步历史式 |
| [pdf:p9 Sec. III-E, Fig. 11–12, Table VI] | Stage I/II 开关插值、Eq. (24) 与 Sec. IV PC 配置 | 核对开关插值解析式与主机配置 |
| [pdf:p10 Sec. IV-A–B.1, Fig. 13–14] | 两级放电波形及精度排序（ImEx-G3O 最优） | 核对 TR 励磁振荡与 TBE 退化 |
| [pdf:p11 Sec. IV-B.1–B.3, Fig. 15–17] | 多模块稳态与 1→0.8 p.u. 功率阶跃波形 | 核对稳态与功率阶跃对比 |
| [pdf:p12 Sec. IV-B.3–B.4, Table VII, Fig. 18–19] | 负载 0.5→1 p.u. 误差表、Eq. (25) 与 LVdc 极间短路 | 核对相对误差值与闭锁故障波形 |
| [pdf:p13 Sec. IV-B.5–B.7, Fig. 20–21] | MVac A 相接地故障波形与 40 kHz/插值设定 | 核对不对称故障与高频步长设置 |
| [pdf:p14 Sec. IV-B.6–B.8, Fig. 22–23, Table VIII] | 40 kHz 波形、5 μs 插值对比与 15–60 SM 耗时表 | 核对高频/插值与 171×/7.5× 原表 |
| [pdf:p15 Sec. V–VI, Fig. 24–25] | OP5700+TI DSP CHIL 平台、20 μs 波形与硬件说明 | 核对 CHIL 配置与实测波形 |
| [pdf:p16 Sec. VI–VII, Fig. 26–29, Eq. (26)] | OP5707XG+Imperix 样机、60→120 Hz 对比与稳定域图 | 核对硬件对齐与复平面稳定域 |
| [pdf:p17 Sec. VII–VIII, Eq. (27)–(31), Table IX] | Ex-G2O 稳定性推导、失稳边界、结论与系统参数表 | 核对失稳对策与 Case 1/2 参数 |
| [pdf:p18 References] | 参考文献 [5]–[20] | 追踪基准文献 [8]–[17] |
| [pdf:p19 References, Biographies] | 参考文献 [21]–[39] 与作者履历 | 追踪插值/FPGA 文献 [24]–[35] |
