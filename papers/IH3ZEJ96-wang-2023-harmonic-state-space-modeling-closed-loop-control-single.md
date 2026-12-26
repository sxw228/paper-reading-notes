# Harmonic State-Space Modeling and Closed-Loop Control of Single-Stage High-Frequency Isolated DC–AC Converter

**作者**：Kaixuan Wang, Fengjiang Wu, and Jianyong Su
**出处**：IEEE Transactions on Industrial Electronics, vol. 71, no. 5, pp. 4576–4585, May 2024
**年份**：2024
**DOI**：10.1109/tie.2023.3281682
**Zotero key**：IH3ZEJ96
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
单相单级高频隔离型（1S-HF）DC–AC 变换器同时耦合直流、工频交流与开关频率交流分量，具时变、非线性与多频耦合特征 [pdf:p1 Sec. I]。单一傅里叶建模因基频唯一，难以在同一 LTI 模型中同时刻画高频纯交流变量与工频周期稳态轨迹，致端口谐波耦合机理缺乏解析表征 [pdf:p1–p2 Sec. I]。控制上，直流侧存在二倍频（$2\omega_g$）纹波，交流侧受谐波耦合及非理想电网产生奇次谐波；多 PR（Multiple PR）结构复杂且频段受限，重复控制（PI-RPC、PR-RPC）对网频波动敏感且存储开销大 [pdf:p2 Sec. I]。

### 方法机制
1. **等效解耦与大信号建模**：针对电流源型双有源桥（CF-DAB）单相 1S-HF DC–AC 变换器（直流侧两相交错并联 Boost，经高频变压器与 $L_{r1}$、$C_{r1}$ 串联谐振腔接交流侧四组背靠背开关矩阵变换器及 $LC$ 滤波器），在开关周期尺度将直流侧等效为交错 Boost 前级与串联谐振 DAB 后级级联，以母线电容 $C_1$ 衔接 [pdf:p2–p3 Sec. II–III.A] [pdf:p3 Fig. 3]。前级用状态空间平均法，后级高频变量 $i_{Lr1}$、$v_{Cr1}$ 用扩展描述函数（EDF）基波近似分解为正余弦包络，合成 6 阶时变大信号模型及交流侧 2 阶 $LC$ 滤波方程 [pdf:p3 Sec. III.A]。
2. **HSS 小信号建模与耦合分析**：将时变大信号模型经谐波状态空间（HSS）转至频域，构造双重无穷块 Toeplitz 矩阵 $A$、$B$ 与频率移位矩阵 $N$；令 $s \to 0$ 求周期稳态点，经 Toeplitz 算子 $\Gamma(\cdot)$ 引入小信号扰动 $\Delta d_1$、$\Delta \phi$ 得谐波传递函数 $G(s)$ [pdf:p4–p5 Sec. III.B]。由 $\Delta V_{C1}(s)$ 至 $\Delta i_g(s)$ 传递函数表明：$i_g$ 的 $p$ 次谐波主要与 $v_{C1}$ 的 $(p \pm 1)$ 次谐波耦合（基波 $i_g$ 耦合 $2\omega_g$ 母线纹波，再反向耦合 $3\omega_g$ 网侧电流），而 $v_g$ 与 $i_g$ 主要为同频谐波耦合 [pdf:p5 Sec. III.C] [pdf:p5 Fig. 6]。
3. **P 型迭代学习（ILC）复合闭环控制**：直流侧在双闭环 PI（输出占空比 $d_1$）上叠加 ILC，以遗忘因子 $\Lambda$ 和增益 $\Gamma_i$、$\Phi_i$ 补偿母线电压扰动、抑制 $2\omega_g$ 电流纹波并减小对大电容 $C_1$ 的依赖 [pdf:p3 Sec. II] [pdf:p6 Sec. IV.A] [pdf:p6 Fig. 7]。交流侧提出 PR-ILC 复合控制器（输出外移相角 $\phi$），由 PR 保证基波无静差跟踪，并联 ILC 全频段抑制低中频谐波而无需辨识谐波频率；论文给出等效级联结构、Nyquist 稳定性与无穷范数收敛界 [pdf:p6–p7 Sec. IV.A–B] [pdf:p6 Fig. 8–9]。

### 精确边界条件
- **已验证范围**：单相 CF-DAB 1S-HF 样机（200 V 直流、400 V 母线、311 V 交流幅值、50 Hz、50 kHz），移相调制、单位功率因数与电阻负载 [pdf:p2 Sec. II] [pdf:p4 Table I] [pdf:p8 Sec. V]。Simulink 扫频验证 20 Hz–20 kHz（约 40% 开关频率），实测扫频受交流源限制覆盖 20–500 Hz [pdf:p4–p5 Sec. III.B] [pdf:p5 Fig. 5]。DSP 实验涵盖开环理想与非理想电网（10% 3 次、5% 5 次、5% 7 次谐波）、交直流 ILC 分步使能、与 Multiple PR 及 PR-RPC 对比，以及 $i_g^*$、$v_g$、$v_{\text{dc}}$ 阶跃 [pdf:p8–p9 Sec. V]。
- **显式前置条件**：$\omega_s \gg \omega_g$，开关周期内 $v_g$ 近似恒定；交错 Boost 两相参数一致；大信号忽略损耗；高频变量用 EDF 基波近似；ILC 记忆环节近似为一拍延时，收敛条件 $|\Psi| = |(1-\Lambda-\Phi_i)/(1+\Gamma_i)| < 1$ [pdf:p2–p3 Sec. II–III.A] [pdf:p6 Sec. IV.B]。
- **本文未涵盖或未报告**：未报告 DSP/器件型号、采样频率、计算耗时、负载阻值及额定功率（$V_m=311\text{ V}$、$I_m=4\text{ A}$ 对应约 622 VA） [pdf:p8 Sec. V]；未报告 HSS 截断阶次与维度、ZVS 范围及效率 [pdf:p4 Sec. III.B] [pdf:p8–p9 Sec. V]；未测网频偏移波形，未涉及三相或多机并联 [pdf:p7 Sec. IV.B] [pdf:p8 Table II]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **6 阶大信号模型与交流输出电流** [pdf:p3 Eq. (3)–(10)]：状态 $x(t) = [i_{Lr1s}, i_{Lr1c}, v_{Cr1s}, v_{Cr1c}, v_{C1}, i_L]^T$，输入 $u(t) = [v_{\text{dc}}, |v_{cg}|]^T$，满足 $x'(t) = A(t)x(t) + B(t)u(t)$；交流侧矩阵输出电流 $i_o(t) = \pm \frac{8 n_2 v_{C1}(t)}{n_1 \pi^2 X_{r1}} \sin(d_1\pi)\sin(\phi\pi)$，与 $LC$ 滤波构成交流 2 阶方程。
- **HSS 稳态与小信号传递函数** [pdf:p4 Eq. (11)–(12)] [pdf:p5 Eq. (13)–(14)]：
  $sX = (A - N)X + BU$，稳态 $X = -(A - N)^{-1}BU$，小信号 $s\Delta X = (A_s - N)\Delta X + B_s\Delta U$（$\Delta U = [\Delta D_1, \Delta\Phi]^T$），谐波传递函数 $G(s) = \Gamma(C)(sI - \Gamma(A))^{-1}\Gamma(B) + \Gamma(D)$。
- **P 型 ILC 更新律、传递函数与误差极限** [pdf:p6 Eq. (15)–(19)] [pdf:p7 Eq. (20)]：
  $\varepsilon_{V1}(k+1) = (1-\Lambda)\varepsilon_{V1}(k) + \Phi_i e_{V1}(k) + \Gamma_i e_{V1}(k+1)$，$e_{V1}(k+1) = \Delta v_{C1}(k+1) - \varepsilon_{V1}(k+1)$；
  $G_{\text{ILC}}(s) = \frac{\Phi_i + \Gamma_i(1 + sT_s)}{s^2 T_s^2 + (1 + \Lambda)sT_s + \Lambda}$，稳态误差界 $\lim_{k\to\infty}\|e_{V1}(k+1)\|_\infty = \frac{|H|_{\max}}{1 - |\Psi|}$。
- **交流侧 PR-ILC** [pdf:p7 Eq. (21)–(24)]：
  $\Delta i_g(s) = \frac{1 - G_{\text{PR}'}(s)}{1 + G_{\text{PR}'}(s)G_{\text{ILC}}(s)}(i_g^*(s) + G_{ig\_vg}(s)N_{vg}(s))$，$G_{\text{PR}}(s) = K_P + \frac{K_R \omega_c s}{s^2 + 2\omega_c s + \omega_0^2}$；参数 $K_P = 0.8$、$K_R = 150$、$\omega_c = 2\text{ rad/s}$、$\omega_0 = 100\pi\text{ rad/s}$ [pdf:p7 Sec. IV.B]。

### 实验硬件参数（Table I 原图核对）
样机接可编程直交流电源，交流端并联滑线变阻器作负载，DSP 实现在线控制 [pdf:p8 Sec. V] [pdf:p8 Fig. 12]。原 PDF 文本层缺失 Table I，以下据高清页图录入 [pdf:p4 Table I]：

| 参数 | 数值 | 参数 | 数值 |
|---|---|---|---|
| 交流电压幅值 $V_m$ | 311 V | 直流母线电容 $C_1$ | 440 µF |
| 直流侧电压 $v_{\text{dc}}$ | 200 V | 直流电感 $L_1, L_2$ 及 $R_L$ | 600 µH 及 0.60 Ω |
| 直流母线电压 $v_{C1}$ | 400 V | 谐振电感 $L_{r1}$ 及 $R_{Lr1}$ | 195 µH 及 0.21 Ω |
| 电网频率 $f_g$ | 50 Hz | 谐振电容 $C_{r1}$ | 56.6 nF（800 V） |
| 开关频率 $f_s$ | 50 kHz | 交流滤波电感 $L_g$ 及 $R_g$ | 135 µH 及 0.14 Ω |
| 变压器变比 $n_1:n_2$ | 1:1 | 交流滤波电容 $C_g$ | 10 µF |

### 核心量化结果（Table II 原图与实测指标）
Table II 为嵌入图片表，结合 Fig. 13–18 屏显标值汇总如下 [pdf:p8 Table II] [pdf:p8–p9 Fig. 13–18]：

| 对比维度 / 工况 | 关键量化指标（正文与图注核对） | 定位 |
|---|---|---|
| Multiple PR（$n$ 组） | 参数 $4n$；存储约 $32 \times 10 \times n$ bit；频段受 $n$ 限制；对频率敏感 | [pdf:p8 Table II] |
| PR-RPC（$N=100$） | 参数 5 个；存储约 $32 \times 110$ bit；全频段；$N$ 依赖电网与采样频率 | [pdf:p8 Table II] |
| 本文 PR-ILC | 参数 7 个；存储约 $32 \times 15$ bit；全频段；对频率相对不敏感 | [pdf:p8 Table II] |
| 开环 + 理想电网 | $I_m = 4\text{ A}$，$i_L$ 均值约 3.4 A，$2\omega_g$ 纹波 3.3 A（正文约 3 A）；$i_g$ THD = 3.18%（3、5 次 1.9%、2.3%） | [pdf:p8 Fig. 13] |
| 开环 + 非理想电网 | 注入 3、5、7 次（10%、5%、5%）；$2\omega_g$ 纹波 3.5 A；$i_g$ THD = 5.32%（3、5、7 次 3.8%、2.5%、2.7%） | [pdf:p8 Fig. 13] |
| 闭环：直流 ILC 使能 | $2\omega_g$ 纹波 3.5 A 降至 1.1 A（降幅 68.6%）；交流 ILC 使能前 THD = 3.67%（3、5、7 次 2.7%、1.7%、1.8%） | [pdf:p8–p9 Fig. 14] |
| 闭环：交流 PR-ILC 使能 | $i_g$ THD 降至 1.98%（3、5、7 次降至 1.3%、1.0%、1.1%），基波无静差跟踪 4 A | [pdf:p8–p9 Fig. 14] |
| 同平台 Multiple PR | 3、5、7 次三并联；$i_g$ THD = 2.11%（3、5、7 次 1.2%、0.8%、0.7%，仅屏显标出） | [pdf:p9 Fig. 15] |
| 同平台 PR-RPC | $i_g$ THD = 1.72%（3、5、7 次 1.0%、0.8%、0.9%，仅屏显标出） | [pdf:p9 Fig. 15] |
| 动态阶跃响应 | $i_g^*$ 4→6 A 需 2.5 ms、6→4 A 需 3 ms（正文约 3 ms）；$v_g$ 280→311 V 需 1.5 ms、311→280 V 需 1 ms（正文约 1 ms）；$v_{\text{dc}}$ 200↔240 V 恢复约 2 ms 且 $i_g$ 不变 | [pdf:p9 Fig. 16–18] |

**原稿口径微差注记**：① 正文写 $v_g = V_m\sin(\omega_g t)$，开关周期近似写 $v_{g\_k} = V_m\cos(\omega_g k T_s)$ [pdf:p2 Sec. II]；② 变比在 Eq. (4) 写 $n_1/n_2$、Table I 为 1:1、Eq. (10) 写 $n_2/n_1$，而 Eq. (7)、(8e)、(11h)、(13c) 出现未定义符号 $n_3$ [pdf:p3–p5 Sec. III]；③ Table II 第 3、5 行行名均印为“Magnitude-frequency gain”，第 3 行实为频率敏感度 [pdf:p8 Table II]；④ Fig. 13(a) 屏显纹波 3.3 A（正文约 3 A），Fig. 16–17 屏显与正文调节时间有取整差 [pdf:p8–p9 Sec. V]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心视觉资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 元数据、1S-HF 建模痛点与文献综述 | 核对作者、卷期、DOI 与立论背景 |
| [pdf:p2] | Sec. I–II, Fig. 1–2, Eq. (1)–(2) | CF-DAB 拓扑图、移相调制波形及 $2\omega_g$ 功率纹波推导 | 核对一次拓扑、开关命名与调制定义 |
| [pdf:p3] | Sec. II–III.A, Fig. 3, Eq. (3)–(10) | 直流侧级联等效电路、EDF 基波近似与 6 阶大信号矩阵 | 复现大信号方程或核查 $n_1/n_3$ 符号 |
| [pdf:p4] | Sec. III.A–B, Fig. 4, Table I, Eq. (11)–(12) | 整体大信号等效电路、**图片表 Table I** 及 HSS 矩阵 | **必看原图**：文本层缺失 Table I 参数 |
| [pdf:p5] | Sec. III.B–C, Sec. IV, Fig. 5–6, Eq. (13)–(14) | 4 组扫频波特图、交直流谐波耦合图与小信号 HSS 矩阵 | 核查扫频吻合度与 $(p\pm 1)$ 耦合路径 |
| [pdf:p6] | Sec. IV.A–B, Fig. 7–9, Eq. (15)–(19) | 总体控制框图、ILC 结构、闭环等效图与 Nyquist 曲线 | 复现交直流 ILC 结构及稳定性分析 |
| [pdf:p7] | Sec. IV.B, Fig. 10–11, Eq. (20)–(24) | ILC 误差极限曲线及 PR-ILC、Multiple PR、RPC 频域对比 | 核查基波相移与全频段衰减特性差异 |
| [pdf:p8] | Sec. V, Table II, Fig. 12–14 | **图片表 Table II**、样机图、开环及闭环 ILC 波形与 FFT | **必看原图**：文本层缺失 Table II 及 FFT 细项 |
| [pdf:p9] | Sec. V, Fig. 15–18 | Multiple PR 与 PR-RPC 对比 FFT（含屏显 THD）及阶跃波形 | **必看原图**：核查 Fig. 15 THD 与阶跃时间 |
| [pdf:p10] | Sec. VI, References [1]–[33] | 结论与 33 条参考文献 | 追踪 HSS、EDF、CF-DAB 及 RPC 引文 |
