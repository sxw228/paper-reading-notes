# A new SRF-based power angle control method for UPQC-DG to integrate solar PV into grid

**作者**：Ashish Patel, Hitesh Datt Mathur, Surekha Bhanot
**出处**：Int Trans Electr Energ Syst. 2019;29:e2667 (Wiley)
**年份**：2019
**DOI**：10.1002/etep.2667
**Zotero key**：YQDA3CV2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：光伏（PV）经直流母线接入 UPQC-DG 时，并联 APF 兼担输送 PV 有功、无功/谐波补偿与直流稳压，VA 负担重，串联 APF 正常近空载 [pdf:p1–p2 Sec. 1]。既有 IRP 功率角控制（PAC）对非理想电网敏感，既有 SRF PAC 未涵跌落/骤升或限小功率角且未计 DG 有功；本文提出计及 PV 功率的 SRF 可变 PAC，由串联分担无功以减并联 VA 负担 [pdf:p1–p2 Sec. 1]。
- **方法机制**：
  1. **拓扑**：三相三线 IGBT 串/并联三桥臂 APF 共用直流母线，PV 经 Boost 接入并复用母线电容；串联侧经三台单相变压器注入，两级 APF 配接口电感与高通 RC 滤波 [pdf:p3 Fig. 1/Sec. 2]。
  2. **可变 PAC 与串联控制**：由既有量测算瞬时 P_L、Q_L（低通均值）及 P_PV=V_PV I_PV；按有效有功 P_L−P_PV 算 δ_C，依 f_S 算上限 δ_max（除法均加限幅防零除），取 δ_F=min(δ_C,δ_max) [pdf:p4–p6 Sec. 3–4.1]。串联用无 PI 的 UVTG 法：三相 PLL 提取 ωt 叠加 δ_F，单位矢量乘 V_L,peak* 得参考电压送电压 PWM [pdf:p5–p6 Fig. 3/Sec. 4.1]。
  3. **并联与 Boost**：负载电流经源电压 PLL 同步 Park 变换至 dq0，低通取 I_d 减 I_PV 加母线 PI 项得 I_d*（I_q*=I_0*=0），反变换经滞环驱动；Boost 用带积分器的电导增量（IC）MPPT，运行于 CCM [pdf:p5–p7 Fig. 3/Sec. 4.2–4.3]、[pdf:p9–p10 Sec. 6.1]。
- **精确边界**：
  - **已验证**：Opal-RT OP-4510 多步长实时仿真（模拟输出接示波器），覆盖 0°/30°/60° 稳态、降辐照、25% 跌落/骤升、切 Load-3 及并发扰动（跌落+加载、跌落+降辐照），并与无 PAC 对比 VA 分配 [pdf:p7–p15 Sec. 5–6]。
  - **显式前提**：三相三线对称平衡电网与线/相电压正交 90°（Eq. 14）；δ 受串联额定电压约束且除法须限幅；Boost 工作于 CCM [pdf:p2–p6 Sec. 1–4.1]、[pdf:p9–p10 Sec. 6.1]。
  - **未涵盖/未报告**：无功率硬件样机；未测畸变/不平衡电源、不对称跌落与三相四线制；未报 FPGA 型号、开关方程、资源占用与延迟；未报开关频率、滞环宽、LPF 截止频率、PI/PLL 参数、RC 值、L_Sr 与限幅值 [pdf:p3–p8 Sec. 2–5]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：f_S=k'/k，f_Sr=|V'_Sra|/k=√(1+f_S²−2f_S cos δ)（Eq. 5–7），δ_max=cos⁻¹[(1+f_S²−f_Sr,max²)/(2f_S)]（Eq. 9）[pdf:p4 Fig. 2/Sec. 3]；δ=sin⁻¹[Q_Sr/(P_L−P_PV)]（Eq. 11；无 DG Eq. 10 为 sin⁻¹(Q_Sr/P_L)），Q_Sr,max=(P_L−P_PV)sin δ_max（Eq. 12），框图以 Q_L 代 Eq. 11 求 δ_C 并取 δ_F=min(δ_C,δ_max) [pdf:p4–p6 Sec. 3–4.1]；P_L=Σv_L i_L（Eq. 13），Q_L=(v_Lbc i_La+v_Lca i_Lb+v_Lab i_Lc)/√3（Eq. 14），P_PV=V_PV I_PV（Eq. 15），UVTG U_abc=sin(ωt+δ_F−2kπ/3)（Eq. 16），Park 变换（Eq. 17），IC 判据 dI/dV=−I/V（Eq. 18）[pdf:p6–p7 Sec. 4]。
- **仿真平台与参数**：
  - **Opal-RT OP-4510**：FPGA 步长 T_s=0.5 μs（图 4 标明，正文述 submicrosecond）算主电路，CPU 步长 T_s=15 μs 算控制，模拟输出接 MSO-X 3034A 示波器回传 Host PC [pdf:p7 Fig. 4/Sec. 5.1]、[pdf:p9 Fig. 5]。
  - **Table 1**：电网 415 V/50 Hz（0.05 Ω, 0.25 mH）；V_DC=700 V, C_DC=5500 μF；并联 20 kVA, L_C=1.5 mH；串联 9 kVA, n_T=1, S_T=2.5 kVA；Boost 500–550 V/700 V, L_b=5 mH；Load-1 整流（20 Ω, 10 mH）；Load-2 8 Ω/5 mH/相；Load-3 10 Ω/40 mH/相 [pdf:p8 Table 1]。
  - **Table 2–3（PV）**：SPR-305E-WHT-D 单块 305.2 W/96 片/V_oc 64.2 V/I_sc 5.96 A/V_mpp 54.7 V/I_mpp 5.58 A；STC（1000 W/m², 25°C）阵列 15.3 kW/642 V/30.3 A/547 V/27.9 A，受控电流源+二极管+串并电阻模型 [pdf:p7–p8 Sec. 5.2/Table 2–3]。
- **THD（Table 4/Sec. 6.1–6.2）**：触发角 0°/30°/60° 负载 THD 10.09%/9.22%/9.38%，源 THD 2.12%/3.13%/4.25%（<5% IEEE-519，0° 最大 δ=23.1°）；辐照 1000→600 W/m² 源 THD 2.84%（负载未报）[pdf:p8–p11 Sec. 6.1–6.2/Table 4]。

| 工况(0°,kVA,有/无PAC,Table 5) | S_L | S_Sr(有/无) | 串模 | S_Sh(有/无) | 并模 |
|-|-|-|-|-|-|
| 稳态 | 32.7+j10.1 | −0.3+j6.6/0.0−j0.5 | 6.6/0.5 | 14.2+j4.2/13.9+j11.1 | 14.8/17.8 |
| 降辐照 | 32.7+j10.1 | −0.8+j8.0/0.0−j0.9 | 8.1/0.9 | 8.4+j2.7/7.6+j11.1 | 8.8/13.4 |
| 25%跌落 | 31.8+j9.8 | 5.3+j6.5/6.2−j1.4 | 8.4/6.3 | 8.6+j3.2/7.6+j11.2 | 9.2/13.5 |
| 25%骤升 | 34.3+j10.6 | −3.8+j4.3/−4.0+j0.2 | 5.8/4.0 | 17.8+j7.0/18.0+j11.2 | 19.1/21.2 |
| 切Load-3 | 27.3+j4.4 | 0.1+j4.4/0.0−j0.2 | 4.4/0.2 | 13.8+j0.4/13.9+j4.8 | 13.8/14.7 |

- **利用率与原稿口径注记**：稳态有 PAC 串/并联利用率 73.41%/73.97%（无 PAC 5.56%/88.95%），并联降载 16.9%；骤升无 PAC 并联 21.2 kVA 超 20 kVA 额定，有 PAC 19.1 kVA；切 Load-3 总无功 4.45 kVAr 由串联独担 [pdf:p12 Sec. 6.5]、[pdf:p14–p15 Sec. 6.7]。口径注记：① Sec. 4.2 称滞环输源电流，Fig. 3(B) 实输 I_Shabc*=I_Labc−I_Sabc* 与 I_Shabc（Fig. 10A 绘 I_Shra）[pdf:p5–p6 Fig. 3/Sec. 4.2]、[pdf:p11 Fig. 10]；② Load-1 在 Sec. 5.2 称二极管桥，Table 1/Sec. 6.1 为晶闸管桥 [pdf:p7–p8 Sec. 5.2/Table 1]；③ Sec. 5.2 称 PV 10 串 15 并，Table 3 对应 Table 2 10 串 5 并量级 [pdf:p7–p8 Sec. 5.2/Table 2–3]；④ p1 符号表误印串联复功率 I_Sr，Sec. 6.4 两处误印 sag；Fig. 7B/8B 与 Fig. 12A–16B 屏显时基（5/20 ms/div）或通道标签与图注错位/互换 [pdf:p1 符号表]、[pdf:p10–p14 Fig. 7–16]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 要点 | 直看场景 |
|-|-|-|-|
| [pdf:p1] | 题名/摘要/符号 | 题录、DOI、符号与摘要 | 核对题录与符号 |
| [pdf:p2] | Sec. 1 续 | UPQC-DG 与 PAC 综述 | 核对引文 2–20 |
| [pdf:p3] | Fig. 1/Sec. 2–3 | 主电路与固定/可变 PAC | 直看一次主电路 |
| [pdf:p4] | Fig. 2/Eq. 1–11 | 三态相量与 δ_max/δ | 核对相量与原式 |
| [pdf:p5] | Eq. 12/Fig. 3 | Q_Sr,max 与控制框图 | 核对控制流向 |
| [pdf:p6] | Eq. 13–17 | 功率估算、UVTG/Park | 核对公式与矩阵 |
| [pdf:p7] | Eq. 18/Fig. 4 | IC 式与 OP-4510 步长 | 核实 0.5 μs 步长 |
| [pdf:p8] | Table 1–3 | 电气/PV 三表与 23.1° | 核对参数差异 |
| [pdf:p9] | Fig. 5–6 | 稳态波形与 A 相相位 | 查验 V_Sra 相位 |
| [pdf:p10] | Fig. 7–8/Tab. 4 | 0°/60° 波形与 THD 表 | 核对 THD 与凹口 |
| [pdf:p11] | Fig. 9–10 | FFT 谱与 I_Shra/DC | 查验谱与跟踪 |
| [pdf:p12] | Fig. 11–12 | 降辐照/跌落与 4.45 kVAr | 核验跌落与通道 |
| [pdf:p13] | Fig. 13–14 | 骤升/甩负荷与并发 | 核对图注互换 |
| [pdf:p14] | Fig. 15–16 | 并发波形与降载 16.9% | 查验母线与统计 |
| [pdf:p15] | Tab. 5/Sec. 7 | 五工况功率表与结论 | 核对 Table 5 |
| [pdf:p16] | Ref. 11–24 | PAC/UVTG/FPGA/PV 文献 | 追查核心引文 |
