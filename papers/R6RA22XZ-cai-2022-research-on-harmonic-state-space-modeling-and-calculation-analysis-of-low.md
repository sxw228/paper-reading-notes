# Research on Harmonic State-Space Modeling and Calculation Analysis of Low-Switching-Frequency Grid-Connected Inverter Considering the Impact of Digitization

**作者**：Yuxi Cai, Yingjie He, Haixiao Zhang, Hongwei Zhou, Jinjun Liu
**出处**：IEEE Transactions on Power Electronics, vol. 38, no. 1, pp. 1003–1021, Jan. 2023
**年份**：2023
**DOI**：10.1109/tpel.2022.3201626
**Zotero key**：R6RA22XZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大功率并网逆变器（GCI）常采用三电平中性点钳位（TL-NPC）拓扑与 LCL 滤波器，开关频率多为 2–3.5 kHz 的低开关频率（LSF）区间 [pdf:p2 Sec. I]。LSF 下控制带宽 $f_b$、LCL 谐振峰与 PWM 边带谐波间的中频带变窄，低频控制谐波或低于开关频率的边带谐波易与谐振峰发生耦合放大；单频状态空间平均（SSAV）无法刻画跨频耦合，广义平均（GA）难以预知主导频率 [pdf:p2 Sec. I] [pdf:p3–p4 Sec. II-B]。此外，数字控制引入的采样保持（S/H）与一拍控制延时使低频 PWM 更新更加滞后，而既有谐波状态空间（HSS）研究未将其纳入 LCL GCI 闭环模型，也未按应用场景系统区分 HSS 计算与分析方法 [pdf:p3 Sec. I] [pdf:p5 Sec. II-C]。

### 方法机制
针对采用网侧电流反馈（GCF）PI 控制 + 电容电流反馈（CCF）有源阻尼（AD）的三相 LCL TL-NPC GCI [pdf:p3–p4 Sec. II-A]，文章基于线性时周期（LTP）与指数调制周期（EMP）算子建立基础 HSS 模型 [pdf:p5–p7 Sec. III–IV-A]，并按两类应用提出计及数字化影响的方案 [pdf:p6 Sec. IV]：

1. **改进 HSS 迭代计算法（替代时域仿真）**：保持主电路与控制系统的独立 HSS 子模型，通过三项流程改造引入数字化与开关频率效应 [pdf:p7–p8 Fig. 3]：① 步骤 s2、s5 按采样周期 $T_s$ 求解微分方程全响应；② 计数器 `count`（步骤 s3、s4、s8）每 $f_s / f_{\text{sw}}$ 个采样周期更新一次主电路输入 $U_{imh}$（含开关函数 $s_x$），体现开关频率约束；③ 步骤 s5、s6 先用上一采样周期的控制器输出 $Y_{ich}$ 驱动主电路，再更新暂存输入 $U'_{imh}$，实现一拍控制延时。开关函数初值 $S_x$ 由双重傅里叶级数给出 [pdf:p7 Sec. IV-B]。
2. **完整闭环 HSS 频域分析法（增益与稳定性分析）**：将 S/H（$e^{-0.5sT_s}$）与一拍延时（$e^{-sT_s}$）经一阶 Padé 近似转为 $dq$ 坐标系下的数字化非理想单元（NU）状态方程 [pdf:p8–p9 Sec. IV-C]；将控制、NU 与主电路按增广状态 $\Delta x_p=[\Delta x_m,\ \Delta x_c,\ \Delta x_d]^{\mathrm{T}}$ 重构合并，经 Toeplitz 矩阵化得到整机闭环 HSS 与谐波传递函数（HTF）$G_{\text{HTF}}$ [pdf:p9 Eq. (28)–(33)]，进而绘制谐波增益图与极点图（BIBO 外部稳定性）[pdf:p10–p12 Sec. V-B]。

### 精确边界条件
- **已验证范围**：三相 LCL TL-NPC（PD-PWM）+ GCF PI + CCF AD [pdf:p3–p4 Sec. II-A] [pdf:p16 Sec. VI]。Simulink 数字控制仿真覆盖 100 kW（Table I）与 1.2 kW（Table II），验证了 2 kHz 与 5 kHz 动态跟踪（迭代法）、2 kHz 理想电网及注入 5% 7 次和 4% 20 次谐波的频域增益，以及增大 $k_p$（100 kW 增至 2.7，1.2 kW 增至 10）后的谐波发散 [pdf:p9–p16 Sec. V]。实验在 1.2 kW（2 kHz）样机上验证了上述电网工况及 $k_p$ 增至 5 时的发散（XC6SLX25 FPGA 生成 PWM，TMS320C28346 DSP 执行控制）[pdf:p15–p17 Sec. VI]。
- **显式前置条件**：正文假设直流侧为理想电压源（推导保留 $u_{\text{dc}}$，分析未计直流动态）[pdf:p9 Sec. V]；频域延时采用一阶 Padé 近似，$a_d\in\{0.25T_s,0.5T_s,0.75T_s\}$ [pdf:p8 Eq. (25)–(26)]；HSS 截断阶数统一取 $r=40$ [pdf:p10 Sec. V]；迭代法示例与算例均满足 $f_s / f_{\text{sw}}$ 为整数 [pdf:p8 Sec. IV-B] [pdf:p10 Table I–II]。
- **本文未涵盖或未报告**：未计 PLL 动态、电网阻抗耦合、死区及直流中点电位波动 [pdf:p9 Sec. V] [pdf:p17 Sec. VI]；迭代法相对 Simulink 的计算耗时、内存占用与波形定量误差（如 RMSE）原文未报告 [pdf:p10–p11 Sec. V-A]；1.2 kW 实验因过流保护仅测至 $k_p=5$，未给出 $k_p=5$ 的精确极点数值 [pdf:p17 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **基础 HSS 与独立子模型**：LTP 方程经 EMP 与 Toeplitz 矩阵化得 $sX_n=(\mathcal{A}_n-N)X_n+B_n U_n$、$Y_n=C_n X_n+D_n U_n$，时域重构 $y(t)=T(t)Y_n$ [pdf:p5–p6 Eq. (1)–(13)]。迭代法使用的 10 维主电路与 2 维控制独立 HSS 为 $\dot{X}_{imh}=(\mathcal{A}_{ih}-N_m)X_{imh}+\mathcal{B}_{ih}U_{imh}$ 与 $\dot{X}_{ich}=(E_{ih}-N_c)X_{ich}+\mathcal{F}_{ih}U_{ich}$ [pdf:p7 Eq. (20)–(21)]。
- **数字化非理想单元（NU）与完整闭环 HTF**：一阶 Padé 近似 $e^{-a_d s}\approx(1-a_d s)/(1+a_d s)$，参数 $a_d$ 分别取 $0.25T_s$（仅 S/H）、$0.5T_s$（仅延时）或 $0.75T_s$（两者兼计），状态矩阵 $I_i=-I_2/a_d$、$J_i=I_2$、$K_i=T_{ic}T_{ip}(2I_2/a_d)$、$L_i=-T_{ic}T_{ip}I_2$ [pdf:p8–p9 Eq. (23)–(27)] [pdf:p17 Eq. (A3)]。三子系统合并后得完整闭环 HSS 与 HTF：$G_{\text{HTF}}=C_h[sI-(\mathcal{A}_h-N_h)]^{-1}\mathcal{B}_h$ [pdf:p9 Eq. (31)–(33)]。（注：原稿 Eq. (31) 中 $A_p, B_p$ 第 2、3 块行序与 $\Delta x_p$ 颠倒，且 Eq. (A2) 的 $H_i$、Eq. (A5) 的 $G_s$ 及 Eq. (A6) 的 $I_s$ 存在符号微差，复现须核对原页 [pdf:p9 Eq. (31)] [pdf:p17 Eq. (A2), (A5)–(A6)]。）

### 实验与仿真配置
Simulink 仿真采用 Table I（100 kW）与 Table II（1.2 kW）两组参数（文本层缺失，以下自高清页图核得）[pdf:p10 Table I–II]；1.2 kW 样机采用 IT6525D 直流源、Chroma 61860 交流源、XC6SLX25 FPGA 与 TMS320C28346 DSP [pdf:p15–p16 Fig. 16, Sec. VI]。

| 参数项 | Table I（100 kW，2 kHz / 5 kHz） | Table II（1.2 kW，2 kHz / 5 kHz） | 来源 |
|---|---|---|---|
| $P$ / $U_{\text{dc}}$ / $u_{g\_\text{lineRMS}}$ | 100 kW / 700 V / 315 V | 1.2 kW / 130 V / 52 V | [pdf:p10 Table I–II] |
| $f_{\text{sw}}$ 与 $f_s$ | 2 kHz 配 8 kHz / 5 kHz 配 10 kHz | 2 kHz 配 8 kHz / 5 kHz 配 10 kHz | [pdf:p10 Table I–II] |
| $(L_1, L_2, C)$ | $(0.6, 0.3\text{ mH}, 100\ \mu\text{F})$ / $(0.4, 0.2\text{ mH}, 100\ \mu\text{F})$ | $(3.5, 1.75\text{ mH}, 15\ \mu\text{F})$ / $(2.5, 1.25\text{ mH}, 15\ \mu\text{F})$ | [pdf:p10 Table I–II] |
| $(k_p, k_i, k_c)$ | $(1.5, 2500, 1.2)$ / $(1.5, 2500, 2)$ | $(1.5, 2500, 6)$ / $(1.5, 2500, 8)$ | [pdf:p10 Table I–II] |

### 核心量化结果汇总（$f_{\text{sw}}=2\text{ kHz}$，$r=40$）

| 工况与指标 | 100 kW（Parameter I） | 1.2 kW（Parameter II） | 来源 |
|---|---|---|---|
| 控制带宽（同频增益 0.7） | 约 700 Hz（14 次） | 约 500 Hz（10 次） | [pdf:p12] [pdf:p14] |
| 理想电网基波与 THD | 仿真 260 A，THD 2.32% | 仿真 10 A，THD 2.03%；实验 10.06 A，THD 1.93% | [pdf:p12] [pdf:p14] [pdf:p16] |
| 注入 5% 7 次电网谐波 | $u_{g\_7\text{p}}=12.85$ V；仿真增 2.52%，THD 4.90%，增益 0.5099（解析 0.5012） | $u_{g\_7\text{p}}=2.1$ V；仿真增 1.5%（THD 3.55%，增益 0.071）；实验增 1.43%（THD 3.36%，增益 0.068；解析 0.07） | [pdf:p11–p12] [pdf:p14–p17] |
| 注入 4% 20 次电网谐波 | $u_{g\_20\text{p}}=10.28$ V；仿真增 1.73%，THD 4.12%，增益 0.4375（解析 0.4306） | $u_{g\_20\text{p}}=1.68$ V；仿真增 0.65%（THD 2.72%，增益 0.039）；实验增 0.67%（THD 2.63%，增益 0.04；解析 0.04） | [pdf:p11–p12] [pdf:p14–p17] |
| 边带（18–38 次）双重傅里叶 vs. 实际 | 20/26/30/36 次偏差大（26 次 0.0027 vs. 0.0054；36 次 0.0074 vs. 0.0086） | 20/24/26/30/32/36 次偏差大（36 次 0.0009 vs. 0.0094；24 次 0.0057 vs. 0.0011） | [pdf:p12] [pdf:p15] |
| 增大 $k_p$ 失稳：RHP 极点 vs. 发散谱 | $k_p=2.7$：未计数字化 15–28 次、计数字化 16–37 次失稳；仿真基波稳（260.06→259.3 A），15 次以上发散（THD 194.64%→420.16%） | 仿真 $k_p=10$：未计数字化 21–27 次、计数字化 17–37 次失稳，15 次以上发散（THD 25.41%→86.61%）；实验 $k_p=5$：基波稳约 10 A，15–30 次发散（THD 9.98%→18.32%） | [pdf:p13] [pdf:p15–p17] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产 / 章节 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Abstract、Nomenclature | 题名、作者、摘要及时域/频域符号表前半 | 核对元数据与矩阵符号定义 |
| [pdf:p2] | Nomenclature、Sec. I | 符号表续；SSAV、GA 与 HSS 文献综述 | 追溯 HSS 既有工作（[16]–[32]） |
| [pdf:p3] | Sec. I–II-B | 两项贡献总结；LCL TL-NPC 与三频段耦合机理 | 核对贡献声明与频段定义 |
| [pdf:p4] | Fig. 1–2、Sec. II-B | Fig. 1 主电路与控制框图；Fig. 2 频谱耦合示意 | 核对一次接线与采样点 |
| [pdf:p5] | Sec. II-C–III、Eq. (1)–(8) | 数字化滞后机理；HSS 六步推导 | 核对 Eq. (6) 卷积符 $\otimes$（文本乱码） |
| [pdf:p6] | Sec. III–IV-A1、Eq. (9)–(16) | Toeplitz 矩阵与时域重构；单相线性化模型 | 核对 Eq. (10) 与 Eq. (14)–(16) |
| [pdf:p7] | Sec. IV-A–B、Eq. (17)–(22) | 三相独立 HSS 模型与传统迭代局限 | 核对状态排序与截断形式 |
| [pdf:p8] | Fig. 3、Sec. IV-B–C、Eq. (23)–(26) | Fig. 3 改进迭代流程图（s1–s10）与 Padé 延时式 | 复现迭代算法与核对 $a_d$ 取值 |
| [pdf:p9] | Sec. IV-C–V、Eq. (27)–(33) | NU 方程、三子系统重构合并、$G_{\text{HTF}}$ 与直流理想源假设 | 核对 Eq. (31) 行序微差与 Eq. (33) |
| [pdf:p10] | Table I–II、Sec. V-A–B1 | 100 kW 与 1.2 kW 参数表（文本层缺失）；迭代精度分析 | **必看原图**读取 Table I–II 参数 |
| [pdf:p11] | Fig. 4–6 | 5 kHz/2 kHz 动态波形对比；Parameter I 三维增益图 | 核对波形贴合与 Fig. 6(c) 精确值 |
| [pdf:p12] | Fig. 7、Sec. V-B1a–b | Parameter I Simulink 波形/频谱；双重傅里叶对比 | 核对 100 kW 仿真基波/THD/增量 |
| [pdf:p13] | Fig. 8–10、Sec. V-B1b | Parameter I 稳态与 $k_p=2.7$ 极点图及发散频谱 | 核对 RHP 极点分布与发散谱 |
| [pdf:p14] | Fig. 11–13、Sec. V-B2a | Parameter II 增益图、Simulink 频谱与稳态极点图 | 核对 Fig. 11(c) 增益与 Fig. 12 THD |
| [pdf:p15] | Fig. 14–16、Sec. V-B2a–b | Parameter II $k_p=10$ 极点图/发散谱与实验台照片 | 核对 1.2 kW 失稳极点与硬件布局 |
| [pdf:p16] | Fig. 17、Sec. V-B2b、Sec. VI | Fig. 17 四工况实验示波器波形/频谱；实验平台说明 | 核对示波器刻度与实测 THD |
| [pdf:p17] | Sec. VI–VII、Eq. (A1)–(A6) | 实验定量对比、$k_p=5$ 限制、结论与附录矩阵 | 核对 Appendix Eq. (A1)–(A6) 符号 |
| [pdf:p18] | Eq. (A7)、Refs [1]–[26] | 附录 $M_1$–$M_7$、坐标变换矩阵及参考文献前半 | 核对变换矩阵与三角函数频域序列 |
| [pdf:p19] | Refs [27]–[35]、作者简介 | 参考文献后半（含自引 [35]）与五位作者简介 | 核对 [35] 出处与作者背景 |
