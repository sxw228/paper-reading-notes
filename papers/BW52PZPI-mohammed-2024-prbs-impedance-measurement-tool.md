# PRBS-Based Impedance Measurement Tool for Stability Analysis of Black-Box EMT Models in PSCAD

**作者**：Nabil Mohammed, Weihua Zhou, Behrooz Bahrani, David Hill, Frede Blaabjerg
**出处**：2024 4th International Conference on Emerging Smart Technologies and Applications (eSmarTA)
**年份**：2024
**DOI**：10.1109/esmarta62850.2024.10638870
**Zotero key**：BW52PZPI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模逆变器并网资源（IBR，含 GFLI 与 GFMI）在弱电网下易引发低频至谐波振荡 [pdf:p1–p2 I–II.A]。RMS/EMT 时域仿真难直接给出稳定裕度或控制环路失稳根因；特征值法依赖开箱参数，与厂商黑箱 PSCAD 模型冲突 [pdf:p1–p3 I–II.C]。现有 PSCAD 阻抗工具多用单/多频扫描，未见 PRBS 工具报道 [pdf:p1 I]、[pdf:p3 II.C]。本文开发 PSCAD 与 Python 协同的 PRBS 阻抗测量工具（PRBS-based IMT），实现黑箱双侧 dq 阻抗辨识与小信号判稳 [pdf:p1 Abstract]、[pdf:p3 III]。

### 方法机制
- **PSCAD 单模块嵌入**：IMT 封装为可复制粘贴模块并串联于 PCC，将系统分为子系统 #1（电网）与子系统 #2（负载或逆变器），同步测取两侧 2×2 dq 阻抗 [pdf:p3 III]、[pdf:p4 Fig. 3]。
- **10-bit MLBS 生成**：10 级 D 触发器（初态 Q=`High [1]`，上升沿触发，禁用插值）构成 LFSR，第 7、10 级 Q 经异或门（⊕）反馈至第 1 级 D [pdf:p3 III]、[pdf:p4 Fig. 4]。脉冲发生器以时钟 Fgen（占空比 50%、0–1 电平）驱动；输出按 `(Perturbation_percentage/100)×0.81649658×V_grid` 标定为双极性幅值并乘使能信号得 `PRBS_10bits` [pdf:p4 Fig. 4]。
- **正交注入与求解**：仿真 5 s：0–1 s 稳态，1–3 s 向 PCC d 轴电压注 2 周期 PRBS（取 2–3 s），3–5 s 向 q 轴注 2 周期（取 4–5 s）[pdf:p3 III.A]、[pdf:p5 Fig. 6]、[pdf:p6 IV]。录波经 dq 变换与 FFT（无需注入信号）分别代入两侧电流按式 (1) 求 Zdd、Zdq、Zqd、Zqq [pdf:p3 III.A]。
- **Python 与 GNC**：Python 自动化测量并绘 Bode/Nyquist 图，基于完整 2×2 回差比矩阵 L(jω)（式 (2)，保留耦合项）求特征值 λ1、λ2，以是否包围 (−1+j0) 判稳 [pdf:p3–p5 III–III.B]。

### 精确边界条件
- **已验证范围**：PSCAD/EMTDC 离线仿真与 Python 后处理，采用 Table I 参数（10-bit, Fgen=1023 Hz, 5 s）[pdf:p3–p6 III–IV]；含算例 1 强网与 RL 负载 1–1000 Hz 实测对比解析 Bode 图 [pdf:p6 Fig. 7]，及算例 2 单位功率因数 CC-GFLI 在 SCR=20、2、1（Xg/Rg=7）的 GNC 预测与去 IMT 时域切换仿真 [pdf:p6–p8 IV.B]。
- **显式前置条件**：工作点线性化小信号框架，扰动幅值兼顾信噪比、并网导则与线性假设 [pdf:p2 II.B]、[pdf:p5 III.C]；稳态后向 d、q 轴各注至少 2 周期 PRBS，至少 1 个触发器初态置 1 [pdf:p3 III]、[pdf:p5 III.C]；PSD 于 Fgen/3 降 3 dB、于 Fgen 及倍频归零，带宽受 Fgen 制约 [pdf:p5 Fig. 5]；GFLI 用 ZdqSS1/ZdqSS2，GFMI 取逆比 [pdf:p4 III.B]。
- **本文未涵盖或未报告**：未报告 PSCAD 步长、采样率、版本、Python 接口细节及耗时 [pdf:p1–p8 Full]；正文未单列 Vgrid、fgrid、直流电压及 CC-GFLI 控制、PLL 与滤波器参数 [pdf:p4 Fig. 3]、[pdf:p6–p8 IV]；未报告阻抗误差数值、稳定裕度或主导振荡频率 [pdf:p6–p8 IV]；未验证 GFMI、非单位功率因数、多机、真实厂商加密模型、HIL 实验及单/多频扫描对比 [pdf:p1–p8 Full]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **式 (1) dq 阻抗辨识**（分别代入子系统 #1/#2 电流）[pdf:p3 Eq. 1]
  $$\mathbf{Z}_{dq}(j\omega)=\begin{bmatrix}Z_{dd}&Z_{dq} \\ Z_{qd}&Z_{qq}\end{bmatrix}=\begin{bmatrix}V_{d1}&V_{d2} \\ V_{q1}&V_{q2}\end{bmatrix}\begin{bmatrix}I_{d1}&I_{d2} \\ I_{q1}&I_{q2}\end{bmatrix}^{-1}$$
- **式 (2) CC-GFLI 回差比矩阵**（原稿写作分式；GFMI 取逆比）[pdf:p4 Eq. 2]
  $$\mathbf{L}(j\omega)=\frac{\mathbf{Z}_{dq\mathrm{SS1}}(j\omega)_{2\times 2}}{\mathbf{Z}_{dq\mathrm{SS2}}(j\omega)_{2\times 2}}$$
- **式 (3)–(4) MLBS 位长与生成频率**（式 (3) 左侧原稿印 `MLSB`，正文/Table I 为 `MLBS`）[pdf:p5 Eq. 3–4]
  $$\mathrm{MLSB}=2^n-1,\quad F_{\mathrm{gen}}=\mathrm{MLBS}\times F_{\mathrm{res}}$$

### 实验配置与核心量化汇总

| 算例与配置 | 子系统 #1（电网） | 子系统 #2（负载/IBR） | 关键观测与结论 | 原文量化指标 | 来源 |
|---|---|---|---|---|---|
| PRBS 配置 | — | — | 10-bit LFSR（抽头 7、10）；5 s（2–3 s d 轴、4–5 s q 轴） | n=10, MLBS=1023, Fres=1 Hz, Fgen=1023 Hz, Vinj=5% Vg | [pdf:p4–p5 Table I] |
| Case #1 | SCR=20, Xg/Rg=7（3.366 mΩ, 75 μH） | RL（0.1 Ω, 0.1 mH） | 四分量 dq 阻抗实测与解析解匹配至 1023 Hz | 误差未报告 | [pdf:p6 Fig. 7] |
| Case #2a | SCR=20, Xg/Rg=7 | 1-MW（Fig. 3 标 1 MVA）CC-GFLI（Id-ref=836.74 A, Iq-ref=0 A） | 低频 Zqq 相角近 −180°（PLL 影响）；不包围 (−1+j0)；t<2 s 稳定 | 裕度未报告 | [pdf:p6–p8 Fig. 8–10] |
| Case #2b | SCR=2, Xg/Rg=7 | 同上 | λ2 逼近 (−1+j0)，临界稳定；t≥2 s 切入振荡近 1 s 收敛 | 衰减近 1 s；裕度未报告 | [pdf:p7–p8 Fig. 9–10] |
| Case #2c | SCR=1, Xg/Rg=7 | 同上 | 轨迹包围 (−1+j0)，失稳；t≥3 s 切入发散振荡 | 振荡频率未报告 | [pdf:p7–p8 Fig. 9–10] |

> **原稿口径注记**：(1) Fig. 3 橙色模块印 `BRPS-based Impedance Measurement Tool`，正文为 `PRBS-based IMT` [pdf:p3–p4 Fig. 3]；(2) Fig. 3 标 `Inverter 1 MVA`、正文称 `1-MW CC-GFLI`，Fig. 10(b) 稳态 Ppcc 介于 0.5–1.0 MW 间，原文未单列该值及 Vgrid [pdf:p4 Fig. 3]、[pdf:p6–p8 IV.B]；(3) III.C 称理想上限 Fgen/3，IV.A 对 Fig. 7 称匹配至 1023 Hz [pdf:p5–p6 III.C]；(4) 正文称 Fig. 7 为 `red dots`/`blue lines`，图例实为红星 `Estimation` 与蓝加号实线 `Analytical` [pdf:p6 Fig. 7]；(5) Fig. 10(a)–(c) 横轴至 4.0 s，Fig. 10(d) 止于约 3.6 s [pdf:p7 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 主要资产 | 展示内容与核心证据点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、Abstract、I | 作者单位、eSmarTA 2024 出处与 DOI、IBR 振荡及黑箱 PRBS 动机 | 核对元数据与引言 |
| [pdf:p2 II] | Fig. 1–2、II.A–B | 全球振荡地图 [15]；方法谱系 [16]（`Enegy Function`）；`#3, #7, #9, #12, #14, and #19 Hz` 及澳洲 7、19 Hz 事件 | 查案例与方法谱系 |
| [pdf:p3 III] | II.C、III–III.A、Eq. 1 | PSCAD 与 Python 架构、正交 PRBS 注入与式 (1) 阻抗解算 | 核对步骤与式 (1) |
| [pdf:p4 Fig. 3–4] | Fig. 3–4、III.B、Eq. 2 | 主回路、PRBS 弹窗与 12 路录波；10 级 LFSR、XOR 抽头、√(2/3)Vgrid 缩放及设置；式 (2) | 复现 PSCAD 接线 |
| [pdf:p5 Table I] | Eq. 3–4、Table I、Fig. 5–6 | Table I 参数；式 (3)–(4)；PRBS PSD 及 500–503 Hz 放大；5 s d、q 轴注入波形 | 核对参数与 PSD |
| [pdf:p6 Fig. 7–8] | Fig. 7–8、IV.A–B.1 | 算例 1 实测对比解析 dq 阻抗 Bode 图；算例 2 强网与 CC-GFLI 阻抗（低频 Zqq 相角近 −180°） | 查吻合度与 PLL 特征 |
| [pdf:p7 Fig. 9–10] | Fig. 9–10、IV.B.1 | 三种 SCR（20、2、1）特征轨迹；无 IMT 时域切换波形（SCR、功率、三相及 dq 电压电流） | 核对包围与时域发散 |
| [pdf:p8 结论文献] | IV.B.2、V、Refs [1]–[22] | 时域切换参数（Id-ref=836.74 A, Iq-ref=0 A）、验证结论、总结与 22 篇参考文献 | 查时域结论与引文 |
