# Hardware-In-the-Loop Simulation of a High Frequency Interleaved Converter based on a Low-Cost FPGA Platform

**作者**：Téo Robert, Romain Monthéard, Valentin Combet, Mathieu Gavelle
**出处**：IECON 2022 – 48th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2022
**DOI**：10.1109/iecon49645.2022.9968950
**Zotero key**：NC5SKSIT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：100 kHz 宽禁带变换器 HIL 仿真需亚微秒步长（< 开关周期 1/20）与低延迟；CPU 多在微秒级以上，商用高端仿真器多限 ~200 ns 且伴随离散电路（ADC）法易生非物理振荡 [pdf:p1 Sec. I]。本文用 Artix-7 FPGA 实现 50 ns 求解器，验证 C2000 驱动的交错图腾柱 GaN PFC 闭环控制 [pdf:p1 Abstract]。
- **方法机制**：
  1. **建模与离散**：对单相 3.3 kW、230 V/50 Hz、380 V DC、100 kHz 三相交错无桥图腾柱 PFC（工频臂 leg 0、高频臂 legs 1–3）建四阶开关状态方程 [pdf:p1–p2 Sec. II]，用 A 稳定、无梯形法振荡的一阶后向欧拉（BE）离散并离线预存各构型逆矩阵 [pdf:p2 Sec. III-A]。
  2. **约简与定点化**：排除禁止直通态，将双管全断态按上一拍电流极性重定向至体二极管导通态，归约为 15 矩阵并化简 1/0 省 DSP [pdf:p2 Sec. III-B]；32 位定点（20 位小数）配合移位缩放与 ±2048 偏置适配单极性 ADC/DAC [pdf:p3 Sec. IV-A–IV-B]。
  3. **多维验证**：对比 Simscape SPS 做均差与 FFT 拆解，实测 DAC 及链路延迟，并与小信号模型及 3.3 kW 实机对比 Bode 图 [pdf:p3–p6 Sec. V–VI]。
- **精确边界条件**：
  - **已验证范围**：XC7A100T（VHDL、Vivado 标准流程）50 ns 步长开/闭环 HIL 稳态及 10 Hz–30 kHz Bode（实机 ~600 Hz–10 kHz）[pdf:p3–p6 Sec. IV–VI]。
  - **显式前置条件**：二极管主要于死区导通，按上一拍电流极性判态；驱动禁止直通 [pdf:p2 Sec. III-B]；FPGA/MCU 异步，20 MHz 采样 PWM 致 1.6 kHz 倍频混叠 [pdf:p4 Sec. V-B]；函数发生器供 $V_{AC},I_{DC}$ 并馈 MCU [pdf:p3 Sec. IV-B]。
  - **本文未涵盖或未报告**：未报 $L_1$–$L_3$、$r_1$–$r_3$、$C$、死区、ADC/DAC 型号位宽与 ADC 转换时间、C2000 型号与控制参数、FPGA 主频及流水拍数（仅给 50 ns 步长、20 MHz 采样、5 ns WNS）、负载阶跃、故障、电压外环带宽及混叠抑制实现 [pdf:p3–p6 Sec. IV–VII]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 大信号 [pdf:p2 Eq. (1)–(5)]：$\dot{X}=M_rA_rX+M_rB_rU$，$Y=CX$；$X=[i_{L1},i_{L2},i_{L3},v_C]^T$，$U=[v_{AC},i_{DC}]^T$，$Y=[X^T,i_{AC}]^T$，$M_r=\mathrm{diag}(L_1^{-1},L_2^{-1},L_3^{-1},C^{-1})$，$B_r$ 前三行 $[1,0]$、末行 $[0,-1]$，$A_r$ 对角 $(-r_1,-r_2,-r_3,0)$、四列 $G_0-G_i$、四行 $G_i-G_0$。
  - BE 离散 [pdf:p2 Eq. (6)]：$v=\mathcal{M}^{-1}b$，$y=Cv$，$b=X_k+hM_rB_rU_{k+1}$，$\mathcal{M}=I-hM_rA_r$，$h=50$ ns（$v=X_{k+1},y=Y_{k+1}$）。
  - 定点式 [pdf:p3 Eq. (7)]：$x=c_{31}2^{11}+\cdots+c_{20}+c_{19}2^{-1}+\cdots+c_02^{-20}$，范围 $[-2048,2048]$、精度 $5\times10^{-7}$。
  - 小信号 [pdf:p5 Eq. (8)–(13)]：$\tilde{i}_{AC}/\tilde{d}=H(s)G_d(s)$（$G_d$ 为 PWM 延迟）；$\dot{\tilde{X}}=MA\tilde{X}+MB\tilde{U}$，$\tilde{Y}=C\tilde{X}$，$\tilde{X}=[\tilde{i}_L,\tilde{v}_C]^T,\tilde{U}=\tilde{d},\tilde{Y}=\tilde{i}_{AC}$，$M=\mathrm{diag}(L^{-1},C^{-1})$，$A$ 行 $[-r,-D]$ 与 $[3D,-I_{DC}/V_C]$，$B=[-V_C,3I_L]^T$，$C=[3,0]$。
- **配置与接口**：XC7A100T + TI C2000（参考设计 [13]，电流环带宽 ~7 kHz、相位裕度目标 45°）[pdf:p1 Sec. I] / [pdf:p5 Sec. VI-D]；模拟缩放：$V_{AC}'$ 经 $U-2048,1/4,2^{20}$；$I_{DC}'$ 经 $1/128,2^{20}$；$V_{DC}$ 经 $2^{-20},4$；$I_{AC}$ 经 $2^{-20},64,U+2048$ [pdf:p3 Fig. 3]；对照 SPS `ode23tb` 与 3.3 kW 样机 [pdf:p3–p4 Sec. V–VI]。

**表 1：XC7A100T 资源与时序** [pdf:p3 Table I & Sec. IV-C]

| 资源 | 已用 | 总量 | 占比 | 备注 |
|---|---|---|---|---|
| LUT / FF | 1656 / 601 | 63400 / 126800 | 2.61% / 0.47% | 15 矩阵约简保低 LUT |
| DSP / IO | 48 / 25 | 240 / 210 | 20% / 11.90% | 乘加耗 DSP；IO 限并行 DAC |
| BUFG / MMCM | 3 / 1 | 32 / 6 | 9.38% / 16.67% | WNS = 5 ns（标准实现） |

**表 2：核心量化指标** [pdf:p2–p6 Sec. III–VII]

| 维度 | 指标 | 原文数值 | 条件与页码 |
|---|---|---|---|
| 实时性 | 步长 / 步数 | 50 ns / 200 步 | 100 kHz 开关 [pdf:p2] |
| 精度 | 1 ms 平均电流误差 | < 2%（结论述 2%） | 对照 SPS `ode23tb` [pdf:p3] / [pdf:p6] |
| 频谱 | 谐振、混叠、纹波、DAC | ~200 Hz、1.6 kHz、300 kHz、>3 MHz | 1.6/300 kHz 含倍频；62 周期混叠，DC 14 A [pdf:p3–p4] |
| 延迟 | 分解 / 估计总延迟 | 50+50+340+~100+600 ns / ~1.14 µs | 同步+求解+50 MHz DAC 17 周期串行+转换+满量程建立；未计 ADC [pdf:p5] |
| 动态 | 7 kHz 相位裕度退化 | < 5°（目标 45°） | 占空比至输入电流 Bode [pdf:p5] |
| 闭环 | 输出电压 / 输入电流 | 380 V DC / ~14 A RMS | AC/DC 闭环复现三相电感电流不平衡 [pdf:p5–p6] |

- **原稿口径注记**：(1) [pdf:p4 Fig. 5] 题含 `output voltage`，实图仅绘 0–15 A 电流（`input`/`inductor current`）；(2) [pdf:p4 Fig. 4] 题为 `FFT of inductor current`，正文据此论 14 A 直流与 300 kHz 交错输入纹波 [pdf:p4]；(3) [pdf:p3 Eq. (7)] 未写最高位补码负号，精度 $5\times10^{-7}$ 属 $2^{-20}$ 半 LSB 量级；(4) [pdf:p3 Fig. 2] 图标 $\mathcal{M}$，正文明确存 $\mathcal{M}^{-1}$ [pdf:p2]；(5) [pdf:p5 Eq. (13)] 将 $C$ 排为列向量且 $B$ 写 $-Vc$。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 内容摘要 | 回查场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I–II；DOI | 题名、CEA 作者、IECON 2022、HIL 综述与 PFC 规格 | 核对元数据与引言归类（RTS 200 ns） |
| [pdf:p2] | Sec. II–III；Fig. 1、Eq. (1)–(6) | 图腾柱 PFC 原理图、大信号模型、BE 与 15 矩阵约简 | 核对一次接线（$G_0$–$G_3,L_1$–$L_3,R_1$–$R_3$）与判态 |
| [pdf:p3] | Sec. IV、V-A；Fig. 2–3、Eq. (7)、Tab. I | 求解器框图、定点、I/O 缩放、XC7A100T 资源表 | 核查资源占用、I/O 系数与架构 |
| [pdf:p4] | Sec. V-A–VI-B；Fig. 4–7 | FFT、HIL/离线波形、PWM 混叠、3.3 kW 样机照 | 核对 Fig. 4–5 微差、混叠与实物图 |
| [pdf:p5] | Sec. VI-B–VI-D；Fig. 8–10、Eq. (8)–(13) | 延迟框图、DAC 实测与 SPI、小信号与 Bode 图 | 核实 1.14 µs 延迟、DAC 建立与频响 |
| [pdf:p6] | Sec. VI-D、VII、Ref. [1]–[16]；Fig. 11 | AC/DC 闭环波形、结论与 16 篇文献 | 查看闭环稳态与三相不平衡 |
