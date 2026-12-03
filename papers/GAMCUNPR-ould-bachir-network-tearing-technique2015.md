# A Network Tearing Technique for FPGA-Based Real-Time Simulation of Power Converters

**作者**：Tarek Ould-Bachir, Handy Fortin Blanchette, and Kamal Al-Haddad
**出处**：IEEE Transactions on Industrial Electronics, Vol. 62, No. 6, pp. 3409–3418, Jun. 2015
**年份**：2015
**DOI**：10.1109/TIE.2014.2365752
**Zotero key**：GAMCUNPR

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **具体问题**：航空航天与汽车领域 10–200 kHz 高频电力电子变流器 HIL 仿真需 $<1\ \mu\text{s}$ 步长（CPU 最优仅 5–10 $\mu\text{s}$）[pdf:p1 Sec. I]。FPGA 上直接采用理想/阻性开关模型需预存全部开关组合方程，受片上存储限制通常仅支持 6–8 个开关（如 18 开关三电平 NPC 需 $2^{18}$ 组单精度数据约 2 Gb，远超 FPGA 数十 Mb 片上 RAM）；而固定导纳/固定矩阵开关模型会引入虚假数值暂态，限制高频运行 [pdf:p1 Sec. I]、[pdf:p5 Sec. IV-A]、[pdf:p8 Sec. V-E]。
- **网络撕裂（NTT）与多端口混合等值（MPHE）**：
  1. **离散化与子网等值**：用后向欧拉（BE）法构造改进增广节点分析（MANA）方程 $Ax=b$，并在 FPGA 侧化为类状态空间内联形式 [pdf:p3 Sec. II-B, Eqs. (7)–(9)]；将电路撕裂为 $N$ 个子电路，各缩聚为含 $N_V$ 个电压端口（诺顿）与 $N_I$ 个电流端口（戴维南）的 MPHE [pdf:p2–p3 Sec. II-A, II-C, Fig. 1, Eq. (10)]。
  2. **接口方程在线装配**：用表格法联立各 MPHE 并经部分高斯消元得独立接口方程 $G^{\text{ind}} w^{\text{ind}} = g^{\text{ind}}$ [pdf:p2–p3 Sec. II-A, II-D, Eqs. (3)–(6), (11)–(12)]。当电流端口互连、电压端口互连（满足输入输出互斥条件）时，$G^{\text{ind}}$ 与 $g^{\text{ind}}$ 元素仅为预存 MPHE 参数的纯加减，可在 FPGA 上实时在线装配 [pdf:p3 Sec. II-D]、[pdf:p9 Appendix, Eqs. (16)–(17)]。
- **开关迭代与松弛 NTT（RTC）**：全部开关用 $R_{\text{on}}/R_{\text{off}}$ 阻性模型，自然换相二极管仅需开关电压符号即可由状态机更新（$v_{\text{sw},n} = W_{\text{swu}}^\sigma u_n + W_{\text{swj}}^\sigma j_n$），反并联 IGBT+二极管合并为单开关状态机；实时仿真将迭代次数固定为上限（NPC 取 2 次）[pdf:p3–p4 Sec. III-A, Fig. 2, Eq. (13)]、[pdf:p6 Sec. IV-B]。当接口变量 $w^{\text{ind}}$ 绑定于电路状态变量时，**松弛算法（RTC）**将 Eq. (12) 移出开关迭代环，迭代中沿用上步 $w^{\text{ind}}_{n-1}$，待开关状态收敛后每步仅求解一次接口方程 [pdf:p4 Sec. III-B, Fig. 3]。
- **FPGA 专用处理器（ASP）与改进高斯-约当（GJ）单元**：面向松弛 NTT 设计含 5 个处理单元（PU）的 ASP [pdf:p6–p7 Sec. V-A, Fig. 6]。为压缩 GJ 求解延迟，跳过串行回代阶段，在矩阵秩为 2 的幂次时复制矩阵并置换列组，在流水线算子上并行归约至单元素除法，使总延迟减半（否则步长将超 $1\ \mu\text{s}$）[pdf:p6–p8 Sec. V-B–V-C, Figs. 7–8]。数据采用非标准浮点（52 位有符号尾数 + 8 位指数），加法用 80 位扩展尾数自对齐格式（SAF），乘法单次占 6 DSP/5 周期，倒数与除法用 Newton–Raphson 实现 [pdf:p7 Sec. V-C]。
- **验证边界与未报告项**：
  - **已实测**：三电平 NPC（18 开关，撕裂为 5 子网，每桥臂 $2^6=64$ 种开关组合，接口为 $4\times 4$ 矩阵）在 Avnet ML-605（Virtex-6 LX240T-1）上以 400 MHz（750 ns 步长）运行，经以太网 TCP/IP 回传 MATLAB 与 SimPowerSystems（SPS `ode23tb`）、完整电路（FC2）及松弛离线模型（RTC2）对比，覆盖逆变、逆变转整流、SPWM 封波自然整流三阶段（0–150 ms）[pdf:p5–p8 Sec. IV–V]。
  - **细节核对**：表 I 将 400 Hz 印作 "SPWM Carrier Frequency"、30 kHz 印作 "SPWM Modulation Frequency"，而摘要明确为 30 kHz SPWM 开关频率且交流基波 400 Hz [pdf:p1 Abstract]、[pdf:p6 Table I]；表 III 标题印作 `Virtex 6 XC5VLX240T-1`，正文为 `Virtex 6 LX240T-1` [pdf:p7–p8 Sec. V-C, Table III]。
  - **未报告项**：$R_{\text{on}}/R_{\text{off}}$ 具体阻值；Newton–Raphson 倒数/除法迭代次数与单步延迟；外部实体控制器接入的闭环 HIL I/O（ADC/DAC/PWM 采样）延迟；超过 18 开关或 $4\times 4$ 接口矩阵（GJ 复杂度 $O(N^3)$）的更大拓扑实测均未报告 [pdf:p3–p8]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：MANA 内联形式 $[j_{n+1}, y_n]^T = W^\sigma [u_n, j_n]^T$ [pdf:p3 Eq. (9)]；MPHE 端口方程 $[i_o, v_o]^T = [i_{\text{eq}}, v_{\text{eq}}]^T - \begin{bmatrix} G_N & K_I \\ K_V & R_{\text{Th}} \end{bmatrix} [v_i, i_i]^T$ [pdf:p3 Eq. (10)]；缩减独立接口方程 $G^{\text{ind}} w^{\text{ind}} = g^{\text{ind}}$（NPC 对应 $w^{\text{ind}} = [v_{i1}^1, v_{i2}^1, i_{i3}^2, i_{i3}^3]^T$ 的 $4\times 4$ 方程）[pdf:p3 Eq. (12)]、[pdf:p5 Eqs. (14)–(15)]。
- **算例与硬件配置**：NPC 直流侧 $V_{dc}=100\text{ V}, R_{dc}=1\ \Omega, C_{dc}=1\ \mu\text{F}$，交流侧 $R=1\ \Omega, L=1\text{ mH}$，基波 400 Hz，SPWM 30 kHz，步长 750 ns；设计工具为 Xilinx System Generator，目标 FPGA 为 Virtex-6 LX240T-1（ML-605 开发板，400 MHz 目标时钟）[pdf:p6–p8 Table I, Sec. V-C–V-D]。

| FPGA 模块（Table III） | Slices（可用 37,680） | BRAM（可用 416） | DSP（可用 768） | 最小周期 | 延迟（周期） | 出处 |
| --- | --- | --- | --- | --- | --- | --- |
| Compute $g^{\text{ind}}$ | 1,671 | 0 | 24 | 2.469 ns | 38 | [pdf:p8 Table III] |
| Switch update | 2,687 | 20 | 60 | 2.466 ns | 61 | [pdf:p8 Table III] |
| Compute $G^{\text{ind}}$ | 987 | 8 | 0 | 2.468 ns | 46 | [pdf:p8 Table III] |
| Gauss-Jordan | 1,332 | 13 | 32 | 2.453 ns | 182 | [pdf:p8 Table III] |
| Compute $y$ | 781 | 0 | 0 | 2.460 ns | 22 | [pdf:p8 Table III] |
| **NPC ASP 总计** | **7,277（~19%）** | **41（~9.9%）** | **116（~15%）** | **2.488 ns** | **289（722.5 ns @ 400 MHz）** | [pdf:p8 Table III] |

| 观测变量 | 离线 FC1 / FC2 / TC2 / RTC2 vs. SPS（Table II） | FPGA ASP vs. SPS / FC2 / RTC2（Table IV） | 出处 |
| --- | --- | --- | --- |
| $v_{c1}$ | 3.579% / 0.185% / 0.185% / 0.185% | 0.185% / 0.331e-3% / 0.277e-3% | [pdf:p6 Table II]、[pdf:p8 Table IV] |
| $v_{c2}$ | 3.578% / 0.185% / 0.185% / 0.185% | 0.185% / 0.310e-3% / 0.277e-3% | [pdf:p6 Table II]、[pdf:p8 Table IV] |
| $i_a$ | 15.576% / 0.431% / 0.431% / 0.220% | 0.206% / 0.177% / 0.047% | [pdf:p6 Table II]、[pdf:p8 Table IV] |
| $i_b$ | 14.356% / 0.398% / 0.398% / 1.058% | 1.061% / 0.335% / 0.023% | [pdf:p6 Table II]、[pdf:p8 Table IV] |
| $i_c$ | 22.386% / 0.441% / 0.441% / 1.163% | 1.142% / 0.466% / 0.093% | [pdf:p6 Table II]、[pdf:p8 Table IV] |

- **电压开关暂态实测**：80 ms 附近（电流误差最大段）相电压 $v_{an}$ 与 SPS 高度重合，稳态绝对误差 $<0.01\text{ V}$，开关瞬间峰值误差仅持续 1 个时间步即收敛，无固定导纳模型虚假暂态 [pdf:p8 Sec. V-E]、[pdf:p9 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页码 | 章节与核心图表/公式 | 何时值得回查 |
| --- | --- | --- |
| [pdf:p1] | 首页元信息、Abstract、Sec. I | 核对卷期页码（Vol. 62, No. 6, pp. 3409–3418）、高频 HIL 动机与开关模型瓶颈 |
| [pdf:p2] | Sec. II-A；Fig. 1（单相逆变器撕裂示例）；Eq. (1)–(6) | 查两端口混合等值、表格法矩阵及纯加减在线装配推导 |
| [pdf:p3] | Sec. II-B–II-D、III-A；Eq. (7)–(12) | 查 BE-MANA 内联式、一般 MPHE 定义与缩减独立接口方程 |
| [pdf:p4] | Sec. III-A–III-B、IV-A；Fig. 2–3（开关状态机与 NTT/松弛流程图）；Eq. (13) | 查阻性开关电压符号判据、开关迭代环及松弛算法差异 |
| [pdf:p5] | Sec. IV-A；Fig. 4（NPC 5 子网撕裂与 MPHE 互连）；Eq. (14)–(15) | 查 18 开关 NPC 撕裂方案、端口类型与 $4\times 4$ 独立接口矩阵 |
| [pdf:p6] | Sec. IV-B、V-A–V-B；Fig. 5（三阶段工况）；Table I–II | 查 NPC 电路参数、三阶段测试波形及离线模型平均相对误差 |
| [pdf:p7] | Sec. V-B–V-C；Fig. 6–8（ASP 架构/时序、改进 GJ 算法与 GJ PU） | 查 5-PU 时序分解、无回代列置换 GJ 归约与自定义浮点/SAF 规格 |
| [pdf:p8] | Sec. V-C–V-E、VI；Table III–IV（FPGA 资源/延迟与硬件实测误差） | 查 Virtex-6 资源占用、289 周期延迟分解、硬件误差与电压开关分析 |
| [pdf:p9] | Fig. 9–10（$i_c$ 误差与 $v_{an}$ 开关暂态）；Appendix Eq. (16)–(17) | 查三阶段电流/电压放大波形、绝对误差曲线及纯加减装配证明 |
| [pdf:p10] | Ref. [1]–[28]、三位作者简介 | 查前作 [5][8][27] 等参考文献与作者背景 |
