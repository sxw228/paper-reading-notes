# Harmonic Stability in Power Electronic-Based Power Systems: Concept, Modeling, and Analysis

**作者**：Xiongfei Wang, Frede Blaabjerg
**出处**：IEEE Transactions on Smart Grid, Vol. 10, No. 3, May 2019, pp. 2858–2870（在线发表 2018-03-23，PDF p1 为 Aalborg University 机构库封面）
**年份**：2019
**DOI**：10.1109/TSG.2018.2812712
**Zotero key**：8XNG85E3

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文系统综述电力电子化电力系统中的谐波稳定性概念、物理现象、变流器线性化建模方法及系统级分析工具 [pdf:p2 Abstract, Sec. I] [pdf:p12 Sec. V]。

**概念与三类机理**：谐波稳定性本质属小信号稳定，区别于无源谐振在于变流器控制动态引入并联等效输出导纳 $Y_o$，在特定频段呈负实部（负阻尼），使网络 $LC$ 谐振失稳，或在净阻尼非负时表现为临界/欠阻尼（间）谐波 [pdf:p2 Sec. I] [pdf:p3–p4 Sec. II-B, Fig. 1]。VSC 级联控制（DVC/AVC、PLL、ACC 与调制器）引发三类失稳 [pdf:p4–p5 Sec. II-B, Fig. 2]：
1. **基频边带振荡（$f_1$ 边带，含 $<f_1$ 亚同步与 $f_1\sim 2f_1$ 近同步）**：由 $dq$ 域 PLL（逆变工况影响 $q$ 轴）或 DVC（整流恒功率负载影响 $d$ 轴）不对称动态在静止相域产生 $f_1\pm f_{dq}$；低 SCR 电网更易触发；当 $f_{dq}<2f_1$ 且 $f_1-f_{dq}>0$ 时两分量均为正序，传统序域模型无法捕捉 [pdf:p4 Sec. II-B]。
2. **宽带电流环谐波振荡（$2f_1\sim f_s/2$）**：无小信号频率耦合，由内环 ACC 数字延时在 $f_s/2$ 以下引入负阻尼所致；抗饱和与过调制等非线性将其限幅为持续（间）谐波 [pdf:p4–p5 Sec. II-B]。
3. **开关/采样频率边带振荡（$f_s$ 边带，$f_s/2\sim f_s$）**：由 PWM 调制（如异步载波并联 VSC 的扰动低频边带与 ACC 交互）或采样频率耦合（短延时 ACC 在 $f_s/2$ 以上引入负阻尼）引发 [pdf:p4–p5 Sec. II-B]。

**变流器线性化建模**：AC–DC 变流器连续线性化分为三类路径，并统一归结为基于线性时周期（LTP）理论的谐波传递函数（HTF）矩阵 [pdf:p6–p9 Sec. III, Fig. 7]：(1) 状态空间移动平均（仅限 $f<f_s/2$），含平衡三相 $dq$ 域 LTI、$\alpha\beta$ 域二阶 HTF 及忽略序间耦合的谐波线性化 [pdf:p7–p8 Sec. III-B]；(2) 广义平均/动态相量，以时变傅里叶系数刻画开关频率及不平衡三相正负序耦合 [pdf:p8–p9 Sec. III-C1]；(3) 谐波状态空间（HSS），以指数调制周期（EMP）信号在时周期轨迹附近直接线性化为 LTP 并导出 MIMO HTF [pdf:p9 Sec. III-C2]。

**系统级分析对比与边界**：特征值法可识别模式与参与因子但受限于网络电磁暂态引起的高阶维数；元件连接法（CCM）借局部线性化与稀疏代数互联实现模块化与可扩展，但仍需各变流器内部参数；阻抗法支持黑盒扫频与面向设计分析，但仅反映端口动态、无法给出状态参与因子，且子系统互联引入的右半平面（RHP）极/零点制约系统划分与聚合 [pdf:p10–p12 Sec. IV]。**未报告项**：文内实验仅定性演示三类现象，未做模型预测定量对比；平台额定功率、$V_{dc}$、$f_1$、$f_s$、$L_f/C_f/L_g/Z_g$ 与控制器具体参数均未报告 [pdf:p5–p6 Sec. II-C, Fig. 3–6]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 移动平均：$\bar{x}(t)=\frac{1}{T}\int_{t-T}^{t}x(\tau)\mathrm{d}\tau$（$T=2\pi/\omega_s$）[pdf:p7 Eq. (1)]。
- 平衡三相 $dq\to\alpha\beta$ 变换：$[y_d, y_q]^T=G_{dq}(s)[u_d, u_q]^T$；对称时 $y_{\alpha\beta}=G(s-j\omega_1)u_{\alpha\beta}$；不对称时二阶 HTF 将 $[u_{\alpha\beta}, e^{j2\omega_1 t}u_{\alpha\beta}^*]^T$ 经 $G_\pm(s-j\omega_1)$ 映射至 $[y_{\alpha\beta}, e^{j2\omega_1 t}y_{\alpha\beta}^*]^T$，产生 $2\omega_1-\omega$ 耦合项（$\omega>2\omega_1$ 才出现负序）[pdf:p8 Eqs. (2)–(8)]。
- 广义平均/动态相量：$\langle x\rangle_k(t)=\frac{1}{T}\int_{t-T}^{t}x(\tau)e^{-jk\omega_s T}\mathrm{d}\tau$（Eq. (9) 印作 $T$，Fig. 7 印作 $\tau$），$\frac{\mathrm{d}\langle x\rangle_k}{\mathrm{d}t}=\langle\frac{\mathrm{d}x}{\mathrm{d}t}\rangle_k-jk\omega_s\langle x\rangle_k$，$\langle xy\rangle_k=\sum_i\langle x\rangle_{k-i}\langle y\rangle_i$ [pdf:p7 Fig. 7] [pdf:p8–p9 Eqs. (9)–(11)]。
- HSS 与 HTF：EMP $x(t)=\sum_k X_k(s)e^{st}e^{jk\omega_s t}$；LTP $\Delta\dot{\mathbf{x}}=\mathbf{A}(t)\Delta\mathbf{x}+\mathbf{B}(t)\Delta u$ 展开为 $(s+jk\omega_s)\mathbf{X}_k=\sum_n(\mathbf{A}_{k-n}\mathbf{X}_n+\mathbf{B}_{k-n}U_n)$，导出 Toeplitz 矩阵 $\mathbf{Y}(s)=\mathbf{H}(s)\mathbf{U}(s)$ [pdf:p9 Eqs. (12)–(18)]。
- CCM：$\Delta\dot{\mathbf{x}}=\mathbf{F}\Delta\mathbf{x}+\mathbf{H}\Delta\mathbf{a}$，$\Delta\mathbf{b}=\mathbf{J}\Delta\mathbf{x}+\mathbf{K}\Delta\mathbf{a}$，配合 $\mathbf{a}=\mathbf{L}_{11}\mathbf{b}+\mathbf{L}_{12}\mathbf{u}$、$\mathbf{y}=\mathbf{L}_{21}\mathbf{b}+\mathbf{L}_{22}\mathbf{u}$ 合并求解 $\det(s\mathbf{I}-\mathbf{A})=0$ [pdf:p10–p11 Eqs. (19)–(22)]。
- 阻抗法小回环：$i_o(s)=\frac{i_c(s)+Y_c(s)V_s(s)}{1+Y_c(s)Z_s(s)}$，$V_o(s)=\frac{V_s(s)+Z_s(s)i_c(s)}{1+Y_c(s)Z_s(s)}$，回环增益均为 $Y_c(s)Z_s(s)$ [pdf:p11 Eqs. (23)–(24), Fig. 9]。

**实验配置与实测**：3 台相同 LCL 型并联 VSC（独立直流源）接 Chroma 电网模拟器，除异步载波测试外均同步载波 [pdf:p5 Sec. II-C, Fig. 3]：(1) PLL 边带测试（3 台）：$\text{SCR}=8.4$ 与 $4.2$ 下均出现 $f_1\pm f_{dq}$ 间谐波（$f_1+f_{dq}>2f_1$，$f_1-f_{dq}<0$ 负序），SCR 降低使边带频率下移 [pdf:p5–p6 Fig. 4]；(2) ACC 测试（3 台，低带宽 PLL）：$T_i$ 时刻 ACC 带宽由 $f_s/20$ 提至 $f_s/15$（单机稳定）后并联系统失稳 [pdf:p5–p6 Fig. 5]；(3) PWM 边带测试（2 台，引自 [14]）：异步载波时 $i_{pcc}$ 仍正弦，但 $i_1, i_2$ 含 2.75 kHz 谐波；同步载波后恢复正弦 [pdf:p5–p6 Fig. 6]。

**表 A：变流器线性化建模适用性（核自原文 Table I）** [pdf:p10 Table I]

| 维度 | DQ-LTI | 谐波线性化 | $\alpha\beta$ 域 | 动态相量 | HSS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 频率耦合动态 | + | − | + | + | + |
| 基频边带（$f_1$） | + | − | + | + | + |
| 电流控制谐波稳定 | + | + | + | + | + |
| 开关边带（$f_s$） | − | − | − | + | + |
| 不平衡三相/单相 | − | + | − | + | + |

**表 B：系统稳定性分析工具对比（核自原文 Table II）** [pdf:p12 Table II]

| 特性 | 基本状态空间 | CCM | 阻抗法 |
| :--- | :---: | :---: | :---: |
| 动态模式识别 / 参与因子 | + / + | + / + | − / − |
| 输入输出动态 / 黑盒扫频 | + / − | + / − | + / + |
| 面向设计分析 | Moderate | Moderate | High |
| 模块化 / 可扩展性 | − / Low | + / High | + / High |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 定位与内容 | 回查触发条件 |
| :--- | :--- | :--- |
| [pdf:p1 Cover] | AAU 机构库封面 | 核实官方 APA 引用（Vol. 10, No. 3, pp. 2858–2870, 2019, Art. 8323197）与 DOI |
| [pdf:p2 Abstract, Sec. I] | 论文首页、摘要、引言（p. 2858） | 核实卷期页眉、收稿/录用/在线发表（2018-03-23）与基金资助 |
| [pdf:p3 Sec. I–II-B, Fig. 1] | LCC 历史回顾与 VSC 等效电路（p. 2859） | 核实 1961 Cross-Channel 背景及 VSC 并/串联谐振与导纳 $Y_o$ 电路 |
| [pdf:p4 Sec. II-B, Fig. 2] | 谐波失稳分类与控制环映射（p. 2860） | 核实亚同步/近同步/谐波/$f_s$ 边带频段与 DVC/AVC/PLL/ACC/Modulator 对应 |
| [pdf:p5 Sec. II-B–C, Fig. 3] | 3 台并联 VSC 平台图与工况（p. 2861） | 核实硬件实物、LCL 拓扑及三类实验设置说明 |
| [pdf:p6 Fig. 4–6, Sec. III-A] | 三类失稳实测波形与动态属性（p. 2862） | 核实 PLL（SCR=8.4/4.2）、ACC（$f_s/20\to f_s/15$）、异步载波（2.75 kHz）波形与 FFT |
| [pdf:p7 Fig. 7, Sec. III-B, Eq. (1)] | 线性化建模总图与移动平均（p. 2863） | 核实三类建模路径、频段界限（$f<f_s/2$、$f<f_s$）及 Eq. (1) |
| [pdf:p8 Sec. III-B3–C1, Eqs. (2)–(9)] | $dq/\alpha\beta$ 二阶 HTF 与广义平均（p. 2864） | 核实复矢量分解、$2\omega_1-\omega$ 耦合项及 Eq. (9) 定义 |
| [pdf:p9 Sec. III-C1–C2, Eqs. (10)–(18)] | 动态相量性质与 HSS/HTF 推导（p. 2865） | 核实 EMP/LTP/HSS 到 Toeplitz 型 HTF 矩阵的完整公式 |
| [pdf:p10 Table I, Sec. IV-A, Fig. 8] | 建模适用性表与 CCM 流程（p. 2866） | 核实 Table I 及一般状态空间与 CCM 流程对比（Eqs. 19–21） |
| [pdf:p11 Sec. IV-A–C, Fig. 9] | CCM 互联与阻抗法原理（p. 2867） | 核实 Eq. (22) 及 Norton/Thevenin 等效、小回环框图与 Eqs. (23)–(24) |
| [pdf:p12 Table II, Sec. IV-C, Sec. V] | 分析工具对比与未来趋势（p. 2868） | 核实 Table II、RHP 极/零点局限及三项研究趋势 |
| [pdf:p13 Refs 9–57] | 参考文献 [9]–[57]（p. 2869） | 追溯 [11] 统一阻抗、[14] 异步载波、[24] HSS、[26] CCM 等 |
| [pdf:p14 Refs 58–75, Bios] | 参考文献 [58]–[75] 与作者简介（p. 2870） | 追溯 [59] AC–DC 对比、[68] LTP 特征值、[75] 并联阻抗法与履历 |
