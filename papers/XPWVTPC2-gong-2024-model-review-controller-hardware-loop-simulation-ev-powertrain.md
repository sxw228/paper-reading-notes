# A Model Review for Controller-Hardware-in-the-Loop Simulation in EV Powertrain Application

**作者**：Wenming Gong, Chen Liu, Xiaobin Zhao, and Shukai Xu
**出处**：IEEE Transactions on Transportation Electrification, vol. 10, no. 1, pp. 925–937, Mar. 2024
**年份**：2024
**DOI**：10.1109/TTE.2023.3290999
**Zotero key**：XPWVTPC2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

本文综述 EV 动力总成 CHIL 建模，针对商用 DRTS（Typhoon、Opal-RT、Speedgoat、RTDS）依赖封闭库、难适配高功率高频定制需求的问题，按接口与动力总成两主线归纳方法、案例与趋势 [pdf:p1 Abstract, Sec. I]。

- **接口与动力总成**：控制器与 DRTS 经 DAC、ADC 与 I/O 闭环交互，响应 $T_{CHIL}$ 含输入、计算（PWM 重构与求解）和输出 [pdf:p1–p2 Sec. II, Fig. 1–2]。异步采样致步内开关事件，CPU/DSP 用插值外推补偿但步长难 <1 μs，FPGA 达 >50 MHz I/O 采样、<500 ns 计算与 CPU-FPGA 混仿 [pdf:p2–p3 Sec. II-B, Fig. 3]。FPGA 变流器含 Updater、Keeper、双精度乘加器与 Output Selector [pdf:p3 Sec. III-A, Fig. 4]：系统级 $2^N$ 拓扑分存储法（受内存限，ADC 有参数敏感与虚拟损耗振荡）与在线求逆法（耗 DSP48s 且除法慢）[pdf:p3–p4 Sec. III-A1]；器件级 IGBT 一步延迟借预测分区或预计算导纳消除 [pdf:p4–p5 Sec. III-A2]。ESS 含 PEMFC（ECM 与受刚性、CFD 制约的 0–3D 模型）及锂电 RC ECM [pdf:p5–p6 Sec. III-B, Fig. 5–6]；电机含 IM、PMSM 与 SRM [pdf:p6–p7 Sec. III-C, Fig. 7]。展望含四场耦合、AI 代理（[82] FFNN 5 ns）、实时 FI-PHM 与数字孪生 [pdf:p9–p10 Sec. IV-B, Fig. 9–11]。
- **精确边界**：纯综述，无自研实测 [pdf:p1 Abstract]。前提：$T_{CHIL}\le 0.01 T_{s\_control}$ [pdf:p2 Eq. (1)]；d-q 假定三相平衡 [pdf:p6 Sec. III-C1]；PMSM 2-D 假定磁链正弦 [pdf:p7 Sec. III-C2]；多物理场燃料电池与开关瞬态罕见接入实体控制器闭环 [pdf:p8 Sec. IV-A]。未报告：FPGA/IGBT 定量资源（LUT、FF、BRAM、DSP48）与统一误差表；MHz 级 WBG 需 <100 ns 且现平台难适配 [pdf:p4 Sec. III-A1]、[pdf:p8 Sec. IV-A]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**（无原创实验台，数据均汇总自文献 [pdf:p1–p10]）：
- $T_{CHIL}\le 0.01 T_{s\_control}$，$T_{Cal}=T_{CHIL}-T_{Input}-T_{Output}$ [pdf:p2 Eq. (1)–(2)]。
- 锂电：$R_0,E_m,R_n,C_n=f(SOC,T)$，$C_{batt}=f(T)$；$V_T=E_m-I_{batt}R_0-\sum_1^n V_n$，$V_n=\int_0^t(\frac{I_{batt}}{C_n}-\frac{V_n}{R_n C_n})dt$，$V_{out}=N_S V_T$，$SOC=-\frac{1}{C_{batt}}\int_0^t I_{batt}dt$ [pdf:p6 Eq. (3)–(9)]。
- PMSM：$[L]\frac{dI_{abc}}{dt}=V_{abc}-\frac{d\psi_{abc}}{dx}-RI_{abc}$（故障加 $R_f,v_f$）；$i_d,i_q=f,g(\psi_d,\psi_q,\theta_r)$，$T_e=1.5P[\psi_d i_q-\psi_q i_d]$ [pdf:p7 Eq. (10)–(12)]。

**表 1：FPGA 系统级电路模型（原 Table I；资源误差未单列）** [pdf:p4 Table I]

|Ref.|Switch|Solver|Step|Matrix|DRTS|
|---|---|---|---|---|---|
|[26]|ISM|BF, TR|<1 μs|Storage|Typhoon|
|[27]|R_on/R_off|BF|<1 μs|Storage|Opal-RT|
|[30]|G-ADC|BF|2 μs|Storage|NI-PXIe|
|[31]|L/C-ADC|BF|<1 μs|Storage|Opal-RT|
|[32]|R_ON/R_OFF|BF|750 ns|Gauss-Jordan|Opal-RT|
|[13]|R_ON/R_OFF-C_sw|BF|<500 ns|Gauss-Seidel|Opal-RT|
|[35]|ISF|FE|>50 ns|Cholesky|NI-PXIe|
|[36]|ISM|FE|>36 ns|SWM|Virtex-7|

**表 2：FPGA IGBT 模型（原 Table II；[37]、5 ns [40] 未单列）** [pdf:p4 Sec. III-A2]、[pdf:p5 Table II]

|Ref.|Time|Acc./Comp.|Tail/RR/Ls/Rg|
|---|---|---|---|
|[38]|5 μs|High/High|Y/N/N/Y|
|[39]|1 μs|High/High|Y/Y/Y/Y|
|[41]|500 ns|Med./Med.|Y/Y/N/Y|
|[42]|12.5 ns|Low/Low|Y/Y/Y/Y|
|[43]|12.5 ns|Low/Low|Y/Y/N/Y|
|[44]|25 ns|Low/Low|Y/N/Y/Y|
|[45]|200 ns|Med./Med.|Y/Y/N/N|

**表 3：ESS、电机、CHIL 与步长（原 Table III–V、Fig. 8；电机无平台列）** [pdf:p6–p8 Table III–V, Fig. 8]

|域|Ref.|模型、求解器与平台|Time-Step|
|---|---|---|---|
|燃料电池|[24][53]–[58]|ECM、0D–2D（NI、dSPACE、Opal-RT、FEMLAB；Trap.、RK4、Euler、DP5、Mid.、TR-BDF）|500 μs; 10, 5, 2, 5 ms|
|电机|[64][65]; [67][69][70]; [74]|IM(dq+LuT, 3-ph); PMSM(2-D dq); SRM(LuT)|200 ns, 100 μs; 150 ns, 10, 1 μs; 15 μs|
|CHIL|Table V(10 例)|Typhoon[9]; dSPACE[10][16][83]; NI[24][81][82]; Opal-RT[67][79][80]|未单列|
|谱系|Fig. 8|电池; 电网与电机; 软开关; IGBT(高、低功); WBG|0.3–10 ms; 200–50 μs; <750 ns; 0.5–1, <0.5 μs; <100 ns|

**原稿口径微差**：① 端口 ADC 误展 associated discrete circuit；Fig. 2(a) 含 Idle，Eq. (2) 未列 [pdf:p2 Sec. II, Fig. 2]。② Sec. III-A1 误引 Table II（实指 I）；Table I [27] 印 R_on/R_off（文称 ADC），[35][36] 文 50/36 ns 表印 >50/>36 ns [pdf:p3–p4 Sec. III-A1, Table I]。③ Fig. 5(b) 绘 O^2- 且 [56][58] 实题 SOFC，归 PEMFC [pdf:p5–p6 Fig. 5, Table III]、[pdf:p12 Ref. 56, 58]。④ Eq. (8)–(9) N_p 未入式、N_S 称 RC 对数且缺初值；Eq. (10) 印 $d\psi_{abc}/dx$ 且称 $[L]^{-1}$ 为电感阵；Fig. 7(a) 印 qaxls/daxls 且 d/q 交叉；Table IV [74] 标 LuT（文称 MEC）[pdf:p6 Eq. (8)–(9)]、[pdf:p7 Fig. 7, Eq. (10), Table IV]。⑤ Sec. IV-A 称 Fig. 8 对 Table IV（实指 V）；Table V [79]–[83] 与 [76]–[80] 顺延偏 3 位，[67] 实题双 PMSM 表印 IM [pdf:p8 Sec. IV-A, Table V]、[pdf:p12 Ref. 67, 76–83]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. I–II|题名、作者、DOI|元数据与 DRTS 名录|
|[pdf:p2]|Fig. 1–3, Eq. (1)–(2)|信号流、时序、开关误差|T_CHIL 四段与误差面积|
|[pdf:p3]|Fig. 4, Sec. II-B, III-A1|FPGA 框图与存储法|三单元数据流与 ADC|
|[pdf:p4]|Table I, Sec. III-A1–A2|电路表与求逆法|Table I 原格与错引|
|[pdf:p5]|Table II, Fig. 5, Sec. III-B1|IGBT 表、PEMFC 图|Table II 与 Fig. 5(b)|
|[pdf:p6]|Table III, Fig. 6, Eq. (3)–(9)|燃料电池表、锂电 ECM|Table III 与 Eq. (8)–(9)|
|[pdf:p7]|Fig. 7, Table IV, Eq. (10)–(12)|IM、PMSM 与电机表|Fig. 7、Eq. (10) 与表 IV|
|[pdf:p8]|Table V, Fig. 8, Sec. IV-A|CHIL 案例与步长图|Table V、Fig. 8 与偏移|
|[pdf:p9]|Fig. 9–10, Sec. IV-B1–B2|四场耦合、FI 与 AI|Fig. 9 与 Fig. 10 架构|
|[pdf:p10]|Fig. 11, Sec. IV-B3, V, Ref. 1–9|数字孪生与结论|Fig. 11 离线、实时映射|
|[pdf:p11–p13]|Ref. 10–88, 作者简介|书目与 4 位作者|表 I–V 偏移与尾页 937|
