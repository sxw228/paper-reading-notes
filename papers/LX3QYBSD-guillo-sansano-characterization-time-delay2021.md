# Characterization of Time Delay in Power Hardware in the Loop Setups

**作者**：Efren Guillo-Sansano, Mazheruddin H. Syed, Andrew J. Roscoe, Graeme M. Burt, Federico Coffele
**出处**：IEEE Transactions on Industrial Electronics, Vol. 68, No. 3, pp. 2703–2713
**年份**：2021
**DOI**：10.1109/TIE.2020.2972454
**Zotero key**：LX3QYBSD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：PHIL 环路总时延 T_d 影响稳定性及 PCC 功率因数与谐波相位精度 [pdf:p1–p2 Sec. I]。既有研究常视 T_d 为常数；本文揭示多离散步长环节（DRTS 与开关型 PI）仅在步长起点更新输入，使总时延逐周期跳变（时延可变性），导致稳定边界误判及类噪声振荡 [pdf:p1 Abstract]、[pdf:p4–p6 Sec. III–IV]。
- **方法机制**：① 按 DRTS、模拟/数字通信、开关型 PI 及滤波分项建模 [pdf:p3–p4 Sec. II]；② 建 DRTS/PI 双外环时延，以 ceil(·) 求等待下步长的可变时延，用 [T_dmin,T_dmax,n] 表征区间与跳变步数 [pdf:p4–p5 Sec. III]；③ 在 ITM 连续时间环路用 Nyquist 与时域仿真演示振荡/失稳，提出降时延路径、低通滤波缓解及零等待/PCC 恒定时延消除条件 [pdf:p5–p7 Sec. IV]；④ 经 GPS 光纤直返（Case A）和阻性 ITM-PHIL（Case B）实测验证 [pdf:p7–p10 Sec. V]。
- **精确边界**：已验证 DRTS+开关型背靠背 PI（光纤）的 Case A（11 档）、Case B（阻性 HUT、8 档）实测与阻性 ITM 仿真 [pdf:p5–p6 Sec. IV-A–B]、[pdf:p8–p10 Sec. V]。前提：仅详析开关型 PI（线性功放仅述 ns 响应与高功率成本/损耗限制）[pdf:p4 Sec. II-C]、[pdf:p7 Sec. IV-C2]；稳定性假设线性化、Thevenin 等效与连续时间近似 [pdf:p5 Sec. IV-A]；Case B 依赖阻性零相移，取半周期 [-0.9,0.9] pu [pdf:p9 Sec. V-B]；握手时延逐案辨识 [pdf:p8 Sec. V-A]。未报 DRTS/PI 型号、额定功率、原开关频率与 Case B 基波频率/电压；未实测模拟接口、非阻性/非线性 HUT、非 ITM 算法及滤波缓解；无同步在线辨识与概率补偿留作未来工作 [pdf:p7–p10 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**
- **常规分项** [pdf:p3–p4 Eq. (1)–(9)]：T_DRTS=τ_sDRTS+τ_coupling；T_Acom 含 DAC/ADC/滤波/τ_meas；T_Dcom=2(τ_fiber+τ_algorithm)+τ_meas（FF 无 τ_meas）；T_PISw≈2τ_sPI；T_d=T_DRTS+T_com+T_PI+T_other。
- **可变性表征** [pdf:p4–p5 Eq. (10)–(21)]：T_loopDRTS=T_com+T_varPI+T_PI，T_loopPI=T_com+T_varDRTS+T_DRTS（T_com=T_comFF+T_comFB）；原印 T_varDRTS=T_DRTS·ceil(T_loopDRTS/τ_sDRTS)-T_loopDRTS、T_varPI=T_PI·ceil(T_loopPI/τ_sPI)-T_loopPI（范围 [0,τ_sDRTS]/[0,τ_sPI]）；T_d=T_fixed+T_varPI+T_varDRTS；n=ceil(T_dmax/T_DRTS)-ceil(T_dmin/T_DRTS)，表征 [T_dmin,T_dmax,n]。
- **稳定性、消除与握手** [pdf:p5–p8 Eq. (22)–(32)]：H_OL(s)=e^(-sT_d)·e^(-sT_PI)·[ω_n²/(s²+2ζω_n s+ω_n²)]·(Z_DRTS/Z_HUT) [pdf:p5–p6 Eq. (22)–(26)]；零等待 m_1·T_PI=T_DRTS+T_com、m_2·T_DRTS=T_PI+T_com（m_1/m_2 为对应 ceil）[pdf:p7 Eq. (27)–(30)]；PCC 恒定时延 ceil(T_loopDRTS/τ_sDRTS)=K (∀T_varPI∈[0,τ_sPI])[pdf:p7 Eq. (31)]；握手 τ_algorithm=max(τ_sPI-τ_sDRTS,0) [pdf:p8 Eq. (32)]。

**仿真、实物与工程量级**
- 时序例 T_DRTS=50、T_comFF=T_comFB=12、T_PI=60 μs，4 周期 150/200 μs 交替，即 [150,200,1] [pdf:p5 Fig. 3]。ITM 仿真（Z_HUT=1.005、Z_DRTS=1 pu，ζ=0.63，ω_n=6523.28 rad/s，T_d=[450,650,4] μs）：Nyquist 示 450/550 μs 稳定、650 μs 失稳；时域 0–2 s 每 300 μs 在 450–550 μs 跳变引发振荡，t=2 s 切 550 μs 止振，t=2.1 s 切 650 μs 失稳 [pdf:p5–p6 Fig. 4–6]。
- 实物：DRTS+双更新率背靠背 PI（τ_sPI=66.667 μs/15 kHz）+光纤（τ_fiber=2 μs）。Case A（GPS 直返，T_PI=τ_sPI，T_DRTS=τ_sDRTS）11 档；Case B（阻性箱 Z_HUT=15.87、Z_DRTS=0.066 Ω/相，ITM，PI 回传，T_PI=2τ_sPI）8 档，等幅测距箱体作实测区间 [pdf:p7–p9 Fig. 7–10]。参考：DRTS 1–200 μs（FPGA 亚微秒）；变流器 3–20 kHz（20 较 3 kHz 降 283.33 μs）；ADC/DAC 10–100 μs vs. <300 m 光纤 <1 μs；外部量测省 ≥1 步长（3 kHz 省 333.33 μs）[pdf:p3 Sec. II-A]、[pdf:p7 Sec. IV-C]。

**核心量化表**

表 1：Case A 理论时延（τ_sPI=66.667 μs；全 11 档实测一致）[pdf:p8 Table I]

|T_DRTS[μs]|T_PI[μs]|T_Dcom[μs]|Conv.[μs]|Proposed[μs,μs,-]|
|---:|---:|---:|---:|---|
|10|66.667|58.667|135.334|[140,210,7]|
|20|66.667|48.667|135.334|[140,240,4]|
|30|66.667|38.667|135.334|[150,210,2]|
|40|66.667|28.667|135.334|[160,240,2]|
|50|66.667|18.667|135.334|[150,250,2]|
|60|66.667|8.667|135.334|[180,240,1]|
|80|66.667|4|150.667|[160,240,1]|
|100|66.667|4|170.667|[200,300,1]|
|120|66.667|4|190.667|[240,360,1]|
|150|66.667|4|210.667|[300,300,0]|
|200|66.667|4|260.667|[400,400,0]|

表 2：Case B 数字通信 PHIL 对比（τ_sPI=66.667 μs，T_PI=2τ_sPI）[pdf:p9 Table II]

|τ_sDRTS[μs]|Theoretical[μs,μs,-]|Experimental[μs,μs,-]|
|---:|---|---|
|30|[210,270,2]|[180,270,3]|
|40|[240,280,1]|[200,280,2]|
|60|[240,300,1]|[240,300,1]|
|80|[240,320,1]|[240,320,1]|
|100|[300,400,1]|[300,400,1]|
|120|[360,360,0]|[360,480,1]|
|150|[300,450,1]|[450,600,1]|
|200|[400,600,1]|[400,600,1]|

- **偏差与口径注记**：Case B 恒定时延理论步长 68 μs（容差 ≤1 μs）与 102–121 μs（120 μs 容差 ≤2 μs，实测仍变）；30/40 μs 下界少 1 步长归因 PI slack time 提前回传 [pdf:p9–p10 Sec. V-B]。原稿微差：① Eq. (12)–(13) 前乘实印 T_DRTS/T_PI，分母与区间记 τ_sDRTS/τ_sPI [pdf:p4 Eq. (12)–(13)]；② Table I 20 μs 印 `[140,240,4]`，正文述 Fig. 8 写 `n=5` [pdf:p8 Table I, Fig. 8]；③ Table I 10–60 μs 行 T_Dcom=(τ_sPI-τ_sDRTS)+2 μs，≥80 μs 为 4 μs [pdf:p8 Table I, Eq. (32)]；④ Sec. V-B 末段引 `(19)` 实为 Eq. (31) [pdf:p7 Eq. (31)]、[pdf:p10 Sec. V-B]；⑤ Eq. (24)–(26) 中 H_delay 与 H_PI 同含指数项，算例未单列 T_PI [pdf:p5–p6 Eq. (24)–(26)]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|题录、Abstract、Nomenclature|作者、DOI、ERIGRID、符号表|题录与 T/τ 定义|
|[pdf:p2]|Nomenclature、Sec. I、Fig. 1|传递函数；PHIL 时延分布图|DAC/ADC/Filter/CT 路径|
|[pdf:p3]|Sec. I–II-B、Eq. (1)–(7)|贡献；DRTS 与通信分项式|模拟/数字通信式|
|[pdf:p4]|Sec. II-C–III、Fig. 2、Eq. (8)–(20)|开关 PI；双外环与可变式|双环与 Eq. (12)–(13)|
|[pdf:p5]|Sec. III–IV-A、Fig. 3–4、Eq. (21)–(25)|4 周期时序；ITM 框图|等待累加与信号流|
|[pdf:p6]|Sec. IV-A–C2、Fig. 5–6、Eq. (26)|Nyquist 图；振荡/失稳波形|(-1,0) 裕度与振荡|
|[pdf:p7]|Sec. IV-C2–V、Eq. (27)–(31)|降时延量级；滤波与消除式|零等待与恒定时延式|
|[pdf:p8]|Sec. V-A、Fig. 7–8、Table I、Eq. (32)|平台图；表 I 与实测 Fig. 8|表 I、20 μs 差与台阶|
|[pdf:p9]|Sec. V-B、Fig. 9–10、Table II|测距图；箱线图与表 II|测距口径与表 II 原数|
|[pdf:p10–p11]|Sec. V-B、Sec. VI、Ref. [1]–[32]、简历|slack time、容差、结论、文献与简历|偏差归因、`(19)` 误引与引文|
