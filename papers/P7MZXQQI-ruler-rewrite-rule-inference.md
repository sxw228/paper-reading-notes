# Rewrite Rule Inference Using Equality Saturation

**作者**：Chandrakana Nandi*, Max Willsey*, Amy Zhu, Yisu Remy Wang, Brett Saiki, Adam Anderson, Adriana Schulz, Dan Grossman, Zachary Tatlock（*共同一作，University of Washington）
**出处**：arXiv:2108.10436v1 [cs.PL]（2021-08-23；页脚印 PL, 2021, USA，开源链接为审稿匿名占位）
**年份**：2021
**DOI**：10.1145/3485496
**Zotero key**：P7MZXQQI
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：27 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：编译器、合成器与定理证明器依赖重写规则化简或证等价，但手工规则易错、易漏、语义变更难维护，冗余规则还拖慢搜索与调试 [pdf:p1 Sec. 1] [pdf:p3 Sec. 2.1]。本文提出以等价饱和自动推断重写规则的通用框架 Ruler [pdf:p1–p2 Sec. 1]。

**方法机制**：Ruler 迭代“枚举项集 $T$ → 构造候选 $C\subseteq T\times T$ → 筛选有效子集更新 $R$”，用 e-graph 与等价饱和压缩 $T,C$ [pdf:p2 Sec. 1] [pdf:p6–p7 Sec. 3]：
1. **模等价枚举**：e-graph 以 hash-consing 共享子表达式 [pdf:p7 Sec. 3.2]。外循环 `add_terms(T, i)` 仅在当前 $R$ 下各等价类规范代表上构造含 $i$ 连接符（或深度 $i$）的新项；内循环在 $T$ 副本跑 `run_rewrites(T, R)` 再拷回合并关系，防中间项污染 $T$ [pdf:p6–p8 Fig. 4, Sec. 3.2]。偏算子规则仅当两类 cvec 有非空一致位才合并 [pdf:p8 Sec. 3.2]。
2. **`cvec_match`**：借 e-class analysis 增量算特征向量（cvec，规范项在 $m$ 组赋值下的求值指纹，偏算子失败记 `null`）[pdf:p9 Sec. 3.3]。仅配对不同类且 cvec 匹配的规范代表得 $C$，避开 $O(|T'|^2)$ 全枚举；合并类时若 cvec 冲突即中止，借等价饱和放大捕获不健全规则（“soundiness”）[pdf:p9–p10 Sec. 3.3] [pdf:p20 Sec. 6.2]。
3. **验证与最小化**：`is_valid` 可插拔（模型检验、SMT 或 fuzzing）[pdf:p10 Sec. 3.3] [pdf:p12 Sec. 3.5]。`choose_eqs` 按 `step∈[100,10,1]` 调 `choose_eqs_n`（默认 $n=\infty$），依词法序启发式（多变量、少常量、较长/较短侧短、少算子）选 `step` 条验证，有效入 $K$、无效入 `bad`，再以 `shrink(R∪K, C)` 滤除可推导候选并提取化简版 [pdf:p10–p12 Fig. 5, Sec. 3.4]。

**精确边界条件**：
- **已验证范围**：`bool`、`bv4`、`bv32`（3 变量 0 常量、`#Conn∈{2,3}`）及 `rational`（3 变量、深度 2，含 `/` 及变体 `x/0=0`）[pdf:p12–p14 Table 1] [pdf:p16 Sec. 5.1] [pdf:p20–p21 Sec. 6.3]；端到端替换 Herbie 51 个有理数基准（30 种子）[pdf:p15–p16 Sec. 5.1]。
- **显式前置条件**：用户提供 `add_terms`、`eval` 与 `is_valid` [pdf:p2 Fig. 1] [pdf:p6–p7 Sec. 3.1]；健全性完全依赖 `is_valid`，纯 fuzzing 不保证健全 [pdf:p10 Sec. 3.3] [pdf:p20 Sec. 6.2]；默认原型仅支持完备枚举 [pdf:p21 Sec. 7]。
- **未涵盖或未报告**：不推断偏算子前提或边条件规则（如 `|x|↔x` 需 $x\ge 0$）[pdf:p21 Sec. 7]；未在 $T$ 中消 $\alpha$-等价项 [pdf:p21 Sec. 7]；不保证归约终止序 [pdf:p22 Sec. 8.1]；整数/浮点域无实验表 [pdf:p22 Sec. 8.1]；未报告峰值内存、有理数 BNF 图及 Herbie 非默认超参数据 [pdf:p15–p16 Sec. 5.1]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **健全性**：$\forall\sigma.\,\llbracket\sigma(\ell)\rrbracket_D=\llbracket\sigma(r)\rrbracket_D$ [pdf:p3 Sec. 2.1]。
- **cvec 与匹配**：$v_i=[\mathrm{eval}(\sigma_j,t_i)\mid j\in[1,m]]$；$[a_1..a_n],[b_1..b_n]$ 匹配 $\iff(\forall i.\,a_i=b_i\lor a_i=\mathrm{null}\lor b_i=\mathrm{null})\land(\exists i.\,a_i=b_i\neq\mathrm{null})$ [pdf:p9 Sec. 3.3]。
- **候选与推导率**：$C=\{t_i\leftrightarrow t_j\mid i,j\in\text{e-classes}(T),\mathrm{match}(v_i,v_j)\}$ [pdf:p9–p10 Sec. 3.3]；推导率 $p=|B_A|/|B|$（$B_A=\{b\in B\mid A\models b\}$），`egg` 跑 5 轮双向等价饱和（最长 10 步）判 $A\models b$ [pdf:p14 Sec. 4.1.2]。

**实验配置**：Rust + `egg`（核心 <1,000 LOC；`bool`/`bv`/`rational` 约 100/400/300 LOC），默认 SMT 为 Z3 [pdf:p12 Sec. 3.5]；AMD 3900X 3.6 GHz、32 GB RAM 单线程 [pdf:p14 Sec. 4.1.1]。对比 CVC4 1.8（`--sygus-rr-synth`、三类 `filter` 与 `check`，禁用 `--no-sygus-sym-break*`），均 3 变量 0 常量；`bv4` 用 4096 完备 cvec 模型检验，`bv32` 用 Z3 [pdf:p13–p14 Sec. 4.1]。Herbie 55 个纯有理数基准（`+,-,×,/,abs,neg`）去 4 个超时项后在 51 基准×30 种子测 4 配置（默认 180 s 超时、5000 节点）[pdf:p15–p16 Sec. 5.1]。敏感性每组 10 次均值（2 迭代，RSD $<0.033$）[pdf:p17 Sec. 6.1]。

**核心量化表（原 Table 1：Ruler vs CVC4）[pdf:p13–p14 Table 1]**

|域|Conn|R时间|R规则|R Drv|C时间|C规则|C Drv|时间比|规则比|
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|bool|2|0.01s|20|1|0.13s|53|1|0.06|0.38|
|bool|3|0.06s|28|1|0.82s|293|1|0.07|0.10|
|bv4|2|0.14s|49|1|4.47s|135|0.98|0.03|0.36|
|bv4|3|4.30s|272|1|372.26s|1978|1|0.01|0.14|
|bv32|2|13.00s|46|0.97|18.53s|126|0.93|0.70|0.37|
|bv32|3|630.09s|188|0.98|1199.53s|1782|0.91|0.53|0.11|
|**调和均值**|—|—|—|—|—|—|—|**0.04(25×)**|**0.17(5.8×)**|

**其余定量结果**：
- **阶段画像（原 Fig. 8 柱顶秒数，`run_rewrites / discovery / minimization / validation`）**：`bv4`：0.05/0.02/0.04/无显式验证；`bv32`（Z3）：0.07/0.03/0.08/13.01；`rational`（Z3）：2.81/1.94/7.47/91.95 [pdf:p17 Fig. 8]。
- **Herbie**：深度 2 在 18 s 合成 50 条双向规则（SMT 全健全），去 4 条膨胀规则展开为 76 条单向规则；Ruler 推导 Herbie 52/52，Herbie 推导 Ruler 42/50，缺失的 `|a×b|↔|a|×|b|` 与 `|a×a|↔a×a` 修复 issue #261 [pdf:p16 Sec. 5.1–5.2]。箱线图无标值，定性显示 `Ruler` 与专家规则表现相近，`Both` 进一步缩小 AST [pdf:p15–p16 Fig. 7]。
- **$n$ 与消融**：各 $n$ 最小互推率 0.92 [pdf:p19 Sec. 6.1]；$n=1$ 关 `run_rewrites` 有理数 24 h 超时，开启需 350 s [pdf:p18 Fig. 9b]。
- **敏感性（原 Table 2）**：90 格仅 1 格（`bv4`, $C=343$, `random:10`）含不健全规则（`49/2`, 0.1 s，增资源上限可无 SMT 检出）[pdf:p19–p20 Table 2, Sec. 6.2]。`bv32` 随机 cvec（$R$）在全部 fuzzing 下崩溃，SMT 得 `37/-`（7.6–7.8 s）；手工种子 $C\in\{1331,6859\}$ 下 fuzzing 0.1–0.2 s 得 `46/-`（SMT 为 `47/-`, 13.2–13.3 s）[pdf:p19 Table 2]。`rational` $C=27$ 时 `random:10/100/1000`/SMT 为 `50/-(16.8s)`、`50/-(20.6s)`、`47/-(55.3s)`、`50/-(122.4s)` [pdf:p19 Table 2]。*口径微差*：Sec. 6.3 称原语义 100 样本得 **47** 规则约 **21 s** [pdf:p20 Sec. 6.3]，Table 2 `C=27, random:100` 记 **50/-(20.6s)**、`random:1000` 记 **47/-(55.3s)** [pdf:p19 Table 2]。
- **语义更新（`x/0=0`）**：改 1 行解释器 100 样本 18 s 得 47 规则；增 12 行 SMT 59 s 得相同 47 规则，较原集除 `x/x↔1`、`x/0↔0` 外另检出 5 条不兼容规则 [pdf:p20–p21 Sec. 6.3]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页与定位|内容摘要|建议直看场景|
|---|---|---|
|[pdf:p1 Sec. 1]|题名、作者、arXiv:2108.10436v1、摘要、引言|核预印本身份与摘要数字|
|[pdf:p2 Fig. 1]|Ruler 工作流框图、三步抽象与贡献|把握框架闭环与接口|
|[pdf:p3 Sec. 2.1]|健全性语义式 $\llbracket\sigma(\ell)\rrbracket_D=\llbracket\sigma(r)\rrbracket_D$|核健全性符号（文本乱码）|
|[pdf:p4 Sec. 2.2]|破坏性重写局限、e-graph 递归定义|查 e-graph 基础定义|
|[pdf:p5 Fig. 2–3]|$(x+x)\leftrightarrow(x\times 2)$ 图示与 `eq_sat` 伪代码|查非破坏合并与伪代码|
|[pdf:p6 Fig. 4]|Ruler 主算法 16 行伪代码（正文有 `x`/`a` 笔误）|复现主循环逻辑|
|[pdf:p7 Sec. 3.2]|三参数、模等价枚举与 hash-consing|查枚举共享机制|
|[pdf:p8 Sec. 3.2]|副本 `run_rewrites`、偏算子 $\frac{a-a}{a-a}$ 例、朴素 $C$|核防污染与偏算子守卫|
|[pdf:p9 Sec. 3.3]|规范代表、cvec 增量式与 `match` 谓词|查 cvec 与匹配公式|
|[pdf:p10 Sec. 3.4]|`cvec_match`、`choose_eqs` 启发式（脚注 6）|核排序启发式与布尔例|
|[pdf:p11 Fig. 5]|`choose_eqs`/`choose_eqs_n`/`shrink` 41 行伪代码|查步长递减与 `shrink`|
|[pdf:p12 Sec. 3.5]|Rust/`egg`/Z3 代码量、三域与 6 个 RQ|查实现规模与评测设计|
|[pdf:p13 Table 1]|Ruler vs CVC4 主表、Fig. 6 `bool`/`bv` BNF|查主实验数字与算子语义|
|[pdf:p14 Sec. 4.1]|硬件平台、推导率公式与 5 轮检验、Herbie 引言|核硬件与推导率口径|
|[pdf:p15 Fig. 7]|Herbie 四配置 51 基准×30 种子箱线图|直看分布形态与异常点|
|[pdf:p16 Sec. 5.2]|有理数 50→76 规则、互推率、#261 规则|查 Herbie 定量与修复规则|
|[pdf:p17 Fig. 8]|`bv4`/`bv32`/`rational` 四阶段对数柱图|查阶段耗时标值与瓶颈|
|[pdf:p18 Fig. 9]|$n$ 扫描与 `run_rewrites` 消融柱图（TIMEOUT）|直看 $n$ 趋势与消融幅度|
|[pdf:p19 Table 2]|cvec($C$/$R$)×验证(fuzz/SMT) 90 格敏感性表|查各配置健全数与崩溃格|
|[pdf:p20 Sec. 6.2]|soundiness 放大机理、Sec. 6.3 语义演化（微差）|核崩溃机理与 Table 2 差异|
|[pdf:p21 Sec. 7]|语义更新 47 规则与 5 条不兼容、局限清单|查局限（边条件/$\alpha$-项）|
|[pdf:p22 Sec. 8.1]|相关工作：SMT 合成、指令选择、TASO|查与 CVC4/SWAPPER/TASO 差异|
|[pdf:p23 Sec. 9]|相关工作：QuickSpec/TheSy、窥孔优化、结论|查理论探索与超优化脉络|
|[pdf:p24 Refs]|致谢与文献（Baader 1998 – Clavel 2007）|追溯早期重写/SMT 文献|
|[pdf:p25 Refs]|文献（Davidson 2004 – Massalin 1987）|追溯 Herbie/TASO/Alive2|
|[pdf:p26 Refs]|文献（McKeeman 1965 – Tarjan 1975）|追溯 Nötzli 2019/TheSy|
|[pdf:p27 Refs]|文献（Tate 2009 – Yang 2021）|追溯等价饱和与 `egg`|
