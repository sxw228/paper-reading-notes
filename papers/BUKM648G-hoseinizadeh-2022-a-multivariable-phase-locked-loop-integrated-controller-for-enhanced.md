# A Multivariable Phase-Locked Loop-Integrated Controller for Enhanced Performance of Voltage Source Converters Under Weak Grid Conditions

**作者**：Seyed Milad Hoseinizadeh, Houshang Karimi, Masoud Karimi-Ghartemani, Saeed Ouni
**出处**：IEEE Transactions on Industrial Electronics, Vol. 69, No. 10, pp. 10079–10089
**年份**：2022
**DOI**：10.1109/tie.2022.3146607
**Zotero key**：BUKM648G
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
弱电网（低短路比 SCR、高阻抗 $R_g+j\omega L_g$）下，PCC 电压强依赖于 VSC 输出电流，PLL 与电流控制环及功率参考生成环节产生强耦合与负阻尼，导致常规静止（$\alpha\beta$）或同步（$dq$）坐标系矢量电流控制振荡甚至失稳 [pdf:p1 Sec. I] [pdf:p2 Sec. II-B]。同时，弱电网有功传输受最小无功约束，不对称故障下常规无负序提取的 PLL 会引入二倍频幅值纹波导致电流畸变 [pdf:p6 Sec. IV] [pdf:p7 Sec. V-B]。

### 方法机制
1. **弱电网与三相 ePLL（UTSP）联合 LTI 建模**：对两电平三相 VSC（串联 RL 滤波 $R_t, L_t$）及弱电网（$R_g, L_g$）消去 $di_{\alpha\beta}/dt$ 得 PCC 电压代数关系 [pdf:p2–p3 Eq. (1)–(3)]。引入含正/负序交错提取器的简化 UTSP（三相 ePLL），将其正序提取器精确 LTI 状态 $[x_{1\text{pll}}, x_{2\text{pll}}]^T$（不依赖小信号线性化）与电流 $[i_\alpha, i_\beta]^T$ 合并为 4 阶广义对象，且对所有参数可控、可观、最小相位 [pdf:p2 Sec. I] [pdf:p3 Eq. (4)–(6)]。
2. **静止坐标系多变量伺服-LQR 状态反馈**：由三部分构成 [pdf:p3 Fig. 3]：① **参考生成器**：用 UTSP 平滑正序估计 $x_{\text{pll}}$ 替代实测 PCC 电压生成 $i^*_{\alpha\beta}$，揭示 $Q^*\neq 0$ 时参考生成器与 PLL 均引入通道交叉耦合（$Q^*=0$ 时仅 PLL 引入） [pdf:p4 Eq. (7)]；② **伺服补偿器**：用算子 $p(D)=D^2+\omega^2$ 的 4 阶最小实现实现正弦无静差跟踪与扰动抑制 [pdf:p4 Eq. (8)–(10)]；③ **LQR 状态反馈**：对 8 维状态 $x=[x_c^T, x_p^T]^T$ 施 $u=-[K_c\ K_p]x$，经 $(D^2+\omega^2)$ 变换消去 $v_g$ 后由 MATLAB `lqr` 依序调权重 $q_1, q_2, q_7, q_8$ 配极点 [pdf:p4 Eq. (11)–(14)] [pdf:p5 Fig. 4]。
3. **最小无功约束分析**：忽略 $R_g$ 推导 PCC 电压实部有实数解的充要条件，得下界 $Q_{\min}$ 并证明 $Q=Q_{\min}$ 对应 $\text{SCR}=1$ [pdf:p6 Eq. (15)–(19)]。

### 精确边界条件
- **已验证范围**：根轨迹覆盖 $L_g\in[10, 28]$ mH 及 $P\in[0, 5]$ kW、$Q\in[0, 5]$ kVAr [pdf:p5 Fig. 5–6]；MATLAB 仿真验证 SCR=7.0, 3.5, 2.0, 1.0 功率阶跃及 SCR=3.5、VUF=80% 两相接地故障 [pdf:p5 Table I] [pdf:p6–p7 Sec. V]；样机实验验证 SCR=5.1 强电网与 SCR=1 极弱电网功率阶跃 [pdf:p8–p10 Sec. VI]。
- **显式前置条件**：直流侧为恒定电压 $V_{dc}$ 理想源，不考虑直流侧动态及直流电压外环 [pdf:p2 Sec. II-A]；采用两电平 VSC、RL 滤波与 SPWM [pdf:p2 Sec. II-A]；$Q_{\min}$ 推导忽略电网电阻 $R_g$ [pdf:p6 Sec. IV]。
- **本文未涵盖或未报告**：未报告 UTSP 参数 $\mu_1, \mu_2, \mu_3$ 与 LQR 权重 $q_5$ 最终值 [pdf:p3–p4 Sec. II-C Sec. III-C]；未报告数字控制采样周期、离散化方法、OP5700 步长/资源占用及 f28335 DSP 执行时间 [pdf:p8 Sec. VI] [pdf:p10 Sec. VI]；Table II 未单列实验 $R_t, R_g$ 及实验增益矩阵 $K$，实验未测不对称故障或频率偏移 [pdf:p8 Table II] [pdf:p8–p10 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **PCC 电压耦合与增广 LTI 模型**：$v_{s\alpha\beta}=\xi v_{g\alpha\beta}+\sigma v_{t\alpha\beta}+\tau i_{\alpha\beta}$，其中 $\xi=L_t/(L_g+L_t)$、$\sigma=L_g/(L_g+L_t)$、$\tau=(R_g L_t-L_g R_t)/(L_g+L_t)$ [pdf:p3 Eq. (3)]；广义对象 $\dot{x}_p=A_p x_p+B_p u+F_p W$（$x_p=[i_\alpha,i_\beta,x_{1\text{pll}},x_{2\text{pll}}]^T$，$u=[v_{t\alpha},v_{t\beta}]^T$，$W=[v_{g\alpha},v_{g\beta}]^T$） [pdf:p3 Eq. (4)–(6)]。参考电流 $i^*_\alpha=\frac{2}{3V_p^2}(P^* x_{1\text{pll}}+Q^* x_{2\text{pll}})$，$i^*_\beta=\frac{2}{3V_p^2}(P^* x_{2\text{pll}}-Q^* x_{1\text{pll}})$ [pdf:p4 Eq. (7)]。原稿口径注记：Eq. (4)–(6) 中 PLL 频率耦合项为 $-\omega x_{2\text{pll}}, +\omega x_{1\text{pll}}$ [pdf:p3 Eq. (4)–(6)]，而 Eq. (11) 与 Eq. (13) 写为 $+\omega x_{2\text{pll}}, -\omega x_{1\text{pll}}$（及 $+\omega z_{2\text{pll}}, -\omega z_{1\text{pll}}$） [pdf:p4 Eq. (11) Eq. (13)]，两处符号相反。
- **LQR 代价与极点配置**：$J=\int_0^\infty[q_1(e_\alpha^2+e_\beta^2)+\frac{q_2}{\omega^2}(\dot{e}_\alpha^2+\dot{e}_\beta^2)+q_5(z_\alpha^2+z_\beta^2)+q_7 z_{1\text{pll}}^2+q_8 z_{2\text{pll}}^2+v_\alpha^2+v_\beta^2]dt$ [pdf:p4 Eq. (14)]。权重依序调为 $q_1:10^8\to 10^{13}$、$q_2:10\to 10^{7.3}$、$q_7:0\to 10$、$q_8:0\to 10^{0.5}$（文本层误抽为 `100.5`，以原图为准） [pdf:p4 Sec. III-C]，$2\times 8$ 增益矩阵 $K=[K_c\ K_p]$ 见第 5 页底，闭环极点为 $-297\pm j632$、$-281\pm j557$、$-683\pm j293$、$-505\pm j45$ [pdf:p4 Sec. III-C] [pdf:p5 Eq. unnumbered]。
- **最小无功约束**：$Q\ge Q_{\min}=(K_{\text{line}}^2 P^2-V_g^4/4)/(V_g^2 K_{\text{line}})$（$K_{\text{line}}=\frac{2}{3}\omega L_g$，原文亦记 $K$），$Q=Q_{\min}$ 时 SCR=1 [pdf:p6 Eq. (16)–(19)]。

### 实验与仿真配置及基线
- **仿真（MATLAB，Table I）**：$V_{dc}=600$ V，$v_s=120$ V rms，$f=60$ Hz，$f_{sw}=5$ kHz，$R_t=0.1\ \Omega$，$L_t=5$ mH，$R_g=1$ m$\Omega$，$L_g\in\{4,10,17,28\}$ mH，对应 $S\approx 5$ kVA 下 SCR$\in\{7.0,3.5,2.0,1.0\}$ [pdf:p5 Table I]。
- **实验（Table II）**：Semikron MiniSkiiP 三相 IGBT 桥（SKHI61 驱动，40 kW），Chroma PV 源 $V_{dc}=150$ V，Chroma 61830 电网模拟器线电压 52 V rms（相电压 30 V rms）、$f=60$ Hz，$f_{sw}=5$ kHz，$L_t=5$ mH，$L_g\in\{5,20\}$ mH [pdf:p8 Table II Sec. VI]。Fig. 13–18 运行于 OPAL-RT OP5700 FPGA 实时仿真器（OP8660 采数）；Fig. 19 示波器实拍来自 `eZdsp f28335` DSP 板 [pdf:p8 Sec. VI] [pdf:p10 Sec. VI]。
- **对比基线**：无 PLL 状态反馈的多变量 LQR（$K$ 为 $2\times 6$，闭环极点 $-290.5, -441.2\pm j616$）；不平衡故障下基线采用无负序提取的常规 PLL [pdf:p7 Sec. V Sec. V-B]。

### 核心量化结果表

| 工况 | 条件与阶跃 | 传统控制器（无 PLL 反馈） | 所提控制器（含 PLL 反馈） | 证据页码 |
|---|---|---|---|---|
| 仿真：弱电网阶跃 | $S\approx 5$ kVA，$Q:0\to 2.9$ kVAr，$P:0\to 4$ kW，SCR 7.0 降至 1.0 | SCR<1.95 振荡加剧，SCR=1.26 失稳，SCR=1.0 无法稳定 | 全范围无超调，调节时间 $15\to 50$ ms，SCR=1.0 稳定 | [pdf:p1 Abstract] [pdf:p6 Fig. 8–9] [pdf:p7 Sec. V-A] |
| 仿真：不平衡故障 | $P=3$ kW, $Q=4$ kVAr, $L_g=10$ mH（SCR=3.5），VUF=80% | 电流严重畸变，THD 高达 15% | 电流正弦，THD 低于 1% | [pdf:p7 Sec. V-B Fig. 10–11] |
| 实验：强电网有功 | $L_g=5$ mH（SCR=5.1, $S\approx 280$ VA），$Q=200$ VAr, $P:0\to 200$ W | 响应快，与所提方法几乎一致 | 响应快，与传统方法几乎一致 | [pdf:p8 Sec. VI Fig. 13–14] |
| 实验：极弱电网无功 | $L_g=20$ mH（SCR=1, $S\approx 350$ VA），$P=0, Q:50\to 100$ VAr | 超调 $M_p=82\%$，调节时间 $T_S=60$ ms | 超调 $M_p=25\%$，调节时间 $T_S=20$ ms | [pdf:p8–p9 Sec. VI Fig. 15–16] |
| 实验：极弱电网有功 | $L_g=20$ mH（SCR=1），$Q=165$ VAr（$Q_{\min}=161$ VAr），$P:200\to 300$ W | 失稳（OP5700 与 f28335 DSO 均失稳） | 无明显超调，调节时间 25 ms，稳定 | [pdf:p8–p10 Sec. VI Fig. 17–19] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 页面展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 期刊页眉（IEEE TIE Vol. 69, No. 10, p. 10079）、摘要结论与弱电网文献综述 | 核对题录、资助信息及 SCR=1.95/1.26/1.0 宣称 |
| [pdf:p2] | Sec. I 续、Sec. II-A–II-B、Fig. 1、Eq. (1)–(2) | 两电平 VSC 弱电网单线图与控制框图（Fig. 1），恒压直流源假设与 KVL 方程 | 核查拓扑边界、信号流向与直流侧忽略假设 |
| [pdf:p3] | Sec. II-B–II-D、Sec. III-A、Fig. 2–3、Eq. (3)–(6) | 三相 ePLL（UTSP）正负序框图（Fig. 2）、所提控制总框图（Fig. 3）及 4 阶状态矩阵 | 核对 UTSP 内部互联、$A_p/B_p/C_p/F_p$ 矩阵及耦合项符号 |
| [pdf:p4] | Sec. III-B–III-C、Eq. (7)–(14) | 参考电流、伺服补偿器、8 阶总方程、$(D^2+\omega^2)$ 变换、LQR 代价与权重调节 | 核验 Eq. (11)(13) 符号注记及文本层误抽的 $q_8=10^{0.5}$ |
| [pdf:p5] | **图片表 Table I**、Fig. 4–6、Sec. III-D、未编号 $K$ 矩阵 | 仿真参数表（图片表）、LQR 极点轨迹（Fig. 4）、$L_g$ 与 $P/Q$ 根轨迹（Fig. 5–6）及 $K=[K_c\ K_p]$ | 必看原图读取 Table I 全表、$K$ 矩阵精确数值与根轨迹 |
| [pdf:p6] | Sec. IV、Fig. 7–9、Eq. (15)–(19) | $Q_{\min}$ 与 $P, L_g$ 曲线（Fig. 7）、不同 SCR 仿真暂态波形（Fig. 8–9）与 $Q_{\min}$ 推导 | 核对 SCR=1 边界推导与仿真功率/电压波形对比 |
| [pdf:p7] | Sec. V、Sec. VI 开头、Fig. 10–11 | 基线极点说明、弱电网量化及 VUF=80% 不平衡故障电流与 THD 仿真（Fig. 10–11） | 核查不平衡故障下三相波形与 THD 曲线 |
| [pdf:p8] | Sec. VI、**图片表 Table II**、Fig. 12–14 | 实验参数表（图片表）、实验台照片（Fig. 12）及强电网 $L_g=5$ mH 实测波形（Fig. 13–14） | 必看原图读取 Table II 参数、硬件实物与强电网实测 |
| [pdf:p9] | Sec. VI 续、Fig. 15–18 | 极弱电网 $L_g=20$ mH（SCR=1）无功阶跃（Fig. 15–16）与有功阶跃（Fig. 17–18）实测 | 核查极弱电网下传统方法失稳与所提方法稳定调节波形 |
| [pdf:p10] | Sec. VI 尾、Sec. VII、Fig. 19、Ref. [1]–[16] | f28335 DSP 极弱电网有功阶跃示波器实拍（Fig. 19，含刻度）、结论与前半参考文献 | 核查示波器通道量程、时基、失稳实拍与结论汇总 |
| [pdf:p11] | Ref. [17]–[32]、作者简介 | 后半参考文献（UTSP [28][30]、LQR 设计 [29][32] 等）与四位作者简历 | 追溯 UTSP 与多变量伺服 LQR 前作 |
