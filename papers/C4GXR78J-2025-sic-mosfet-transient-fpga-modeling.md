# An Accurate SiC MOSFET Transient Modeling Method for the FPGA-Based Real-Time Simulation of Power Electronic Converters

**作者**：Shinan Wang, Xizheng Guo, Yueqing Chen, Zonghui Sun, Xiaojie You
**出处**：IEEE Open Journal of Power Electronics, Vol. 6, pp. 344–353
**年份**：2025
**DOI**：10.1109/OJPEL.2025.3538881
**Zotero key**：C4GXR78J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 问题与机制
SiC MOSFET 开关瞬态常在 200 ns 内完成；ADC 与 Ron/Roff 无法刻画结电容充放电、过冲与损耗，离线高阶模型 [11] 难以 ≤10 ns 实时求解，既有器件级实时模型受限于 FE 稳定性、较大步长（25–50 ns）或未覆盖低载流/小栅阻与死区不足工况 [pdf:p1–p3 Sec. I, Table 1]。本文方案含三环节：
1. **分段状态方程**：基于含寄生参数半桥电路，将开通分为 Phase I–V；关断在 Phase I–II 后按载流、栅阻与死区分为 Phase III-a（高载流/大栅阻，DL 先于沟道关断导通）、Phase III-b（低载流/小栅阻，沟道先于 DL 导通而关断）、Phase IV（死区不足致下管提前导通硬开关）及 Phase V（拖尾振荡），以状态量与栅信号切换降阶求解 [pdf:p2–p5 Sec. II, Fig. 1–4]。
2. **非线性查表**：Ciss 取常数，Coss(vds)、Crss(vds) 按手册做平滑样条插值，离线预算 800 个 vds 点的后向欧拉（BE）状态方程系数并存入 FPGA LUT；转移特性在 ich=iL/2 处切线线性化求 gfs 与 Vmiller [pdf:p5–p6 Sec. III-A–B] [pdf:p8 Sec. IV-B]。
3. **SCTL 与 LIM 解耦**：在 XC7K325TFFG900-2 上用 Verilog 实现无流水线单周期定时循环（SCTL，100 MHz / 10 ns）：上升沿以非阻塞状态机判别阶段并更新状态，下降沿经 case() 与 readmemb() 查 LUT 并行 BE 求解，单路径每步仅一次 DSP48 乘法（每通道 2 个 25×18-bit DSP48 + 1 进位链）；器件与无源网络均用 BE 离散，由延迟插入法（LIM，z⁻¹ 寄存器交互 vds、vdc、iL）解耦并行 [pdf:p5–p6 Sec. III, Fig. 6]。

### 边界、未报告项与原稿微差
- **假设与局限**：同桥臂上下管对称；忽略栅极寄生电感解耦栅极与功率回路；硬开关排除直通（下管信号最早在 Phase II 后变高）；不含电热耦合 [pdf:p3 Sec. II-A] [pdf:p4–p5 Sec. II-B-2] [pdf:p10 Sec. V]。10 ns 步长保持时长与损耗精度，但过冲误差较 1 ns 增大且难以精确捕捉高频拖尾振荡 [pdf:p7 Sec. IV-A, Fig. 7(c)]。
- **未报告项**：未给出 Vivado 时序（WNS、fmax）与 BRAM 占用（Table 6/8 未单列）；未写明 LLC 样机 SiC MOSFET 与 DAC 型号；未列离散矩阵 (A, B) 显式公式 [pdf:p6 Sec. III-B] [pdf:p8–p9 Table 6–8, Fig. 11]。
- **原稿内部微差**：(1) 定点位宽在 [pdf:p6 Sec. III-B] 写 36-bit（LUT 18-bit），在 [pdf:p8 Sec. IV-B] 写 35-bit；(2) [pdf:p8 Table 6] 中 DPT 的 DSP48 为所提 188(22.38%) vs [11] 的 389(46.31%)（占比差 23.93 百分点，相对降幅 51.67%），而 [pdf:p9 Sec. IV-B] 称“reduced by 23.93%”；(3) [pdf:p2 Sec. I] 称 [15] 用 FE 解耦，[pdf:p3 Table 1] 标其离散法为 BE；(4) [pdf:p4 Sec. II-B-2] 称关断分 4 阶段，实际与 [pdf:p5 Fig. 4] 为 Phase I、II、III-a/b、IV、V；(5) [pdf:p8 Table 4] 开通列沿用 δtrv、δtdi，关断列 7~10 A、20~25 A 数值与 [pdf:p7 Table 3] 离线 10 A、25 A 一致。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
总电感 Lstray=Lbus+Ld_H+Ld_L+Ls_H+Ls_L，总栅阻 Rg=Rg(in)+Rg(ext) [pdf:p3 Sec. II-A]。
- **开通与栅极**：(1)–(2) vgs=vdr−Rg·ig，ig=Ciss·dvgs/dt；(3)–(4) ich=gfs(vgs−Vth)，vds+Lstray·did/dt+Rd·id=Vdc+vd(on)；(6),(8) Coss_L·dvds_L/dt=id−iL，Lstray·d²id/dt²+Rd·did/dt+dvds_H/dt+dvds_L/dt=0；(9)–(10) 开通 IV 含 Coss·dvds/dt 与 Rg·Crss·dvds/dt [pdf:p3–p4 Eq. (1)–(10)]。
- **关断与拟合**：(11)–(12) 关断 II 含 id+Coss_L·dvds_H/dt=iL；(13) III-a ig=−Crss·dvds/dt；(14) III-b id=Coss·dvds/dt−Crss·dvgs/dt；(15) IV 硬开关 Coss_L·dvds_L/dt=−vds_L/Rds(on)；(16) V id=Coss·dvds/dt；(17)–(19) ich=kfs(vgs−Vth)²，gfs=√(2kfs·iL)，Vmiller=iL/gfs+Vth [pdf:p4–p5 Eq. (11)–(19)]。

### 实验配置与核心量化表
- **平台**：MATLAB/Simulink(1/10 ns)；XC7K325TFFG900-2(203,800 LUTs/407,600 FFs/445 BRAMs/840 DSP48s/500 IOs)+14-bit DAC+示波器 [pdf:p5 Sec. III] [pdf:p8–p9 Table 6, Fig. 11]。
- **DPT(FF6MR12KM1P)**：vdc=600 V, Lload=78~500 μH, Rload=10 mΩ, Rg=5+1 Ω, vdr=-5~+15 V, Vth=3.45 V, Lbus=50 nH, Rbus=10 mΩ, Rds(on)=8.81 mΩ, Ld=9 nH, Ls=8.5 nH [pdf:p7 Table 2]。
- **LLC**：Lr=3 μH, Lm=450 μH, Cr=8 nF, Co=650 μF, Ro=9 Ω, n=1.25, us=375 V, CW=1525.5 pF, Ferrite UU93/76/30 [pdf:p9 Table 7]。

| 算例与对比 | 指标 | 实测 / 报告数值 | 定位 |
|---|---|---|---|
| DPT 离线低载流关断(5–25 A)所提 vs 传统 | (δtrv,δtdi) | 5 A：(3.7%,6.7%) vs (58.0%,28.8%)；10–25 A：所提 0.7–5.4%/1.2–6.6% vs 传统 14.4–19.4%/5.0–29.3% | [pdf:p7 Table 3] |
| DPT 开关损耗(1/10 ns vs 实验) | 最大误差 | 低载流 ≤0.167 mJ(≤20%)；高载流 ≤0.382 mJ(≤10%)；10 ns 较 1 ns 无显著增长 | [pdf:p7–p8 Sec. IV-A, Fig. 8] |
| DPT 实时(10 ns，7–105 A 四档)vs 实验 | 时间/RMS 误差 | 开通：δtrv 1.0–6.1%, δtdi 3.4–8.7%, RMS vds 4.16–5.26%, id 5.03–8.02%；关断：δtrv 0.9–5.4%, δtdi 2.5–9.8%, RMS vds 2.64–6.45%, id 3.16–7.43% | [pdf:p8 Table 4–5] |
| DPT 资源(10 ns)所提 vs [11] | LUT/FF/DSP/IO | 14,644(7.19%)/1,364(0.33%)/188(22.38%)/36(7.2%) vs [11] 13,523(6.64%)/1,772(0.43%)/389(46.31%)/36(7.2%)；BRAM 未单列 | [pdf:p8 Table 6] |
| 全桥 LLC 资源(10 ns) | LUT/FF/DSP/IO | 27,965(13.72%)/2,082(0.51%)/359(42.74%)/36(7.2%)；BRAM 未单列 | [pdf:p9 Table 8] |
| 全桥 LLC 实时 vs 实验 | RMS(iLr,vds) | 200 kHz/250 ns 死区：(6.63%,2.54%)；250 kHz/100 ns 硬开关：(6.72%,3.57%) | [pdf:p10 Table 9] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心定位与回查要点 |
|---|---|
| [pdf:p1] | 元数据、Abstract、Sec. I：作者、基金 L247004、DOI 与动机。 |
| [pdf:p2] | Sec. I、II-A、Fig. 1：[11]–[18] 述评与含寄生半桥电路。 |
| [pdf:p3] | Table 1、Fig. 2、Eq. (1)–(8)：RTS 对比、开通波形与方程。 |
| [pdf:p4] | Fig. 3、Sec. II-B、Eq. (9)–(14)：关断双模式/硬开关波形与方程。 |
| [pdf:p5] | Fig. 4–5、Eq. (15)–(19)、Sec. III：切换总图、拟合与芯片规格。 |
| [pdf:p6] | Fig. 6、Sec. III-B：10 ns SCTL 时序、LIM 框图、36-bit 乘法器。 |
| [pdf:p7] | Fig. 7、Table 2–3、Sec. IV-A：DPT 参数、低载流误差、1/10 ns 对比。 |
| [pdf:p8] | Fig. 8–9、Table 4–6、Sec. IV-B：损耗、波形、资源表、35-bit/800 点。 |
| [pdf:p9] | Fig. 10–12、Table 7–8、Sec. IV-C：LLC 拓扑/实验台/资源/波形、23.93%。 |
| [pdf:p10] | Table 9、Sec. V、Refs [1]–[20]：LLC 误差、未来工作与文献。 |
