# Fast and Optimal Extraction for Sparse Equality Graphs

**作者**：Amir Kafshdar Goharshady, Chun Kit Lam, Lionel Parreaux
**出处**：Proc. ACM Program. Lang., Vol. 8, No. OOPSLA2, Article 361 (October 2024)
**年份**：2024
**DOI**：10.1145/3689801
**Zotero key**：NBCEH6H6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：27 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：等价饱和生成紧凑表示大量等价项的 e-graph，随后须对目标等价类集合 $\tau$ 与单调代价函数执行**最优提取** [pdf:p1–p2 Sec. 1] [pdf:p4–p5 Sec. 2.1]。既有方案在“慢速精确的 ILP”与“无最优保证的启发式”间两难 [pdf:p1–p2 Sec. 1]。本文通过集合覆盖（Set Cover）多项式归约，证明除非 P=NP，即使顶点代价仅取 0 或 1，e-graph 最优提取亦无法在任意常数近似比内多项式时间近似 [pdf:p2 Sec. 1] [pdf:p9–p10 Sec. 3]；继而利用实用 e-graph 低树宽或低路径宽的稀疏性，提出线性时间固定参数可解（FPT）精确算法 [pdf:p2–p3 Sec. 1]。

**方法机制**：(1) **二分图建模**：将 e-graph 表为有向二分图 $G=(C,N,E)$，有效提取 $\overline{V} \subseteq C \cup N$ 要求入选 e-class 至少含一入选后继 e-node，入选 e-node 的全部后继 e-class 均入选 [pdf:p4–p5 Sec. 2.1]。(2) **规范分解与自底向上 DP**：将宽 $k$、袋数 $O(n)$ 的树或路径分解线性转为规范分解（空根空叶，非叶为 Introduce、Forget、Join，路径分解无 Join）[pdf:p7–p8 Sec. 2.2] [pdf:p10 Sec. 4]。在每袋 $b$ 对入选子集 $M \subseteq V_b$ 与豁免 e-class 集 $S \subseteq M \cap C$（允许后继由子树外承担）维护 $\mathrm{Ans}[b,M,S]$，经两项局部合法性检查后按袋类型转移，最终输出 $\mathrm{Ans}[r,\emptyset,\emptyset]$ 并还原解 [pdf:p11–p17 Sec. 4]。(3) **Rust 实现优化**：前序展平为枚举数组并逆向非递归迭代；贪心 $(k+1)$-着色配 32 位位掩码（限 $k \le 31$）；引用计数共享链表实现 $O(1)$ 部分解并集 [pdf:p18–p19 Sec. 5]。

**精确边界条件**：
- **已验证范围**：理论证明适用任意带预言机的单调代价函数与任意宽度规范分解 [pdf:p5 Sec. 2.1] [pdf:p17 Sec. 4]。实证仅覆盖 Cranelift 后端 `sightglass` Wasm 基准的无环函数数据流 e-graph（281,459 张图，代码体积测 108 个程序），耗时对比限于树宽或路径宽 $\le 10$ 实例 [pdf:p18–p22 Sec. 5]。首页具 ACM Artifacts Available、Reusable 与 Results Reproduced V1.1 徽章 [pdf:p1]。
- **显式前置条件**：假定输入已提供或由外部库预先算出宽度 $k$、袋数 $O(n)$ 的树或路径分解 [pdf:p8 Sec. 2.2] [pdf:p10 Sec. 4]；代价函数须单调 [pdf:p5 Sec. 2.1]；Rust 位掩码要求 $k \le 31$ [pdf:p18 Sec. 5]。
- **未涵盖或未报告**：不支持 `egg` 所需的**无环提取**约束（追踪袋内局部可达性将使复杂度升至 $O(c^{k^2} k n)$，作者指出小树宽亦不实用），且 `egg` 的 `extraction-gym` 基准树宽过大当前不适用 [pdf:p22 Sec. 5]；树宽 $>10$ 或分解失败的 535 张图未做耗时对比 [pdf:p19–p20 Sec. 5]；Cranelift 组合多次局部提取且忽略跨解共享，致 2 个程序体积反增 [pdf:p22–p23 Sec. 5]；ILP 具体约束公式、求解器线程与超时、Fig. 16 所用 ILP 后端、峰值内存及均值中位数耗时表原文均未报告 [pdf:p18–p22 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：单调代价 $\mathrm{Cost}:2^V \to \mathbb{R}$ 满足 $\mathrm{Cost}(v) \ge \mathrm{Cost}(\emptyset)$ 且单点并入保序（下文按可加代价写，一般单调代价用 $\mathrm{Cost}(A[b,M,S])$ 预言机替代）[pdf:p5 Sec. 2.1] [pdf:p15–p16 Sec. 4]。分解宽 $w(T):=\max_b |V_b|-1$，子图 $G_b=(\bigcup_{b'\in T_b} V_{b'},\bigcup_{b'\in T_b} E_{b'})$ [pdf:p7 Sec. 2.2] [pdf:p10 Sec. 4]。经两项检查（$M \cap N$ 袋内后继须入 $M$ 且 $V_b \cap \tau \subseteq M$）后按四类袋转移 [pdf:p12–p16 Sec. 4]：
- Leaf：$Ans[b,\emptyset,\emptyset]=Cost(\emptyset)$ [pdf:p13 Sec. 4]；
- Introduce（引入 $u$，子袋 $c$）：$u \notin M$ 继承 $Ans[c,M,S]$；$u \in C \setminus S$ 且袋内无后继入 $M$ 置 $+\infty$；否则 $Ans[c,M\setminus\{u\},S \cup O_{b,u}\setminus\{u\}]+Cost(\{u\})$（$O_{b,u}$ 为 $M$ 中指向 $u$ 的 e-class 集，$u \in C$ 时为空）[pdf:p13–p15 Sec. 4]；
- Forget（遗忘 $u$，子袋 $c$）：$\min\{Ans[c,M,S], Ans[c,M \cup \{u\},S]\}$ [pdf:p13 Sec. 4] [pdf:p15 Sec. 4]；
- Join（子袋 $c_1, c_2$）：$\min_{S_1 \cap S_2 = S}\{Ans[c_1,M,S_1]+Ans[c_2,M,S_2]-Cost(M)\}$ [pdf:p16 Sec. 4]。
- 复杂度：路径分解 $O(n \cdot 3^k \cdot k^2)$（Theorem 4.1）、树分解 $O(n \cdot 5^k \cdot k)$（Theorem 4.2）、常数宽 $O(n)$（Corollary 4.3）[pdf:p17–p18 Sec. 4]。

**实验配置**：在 Intel Core i9-12900HK（14 核 20 线程、32 GB RAM、NixOS）上用 Rust 实现本算法与 ILP 封装，修改 Cranelift 后端测试 `sightglass` Wasm 二进制函数数据流 e-graph（每次调用对应一组目标 $\tau$）；分解调用 C++ 库 `htd`；ILP 对比 `good_lp` 默认开源求解器 CBC（2.10.11）与商业求解器 Gurobi；代码体积测试启用 `-Osize`、单指令代价为 1，测 108 个程序 [pdf:p18 Sec. 5] [pdf:p22 Sec. 5] [pdf:p26 Refs]。

**表 2-1：`sightglass` 基准规模、树宽与路径宽原始分布（全量 281,459 张图）** [pdf:p19 Tables 1–4]

| 维度 | 原文分布数据 | 关键占比 |
|---|---|---|
| 顶点数（Table 1） | 1–10：3,065；11–50：252,255；51–100：17,894；101–500：7,881；501–1000：301；1001+：63 | 共 281,459 张；101+ 合计 8,245 张 |
| 全量树宽（Table 2） | tw=1..10：19、147,616、73,208、52,595、4,260、1,291、991、561、248、135；>10：535 | tw $\le 10$ 共 280,924 张（99.8%，正文称近 99%） |
| 大图树宽（Table 3） | tw=1..10：0、10、56、2,164、3,171、977、852、556、248、135；>10：535 | 表题称排除 $\le 100$ 顶点，合计 8,704 张，tw $\le 10$ 占 93.9% |
| 全量路径宽（Table 4） | pw=1..10：0、0、8、787、18,472、40,212、48,057、29,583、27,275、32,288；>10：84,777 | pw>10（含分解失败）占 30.1%（正文 p19 称约 30%） |

**表 2-2：运行时间与代码体积实测汇总** [pdf:p19–p23 Sec. 5]

| 对比组 | 含分解时间（端到端） | 仅计 DP 时间 | 证据 |
|---|---|---|---|
| Treewidth vs CBC（tw $\le 10$） | 95.9% 更快；80.2% 快超 2 倍 | 99.9% 更快；97% 快超 10 倍 | [pdf:p19–p20 Fig. 14] |
| Treewidth vs Gurobi（tw $\le 10$） | 92.8% 更快（倍比未报） | 99.3% 更快（倍比未报） | [pdf:p20–p21 Fig. 15] |
| Pathwidth vs ILP（pw $\le 10$，后端未明） | 正文称全部更快；99.8% 至少快 2 倍 | 88.7% 快超 10 倍 | [pdf:p20–p21 Fig. 16] |
| Treewidth vs Pathwidth（pw $\le 10$） | 路径宽总体更快（`htd` 算树分解更慢） | 树宽总体更快（路径宽常远大于树宽） | [pdf:p20 Sec. 5] [pdf:p22 Fig. 17] |
| `-Osize` 体积（108 程序） | 96 不变；10 减小（柱标 4、4、1、1）；2 增大（1、1）；非零均值约 $-2.4\%$ | — | [pdf:p22–p23 Fig. 18] |

**原稿口径微差注记**：(1) [pdf:p13 Pseudocode 2] 第 16 行 $O_{b,u}$ 漏交 $M$（正文 [pdf:p14] 含 $M$），第 23 行 Join 误将 $S_1, S_2$ 印作 $S, S$（正文 [pdf:p16] 为 $S_1, S_2$），[pdf:p15 Fig. 10] 子袋标为 $A[c,M,S \cup O_{b,u}]$（正文 [pdf:p14] 为 $M\setminus\{u\}$）；(2) [pdf:p19 Table 4] 与同页正文示 pw $\le 10$ 约占 69.9%，而 [pdf:p22 Sec. 5] 写作“仅约 23% 路径宽至多为 10”；(3) [pdf:p19 Table 1] 101+ 合计 8,245 张，Table 3 合计 8,704 张，同页正文称“Tables 1–3”实为四表，Tables 2–4 表注将 `htd` 拼作 `tdh`；(4) [pdf:p20 Sec. 5] 称含分解时路径宽“全部实例更快”，而 [pdf:p21 Fig. 16] 对角线上方可见红色（ILP 更快）散点。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 展示摘要与建议直看场景 |
|---|---|---|
| [pdf:p1] | 题名、摘要、徽章、Sec. 1 | OOPSLA2 刊源、DOI 与三枚 Artifact V1.1 徽章；核身份 |
| [pdf:p2] | Sec. 1 续 | 等价饱和流程、不可近似动机与树宽背景；查定位 |
| [pdf:p3] | Sec. 1 终、Sec. 2 与 2.1 | Rust 实现概览、四条贡献清单与 e-graph 概述；核贡献 |
| [pdf:p4] | Fig. 1、Ex. 1–2、Sec. 2.1 | 示例 e-graph 与二分图 $G=(C,N,E)$；查两表示对应 |
| [pdf:p5] | Fig. 2、Sec. 2.1 终 | 二分图红字代价、$\overline{V}$ 与单调代价；核原图符号 |
| [pdf:p6] | Ex. 3、Sec. 2.2 开头 | 以太坊 gas 示例（14 vs 13）与 XP、FPT；查代价样例 |
| [pdf:p7] | Sec. 2.2 续、Ex. 4 | 树分解、树宽 $w(T)$、路径宽与割性质；核稀疏定义 |
| [pdf:p8] | Fig. 3、Sec. 2.2 终 | Fig. 2 宽 2 树分解与路径分解及 DP 直觉；核袋结构 |
| [pdf:p9] | Fig. 4、Sec. 3、Ex. 5 | Set Cover 归约 e-graph 与 0、1 代价；核归约图 |
| [pdf:p10] | Sec. 3 终、Sec. 4、Ex. 6 | 归约正确性、规范分解三类袋与 $G_b$；核规范定义 |
| [pdf:p11] | Fig. 5、Sec. 4 续 | 9 顶点图、4 色规范树分解与 $Ans[b,M,S]$；对照推演 |
| [pdf:p12] | Fig. 6、Pseudocode 1 | e-node 合法性违例图与主流程伪代码；核主循环 |
| [pdf:p13] | Fig. 7、Ex. 7、Pseudocode 2 | 目标违例图与完整 23 行 `ComputeDP`；核符号微差 |
| [pdf:p14] | Fig. 8–9、Sec. 4 续 | Introduce 袋图示与转移式；核 $O_{b,u}$ 定义 |
| [pdf:p15] | Fig. 10、Ex. 8–9 | Introduce e-node 图示与 Forget 公式；核图注细节 |
| [pdf:p16] | Fig. 11–12、Ex. 10 | Forget 与 Join 袋图示、转移式与去重扣减；核交集 |
| [pdf:p17] | Fig. 13、Thm. 4.1–4.2 | $(M,S,S_1,S_2)$ 五区韦恩图及定理；核 $3^k, 5^k$ 证明 |
| [pdf:p18] | Cor. 4.3、Sec. 5 开头 | 线性推论、Cranelift 与硬件平台、优化前 3 条；核配置 |
| [pdf:p19] | Tables 1–4、Sec. 5 续 | 共享链表优化、规模与宽度四张原始表；核原始计数 |
| [pdf:p20] | Fig. 14、Sec. 5 续 | Treewidth vs CBC 对数散点图与胜率；核分解开销 |
| [pdf:p21] | Fig. 15–16 | Treewidth vs Gurobi 及 Pathwidth vs ILP 散点图；核红点 |
| [pdf:p22] | Fig. 17、Sec. 5 终 | 两变体对比、`-Osize`、`egg` 无环界与讨论；核 23% 差 |
| [pdf:p23] | Fig. 18、Sec. 6–7 | 108 程序体积直方图（含柱标）、相关工作与结论；核计数 |
| [pdf:p24] | Data Avail.、Ack、Refs | Zenodo 归档、RGC 资助、作者字母序声明及文献 A–C |
| [pdf:p25] | References | 参考文献（Chatterjee 2019b–Fomin 2018）；溯源树宽 |
| [pdf:p26] | References | 参考文献（Forrest 2023–Stepp 2011）；溯源求解器 |
| [pdf:p27] | References、收录日期 | 参考文献（Stepp 2011–Zhang 2022）及收稿录用日期 |
