# Rake–Compress Riccati Recursions for Parallel Scenario-Tree Model Predictive Control

**作者**：João Sousa-Pinto
**出处**：arXiv 预印本（arXiv:2608.01332v1 [math.OC]，IEEE Transactions and Journals 模板）
**年份**：2026
**DOI**：—
**Zotero key**：ZJQX2CU8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
场景树 MPC 用有根树表征未来信息历史并求解非预期（nonanticipative）策略，其非线性规划每步牛顿或内点迭代的核心线性代数子问题为分支 LQR [pdf:p1]。标准树形 Riccati 递推虽具 $O(N)$ 工作量，但前后向依赖深度与树高成正比；同层并行无法缩短长主干，且不规则树难以套用链式并行扫描或固定分支时刻划分 [pdf:p1] [pdf:p2–p3]。

### 方法机制
1. **边控制正规型与线性提升**：在边控制正规型下建立分支对偶正则化 LQR 鞍点问题 $\max_y \min_{x,u} L(x,u,y)$，允许 $\Delta_i \succeq 0$（含 $\Delta_i = 0$ 精确动力学）[pdf:p3]。针对传统场景 MPC 每非终端节点共享单一控制 $v_i$ 的约定，将非终端节点拆为 $i^-, i^+$（增广状态维 $n+m$），将 $v_i$ 局部化到单条决策边 $i^-\to i^+$；提升后节点数 $\le 2|V|-1$、不增最大分支因子，且 KKT 解一一对应 [pdf:p3–p4]。
2. **局部控制凝聚与 Rake–Compress 代数**：先对每条原边独立消去 $u_e$，初始化节点 $U_i=Q_i$ 与边三元组 $\alpha_e=(\bar{A}_e,\bar{C}_e,\bar{P}_e)$，其扩展实值条件二次函数 $\Phi_e(x_i,x_j)$ 无需 $C_e$ 可逆 [pdf:p5–p6]。前向收缩交替执行 **Rake**（删非根叶 $j$ 及父边，将 $\tau(\alpha_e,U_j)$ 经保序二叉归约加至父节点并存 $s_j^{\text{rake}}=U_j$）与 **Compress**（删非根一元节点 $j$，按结合律复合入出边与 $U_j$ 为 $\alpha_{e_{\ell r}}=\alpha_{e_r}\circ_{U_j}\alpha_{e_\ell}$ 并存 $s_j^{\text{comp}}=(A_{e_r},C_{e_r},\tilde{P}_{e_r})$）[pdf:p5–p6] [pdf:p8]。反向按逆依赖序展开（同轮先解压缩后解刈叶）恢复齐次子树 Hessian $P_i\succeq 0$，再局部并行构造可复用因子 $(P_i,W_i,F_i)$ 与 $(K_e,A_e^{\text{cl}},T_e,G_e)$ [pdf:p7–p8]。
3. **三趟同计划求解（Algorithm 1）**：拓扑计划一次构建、多次复用；KKT 矩阵不变时一次分解服务多右端项 $(q,r,c)$ [pdf:p5] [pdf:p10]。求解阶段依次同计划执行仿射递推收缩与展开得 $p_i$、局部求根状态 $x_\rho$、状态映射 $\psi_e(x)=T_e x+b_e$ 收缩与展开得 $x_i$，再独立恢复 $u_e, y_i$ [pdf:p8–p10]。
4. **确定性静态调度与对数跨度**：每结构轮先刈全部非根叶，再贪心选极大不相邻一元节点集并行压缩，每轮至少删 $\lceil N/3\rceil$ 节点（界紧，至多 $\lceil\log_{3/2}|V|\rceil$ 轮）[pdf:p10–p11]。按就绪权重 $w_j=2^{\ell_j}$ 用 Shannon–Fano–Elias 码构保序二叉归约树，在无轮次栅栏的最早启动分层 DAG（CREW）上执行，前反向原语深度均严格 $O(\log N)$ [pdf:p11–p13]。

### 精确边界条件
- **已验证范围**：(a) 26 个 FP64 算例（含 $\Delta=0, \Delta\succeq 0$ 及随机重排树，$n\in[1,4], m\in[1,3]$）与独立 NumPy 稠密 KKT 对比 [pdf:p13–p14]；(b) 4 类拓扑（$N\in\{16..4096\}$）原语层数 [pdf:p14]；(c) 合成 LQR（$n=8, m=2, N\in\{128..8192\}$）CPU 与 GPU 基准 [pdf:p14–p15]；(d) 自动驾驶不规则树（$N=102$ 及加密 $N\in\{129..8185\}$，$n=4, m=2$）嵌入 `primal-dual-lipa` 端到端求解 [pdf:p14–p15]。
- **显式前置条件**：Definition 1 要求 $R_e\succ 0, \Delta_i\succeq 0, Q_i-\sum_{e\in\text{out}(i)}M_e R_e^{-1}M_e^\top\succeq 0$ [pdf:p3–p4]；“exact”指精确算术等价，非浮点无误差 [pdf:p1]；$O(N)$ 工作量与存储及 $O(\log N)$ 跨度以计划已建且 $(n,m)$ 固定为前提，当前规划器最坏预处理 $O(N\log N)$ [pdf:p13]；Table II–IV 为编译后同步中位数，不含规划、传输与 JIT 编译 [pdf:p14–p15]。
- **本文未涵盖或未报告**：未报含规划与 JIT 编译的 one-shot 延迟 [pdf:p15]；Table II 省略 Comb 的 CPU seq.（不规则计划 XLA 编译过慢），未单列 CPU par. 绝对耗时 [pdf:p14–p15]；未报 FP32 耗时基准 [pdf:p14]；当前 JAX 实现用统一数组形状，未与 C、C++ 或 CUDA 树形求解器做实测对比 [pdf:p13–p15]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **局部凝聚与条件二次函数（Eq. (13)–(14)）**：$\bar{A}_e=A_e-B_e R_e^{-1}M_e^\top$，$\bar{C}_e=\Delta_j+B_e R_e^{-1}B_e^\top$，$\bar{P}_e=-M_e R_e^{-1}M_e^\top$；$\Phi_e(x_i,x_j)=\frac{1}{2}x_i^\top P_e x_i+\sup_\lambda\{\lambda^\top(A_e x_i-x_j)-\frac{1}{2}\lambda^\top C_e\lambda\}$（原稿以花体区分边三元组）[pdf:p5–p6]。
- **Rake 与 Compress（Eq. (15)–(17c), (28)）**：$\tau(\alpha_e,U_j)=P_e+A_e^\top U_j(I+C_e U_j)^{-1}A_e$；令 $\tilde{P}_r=P_r+U_j$、$S=I+C_\ell\tilde{P}_r$，则 $A_{\ell r}=A_r S^{-1}A_\ell$、$C_{\ell r}=C_r+A_r S^{-1}C_\ell A_r^\top$、$P_{\ell r}=P_\ell+A_\ell^\top\tilde{P}_r S^{-1}A_\ell$；展开 $P_j=\tau((A_r,C_r,\tilde{P}_r),P_k)$ [pdf:p6–p7]。
- **局部因子与解恢复（Eq. (34)–(38), (46)）**：$F_i=I+\Delta_i P_i$，$W_i=P_i F_i^{-1}$，$G_e=R_e+B_e^\top W_j B_e$，$K_e=-G_e^{-1}(B_e^\top W_j A_e+M_e^\top)$，$T_e=F_j^{-1}(A_e+B_e K_e)$；仿射递推 $p_i=q_i+\sum_{e\in\text{out}(i)}(Z_e p_j+z_e)$，恢复 $x_j=T_e x_i+b_e, u_e=K_e x_i+k_e, y_i=P_i x_i+p_i$ [pdf:p8–p9]。
- **深度界与复杂度（Eq. (51), (55)–(56)）**：$D_N=\lfloor\log_2(2N-1)+\lceil\log_{3/2}N\rceil\log_2 36\rfloor=O(\log N)$；工作量 $O(N\chi(n,m))$、存储 $O(N(n^2+nm+m^2))$、跨度 $O(\delta(n,m)\log N)$ [pdf:p12–p13]。

### 实验配置
- **软硬件**：MIT 开源三包 `jax-bidirectional-tree-rake-compress`、`regularized_lqr_jax`、`primal-dual-lipa`；精度校验用 JAX 0.10.1 CPU（FP64）[pdf:p1] [pdf:p13]；基准用 Kaggle 2.00 GHz Xeon CPU（2 核 4 线程）与 16 GiB Tesla P100 PCIe GPU [pdf:p14]。
- **算例参数**：合成基准 $n=8, m=2, Q_i=2I, R_e=I, \Delta_i=0.02I$，FP64 5 次同步中位数 [pdf:p14–p15]；驾驶案例 4 s 时域，$x=(s,\ell,v,\psi)$（$n=4$），控制为加速度与横摆角速度（$m=2$），约束 $\ell\in[-1.2,4.6]$ m、$v\in[2,13]$ m·s⁻¹、加速度 $[-3,2.2]$ m·s⁻²、横摆角速度 $[-0.65,0.65]$ rad·s⁻¹，基础树步长 0.25 s（$N=102, L=13, h=16$，最大出度 3），双精度加 1 步迭代精化 [pdf:p14]。

### 核心量化表
- **精度与基础例**[pdf:p13–p14]：26 例 FP64 稠密 KKT 对比最大绝对 KKT 残差 $3.89\times 10^{-15}$、解差 $1.25\times 10^{-14}$；驾驶基础例（$N=102, D=19$）53 次内点迭代收敛，$\epsilon_\infty=9.44\times 10^{-8}$（终障碍参数 $7.50\times 10^{-11}$），计划含 101 次 rake+compress。

**表 A：原语层数 $D$（Table I）与合成 LQR FP64 耗时 ms（Table II）**[pdf:p14–p15]

| Topology | $D$（16·256·4096） | $N=128$ Fact.（CPU·GPU） | $N=8192$ Fact.（CPU·GPU，加速比） | $N=8192$ Solve（CPU·GPU，加速比） |
|---|---|---|---|---|
| Chain | 5·9·13 | 4.500·4.005 | 280.218·25.288（11.08×; par 16.80×） | 87.143·4.572（19.06×） |
| Balanced | 10·22·34 | 2.968·1.727 | 167.452·13.660（12.26×; par 14.47×） | 48.052·2.384（20.16×） |
| Comb | 11·23·35 | —·2.509 | —·17.520（原文未报告） | —·3.848（原文未报告） |
| Star | 6·10·14 | 2.994·0.909 | 177.473·11.724（15.14×; par 13.95×） | 48.072·1.976（24.33×） |

*注：Table I 另含 $N=64, 1024$；Table II 另含 $N\in\{512,2048,4096\}$；par 加速比为 GPU par. 相对 CPU par. [pdf:p14–p15]。*

**表 B：自动驾驶离散加密端到端与牛顿内核耗时 ms（Table III & IV）**[pdf:p15]

| $N$ | $h$ | Iter.·LS | 端到端（CPU·GPU，加速比） | Fact.（CPU·GPU，加速比） | Solve（CPU·GPU，加速比） |
|---:|---:|---|---|---|---|
| 129 | 21 | 56·93 | 410.77·264.56（1.55×） | 3.333·3.550（0.94×） | 1.015·1.506（0.67×） |
| 511 | 90 | 36·55 | 963.80·273.39（3.53×） | 9.772·4.648（2.10×） | 2.521·1.821（1.38×） |
| 2044 | 366 | 181·1101 | 16277.34·1914.49（8.50×） | 37.784·6.712（5.63×） | 8.504·2.338（3.64×） |
| 8185 | 1470 | 35·35 | 12242.73·830.77（14.74×） | 142.116·13.252（10.72×） | 29.632·3.792（7.81×） |

*注：CPU 与 GPU 路径一致，残差 $\le 1.94\times 10^{-8}$；$N=2044$ 更慢因外层迭代多（181 vs 35）[pdf:p15]。*

## 3. 视觉与证据地图（逐页回查索引）

索引全页 [pdf:p1–p16]：

| 页 | 资产与结构 | 展示内容摘要 | 直看场景 |
|---:|---|---|---|
| 1 | 首页、摘要、Sec. I | 题名、作者、arXiv:2608.01332v1（2 Aug 2026）、exact 口径 | 核对版本与精确性声明 |
| 2 | Sec. I–I.A | 贡献 2–5 与相关工作（树 Riccati、链扫描、PRAM 收缩） | 核对调度器边界差异 |
| 3 | Sec. II.A–B、Eq. (1)–(5) | 边控制正规型、Def. 1、Prop. 1 与 KKT Eq. (4) | 核对模型与适定性证明 |
| 4 | Sec. II.B、III、Eq. (6)–(10) | 节点控制模型、$i^-$ 与 $i^+$ 提升（Prop. 2）、Rake–Compress | 核对节点到边提升矩阵 |
| 5 | Fig. 1–2、Sec. IV.A、Eq. (11)–(13) | Rake 与 Compress 示意图、4 类树调度图、控制凝聚 | 直观理解原语与调度 |
| 6 | Sec. IV.A、Eq. (14)–(22) | $\Phi_e$、Rake 与 Compress 代数、Lemma 1、Prop. 3（含 $\tilde{P}_r$） | 核对消元与奇异 $C_e$ |
| 7 | Sec. IV.B、Eq. (23)–(30) | 结合律、Prop. 4 不变量、反向重建 Eq. (28) 与 Thm. 1 | 核对 $P_i$ 恢复证明 |
| 8 | Sec. IV.C–V.A、Eq. (31)–(38) | 分解数据流、局部因子 $(F_i,W_i,G_e,K_e,T_e)$、Lemma 2 | 核对磁带与因子定义 |
| 9 | Sec. V.A–B、Eq. (39)–(46) | 仿射收缩与展开（Prop. 5）、状态映射 Eq. (45)、Thm. 2 | 核对求解与状态广播 |
| 10 | Sec. V.C–VII.A、Alg. 1 | 求解数据流、Algorithm 1 框、Thm. 3 与 Lemma 3 | 核对 6 步流程与 $N$ 减三分界 |
| 11 | Sec. VII.A–B、Eq. (47)–(49) | 紧性构造、原语 DAG 分层、Shannon–Fano–Elias 归约 | 核对大出度保序归约 |
| 12 | Sec. VII.B、Eq. (50)–(54) | Lemma 4–5 与深度界 $D_N$（原图 Eq. (51) 含完整取整符） | 核对 $O(\log N)$ 深度界 |
| 13 | Sec. VII.B–IX.A、Eq. (55)–(56) | Thm. 4 与 Cor. 1、三 JAX 包架构与形状边界、26 例精度 | 核对复杂度与实现边界 |
| 14 | Sec. IX.B–XI.A、Table I、Fig. 4 | 层数 Table I、驾驶 Eq. (57)、信息树 Fig. 4、硬件配置 | 核对层数与信息树结构 |
| 15 | Fig. 3、Table II–IV、Sec. XI.B | 俯视轨迹 Fig. 3、合成耗时 Table II、加密 Table III–IV | 核对主性能表与轨迹 |
| 16 | Sec. XI.B–XII、致谢、文献 | 规模拐点、结论、Codex（GPT-5.6 Sol）致谢、30 篇文献 | 核对文献与致谢声明 |
