# Real-Time HIL Emulation of DRM With Machine Learning Accelerated WBG Device Models

**作者**：Songyang Zhang, Tian Liang, Venkata Dinavahi
**出处**：IEEE Open Journal of Power Electronics, vol. 4, pp. 567–578
**年份**：2023
**DOI**：10.1109/OJPEL.2023.3297449
**Zotero key**：CKMGIXXY
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查源 PDF 页另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：直流铁路微电网（DRM）中的 WBG 器件（~10 ns GaN、~500 ns SiC）在实时 HIL 仿真中存在纳秒精度与 FPGA 资源/延迟矛盾 [pdf:p1–p2 Sec. I]、[pdf:p11 Sec. IV]。逐点非线性 EMT 呈串行迭代，难并行至数十纳秒 [pdf:p3 Fig. 1]；固定步长神经网络（FTPNN，20/50 ns）在 GaN <20 ns 瞬态下输出矩阵庞大，且 50 ns 步长漏捕 10 ns 级损耗 [pdf:p3 Sec. II-C–D]、[pdf:p11 Sec. IV]。
- **方法机制**：
  1. **TLM 分区**：DRM 含 10 kV 交流主网/变压器整流器（ACTRS）、8 kV MVDC、380 V LVDC、直流铁路（DRS）、储能（ESS）及 8 开关全桥隔离 DC/DC（IDCDC，配变压器与 LC 滤波），由传输线法（TLM）解耦并行 [pdf:p5 Fig. 6]。ACTRS/IDCDC 用梯形法 EMT（1 μs），DRS/ESS 用 GRU 映射端口电流 [pdf:p5 Sec. III-A]、[pdf:p7 Sec. III-D]。
  2. **PFNN 器件建模**：MVDC→LVDC 用 SiC IGBT，LVDC→EV 用 GaN HEMT [pdf:p5 Fig. 6]。PFNN 与 EMT 并行：先按正电压电流极性与通断分四类，借 $di/dt,d^2i/dt^2,dv/dt,d^2v/dt^2$ 过零及极值人工筛选拐点峰谷 [pdf:p4 Fig. 4–5]、[pdf:p6 Fig. 7]；输出 `(t,i,v)` 并分段线性插值至 10 ns–1 ns 可变步长 [pdf:p4 Sec. II-D]、[pdf:p5 Eq. (5)]。含损耗特征点版正文记 `PPINN_PL`（图 12 标 `PFNN_PL`）[pdf:p9 Fig. 12]、[pdf:p11 Sec. IV]。
  3. **FPGA 优化**：数据归一化至 `[-1,1]`，用 `ap_fixed<32,12>`（精度 $10^{-6}$）及 `ReLU` 替查表 `tanh`，对比四种展开/格式策略 [pdf:p7–p8 Sec. III-E]。
- **边界、口径差异与未报告项**：
  - **基准与前提**：系统级以 PSCAD/EMTDC、器件级以离线 SaberRD 为训练验证基准，无双脉冲实测（引 [32]–[34] 佐证 SaberRD IGBT，未单列 GaN 实验校核文献）[pdf:p6 Sec. III-C]、[pdf:p8 Sec. IV]。特征筛选依赖人工经验，不含反压与电热动态 [pdf:p5 Sec. II-E]、[pdf:p6 Sec. III-B]。
  - **口径差异**：GRU 步长 Sec. III-C/D 记 50 μs、Sec. IV 记 100 μs [pdf:p7–p8 Sec. III-C–IV]；GaN PFNN 延迟正文 0.5 μs、Table 2 为 0.69 μs [pdf:p7 Table 2]；GaN 正文印 `IGT60R00D1`、Ref. 30 为 `IGT60R070D1` [pdf:p6 Sec. III-C]、[pdf:p12 Ref. 30]；ESS 负电流正文 `-5 A`、图 11 标 `-4 A` [pdf:p8 Fig. 11]。
  - **未报告**：FPGA 主频、HLS/RTL 版本、DAC 采样率/带宽、示波器导出量化对比、系统级误差、PFNN 点数 $n$ 与插值器资源、实体控制器闭环接入 [pdf:p7 Fig. 9]、[pdf:p8–p11 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

- **公式** [pdf:p5 Eq. (1)–(5)]：变压器梯形法（原文印 $dt$，式 (1) 末项分母印 $L_{22}$）：$i_1^t=i_1^{t-\Delta t}+dt(v_1^t+v_1^{t-\Delta t})/(2L_{11})-L_{12}(i_2^t-i_2^{t-\Delta t})/L_{22}$ (1)；$v_2^t=-v_2^{t-\Delta t}+2L_{12}(i_1^t-i_1^{t-\Delta t})/dt+2L_{22}(i_2^t-i_2^{t-\Delta t})/dt$ (2)。GRU（$n$:DRS≈30,ESS≈5）：$i_t=f(v_{t-\Delta t},\dots,v_{t-n\Delta t},i_{t-\Delta t},\dots,i_{t-n\Delta t})$ (3) [pdf:p7 Sec. III-C]。器件瞬态（起点 $t_1$）：$\{\mathbf{i},\mathbf{v}\}=f_{FTPNN}(v_{t_1},v_{t_1+\Delta t},i_{t_1},i_{t_1+\Delta t})$ (4)；$\{\mathbf{t},\mathbf{i},\mathbf{v}\}=f_{PFNN}(v_{t_1},v_{t_1+\Delta t},i_{t_1},i_{t_1+\Delta t})$ (5)。
- **配置**：SiC `CMH1200DC-34S` [29]、GaN `IGT60R070D1` [30] [pdf:p6 Sec. III-C]、[pdf:p12 Ref. 29–30]；数据 80/20 划分，Adam(lr=0.001)，训练 GRU≈500万/SiC≈80万/GaN≈65万次；器件 FNN 单隐层约 30 神经元（延迟<1μs，均误<1%）[pdf:p6 Fig. 8]。平台：VCU128-ES1(XCVU37P)+FMC DAC 适配器+TI DAC 34H8+DPO 7050+PC；全网含 1 ACTRS、3 IDCDC、3 DRS、3 ESS、4 SiC、4 GaN [pdf:p7 Fig. 9]。
- **Table 1(LUT/EMT/FTPNN/PFNN)**：复杂度`+`/`++++`/`++`/`++`，耗时`+`/`++++`/`+++`/`++`，资源`++++`/`+++`/`++`/`++`，精度`+`/`+++`/`++`/`+++`，通用性`+`/`++++`/`+++`/`++++`，长周期仅 PFNN 为 Yes [pdf:p4 Table 1]。

**表 1：XCVU37P 资源与延迟**（嵌入式 Table 2；总量 4332 BRAM/9024 DSP/2607k FF/1304k LUT）[pdf:p7 Table 2]

|模块|BRAM|DSP|FF|LUT|延迟|
|-|-:|-:|-:|-:|-:|
|EMT ACTRS/IDCDC|2%/1%|1%/6%|1%/3%|2%/5%|0.64/0.83μs|
|GRU DRS/ESS|2%/2%|4%/1%|3%/1%|3%/2%|8.3/4.1μs|
|PFNN GaN/SiC|1.5%/1.5%|0.9%/0.9%|0.2%/0.1%|0.5%/0.6%|0.69/0.89μs|
|FTPNN GaN/SiC|0%/0%|0.9%/0.9%|0.1%/0.1%|5%/9%|0.61/0.82μs|
|Total|16%|47%|39%|83%|—|

**表 2：SiC PFNN 优化对比** [pdf:p7–p8 Sec. III-E, Fig. 10]

|策略|BRAM|DSP|FF|LUT|延迟|
|-|-:|-:|-:|-:|-:|
|Pipeline,fixed|60(1.5%)|80(0.9%)|3418(0.1%)|7261(0.6%)|0.89μs|
|Partial,fixed|未报(1.5%)|291(3.2%)|2302(0.1%)|19804(1.5%)|0.58μs|
|Full,fixed|0(0%)|3489(38.7%)|21109(0.8%)|158025(12.0%)|0.06μs|
|Pipeline,float|105(2.6%)|155(1.7%)|16734(0.6%)|15839(1.2%)|1.62μs(文1.6)|

**表 3：验证指标** [pdf:p8–p11 Sec. IV, Fig. 11–13]

|工况|基准|PFNN|`PPINN_PL`|FTPNN(50ns)|
|-|-:|-:|-:|-:|
|GaN(370–390V,-100–150A)|SaberRD|均误<2%|未单列|难捕<10ns|
|GaN 100A:正开/正关/负开/负关(μJ)|1016/34/17/348|852/32/17/484|978/32/17/388|均<10μJ|
|SiC(0–200A,6档,~500ns)|SaberRD|贴近振荡峰谷|—|细节较弱|
|系统(1–4.5s,MVDC 7.9–8kV)|PSCAD|GRU 吻合(未报误差)|—|—|

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容与直看场景|
|---|---|---|
|[pdf:p1]|首页/Abs/Sec.I|题名、单位、DOI、摘要与引言|
|[pdf:p2]|Sec.I–II/Fig.1|WBG/ML 动机；50ns 串行求解图|
|[pdf:p3]|Sec.II/Fig.2–3|FNN/RNN 拓扑；FTPNN-EMT 混合图|
|[pdf:p4]|Sec.II/Fig.4–5/Tab.1|PFNN 插值、3D/2D 滤波与**嵌入式 Table 1**|
|[pdf:p5]|Sec.III-A/Fig.6/Eq.1–5|DRM/IDCDC/TLM 拓扑及公式；查 $\Delta t$|
|[pdf:p6]|Sec.III-B–C/Fig.7–8|四象限滤波、3D 神经元选型与训练参数|
|[pdf:p7]|Sec.III-C–E/Fig.9/Tab.2|VCU128/DAC/示波器实拍与**嵌入式 Table 2**|
|[pdf:p8]|Sec.III-E/IV/Fig.10–11|Fig.10 优化柱状图；Fig.11 系统波形|
|[pdf:p9]|Fig.12(a)–(l)|GaN 6 档波形与 100A 损耗图；查 10ns 细节|
|[pdf:p10]|Fig.13(a)–(h)|SiC 4 列 6 档波形与 100A 放大；查振荡峰谷|
|[pdf:p11]|Sec.IV–V/Ref.1–17|GaN 损耗值、SiC 讨论、结论与前 17 文献|
|[pdf:p12]|Ref.18–34/简介|后 17 文献(手册 29–30、SaberRD 32–34)|
