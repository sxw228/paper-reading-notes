# State-Feedback Reshaping Control of Voltage Source Converter

**作者**：Federico Cecati, Rongwu Zhu, Sante Pugliese, Marco Liserre, Xiongfei Wang
**出处**：IEEE Transactions on Power Electronics, vol. 37, no. 12, pp. 14280–14293（源 PDF 为 Aalborg University 存档的录用作者手稿，Accepted author manuscript）
**年份**：2022
**DOI**：10.1109/TPEL.2022.3191428
**Zotero key**：6EBZEVAX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
弱电网下跟网型 VSC 的 SRF-PLL、DVC 与 AVC 交互易引发近/次同步低频振荡 [pdf:p3 Sec. I]。传统 SISO 虚拟导纳重塑忽略 d-q 交叉耦合与直流侧动态，在超弱网（SCR 低至 1.3）及多机并联场景下阻尼受限 [pdf:p3 Sec. I] [pdf:p10 Sec. V-B]。

### 方法机制
1. **广义被控对象建模**：将 L 滤波三相 VSC（含 $C_{dc}$、上游电流源 $i_{dc}=P^*/v_{dc}$）、多环主控（DVC、AVC、SRF-PLL、电流内环）及戴维南阻抗 $Z_g(s)=R_g+sL_g$ 共同纳入设计对象，构建 3 输入（$i_{dc}, e_d, e_q$）、3 输出（$v_{dc}, i_{gd}, i_{gq}$）、11 维非线性状态空间模型；交流内环采用诺顿等效低频模型 [pdf:p4 Fig. 1] [pdf:p5 Eq. (1)–(5)]。
2. **离线平衡点与线性化**：给定参数 $\Gamma$ 与运行点 $(d^*, r^*)$，令 $u=0$，经符号求雅可比与平启动 Newton-Raphson 迭代求 $x_e$，得线性化模型 $\dot{x}=Ax+Bu$ [pdf:p5 Fig. 2] [pdf:p5 Sec. II-B]。
3. **带在线调节系数的状态反馈重塑**：在 $i_g^*$ 上叠加 $u = -\sigma K(x - x_e)$（$K \in \mathbb{R}^{2\times 11}$，$\sigma \in [0,1]$，前馈 $x_e$ 取平衡点或平启动初值）[pdf:p6 Fig. 3] [pdf:p6 Eq. (6)]。离线算法仅将 $\zeta_k < \bar{\zeta}=0.4$（约对应 $45^\circ$ 相位裕度）的特征值沿等自然频率移至 $\bar{\zeta}=0.4$，其余极点不变，再以 MATLAB `place(A,B,P)` 求 $K$ [pdf:p7 Fig. 6] [pdf:p7 Sec. III-A]。
4. **状态获取与最弱网初始化**：$v_{dc}, i_g$ 直接量测，$\Phi_{dc}, \Phi_g, \Phi_q$ 取自现有 PI 积分器，$i_c=G_c(s)i_g^*$（$G_c(s)=\omega_{cc}/(s+\omega_{cc})$），$\delta$ 由 PLL 输出积分得，$v_{cc}=v_g-K_p(i_c-i_g)$ [pdf:p6 Fig. 3] [pdf:p7–p8 Sec. III-B]。面对未知/时变 $Z_g$，按预期最大 $Z_g$（最低 SCR）设计 $K$，电网变强时无需重算 [pdf:p10 Sec. V-A]。

### 精确边界条件
- **已验证范围**：单机特征值鲁棒性（SCR 1.1–4.5、$e$ 0.75–1.1 p.u.、$P^*$ 0–1.2 p.u.）[pdf:p9 Fig. 8] [pdf:p9 Fig. 9]；SCR = 2.5 下 9 通道频域响应 [pdf:p8 Fig. 7]；1 kW 缩比样机弱/强网直流有功阶跃 [pdf:p12 Fig. 13] [pdf:p12 Fig. 14]；Typhoon 402 三机并联 HIL 的 VSC 3 并网、0.25 p.u. 电压跌落与 +2 Hz 频率阶跃 [pdf:p13 Fig. 15] [pdf:p13 Fig. 16] [pdf:p14 Fig. 17]。
- **显式前置条件**：仅针对平衡点存在的小信号低频稳定；$P^* > 1.2$ p.u. 或 $e < 0.7$ p.u. 致平衡点不存在、Newton-Raphson 不收敛的工况被明确排除 [pdf:p5 Sec. II-B] [pdf:p10 Sec. V-A]。需已知 $\Gamma$ 与最弱网 $Z_g$，主控按常规整定，在线调 $\sigma$ 需平滑渐变 [pdf:p7 Sec. III-A]。
- **本文未涵盖或未报告**：未给出各控制环 PI 参数与 $\omega_{cc}$ 数值、三机线间阻抗 $Z_{l1,2}, Z_{l2,3}$ 具体值、缩比平台 $K$ 矩阵/控制器型号/采样周期，以及 SISO 带通滤波器 $B(s)$ 具体传递函数；未验证不对称故障、LCL 高频谐振及多机同时投运 MIMO 重塑的协同整定。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **11 维非线性 VSC 模型** [pdf:p5 Eq. (1)–(5)]：内环诺顿模型 $\dot{v}_{cc}=K_i(i_c-i_g)$、$\dot{i}_c=-\omega_{cc}i_c+\omega_{cc}i_g^*$、$v_g=K_p(i_c-i_g)+v_{cc}$；状态 $x=[i_c, v_{dc}, \Phi_{dc}, \Phi_g, \delta, \Phi_q, v_{cc}, i_g]^T \in \mathbb{R}^{11}$（$i_c, v_{cc}, i_g$ 为 dq 向量）；直流动态 $\dot{v}_{dc}=-\frac{3}{2C_{dc}}\frac{v_g\cdot i_g}{v_{dc}}+\frac{P^*}{C_{dc}v_{dc}}$；电网方程 $\dot{i}_g=-\frac{R_g}{L_g}i_g-\Omega i_g+\frac{1}{L_g}v_g-\frac{1}{L_g}T(\delta)e$。
- **控制律与基线** [pdf:p6 Eq. (6)] [pdf:p10 Eq. (11)] [pdf:p12 Eq. (12)]：所提 MIMO 为 $u=-\sigma K(x-x_e)$（三机 VSC 1 完整 $2\times 11$ 增益见 Eq. (12)，如 $\delta$ 对应 $u_d, u_q$ 增益 15819 与 86267，呈强不对称性）；对比基线 SISO 为 $u=B(s)Y_v v_g$（$Y_v=10$ S）。
- **闭环 $3\times 3$ 传递矩阵** [pdf:p8 Eq. (7)–(10)]：$W(s)=C(sI-(A-\sigma BK))^{-1}E+F$，分块 $W_{dc}, W_v, W_i, W_g$；原文强调 $W_g(s)=i_g/e$ 含 $Z_g$，非变流器输出导纳 [pdf:p9 Sec. IV]。

### 实验配置
- **单机算例（Table I）**：4 MW、690 V 线电压、$R/X=0.3$、$v_{dc}=1200$ V、$f_{sw}=2$ kHz、$C_{dc}=22$ mF、$L_f=0.1$ mH [pdf:p9 Table I]。
- **三机 HIL（Table II，Typhoon 402，步长 $1\ \mu\text{s}$）**：690 V、$R/X=0.3$、SCR = 1.3、1200 V dc、2 kHz、$L_f=0.1$ mH、配制动斩波器；VSC 1、2、3 功率 1、1.2、0.8 MW，$C_{dc}$ 22、20、22 mF，PLL 整定时间 0.2、0.2、0.18 s；仅 VSC 1 启用 AD（SISO $Y_v=10$ S 或 MIMO $\sigma=1$）[pdf:p10 Table II] [pdf:p11 Sec. VI-B]。
- **实验室缩比背靠背平台（Table III）**：1 kW、600 V dc、$C_{dc}=1.2$ mF、10 kHz、功放峰值 250 V、LCL 滤波（$L_{f1}=5$ mH、$C_f=15\ \mu\text{F}$、$L_{f2}=0.5$ mH）；弱网 $Z_g=35$ mH（SCR = 1.6），强网 $Z_g=18$ mH（SCR = 3），示波器采样率 2.50 kS/s [pdf:p11 Table III] [pdf:p12 Fig. 12]。

### 核心量化结果表

| 测试场景与工况 | 对比方案 | 核心量化指标与现象 | 源 PDF 定位 |
|---|---|---|---|
| 单机设计（SCR = 10 至 1.3） | 传统多环 vs MIMO | SCR = 10 时 $K=0$；SCR $\le 7$ 欠阻尼极点统一配至 $\bar{\zeta}=0.4$ | [pdf:p6 Fig. 4] [pdf:p7 Sec. III-A] |
| 单机鲁棒性：SCR 变化（SCR = 1.3 设计） | 固定 $K$ MIMO | SCR = 1.1 时最低 $\zeta=0.36$；SCR 升至 4.5 阻尼单调提升 | [pdf:p9 Fig. 8] [pdf:p10 Sec. V-A] |
| 单机鲁棒性：$e$ 与 $P^*$ 变化 | 固定 $K$ MIMO | $e=0.75$ p.u. 时最低 $\zeta=0.35$；$P^*=1.2$ p.u. 时 $\zeta=0.37$；$P^*=0$ p.u. 图标 $\zeta=0.34$、正文记 $0.35$ | [pdf:p9 Fig. 9] [pdf:p10 Sec. V-A] |
| 三机特征值对比（SCR = 1.3，仅 VSC 1） | SISO vs MIMO | SISO 极限 $\zeta=0.2$（$Y_v=10$ S，再增右移）；MIMO 达 $\zeta=0.32$（$\sigma=1$） | [pdf:p10 Sec. V-B] [pdf:p11 Fig. 11] |
| 实验室单机弱网（SCR = 1.6，$1\to 0$ kW） | 传统 vs MIMO | 传统振荡暂态 2.2 s；MIMO 暂态 0.42 s 且无持续振荡 | [pdf:p11 Sec. VI-A] [pdf:p12 Fig. 13] |
| 实验室单机强网（SCR = 3，同整定） | 传统 vs MIMO | 传统振荡暂态 1.2 s；MIMO 暂态 0.4 s | [pdf:p11 Sec. VI-A] [pdf:p12 Fig. 14] |
| 三机 HIL：VSC 3 空载并网启动 | 无 AD vs SISO vs MIMO | 无 AD 约 0.5 s 后直流过压三机跳闸；SISO 与 MIMO 均稳定，MIMO 阻尼略高 | [pdf:p11–p12 Sec. VI-B] [pdf:p13 Fig. 15] |
| 三机 HIL：0.25 p.u. 电压跌落（0.5 s） | SISO vs MIMO | SISO 电压恢复上升期诱发持续等幅振荡；MIMO 全程平稳收敛 | [pdf:p12–p13 Sec. VI-B] [pdf:p13 Fig. 16] |
| 三机 HIL：+2 Hz 频率阶跃（0.5 s） | SISO vs MIMO | SISO 频升期起振且频降后持续；MIMO 全程有效阻尼 | [pdf:p13 Sec. VI-B] [pdf:p14 Fig. 17] |

### 原稿口径与图文微差注记
- p1 题名无连字符（State Feedback），p2、p3 带连字符（State-Feedback）；p2 第二作者误拼为 Rongwo Zhu，p1、p3 为 Rongwu Zhu [pdf:p1] [pdf:p2] [pdf:p3]。
- $P^*=0$ p.u. 最低阻尼比在 Fig. 9(b) 标为 $\zeta=0.34$，Sec. V-A 正文记为 $\zeta=0.35$ [pdf:p9 Fig. 9(b)] [pdf:p10 Sec. V-A]。
- Sec. V-B 与结论称 MIMO（0.32）较 SISO（0.2）提升“50%”，按标称值相对增幅为 60% [pdf:p10 Sec. V-B] [pdf:p13 Sec. VII]。
- 导言称 $K(s)$ 为低通滤波矩阵 [pdf:p4 Sec. I]，Eq. (6) 实为静态矩阵 $K$（仅 $i_c$ 重构含 $G_c(s)$）[pdf:p6 Eq. (6)] [pdf:p7 Sec. III-B]；Sec. II 称 Fig. 1 主控为黄框，实图为黑灰实线框 [pdf:p4 Fig. 1]；理论/HIL 用 L 滤波，实验样机用 LCL 滤波 [pdf:p9 Table I] [pdf:p11 Table III]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产编号 | 页面展示内容概要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | AAU 机构库封面页 | 题名、作者、TPEL 37(12) 14280–14293、DOI 与录用作者手稿声明 | 核对文献版本与正式卷期页码 |
| [pdf:p2] | IEEE 版权页 | 版权提示、DOI、作者（含 Rongwo Zhu 拼写笔误）与建议引用 | 核对版权页题名与拼写微差 |
| [pdf:p3] | Title、Abstract、Sec. I | 正文首页；弱网低频失稳、SISO 导纳重塑局限与交直流耦合背景 | 核查论文立论与问题定义 |
| [pdf:p4] | Sec. I–II-A、Fig. 1 | 贡献概述；Fig. 1 三相 L 滤波 VSC、主控、戴维南电网与广义重塑框图 | 回查广义对象红框与 $u$ 叠加点 |
| [pdf:p5] | Sec. II-A–B、Eq. (1)–(5)、Fig. 2 | 11 维非线性状态空间方程；Fig. 2 Newton-Raphson 平衡点与线性化流程 | 复现建模与离线线性化步骤 |
| [pdf:p6] | Sec. III、Eq. (6)、Fig. 3–5 | Fig. 3 重塑实现框图；Fig. 4 SCR 极点配置；Fig. 5 $\sigma\in[0,1]$ 轨迹 | 核查控制架构与 $\sigma$ 调节机制 |
| [pdf:p7] | Sec. III-A–B、Fig. 6 | Fig. 6 离线 $K$ 设计流程图；$\bar{\zeta}=0.4$ 规则、`place` 与状态重构 | 复现极点配置算法与状态获取 |
| [pdf:p8] | Sec. III-B–IV、Eq. (7)–(10)、Fig. 7 | $3\times 3$ 闭环传递矩阵；Fig. 7 SCR = 2.5 下 9 通道 Bode 图 | 查验谐振阻尼与 $W_v(s)$ 低频特性 |
| [pdf:p9] | Sec. IV–V-A、Fig. 8–9、Table I | Fig. 8 SCR 鲁棒性；Fig. 9 $e$ 与 $P^*$ 鲁棒性；Table I 4 MW 单机参数 | 核查极点阻尼标注与单机参数 |
| [pdf:p10] | Sec. V-A–B、Eq. (11)、Table II、Fig. 10 | Table II 三机参数；Fig. 10 三机拓扑；最弱网规则与 SISO 基线公式 | 获取三机参数与 SISO 对比公式 |
| [pdf:p11] | Sec. V-B–VI-B、Fig. 11、Table III | Fig. 11 三机 SISO 与 MIMO 极点对比；Table III 实验室硬件参数 | 核查多机阻尼极限与实验参数 |
| [pdf:p12] | Eq. (12)、Fig. 12–14、Sec. VI-B | Eq. (12) VSC 1 完整 $K$ 矩阵；Fig. 12 实验平台；Fig. 13–14 示波器波形 | 抄录 $K$ 数值与实测暂态时间 |
| [pdf:p13] | Sec. VI-B–VII、Fig. 15–16 | Fig. 15 VSC 3 启动 HIL 波形；Fig. 16 0.25 p.u. 电压跌落 HIL 波形 | 直看启动跳闸与恢复振荡对比 |
| [pdf:p14] | Sec. VII、Fig. 17、Ref. [1]–[28] | Fig. 17 +2 Hz 频率阶跃 HIL 波形；结论收尾与前 28 条参考文献 | 直看频跃 HIL 对比与前段引文 |
| [pdf:p15] | Ref. [29]–[41] | 纯参考文献尾页（电网阻抗测量、非线性建模、同步失稳等） | 追查前置工作（[7]、[12]、[31]） |
