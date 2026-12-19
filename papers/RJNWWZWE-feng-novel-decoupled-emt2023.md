# A Novel Decoupled EMT Approach and Parallel Simulation Framework for Modularized Solid-State Transformers

**作者**：Moke Feng, Chenxiang Gao, Jianzhong Xu, Chengyong Zhao, and Gen Li
**出处**：IEEE Transactions on Power Delivery, vol. 38, no. 5, pp. 3285–3295
**年份**：2023
**DOI**：10.1109/TPWRD.2023.3271027
**Zotero key**：RJNWWZWE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：MSST/PET 子模块含大量开关、电容、电感及高频多绕组变压器，导致：（1）宽频解析式难建；（2）详细模型（DM）导纳阵庞大，数秒仿真耗时数小时至数天；（3）高频变载波 1–20 kHz，按每周期 40 点需 1.25–25 µs 步长 [pdf:p1 Sec. I]。AVM 忽略开关与电容纹波，无法用于工况突变与故障分析；既有高速等效模型（HEM）中，[23] 在绕组端用历史电压直接解耦，方波跳变致数值失稳，[24] 整体等效未解耦，负担仍重且缺通用并行框架 [pdf:p2 Sec. I-A–B]。

**方法三环节**：
1. **多绕组变 UMEC 建模**：计及铁芯几何（$L_i,A_i,N_i$）、漏磁通与非线性 $B\text{–}H$ 曲线，由磁势平衡与关联矩阵 $A$ 得磁通-电流关系，梯形积分离散为耦合诺顿等效 $i_w=Y_{ww}v+J_w$，每步按绕组电流更新 $P,Q,Y_{ww},J_w$ [pdf:p3–p4 Sec. II, Fig. 2–6]。
2. **割集矩阵电容解耦**：因绕组直接历史值解耦（Eq. (15)）易失稳，改在直流电容处解耦；将器件与 UMEC 转为 ADC 及有向图，列基本割集矩阵 $Q$ 与 KVL/KCL 方程，舒尔补消去内部树支得缩减等效 $(Y_{\rm reduced},I_{sr})$，再以历史电压解耦变压器与 H 桥 [pdf:p4–p5 Sec. III-A, Fig. 7–9]。
3. **CPU 多核并行与 CHB-MAB-MSST 实现**：单步含（a）算 UMEC；（b）电容解耦；（c）首级节点消去；（d）级联/并联成桥臂等效并按 [24] 加闭锁电路；（e）EMT 求解；（f）逆路径更新历史量。子模块独立，（a）–（c）与（f）多核并行 [pdf:p5–p7 Sec. III-B, IV, Fig. 10–14]。用于河北示范 CHB-MAB-MSST（三相 CHB 经四绕组变接公共 LVDC，三相 DC-AC 共触发），A/B/C 串联、LVDC 并联且保完整外端口 [pdf:p1 Sec. I]、[pdf:p2 Fig. 1]、[pdf:p6–p7 Sec. IV]。

**验证边界、未报告项与口径注记**：
- **范围与前提**：全部算例在离线 PSCAD/EMTDC 验证（4–30 模块/桥臂）；依赖原拓扑与控制稳定，且步长须足以分辨高频 PWM 载波 [pdf:p6–p10 Sec. V–VI]。
- **原文未报告**：CPU 型号/核数/OS、PSCAD 版本、并行接口与同步开销；解耦消元与多核并行加速拆分；实时硬件（RTDS/FPGA）实测（结论仅称易于实时化）；$B\text{–}H$ 数据、开关电阻、控制参数与 Sec. V-A/B 默认高频频率；网侧、$U_C$ 及 Sec. V-C 定量误差；EM2（[25]）分模块耗时。
- **细微口径注记**：LVDC 电压 p6 写 `±0.35 kV`，Table I/p7/Fig. 16(b) 写 `0.75 kV`（$0.75^2/0.703\approx 0.80$ MW）[pdf:p6–p8]；p8 误将 Table II 引作“Table I”（未单列 EM2 的 `738.05`）[pdf:p8]；Eq. (19) 印作 $Y_e Q^T$（少左侧 $Q$），Eq. (18)/(20) 混用 $I_{cEX}/I_{ecEX}$ [pdf:p5]；Eq. (14) 混用 $J_w/J_{ww}$ 且 $N_w^{-1}$ 位置与 $Y_{ww}$ 异序 [pdf:p4]；Fig. 22 纵轴误印 `U_MVDC (kA)`（实为 20 kV）[pdf:p9]；[23]/[26] 文献重复 [pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **UMEC 等效** [pdf:p3–p4 Eq. (1)–(14)]：$\Phi_i=P_i(N_i i_i-M_{tdi})$（$P_i=\mu_i A_i/L_i, \mu_i=B_i/H_i$）；由 $\Phi=P(Ni-M_{td})$、$A^T\Phi=0$、$AM_{\rm node}=M_{td}$ 得 $\Phi=QPNi$（$Q=E-PA(A^TPA)^{-1}A^T$）；分块 $\Phi_w=Q_{ww}P_wN_wi_w$、$\Phi_k=Q_{kw}P_wN_wi_w$，梯形积分离散 $v=Nd\Phi_w/dt$ 得 $i_w(t)=Y_{ww}v(t)+J_w(t)$，其中 $Y_{ww}=\frac{\Delta t}{2}(Q_{ww}P_wN_w)^{-1}N_w^{-1}$、$J_w=\frac{\Delta t}{2}N_w^{-1}(Q_{ww}P_wN_w)^{-1}v(t-\Delta t)+i_w(t-\Delta t)$。
- **割集消元与指标** [pdf:p5 Eq. (16)–(21)]、[pdf:p7 Eq. (22)]、[pdf:p8 Sec. V-B]：$QY_eQ^TU_t=Q(I_s+I_{ec})$（$U_s=0$），消内部树支得 $Y_{\rm r}U_{tEX}=I_{ecEX}+I_{sr}$（$Y_{\rm r}=Y_{Q11}-Y_{Q12}Y_{Q22}^{-1}Y_{Q21}$，$I_{sr}=I_{sEX}-Y_{Q12}Y_{Q22}^{-1}I_{sIN}$，$Y_{\rm r}$ 即原文 $Y_{\rm reduced}$）；$e\%=\frac{1}{M}\sum|(s_i-\tilde{s}_i)/s_i|\times 100\%$；$F_s=t_{\rm DM}/t_{\rm EM}$。

**实验配置（Table I & Fig. 15）[pdf:p6–p7]**：$N_{\rm PM}=4$/臂，50 Hz；工频变 2.5 MVA、115/10.5 kV、0.15 p.u.；CHB 5 kV、1000 µF；MVDC ±10 kV（极间 20 kV）、0.8 MW、500 Ω；高频变 0.1875 MVA、0.188 p.u.、5/0.75 kV；MAB 3500 µF；LVDC 0.75 kV、0.703 Ω、0.8 MW（MVAC -1.6 MW）。时序：0–0.3 s 不控充，0.3–0.8 s MVDC 至 20 kV，0.8–1.0 s LVDC 至 0.75 kV，1.0–1.5 s 稳态，1.5–1.6 s LVDC 短路，2.0–2.1 s MVDC 短路（闭锁），2.5 s+ 复稳；基线为 DM 与 EM2（[25]）[pdf:p8]。

**核心量化结果**：
- **精度（4 模块/臂，Fig. 16–19）[pdf:p8]**：ARE 为 $V_{\rm MVDC}$ 0.07%、$V_{\rm LVDC}$ 0.79%、$P_{\rm MVDC}$ 0.39%、$P_{\rm LVDC}$ 0.93%；网侧与 DM、$U_C$ 与 EM2 均吻合。
- **速度（Table II，1.5 s，2.5 µs）[pdf:p8]、[pdf:p10]**：DM 指数增、EM 线性增；30 模块 $F_s=950.33$，高于 EM2 的 `738.05`（同精度提速 29%）。

| 模块数 | $t_{\rm DM}$ (s) | $t_{\rm EM}$ (s) | $F_s$ |
|---:|---:|---:|---:|
| 4 | 674.23 | 150.56 | 4.48 |
| 8 | 3260.64 | 376.22 | 8.67 |
| 10 | 18653.46 | 463.67 | 40.23 |
| 20 | 256295.68 | 629.28 | 407.28 |
| 30 | 708231.55 | 745.25 | 950.33 |

- **潮流、频适性与扰动（Table III, Fig. 20–23）[pdf:p9–p10]**：三组双向潮流（流出正，LVDC/MVDC/MVAC）为 `1.0/0.4/-1.4`、`-6.1/2.1/4.0`、`1.1/-5.1/4.0` MW，均收敛；1–3 kHz @ 2.5 µs 准确，5 kHz @ 2.5 µs 偏差大，改 1 µs 后 5–10 kHz 准确；网压 t=2.0/2.2 s ±10% 扰动与 LVDC 负载 0.8→0.4 MW 阶跃均与 DM 吻合。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 印刷页 | 核心元素 | 回查指引 |
|---:|---:|---|---|
| [pdf:p1] | 3285 | 首页、DOI、Abstract、Sec. I | 核实题名/作者/DOI、河北示范与三大建模痛点 |
| [pdf:p2] | 3286 | Fig. 1、Sec. I-A–B、Sec. II | CHB-MAB-MSST 拓扑/子模块与 AVM/HEM 评述 |
| [pdf:p3] | 3287 | Fig. 2–4、Eq. (1)–(10) | 6 绕组几何、UMEC 磁路、柱磁势与磁通推导 |
| [pdf:p4] | 3288 | Fig. 5–6、Eq. (11)–(15) | $X=2,3,4,6$ 等效、UMEC 流程与绕组直接解耦 |
| [pdf:p5] | 3289 | Fig. 7–9、Eq. (16)–(21) | 4 绕组解耦、DAB ADC、割集有向图与舒尔补 |
| [pdf:p6] | 3290 | Fig. 10–12、Sec. III-B–V-A | CPU 并行框图、CHB-MAB ADC 与电容解耦消元 |
| [pdf:p7] | 3291 | Fig. 13–15、Table I、Eq. (22) | 桥臂等效与闭锁、Table I 参数、ARE 与时序 |
| [pdf:p8] | 3292 | Fig. 16–19、Table II | 直流/网侧波形、EM vs EM2 及 Table II 加速比 |
| [pdf:p9] | 3293 | Table III、Fig. 20–23 | 双向潮流、1–10 kHz 步长测试与网压/负载扰动 |
| [pdf:p10] | 3294 | Sec. VI、References [1]–[29] | 结论（提速 29%/前提）及文献（[23]/[26] 重复） |
| [pdf:p11] | 3295 | Author Biographies | 五位作者履历与所属机构 |
