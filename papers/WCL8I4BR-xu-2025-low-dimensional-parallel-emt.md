# Low-Dimensional Equivalent Models and Multithreading-Based Parallel EMT Simulation Method for Multi-Converter Systems

**作者**：Mingwang Xu, Wei Gu, Yang Cao, Shuaixian Chen, Fei Zhang, Wei Liu
**出处**：IEEE Transactions on Energy Conversion, Vol. 40, No. 1, pp. 437–452
**年份**：2025
**DOI**：10.1109/TEC.2024.3422080
**Zotero key**：WCL8I4BR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：多 VSC 交流并联使导纳矩阵高维时变，制约 EMT 效率；直流侧含并联（HVDC/风电）与独立（PVPS）两类构型，需兼顾内外部特性与并行的低维等效模型 [pdf:p1–p2 Sec. I]。
- **方法机制**：① **半隐式混合积分解耦**：拆对角/非对角块分施梯形与中点积分，滤波器电感电流与电容电压差 Δt/2 交替求解，无需 LIM 附加参数即解耦 VSC 与电网 [pdf:p3]；② **2L-VSC 3 节点等效**：12 节点按相拆 6 节点，Ward/NEM 消内节点 4–6 后三相合成 3 节点 [pdf:p4–p5]；③ **多 VSC 与网侧等效**：直流并联合 2 直流端（共地），直流独立 n 台缩至 2n+1 节点；并联变压器聚 4 节点 [pdf:p7–p8]；④ **并行求解**：历史源由上一拍更新，内节点 4–9 借步长间无突变近似由上一拍外节点电压与三相电流反算，打破 NEM 串行依赖，用 OpenMP 联立外网 [pdf:p6–p9]。
- **精确边界**：*已验证*——单相 2L-VSC 稳定域 [pdf:p4]；样机与 SEM 对比 [pdf:p9–p10]；100 MW PVPS 下 DM/SEM/PEM 精度与效率 [pdf:p10–p14]；改进 IEEE 118 节点 SEM/DM 精度 [pdf:p14–p15]。*显式前提*——并行式 (24)–(26) 忽略封锁态（S_k∈{0,1}）并假定步长间无突变，封锁算例仅测 DM/SEM、未报 PEM [pdf:p6]，[pdf:p11]；变压器等效忽略损耗与饱和 [pdf:p7]；低单元数可致 T_p>T_s，线程宜不超物理核数 [pdf:p9]，[pdf:p14]。*未涵盖/未报告*——仅限 2L-VSC（未涉 NPC/MMC/PET）[pdf:p4–p7]；直流并联无算例 [pdf:p7]；118 节点未报耗时与加速比 [pdf:p14–p15]；全为 PC 离线仿真 [pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 解耦：ẋ=Ax+Bu 拆对角 D_i 与非对角 A_β,ij，得 x_i^(n+1)=η_i x_i^n+λ_i f_i(x_j^(n+1/2),u_i^(n+1/2))（η_i=(2E+D_iΔt)^(-1)(2E-D_iΔt)，λ_i=(2E+D_iΔt)^(-1)）；滤波器半步交替 i_gm^(n+1)=i_gm^n+(Δt/L_gm)(u_Cm^(n+1/2)-u_gm^(n+1/2))，u_Cm^(n+1/2)=u_Cm^(n-1/2)+(Δt/C_m)(i_Lm^n-i_gm^n) [pdf:p3 Eq. (1)–(7)]。
- 稳定与等效：[u_C1,i_L,u_C2]^T 梯形离散阵 A=(E-ΔtG/2)^(-1)(ΔtG/2+E)，稳定条件 ρ(A)<1 [pdf:p3–p4 Eq. (8)–(11)]；消内节点得 G_o U_o=J_s+I_o（G_o=G_11-G_12 G_22^(-1) G_21，J_s=J_o-G_12 G_22^(-1) J_i），三相合成 G_12=3g_12-2g_C1、G_13=3g_13、G_23=3g_23、J_12=j_12，J_13/J_23 按三相累加 [pdf:p5 Eq. (12)–(20)]。
- 并行与网侧：I_h(t+Δt)=βI_h(t)+(α+β)Y_b U_b(t)；U_4–6/7–9(t+Δt)≈S_1/S_2[U_1(t)-U_2(t),i_a,i_b,i_c]^T（含 S_a,b,c,r_sw,g_r）[pdf:p6–p7 Eq. (21)–(26)]；N 台变压器 j_T_his(t+Δt)=2G_T v_T(t)+j_T_his(t)，聚为 G_eq=ΣG_eq,k、J_eq=ΣJ_eq,k [pdf:p7–p8 Eq. (27)–(31)]；PSF=T_s/T_p=(T_0+N_PM T_PM)/(T_0+N_PM T_PM/N_thread+T_cost) [pdf:p9 Eq. (32)–(34)]。

**实验配置**：
- **环境**：VS 2022 + Intel oneAPI（Fortran/OpenMP 3 并行区）+ PSCAD/EMTDC，i5-12600K（3.7 GHz）/16 GB；对比 DM、[32]、SEM、无解耦 SR3、1–12 线程 PEM [pdf:p8–p9]，[pdf:p11]。
- **样机**：30/100 V 直流、2L-VSC（1360 μF/5 kHz）、LCL（5 mH/10 μF/0.1 mH）、20 Ω 负载、imperix 与示波器，V/F PI 1/1、1/10 [pdf:p9 Table II]。
- **PVPS 与 118 节点**：10×10 台 1 MW PVPU（PV 120×35 组件/60×4 电池、1000 W/m²/25 °C → Boost 1/0.005 → VSC 2 kHz/3500 μF/1 mH、P/Q 20/2、15/1.59 → 变 0.1/0.15、0.001 p.u. → 线 2 mH/0.06 H、0.4/0.7 Ω）；精度 10 μs/3 s（0.4 s 交流接地、1.0 s 群 1 直流短路、1.5 s 群 1–3 脱网 30 MW、2.5 s 出口接地，另测光照 1000→1200→800 W/m²、0.2 s 解锁与 50 μs）；效率 10 μs/1 s [pdf:p10–p11 Table III]。118 节点 PVPS 260+j122.74 MVA，0.6 s 节点 34 接地 0.02 s/1 Ω [pdf:p14–p15]。

**表 1：单相稳定域（Table I）** [pdf:p4 Table I]

|G_r/Ω|L/mH|C_1/μF|C_2/μF|Δt/ms|max(abs(eig(A)))|
|---|---|---|---|---|---|
|1~100|1|1000|30|0~500|<1|
|1|0.1~20|1000|30|0~654|<1|
|1|1|100~5000|30|0~518|<1|
|1|1|1000|5~500|0~702|<1|

**表 2：核心量化结果**（余项原图未单列，不估读）

|场景|对比|核心指标|定位|
|---|---|---|---|
|样机电压|实测 vs. SEM（50 Hz）|39.01 V vs. 40.02 V（峰峰值误差 2.52%）；低压组 15 V|[pdf:p10]|
|PVPS MRE|SEM/PEM vs. DM（10/50 μs）|启动/接地/稳态 P,E_a1,I_a2 误差（启动最大、步长增误差增）|[pdf:p13]|
|串行 SR1|SEM vs. DM/[32]（1 s）|100 台加速 >80 倍（正文亦述 80 倍），全规模 SR1>SR2|[pdf:p11]，[pdf:p13]|
|解耦/降维|SR1 vs. 无解耦 SR3|全规模 SR1>SR3；>27 台解耦主导，≤27 台降维主导|[pdf:p14–p15]|
|并行 PSF|PEM（1–12 线程）vs. SEM|100 台二次加速 2–3 倍，6 线程达峰；小规模 T_p>T_s|[pdf:p14–p15]|
|IEEE 118|SEM vs. DM（节点 34）|MRE：P_34 0.4%、U_a34 0.22%、U_a19 0.3%、P_19 0.9%、U_a36 0.3%、P_40 1.8%|[pdf:p14–p15]|

- **原稿口径注记**：① g_r 定义电导且 Eq. (10) 写 -1/(g_r L)，算例（0.5/1 Ω）与 Table I 印 Ω [pdf:p4]；② Eq. (12) 左上 (2,1) 印 +g_C1、Eq. (13) 印 g_s4=g_1+g_1+g_4、g_s5=g_1+g_L1 [pdf:p5]，Eq. (29) 中 Γ 末项印 -L_m/N_T² 且称 G_T 行列式 [pdf:p8]，Table III 印 `VSC inter-loop` [pdf:p11]；③ Fig. 26 图例印 `SR1/SR3`，右轴与正文作 `SR3/SR1` [pdf:p14]；④ 摘要/结论写“more than 80 times”，正文写“80 times” [pdf:p1]，[pdf:p11]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. I|元数据、摘要与综述|核题录与摘要|
|[pdf:p2]|Sec. I-B–C|综述、缺口与贡献|查方法界定|
|[pdf:p3]|Fig. 1–2, Eq. 1–8|解耦拓扑与半步积分|核切分与时序|
|[pdf:p4]|Fig. 3–5, Table I|单相电路、表 I、12 节点|核表 I 与节点号|
|[pdf:p5]|Fig. 6–7, Eq. 12–20|6 节点与 3 节点等效|核 Eq. 12–13|
|[pdf:p6]|Fig. 8–9, Eq. 21–24|并行框图与更新式|看并行数据流|
|[pdf:p7]|Fig. 10–11, Eq. 25, 27|S_1/S_2、直流等效、缩减|核 S_1/S_2 与曲线|
|[pdf:p8]|Fig. 12–13, Eq. 28–31|多变等效与 OpenMP|核 4 节点与 Eq. 29|
|[pdf:p9]|Fig. 14–15, Table II|三并行区、样机、表 II|查并行区与参数|
|[pdf:p10]|Fig. 16–19|样机波形与 PVPS 拓扑|比波形与架构|
|[pdf:p11]|Sec. VI-B, Table III|表 III、故障与效率|核参数与故障点|
|[pdf:p12]|Fig. 20|PVPS 六组故障波形|核暂态重合度|
|[pdf:p13]|Fig. 21–25|MRE、光照/封锁、耗时|看 MRE 与耗时|
|[pdf:p14]|Fig. 26–29|解耦/降维、PSF、节点 34|核 Fig. 26 与 6 线程|
|[pdf:p15]|Sec. VII, Fig. 30, Refs.|节点 19/36/40 MRE、结论|核实印 MRE|
|[pdf:p16]|Refs. 18–36, Bios|文献 18–36 与履历|追 [32]、[34]–[36]|
