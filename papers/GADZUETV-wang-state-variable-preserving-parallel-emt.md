# A state-variable-preserving method for the efficient modelling of inverter-based resources in parallel EMT simulation

**作者**：Qiguo Wang, Jin Xu, Keyou Wang, Guojie Li, Zhenyuan Feng
**出处**：IET Generation, Transmission & Distribution（Vol. 19, e70013）
**年份**：2025
**DOI**：10.1049/gtd2.70013
**Zotero key**：GADZUETV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：集散式光伏电站聚合模型（AM）难反映站内故障与场网振荡，详细模型（DM）维数过高致仿真慢；支路切割/节点分裂法用于共母线多集群时关联变量达 $3n$ 维，串行开销大 [pdf:p1–p2 Sec. 1]、[pdf:p6–p7 Sec. 4]。

**方法机制**：
- **SVP 建模**：电容/电感梯形法离散，开关/二极管取二值电导（通 $10^6$、断 0）[pdf:p4 Sec. 3.1.2]。以 LCL 出口为外节点消去内部电压 $U_{in}$，以历史电流 $I_{hPV}$ 为状态构离散状态空间；耦合 Boost（P&O MPPT+双闭环 PI）与 VSC（$u_{dc}/Q$ 外环+$dq$ 解耦内环 PI）按前步状态更新开关，对外缩聚为单三相节点受控导纳 $D_{PV}$ 与历史电流源，拓扑矩阵预存 [pdf:p4–p6 Sec. 3, Fig. 3–4]。
- **节点撕裂与两层并行**：以 35 kV 公共母线电压 $U_p$（3 维）为关联变量构带边块对角方程；底层多线程并行更新各单元状态、开关、SVP 矩阵与电网/关联分区历史电流组 $Y_{kk},I_k$，串行舒尔补求 $U_p(t)$ 后，顶层并行求各分区电压并更新历史电流 [pdf:p6–p9 Sec. 4–5, Fig. 5–8]。

**精确边界**：
- **已验证范围**：集散式光伏电站（1–100 台 1 MW 单元，$k$=6 路 Boost）；30 单元故障与振荡、10/20 μs 主特征值及 CPU 离线加速 [pdf:p8–p11 Sec. 6]。
- **前置条件**：光伏模块参数一致且略连接损耗 [pdf:p3 Sec. 3.1.1]；理想二值开关且按前步更新 [pdf:p4–p5]；共母线多集群、预存矩阵及恰当步长 [pdf:p6–p8]、[pdf:p10–p11 Sec. 6.1.3]。
- **未涵盖/未报告**：未测风电/储能或多母线环网；未报线程数、并行库、DM 求解器、预存内存/初始化耗时、PI 参数、直流额定电压、集电线/电网阻抗、精度步长及 `<3%` 误差范数；1 s 耗时 7.778–328.594 s，未涉实时仿真或集群/GPU [pdf:p9 Sec. 6.1.1]、[pdf:p11–p12 Sec. 6.2, 7, Table 1, A1]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 阵列伏安：$i_{array}=N_p i_{ph}-N_p i_s(e^{\frac{q}{AkT}(\frac{u_{array}}{N_s}+\frac{i_{array}R_s}{N_p})}-1)-\frac{N_p}{R_{sh}}(\frac{u_{array}}{N_s}+\frac{i_{array}R_s}{N_p})$（$N_s,N_p$ 串并联数）[pdf:p4 Eq. (1)]。
- SVP 状态空间：联立 $Y_{in}U_{in}=I_{inj}-M_{h-in}^T I_{hPV}+Y_{o-in}^T U_{PV}$、历史电流式（$K=\mathrm{diag}(-I_{N_C},I_{N_L})$）与端口式消去 $U_{in}$ 得 $I_{hPV}(t)=A_{PV}I_{hPV}(t-\Delta t)+B_{PV}U_{PV}(t-\Delta t)+E_{PV}I_{inj}(t-\Delta t)$ 与 $I_{PV}(t)=C_{PV}I_{hPV}(t)+D_{PV}U_{PV}(t)+F_{PV}I_{inj}(t)$，其中 $A_{PV}=K-2Y_{h-in}Y_{in}^{-1}(t-\Delta t)M_{h-in}^T$、$B_{PV}=2Y_{h-in}Y_{in}^{-1}(t-\Delta t)Y_{o-in}^T+2Y_{h-PV}$、$E_{PV}=2Y_{h-in}Y_{in}^{-1}(t-\Delta t)$、$C_{PV}=-Y_{o-in}Y_{in}^{-1}(t)M_{h-in}^T-M_{h-PV}^T$、$D_{PV}=Y_{o-in}Y_{in}^{-1}(t)Y_{o-in}^T-Y_{o-PV}$、$F_{PV}=Y_{o-in}Y_{in}^{-1}(t)$ [pdf:p4–p5 Eq. (2)–(7)]。
- 开关更新：Boost/VSC 双闭环 PI 离散得 $Y_{sw-B}(t)=f_{sw-B}(u_{array},i_{array})_{t-\Delta t}$、$Y_{sw-I}(t)=f_{sw-I}(u_{dc},Q,u_{dq},i_{dq})_{t-\Delta t}$ [pdf:p5 Eq. (8)–(11)]。
- 节点撕裂：$U_p=(Y_{pp}-Y_{pg}Y_{gg}^{-1}Y_{gp}-\sum_{k=1}^n Y_{pk}Y_{kk}^{-1}Y_{kp})^{-1}(I_p-Y_{pg}Y_{gg}^{-1}I_g-\sum_{k=1}^n Y_{pk}Y_{kk}^{-1}I_k)$，$U_k=Y_{kk}^{-1}(I_k-Y_{kp}U_p)$（$k=g,1,\dots,n$）[pdf:p7 Eq. (12)–(14)]。

**实验配置**：$n$ 集群并 35 kV 母线经 35/220 kV 主变（$R$=0.001, $X$=0.1 p.u.）接网；每集群 $m$ 台 1 MW 单元（$k$ 路阵列/Boost+共 $C_{dc}$+两电平 VSC+星形接地 LCL）经 0.315/35 kV 箱变（$R$=0.001, $X$=0.15 p.u.）与 <500 m 集电线相连；Table A1：1200 W/m²、25 °C，直流 $C_f$=10 mF、$L_b$=2 mH、$C_{dc}$=10 mF，LCL $L_{1-3}$=2 mH、$C_{1-3}$=0.1 mF、$L_{4-6}$=0.5 mH [pdf:p3 Fig. 1–2]、[pdf:p9 Fig. 9]、[pdf:p12 Table A1]。CPU：i7-12700H；精度（$n$=3,$m$=10,$k$=6、5 kHz）：0.8 s 集群 1 单元 2 出口 40 ms 三相接地故障（对 PSCAD DM）及 0.5 s 集群 1 单元 1 电压外环增益 1→10 振荡（对 DM、Ref. 31 AM）；效率在 C++ 用 Windows 计时（10 μs、1 s）[pdf:p8–p9 Sec. 6]、[pdf:p11 Sec. 6.2]。

**核心量化表**（表 1 引自 Table 1，10 μs、1 s、$k$=6；1 为 $n$=1,$m$=1，10–100 为 $n$=10,$m$=1,2,5,10 [pdf:p11 Table 1]）：

|PV number|DM time (s)|SVP Partitions|SVP Time (s)|Speedup ratio|
|---|---:|---:|---:|---:|
|1|12.146|2|7.778|1.56|
|10|1035.756|11|38.342|27.01|
|20|3432.948|11|62.863|54.61|
|50|13,367.593|11|134.287|99.55|
|100|47,851.882|11|328.594|145.63|

|验证项|条件/观测量|定量结果|来源|
|---|---|---|---|
|站内故障|$V_c,V_{dc2},P_2$|SVP 对 DM 相对误差 <3%（AM 未单列）|[pdf:p9–p10 Fig. 10]|
|次同步振荡|35 kV $V_c$ FFT|SVP/DM 均 0.17 p.u.（30.0 Hz）；AM 为 0.13 p.u.（30.1 Hz）|[pdf:p10 Fig. 11b]|
|主特征值|10/20 μs 局部域|10 μs：Re 0.9987462–0.9987464，Im (5.036–5.038)×10⁻³；20 μs：Re 0.9999924–0.9999927，Im (6.235–6.236)×10⁻⁴|[pdf:p10–p11 Fig. 12]|

**原稿口径微差**：(1) 符号：Fig. 2 用 $C_{fdc},L_{f1},C_f,L_{f2},u_{pv},i_{pv}$，Eq. (1)/(8) 与 Fig. 3 用 $u_{array},i_{array}$，Table A1 直流标 $C_f,C_{dc}$、LCL 标 $L_{1-3},C_{1-3},L_{4-6}$ [pdf:p3–p5]、[pdf:p12 Table A1]；(2) DM：Sec. 6.1.1 称基于 PSCAD，Sec. 6.2 称与 SVP 同在 C++ 测时 [pdf:p9 Sec. 6.1.1]、[pdf:p11 Sec. 6.2]；(3) 分区数：Table 1 的 2/11 为 $n$ 集群+电网侧，不含串行母线 [pdf:p8 Fig. 7]、[pdf:p11 Table 1]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. 1|题名、作者、DOI、资助与引言|元数据与动机|
|[pdf:p2]|Sec. 1–2|解耦综述、贡献、结构与背景|解耦法归类|
|[pdf:p3]|Fig. 1–2|场站层级与单元电路详图|拓扑与符号|
|[pdf:p4]|Eq. (1)–(6)|伏安、内部/状态/输出与 SVP 式|电导与关联阵|
|[pdf:p5]|Eq. (7)–(11), Fig. 3|SVP 系数阵与控制框图|时标与极性|
|[pdf:p6]|Fig. 4–6|单元/全站 SVP 与公共节点|受控源与分区|
|[pdf:p7]|Eq. (12)–(14)|彩色分块撕裂与并行式|分块与 3 vs $3n$|
|[pdf:p8]|Fig. 7, Sec. 6|求解流程图与 CPU 平台|步序与预存|
|[pdf:p9]|Fig. 8–9, Sec. 6.1|两层并行架构、拓扑与工况|分层与扰动|
|[pdf:p10]|Fig. 10–12|故障/振荡/FFT 与特征值图|波形与特征值|
|[pdf:p11]|Table 1, Sec. 6.2–7|耗时加速比表、效率与结论|Table 1 与局限|
|[pdf:p12]|Refs., Table A1|参考文献与电气参数附录|Table A1 引文|
