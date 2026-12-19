# Demonstration of Grid-Forming Controls in Hybrid AC/DC Grid in a Real-Time PHiL Environment

**作者**：Michael Richter, Ananya Kuri, Julian Richter, Timo Wagner, Stefan Henninger, Gert Mehlmann
**出处**：Electronics, Vol. 14, No. 4, Art. 730 (MDPI)
**年份**：2025
**DOI**：10.3390/electronics14040730
**Zotero key**：8KSTAJ2W
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：36 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

本文在 Kopernikus ENSURE 平台的混合交直流实时 EMT+PHiL 子系统上，验证 VSM 与相位恢复原理（PRP）两种构网（GFM）控制同跟网（GFL）MMC 及旋转同步机（SynM）并存时的互操作性与孤岛稳定性（侧重交互，非横评）[pdf:p1–p4] [pdf:p28]。

- **拓扑与控制**：RTDS 仿真对称单极 ±320 kV HVDC 与 ±55 kV MVDC（复用 12/20 kV XLPE 电缆，每极 3 根 1×240/25，150 MW），经 T1MV 接含旋转等值机的 Grid 1、经 T2MV 接 Grid 2，挂接前对前 MMC-DAB（MV/HV）与 ISOP 3p-DAB 储能（MV/MV，平均值模型）[pdf:p4–p8] [pdf:p11–p13]。T1MV 为半桥 MMC 级联 VSM（二阶转子方程，省略虚拟定子阻抗以变压器耦合，PLL 初始化；直流侧平衡总能量加滤后功率前馈 i_DC,ff；下层仅环流控制，无交流电流内环）[pdf:p15–p17]。Grid 2 的 PRP 脱离 dq 系，在反向旋转 ρ_dr ι_dr 系（ϑ_n-ϑ_dr）固定量测相角并直接过渡至新稳态复频，加有功环呈 PT1 响应；慢速功率转发（双低通 f_c1, f_c2 + S/H）将偏离量转发给 T2MV 与 BESS/T1MV 释放裕度 [pdf:p13–p15]。T2MV 与 HVDC 站为 GFL 级联控制（直流下垂 + 交流侧能量平衡 + 正负序电流/环流控制）[pdf:p8–p11]。
- **PHiL 接口**：RTDS 经 3 光纤（Aurora）连功放（电压控制+限流），以改进 ITM 耦 PCC2 至低压加热与锂电 LabMMC（定功率 GFL；弃 2 电平防畸变放大），叠模拟 PV [pdf:p9–p10]。
- **边界与未报告项**：Sec. 6.2 界定：VSM/PRP 无限流；无小信号分析；未测 PRP 与 GFM-LabMMC 或实体 SynM 并联（45.2 kVA 待测）；无 BMS/保护；交流为简化等值；PRP 未上实体逆变器，SICAM A8000 CHiL 待续 [pdf:p28–p29]。未披露：PRP 参数（T, T_A, T_1..T_3, K_1..K_3）、f_c1/f_c2、k_Droop、K_gov、VSM 带通、PRP 容量、电缆长度、RTDS 核数与 PHiL 延时 [pdf:p5–p17]。
- **源 PDF 微差**：① Sec. 4.2 称 f_c1>f_c2 [pdf:p14]，Fig. 12 印 f_c1<f_c2 [pdf:p15]；② Eq. (2)–(3) 缺前置 φ 因子 [pdf:p13]，与 Fig. 9 平方根前馈不符 [pdf:p12]；③ Table 7 未列 P_Gen 且将 P_AC,T2MV 归 Grid 1，标称值（1a–1c2 P_AC,T1MV=+60、2a LPA=OFF、2b1 PRP=+61）[pdf:p17] 与波形初值不符（Fig. 15–18 P_Gen≈60, P_AC,T1MV≈40 MW [pdf:p19–p20] [pdf:p22–p23]；Fig. 20 P_Lab≈11, P_PRP≈72 MW [pdf:p25]；Fig. 21 P_PRP≈20 MW [pdf:p27]）；④ Fig. 19(b) 图注写 Lab 而图例为 P_PRP [pdf:p24]；Sec. 5.1.2 引 Fig. 15 (V)/(VIII) 而图编 (a)–(h) [pdf:p18–p19]；Sec. 5.7 标题写 steps in static PV infeed，实为恒定 20 MW PV 下约 6 MW 加热投切 [pdf:p26–p27]。

## 2. 关键公式、实验配置与核心量化表

- **Eq. (1)** [pdf:p5]：P_DC/P_AC=(m·U_DC·I_DC)/(√3·U_AC·I_AC·cos Φ)（m=2, ±55/20 kV, cos Φ∈[0.85,0.95] 约 350%）。
- **Eq. (2)–(3) & Fig. 9** [pdf:p12–p13]：i_{s,SM}=(u_{p,SM}/(ωL_σ))(2/3-φ/(2π))，P_SM=u_{s,SM}i_{s,SM}；φ_ff=(2π/3)(1-√(1-(9f_sL_σn_{SM}/(u_{p,n}a_T))i*_{s,SM}))。
- **Eq. (4)–(5)** [pdf:p16]：J_VSM θ̈_VSM=T_m-T_el-K_d θ̇_VSM，θ̇_VSM=ω_VSM；H_VSM=10 s，K_{d,pu}=120 pu（100 MVA, 50 Hz）。

| 子系统 | 核心参数（原文值） | 定位 |
|---|---|---|
| RTDS/PHiL | NovaCor（50/5 µs）；3×APS5000（5 kVA/相）；放大比 1000；加热 ≤7 kW；LabMMC 25 kVA（4 SM/臂）；PV 原型 17 kWp（7+9 kVA） | [pdf:p6] [pdf:p9–p10] |
| Grid 1 机 | S_{gen,r}=1220 MW（原文单位），15/400 kV，H=4.7 s，S''_k=3.18 GVA，IEEEG1/EXST1/IEE2ST | [pdf:p6] |
| MMC 站 | MVDC：105 MVA（±100 MW/±30 MVar），400/60 kV，110 kV，n_SM=59（10% 冗余），u_SM=2.3 kV，C_SM=4.2 mF，L_arm=8.6 mH，R_arm=0.504 Ω；HVDC：1000 MVA，400/333 kV，640 kV，n_SM=280，C_SM=8.5 mF，L_arm=50 mH，R_arm=1.57 Ω（4.5 kV IGBT） | [pdf:p8] [pdf:p11] |
| DC-DC 站 | MV/HV：200 MW，640/110 kV，150 Hz，377/56 kV，U_SM=2 kV，n_SM=330/51, C_SM=0.93/6.8 mF；MV/MV：55 MW（10×5.5 MW ISOP，22×250 kW），110/1 kV，1 kHz，L_σ=3.7 mH | [pdf:p6–p7] |
| 电缆 | HVDC 铜 24.9/XLPE 18/铅 3/钢 5 mm（µ_r=10）；MVDC 铝 9.05/XLPE 5.5/铜 1.85/PVC 2.5 mm | [pdf:p5] |

| 工况 | 扰动与设定 | 核心响应 | 定位 |
|---|---|---|---|
| **1a** | Grid 1 负荷 100→150 MW；双 DC-DC 下垂零；VSM 一次调频关 | VSM 与等值机同步供惯量、PCC1 无跌落；局部振荡且 T1MV 滤波延时致直流/SM 振荡传 Grid 2，PRP 支撑复原 | [pdf:p17–p19] |
| **1b** | LPA 投切 6 MW 加热（3 s）；PV 20 MW，LabMMC 离线 | PRP 全额承担复原 φ_meas 与 50 Hz，PCC2 无跌落；Grid 1 不参与 | [pdf:p18] [pdf:p20] |
| **1c1** | HMI 调 LabMMC 0→3→6→3→0 MW；T2MV 下垂开；转发→BESS | PRP 快响后由 T2MV/BESS 转发，约 2 s 内复原 PRP，Grid 1 无扰 | [pdf:p21–p22] |
| **1c2** | 同 1c1，转发指 T1MV（Grid 1） | PRP 复原慢于 1c1（VSM 转矩滞后且 T2MV 下垂反向） | [pdf:p21–p23] |
| **1d** | Grid 1 负荷 60 MW，断机孤岛；VSM 一次调频开 | VSM 稳孤岛接 60 MW，PRP 经 MVDC 供能；T1MV 致直流振荡 | [pdf:p22–p24] |
| **2a** | t=0.5 s 闭锁 T2MV 成 Grid 2 孤岛；双 DC-DC 下垂开 | PRP 稳孤岛复频 50 Hz 无畸变；双 DC-DC 接替缺额 | [pdf:p24–p26] |
| **2b1** | Grid 2 孤岛（T2MV 闭锁）；20 MW PV 下约 1/4 s 投切 6 MW | PRP 反跳后复频；闭锁 T2MV 消开关函数 MMC 纹波 | [pdf:p26–p27] |

- **Table 8** [pdf:p28]：较 [28–30, 35, 66]，仅本文主攻异构、多端直流、稳定、互操作与孤岛（xx）含 PHiL（x），无大交流网（-）。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节 / 图表公式 | 回查要点 |
|---|---|---|
| [pdf:p1–p4] | 题名、Abstract、Sec. 1–2 | 元数据/DOI；GFM/MVDC/PHiL 综述与路线图 |
| [pdf:p5–p8] | Fig. 1–3、Eq. (1)、Tables 1–6 | 总拓扑/功率箭头、容量比、电缆、等值机、50/5 µs、DC-DC/MMC |
| [pdf:p9–p12] | Fig. 4–9、Sec. 2.5–3.3 | 下垂、RTDS–LPA/实物照；GFL MMC、MV/HV 与 3p-DAB 框图 |
| [pdf:p13–p16] | Eq. (2)–(5)、Fig. 10–14、Sec. 4 | 3p-DAB 式、PRP 框图/相量图；转发（f_c1 微差）；VSM 方程/框图 |
| [pdf:p17–p20] | Table 7、Sec. 5.1–5.2、Fig. 15–16 | 稳态表（核初值）；1a 振荡与 8 组波形；1b 6 组波形 |
| [pdf:p21–p23] | Sec. 5.3–5.5、Fig. 17–18 | 1c1（BESS 2 s）与 1c2（T1MV 较慢）对比波形 |
| [pdf:p24–p27] | Sec. 5.5–6.1、Fig. 19–21 | 1d 孤岛（子图 b 微差）、2a 闭锁 T2MV、2b1 无纹波波形 |
| [pdf:p28–p30] | Table 8、Sec. 6.1–7、声明 | HiL 对比表、局限与展望、结论、资助与利益冲突 |
| [pdf:p31–p36] | Nomenclature、Refs [1]–[77] | 符号表（p32 T_2/K_2 重印）与 77 条文献 |
