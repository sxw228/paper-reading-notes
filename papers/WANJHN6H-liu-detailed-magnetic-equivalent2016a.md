# Detailed Magnetic Equivalent Circuit Based Real-Time Nonlinear Power Transformer Model on FPGA for Electromagnetic Transient Studies

**作者**：Jiadai Liu, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 63, No. 2, pp. 1191–1202
**年份**：2016
**DOI**：10.1109/tie.2015.2477487
**Zotero key**：WANJHN6H
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：集总模型（BCTRAN）忽略铁心几何与磁通分布；2-D/3-D FEM 难实时化；RTDS 实时 UMEC 仅含分段线性饱和，省略磁滞与涡流且受串行更新求逆限制 [pdf:p1–p2]。本文在 FPGA 以全并行流水 32 位浮点硬件实现高分辨率磁等效电路（HR-MEC）非线性频率相关变压器实时模型 [pdf:p1–p2]。
- **方法机制**：
  1. **HR-MEC 与诺顿等效**：三相三柱每相原/副绕组各分 2 子线圈，含 12 绕组与 2 铁轭非线性磁导、12 漏磁与 3 零序线性磁导 [pdf:p2–p3 Fig. 1–2]；由高斯与法拉第定律经梯形积分导出逐拍时变 6×6 导纳阵 $Y_T(t)$ 与历史项 $I_{\mathrm{histT}}(t)$ [pdf:p3–p4 Fig. 3]。
  2. **磁滞与涡流**：Preisach 单元（PHU）基于双曲主回线与反转点次级轨迹逐拍更新 $P^M$ [pdf:p5–p6]；端口耦合 4 节级联 $R$-$L$ Cauer 电路模拟涡流（称 200 kHz 内误差 <5%），离散后并入 $I_{\mathrm{histE}}(t)$ [pdf:p6 Fig. 7]。
  3. **专用硬件**：32 位浮点 VHDL + ISE Coregen 算子实现 [pdf:p1] [pdf:p9]。流水稀疏-稠密矩阵乘（SMxDM）配 3-RAM 存储，MAC 将浮点积转 130 位定点经双反向复位累加器单周期无停顿累加后转回浮点 [pdf:p4–p5 Fig. 4–6]；片上无主机并行 LU（LUD，PE/MUE）与前后代换（FWS/BWS）兼作求逆（IMC）与节点求解，由 Supervisor FSM（S0–S8，核心 S1–S7）调度 [pdf:p6–p8 Fig. 8–10]。
- **精确边界条件**：
  - **已验证范围**：VC707（XC7VX485T，90 MHz）以 3-D JMAG FEM 验证单台 187.5 MVA 空载合闸涌流（暂/稳态及 1–6 次谐波） [pdf:p9–p10]；3 变 3 线网演示 T2 副边三相接地在 T3 原边的示波器暂态 [pdf:p8–p10]。
  - **显式前置条件**：需铁心几何与材料参数 [pdf:p1] [pdf:p11]；初始磁通须赋极小非零值，否则 $P=0$ 致 $A^TPA$ 奇异不可逆 [pdf:p10]；限三相三柱双绕组 Y-Y、每绕组 2 子线圈 [pdf:p2–p3] [pdf:p11]。
  - **本文未涵盖或未报告**：未报 FPGA 算例步长 $\Delta t$（仅报单步 34 μs 与 FEM 500 μs） [pdf:p9]；未给 Preisach $a_u,b_u,c_u$、Cauer $R/L$、匝数及初始磁通值 [pdf:p5–p6] [pdf:p10–p11]；未披露 PHU 由 $\phi^M$ 反求 $i_m$ 硬件电路 [pdf:p6–p7]；Table I 仅单模块资源，未报 3 变整网汇总及复用策略 [pdf:p9]；故障算例无 FEM/离线对比，未做闭环保护 HIL 或多绕组扩展 [pdf:p10–p11]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式

- **HR-MEC 与诺顿等效**（区分黑板粗体 $\mathbb{P}$ 与磁导 $P$） [pdf:p3–p4]：
  $$\phi=\mathbb{P}PNi,\ \mathbb{P}=I-PA(A^TPA)^{-1}A^T,\ \phi^M=\mathbb{P}^{\mathrm{MM}}P^MN^Mi^M$$
  $$i_T=Y_Tv_T+I_{\mathrm{histT}},\ Y_T=\tfrac{\Delta t}{2}Z_{\mathrm{HR-MEC}}^{-1},\ I_{\mathrm{histT}}=Z_{\mathrm{HR-MEC}}^{-1}\phi_{\mathrm{hist}}^M,\ \phi_{\mathrm{hist}}^M(t)=\tfrac{\Delta t}{2}v_T(t-\Delta t)+N_Z\phi^M(t-\Delta t)$$
- **Preisach 磁滞、涡流与 LU** [pdf:p5–p8]：
  $$\phi_{p\_m}(i_m)=\tfrac{1}{2}\sum_{u=1}^{3}a_u[\tanh(b_ui_m)+c_u\mathrm{sech}^2(b_ui_m)],\ P_k=\phi_k^M/(i_{mk}N_k)$$
  $$\phi_{p\_u/d}=\mp\phi_{p\_m}(\mp i_m)\mp\phi_{p\_m}(\pm i_r)+\phi_r\pm 2K(\mp i_r)K(\pm i_m),\ K_l(x)=\sqrt{\phi_{p\_m}(-x)}(x<0);\tfrac{\phi_{p\_m}(-x)+\phi_{p\_m}(x)}{2\sqrt{\phi_{p\_m}(x)}}(x>0)$$
  $$I_{\mathrm{histE}}(t)=G_Ev_E(t-\Delta t)+I_{\mathrm{histE}}(t-\Delta t),\ G_E=\mathrm{diag}\{\tfrac{\Delta t}{2L_j}\}_1^4;\ Yv=i-I_{\mathrm{hist}},\ l_{p,k}=\tfrac{y_{p,k}}{y_{k,k}},\ y_{p,q}\leftarrow y_{p,q}-l_{p,k}u_{k,q}$$

### 实验配置

- **平台与 FEM**：VC707(XC7VX485T)，ISE Coregen 算子 500 MHz，整机 90 MHz，经 DAC 接示波器 [pdf:p7] [pdf:p9–p10]。JMAG 187.5 MVA 半模型(0.15 m、37,750 单元、7,753 节点，NR 上限 50)，i7/8 GB 跑 4 s($\Delta t=500\ \mu\text{s}$)近 13 h [pdf:p9]。
- **参数**：柱 3.59 m、轭 2.66 m、截面 0.454 m² [pdf:p11]。励磁：G=130.6 kV，T1 187.5 MVA(65/450 kV)，t=0.05 s 合 SW1(SW2 断) [pdf:p9] [pdf:p11]。故障网：G=10 kV，T1–T3 187.5 MVA Y-Y(漏抗 0.113 p.u.；65/350、350/60、350/100 kV)，L1–L3 长 10/200/160 km(零模 5.819e-7 H/m、0.012e-8 F/m；正序 1.556e-7 H/m、0.0194e-8 F/m)，Load1=100 Ω，Load2=50 Ω+10 mH，t1=2 s T2 副边接地 [pdf:p8] [pdf:p10–p11]。

### 核心量化表

**表 A：模块级资源与算子（XC7VX485T，Table I 原图）** [pdf:p9 Table I]

|模块|Regs|LUTs|BRAM/FIFO|DSP48E1|BUFG|Add|Mul|Div|
|---|---|---|---|---|---|---|---|---|
|HR-MEC|79160(13%)|122255(40.3%)|85(2.8%)|746(26.6%)|12(37.5%)|147|146|34|
|Net Solver|15996(2.6%)|26221(8.6%)|21(0.7%)|151(5.4%)|1(3.1%)|37|36|11|
|Trans Line|2600(0.4%)|6434(2.1%)|22(0.7%)|32(1.1%)|3(9.3%)|6|10|0|
|Source|851(0.1%)|9787(3.2%)|1(0.0%)|6(0.0%)|0(0.0%)|2|1|0|

**表 B：延迟、算力与精度**

|指标|量化结果与来源|
|---|---|
|FSM 周期|S1:191;S2:211;S3:1970;S4:226;S5:49;S6:87;S7:268 [pdf:p9 Fig. 13]|
|延迟/算力|标称 3000 周期；90 MHz 34 μs；5816 FLOPs/步(0.17 GFLOPS) [pdf:p9 Fig. 13]|
|MAC 流水|10 周期(乘 5+浮转定 2+130 位累加 1+定转浮 2) [pdf:p5 Fig. 5–6]|
|FEM/谐波|c 柱峰值近 2.6 T；暂态(0.04–0.2 s)/稳态(3.5–4 s)最大差 9%/11%(c 相基波) [pdf:p8–p10]|
|故障响应|T3 原边电压达稳态 121%，t2=2.16 s 恢复(20 ms/20 kV/39 A 每格) [pdf:p10 Fig. 15]|

- **原稿微差**：① `rmcfg` 正文 20 位(1+11+8)，Fig. 5(a) 标 21 位(8+12+1) [pdf:p4–p5]；② 式 (16) 直跳 (19) 缺 (17)/(18)，后文仍引 `(17)` [pdf:p4] [pdf:p6–p7]；③ Fig. 13 分段和 3002 周期，汇总标 3000 周期，90 MHz 理论 33.33 μs 而报 34 μs，图注误写 `FSM in Fig. 8`(实 Fig. 9) [pdf:p7] [pdf:p9]；④ p6 重印 `\phi_{p_u}` 与 `v_{v2}`，Fig. 14(a) 负纵轴 `300` 漏负号 [pdf:p6] [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|内容|直看场景|
|---|---|---|---|
|[pdf:p1]|题录、Sec. I|原题、作者、TIE 2016 DOI、综述|元数据与背景|
|[pdf:p2]|Fig. 1、Sec. II-A|5 项贡献、三维磁通与磁导分类|三维磁路划分|
|[pdf:p3]|Fig. 2、式(1)–(11)|双子线圈 HR-MEC 与矩阵推导|区分 $\mathbb{P}$ 与 $P$|
|[pdf:p4]|Fig. 3、式(12)–(22)|梯形离散、诺顿电路与 SMxDM|接口与公式跳号|
|[pdf:p5]|Fig. 4–6、式(23)|稀疏存储、SMxDM、130 位 MAC|周期与位宽差|
|[pdf:p6]|Fig. 7、式(24)–(29)|4 节 Cauer、次级轨迹与 $K_l(x)$|文本缺失根号|
|[pdf:p7]|Fig. 8–9、式(30)|全系统硬件总图与 Supervisor FSM|数据流与调度|
|[pdf:p8]|Fig. 10–12、式(31)–(39)|LU 框图、JMAG 磁密、3 变 3 线网|LU、磁密与接线|
|[pdf:p9]|Table I、Fig. 13|嵌入图：模块资源表与 S1–S7 周期|必看：无文本层|
|[pdf:p10]|Fig. 14–15、Sec. IV/V|合闸谐波对比、故障示波器图|误差与示波刻度|
|[pdf:p11]|Appendix、Ref.[1]–[34]|结论、铁心与算例参数、前 34 文献|算例电气参数|
|[pdf:p12]|Ref.[35]–[42]、简介|余下 8 文献(含前作[36])与简介|前作与作者|
