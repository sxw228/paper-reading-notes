# Time-Domain Generalization of Kron Reduction

**作者**：Manish K. Singh, Sairaj Dhople, Florian Dörfler, and Georgios B. Giannakis
**出处**：IEEE Control Systems Letters, Vol. 7, pp. 259–264（2022 年 6 月 23 日在线发表，2023 年卷期）
**年份**：2023
**DOI**：10.1109/lcsys.2022.3185939
**Zotero key**：MD6QA74X
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
经典 Kron 约简仅适用于固定频率正弦稳态（相量域），通过导纳矩阵 Schur 补消去零电流注入的内部节点 [pdf:p1 Sec. I] [pdf:p2–p3 Sec. III-A]。现有时域精确约简限于同质网络（各支路 $R/L$ 比值相同即 $R=\alpha L$，或纯阻/纯感/纯容网络） [pdf:p1–p2 Sec. I] [pdf:p3 Sec. III-B]；面向非同质 $RL$ 网络的频域近似法（基线 [7]）仅在正弦稳态下精确，难以处理任意激励与非零初值 [pdf:p2 Sec. I] [pdf:p5 Sec. V]。本文针对一般非同质 $RL$ 网络，提出时域可证明精确的投影式 Kron 约简，将含零注入内部节点的 DAE 等价化简为仅以边界电压为输入的 ODE [pdf:p1 Abstract] [pdf:p2 Sec. II-C]。

### 方法机制
1. **零空间嵌入**：在连通图 $\mathcal{G}=(\mathcal{N},\mathcal{E})$ 中，零注入约束 $B_0 f=0$ 将支路电流 $f\in\mathbb{R}^E$ 限制于 $\mathrm{null}(B_0)$（维数 $E-N_0$，证见 Appendix B） [pdf:p2 Sec. II-C] [pdf:p3 Sec. IV-A] [pdf:p6 Appendix B]。取列满秩矩阵 $P\in\mathbb{R}^{E\times(E-N_0)}$ 满足 $\mathrm{range}(P)=\mathrm{null}(B_0)$（即 $B_0 P=0$），引入低维伪电流 $\widehat{f}\in\mathbb{R}^{E-N_0}$ 使 $f=P\widehat{f}$ [pdf:p3 Sec. IV-A]。
2. **投影消元与等价性**：将 $f=P\widehat{f}$ 代入支路动态并左乘 $P^\top$，借 $P^\top B_0^\top=0$ 自动消去未知内部电压 $v_0$，得约简 ODE 与输出方程（Theorem 1） [pdf:p3–p4 Sec. IV-A]。由 $L\succ 0$ 及 $P$ 列线性无关知 $\widehat{L}=P^\top LP\succ 0$ 可逆，任意兼容初值 $f(0)=P\widehat{f}_0$ 下与原 DAE 逐点等价 [pdf:p3–p4 Theorem 1]。
3. **特例恢复**：借助非唯一 $P$ 的代数恒等式（Lemma 2）及与 Schur 补的等价定理（Proposition 1），证明取权重 $W=R+j\omega L$ 时恢复相量域 Kron 约简，取 $W=L$ 且 $R=\alpha L$ 时恢复同质网络时域约简 [pdf:p4 Sec. IV-B] [pdf:p6 Appendix C]。
4. **$P$ 的三种构造与电路解释**：1）每个内部节点剔除一条关联支路电流，用 KCL 的 $\{0,\pm 1\}$ 向量重构；2）直接取 $\mathrm{null}(B_0)$ 的任意基为列；3）先取张成 $\mathrm{null}(B_0)$ 的 $P'$，构造 $\widehat{L}'=P'^\top LP'$、$\widehat{R}'=P'^\top RP'$，经广义特征值分解 $\widehat{L}'V=\widehat{R}'VD$ 后令 $P=P'V$，使 $(\widehat{L},\widehat{R})$ 同时对角化且对角元非负，将约简模型解释为 $E-N_0$ 条解耦的独立 $RL$ 支路，各受 $v_1$ 的线性组合激励 [pdf:p1 Fig. 1] [pdf:p4–p5 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：MATLAB-Simulink 中 4 节点（3 边界节点、1 零注入内部节点）星形（Y）非同质 $RL$ 网络，覆盖 1.5 Hz 正弦与常值阶跃电压激励，均含非零初始电流 [pdf:p5 Sec. V]。
- **显式前置条件**：图 $\mathcal{G}$ 连通；线性定常一阶 $RL$ 支路，满足 $r_e\ge 0$ 与严格正电感 $\ell_e>0$（Assumption 1）；内部节点集 $\mathcal{N}_0\subset\mathcal{N}$ 为严格子集（$N_0\ge 1$）且 $i_0=0$；电压激励（输入 $v_1$）、电流输出（输出 $i_1$）；初值满足 $f(0)=P\widehat{f}_0\in\mathrm{null}(B_0)$ [pdf:p2 Sec. II-B] [pdf:p2 Sec. II-C] [pdf:p3–p4 Theorem 1]。
- **本文未涵盖或未报告**：非零已知内部注入、含电容/并联支路/变压器的 $RLC$ 网络及电流激励—电压输出对偶情形仅提作推广方向而未推导 [pdf:p1–p2 Sec. I] [pdf:p2 Sec. II-B] [pdf:p3 Remark 1]；未提供大规模网络算例、求解器类型/步长/耗时对比，阶跃测试未报告基线 $(\mathcal{B})$ 的 $\omega_0$ 取值 [pdf:p5–p6 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与关键变量
- **原 DAE 模型**：关联阵 $B\in\{0,\pm 1\}^{N\times E}$ 分块为 $B^\top=[B_1^\top\ B_0^\top]$，$R=\mathrm{diag}(\{r_e\})$，$L=\mathrm{diag}(\{\ell_e\})$ [pdf:p2 Sec. II-B] [pdf:p2 Eqs. (1), (3a)–(4)]：
  `l_e f_e' + r_e f_e = v_m - v_n`；`L f' = -R f + B^T v`, `0 = B_0 f`, `i_1 = B_1 f`
- **广义时域约简 ODE（Theorem 1）**：令 $f=P\widehat{f}$，定义 $\widehat{L}=P^\top LP$、$\widehat{R}=P^\top RP$、$\widehat{B}=B_1 P$ [pdf:p3–p4 Eqs. (13)–(14), (17)]：
  `L_hat f_hat' = -R_hat f_hat + B_hat^T v_1`, `i_1 = B_1 P f_hat`
- **投影与 Schur 补等价恒等式（Lemma 2 & Proposition 1）**：对非零复权阵 $W=\mathrm{diag}(\{w_e\})$ 及 $\widetilde{W}=BW^{-1}B^\top$ [pdf:p4 Eqs. (20)–(21)]：
  `P(P^T W P)^(-1) P^T = W^(-1) - W^(-1) B_0^T (B_0 W^(-1) B_0^T)^(-1) B_0 W^(-1)`
  `B_1 P(P^T W P)^(-1) P^T B_1^T = W_tilde \ W_tilde_00`
- **对角化解耦方程**：按方式 3) 令 $P=P'V$ 后，$\beta_{kn}=(P^\top B_1^\top)_{kn}$ [pdf:p5 Sec. IV-C]：
  `L_hat_kk f_hat_k' + R_hat_kk f_hat_k = sum_{n=1}^{N-N_0} beta_kn v_n`

### 实验配置与核心量化表
在 MATLAB-Simulink 中对比完整 DAE 真值、本文方法（MATLAB `null(B0)` 求 $P$，由 Eq. (13) 反算初值）与基线 $(\mathcal{B})$ [7]（在 $\omega_0$ 处求导纳 Schur 补拆回 $\Delta$ 型 $RL$ 网，用 `lsqminnorm(Br, f0)` 求最小范数初值 $\tilde{f}_0^\Delta$ 后叠加环流分量 $\gamma\mathbf{1}$） [pdf:p5 Sec. V-A] [pdf:p5 Sec. V-B]。

| 维度 / 工况 | 精确配置或参数值 | 本文方法表现 | 基线 $(\mathcal{B})$ [7] 表现 | 证据定位 |
|---|---|---|---|---|
| 网络与参数 | Y 型网 $N=4, N_0=1, E=3$；参数采自 $[0.5,1]$：$R=\mathrm{diag}([0.98, 0.99, 0.58])\ \Omega$，$L=\mathrm{diag}([0.55, 0.64, 0.77])\ \mathrm{H}$ | 状态维数降为 $E-N_0=2$ | 化为 3 支路 $\Delta$ 型 $RL$ 网（存在环流初值歧义） | [pdf:p5 Sec. V-A] |
| 初始支路电流 | $f_0^{\text{Y}}=-[5, 5, -10]^\top\ \mathrm{A}$ | 由 $f=P\widehat{f}$ 唯一确定初值；$i_1(0)$ 与真值一致 | $\tilde{f}_0^\Delta+\gamma\mathbf{1}$，5 组 $\gamma\sim\mathcal{U}[-5,5]\ \mathrm{A}$；$i_1(0)$ 按设计一致 | [pdf:p5 Sec. V-A] [pdf:p5 Sec. V-B] |
| 正弦电压激励 | $1.5\ \mathrm{Hz}$，幅值 $120\ \mathrm{V}$，相位 $(0, 30^\circ, -30^\circ)$；时长 $0$–$7\ \mathrm{s}$ | $i_1(t)$ 全程与 DAE 真值逐点重合 | $\omega_0=2\pi\times 1.5\ \mathrm{rad/s}$；5 组初值暂态偏离真值，稳态收敛至真值 | [pdf:p5 Sec. V-B] [pdf:p5 Fig. 2(a)] |
| 阶跃电压激励 | 边界阶跃稳态值 $[120, 100, 110]^\top\ \mathrm{V}$；时长 $0$–$7\ \mathrm{s}$ | $i_1(t)$ 全程与 DAE 真值逐点重合 | 5 组初值稳态彼此重合但均偏离真值（未报告 $\omega_0$） | [pdf:p5–p6 Sec. V-B] [pdf:p5 Fig. 2(b)] |
| 定量误差指标 | 原文未报告 RMSE 或最大误差数值 | 仅定性表述“逐点重合” | 波形与放大图显示暂态差异及阶跃稳态偏差 | [pdf:p5–p6 Sec. V-B] [pdf:p5 Fig. 2] |

> **原稿排版细节注记**：Eq. (16) 右端分块印为 $[B_0^\top\ B_1^\top][v_0^\top\ v_1^\top]^\top$，与 Sec. II-C 顺序互换但不影响结果 [pdf:p4 Eq. (16)]；Sec. IV-B 1) 行内式印为 $(\widehat{R}+j\omega\widehat{L})\widehat{f}=\widehat{B}\bar{v}_1$（漏转置，Eq. (18) 正确） [pdf:p4 Sec. IV-B]；Sec. IV-C 3) i) 印为 `span null(B_0^T)`，按上下文应为 `null(B_0)` [pdf:p5 Sec. IV-C]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产编号 | 展示内容摘要 | 建议直看源页场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I, Fig. 1 | 题录、引言及 Fig. 1 三层示意：相量域经典 Kron（1939）、同质时域约简（$R=\alpha L$）与本文非同质时域约简（解耦为 $\widehat{f}_1,\widehat{f}_2$） | 核对三种约简的拓扑与物理形态差异、确认卷期与资助信息 |
| [pdf:p2] | Sec. I–III-A, Eqs. (1)–(6) | 相量与旋转向量定义、$RL$ 网络图模型与 Assumption 1（$\ell_e>0$）、零注入 DAE 问题表述与稳态导纳推导 | 核对符号体系、电压激励边界前提及原 DAE 方程 |
| [pdf:p3] | Sec. III-A–IV-A, Lemma 1, Remark 1, Theorem 1, Eqs. (7)–(14) | 稳态 Schur 补与 $Y_{00}$ 可逆性引理、同质网络 ODE 约简、零空间嵌入与核心定理 Theorem 1 | 核对 Theorem 1 精确陈述、同质网络拉普拉斯定义及 $RLC$/变压器边界说明 |
| [pdf:p4] | Theorem 1 证明, Remark 2, Sec. IV-B–C, Lemma 2, Prop. 1, Eqs. (15)–(21) | Theorem 1 证明、稳态与同质特例恢复、QR 分解投影恒等式（Lemma 2）及与 Schur 补等价定理（Prop. 1） | 复核矩阵投影证明、检查 Eq. (16) 与 Sec. IV-B 1) 排版细节 |
| [pdf:p5] | Sec. IV-C (续), Sec. V (A–B), Fig. 2(a)–(b) | $P$ 的三种构造方法（含广义特征值对角化）、Y-$\Delta$ 算例参数与基线 $(\mathcal{B})$ 设置、Fig. 2 节点 1 电流 $i_1(t)$ 正弦与阶跃波形对比（含局部放大） | 目视核对 Fig. 2 波形重合度与放大趋势、复核参数数值与对角化步骤 |
| [pdf:p6] | Sec. V-B (续), Sec. VI, Appendix A–C, Eqs. (22a)–(24), Refs [1]–[13] | 阶跃工况结论、全文总结、Lemma 1 反证（App. A）、零空间维数证明（App. B）、Prop. 1 证明（App. C）及 13 篇文献 | 核查三个附录的数学证明步骤及关键前置参考文献 |
