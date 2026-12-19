# Real-Time Simulation of MMCs Using CPU and FPGA

**作者**：Hani Saad, Tarek Ould-Bachir, Jean Mahseredjian, Christian Dufour, Sébastien Dennetière, and Samuel Nguefeu
**出处**：IEEE Trans. Power Electron., vol. 30, no. 1, pp. 259–267, Jan. 2015（2013 在线）
**年份**：2015
**DOI**：10.1109/TPEL.2013.2282600
**Zotero key**：CTQUEIHA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高电平半桥 MMC（Trans Bay >200、INELFE >400 SM/臂）开关与节点极多，制约实时仿真 [pdf:p1 Sec. I]。本文评估 61–401 电平（$N=60$–400 SM/臂）MMC 在 CPU 与 CPU+FPGA 下的实时可行性与上限 [pdf:p1 Abstract]、[pdf:p8 Sec. VI]；控制分上层（P/Q/Vdc、内环电流）与下层（CCSC、NLC、BCA）[pdf:p2 Fig. 1–2]。

**方法与架构**：(1) **NLC 步长准则**：按正弦过零最大斜率求逐电平遍历步长上限，加频率 1.2 pu、幅值 1.4 pu 裕度，仅适用 NLC [pdf:p2–p3 Sec. III]。(2) **桥臂等效**：沿用 [15] 以 $R_{ON}$（mΩ）/$R_{OFF}$（MΩ）代开关，消去内部节点构成单臂诺顿等效（$Y_{arm,j},i^h_{arm,j}$）并保留各 $v_{C,i}$；在 SimPowerSystems/Simulink 下经 SSN 接口，交流 Stub-line、直流定参数 DPC 电缆解耦 [pdf:p3–p4 Sec. IV–V-A, Fig. 6–7]。(3) **纯 CPU**：One-CPU（4 核）分网/直流/控制/MMC，CPU3/4 换 $6N$ 指令与 $6N+6+12$ 量；Multi-CPU（10 核）将 6 臂拆至 CPU5–10 并行并与 CPU4 串行调度以避人为单步延迟 [pdf:p3–p4 Fig. 7–10]。(4) **CPU+FPGA（ASP1/ASP2）**：CPU4 解诺顿网，CPU5 经 PCIe Gen2 与 FPGA 串行通信并将戴维南转为诺顿等值 [pdf:p5–p6 Fig. 14–15]。ASP1 仅在 FPGA 跑 6 臂，全量 SM 指令与 $v_C$ 走 PCIe；ASP2 将 6 臂与 BCA 均移入 FPGA，CPU3/5 仅换 6 路 $i_{arm}$ 与 6 路 $s_{arm}$ [pdf:p6 Fig. 14]。流水 ASP 面向至多 400 SM/臂，寄存器堆每拍读写 5 值（单臂 80 拍），6 臂串行 480 拍，200 MHz 下固定 2.4 μs（约 20 拍运算延迟被写回掩盖）；采用非标准浮点与自对齐格式（SAF）：变量 35 位、常量 44 位有符号尾数，加/累加 80 位扩展尾数，单乘法 3 拍、4 DSP48E1 [pdf:p6–p7 Fig. 16–17]。

**验证边界、未报告项与微差**：(1) 以 One-CPU 为参考（对非线性开关误差 <5% 引自 [15]，未重做对比）[pdf:p4 Sec. V-A-1]。(2) FPGA 不含 SM 阻断状态，仅处理 ON/OFF 并按导通数查 LUT 得 $R_{arm,j}$ [pdf:p6 Sec. V-B-1]、[pdf:p8 Appendix]。(3) 未接物理控制器实测 HIL；CPU 的 9 μs HIL 延迟为估算，ASP2 仅预期无额外延迟 [pdf:p5 Sec. V-A-4]、[pdf:p8 Sec. VI]。(4) 未报告 $R_{ON}/R_{OFF}/L_{arm}/C$、电网频率 $f$、DPC 参数、布局布线后资源/最高主频及 CPU4/5 与 PCIe 分项耗时 [pdf:p3–p8]。(5) **微差**：ASP1 通信量在 Fig. 14 标入 $6+6N$、出 $12+(6N+6)$，Sec. V-B-1 写回传 $i^h_{arm},R_{arm},v_C,i_{arm}$（与戴维南 $v^h_{arm,j}$ 混写）[pdf:p6]，Sec. V-B-4 记 $2\times 6N+6$ [pdf:p7]；Sec. V-A-4 称扫 $N=60$–400 [pdf:p4]，但 Fig. 13/21 仅绘 One-CPU 至 140、Multi-CPU 至 260、ASP1 至 100 [pdf:p5]、[pdf:p8]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与算力**：
- NLC 阶梯波与步长上限：$s_n=\frac{N}{2}\sin(2\pi f t_n)+\frac{N}{2}$，$\Delta t\le\frac{1}{2\pi f}\arcsin(\frac{2}{N})$，计裕度后 $\Delta t\le\frac{1}{1.2(2\pi f)}\arcsin(\frac{2}{1.4N})$ [pdf:p2 Eq. (1)–(3)]。
- 戴维南与电容更新：$v^h_{arm,j}(t)=R_{arm,j}i_{arm,j}(t)+\sum_{i=1}^{N}\alpha_{ij}v_{C,ij}(t)$，$v_{C,ij}(t+\Delta t)=R_{eq,ij}i_{arm,j}(t)+\beta_{ij}v_{C,ij}(t)$；$R_{arm,j}$ 由 400 路门极导通计数（9 位地址）查 LUT [pdf:p6 Fig. 17]、[pdf:p8 Eq. (4)–(5)]。
- 算力：每拍 5 SM 并行，$v^h_{arm,j}$ 10 FLOPs（5 乘 5 加），$v_{C,j}$ 15 FLOPs（10 乘 5 加），200 MHz 峰值 5 GFLOPS（$N=400$）[pdf:p8 Appendix]。

**平台与算例**：1000 MW 系统，交流 10000 MVA（PCC=10 GVA），变压器 400/320 kV、1000 MVA、$Z_T=18\%$，直流 70 km DPC 电缆与 640 kV 源 [pdf:p3 Fig. 7]。OP5600（12 核 Xeon、8 GB 共享内存、PCIe Gen2）+ ML605（Virtex-6 LX240T）[pdf:p3–p5 Sec. V]。算例：NLC（$N=190$，$\Delta t=10/20/30$ μs）[pdf:p3 Fig. 4–5]；Multi-CPU（101 电平、$\Delta t=30$ μs、$t=10$ s 交流 150 ms 三相接地故障）[pdf:p4–p5 Fig. 11–12]；ASP2（401 电平、$\Delta t=9$ μs，同故障对离线 One-CPU）及 4 SM（SM1ua/SM400ua/SM1la/SM400la）正常 BCA 统计 [pdf:p7–p8 Fig. 18–20, Table II]。

|架构|耗时特征|NLC 实时上限|误差/瓶颈|页码|
|---|---|---|---|---|
|One-CPU|CPU1 1 μs、CPU2 2.1 μs；CPU4 线性增，$N=100$ 为 26.4 μs|$N=120$（121 电平）|基线（[15] <5%）|[pdf:p4–p5 Fig. 13]|
|Multi-CPU|CPU3/臂核 <0.5；$N=100$ 均耗时 ≈12.3 μs（2.15×）|约 $N=230$（HIL 后 160）|101 电平故障 0.1–2%|[pdf:p4–p5 Fig. 13]、[pdf:p8 Sec. VI]|
|FPGA-ASP1|FPGA 2.4 μs；含 CPU4/5 与 PCIe 随 $N$ 剧增|原文未报精确值（图约 80–90）|PCIe 流量瓶颈|[pdf:p7–p8 Fig. 21]|
|FPGA-ASP2|FPGA 2.4 μs；含 CPU4/5 恒定 9 μs|覆盖上限 $N=400$（与 $N$ 无关）|401 电平故障 0.3–3%|[pdf:p6–p8 Fig. 21, Sec. VI]|

**Table I（Virtex-6 LX240T 综合资源，200 MHz / 5 ns）** [pdf:p7 Table I]：

|设计|Registers|LUTs|BRAM|DSP48E1|
|---|---|---|---|---|
|ASP1（6 臂）|33,302 (11%)|23,266 (15%)|92 (22%)|60 (7%)|
|ASP2（6 臂+BCA）|72,957 (24%)|39,702 (26%)|146 (35%)|84 (10%)|

**Table II（401 电平 ASP2 BCA 精度，4 SM）** [pdf:p8 Table II]：

|指标|Max（参考/ASP2/%）|Average（参考/ASP2/%）|Min（参考/ASP2/%）|
|---|---|---|---|
|电容电压（pu）|1.1188/1.1187/0.0064|1.0167/1.0176/0.0847|0.9138/0.9139/0.0215|
|开关数/周期|8/8/0|4.9935/4.9685/0.4998|1.25/1.25/0|

## 3. 视觉与证据地图（逐页回查索引）

|物理页|印刷页|定位|回查要点|
|---|---|---|---|
|p1|259|Abstract, Sec. I–II|作者、单位、DOI 与高电平 MMC 背景 [pdf:p1]|
|p2|260|Sec. II–III, Fig. 1–3, Eq. (1)–(3)|半桥 MMC、控制层级、NLC 波形与步长公式 [pdf:p2]|
|p3|261|Sec. III–V, Fig. 4–7|NLC 可行域/FFT、单臂诺顿框图与系统参数 [pdf:p3]|
|p4|262|Sec. V-A-1–4, Fig. 8–10|One-CPU 并行与 Multi-CPU 10 核串并行调度 [pdf:p4]|
|p5|263|Sec. V-A-4, Fig. 11–13, Sec. V-B|101 电平故障波形、纯 CPU $N$-耗时与 120/230 上限 [pdf:p5]|
|p6|264|Sec. V-B-1, Fig. 14–17|ASP1/ASP2 分工、PCIe 时序与 ASP/DSP/LUT 框图 [pdf:p6]|
|p7|265|Table I, Sec. V-B-1–4, Fig. 18–19|LX240T 资源表、SAF 位宽与 401 电平故障波形 [pdf:p7]|
|p8|266|Fig. 20–21, Table II, Sec. VI, Appendix|SM 电容波形、BCA 表、ASP 曲线、结论与 Eq. (4)–(5) [pdf:p8]|
|p9|267|Ref. [6]–[25], 作者简介|SAF [8][25]、401 电平 [10]、桥臂模型 [12][15]、SSN [21] [pdf:p9]|
