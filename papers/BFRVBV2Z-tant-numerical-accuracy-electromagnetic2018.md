# On the Numerical Accuracy of Electromagnetic Transient Simulation With Power Electronics

**作者**：Jeroen Tant, Johan Driesen
**出处**：IEEE Transactions on Power Delivery, Vol. 33, No. 5, pp. 2492–2501, Oct. 2018
**年份**：2018
**DOI**：10.1109/tpwrd.2018.2797259
**Zotero key**：BFRVBV2Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
非实时 EMT 工具多用二阶梯形法（TR）求解理想开关电路，但开关事件处理引入低阶近似，破坏二阶收敛并迫使缩小步长 [pdf:p1 Sec. I]。本文推导开关间与开关事件截断误差渐近阶，提出保二阶精度的基准法，并以线性求解次数 n_ss 对比 EMTP-RV 与 PSCAD [pdf:p1–p2 Sec. I] [pdf:p7 Sec. V-A]。

### 方法机制
1. **开关间 DAE 与稳定性**：以 DAE 表述集总电路，对比 BE、TR、2s-DIRK 与 TR-BDF2 在 Index-1/2 下的局部误差及 A/L 稳定性 [pdf:p2 Table II]。Index-2 约束致代数变量 y 降阶（2s-DIRK 重于 TR/TR-BDF2）[pdf:p2–p3 Fig. 1–2]；关断快暂态下大步长 TR 呈 O(1) 振荡，L-稳定法呈 O(1/h) 快速阻尼 [pdf:p3–p4 Fig. 3]。
2. **开关事件四类误差与传播**：步末异步开关致 O(h)，线性插值致 O(h²)；PSCAD 插值历史项配新拓扑 TR 重初始化在动态变量 x 引入可传播 O(h) 误差 [pdf:p4 Eq. (2)–(4)]；事后 BE 或半步插值 TR 抑振使跟踪变量降至 O(h²)；插值不保 L-稳定，对被抑制变量插值致 O(1)（线性 TR 仅 α=1/2 L-稳定）[pdf:p4–p5 Table III]，并导出三类全局传播率 [pdf:p5 Eq. (6)–(9)]。
3. **基准方法**：采用两级单步二阶 L-稳定 TR-BDF2（共享系数 γh/2 复用 LU/简化牛顿 Jacobian 分解）[pdf:p5–p6 Eq. (10)]；以二阶中间点作二次 Lagrange 插值定位事件并重同步以保 O(h³)（2s-DIRK 中间点仅一阶）[pdf:p6 Eq. (11)–(12)]；硬开关后固定 x 静态解 g=0 达 O(ε)，迭代处理同时开关 [pdf:p4 Sec. III-B] [pdf:p6 Sec. IV]。

### 精确边界条件
- **已验证范围**：集总电路离线截断误差；Index-2 降阶与二极管关断振荡 [pdf:p2–p3 Fig. 1–3]；50 ms 单相 TCR（60 Hz）与 PWM-IGBT 半桥（1.5/15 kHz）并行独立 RLC，对比 EMTP-RV 3.3.1 (demo)、PSCAD 4.6.0 与 MATLAB 基准法 [pdf:p6–p8 Sec. V]。
- **显式前置条件**：仅析离散截断误差，不含舍入与建模误差 [pdf:p1–p2 Sec. I]；无符号微积分且事件间光滑 [pdf:p2 Sec. II-A]；禁冲激（x 连续），Index-2 重初始化须降阶 [pdf:p4 Sec. III-B]；A/L 稳定性限 LTI，Eq. (7)–(9) 假定动力学不放大误差 [pdf:p4–p5 Sec. II–III]；以 n_ss 代理耗时且假定 LU 次数相同 [pdf:p7 Sec. V-A]。
- **未涵盖或未报告**：传输线开关输入、控制延迟及同时开关开销未量化 [pdf:p2 Sec. II-A] [pdf:p5 Sec. III-F]；基准法未用无 O(1) 改进插值（仅引 [59]）[pdf:p6 Sec. IV]；未验 MMC-HVDC 及 XTAP/ATP/NETOMAC/DCG-EMTP，未报告运行时间、硬件、MATLAB 版本与扫步长表 [pdf:p6–p8 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式（核对页图）
- **DAE（Eq. 1）**：ẋ=f(x,y,t), 0=g(x,y,t) [pdf:p2 Eq. (1)]。
- **PSCAD 重初始化（Eq. 2–4）**：x_α*=m_α+(h/2)f₂ 与 x̃_α=m_α+(h/2)f₁=x(t_α)+O(h²) 作差得 O(h)（f₁≠f₂）[pdf:p4 Eq. (2)–(4)]。
- **BE 插值失稳（Eq. 5）**：x*=(1-α)x_k+αx_k/(1-hλ)→(1-α)x_k（Re λ<0, h→+∞），0<α<1 为 O(1) [pdf:p5 Eq. (5)]。
- **RMS 与传播（Eq. 6–9）**：$e_{\mathrm{rms}}=\frac{1}{x_{\mathrm{rms}}}\sqrt{\frac{1}{n_s}\sum_{k=1}^{n_s}(x(t_k)-x_k)^2}$；局部误差 ≤Mh^q 时，每步 O(h^(q-1))、可传播事件 O(h^q)、C_i 步衰减不传播事件 O(h^(q+1/2)) [pdf:p5 Eq. (6)–(9)]。
- **TR-BDF2 与二次插值（Eq. 10–12）**：x_γ=x_k+(γh/2)(f_k+f_γ)，x_(k+1)=(1-η)x_k+ηx_γ+(γh/2)f_(k+1) 配 g=0（γ=2-√2, η=(1+√2)/2）；x̃_(k+1)=p₁x_k+p₂x_γ+p₃x_(k+1)（ỹ 同），p₁=γ⁻¹(α-γ)(α-1)、p₂=α(α-1)/[γ(γ-1)]、p₃=α(α-γ)/(1-γ) [pdf:p6 Eq. (10)–(12)]。

### 实验配置与页图参数
- **真解与 n_ss**：PLECS 3.7.2 `ode45`（容差 10⁻⁹，最大步长 100 ns）[pdf:p6 Sec. V]。n_ss：EMTP-RV 每 TR/BE 与拒绝步计 1；PSCAD 常规/重初始/半步 TR/重同步各计 1；基准法常规与重同步各计 2，重初始计 1 [pdf:p7 Sec. V-A]。
- **电路参数**：Fig. 1（60 Hz/480 Vrms, V_ac sin(ωt+π/3), 10 μF/2 mH/10 Ω, 稳态）[pdf:p2 Fig. 1]；Fig. 3(a)（100 V, 1 mH, 1 mΩ/1 MΩ, i_L=0）[pdf:p3 Fig. 3]；Fig. 4 TCR（60 Hz/16 kVrms, 20 mH, α_fire=120°, 1 mΩ/1 MΩ, PSCAD V_F=10⁻¹⁸ V, EMTP-RV V_ig=10⁻¹⁸ V/I_H=0, 50 ms）[pdf:p6 Fig. 4]；Fig. 7 半桥+RLC（100 kV, 40%, 1.5/15 kHz, 20 mH/200 μF/40 Ω, v_C1(0)=40 kV, PSCAD 串源置初值；RLC 200 μF/0.9 mH/20 mΩ, 375.13 Hz, v_C2(0)=1 kV, 50 ms）[pdf:p7 Fig. 7]。

### 核心量化表

**表 A：积分法与事件局部误差阶（[pdf:p2 Table II] & [pdf:p5 Table III]；2s-DIRK 于 Table III 未单列，第 2/4 行略 O(·)）**

| 项 | BE/EMTP-RV | TR/PSCAD | 2s-DIRK | TR-BDF2/基准 |
|---|---|---|---|---|
| 阶/稳定 | 1阶,L-稳 | 2阶,A-稳 | 2阶,L-稳 | 2阶,L-稳 |
| Index-1/2(x;y) | h²,h²/h²,h | h³,h³/h³,h² | h³,h³/h³,h | h³,h³/h³,h² |
| 常规/异步/重初 | O(h³)/O(h)/— | O(h³)/—/O(h) | — | O(h³)/—/O(ε) |
| 插值/抑振(跟;抑) | —/h²;h⁻¹ | h²;1/h²;h⁻¹ | — | h³;1/h³;h⁻¹ |

**表 B：算例相对 RMS 误差与权衡阶（50 ms，[pdf:p6–p8 Sec. V]）**

| 观测量 | EMTP-RV | PSCAD | Benchmark | 结论 |
|---|---|---|---|---|
| TCR i_L 定点 | 1.30×10⁻²(50μs) | 2.23×10⁻²(50μs) | 1.35×10⁻³(500μs) | 10×步长降~1量级 |
| TCR i_L 权衡 | O(h) | O(h) | O(h²) | 同n_ss高2–3量级 |
| TCR v_L(全/去首) | O(√h)/O(1/√h) | O(√h)/O(1/√h) | O(√h)/O(1/√h) | O(1)插值/O(1/h)抑振 |
| 半桥 i_L1 定点 | 5.52×10⁻²(50μs) | 6.08×10⁻²(50μs) | 8.60×10⁻⁵(100μs) | 2×步长高近3量级 |
| 半桥 i_L1,v_C1 | O(h) | O(h) | O(h²) | 传统法大n_ss才<10⁻³ |
| RLC i_L2(1.5/15k) | 随频率退化 | 随频率退化 | O(h²)不变 | 污染无关支路 |

- **原稿微差**：(1) Fig. 3(b) 图注印 1 ms，图内及正文印 1 μs；Fig. 3(c) 图注未列 2s-DIRK，图内标 `TR-BDF2, 2s-DIRK (coincident)` [pdf:p3 Fig. 3]。(2) Fig. 7 图注印 R_on=1 MΩ、R_off=1 MΩ，与 Fig. 3(a)/4 的 1 mΩ 不同 [pdf:p7 Fig. 7]。(3) Fig. 8 印 i_L，对应正文 i_L1 [pdf:p7–p8 Fig. 7–8]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产 | 核心内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题录、Table I | 7 款 EMT 工具积分与插值 | 查工具分类与边界 |
| [pdf:p2 DAE] | Eq. 1、Table II、Fig. 1 | DAE、4 法误差表、Index-2 电路 | 核 Table II 与 Fig. 1 |
| [pdf:p3 降阶] | Fig. 2–3 | i_L/i_C 降阶、振荡与 O(1)/O(1/h) | 核降阶与 Fig. 3 微差 |
| [pdf:p4 事件] | Sec. III-A–D、Eq. 2–4 | 非线性边界、PSCAD O(h) 证明 | 复核 Eq. (2)–(4) |
| [pdf:p5 总表] | Table III、Eq. 5–9 | BE 失稳、误差总表与传播率 | 核 Table III 与根号式 |
| [pdf:p6 基准] | Eq. 10–12、Fig. 4–5 | TR-BDF2/插值、PLECS、TCR 误差 | 复核系数与 Fig. 4–5 |
| [pdf:p7 权衡] | Sec. V-A/B、Fig. 6–7 | n_ss、TCR 权衡、半桥+RLC | 核 Fig. 6 与 Fig. 7 R_on |
| [pdf:p8 半桥] | Fig. 8–10、Sec. VI | 半桥权衡、1.5/15k i_L2、结论 | 核频率污染与结论 |
| [pdf:p9 文献] | Refs [7]–[56] | EMT 手册、DAE 与开关文献 | 溯工具与理论出处 |
| [pdf:p10 尾页] | Refs [57]–[60]、简历 | 分区 [58]、插值 [59]、PLECS | 查 [59] 与作者背景 |
