# Better Together: Unifying Datalog and Equality Saturation

**作者**：Yihong Zhang, Yisu Remy Wang, Oliver Flatt, David Cao, Philip Zucker, Eli Rosenthal, Zachary Tatlock, Max Willsey
**出处**：arXiv:2304.04332v4 [cs.PL]（2023-05-15；ACM 文章号 125 扩展完整版，含附录 A–B；首页未印期刊/会议卷期栏）
**年份**：2023
**DOI**：10.1145/3591239
**Zotero key**：UIAINUF3
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：33 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
Datalog 与等式饱和（EqSat）同属固定点推理框架但各有短板 [pdf:p1–p2 Sec. 1]：Datalog 擅长增量求值、组合分析与格推理，但等式推理低效复杂（Soufflé `eqrel` 需等价模连接，cclyzer++ 自建等价编码配 choice domain 与 subsumptive 规则且含 2 处不健全 bug）[pdf:p15–p16 Sec. 6.1]；EqSat 擅长项重写、同余闭包与提取，但难支持多路语义分析（egg 限于单类型与单自底向上 e-class analysis，Herbie 依赖不健全规则事后校验，relational e-matching 有双表示开销）[pdf:p5 Sec. 2.2] [pdf:p14 Sec. 5.2] [pdf:p20 Sec. 7]。

### 方法机制
**egglog**（约 4,200 行 Rust，开源 `egg-smol`，s-expression 语言 + Rust 库）向 Datalog 引入两项扩展统一两大范式 [pdf:p2 Sec. 1] [pdf:p12–p13 Sec. 5]：① **函数式数据库与 `:merge`**：偏函数映射表取代关系（`relation` 脱糖为 unit 函数）维护函数依赖；同键冲突时由 `:merge` 结合 `old`/`new`（支持格并 `min`/`max`/`set-intersect` 及 `union`）；用户 sort 默认 `:default` 建新 id，配 `datatype` 构造多类型项 [pdf:p6–p9 Sec. 3.2–3.4]。② **内置等价与重建**：并查集维护未解释 sort 规范 id，`union`/`rewrite` 统一 id；基于 egg / Downey–Sethi–Tarjan 迭代重建 R^∞ 同步实现同余闭包与格分析传播 [pdf:p8–p9 Sec. 3.3–3.4] [pdf:p11 Sec. 4.2] [pdf:p13 Sec. 5.1]。③ **关系查询与半朴素求值**：规范化后以 Generic Join 做常规等值连接，消除双表示与 `join modulo equivalence`；差分表 ΔDB_i 与 delta 规则实现增量匹配；独立语言支持静态类型检查、多条件查询与 `extract` [pdf:p12–p15 Sec. 4.3–6.1]。

### 精确边界条件
- **已验证范围**：① egg `math` 无分析子集（BackOff、100 轮）[pdf:p14 Sec. 5.3]；② cclyzer++ 不敏/域敏 Steensgaard 子集测 `postgresql-9.5.2` 30 程序（20 s 超时）[pdf:p16–p17 Sec. 6.1]；③ Herbie 289 基准（区间+`!=`健全分析）[pdf:p18–p19 Sec. 6.2]；④ 附录 A 6 类样例与附录 B 证明 [pdf:p26–p33 App. A–B]。
- **显式前置条件**：core egglog 限单头原子、无显式 `union`，假定 N 用合并、C 用完备格并 ⊔ 且解释常量仅自等价 [pdf:p9–p11 Sec. 4.1–4.2]；F_P 非一般单调故用膨胀式 ICO T_P^↑，实际不动点 [[P]] 常无限仅算 n 轮下近似 [pdf:p10–p12 Sec. 4.2]；基础类型不可 `union` [pdf:p7 Sec. 3.3]；无回溯/`cut` [pdf:p21 Sec. 7] [pdf:p27 App. A.1]。
- **未涵盖/未报告**：一般终止条件未定（留待关联 chase）[pdf:p21 Sec. 7]；无等价证明生成 [pdf:p20 Sec. 7]；未报内存、编译耗时、代码量对比与逐基准精确表，Herbie 未单列持平 50 例且有 1 例有理数溢出 [pdf:p14 Sec. 5.3] [pdf:p18–p19 Sec. 6.2]；未测多核并行或全量 cclyzer++ [pdf:p16 Sec. 6.1]。

## 2. 关键公式、实验配置与核心量化表

### 核心形式化定义与算法（Core egglog）
- **实例与规范化** [pdf:p10 Sec. 4.2]：未解释集 N、完备格 L=(C,⊑,⊔)（底元 ⊥）；实例 I=(DB,≡) 满足解释常量仅自等价；λ_≡(t)=min{t':t'≡t}；I⊢f(t⃗)↦v 当且仅当 I⊢t_i↦v_i 且 f(v⃗)↦v∈DB。
- **膨胀式 ICO 与重建** [pdf:p10–p11 Sec. 4.2]：由 flatten_I(A)（Fig. 6，缺省对 N 取新常量、对 C 取 ⊥）得 T_P^↑(I)=DB∪T_P(I)，DB'=⋃{flatten_I(A[σ]) | ∀i, I⊢A_i[σ]}。单步重建 R((DB,≡))=(DB_R,≡_R)：≡_R 为 ≡ 并同键 N 冲突对的等价闭包；DB_R=λ_{≡_R}({f(v⃗)↦merge_{f,≡}(K)|K≠∅})（N 取 min(λ_≡(K))、C 取 ⊔K）；R^∞ 迭代至不动点（必终止）。
- **语义与半朴素（Alg. 1 / Thm. 4.1, B.1）** [pdf:p11–p12 Sec. 4.2–4.3]：F_P=R^∞◦T_P^↑；借展开库 E_≡(DB) 偏序 ⊑_I 得单调链 I_⊥⊑_I F_P(I_⊥)⊑_I…，语义 [[P]]=F_P^∞(I_⊥)（实践算 n 轮下近似）。半朴素展 m 条 delta 规则，循环 (DB_i,≡_i)←R^∞(I_{i-1}∪T_P^{SN}(I_{i-1},ΔDB_{i-1})) 与 ΔDB_i←DB_i−DB_{i-1}；由 R^∞(R^∞(I)∪DB)=R^∞(I∪DB) 证 I_i^{SN}=I_i^N [pdf:p33 Eq. (1)–(12)]。

### 实验配置与核心量化表
全部实验运行于 **Apple M2 / 16 GB MacBook Pro** [pdf:p14 fn. 8]；`egglogNI` 为禁用半朴素变体 [pdf:p14 Sec. 5.3] [pdf:p16 Sec. 6.1]。

| 评测任务 | 配置与基线 | 核心量化结果（原文显式值） | 未报告项与原稿微差 |
| :--- | :--- | :--- | :--- |
| **EqSat 微基准** [pdf:p14 Fig. 7] | egg `math` 无分析子集；BackOff；100 轮（7 次取中位）；`egg`/`egglogNI`/`egglog` | 第 100 轮：`egglogNI` 较 `egg` **3.34×**（同 e-graph）；`egglog` 较 `egg` **9.27×**（略大 e-graph） | 精确秒数与节点总数未列表，仅见对数曲线 |
| **Steensgaard 指针分析** [pdf:p16–p17 Fig. 8] | cclyzer++ 不敏/域敏子集；`postgresql-9.5.2` 30 程序；20 s 超时；Soufflé `eqrel`/`cclyzer++`/`patched` 与 `egglogNI`/`egglog` | `eqrel` 29/30 超时（仅 `libpgtypes.so.3.6`）；`patched` 3/30 超时（`pg_dump`/`psql`/`ecpg`）；不计超时，`egglog` 较 `patched` **4.96×**、较 `cclyzer++` **1.94×**、较 `egglogNI` **1.59×**；除 `cclyzer++` 外其余产出同规模 points-to | **原稿微差**：Fig. 8 图注写 `cclyzer++` 最右 3 例超时，但同页柱图（橙色 `patched` 缺席、绿色 `cclyzerpp` 全勤）与正文均显示超时为 `patched` [pdf:p17 Fig. 8]；单例秒数未列表 |
| **Herbie 浮点重写** [pdf:p18–p19 Fig. 11–12] | Herbie 全部 **289** 基准；区间（`lo`/`hi`）+`!=` 健全分析 vs. 不健全规则集 | 总耗时 **73.91 min**（egglog）vs. **81.91 min**（不健全）；精度更优：**104** 例 egglog 胜，**135** 例不健全胜 | 余 50 例持平细节与单例精确表未报；Fig. 11 最左离群点 9x⁴−y²(y²−2)（重排+`fma`），最右溢出有理数 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页定位 | 核心资产与章节 | 关键证据与直看场景 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. 1] | 题名/摘要/Sec. 1 | 8 作者、arXiv v4(2023-05-15)、文章号 125；Herbie/cclyzer++ 动机 |
| [pdf:p2 Sec. 1] | Sec. 1 续 | 可扩展等价、函数、`:merge` 概述与 4.96× 亮点 |
| [pdf:p3 Fig. 1] | Fig. 1(a–b)/Sec. 2.1 | Datalog 传递闭包、iter 0–4 轨迹表、ICO T_p |
| [pdf:p4 Fig. 2] | Fig. 2(a–c)/Sec. 2.1–2.2 | 格 Datalog 公式与 (a×2)/2 e-graph 图（Willsey 2021） |
| [pdf:p5 Sec. 2.2] | Sec. 2.2/3.1 | e-class analysis 局限、TenSat 多模式、双表示开销 |
| [pdf:p6 Fig. 3] | Fig. 3(a–b)/Sec. 3.1–3.2 | 可达性与最短路径（`:merge (min old new)`）、关系脱糖 |
| [pdf:p7 Fig. 4] | Fig. 4(a–b)/Sec. 3.2–3.3 | 节点收缩 `union` 与 `datatype Math` EqSat 代码 |
| [pdf:p8 Sec. 3.3] | Sec. 3.3–3.4 | 并查集规范 id、`:default`、`define`/`rewrite` 脱糖 |
| [pdf:p9 Sec. 3.5] | Sec. 3.4–3.5/4.1 | `Add` 合并、`extract`、附录导引（误指 Fig. 3a）、core 边界 |
| [pdf:p10 Fig. 5] | Fig. 5/Sec. 4.1–4.2 | core egglog BNF 语法、I=(DB,≡)、λ_≡ 与 I⊢A 规则 |
| [pdf:p11 Fig. 6] | Fig. 6/Sec. 4.2 续 | flatten_I/aux、T_P^↑、R/≡_R/DB_R/merge 公式（必看原图） |
| [pdf:p12 Alg. 1] | Alg. 1/Thm. 4.1/Sec. 5 | E_≡ 单调链、半朴素伪代码、4,200 行 Rust(`egg-smol`) |
| [pdf:p13 Sec. 5.1] | Sec. 5.1–5.2 | 数据库、Downey 重建、Generic Join 与静态类型检查 |
| [pdf:p14 Fig. 7] | Fig. 7/Sec. 5.3/fn. 8 | `math` 100 轮对数曲线（3.34×/9.27×）与 M2/16 GB 硬件 |
| [pdf:p15 Sec. 6.1] | Sec. 6.1 含代码 | Andersen vs. Steensgaard；`eqrel` 与等价模连接瓶颈 |
| [pdf:p16 Sec. 6.1] | Sec. 6.1 续 | cclyzer++ 2 处不健全 bug 与 4 组基线（20 s 超时） |
| [pdf:p17 Fig. 8] | Fig. 8/Sec. 6.1–6.2 | 30 程序柱图与 4.96×/1.94×/1.59×（直看图注超时微差） |
| [pdf:p18 Fig. 9–10] | Fig. 9–10/Sec. 6.2 | Herbie 规则、`sqrt` 区间代码、∛(v+1)−∛v 与 289 基准汇总 |
| [pdf:p19 Fig. 11–12] | Fig. 11–12/Sec. 7 | Herbie 误差对数直方图与耗时线性直方图（看离群点） |
| [pdf:p20 Sec. 7] | Sec. 7 续 | 关联 egg、relational e-matching、证明生成、Flix、chase、EqLog |
| [pdf:p21 Sec. 7] | Sec. 7 续 | 终止性开放问题、Prolog/magic-set、SMT 与无回溯取舍 |
| [pdf:p22 Sec. 8] | Sec. 7–8/致谢/Refs | Formulog 对比、结论、资助致谢与首批参考文献 |
| [pdf:p23 Refs] | References 续 | 参考文献（Benedikt 2017–Kolaitis & Papadimitriou 1988） |
| [pdf:p24 Refs] | References 续 | 参考文献（Köstler 1995–Van Gelder 1992） |
| [pdf:p25 Refs] | References 终 | 参考文献（VanHattum 2021–Zhang et al. 2022） |
| [pdf:p26 Fig. 13] | Fig. 13/App. A.1 | Soufflé demand 转换 vs. egglog 符号 id 求 `tree_size` |
| [pdf:p27 App. A.2] | App. A.1–A.2 | 逻辑变量类比；STLC 自由变量交集 `:merge` 与类型推导动机 |
| [pdf:p28 Fig. 14–15] | Fig. 14–15/App. A.2–A.3 | `Skolemize` 替换与矩阵 STLC 类型推导（含 Fig. 14 笔误） |
| [pdf:p29 App. A.3] | App. A.3 | Hindley-Milner 多态、单射统一规则与模块化 occurs check |
| [pdf:p30 Fig. 16] | Fig. 16/App. A.3–A.4 | Hindley-Milner 推导与 occurs check 代码（含 `TArr` 笔误） |
| [pdf:p31 Fig. 17] | Fig. 17/App. A.4 | 多元方程隔离求解（x+2=7; z+y=6,2z=y）；证明与矩阵导入 |
| [pdf:p32 Fig. 18–19] | Fig. 18–19/App. A.4 | 紧凑证明数据类型；Kronecker 积与符号维度守卫矩阵 EqSat |
| [pdf:p33 Thm. B.1] | App. B/Thm. B.1 | 半朴素等价性证明 Eq. (1)–(12)；收稿 2022-11-10、录用 2023-03-31 |
