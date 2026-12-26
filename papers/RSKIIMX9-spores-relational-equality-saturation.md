# SPORES: Sum-Product Optimization via Relational Equality Saturation for Large Scale Linear Algebra

**作者**：Yisu Remy Wang, Shana Hutchison, Jonathan Leang, Bill Howe, Dan Suciu
**出处**：arXiv 预印本（arXiv:2002.07951v2 [cs.DB]，2020-12-22 提交；页眉标示 A PREPRINT - DECEMBER 24, 2020）
**年份**：2020
**DOI**：10.14778/3407790.3407799
**Zotero key**：RSKIIMX9
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：21 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：大规模 ML 线性代数（LA）重写受稀疏度、公共子表达式（CSE）与算子融合耦合制约 [pdf:p1 Abstract]。SystemML、OptiML、Cumulon 依赖启发式规则，微小变形即失效（如 SystemML 用 `wsloss` 优化 `sum((X-UV^T)^2)`，改 `-` 为 `+` 即失效）[pdf:p1–p2 Sec. 1]，且受规则冲突、阶段排序、属性依赖与细粒度规则组合困扰 [pdf:p7 Sec. 3]。

**方法机制**：SPORES 将矩阵/向量/张量视作实数半环 $(\mathbb{R},0,1,+,*)$ 上的 $K$-关系（元素 $A_{ij}$ 为元组 $(i,j)$ 实数重数），经关系代数（RA）等价探索后回译 LA [pdf:p2–p3 Sec. 1–2.1] [pdf:p11 Fig. 13]：
- **LA–RA 转换（$R_{LR}$）**：以 `bind`/`unbind` 将 7 种 LA 算子转为自然连接 `*`、并 `+`、聚合 `Σ` 构成的关系计划（RPlan），并消去相邻 `unbind`/`bind` [pdf:p3–p4 Table 1, Fig. 2]。
- **关系等式饱和**：用 7 条规则 $R_{EQ}$ [pdf:p4 Fig. 3] 在 `egg` 的 E-Graph（AND-OR DAG）中迭代匹配、插入并传播同余闭包，紧凑共享 CSE 并化解规则排序与冲突 [pdf:p7–p9 Fig. 7–9] [pdf:p11 Sec. 3.4]。为防结合交换律（AC）引起图爆炸，改用每轮按规则采样有限匹配（sampling）替代深度优先全量应用（DFS）[pdf:p9 Sec. 3.1]。借类不变量（`egg` Metadata）维护三项信息：schema（自由属性集，匹配 $R_{EQ}$ 规则 3 并剪除 $>2$ 属性类）、标量常量（融合常量折叠）与稀疏度上界（同类取更紧值）[pdf:p10 Sec. 3.2]。自定义与融合算子（`mmchain`、`sprop`）可作黑盒或加入 $R_{EQ}$ 与重写同步探索 [pdf:p10–p11 Sec. 3.3]。
- **代价提取与完备性**：以算子输出 `nnz` 估计为代价，用 Gurobi ILP 全局最小化总代价（共享 CSE 仅计费一次），并评测自底向上贪心提取器以降低编译耗时 [pdf:p9–p10 Fig. 10–12] [pdf:p14 Sec. 4.3]。作者证明任意 RA 表达式可由 $R_{EQ}$ 化为规范型，且在任意维度输入下同构唯一，故 $R_{EQ}$ 对 LA 语义等价完备 [pdf:p5–p6 Thm. 2.3] [pdf:p19–p21 App. A]。

**精确边界条件**：
- **已验证范围**：嵌入 Apache SystemML 1.2.0 代数重写阶段，仅对内层循环关键 LA 表达式调用 [pdf:p11–p12 Sec. 3.5–4]；单机本地 Spark 验证了 SystemML 31 个 sum-product 重写方法推导及 5 项合成基准（ALS、GLM、SVM、MLR、PNMF）运行/编译开销 [pdf:p12–p15 Sec. 4.1–4.3]。
- **显式前置条件**：① 完备性要求在**任意维度**下等价，固定小维度（如 $1\times 1$ 矩阵、$N\le 2$ 向量）存在规范型不同构反例 [pdf:p6 Sec. 2.3]；② 仅支持实数差 $A-B=A+(-1)*B$，不支持自然数包差 [pdf:p3 Sec. 2.1]；③ 回译 LA 仅保留自由属性 $\le 2$ 的 E-Class [pdf:p10 Sec. 3.2]；④ 按精确代数实数定义等价，未约束浮点舍入一致性 [pdf:p7 Fn. 4]；⑤ 代价最优性需饱和收敛加 ILP（ALS、MLR、PNMF 收敛；GLM、SVM 达迭代上限未收敛）[pdf:p15 Sec. 4.3]。
- **本文未涵盖或未报告**：未支持通用选择/投影重写与编译期融合代码生成 [pdf:p4 Sec. 2.1] [pdf:p15 Sec. 5.1]；未涉包语义查询包含、非 LA 算子与多机集群实测 [pdf:p2 Sec. 1] [pdf:p11–p12 Sec. 3.5–4]；原文未报告采样上限 `limit`、迭代上限、合成数据具体稀疏度、多轮方差及柱状图精确秒数 [pdf:p9 Sec. 3.1] [pdf:p12–p15 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **$R_{LR}$ 规则** [pdf:p3 Fig. 2] [pdf:p4 Table 1]：`A*B -> [-i,-j]([i,j]A * [i,j]B)`；`A+B -> [-i,-j]([i,j]A + [i,j]B)`；`sum_row A -> [-i,_] Σ_j [i,j]A`（`sum_col`/`sum` 同理）；`AB -> [-i,-k] Σ_j([i,j]A * [j,k]B)`；`A^T -> [-j,-i][i,j]A`；`A-B -> A + (-1)*B`（实现中点乘与加法用 outer join [pdf:p3 Fn. 3]）。
- **$R_{EQ}$ 规则与完备性** [pdf:p4 Fig. 3] [pdf:p5–p6 Def. 2.1, Thm. 2.3]：(1) `A*(B+C) = A*B + A*C`；(2) `Σ_i(A+B) = Σ_i A + Σ_i B`；(3) 若 `i∉A`，`A*Σ_i B = Σ_i(A*B)`（否则重命名 `i`）；(4) `Σ_i Σ_j A = Σ_{i,j} A`；(5) 若 `i∉Attr(A)`，`Σ_i A = A * dim(i)`；(6)–(7) `+` 与 `*` 的结合交换律。规范型为 $\sum_r c_r \sum_{A_r} \prod_j x_{rj}^{k_{rj}}$（无重复因子与同构项）；完备性定理：$\forall e_1,e_2\in\mathrm{LA},\,(\forall d.\,e_1(d)=e_2(d))\iff R_{LR}(e_1)R_{EQ}^*R_{LR}(e_2)$。
- **ILP 提取与稀疏度估计** [pdf:p10 Fig. 11–12, Fn. 6]：布尔变量 $B_{op}$（算子）、$B_c$（E-Class，根 $B_r$），满足 $B_r$、$B_{op}\to\bigwedge_{c\in op.\mathrm{children}}B_c$、$B_c\to\bigvee_{op\in c.\mathrm{nodes}}B_{op}$，目标 $\min \sum_{op} B_{op} C_{op}$。按 SystemML 口径 `sparsity = nnz/size`（零矩阵 0.0）：`S[X*Y]=min(S[X],S[Y])`，`S[X+Y]=min(1, S[X]+S[Y])`，`S[Σ_i X]=min(1, |i|*S[X])`；$C_{op}$ 取输出 `nnz` 估计。

**实验配置** [pdf:p9 Sec. 3.1] [pdf:p12–p13 Sec. 4]：单机 Intel E74890 v2 @ 2.80 GHz（超线程）、1008 GB RAM、8 TB 磁盘、Ubuntu 16.04.6；OpenJDK 1.8.0、Hadoop 2.7.3、Spark 2.4.4（本地 6 executors×8 cores，50 GB driver / 100 GB executor RAM）、SystemML 1.2.0、`egg` [30]、Gurobi [10]。对比 `base`（SystemML L1，L0 几乎全超时）、`opt2`（默认 L2 + 原生 sum-product 与算子融合）与 SPORES（采样 `S`/DFS `D` × `ILP`/`greedy`）；5 项基准均由 SystemML 生成器合成。

**核心量化表**（仅列原文明确数值；Fig. 15–17 柱顶无数字，趋势回查原图）：

| 任务 / 维度 | 输入规模（Fig. 15） | 核心重写与收敛 | 量化结果 | 来源 |
| :--- | :--- | :--- | :--- | :--- |
| 规则覆盖 | 31 个重写方法 | $R_{LR}+R_{EQ}$ 饱和覆盖全部规则右端 | 推导全 31 方法（正文/图注 84 条，表求和 87） | [pdf:p12–p13 Fig. 14] |
| ALS | 2Kx1K / 20Kx1K / 0.2Mx1K | `(UV^T-X)V -> UV^TV - XV`（稀疏 $X$ + `mmchain`）；收敛 | 较 `opt2` 最高加速 **5X** | [pdf:p13–p15 Fig. 15] |
| PNMF | 10Kx1K / 0.1Mx1K / 1Mx1K | `sum(WH) -> sum_col(W)*sum_row(H)`（破 CSE 互锁）；收敛 | 较 `opt2` 最高加速 **3X** | [pdf:p13–p15 Fig. 15] |
| MLR | 0.2Mx200 / 2Mx200 / 20Mx200 | 提取公因式得 `P*(1-P)*X`（触发 `sprop`）；收敛 | 归入总体 **1.2X–5X**（未单列精确值） | [pdf:p13–p15 Fig. 15] |
| GLM / SVM | 0.1Mx1K / 1Mx1K / 10Mx1K | 深层 `*`/`+` 达迭代上限未收敛；复现融合优化 | 与 `opt2` 持平（未单列精确值） | [pdf:p13–p15 Fig. 15] |
| 策略消融 | 5 基准；DAG $\le 15$ 算子 | `D` 在 GLM/SVM 超时；`S` 消超时；`S+greedy` 同优 | 超时阈值 **2.5 s**；`S+greedy` 大幅降编译时且**零性能损失** | [pdf:p13–p15 Fig. 16–17] |

**原稿口径微差与笔误**：① Fig. 14 图注与 Sec. 4.1 称 31 方法 84 模式，表内 `#` 列实求和 87 [pdf:p12–p13 Fig. 14]；② Fig. 17 横轴 5 基准均标 `1Mx10`/`10Mx10`/`10Mx100`（与 Fig. 15 维度不同），且黑色 `SystemML` 柱高对应 Fig. 15 的 `base` 柱 [pdf:p13–p14 Fig. 15, 17]；③ Fig. 8 第 5–6 行变量名写 `ec`/`c` [pdf:p8 Fig. 8]；p009 称采样插在 “Figure 9” 第 3–4 行间（`saturate` 实为 Fig. 8）[pdf:p9 Sec. 3.1]；p020 Thm. A.3 末段印为 $e'_1=\sum_{\boldsymbol{i}}e_2$ 与 $e'_2=\sum_{\boldsymbol{i}}e_2$ [pdf:p20 App. A]；脚注由 4 跳至 6 [pdf:p7 Fn. 4] [pdf:p10 Fn. 6]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位与核心资产 | 内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| 1 | [pdf:p1 Sec. 1, Fn. 1] | UW 五作者、arXiv:2002.07951v2 预印本、`sum((X-UV^T)^2)` 与 `wsloss` | 核对版本与动机算例 |
| 2 | [pdf:p2 Sec. 1–2.1, Fn. 2] | $K$-关系与包语义 UCQ 背景、三项贡献、LA 展开受阻点 | 核查理论直觉与受阻处 |
| 3 | [pdf:p3 Fig. 1–2, Fn. 3] | $2\times 2$ LA–RA 映射（Fig. 1）、6 条 $R_{LR}$（Fig. 2）、outer join | 核对映射与规则 3 |
| 4 | [pdf:p4 Table 1, Fig. 3–4] | 算子签名表（Table 1）、7 条 $R_{EQ}$（Fig. 3）、Venn 图（Fig. 4） | 核对签名与 $R_{EQ}$ |
| 5 | [pdf:p5 Fig. 5–6, Def. 2.1] | 交换图（Fig. 5）、RA/规范型 DAG（Fig. 6）、规范型定义 | 查 Fig. 6 共享边记法 |
| 6 | [pdf:p6 Lem. 2.1–2.2, Thm. 2.3] | 规范型公式、唯一引理、$1\times 1$/$N\le 2$ 反例、完备性定理 | 核验前提与小维反例 |
| 7 | [pdf:p7 Fig. 7, Sec. 3.1, Fn. 4] | `(X*Y)*Y` E-Graph（Fig. 7）、启发式 4 弊端、浮点舍入注记 | 查 E-Class 与脚注 4 |
| 8 | [pdf:p8 Fig. 8–9, Sec. 3.1] | `saturate`（Fig. 8）与 `add`（Fig. 9）伪代码、同余闭包 | 核伪代码与 `ec`/`c` 笔误 |
| 9 | [pdf:p9 Fig. 10, Sec. 3.1] | CSE 贪心次优图（Fig. 10：9 vs 6）、AC 采样、ILP 叙述 | 查 CSE 反例与误引 |
| 10 | [pdf:p10 Fig. 11–12, Fn. 6] | ILP 公式（Fig. 11）、稀疏度传播（Fig. 12）、三类不变量 | 核 ILP 与稀疏度口径 |
| 11 | [pdf:p11 Fig. 13, Sec. 3.3–3.5] | SPORES 嵌入 SystemML 架构（Fig. 13）、融合与内层调用 | 看端到端编译流水线 |
| 12 | [pdf:p12 Fig. 14, Sec. 4–4.1] | 31 方法清单（Fig. 14）、实验软硬件与 Spark 配置、RQ1–3 | 核 31 方法（87 vs 84） |
| 13 | [pdf:p13 Fig. 15–16, Sec. 4.2] | 5 基准运行柱图（Fig. 15）、编译分解与 2.5 s 超时（Fig. 16） | 直读趋势与编译占比 |
| 14 | [pdf:p14 Fig. 17, Sec. 4.2–4.3] | 策略消融柱图（Fig. 17）、5 基准重写机理剖析 | 核 Fig. 17 标签与重写 |
| 15 | [pdf:p15 Sec. 4.3, Sec. 5.1] | 收敛分析（$\le 15$ 算子、GLM/SVM 未收敛）、与 SPOOF 对比 | 核收敛边界与对比 |
| 16 | [pdf:p16 Sec. 5.2–7, Ref. 1–8] | 等式饱和/程序合成对比、结论、致谢与前 8 篇文献 | 核 ILP 性价比评价 |
| 17 | [pdf:p17 Ref. 9–28] | 参考文献 9–28（$K$-relations、FAQ、AJAR、Denali 等） | 追溯背景文献出处 |
| 18 | [pdf:p18 Ref. 29–30] | 参考文献 29–30（MILP 连接排序与 `egg` 库） | 查证 `egg` 与 MILP |
| 19 | [pdf:p19 App. A, Def. A.1–4] | 张量、式 1–4、项同态满射性与项同构形式定义 | 复核附录同态性质 |
| 20 | [pdf:p20 App. A, Thm. A.3] | 同态环导同构、规范型同构、Thm. A.3 归约步骤 | 核归约与末段笔误 |
| 21 | [pdf:p21 App. A, Thm. A.3] | 同态极小项 $t_1$ 构造见证张量与多项式 $p_1$ 证逆否命题 | 复核见证张量构造 |
