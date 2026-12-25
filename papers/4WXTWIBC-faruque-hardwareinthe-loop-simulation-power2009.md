# Hardware-in-the-Loop Simulation of Power Electronic Systems Using Adaptive Discretization

**作者**：M. Omar Faruque, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 57, No. 4, pp. 1146–1158
**年份**：2010
**DOI**：10.1109/TIE.2009.2036647
**Zotero key**：4WXTWIBC
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：电力电子 C-HIL 沿用 EMTP 梯形法则（TR）在突变时易生数值振荡，大步长现频率畸变 [pdf:p1 Sec. I]；已有 z 变换离线法固定单一格式，实时在线重算矩阵指数受耗时制约 [pdf:p1–p2 Sec. I]。

**方法机制**：结合阶跃不变（SIT）、时移阶跃不变（TSSIT，原点加 r 零点消延迟成隐式式）与斜坡不变（RIT）变换 [pdf:p2–p3 Sec. II]。离线预计算常系数矩阵，实时按激励切换：初始化与电源中断等突变用 TSSIT，稳态正弦用 RIT，恢复后切回，兼顾节点与状态空间法 [pdf:p2 Sec. I]、[pdf:p7 Sec. IV-C]、[pdf:p9 Sec. V]。VSC-HVDC 交流 RL 用 RIT/TSSIT、桥臂用上桥臂开关函数、控制用 abc–αβ–dq 解耦矢量控制 [pdf:p6–p7 Sec. IV]。Target 1（仿真器）与 Target 2（控制器）经 I/O 闭环互联：FPGA 2 产 PWM，FPGA 1 步长内捕获门极边沿相对时刻并于下步上传，配合开关同步处理异步事件 [pdf:p8 Sec. IV-D]。

**精确边界**：
- **已验证**：RL 节点法（阶跃 50、250 μs；2 kHz 正弦跌零 10 μs）与 RLC 状态空间（50、250 μs）[pdf:p3–p5 Sec. III]；4 kW VSC-HVDC 离线（20 μs）、C-HIL（10 μs）与实物闭环对比（稳态、Vdc 阶跃、功率反转与中断）[pdf:p6–p12 Sec. IV–V]。
- **显式前提**：SIT/RIT 仅对 LTI 且采样间严格满足阶跃/斜坡无误差 [pdf:p2 Sec. II]；预计算要求参数与步长固定 [pdf:p2 Sec. I]；交流源为理想无内阻平衡三相 Y 接地 [pdf:p6–p7 Sec. IV]；离线迁至 HIL/实验 PI 增益调 ±20% [pdf:p10 Sec. V-B]。
- **未报告**：无在线自动判别突变触发切换判据（Fig. 12 中断预设）[pdf:p9 Sec. V]；未报直流电容 C、交流额定电压、PI 参数及误差指标（RMSE/THD）；未报单步 CPU 耗时与 FPGA 实际资源占用（仅列标称容量）[pdf:p8 Sec. IV-D]；未计温漂、源压微变及开关插值联用推导 [pdf:p10 Sec. V-B]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **传递函数**：SIT 为 G(z)=[(z−1)/z]·Z[G(s)/s] [pdf:p2 Eq. (2)]；RIT 为 G(z)=[(1−z⁻¹)²/(Δtz⁻¹)]·Z[G(s)/s²] [pdf:p2 Eq. (3)]；TSSIT 为 y(kΔt)=Z⁻¹[zʳG(z)U(z)] [pdf:p3 Eq. (5)]。
- **RL Norton 等效**[pdf:p3 Fig. 2]：Γ=e^(−RΔt/L)，Λ=(RΔt−L+LΓ)/(R²Δt)，Ψ=(L−LΓ−RΔtΓ)/(R²Δt)。TR：I_h=[(2L−RΔt)i_{k−1}+Δtv_{k−1}]/(2L+RΔt)，R_eq=(2L+RΔt)/Δt；SIT：I_h=Γi_{k−1}+(1−Γ)v_{k−1}/R，R_eq=0（实印）；TSSIT：I_h=Γi_{k−1}，R_eq=R/(1−Γ)；RIT：I_h=Γi_{k−1}+Ψv_{k−1}，R_eq=1/Λ。
- **状态空间**（A_d=F_d=e^(A_cΔt)，B_d=(A_d−I)A_c⁻¹B_c，C_d=C_c，D_d=D_c）[pdf:p11–p12 Eq. (16)–(29)]：SIT：x_{k+1}=A_dx_k+B_du_k；TSSIT：x_{k+1}=A_dx_k+B_du_{k+1}；RIT：x_{k+1}=F_dx_k+G_du_k+H_du_{k+1}（G_d、H_d 见 [pdf:p12 Eq. (26)–(27)]）。
- **VSC-HVDC**[pdf:p6–p7 Eq. (9)–(15), Fig. 9]：V_{2i}=Km_aV_{dc}sin(ωt+δ)；交流 i_{1n}(t)=Γi_{1n}(t−Δt)+ΛΔv_{1n}(t)+ΨΔv_{1n}(t−Δt)；桥臂 v_{kN}=S_kV_{dc}，v_{kn}=(2v_{kN}−∑_{i≠k}v_{iN})/3；直流 i_{dc1}=∑S_{1k}i_{1n}，i_{dc2}=∑S_{2k}i_{2n}，V_{dc}(t)=I∑_{m=1,2}[i_{dcm}(t)+i_{dcm}(t−Δt)]+JV_{dc}(t−Δt)；控制 m_a=2√(v_{1d}²+v_{1q}²)/V_{dc}，δ=arctan(v_{1q}/v_{1d})。

**实验配置**：基准 RL（1 Ω、0.05 mH、τ=50 μs；100 V 阶跃/2 kHz 正弦）与 RLC（1 Ω、10 mH、25 μF；10u(t)）比 FE、TR、SIT、TSSIT、RIT 与精确解 [pdf:p3–p5 Sec. III]。4 kW 背靠背 VSC-HVDC 含三相源、Variac、LEM 传感器、电抗器（2.5 mH、600 V、18 A；模型 0.2 Ω）、双 POWEREX 6-IGBT 模块（2 μs 死区）与电容 C [pdf:p6 Fig. 8]、[pdf:p7–p8 Sec. IV]。平台为两台 Pentium IV 3 GHz 上位机、两台双 Xeon 3 GHz 目标机与 3 颗 Virtex-II Pro（Target 1 一颗、Target 2 两颗；11,088 logic cells + PowerPC，100 MHz / 10 ns）[pdf:p8 Fig. 10 & Sec. IV-D]。离线 Visual C/C++ v6.0（PSCAD/Simulink 校核，20 μs，1 s）；HIL 用 S-function + RT-LAB（10 μs，2 kHz，启动 ~20 s）；实验复用 Target 2 [pdf:p7–p10 Sec. IV–V]。

**核心量化表**（无原表，汇正文与示波器实印值；离线数值未单列）：

| 工况与实印量 | 参考设定 | C-HIL（10 μs） | 4 kW 实验 | 离线（20 μs） |
|---|---|---|---|---|
| Case 1 Vdc（Ch1 RMS）[pdf:p9] | 500 V | 493 V | 482 V（表 497–502 V） | 未单列 |
| Case 1 Va2 / Vab2（Pk-Pk）[pdf:p9] | — | 780 V / 1.22 kV | 990 V / 1.14 kV | 未单列 |
| Case 1 Ia2（RMS / FFT）[pdf:p9] | P2=3 kW, Q1=Q2=2 kVAr | 13.8 A；60 Hz / 12.6 A | 13.5 A；60 Hz / 11.9 A | 未单列 |
| Case 2 Vdc（Ch1 RMS）[pdf:p10] | 420→560→440 V（50 s） | 596 V（触 696 V） | 554 V（触 560 V） | 0.4 s 阶跃 |
| Case 2 vab2（Ch3 Pk-Pk）[pdf:p10] | P2=3 kW, Q1=Q2=2 kVAr | 1.45 kV | 1.43 kV | 未单列 |
| Case 3 与中断 [pdf:p9–p12] | 功率反转 / 中断 | 复现 Vdc 尖峰 | 有 Vdc 尖峰 | 无振荡/尖峰 |

**原稿口径注记**：① I/O 电平：正文 ±15 V、0–15 V，Fig. 10 印 0–30 V、12 V [pdf:p8]。② 通道：Fig. 15–16 图注 Ch2，屏显 Ch3 [pdf:p10]。③ RLC：Eq. (8) 印 y=[1 1]x，Fig. 6–7 纵轴标 Current (Amps) [pdf:p5]。④ 年份：2009 首发，2010 年 4 月刊出 [pdf:p1]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 元数据、Sec. I | 题名、DOI、刊期；C-HIL/P-HIL 与 TR 问题 | 核 2010 刊期与 DOI |
| [pdf:p2] | Fig. 1、Eq. (1)–(4) | 预计算切换；z 变换框图与 SIT/RIT | 核 SIT/RIT 与 ZOH |
| [pdf:p3] | Fig. 2、Eq. (5) | TSSIT；RL 参数及四法 Norton 式 | 核 Fig. 2(c)（SIT 印 0） |
| [pdf:p4] | Fig. 3–4、Eq. (6) | RL 阶跃（50/250 μs）与正弦跌零 | 查 TR 振荡与 TSSIT |
| [pdf:p5] | Fig. 5–7、Eq. (7)–(8) | RLC 状态空间及 50/250 μs 阶跃 | 核频率畸变与纵轴 |
| [pdf:p6] | Fig. 8、Eq. (9) | 4 kW VSC-HVDC 主电路与控制器总图 | 核拓扑接线与层级 |
| [pdf:p7] | Fig. 9、Eq. (10)–(15) | VSC 1 矢量控制框图与离散方程 | 核控制环与模型式 |
| [pdf:p8] | Fig. 10–11、Sec. IV-D | 集群三 FPGA 框图与机柜实拍 | 核 Fig. 10 电平差 |
| [pdf:p9] | Fig. 12–14、Sec. V-A | 中断对比；Case 1 HIL 与实物波形 | 直读 RMS/Pk-Pk/FFT |
| [pdf:p10] | Fig. 15–16、Sec. V-B | Case 2 波形；10 μs、±20% PI、归因 | 核 Ch2/Ch3 与归因 |
| [pdf:p11] | Fig. 17、Eq. (16)–(18) | Case 2 三平台 12 子图；结论；附录 | 比超调、调节与时轴 |
| [pdf:p12] | Fig. 18、Eq. (19)–(29) | Case 3 功率反转 12 子图；矩阵全式 | 核尖峰与 G_d/H_d 式 |
| [pdf:p13] | Ref. [3]–[22]、简历 | 参考文献与作者简历 | 查 [13] 与 [20] |
