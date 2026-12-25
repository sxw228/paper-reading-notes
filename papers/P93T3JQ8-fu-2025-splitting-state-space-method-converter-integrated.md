# Splitting State-Space Method for Converter-Integrated Power Systems EMT Simulations

**作者**：Xiaopeng Fu, Wei Wu, Peng Li, Jean Mahseredjian, Jianzhong Wu, Chengshan Wang
**出处**：IEEE Transactions on Power Delivery（Vol. 40, No. 1, pp. 584–595；ORCA 作者版）
**年份**：2024
**DOI**：10.1109/tpwrd.2024.3514294
**Zotero key**：P93T3JQ8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大规模高频变换器 EMT 仿真中，传统指数积分器在开关变位后须重算 O(N^3) 矩阵指数；电路解耦依赖线路延时或经验划分，常导纳/常矩阵法依赖近似或一步延时 [pdf:p2–p3 Sec. I–II-A]。
- **方法机制**：① **自动解耦**：按共节点开关分 Nc 组（节点集 Ns），提直连 Ns 的电容电压/电感电流为开关邻接状态变量（SASV），将状态矩阵拆为常值 A1 与仅在 A22 含 Nc 个对角块的稀疏时变 A2(s(t))；常值子电路对 SASV 电容开关支路开路、电感开关侧接地，时变子电路互补（SASV 串/并联电阻归入时变侧） [pdf:p4–p6 Fig. 1, Fig. 4]。② **多阶指数分裂（sExp）**：增广自治后以一阶 Trotter（先常值 sExp-1st-12 / 先时变 sExp-1st-21）或二阶 Strang（sExp-2nd）分解矩阵指数；exp(hA1) 仅预算一次，开关变位后仅对稀疏 A22 作匹配阶 Taylor 近似 [pdf:p3–p4 Eq. (1)–(10), Fig. 2]、[pdf:p7]。③ **仿真前误差控制**：借对数范数在二值电阻全关断态估分裂与 Taylor 总误差上界 Sm，以 Sm<tE 预选步长与阶数 [pdf:p4–p5 Eq. (11)–(17)]。
- **精确边界**：已验证 IEEE-13+DC、LLC、2–50 机风场、5–201 电平 MMC 4 类离线算例，对照小步长 EMTP® 与 Exp [pdf:p7–p11 Sec. IV]。前提：① 变换器由滤波器/线路隔离无直连以保 A22 分块对角 [pdf:p4]；② 误差上界基于二值电阻全关断态及 μ(A)≈μ(A1)=a、b0/a≪1 [pdf:p5]；③ 指数积分用开关线性插值；MMC 仅验证通用解耦，不竞争节点法专用降阶模型 [pdf:p7]、[pdf:p10]。未报告：CPU/内存、MATLAB/EMTP 版本、风场计时时长、MMC 绝对耗时与 EMTP 对比；并行与 GPU 加速属在研工作，文中均为单核 MATLAB 测试 [pdf:p10–p11 Sec. IV-C–V]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：增广自治 ẋ=Ax+Bu → x̃̇=Ãx̃, x̃(t)=e^(tÃ)x̃(0) [pdf:p3 Eq. (1)–(3)]；分块 [ẋ1;ẋ2]=[A11,A12;A21,A22][x1;x2]，A=A1+A2(s(t))，x2 为 SASV，A22=diag(g1,…,gNc) [pdf:p4 Eq. (7)]；Trotter e^(h(A1+A2))=e^(hA1)e^(hA2)+O(h^2)（E2=h^2(A2A1−A1A2)/2，f1(hA2)→e^(hA1)）与 Strang e^((h/2)A2)e^(hA1)e^((h/2)A2)+O(h^3)（f2(hA2/2)→e^(hA1)→f2(hA2/2)，fk(M)=Σ_{i=0}^k M^i/i!） [pdf:p3–p4 Eq. (4)–(10)]；对数范数 μ(A)=lim_{h→0+}(‖I+hA‖−1)/h，Es=Em+Et，Sm=μ(Es·xn)，全关断 μ(A2)=b0 得 S1≈h^2ab0<tE [pdf:p5 Eq. (11)–(17)]；半桥方程（含 −R/L）见 [pdf:p6 Eq. (18)–(19)]，Cuk/MMC 子电路见 [pdf:p7 Fig. 5–6]。
- **实验配置（单核 MATLAB vs. EMTP®）**：
  - **Case A IEEE-13+DC** [pdf:p7–p8 Fig. 7]：74 维，BUS-652 经 L1 接 0.7 V 四二极管桥与 C1,R1（L1,C1 分裂）；10 μs/5 s，基准 EMTP 5 μs。
  - **Case B 500 kHz LLC** [pdf:p8–p9 Fig. 9]：8 维，半桥二值 IGBT+Cr,Lr,L2+1:0.0625 中心抽头变+双二极管、L3、0.05 mΩ 故障、C2、负载；4 ns（tE=0.1%）及 0.5/10 ns、0.1 s，基准 EMTP 1 ns。
  - **Case C Type-4 风场** [pdf:p9–p10 Fig. 11]：115/34.5 kV 站+4 PI 馈线挂 2–50 台 PMSG（12 开关对/台，禁保护；50 台 2135 维）；5 μs，基准 EMTP 1 μs（同时开关）；1 s 三相接地 5 周期、2 s 风速 12→10 m/s（Fig. 12 示 3 s，计时时长未单列）。
  - **Case D 半桥 MMC** [pdf:p10–p11 Table III]：AC 400 kV/50 Hz（R/L=10），400/320 kV 1000 MVA（X=0.18,R=0.001 p.u.），DC 640 kV，臂电感 0.15 p.u.，40 kJ/MVA，4–200 SM/臂（200 SM 为 404 维）；20 μs/0.1 s，基准 EMTP 5 μs（同时开关限 4 迭代），sExp-1st-12。
- **核心量化表**：
  - **Case A** [pdf:p8]：sExp-1st-12/21 二阶分裂误差均 0.31%，三阶绝对误差 0.34% 与 0.28%；sExp-2nd 为 0.08%。
  - **Case B Table I（LLC 分裂误差 SE）** [pdf:p9 Table I]：0.1 s 积分耗时 Exp 56.51 s、sExp-1st 19.52 s（加速 2.89×；sExp-2nd 与 EMTP 耗时未单列）。

|Time-step (ns)|sExp-1st|sExp-2nd|
|---|---|---|
|0.5|8.05e−4|9.81e−6|
|4|7.75e−3|7.55e−4|
|10|1.94e−2|4.74e−3|

  - **Case C Table II（风场单核耗时，s）** [pdf:p10 Table II]（10 机故障：#1,#2,#8–#10 降 8%、DC 1.10 p.u.；#3,#6,#7 降 67%、1.42 p.u.；#4,#5 降 95%、1.54 p.u. [pdf:p9 Fig. 12]）：

|WTGs|EMTP|Exp|sExp-1st|sExp-2nd|
|---|---|---|---|---|
|2|71.09|253.89|134.39|137.77|
|4|250.90|645.52|209.31|289.18|
|6|463.83|1382.67|287.25|434.33|
|8|712.19|1616.20|374.81|605.54|
|10|1066.14|4027.35|561.11|775.82|
|20|3654.12|17075.68|768.97|1981.21|
|30|8255.27|38619.33|1489.33|4026.82|
|50|24138.12|/|4607.38|15151.93|

  - **Case D Table IV（MMC 相对 Exp 加速比，0.1 s）** [pdf:p11 Table IV]（绝对耗时及 EMTP 未单列）：

|Levels|5|11|21|51|101|201|
|---|---|---|---|---|---|---|
|Speedup|1.06|1.30|1.37|2.55|6.18|16.63|

- **原稿口径注记**：① [pdf:p5 Eq. (12)] 印 f1(e^(hA2)) 与 0(h^3)，异于 [pdf:p4 Eq. (8)–(9)]；同页全关断句重印两遍（符号 Sm/SE）。② [pdf:p7–p8] 前称 sExp-1st-12 优于 sExp-1st-21，页 8 末将大误差归 sExp-1st-12，与 [pdf:p8 Fig. 8] 有微差。③ [pdf:p8–p9] 负载图 9 印 Rl、正文印 R1；4 ns 仅 sExp-2nd 达 0.1% 阈值，但图 10 与耗时仅列 sExp-1st。④ [pdf:p10 Table II] 正文称 20/50 机 sExp-1st 超 2×/3×、50 机 sExp-2nd 近 2×，按表直算为 4.75×、5.24× 与 1.59×；Exp 慢 26×/10× 对应 30 机（25.93×、9.59×）。⑤ [pdf:p10–p11] Table III 标题 5-level 而表列 4–200 SM/臂；Fig. 15 纵轴实印 Current (kA)（−200~300）。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|ORCA 封面|TPWRD 40(1) pp. 584–595 (2024)、DOI|核作者版与出处|
|[pdf:p2]|首页、Sec. I|题名、6 作者与基金、摘要、综述|核元数据与背景|
|[pdf:p3]|Eq. (1)–(6)|增广形式、Trotter/Strang 分裂|核增广与分裂式|
|[pdf:p4]|Eq. (7)–(10)、Fig. 1–2|分块映射、三子步指数分裂图|核 A1,A2 结构|
|[pdf:p5]|Eq. (11)–(17)、Fig. 3|对数范数上界、半桥解耦电路|核 Eq. (12) 与图 3|
|[pdf:p6]|Eq. (18)–(19)、Fig. 4|半桥方程、自动解耦流程图|复现分组流程|
|[pdf:p7]|Fig. 5–6、Sec. IV-A|Cuk/MMC 解耦图、Case A 配置|核接地与连线|
|[pdf:p8]|Fig. 7–10|IEEE-13/LLC 拓扑、波形与误差|核 Fig. 8/9 细节|
|[pdf:p9]|Table I、Fig. 11–12|LLC Table I、风场拓扑与 10 机波形|核馈线与故障组|
|[pdf:p10]|Fig. 13–14、Table II–III|误差放大、Table II、MMC 参数|核耗时与参数|
|[pdf:p11]|Fig. 15、Table IV、Refs|MMC 波形、加速比、结论、Refs [1]–[25]|核 Fig. 15 与结论|
|[pdf:p12]|Refs [26]–[30]、简介|文献 [26]–[30] 与 6 作者简介|追溯算例出处|
