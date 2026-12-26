# Improve the Stability and the Accuracy of Power Hardware-in-the-Loop Simulation by Selecting Appropriate Interface Algorithms

**作者**：W. Ren, M. Steurer, T. L. Baldwin
**出处**：2007 IEEE Industrial & Commercial Power Systems Technical Conference (I&CPS)（PDF 首页页脚标 `1-4244-1291-9/07/$25.00 ©2007 IEEE`）
**年份**：2007
**DOI**：10.1109/icps.2007.4292112
**Zotero key**：F2TETKHI
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
功率硬件在环（PHIL）仿真中，被测硬件（HUT）须吸收或发出真实有功功率，因此在实时数字仿真器（ROS）与硬件间需引入功率放大接口 [pdf:p1 Sec. I, Fig. 1]。不同于信号电平在 ±10 V 内的控制器硬件在环（CHIL），大功率接口引入的时间延时、有限带宽与谐波畸变会造成仿真误差乃至闭环失稳，危及设备安全 [pdf:p1–p2 Sec. I–II]。本文揭示 PHIL 失稳机理，建立基于环路传递函数的稳定性与精度评估方法，对比五种接口算法（ITM、TFA、TLM、PCD、DIM）在线性与非线性负载下的仿真和实验表现，并提出选型建议 [pdf:p1–p7 Sec. I–VI]。

### 方法机制
1. **稳定性与精度分析**：将 PHIL 抽象为 ROS、接口（前向 $T_F$、反馈 $T_B$）与 HUT 组成的反馈框图 [pdf:p2 Fig. 3]。在 ROS 与 HUT 各自内部稳定前提下，闭环稳定性由开环传递函数 $G_{OL}=-T_{12}T_B T_{22}T_F$ 的 Nyquist 判据决定（非线性系统脚注指出需用描述函数法或 Popov 圆判据）[pdf:p2 Sec. II.A, Eq. (3)]。无基准系统时，将放大误差视作外部扰动，以扰动传递函数 $G_{z1,r2}$ 幅值（MIMO 下为 $\infty$-范数）评估精度；当 $T_F$ 在带宽内近似单位增益时，$|G_{OL}|$ 越小精度越高 [pdf:p3 Sec. II.B, Eq. (6)]。
2. **五种接口算法**（仅以电压、电流为接口信号）[pdf:p3–p5 Sec. III]：
   - **ITM（理想变压器模型）**：分为电压型（放电压、反馈电流，Fig. 2）与电流型（放电流、反馈电压，Fig. 4），稳定性取决于阻抗比 $|Z_S/Z_L|$ 或 $|Z_L/Z_S|$ [pdf:p2–p3 Sec. III.A, Eq. (8)–(9)]。
   - **TFA（时变一阶近似）**：假设 HUT 为时变一阶线性 RL/RC 电路，利用历史采样在线求逆辨识等效电导 $G_{eq}$ 与电流源 $I_{eq}$ 进行预测补偿 [pdf:p3–p4 Sec. III.B, Eq. (10)–(12), Fig. 5]；存在矩阵病态求逆复杂、数值稳定性劣于 ITM、对传感器噪声极敏感三大缺陷 [pdf:p4 Sec. III.B]。
   - **TLM（传输线模型）**：用 Bergeron 传输线模型替代连接电感 $L$ 或电容 $C$，两端引入等效电阻 $R_{lk}$ 解耦 [pdf:p4 Sec. III.C, Eq. (13)–(14), Fig. 6]；基于梯形近似稳定性高，但高功率下实物 $R_{lk}$ 损耗大、随拓扑变动不灵活，且常延时假设降低精度 [pdf:p4 Sec. III.C]。
   - **PCD（部分电路复制）**：源自松弛迭代法，在仿真侧与硬件侧同时复制连接阻抗 $Z_{ab}$ [pdf:p4–p5 Sec. III.D, Fig. 7, Eq. (15)]；阻性网络下比 ITM 更易稳定，但实时仿真每步仅迭代一次，要求 $Z_{ab}\gg Z_a,Z_b$ 才能保证精度，工程上难以满足 [pdf:p5 Sec. III.D]。
   - **DIM（阻尼阻抗法）**：融合 ITM 与 PCD，在仿真侧串联阻尼阻抗 $z^*$ [pdf:p5 Sec. III.E, Fig. 8, Eq. (16)]。$z^*=0$ 时退化为 PCD，$z^*\to\infty$ 时退化为 ITM；$z^*=Z_b$ 时 $G_{OL\_DIM}=0$，系统绝对稳定且误差不向下一拍传播 [pdf:p5 Sec. III.E]。工程上可用历史 $v_2'$ 与 $i_2$ 的 RMS 值估算平均 $Z_b$，存在适度误差时仍能大幅改善稳定性与精度 [pdf:p5 Sec. III.E]。

### 精确边界条件
- **已验证范围**：Matlab Simulink 仿真及 RTDS + 50 kVA PEBB PWM 功放实验室 PHIL 平台；验证线性 RL 负载（$R_S=2\ \Omega$ 与 $5\ \Omega$）和非线性单二极管半波整流 RC 负载两个算例 [pdf:p5–p7 Sec. IV–V, Fig. 9–18]。
- **显式前置条件**：理论推导假设 ROS 与 HUT 内部稳定且接口误差简化为纯延时 $\Delta t$（$T_F=e^{-s\Delta t}, T_B=1$）[pdf:p2–p3 Sec. II.A, III.A]；TFA 依赖 HUT 为一阶线性 RL/RC 拓扑 [pdf:p3–p4 Sec. III.B]；DIM 效果依赖对 HUT 阻抗 $Z_b$ 的近似认知 [pdf:p5 Sec. III.E]、[pdf:p7 Sec. VI]。
- **本文未涵盖或未报告**：未实验验证三相复杂电网、旋转电机或多端口耦合网络；未报告各算法定量误差数值（如 RMSE/THD），仅提供归一化时域波形对比 [pdf:p5–p7 Fig. 10–11, 13, 15–18]；未报告 RTDS 具体型号、ADC/DAC 分辨率、传感器噪声及实测延时-频率特性 [pdf:p6 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **误差递推与 ITM 环路传函**：电压型 ITM 满足 $\Delta i_2(t_k)=\varepsilon/Z_L$、$\Delta v_1(t_{k+1})=-(Z_S/Z_L)\varepsilon$，$Z_S/Z_L>1$ 时发散 [pdf:p2 Eq. (1)–(2)]。通用环路传函 $G_{OL}=-T_{12}T_B T_{22}T_F$ [pdf:p2 Eq. (3)]，代入 $T_{12}=-z_S, T_{22}=1/z_L, T_F=e^{-s\Delta t}, T_B=1$ 得电压型 $G_{OL}=(z_S/z_L)e^{-s\Delta t}$ 与电流型 $G_{OL}=(z_L/z_S)e^{-s\Delta t}$ [pdf:p2–p3 Eq. (4)–(5), (7)]。（*原稿微差*：p3 Eq. (8)–(9) 中间项写作 $T_{12}T_B T_{22}T_F$，省略了 Eq. (3)/(5)/(7) 中的负号 [pdf:p3 Eq. (8)–(9)]。）
- **扰动传函（精度）**：原稿写 $G_{z1,r2}=\frac{T_{12}T_B T_{22}}{I-T_{12}T_B T_{22}T_F}=\frac{-z_S/z_L}{1+(z_S/z_L)e^{-s\Delta t}}=\frac{G_{OL}T_F^{-1}}{1-G_{OL}}$（注：按前两项与 Eq. (5) 定义，第三项正负号在原稿排版存在微差）[pdf:p3 Eq. (6)]。
- **TFA（RL 型）**：$\frac{di_2}{dt}=ai_2+bv_2$，梯形离散得 $i_2(k)\approx \alpha v_1(k-1)+\beta i_2(k-1)=G_{eq}v_1(k-1)+I_{eq}$，其中 $[\alpha,\beta]^T$ 由 $v_1, i_2$ 的 $(k-2),(k-3)$ 步 $2\times 2$ 矩阵求逆解出 [pdf:p4 Eq. (10)–(12)]。
- **TLM**：$R_{lk}=L/\Delta t$ 或 $\Delta t/C$；$G_{OL\_TLM}=\frac{1-\alpha e^{-2s\Delta t}}{1+\alpha e^{-2s\Delta t}}\frac{Z_S}{Z_{lk}}$，$\alpha=\frac{Z_L-R_{lk}}{Z_L+R_{lk}}$（原文分母印作 $Z_{lk}$）[pdf:p4 Eq. (13)–(14)]。
- **PCD 与 DIM**：$G_{OL\_PCD}=\frac{z_a z_b}{(z_a+z_{ab})(z_b+z_{ab})}e^{-s\Delta t}$ [pdf:p5 Eq. (15)]；原稿 DIM 写作 $G_{OL\_DIM}=\frac{z_a(z_b-z^*)}{(z_a+z_{ab})(z_a+z_{ab}+z^*)}e^{-s\Delta t}$（注：原稿第二括号印作 $z_a+z_{ab}+z^*$，正文指出 $z^*=0$ 退化为 Eq. (15)、$z^*=Z_b$ 时 $G_{OL\_DIM}=0$）[pdf:p5 Eq. (16)]。

### 仿真与实验配置
- **离线仿真**：Matlab Simulink（ROS 与 HUT 均在 Simulink 建模），步长 $60\ \mu\text{s}$，接口纯延时 $500\ \mu\text{s}$ [pdf:p5–p6 Sec. IV.A–B]。
- **Case 1（线性 RL）**：$V_S=1\ \text{pu}\ 60\ \text{Hz}+0.1\ \text{pu}\ 300\ \text{Hz}$，$R_S=2.0\ \Omega$（后升至 $5.0\ \Omega$），硬件侧 $L_{LK}=1.2\ \text{mH}$、$R_L=2.0\ \Omega$ [pdf:p5 Fig. 9]。
- **Case 2（非线性整流）**：$V_S=1\ \text{pu}\ 60\ \text{Hz}$，$R_S=2.0\ \Omega$，硬件侧 $L_{LK}=1.2\ \text{mH}$ 串单只二极管并接 $C=10\ \text{mF}$ 与 $R_L=10.0\ \Omega$ [pdf:p6 Fig. 12]。
- **物理实验**：RTDS 实时仿真器 + 208 V 母线供电的 50 kVA 三相 PEBB PWM 功放（$f_s=10\ \text{kHz}$，带宽约 $1\ \text{kHz}$）；因无中性线，测量取自功放输出两相之间 [pdf:p6 Sec. V, Fig. 14]。注：Sec. V 首句仅提验证第二场景，但 Fig. 15–18 实际覆盖线性（$2\ \Omega, 5\ \Omega$）与非线性三组实验，波形均已归一化 [pdf:p6–p7 Sec. V, Fig. 15–18]。

### 五类接口算法仿真与实验结果对比表

| 算法 | 仿真：线性 $2\ \Omega$ [pdf:p5 Fig. 10] | 仿真：线性 $5\ \Omega$ [pdf:p5 Fig. 11] | 仿真：非线性 [pdf:p6 Fig. 13] | 实验：线性 $2\ \Omega$ / $5\ \Omega$ / 非线性 [pdf:p6–p7 Fig. 15–18] | 定量误差值 |
|---|---|---|---|---|---|
| **ITM** | 稳定，高精度 | **失稳** | 稳定，有偏差 | $2\ \Omega$ 稳定但受噪声误差增大；$5\ \Omega$ 未绘（失稳）；非线性**失败** | 原文未报告 |
| **TFA** | 稳定，高精度 | **失稳** | **失稳** | **全部实验场景失败**（数值失稳且对噪声极敏感） | 原文未报告 |
| **TLM** | 稳定，误差较大 | 稳定，误差较大 | 稳定，有误差 | 三组实验均稳定，但误差较大（受噪声与固定 $\Delta t$ 影响） | 原文未报告 |
| **PCD** | 稳定，误差较大 | 稳定，误差较大 | **失稳** | 线性实验因 $\|G_{OL\_PCD}\|\approx 1$ 累积误差致明显直流漂移（Fig. 15）；非线性失稳 | 原文未报告 |
| **DIM** | 稳定，高精度 | 稳定，高精度 | 稳定（延时致 $z^*$ 估算微偏） | 线性 $2\ \Omega$、$5\ \Omega$ 高稳定高精度；非线性稳定且最贴近 correct | 原文未报告 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表 / 公式 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| **p1** | 题录、Sec. I、Fig. 1 | 作者单位与 ONR 资助；CHIL（±10 V）与 PHIL 架构对比框图 [pdf:p1 Fig. 1]；现有研究缺口 | 核对真实题名、页脚版权号与 CHIL/PHIL 概念框图 |
| **p2** | Sec. II、II.A、Fig. 2–3、Eq. (1)–(4) | 分压器电压型 ITM 失稳算例（$Z_S=2\ \Omega, Z_L=1\ \Omega$）[pdf:p2 Fig. 2, Eq. (1)–(2)]；ROS–Interface–HUT 通用框图与 Nyquist/Popov 判据 [pdf:p2 Fig. 3, Eq. (3)–(4)] | 核对分压器接线、块图符号定义与 $G_{OL}$ 负号约定 |
| **p3** | Sec. II.B、III.A–B、Fig. 4、Eq. (5)–(9) | 电压型 ITM 失稳 [pdf:p3 Eq. (5)]；扰动传函精度评估 [pdf:p3 Eq. (6)]；电流型 ITM 电路 [pdf:p3 Fig. 4, Eq. (7)]；ITM 双型公式 [pdf:p3 Eq. (8)–(9)] 与 TFA 引出 | 核对 Eq. (6) 及 Eq. (8)–(9) 符号微差与电流型 ITM 接线 |
| **p4** | Sec. III.B–D、Fig. 5–7、Eq. (10)–(14) | RL 型 TFA 离散推导与电路 [pdf:p4 Eq. (10)–(12), Fig. 5] 及缺陷；TLM Bergeron 等效电路与传函 [pdf:p4 Fig. 6, Eq. (13)–(14)]；PCD 电路 [pdf:p4 Fig. 7] | 核对 TFA/TLM/PCD 三种接口电路原图及 Eq. (12)/(14) |
| **p5** | Sec. III.E、IV.A、Fig. 8–11、Eq. (15)–(16) | PCD/DIM 传函与 DIM 电路 [pdf:p5 Eq. (15)–(16), Fig. 8]；Case 1 线性电路参数 [pdf:p5 Fig. 9]；$R_S=2\ \Omega, 5\ \Omega$ Simulink 波形放大对比 [pdf:p5 Fig. 10–11] | 核对 Eq. (16) 分母原稿排版、Case 1 参数与仿真波形 |
| **p6** | Sec. IV.B、V、Fig. 12–16 | Case 2 整流电路参数 [pdf:p6 Fig. 12] 与仿真对比 [pdf:p6 Fig. 13]；RTDS+50 kVA 功放实验台 [pdf:p6 Fig. 14]；PCD 漂移 [pdf:p6 Fig. 15] 与 $2\ \Omega$ 实验对比 [pdf:p6 Fig. 16] | 核对非线性电路参数、实验硬件规格与 PCD 直流漂移 |
| **p7** | Sec. V 续、VI–VIII、Fig. 17–18、Ref. [1]–[16] | $5\ \Omega$ 线性与非线性实测波形放大对比 [pdf:p7 Fig. 17–18]；五类算法总结与 DIM 推荐 [pdf:p7 Sec. VI–VII]；16 篇文献（注：[9] 与 [11] 重复） | 核对实测波形贴合度、推荐选型原则及原始参考文献 |
