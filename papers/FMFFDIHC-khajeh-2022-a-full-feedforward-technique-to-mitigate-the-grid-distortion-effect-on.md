# A Full-Feedforward Technique to Mitigate the Grid Distortion Effect on Parallel Grid-Tied Inverters

**作者**：Kiarash Gharani Khajeh, Farzad Farajizadeh, Davood Solatialkaran, Firuz Zare, Jalil Yaghoobi, and Nadarajah Mithulananthan
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 7, pp. 8404–8419, Jul. 2022
**年份**：2022
**DOI**：10.1109/tpel.2022.3146235
**Zotero key**：FMFFDIHC

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多台并联并网逆变器（MPGTI）在 PCC 接入含背景谐波的电网时，单机 LCL 滤波器抑制能力有限 [pdf:p1–p2 Sec. I]。传统全前馈（FF）需逐台设计实施，成本高；且传统实用前馈忽略控制延时 $G_d(s)=e^{-\lambda T_s s}$，在弱电网下削弱相位裕度（PM）甚至引发失稳 [pdf:p2 Sec. I] [pdf:p5 Sec. III-B] [pdf:p6–p8 Sec. IV-A]。

### 方法机制
1. **单目标机集中抵消总导纳**：将无源阻尼 LCL 逆变器建为诺顿模型 $I_o=I_s-Y_o V_{\text{PCC}}$ [pdf:p3–p4 Sec. II]。仅在第 $k$ 台目标机叠加前馈 $F(s)$，引入虚拟负导纳 $Y_{f,k}=-Y_T$ 抵消系统总并联导纳 $Y_T=Y_{\text{LT}}+\sum Y_{o,m}$，理想情况下使并网电流 $I_g=\sum I_{s,m}$ 仅含基波 [pdf:p4–p5 Sec. III-A]。
2. **延时失稳机理与加权前馈 $F''(s)$**：实用前馈 $F'(s)$ 忽略 $G_{d,k}$，使总导纳变为 $Y'_{\text{TF}}=Y_T(1-G_{d,k})=Y_T\Psi$，令各频点 PM 减少 $(\pi-\beta)/2$，高于 $\omega_c=\pi/(3\lambda_k T_{s,k})$ 后 $|\Psi|>1$、抑制反劣于无前馈 [pdf:p5 Sec. III-B] [pdf:p7 Sec. IV-A]。引入裕度 $\alpha$（推荐 $>30^\circ$）定义 $\text{PM}_{\text{rmin}}$ 与三类稳定判据；在 $F'(s)$ 乘实数权重 $W_f$ 构成 $F''(s)=W_f F'(s)$，令 $\text{PM}_{\text{rmin}}\ge 0^\circ$ 导出强稳定上限 $W_{\text{fmax}}$，且有效抑制带宽 $\omega_i>\omega_c$ [pdf:p6–p9 Sec. IV-A–IV-B]。
3. **主导谐波阻尼谐振增强 $F'''(s)$**：不满足 $\beta(\omega_{\text{mpm}})\ll\theta(\omega_{\text{mpm}})$ 时，$W_{\text{fmax}}$ 明显小于 1，$F''(s)$ 对主导低次谐波抑制不足 [pdf:p10 Sec. IV-C]。并联阻尼谐振器 $F_R(s)$ 得 $F'''(s)=F''(s)+F_R(s)$，令 $F'''(jm\omega_0)=F(jm\omega_0)$ 解析求得增益 $A_m$ 与中心频率 $\bar{\omega}_m$，在主导谐波恢复理想抵消并维持非主导频段强稳定 [pdf:p10–p11 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：两台相同单相无源阻尼 LCL 逆变器并联（单机峰值 3 A、$V_{dc}=90$ V、$V_{ac}=50$ V RMS、$T_s=25\ \mu$s、$\lambda=1$、$L_g=0.9$ mH、无本地负荷），在 3、5、7、9 次电网谐波下的 MATLAB Simulink 仿真与硬件实验（Scenarios I–V） [pdf:p11–p14 Sec. V]。
- **显式前置条件**：① 各机经无源阻尼在强电网下自身稳定 [pdf:p6 Sec. IV-A]；② 各机配有理想调谐 PLL [pdf:p5 Sec. III-A]；③ 目标机已知总导纳 $Y_T(s)$ 及自身参数 [pdf:p5 Sec. III-A] [pdf:p9–p10 Sec. IV-B–IV-C]；④ $F'''(s)$ 在目标谐波处引入 $+90^\circ$ 相移，要求 $L_g$ 小于临界值（本算例需 $L_g<6$ mH，短路比 10 对应 $L_{\text{gmax}}=2.7$ mH） [pdf:p11 Sec. IV-C]。
- **本文未涵盖或未报告**：① 三相系统仅文字讨论扩展思路，未仿真或实验验证 [pdf:p2 Sec. I] [pdf:p4 Sec. III-A]；② 多于 2 台、异构参数、含本地负荷及台数投切时的 $Y_T$ 获取机制未验证 [pdf:p11 Sec. V]；③ 目标机独担谐波抵消电流后的电流应力与容量裕度未量化；④ 实验开关频率、死区及 DSP 离散化细节与耗时原文未报告。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与关键变量
- **控制与前馈族**：$G_c(s)=k_p+k_r\omega_d s/(s^2+\omega_d s+\omega_0^2)$，$G_d(s)=e^{-\lambda T_s s}$，$G_{\text{inv}}=M_0 V_{dc}$ [pdf:p3 Eqs. (1)–(6)]。理想前馈 $F(s)=\frac{Y_T}{Y_{o,k}}\frac{1+G_{L1,k}G_{\text{RC},k}}{G_{d,k}G_{\text{inv},k}G_{L1,k}G_{\text{RC},k}}$，实用前馈 $F'(s)=G_{d,k}F(s)$，加权前馈 $F''(s)=W_f F'(s)$，新总导纳 $Y''_{\text{TF}}=Y_T(1-W_f G_{d,k})=Y_T\Psi'$ [pdf:p5 Eqs. (19)–(24)] [pdf:p8–p9 Eqs. (45)–(46)]。
- **权重上限与带宽**：令 $\beta(\omega)=\lambda_k T_{s,k}\omega$、$\theta(\omega)=\angle Y_T(j\omega)+\alpha$，由 $\text{PM}_{\text{rmin}}\ge 0^\circ$ 得 $W_{\text{fmax}}=\frac{\cos(\theta(\omega_{\text{mpm}}))}{\cos(\theta(\omega_{\text{mpm}})-\beta(\omega_{\text{mpm}}))}$，$\omega_c=\frac{\pi}{3\lambda_k T_{s,k}}$，$\omega_i=\frac{1}{\lambda_k T_{s,k}}\cos^{-1}(W_f/2)>\omega_c$ [pdf:p6 Eq. (28)] [pdf:p7 Eq. (33)] [pdf:p9 Eqs. (52)–(55)]。
- **阻尼谐振增强器**：$F'''(s)=F''(s)+\sum_{r=i}^{z}\frac{A_r\omega_D s}{s^2+\omega_D s+\bar{\omega}_r^2}$；令 $K_m=F''(jm\omega_0)\Gamma(jm\omega_0)$ 且 $\Gamma(jm\omega_0)=(W_f^{-1}\angle\beta(m\omega_0))-1$，低阻尼近似下 $A_m=1/\text{Re}\{K_m^{-1}\}$，$\bar{\omega}_m=m\omega_0\sqrt{1-\frac{\omega_D}{m\omega_0}\frac{\text{Im}\{K_m^{-1}\}}{\text{Re}\{K_m^{-1}\}}}$ [pdf:p10 Eqs. (56)–(65)]。

### 实验与仿真配置
- **参数（2 台并联、无本地负荷、$L_C=0$）** [pdf:p11 Sec. V] [pdf:p12 Table II]：$L_1=L_2=1.1$ mH，$C=3.33\ \mu$F，阻尼电阻 $R_c=5.6\ \Omega$（正文与 Fig. 1 写 $R_d$，Table II 写 $R_c$），$L_g=0.9$ mH，$M_0=1$，$I_{\text{ref-p}}=3$ A（总峰值 6 A），$V_{dc}=90$ V，$V_{ac}=50$ V RMS，$\lambda=1$，$\omega_0=314.16$ rad/s，$\omega_d=0.06283$，$k_p=0.17$，$k_r=340$，$T_s=25\ \mu$s，$\omega_D=1$，$\alpha=30^\circ$ 得 $W_{\text{fmax}}=0.5452$。
- **注入电压谐波** [pdf:p12 Table III]：3 次 4%（$0^\circ$）、5 次 3%（$90^\circ$）、7 次 2.5%（$180^\circ$）、9 次 1.5%（$0^\circ$）。
- **实验硬件** [pdf:p13 Sec. V-B] [pdf:p14 Figs. 20–24]：GSP65MB-EVB 全桥板（GSP65R25HB-EVB 半桥）、Sensitech CMS2000 电流传感器、LEM DVC 1000-P 电压传感器、TI F28379D（TMDSCNCD28379D，经 MATLAB Simulink 实现）、Chroma 61511 可编程交流源、Keysight DSO-X 3024T 示波器。

### 核心量化结果表

**表 1：前馈策略稳定性与带宽（$L_g=0.9$ mH，$\alpha=30^\circ$）[pdf:p7 Fig. 9] [pdf:p12 Table I]**

| 策略 | $\text{PM}_{\text{min}}$ | $\text{PM}_{\text{rmin}}$ | 稳定状态 | 低次 GVHRA | 有效频段 |
| :--- | :---: | :---: | :--- | :--- | :--- |
| 无 FF（$Y_T$） | $58.7^\circ$ | $28.7^\circ$ | 强稳定 | 差 | — |
| 实用 $F'(s)$ | $-18.1^\circ$ | $-48.1^\circ$ | 失稳（包围 $-1+j0$） | 理想 | 至 $\omega_c$ |
| 加权 $F''(s)$（$W_{\text{fmax}}$） | $30.0^\circ$ | $0^\circ$ | 任意电网强稳定 | 非主导理想；主导视 $\beta\ll\theta$ | 至 $\omega_i>\omega_c$ |
| 增强 $F'''(s)$（$W_{\text{fmax}}$） | $30.0^\circ$ | $0^\circ$（$L_g<6$ mH） | 满足 $L_g$ 约束强稳定 | 主导与非主导均理想 | 至 $\omega_i>\omega_c$ |

**表 2：五工况并网总电流各次谐波与 THD（% 基波，仿真 THD 带宽 10 kHz）[pdf:p12 Sec. V-A] [pdf:p13 Fig. 18] [pdf:p14 Fig. 25]**

| 工况 | 方式 | 150 Hz | 250 Hz | 350 Hz | 450 Hz | THD |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| I：无 FF，无谐波 | 仿真 / 实验 | 0.04 / 0.37 | 0.04 / 0.8 | 0.08 / 0.14 | 0.08 / 0.08 | 0.17 / 1.33 |
| II：无 FF，有谐波 | 仿真 / 实验 | 6.16 / 7.7 | 4.44 / 6.04 | 3.47 / 2.48 | 1.94 / 1.94 | 8.57 / 10.32 |
| III：$F'(s)$，有谐波 | 仿真 / 实验 | 0.45 / 0.62 | 0.29 / 1.1 | 0.17 / 0.77 | 0.11 / 0.91 | 18.2 / 6.14 |
| IV：$F''(s)$，有谐波 | 仿真 / 实验 | 2.56 / 3.1 | 1.89 / 2.06 | 1.49 / 1.88 | 0.85 / 1.09 | 3.61 / 4.83 |
| V：$F'''(s)$，有谐波 | 仿真 / 实验 | 0.21 / 0.82 | 0.15 / 0.98 | 0.22 / 0.37 | 0.19 / 0.19 | 0.42 / 1.83 |

> **原稿口径微差注记**：Sec. V-B 文本称实验测 Scenarios I、II、V [pdf:p13 Sec. V-B]，但实际给出了 Scenarios I–V 全部 5 组示波器波形与柱状图（I、II、V 采于 2020-12-16，III、IV 采于 2021-09-30）[pdf:p14 Figs. 20–25]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产与章节 | 核心内容 | 直看场景 |
| :-: | :--- | :--- | :--- |
| [pdf:p1] | Title, Sec. I, Fig. 1 | 题名、作者与单相无源阻尼 LCL 电路 | 核对元数据与 $R_d$ |
| [pdf:p2] | Sec. I | 9 kHz 谐波综述、三相扩展与四项贡献 | 回查背景与三相口径 |
| [pdf:p3] | Sec. I–II, Fig. 2, Eqs. (1)–(7) | 通用控制框图；PR、延时与 LCL 传函 | 核对信号流与建模 |
| [pdf:p4] | Sec. II–III-A, Figs. 3–6, Eqs. (8)–(13) | 简化框图、单机诺顿与虚拟负导纳模型 | 复核 Mason 与拓扑 |
| [pdf:p5] | Sec. III-A–B, Figs. 7–8, Eqs. (14)–(24) | 抵消后模型与前馈框图；$F,F',\Psi$ | 核对 $F,F'$ 与 $\Psi$ |
| [pdf:p6] | Sec. IV-A, Eqs. (25)–(28) | $Y_T/Y_g$ 稳定性与 $\text{PM}_{\text{rmin}}$ | 核对强稳定判据 |
| [pdf:p7] | Sec. IV-A, Fig. 9, Eqs. (29)–(43) | 总导纳 Bode（实标 PM）；$\omega_c$ 与判据 | 核对 PM 与交点 |
| [pdf:p8] | Sec. IV-A–B, Figs. 10–11, Eqs. (44)–(45) | 窗口 A 放大、Nyquist 图与 $F''(s)$ | 核对带宽与包围 |
| [pdf:p9] | Sec. IV-B, Eqs. (46)–(55) | $\Psi'$ 特性、$W_{\text{fmax}}$、$\omega_i$ 与 IEC 标准 | 复核 $W_{\text{fmax}},\omega_i$ |
| [pdf:p10] | Sec. IV-C, Eqs. (56)–(65) | $F'''(s)$ 与 $A_m,\bar{\omega}_m$（文本缺根号） | 必看 Eq. (65) 根式 |
| [pdf:p11] | Sec. IV-C–V-A, Fig. 12, Eq. (66) | $F'''(s)$ Bode；$L_{\text{gmax}}=2.7$ mH；5 工况 | 核对陷波与 6 mH 界 |
| [pdf:p12] | Sec. V-A, Tables I–III, Figs. 13–14 | 三张嵌入式图表与工况 I–II 仿真 | 必看 Tables I–III |
| [pdf:p13] | Sec. V-A–B, Figs. 15–19 | 工况 III–V 仿真、Fig. 18 与实验台 | 核对失稳与仿真标值 |
| [pdf:p14] | Sec. V-B, Figs. 20–25 | 工况 I–V 实测示波器波形与 Fig. 25 | 核对波形与实测标值 |
| [pdf:p15] | Sec. VI, Refs. [1]–[19] | 结论与前 19 篇参考文献 | 核对结论与早期引文 |
| [pdf:p16] | Refs. [20]–[28], Biographies | 其余参考文献与 6 位作者简介 | 核对文献 [20]–[28] |
