# An Efficient Electromagnetic Transient Modeling Method Based on Unit Division and Parallel Simulation Framework for Large-scale Photovoltaic Power Stations

**作者**：Mingwang Xu, Wei Gu, Yang Cao, Shuaixian Chen
**出处**：2024 2nd Power Electronics and Power System Conference (PEPSC)
**年份**：2024
**DOI**：10.1109/PEPSC63375.2024.10823475
**Zotero key**：KSDKQ9U8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：大型光伏电站（PVPSs）含数十至数百台多级联光伏单元（PVPGUs），节点多、导纳矩阵高维时变，微秒步长详细模型（DM）求逆耗时剧增 [pdf:p1 Sec. I]。分群聚合难刻画多因素耦合动态；传统节点消元（NFSS，未给全称）单台仍需 13 维求逆且高度串行 [pdf:p1 Sec. I]，[pdf:p3 Sec. III-B]，[pdf:p4 Sec. IV]。

**方法机制**：
1. **PV 电流源**：单二极管五参数隐式方程右侧以 $t-\Delta t$ 步近似，得含辐照度 $G$、温度 $T$ 的显式单端口电流源 [pdf:p2 Fig. 2]。
2. **单元划分（UDM）**：L、C 及 Yn/d11 变压器（三单相模型）经梯形积分离散为 Norton 电路，开关取二值电阻，成 17 节点电路 [pdf:p2–p3 Fig. 3–4]。以电容支路为界划 3 子单元（PV+Boost+直流电容、VSC+交流滤波、出口电感+变压器），逐一消内部节点，将 13 维求逆拆为多块 2–3 维小矩阵求逆 [pdf:p3–p4 Sec. III-C, Fig. 4–6]。
3. **三路并行**：各单元端口 Norton 方程与外网联立求外电压 [pdf:p4–p5 Fig. 9]；历史电流写为仅依 $t$ 步量的递推 [pdf:p4 Eq. (14)]；据相邻步电容电压与电感电流无突变，导出三子单元内部电压显式解，实现外网求解、内部反解与历史电流更新并行 [pdf:p5 Fig. 10]。

**精确边界**：
- **已验证**：10×10 台共 100 MW 辐射状 PVPS（10 µs、1 s），测三相/单相短路、光照骤降及 1–100 台效率，离线 CPU 运行 [pdf:p5–p6 Sec. V]。
- **前置条件**：PV 一步时滞 [pdf:p2 Eq. (4)–(5)]；二值开关、梯形积分、Yn/d11 变压器 [pdf:p3 Sec. III-A]；$\Delta t$ 内电容电压与电感电流无突变 [pdf:p5 Sec. IV]；全站统一 MPPT+Boost PI 与 VSC 双环 P/Q 控制 [pdf:p2 Fig. 1]，[pdf:p5 Table II]。
- **未涵盖/未报告**：无实时硬件/HIL；未披露编程语言、线程数、内存、光照骤降误差、各台数耗时表、节点总数表、PV 五参数、开关阻值、低压变比及 $\alpha,\beta$ 值 [pdf:p2 Table I]，[pdf:p4–p7 Sec. IV–VI]；无超 100 MW 实测、温度骤变或异构控制 [pdf:p6–p7 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**（上标 $+,-$ 表 $t\pm\Delta t$ 步，无标表 $t$ 步）：
- **PV 模型** [pdf:p2 Eq. (1)–(5), Table I]：$i_{pv}=i_{ph}-i_o(e^{\beta v_d}-1)-v_d/r_{sh}$，$v_d=v_{pv}^-+i_{pv}^-r_{sr}$，$\beta=q/(\eta kT)$，$i_{ph}=i_{phR}(G/G_R)[1+\alpha_T(T-T_R)]$，$i_o=i_{oR}(T/T_R)^3e^{(T_R^{-1}-T^{-1})qe_g/(\eta k)}$（$T_R=25^\circ\text{C},G_R=1000\,\text{W/m}^2$）。
- **单相变压器** [pdf:p3 Eq. (6)–(7)]：$i_T=G_Tv_T+j_T^-$，$G_T=(\Delta t/2\Gamma)[L_m/N^2+L_2,-L_m/N;-L_m/N,L_1+L_m]$（实印 $\Gamma=(L_m/N^2+L_2)(L_1+L_m)-L_m/N^2$），$j_T=G_Tv_T^-+i_T^-$（$L_1,L_2,L_m,N$ 为漏感、励磁电感与变比）。
- **操作数** [pdf:p4 Eq. (8)]：$T_{sum}=(2/3)n^3+(2m+3)n^2+4nm^2+nm-(2/3)n\sim O(n^3)$（$m,n$ 为外/内节点数）。
- **并行更新与反解**：$I_h^+=\beta I_h+(\alpha+\beta)Y_bU_b$ [pdf:p4 Eq. (13)–(14)]；Sub-unit 1：$U_{1,7}^+=(K_{13}-K_{14}G_{1,21}^{-1}G_{1,22})^{-1}(U_{2\_8}-K_{14}G_{1,21}^{-1}J_1)$，$J_1=[i_{pv}-j_{C1}-j_{L1},j_{L1}]^T$ [pdf:p5 Eq. (15)–(16)]；Sub-unit 2：$U_{9..11}^+=\frac{1}{3}M(S_{a,b,c},r_{sw})[U_{2\_8},i_{L2..L4}]^T$（$S_{a,b,c}\in\{0,1\}$，$r_{sw}$ 导通电阻）[pdf:p5 Eq. (17)]；Sub-unit 3：$U_{15..17}^+=U_{12..14}-\mathrm{diag}(g_{L5..L7}^{-1})(i_{L5..L7}-j_{L5..L7})$ [pdf:p5 Eq. (18)]。

**实验配置**：10×10 台 1 MW 单元经短线路、35/220 kV 主变与长线路并网 [pdf:p2 Fig. 1]，[pdf:p5 Table II]。Table II：阵列串/并组件 120/50，组件串/并电池 60/4；VSC 2 kHz，直/交流电容 2000/80 µF、电感 0.004 H；长/短线路 0.02/2e-4 H、1/0.1 Ω；高/低压变电抗 0.1/0.15 p.u.、电阻 0.001/0.001 p.u.；VSC 外/内环与 Boost PI 为 20/2、15/1.59、1/0.005。对照：DM（PSCAD/EMTDC 基准）、EM1（串行 NFSS）、EM2（UDM+并行），10 µs、1 s，i5-12600K（3.70 GHz、16 GB RAM）[pdf:p5–p6 Sec. V]。

**核心量化表**：

|维度|对象/工况|原稿实印结果|定位|
|---|---|---|---|
|复杂度|NFSS（$m=4,n=13$）|$T_{NFSS}=4199\sim O(13^3)$（13×13 求逆）|[pdf:p3–p4 Eq. (9)]|
|复杂度|UDM 串/并行|$T_{proposed}=1871$；$T_{proposed}^{parallel}=669$，$O(3^3)$|[pdf:p4 Eq. (10)–(11)]|
|摘要精度|综合工况|误差 $<1.8\%$（正文未复现）|[pdf:p1 Abstract]|
|场景 1|0.4 s 网侧三相接地，0.05 s，1 Ω|EM1、EM2 MRE $<0.5\%$（EM1 略优）|[pdf:p6 Fig. 11]|
|场景 2|0.6 s PCC A 相接地，0.05 s，1 Ω|EM1、EM2 MRE $<0.3\%$；网侧无影响|[pdf:p6 Fig. 12]|
|场景 3|0.8 s 簇 1–3 辐照近 0（降 30 MW）|波形吻合，MRE 未单列|[pdf:p6 Fig. 13]|
|100 MW 加速|EM2 对 DM（$SR2$）|$>150$ 倍（耗时仅曲线，原表未单列）|[pdf:p6–p7 Fig. 14–15]|
|1 台加速|EM2 对 EM1（$SR1\_2$）|$<1$（多线程启动开销）|[pdf:p7 Fig. 15(b)]|

**原稿口径微差**：
- 精度：Abstract 写 $<1.8\%$ [pdf:p1]，正文仅报场景 1 $<0.5\%$、场景 2 $<0.3\%$，场景 3 未报值 [pdf:p6]。
- 节点/维度：Fig. 4 共 17 节点、Fig. 6 节点分析 17 维，Sec. III-B 写 16 维求逆 [pdf:p3 Fig. 4, Fig. 6]；Sec. III-C 称等值后 6 节点，Eq. (8)–(9) 取 $m=4,n=13$，Fig. 5 标“Nodes 1,7 concealing”而 Fig. 6 对应块标 7,8 [pdf:p3–p4 Fig. 5–6]；结论称节点降超 3 个数量级，正文无节点表 [pdf:p7 Sec. VI]。
- 符号：理想因子公式印 $\eta$、Table I 印 $n$；Table I 中 $G$ 单位印 S 而 $G_R$ 印 1000W/m2 [pdf:p2 Table I]；Eq. (7) 中 $\Gamma$ 末项印 $L_m/N^2$ 且文字称其为 $G_T$ 行列式 [pdf:p3 Eq. (7)]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|展示内容|直看场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. I|题名、作者、基金、PEPSC/DOI、综述 [1]–[14]|核对元数据、DOI 与“<1.8%”|
|[pdf:p2]|Sec. II–III-A, Fig. 1–2, Eq. (1)–(5), Table I|PVPS 拓扑、控制框图、PV 电池电路/公式、变量表|核对控制环路与 Table I 微差|
|[pdf:p3]|Sec. III-A–C, Fig. 3–6, Eq. (6)–(7)|L/C 电路、变压器、17 节点划分、UDM/矩阵图|核对 17 节点号、边界与 Fig. 6|
|[pdf:p4]|Sec. III-C–IV-2, Eq. (8)–(14), Fig. 7–8|复杂度 $T_{sum}$、三维图、分区图、历史电流|复核操作数与 Fig. 7–8 分区|
|[pdf:p5]|Sec. IV-2–V-A, Fig. 9–10, Eq. (15)–(18), Table II|外网联立、三子单元反解、串/并行图、参数表|核对 Eq. (15)–(18) 与 Table II|
|[pdf:p6]|Sec. V-A–B, Fig. 11–15|三工况波形（含放大）、耗时与加速比曲线|查验局部放大与加速比曲线|
|[pdf:p7]|Sec. V-B, VI, Ref. [1]–[16]|加速比结论、单机开销、四结论、16 篇文献|核对结论原话与 [11][15][16]|
