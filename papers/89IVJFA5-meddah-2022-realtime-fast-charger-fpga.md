# Real-Time Simulation of a Fast Charger Using a Low-Cost FPGA Platform

**作者**：Karim Meddah, Hossein Chalangar, and Tarek Ould-Bachir
**出处**：IECON 2022 – 48th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2022
**DOI**：10.1109/IECON49645.2022.9968433
**Zotero key**：89IVJFA5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高频开关（HSF，≫50 kHz）变换器实时仿真需 <100 ns 步长；商用平台（Typhoon、OPAL-RT）步长为数百 ns（限 10–100 kHz），专用平台（NI PLX）昂贵，货架 FPGA 未覆盖高频 PEC [pdf:p1 Sec. I]。本文在低成本 FPGA 上以 32 ns 步长实时仿真含 100 kHz 两相交错 Boost（IBC）与 200 kHz 全桥 LLC 的快充器（EVBC） [pdf:p1 Abstract, Sec. I]。

**方法机制**：
- **MANA 与缩减**：预存有效开关组合 MANA 离散矩阵，步内化为 MVM；全桥对角二极管电流相等，每桥仅解 2 个而非 4 个二极管电流 [pdf:p2 Sec. II-A]。
- **单延迟解耦（SDD）**：借直流母线慢动态在 Cdc 处拆为 Rect-IBC 与 LLC，分别以滞后一步 vdc 电压源与 idc 电流源互耦，组合降至 16+8=24 并行求解 [pdf:p2 Sec. II-B]。
- **显式开关处理（ESH）**：阻性开关（Ron≈0, Roff≫0）配隐式积分，改据**上一时步**变量判别非控开关，免步内迭代 [pdf:p3 Sec. II-C–II-D]：整流器（Algorithm 1）比对 id[k] 与 d[k]，矛盾时下步翻转（容许 1 步导通负流/阻断正流）；移相 π 的 IBC（Algorithm 2）在 gs[k]=0 且 iL[k]≤0 时置 d[k]=0 捕 DCM；LLC 逆变假定 50% 占空比受控（含死区可改用 Algorithm 1） [pdf:p3 Sec. II-D]。
- **定点与 MVM**：矩阵 FXP 35.32、输入输出 FXP 25.22 并缩放 [pdf:p4 Sec. IV-A]；每子电路配 N 个 m-输入点积单元（DP）与 N×m ROM，调 (N, D=⌈n/N⌉) 得全并行（32 ns）与串行复用（64 ns） [pdf:p4–p5 Sec. IV-B–IV-C]。

**精确边界**：
- **已验证**：EVBC 零初值开环启动离线对比（0–0.1 s，32 ns 及 1–32 ns 扫描）与两套板卡资源综合、波形及 DAC 延迟实测 [pdf:p3–p4 Sec. III] [pdf:p5–p6 Sec. IV-C–IV-D]。
- **前置条件**：直流母线慢动态（SDD）、极小步长抑振荡与线性电压误差、LLC 无死区且 50% 占空比 [pdf:p2 Sec. II-B] [pdf:p3 Sec. II-D] [pdf:p4 Sec. III]。
- **未涵盖/未报告**：无闭环 CHIL、负载阶跃与开关损耗；原文未报告 ω、Ron/Roff、隐式积分格式、缩放系数、主频、τmin、ℓDP、`XSG` 全称及 Fig. 6/Table VI 对应板卡与配置 [pdf:p2 Table I] [pdf:p3 Sec. II-C] [pdf:p4 Table II] [pdf:p5 Eq. (4), Fig. 6] [pdf:p6 Sec. IV, Table VI]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- MANA 与更新：`A^σ x(t)=B[u(t),i_h(t)]^T`；`[i_h(t+Δt);y(t)]=[H^σ_{h,u},H^σ_{h,h};H^σ_{y,u},H^σ_{y,h}][u(t);i_h(t)]` [pdf:p2 Eq. (1)–(2)]。
- 有效开关编码：σ_rec=dec(d1–d4)∈{0,6,9,15}，σ_IBC=dec(s1d5s2d6)∈{2,6,8,9}，σ_invLLC=dec(s3–s6)∈{6,9}，σ_recLLC=dec(d7–d10)∈{0,6,9,15} [pdf:p2 Eq. (3)]。
- 最小步长：`Δt_min=τ_min·max{ℓ_DP1+D1,ℓ_DP2+D2}`（MVM1 6×6，MVM2 7×5） [pdf:p4–p5 Sec. IV-B, Eq. (4)]。

**实验配置**：
- **拓扑与参数**：子电路 1 为 vac→Rs,Ls→整流(d1–d4)→两相 IBC(L1,s1,d5; L2,s2,d6)→Cdc；子电路 2 为全桥逆变(s3–s6)→Lr,Cr,Lm→n:1 变压器→整流(d7–d10)→Cout,Rout [pdf:p2 Fig. 1]。参数：vac=110sin(ωt) V、Rs=2 Ω、Ls=1 mH、L1=L2=386 µH、Cdc=0.99 mF、Lr=62.51 µH、Cr=10 nF、Lm=160 µH、fr=201 kHz、Co=9.9 µF、Ro=151.3 Ω、n=6/5；IBC 100 kHz、LLC 200 kHz [pdf:p2 Table I] [pdf:p3 Sec. III]。
- **对照与硬件**：离线对比变步长 Simulink SPS 与 SIMBA（快 84×） [pdf:p3–p4 Sec. III]；硬件为 Eclypse Z7（Zynq-7020+Zmod-AWG 14-bit 100 MSPS 10 V，双 Zmod DAC 1411）与 Nexys-A7（Artix-7 100T+PmodDA2 12-bit 1.7 MSPS 3.3 V），用泰克示波器（500 MS/s，199.991 kHz）与 Analog Discovery 2 实测 [pdf:p5 Sec. IV-C–IV-D, Fig. 6–7] [pdf:p6 Fig. 8]。

**核心量化表**（FP=Fully Parallel，S/P=Serial/Pipelined） [pdf:p4 Table II–III] [pdf:p5 Table IV, Sec. IV-D] [pdf:p6 Table V–VI]：

|2-范数误差|iL1|iL2|ir|im|vdc|vout|
|---|---|---|---|---|---|---|
|Error XSG-SPS (32 ns)|7.15%|7.62%|4.41%|5.89%|0.19%|3.74%|
|Error XSG-SIMBA (32 ns)|7.65%|7.89%|6.12%|7.76%|0.12%|3.62%|
|SIMBA vs. SPS (变步长)|0.01%|0.02%|0.73%|0.73%|0.07%|0.42%|
|FPGA vs. Offline ESH|4.41e-2%|原表未单列|1.91e-2%|1.97e-2%|1.89e-2%|1.9e-2%|

|硬件指标|Zynq-7020 FP|Zynq-7020 S/P|Artix-7 FP|Artix-7 S/P|
|---|---|---|---|---|
|(N,D) Rect-IBC; LLC|(6,1);(7,1)|(1,6);(1,7)|(6,1);(7,1)|(1,6);(1,7)|
|Time-step|32 ns|64 ns|32 ns|64 ns|
|LUTs|3,360 (5.30%)|489 (0.77%)|3,360 (5.30%)|489 (0.77%)|
|Registres|4,949 (3.90%)|2,125 (1.68%)|4,896 (3.86%)|2,005 (1.58%)|
|BRAMs|1 (0.71%)|7 (5%)|1 (0.74%)|7 (5.18%)|
|DSP Blocks|144 (65.45%)|44 (20%)|144 (65.45%)|44 (18.32%)|
|Cost (USD)|580|同左|340|同左|
|DAC 延迟;满量程|150 ns;10 V|原表未单列|2100 ns;3.3 V|原表未单列|

**原稿口径微差**：(1) Eclypse 成本 Table V 印 580 USD，正文写 about 540 USD [pdf:p6 Sec. IV-D, Table V]；(2) Fig. 8 图注称 Eclypse 橙线、Nexys-A7 蓝线，截图箭头却将慢速橙线（ΔX=2.098 µs, 3.29 V）标为 Nexys A7-PmodDA2、快速蓝线（Δ=10.81 V）标为 Eclypse-Zmod AWG [pdf:p6 Fig. 8]；(3) 正文称 5 状态且 ir 误差尤大、结论称误差 <3.8%，Table II/III 实列 6 变量且 iL1/iL2（7.15%–7.89%）高于 ir（4.41%–6.12%），3.8% 仅对应电容电压 [pdf:p3 Sec. III] [pdf:p4 Table II] [pdf:p6 Sec. V]；(4) 复用方案 Table IV 称 Fully Pipeline、Table V 称 Serial/Pipelined，Fig. 1 标 Cout/Rout 而 Table I 标 Co/Ro，Table V 两芯片 FP 的 LUT/DSP 百分比均印 5.30%/65.45% [pdf:p2 Fig. 1, Table I] [pdf:p5 Table IV] [pdf:p6 Table V]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. I|元数据、IECON 2022 页眉、DOI、背景与平台分类|核对作者、出处与实印 DOI|
|[pdf:p2]|Fig. 1, Table I, Eq. (1)–(3)|EVBC 电路（SDD 分区）、参数表、MANA 与编码|核对拓扑、参数与 Eq. (3)|
|[pdf:p3]|Algorithm 1–2, Sec. II-C–III|开关对比、ESH 整流器/IBC 伪代码与离线工况|核对 Algorithm 1/2 与 DCM|
|[pdf:p4]|Table II–III, Fig. 2–5|误差表、0–0.1 s 波形、振荡、步长曲线与 MVM|看 Fig. 3/4 与 Fig. 5 框图|
|[pdf:p5]|Eq. (4), Fig. 6–7, Table IV|步长公式、示波器波形、(N,D) 表与板卡实物照|核对实测读数与 DAC 接口|
|[pdf:p6]|Fig. 8, Table V–VI, Sec. V, Refs|延迟截图、资源成本与误差表、19 篇参考文献|核查 Fig. 8 与 Table V 差异|
