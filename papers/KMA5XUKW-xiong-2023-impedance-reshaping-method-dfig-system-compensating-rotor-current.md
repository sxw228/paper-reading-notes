# Impedance Reshaping Method of DFIG System Based on Compensating Rotor Current Dynamic to Eliminate PLL Influence

**作者**：Xiaoling Xiong, Bochen Luo, Longcan Li, Ziming Sun, and Frede Blaabjerg
**出处**：IEEE Transactions on Power Electronics（源 PDF 为无期刊页眉双栏作者稿，出处据 DOI 核实）
**年份**：2023
**DOI**：10.1109/tpel.2023.3346042
**Zotero key**：KMA5XUKW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
双馈感应发电机（DFIG）弱电网并网采用锁相环（PLL）定向并网点（PCC）电压实现矢量控制。PLL 结构不对称会引发频率耦合效应并在低频段恶化 DFIG 负阻尼特性，降低互联系统小信号稳定裕度并诱发振荡 [pdf:p1 Sec. I]。

### 方法机制
1. **MIMO 导纳分解与主导耦合项识别**：建立含 PLL 动态与转子侧变流器（RSC）电流内环的 DFIG+RSC 多输入多输出导纳模型，将 d-q 及静止 αβ 坐标系总导纳拆分为对称 SISO 基础导纳 Y_SISO、PLL 引入转子电流动态的耦合项 Y_i（关联矩阵 G_PLL^i）及 PLL 引入转子电压动态的耦合项 Y_m（关联矩阵 G_PLL^m） [pdf:p3 Eq. (8)–(10)]。因兆瓦级低压 DFIG 额定电流远大于额定电压（尤以转子侧显著），G_PLL^i 稳态电流幅值远大于 G_PLL^m 稳态电压，故 Y_i 是频率耦合主导项，而 Y_m 非对角元素低于 -20 dB、影响微弱 [pdf:p4 Sec. II-D, Fig. 3]。
2. **二阶转子电流动态补偿重塑（Gz1）**：在 RSC 电流内环 PI 控制器前引入并联补偿支路，将控制坐标系定子 q 轴电压 v_sq^ctrl 经补偿矩阵 Gz 注入电流环输入端，以抵消 G_PLL^i 引入的转子电流动态 [pdf:p4 Fig. 4, Eq. (11)]。为防止 Gz 二阶积分放大 v_sq^ctrl 直流分量导致电流偏离，串联二阶高通滤波器 G_HPF(s)，并以电流参考值 I_rdref、I_rqref 替代稳态值 I_rd0、I_rq0 提升适应性，得到二阶重塑矩阵 Gz1 [pdf:p4–p5 Eq. (12)–(13)]。
3. **简化一阶低通重塑（Gz2）**：针对 DFIG 振荡多发于 50 Hz 以上频段，当满足 KpPLL*s >> KiPLL 时忽略 PLL 积分项 KiPLL 并配一阶 HPF，化简为 d/q 两轴一对不对称一阶低通滤波器（LPF），即一阶重塑矩阵 Gz2 [pdf:p5 Eq. (14), Fig. 5]。该补偿置于 PI 前且参数面向解析设计，区别于置于 PI 后用于优化阻抗或跟踪响应的电压前馈滤波方案 [pdf:p5 Sec. III-A]。

### 精确边界条件
- **已验证范围**：1.5 MW / 690 V / 50 Hz 单台 DFIG+RSC 的 MATLAB/Simulink 频域扫频（10–1000 Hz）[pdf:p3 Table I] [pdf:p4 Fig. 3] 与时域仿真 [pdf:p7–p8 Fig. 9–12]；电网强度 SCR = 2, 5, 10（SCR < 2 无稳态平衡点，故以 SCR = 2 为最恶劣工况）[pdf:p6 Sec. IV, Fig. 8]；KpPLL = 1, 2.57, 5 p.u. [pdf:p5–p6 Fig. 6–7]；鲁棒分析涵盖功率因数 0.95 及 Pref=0/Qref=-1 p.u.、转子频率 40–60 Hz、漏感偏差 ±20% [pdf:p7 Table II]，时域仿真覆盖 SCR 跳变（2→10）、功率反转与转子频率切换（55→40 Hz）[pdf:p7–p8 Fig. 10–12]。
- **显式前置条件**：忽略网侧变流器（GSC）并联导纳且假定直流母线电压 Vdc 恒定 [pdf:p2 Sec. II-A]；解析导纳 Eq. (3)–(4) 忽略定子电阻 Rs [pdf:p2–p3 Sec. II-B]；Gz1 需配低截止频率二阶 HPF（ω_HPF = 2π·1 rad/s），Gz2 仅在 KpPLL 相对较大（KpPLL*s >> KiPLL）时能完全消除负阻尼区 [pdf:p5 Sec. III-A] [pdf:p6 Sec. III-B]。
- **本文未涵盖或未报告**：无硬件实验或半实物（HIL）验证，全部为 MATLAB/Simulink 仿真 [pdf:p1 Abstract] [pdf:p7–p8 Sec. V]；未计入 GSC 动态、直流电压外环、功率/转速外环、PLL 限幅非线性及多机交互 [pdf:p2 Sec. II-A]；未报告仿真步长、PWM 调制方式及延迟矩阵 Gd 的显式传函（仅 Table I 给出 Ts = 0.1 ms）[pdf:p3 Sec. II-C, Table I]；漏感 ±20% 偏差仅给频域数值、无时域波形 [pdf:p7 Table II]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **DFIG 本体导纳（忽略 Rs）**：Y_dq^dfig = (1/Ls)G1dq + (Lm/Ls)G1dq G2dq Gpdq，漏感系数 σ = 1 - Lm^2/(Ls*Lr)，ω1 = 100π rad/s，ωsl = ω1 - ωr [pdf:p2–p3 Eq. (3)–(4)]。
2. **总导纳分解与静止域转换**：Y_dq^dfrc = Y_dq^SISO + Y_dq^i + Y_dq^m，其中 Y_dq^i = -(Lm/Ls)(I + Gpdq Gd Gi)^-1 Gpdq Gd Gi G_PLL^i，Y_dq^m = -(Lm/Ls)(I + Gpdq Gd Gi)^-1 Gpdq Gd G_PLL^m；PLL 传函 H_pll(s) = (KpPLL*s + KiPLL)/(s^2 + KpPLL*Vsd0*s + KiPLL*Vsd0)，G_PLL^v/i/m 仅第二列非零 [pdf:p3 Eq. (6)–(8)]。经复数变换 Eq. (9) 得静止域 Y_αβ^dfrc = Y_αβ^SISO + Y_αβ^i + Y_αβ^m [pdf:p3 Eq. (9)–(10)]。
3. **二阶与一阶重塑矩阵**：抵消条件 Gz = G_PLL^i (I - G_PLL^v)^-1 [pdf:p4 Eq. (11)]。二阶重塑 Gz1 第二列元素为 G_HPF(s)[-Irqref(KpPLL*s+KiPLL)/s^2; Irdref(KpPLL*s+KiPLL)/s^2]，G_HPF(s) = A(∞)s^2/[s^2 + (ω_HPF/Q)s + ω_HPF^2]，取 A(∞)=1、Q=1、ω_HPF=2π·1 rad/s [pdf:p4–p5 Eq. (12)–(13)]。一阶简化重塑 Gz2 第二列为 [-Irqref*KpPLL/(s+ω_HPF); Irdref*KpPLL/(s+ω_HPF)] [pdf:p5 Eq. (14)]。
4. **稳定性判据与等效 SISO 阻抗**：广义奈奎斯特特征根 det(λI - Y_αβ^dfrc Zg) [pdf:p5 Eq. (15)]；正序等效阻抗 Zpeq = Z11 - Z21*Z12/(Z22 + Zg22)，Zpgeq = Zg11，其中 Zij 为 (Y_αβ^dfrc)^-1 元素 [pdf:p5 Eq. (16)]。

### 实验（仿真）配置
平台为 MATLAB/Simulink，Table I 标称参数：UN=690 V (1 p.u.)，PN=1.5 MW (1 p.u.)，f1=50 Hz，fr=55 Hz (1.1 p.u.)，np=2，Vdc=1150 V (1 p.u.)，Lls=0.059 p.u.，Llr=0.082 p.u.，Lms=2.919 p.u.，Rs=0.0076 p.u.，Rr=0.0063 p.u.，Ke=0.33，Ts=0.1 ms；KpPLL=0.48 p.u.，KiPLL=20.85 p.u.，KpI=15.75 p.u.，KiI=1575.3 p.u. [pdf:p3 Table I]。

**原稿口径微差注记**：Table I 给定 KpPLL=0.48 p.u.，但 Sec. III-B（Fig. 6–7）与 Sec. V（Fig. 9–12）实际起始及测试取 KpPLL=1, 2.57, 5 p.u.（未说明 KiPLL 是否变更）[pdf:p3 Table I] [pdf:p5–p7 Fig. 6–7, Fig. 9]；Sec. IV 称转子频率偏移为额定值 ±20%，而 Table II 实测为 60 Hz 与 40 Hz（对应 50 Hz 的 ±20%，非 Table I 的 fr=55 Hz）[pdf:p3 Table I] [pdf:p7 Sec. IV, Table II]。

### 核心量化表

| 工况条件 | 方案 | 交点频率 | 相位差（<180° 稳定） | 稳定性结果 | 源页定位 |
|---|---|---|---|---|---|
| 基准弱网：SCR=2, KpPLL=2.57 p.u. | 无重塑 | 114 Hz | 180.9° | 失稳；GNC 与 FFT 见 114 Hz / -14 Hz (14 Hz) 耦合振荡 | [pdf:p5–p6 Fig. 6–7] [pdf:p7 Fig. 9] |
| 基准弱网：SCR=2, KpPLL=2.57 p.u. | 二阶 Gz1 | 227 Hz | 75.8° | 稳定；Zpeq 重合 Z11，负阻尼区消除 | [pdf:p5–p6 Fig. 7(a)] |
| 基准弱网：SCR=2, KpPLL=2.57 p.u. | 一阶 Gz2 | 198 Hz | 78.6° | 稳定；负阻尼区减小，裕度显著提升 | [pdf:p6 Fig. 7(a)] |
| 高增益 PLL：SCR=2, KpPLL=5 p.u. | Gz1 / Gz2 | 223 Hz | 76° | 稳定；Gz2 亦重合 Z11，与 Gz1 等效 | [pdf:p6 Fig. 7(b)] |
| 电网强度：SCR=5（SCR=10 无风险） | Gz1 / Gz2 | 524 Hz | 51.3° | 稳定；SCR=10 交点更高且呈正电阻 | [pdf:p6 Fig. 8] |
| 功率：Pref=0, Qref=-1 p.u. | Gz1 / Gz2 | 226 / 216 Hz | 74.6° / 69.5° | 均稳定（Fig. 11 验证功率反转） | [pdf:p7 Table II] [pdf:p8 Fig. 11] |
| 功率：Pref=-0.95, Qref=-0.31 p.u. | Gz1 / Gz2 | 225 / 203 Hz | 75.2° / 75.5° | 均稳定 | [pdf:p7 Table II] |
| 功率：Pref=-0.95, Qref=0.31 p.u. | Gz1 / Gz2 | 224 / 197 Hz | 76.1° / 78.2° | 均稳定 | [pdf:p7 Table II] |
| 转子频率：fr=60 / 40 Hz | Gz1 | 230 / 216 Hz | 74.8° / 78.8° | 均稳定（Fig. 12 验证 55→40 Hz） | [pdf:p7 Table II] [pdf:p8 Fig. 12] |
| 转子频率：fr=60 / 40 Hz | Gz2 | 201 / 183 Hz | 77.6° / 82.7° | 均稳定 | [pdf:p7 Table II] [pdf:p8 Fig. 12] |
| 漏感偏差：+20% / -20% | Gz1 | 227 / 226 Hz | 71.9° / 79.0° | 均稳定（仅频域，无时域波形） | [pdf:p7 Table II] |
| 漏感偏差：+20% / -20% | Gz2 | 197 / 196 Hz | 75.9° / 80.7° | 均稳定（仅频域，无时域波形） | [pdf:p7 Table II] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 核心资产与章节 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、摘要、弱网 DFIG 频率耦合综述与首条贡献 | 核对作者署名、无期刊页眉版式及与 DPC/对称 PLL/虚拟阻抗区分 |
| [pdf:p2] | Sec. I 续, Sec. II-A–B, Fig. 1, Eq. (1)–(2) | 其余贡献、DFIG+RSC 拓扑 Fig. 1(a)、双 d-q 坐标系 Fig. 1(b)、电压磁链方程 | 核对 Δθ=θpll-θs 定义、忽略 GSC 理由与模型假设 |
| [pdf:p3] | Sec. II-B–D, Fig. 2, Eq. (3)–(10), Table I | 含 PLL 导纳框图 Fig. 2、导纳解析式 Eq. (3)–(10)、仿真参数 Table I | **必看原图**：文本层公式错位严重，核对矩阵符号、Fig. 2 信号流与 Table I |
| [pdf:p4] | Sec. II-D 续, Fig. 3, Sec. III-A, Fig. 4, Eq. (11)–(12) | 导纳分项扫频 Bode 图 Fig. 3、并联重塑框图 Fig. 4、二阶补偿 Eq. (11)–(12) | 核对 Y_SISO+Y_i 与总导纳重合度、非对角线 <-20 dB 及红框接入点 |
| [pdf:p5] | Sec. III-A–B, Eq. (13)–(16), Fig. 5–6 | HPF 与简化 LPF Eq. (13)–(14)、RSC 实现图 Fig. 5、2D/3D 奈奎斯特图 Fig. 6 | 核对 Fig. 5 接入 PI 前的符号方向及 Fig. 6(b) 的 114 Hz/-14 Hz 包围 |
| [pdf:p6] | Sec. III-B 续, Fig. 7, Sec. IV, Fig. 8 | 等效 SISO 阻抗 Bode 图 Fig. 7(KpPLL=2.57/5) 及变 SCR(2/5/10) Fig. 8 | 核对低频负阻尼区消除形态及交点频率/相位差标注 |
| [pdf:p7] | Sec. IV 续, Table II, Sec. V, Fig. 9 | 参数鲁棒表 Table II、失稳投切 Gz1/Gz2 波形 Fig. 9(a) 与 FFT Fig. 9(b) | 核对 Table II 数值及 Fig. 9 中 t=3 s/3.5 s 投切动态与 114/14 Hz 峰值 |
| [pdf:p8] | Sec. V 续, Fig. 10–12, Sec. VI, Ref. [1]–[2] | SCR 跳变 Fig. 10、功率反转 Fig. 11、转子频率切换 Fig. 12 波形与结论 | 核对鲁棒工况暂态波形（注：Fig. 12 图内拼写笔误 Swiching to Gz2） |
| [pdf:p9] | References [3]–[28] | 参考文献 [3]–[28] | 追溯对称 PLL [17]–[19]、复数域导纳变换 [22]、等效 SISO 阻抗 [28] |
