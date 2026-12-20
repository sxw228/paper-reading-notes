# Recursive Self-Improvement LLM Agents for Inverter Dynamic Model Identification

**作者**：Jie Feng, Xiaoyang Wang, Xin Chen, and Yuanyuan Shi
**出处**：arXiv 预印本（arXiv:2609.14260v1 [eess.SY]，Position Paper）
**年份**：2026
**DOI**：10.48550/arxiv.2609.14260
**Zotero key**：EGRMFTSA

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** [pdf:p1–p2 Sec. I]：商用逆变器（IBRs）控制为黑箱，电网仅得 PCC 量测。白箱需披露；黑箱缺解释；稀疏/符号回归难表征多层反馈与控制先验。本立场论文（未评审）用递归自改进（RSI）LLM 智能体在类型化框图空间搜索可解释小信号灰箱模型。
- **方法机制** [pdf:p3 Fig. 1]、[pdf:p5–p8 Sec. IV–V]：
  1. **双层辨识与文法**：外层 LLM $\pi_\psi$ 通过局部代码编辑搜索跨运行点共享结构 $G\in\mathcal{G}$，内层逐运行点独立拟合参数 [pdf:p5 Sec. III]。词表含 23 种线性化模块（6 类），端口分 scalar/dq_vec/power_pair 且同型相连；校验器强制恰含 1 个滤波（LCL/LFilter）、定义网侧电流输出、输入单源驱动（叠加显式求和，空端接 ConstZero）并满足阶数界；非法/报错/超时候选不拟合，赋固定负奖励且不入父代库 [pdf:p5–p6]、[pdf:p11–p13]。
  2. **评估与双通道 RSI（ThetaEvolve）**：内层非线性最小二乘用参数盒、向量拟合初值+5 重启与跨运行点暖启动，返回对数奖励及三轴残差（5–50/50–500/500–2k/2k–5k Hz、4 导纳通道、各运行点误差及模块/阶数/残差/参数计数）[pdf:p6 Sec. IV-B]。上下文递归用 10 岛环形归档（容量 10,000、精英 200，采样精英 0.6/当前岛 0.2/全局 0.2，每 ~1,000 候选邻岛迁 10%），单父代配控制先验，编辑按局部 0.3/模块 0.4/子环 0.3 抽样；权重递归用截断重要性权重 GRPO 测试时更新 $\psi$ [pdf:p6–p8 Sec. V]。
- **精确边界条件** [pdf:p8–p10]：
  - **已验证**：单台仿真三相 GFL；无噪 DAE 频扫导纳（5 Hz–5 kHz，$K=16$，$p^*=1$ p.u.，$q^*\in\{+0.3,-0.3\}$ p.u.）；DeepSeek-R1-0528-Qwen3-8B 双通道同开 [pdf:p8–p9]。
  - **前置条件**：滤波属 LCL/LFilter 家族（参数未知），真值可由 23 模块表达；单位功率因数平衡点近似（$V_0^{DQ}=[1,0]^\top$）；参数逐运行点独立拟合，新运行点须重拟合 [pdf:p5]、[pdf:p10]、[pdf:p12]。
  - **未涵盖/未报告**：未测含噪、留出运行点、共享参数、GFM/混合/多机、硬件实测与无源性/稳定约束；未做冻结策略消融及 SINDy/向量拟合对比 [pdf:p3]、[pdf:p10 Sec. VII]；未报告真值参数、16 频点表、总预算/耗时/硬件、最小二乘求解器与暖启动阈值、$(\epsilon_{pg},w_{\max})$、非法负奖励、拟合 15 模块参数及重复次数 $N$ 与方差 [pdf:p5–p9]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（标幺，$\omega_0=2\pi\cdot 60$ rad/s [pdf:p11]）：旋转 $z^{dq}=R(\delta)z^{DQ}$、LCL、SRF-PLL、外环 PI 与内环 PI（含 $e^{dq}$ 前馈与 $(\omega/\omega_0)L_FJi_i^{dq}$ 解耦）线性化得 $\Delta i_g^{DQ}(s)=Y(s)\Delta v^{DQ}(s),Y(s)=C(sI-A)^{-1}B\in\mathbb{C}^{2\times 2}$ [pdf:p3–p4 Eq. (1)–(11)]。误差 $\text{NRMSE}_m=(\sum_k\|Y_m(j\omega_k;G,\theta_m)-\hat{Y}_m\|_F^2/\sum_k\|\hat{Y}_m\|_F^2)^{1/2}$ [pdf:p5 Eq. (14)]；双层优化 $\min_{G\in\mathcal{G}}\frac{1}{M}\sum_m\text{NRMSE}_m(G,\theta_m^\star)$，内层 $\theta_m^\star=\arg\min_{\Theta(G)}\text{NRMSE}_m$、$\underline{n}\le n(G)\le\overline{n}$ [pdf:p5 Eq. (15)]；奖励 $R(G)=-\log(\overline{\text{NRMSE}}+10^{-8})$ [pdf:p6 Eq. (19)]；GRPO 用优势 $\hat{A}^{(i)}=(R_t^{(i)}-\mu_c)/(\sigma_c+10^{-6})$、权重 $w_{i,\ell}=\min(\pi_{train}/\pi_{serve},w_{\max})$ 与策略比 $r_{i,\ell}(\psi)$ 优化 $J_{GRPO}(\psi)$ [pdf:p7–p8 Eq. (23)–(26)]。
- **实验配置** [pdf:p8–p9]：真值（Fig. 4(a)）为 Rot_v/Rot_i+LCL+LPF1/SRF_PLL+PQ_calc/分轴 PI/PackDQ+PI_dq/$e^{dq}$ 前馈/JMul；初始为开环 Gain_dq+LFilter（$\Delta\omega=0$，NRMSE 0.470）[pdf:p8 Fig. 3]；每批 32×16=512 候选，lr $10^{-6}$，无改动 -0.3，阶数 $[0,30]$ [pdf:p8 Sec. V-F]；参照为真值拟合（0.047）与初始模型 [pdf:p9]。
- **核心量化表**：

| 词表类 [pdf:p5 Tab. I] | 23 模块（参数盒见 [pdf:p12–p13]） | 阶 |
|---|---|---|
| Physical plant(2) | LCL, LFilter | 6,2 |
| Dynamic control(5) | PI, PI_dq, LPF1, LPF1_dq, Integrator | 1–2 |
| Synchronization(1) | SRF_PLL | 2 |
| Operating point(3) | Rot_v, Rot_i, PQ_calc | 0 |
| Static algebra(9) | Gain/Gain_dq/Negate/Negate_dq/PackDQ/SliceD/SliceQ/JMul/ConstZero | 0 |
| Residual(3) | Pade1, Pade1_dq, Notch | 1–2 |

| Step [pdf:p9 Tab. II] | 改动 | NRMSE | 修正层级/频段 |
|---|---|---|---|
| 0 | LCL plant+open-loop gain（微差） | 0.470 | 物理滤波 |
| 4 | SRF-PLL+PQ calc+power PI | 0.150 | 同步与外环（5–500 Hz） |
| 8 | LPF (+JMul decoupling) | 0.085 | 量测滤波与解耦 |
| 9 | Park rotations | 0.074 | 坐标变换线性化 |
| 12 | inner-loop parameter refit | 0.050 | 达 <0.05 带 |
| 34 | Padé delay | 0.046 | 延迟残差（2–5 kHz） |
| 66 | JMul (final decoupling) | 0.0435 | 最佳（15 阶/15 模块，多 Gain_dq/Pade1_dq） |
| 真值拟合 [pdf:p9] | 已知真值结构+非线性最小二乘 | 0.047 | 全频段参考（分频段/通道未单列） |

- **原稿微差**：(1) 初始滤波：[pdf:p8 Fig. 3]/Sec. VI-A 为 LFilter+Gain_dq，[pdf:p9 Tab. II] Step 0 印 LCL+open-loop gain；(2) 无训练模式：[pdf:p2 Sec. I] 称研究 RL 与大模型无训练搜索，[pdf:p3 Sec. II-A]/[pdf:p10 Sec. VII-B] 写明后者与消融留作未来工作；(3) 真值与符号：[pdf:p4 Fig. 2] 无 PLL 前置 LPF、PCC 标于 C_f 且网侧记 L_g,R_g，[pdf:p9 Fig. 4] 真值含 LPF1 且 Fig. 4/[pdf:p12] 记 L_C,R_C；(4) 舍入：[pdf:p9 Tab. II]/Fig. 5 为 0.0435，Fig. 6 图例印 0.044。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产 | 内容与回查要点 |
|---|---|---|
| [pdf:p1] | 首页/Sec. I | 题名、单位、未评审声明、Odessa 事故与综述 |
| [pdf:p2] | Sec. I–II-A | RSI LLM 脉络、立场、三贡献与智能体定义 |
| [pdf:p3] | Fig. 1/Eq. (1)–(3) | RSI 闭环图（数据流/非法淘汰）；旋转与 LCL |
| [pdf:p4] | Fig. 2/Eq. (4)–(11) | 必查：GFL 电路控制图（PCC 标位与符号）；导纳 |
| [pdf:p5] | Tab. I/Eq. (12)–(16) | 双层目标、NRMSE、23 模块表与互联文法 |
| [pdf:p6] | Sec. IV-B–V-A/Eq. (17)–(20) | 重启/暖启动、奖励、三轴残差与 10 岛归档 |
| [pdf:p7] | Context/Eq. (21)–(24) | 上下文、编辑粒度、控制先验摘录与 GRPO 优势 |
| [pdf:p8] | Fig. 3/Eq. (25)–(27) | 必查：初始 LFilter+Gain_dq（对照 p9）；GRPO/超参 |
| [pdf:p9] | Fig. 4–6/Tab. II | 必查：真值 vs 15 模块图（灰框）；Tab. II 与伯德图 |
| [pdf:p10] | Sec. VII/Ref. [1]–[13] | 结论、局限（无噪/过拟合/非唯一）、消融缺失与展望 |
| [pdf:p11] | Ref. [14]–[36]/App. A-A–B | 文献续；附录 A 信号宽度、组装方程与参数绑定 |
| [pdf:p12] | App. A-B–E/Eq. (30)–(36) | 滤波矩阵、动态控制 5 模块、PLL 与运行点 3 模块 |
| [pdf:p13] | App. A-F–G | 静态代数 9 模块与残差 3 模块及参数盒 |
