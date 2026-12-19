# FPGA-based real-time simulation for EV station with multiple high-frequency chargers based on C-EMTP algorithm

**作者**：Zirun Li, Jin Xu, Keyou Wang, Pan Wu, Guojie Li
**出处**：Protection and Control of Modern Power Systems, (2020) 5:27
**年份**：2020
**DOI**：10.1186/s41601-020-00171-x
**Zotero key**：QWGMUZH5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与对象**：针对含多台 50 kHz 高频开关 EV 充电机的充电站，解决传统实时仿真器（20–100 μs 步长，需插值）难以在单 FPGA 上实现亚微秒器件级实时仿真的问题 [pdf:p1–p2 Sec. 1]。被仿对象为 1 台 10 kHz 两电平三相中央整流器（稳 800 V 直流母线）+ 5 台 50 kHz 双有源桥（DAB）充电机（控单机功率），主电路部署于单 FPGA，控制器运行于 CPU [pdf:p2–p3 Sec. 2, Fig. 1–Fig. 2]。
- **四层协同机制**：
  1. **C-EMTP 算法**：采用后向欧拉法与定导纳 ADC 开关模型（导通 $L_s$、关断 $C_s$，满足 $Y_b=dt/L_s=C_s/dt$ 恒定，仅更新 $\alpha,\beta\in\{-1,0,1\}$），离线预计算系数矩阵 $\mathbf{K},\mathbf{J}$，消除注入电流等中间变量，将串行 EMTP 压缩为两个并行简单矩阵运算子任务 [pdf:p4–p5 Sec. 3.1, Eq. (1)–(14), Fig. 3]。
  2. **电容接口解耦**：以直流母线电容 $C$ 为界将整站拆分为 1 个整流器子系统与 5 个 DAB 子系统，接口电容两侧等效为同值电压源并按前向欧拉由两侧电流之和更新 [pdf:p5 Sec. 3.2, Eq. (15), Fig. 4]；48 节点 73 支路的 $73\times 73$ 矩阵拆为 $1\times(13\times 13)+5\times(12\times 12)$ 并行求解，新增子系统只要维度不超最大子系统即不增步长延迟 [pdf:p8 Sec. 4.2, Sec. 5.1]。
  3. **多速率 CPU-FPGA 异步协同**：NI PXIe 平台上 CPU（100 μs）运行整流器 $dq$ 双闭环解耦控制与各 DAB 功率-电压双闭环移相控制，FPGA（250 ns）仿真主电路并产生 PWM；两者经 FIFO 异步通信，控制未更新时 FPGA 沿用前拍信号 [pdf:p3 Fig. 1–Fig. 2]、[pdf:p5–p6 Sec. 4.1–4.2, Fig. 5–Fig. 6]。
  4. **定点硬件映射与紧凑流水线**：采用 `<±,25,12>` 定点格式（单次乘法占 2 个 $25\times 18$ DSP slice），BRAM 预存 $\mathbf{K},\mathbf{J}$ 供 DSP 乘加流水线计算 $V_n,I_b$；历史电流更新利用 $\alpha,\beta\in\{-1,0,1\}$ 改用纯 Logic Block 省乘法器；Compact Pipeline 消除空闲拍，实现三阶段重叠执行 [pdf:p6–p8 Sec. 4.2, Fig. 6–Fig. 7]。
- **已验证边界、未报告项与口径注记**：
  - **已验证范围**：单 FPGA（160 MHz）250 ns + CPU 100 μs 闭环仿真；两类工况——即插即用功率投切与 2.0 s 交流单相接地故障（0.1 s 切除），以 PSCAD/EMTDC 波形作目视对照 [pdf:p8–p9 Sec. 5.2–5.3, Fig. 8]。
  - **原文未报告项**：与 PSCAD/EMTDC 的量化误差指标（RMSE/最大误差）、PSCAD 步长与耗时、ADC 参数 $L_s/C_s/Y_b$、DAB 支路电阻 $R_0$、PI 参数与限幅值、1–3 号机初始功率表、实体控制器 HIL 实测及 HLS 工具具体版本 [pdf:p2 Sec. 1–2]、[pdf:p8–p9 Sec. 5]。
  - **原文口径并列注记**：① [pdf:p2 Sec. 2] 写 XC7K410T 含 `28,620 block RAMs`（对应总容量 28,620 Kb），而 [pdf:p9 Table 2] 按 36 Kb 块计报 `RAM: 91 (11.4%)`；② [pdf:p8 Sec. 5.1] 称 Table 2 列各子系统耗时与资源，实则 [pdf:p9 Table 2] 仅报整片汇总资源；③ 预存矩阵在 Eq. (12)–(14)/Fig. 7 称 $\mathbf{K},\mathbf{J}$，在 Fig. 5/Sec. 5.1 称 $\mathbf{P},\mathbf{Q}$；④ [pdf:p4 Sec. 3.1] $\mathbf{M}_{\text{NAM}}$ 元素正负号连续两句均印为“flows away from node $i$”，且误称 $\mathbf{I}_{\text{inj}}$ 为 $N_b\times 1$（实为 $N_n\times 1$）；⑤ Eq. (12)–(13) 写 $\mathbf{V}_n^n,\mathbf{I}_b^n$，Fig. 7 输出标 $\mathbf{V}_n^{n+1},\mathbf{I}_b^{n+1}$；⑥ 传统 EMTP 延迟有三处口径：1 μs 步长、中心整流器 118 ticks（737.5 ns）、整站超 2 μs [pdf:p8 Sec. 5.1]、[pdf:p9 Table 3]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式与截断误差**：
  - 历史电流与定导纳 ADC 开关 [pdf:p4 Eq. (2)–(7)]：$I_h^{n+1}=\alpha Y_b V_b^n+\beta I_b^n$，$Y_b=dt/L_s=C_s/dt$（电感/导通 $\alpha=0,\beta=1,Y_b=dt/L$；电容/关断 $\alpha=-1,\beta=0,Y_b=C/dt$）。
  - C-EMTP 紧凑求解与递推 [pdf:p4–p5 Eq. (12)–(14)]：
    $$\begin{bmatrix}\mathbf{V}_n^n \\ \mathbf{I}_b^n\end{bmatrix}=\begin{bmatrix}\mathbf{K} \\ \mathbf{J}\end{bmatrix}(\mathbf{I}_h^n+\mathbf{I}_s^n),\quad \mathbf{K}=-\mathbf{Y}_n^{-1}\mathbf{M}_{\text{NAM}},\quad \mathbf{J}=-\mathbf{Y}_b\mathbf{M}_{\text{NAM}}^T\mathbf{Y}_n^{-1}\mathbf{M}_{\text{NAM}}+\mathbf{I}$$
    $$\mathbf{I}_h^{n+1}=(\boldsymbol{\alpha}+\boldsymbol{\beta})\cdot\mathbf{J}\cdot(\mathbf{I}_h^n+\mathbf{I}_s^n)-\boldsymbol{\alpha}(\mathbf{I}_h^n+\mathbf{I}_s^n)$$
  - 电容解耦更新与误差 [pdf:p5 Eq. (15)]、[pdf:p10 Sec. 7]：$V_n^{n+1}=V_n^n+[i_s^n(p)+i_s^n(q)]dt/C$；附录指出前向与后向欧拉相对解析解局部截断误差均为 $T_e=O(\Delta t^2)$，并写出两法差值 $T'_e=u_E(t+\Delta t)-u_B(t+\Delta t)=O(\Delta t^3)$。
- **平台与电路参数**（[pdf:p2–p3 Sec. 2, Table 1, Fig. 1–Fig. 2]）：
  - **硬件**：NI PXIe 机箱（8 GB/s）；主控 PXIe-8135（i7-3610QE 四核 2.3 GHz，100 μs）；从板 Kintex-7 XC7K410T（Fig. 2 标 7975r FPGA，160 MHz，254,200 LUT / 508,400 FF / 1,540 DSP，250 ns = 40 ticks，`<±,25,12>`）；Host PC（LabVIEW HMI，经 Router）；I/O 板接示波器（Fig. 8 屏显 `Tek PreVu`）。
  - **电路（Table 1）**：$V_g=220\text{ V}$；$L_g=L_f=1\text{ mH}$，$C_f=100\ \mu\text{F}$，$C_{dc}=800\ \mu\text{F}$，$V_{dc}=800\text{ V}$，整流器 $10\text{ kHz}$；DAB（5 台）$N_T=2:1$，$L=160\ \mu\text{H}$，$C_o=800\ \mu\text{F}$，$V_o=300\text{–}500\text{ V}$，$P_o=0\text{–}8\text{ kW}$，开关频率 $50\text{ kHz}$。
- **核心量化表**：

| 指标类别 | 原文报告数值 | 口径与出处 |
|---|---|---|
| 系统规模与拆分 | 48 节点 / 73 支路；拆为 $1\times 13^2 + 5\times 12^2$ | 整流器 8 节点 13 支路（$21\times 13$），单 DAB（$20\times 12$）[pdf:p8 Sec. 4.2, Sec. 5.1] |
| XC7K410T 资源 | FF 315,555 (62.1%)；LUT 208,527 (82.0%)；RAM 91 (11.4%)；DSP48 1,078 (70.0%) | 整站合计，Table 2 未按子系统单列 [pdf:p9 Table 2] |
| C-EMTP 步长延迟 | 38 ticks（237.5 ns @ 160 MHz） | 关键路径由中心整流器决定，小于 250 ns（40 ticks）[pdf:p8 Sec. 5.1]、[pdf:p9 Table 3] |
| 传统 EMTP 对比 | 中心整流器 118 ticks（737.5 ns）；整站超 2 μs | 相对中心整流器降低 67.8%（结论称 >65%）[pdf:p8 Sec. 5.1]、[pdf:p9 Table 3]、[pdf:p10 Sec. 6] |
| 暂态验证工况 | 2 s 投 EV4(4 kW)/EV5(5 kW)，3 s EV1 8→3 kW，4 s 切 EV3/EV5；2.0 s 单相接地 0.1 s | 示波器（25 kS/s 或 500 kS/s，100k 点）与上位机波形目视对照 PSCAD [pdf:p8–p9 Sec. 5.2–5.3, Fig. 8] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心图表/公式 | 页面核心事实 | 何时回查 |
|---|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. 1 | 题名、作者、SJTU 单位、DOI；摘要（250 ns / 100 μs、1 整流器 + 5 DAB）与背景 | 核对元数据与引文口径 |
| [pdf:p2] | Sec. 1、Sec. 2、Table 1 | 贡献综述；PXIe-8135 与 XC7K410T 规格（含 28,620 block RAMs 原文）；Table 1 电路参数 | 复核电路参数与 FPGA 总资源 |
| [pdf:p3] | Fig. 1、Fig. 2、Sec. 2–3.1 | Fig. 1 主电路与 $dq$/移相控制框图（含 $R_0$）；Fig. 2 平台框图（7975r FPGA + LabVIEW）；PXIe 8 GB/s | 核对控制拓扑与硬件连接细节 |
| [pdf:p4] | Sec. 3.1、Eq. (1)–(12)、Fig. 3 | $\mathbf{M}_{\text{NAM}}$、后向欧拉与定导纳 ADC（Fig. 3）、Eq. (7)–(12) 推导（含符号/维度笔误） | 核对 C-EMTP 矩阵推导 |
| [pdf:p5] | Sec. 3.1–3.2、Eq. (13)–(15)、Fig. 4、Sec. 4.1 | 紧凑式 Eq. (13)–(14)；直流电容解耦等效电路（Fig. 4、Eq. (15)）与扩展性说明 | 核对历史电流递推与解耦接口 |
| [pdf:p6] | Fig. 5、Sec. 4.1–4.2 | Fig. 5 整站仿真环路（含 $\mathbf{P}\&\mathbf{Q}$ 初始化）；异步 FIFO 通信；`<±,25,12>` 定点与双 DSP 占用 | 核对数据流、定点位宽与矩阵命名 |
| [pdf:p7] | Fig. 6、Sec. 4.2、Fig. 7 | Fig. 6 异步协同与 Compact Pipeline 演进；Fig. 7 三阶段 FPGA 架构（BRAM、DSP、Logic Block） | 核对流水线排程与硬件分工 |
| [pdf:p8] | Sec. 4.2、Sec. 5.1–5.2 | 48 节点/73 支路拆分；38 ticks 关键路径；传统 EMTP 1 μs/超 2 μs 口径；即插即用工况 | 核对规模拆分与工况设定 |
| [pdf:p9] | Fig. 8、Sec. 5.3、Sec. 6、Table 2–3 | Fig. 8 12 幅实测（Tek 示波器/上位机）与 PSCAD 对照波形；Table 2 资源表；Table 3 延迟表 | 核对波形屏显、资源与延迟实测 |
| [pdf:p10] | Sec. 6、Sec. 7 Appendix、作者/基金 | 结论（提速 >65%）；Appendix 解耦截断误差推导（$T_e, T'_e$）；作者简介与基金信息 | 核对误差推导原文与出版日期 |
| [pdf:p11] | References [2]–[22] | 完整参考文献（含同组 ADC/微网 FPGA 仿真 [7,13,14,20] 及 Dinavahi/Matar/Dufour 经典文献） | 追溯 C-EMTP 与 ADC 引文谱系 |
