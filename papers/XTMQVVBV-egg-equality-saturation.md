# egg: Fast and Extensible Equality Saturation

**作者**：Max Willsey, Chandrakana Nandi, Yisu Remy Wang, Oliver Flatt, Zachary Tatlock, Pavel Panchekha
**出处**：arXiv 预印本（arXiv:2004.03082v3 [cs.PL]，2020-11-07；源 PDF 未印正式刊期页脚，绑定 ACM DOI）
**年份**：2020
**DOI**：10.1145/3434304
**Zotero key**：XTMQVVBV
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：28 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统 e-graph 面向自动定理证明器（ATP，如 DPLL(T) 需交替查询/修改与回溯），每次 `add`/`merge` 立即维护同余与 hashcons 不变量，在等式饱和负载下开销高昂 [pdf:p1–p2] [pdf:p6–p7]；纯语法重写亦难以纳入常量折叠、自由变量等语义分析，迫使各系统反复定制 ad hoc 扩展 [pdf:p1–p2] [pdf:p12]。

### 方法机制
1. **延迟重建（Rebuilding）与读写分相**：将不变量恢复解耦为 `rebuild()`：`merge` 仅合并并查集并将 e-class 加入 `worklist` [pdf:p7–p8 Fig. 4]；`rebuild` 分块规范化去重后调用 `repair` 刷新父节点 `hashcons` 并单层向上合并，Theorem 3.1 借 $(|I|,|W|)$ 字典序下降证明终止与同余恢复 [pdf:p8–p9]。egg 将每轮等式饱和拆为只读匹配（`ematch` 全量收集，保证规则顺序无关）与只写应用两阶段，每轮末调用一次 `rebuild()` 合拢重叠合并路径 [pdf:p8] [pdf:p10 Fig. 5]。
2. **E-class 分析与广义重写**：为 e-class 附加并半格域 $D$ 数据 $d_c$，借 `make`/`join`/`modify` 三接口将抽象解释提升至 e-graph，复用 `worklist` 沿父边传播并触发 `modify` 达不动点 [pdf:p12–p14 Fig. 9]。重写右式推广为 `apply` 函数，支持读分析数据的**条件重写**与动态构造右式的**动态重写**；局部代价提取可写成 e-class 分析且代价可依赖分析数据 [pdf:p15–p16]。
3. **egg 库实现**：~5,000 行 Rust 泛型库，提供 `define_language!`、`rw!`、`Runner`（饱和/超时/规模/轮次限制、退避调度器抑制指数扩张规则、批处理化简）与 `Extractor`；采用扁平内存、VM 编译 `e-matching` [de Moura & Bjørner 2007]、重建期排序二分查找及符号索引缓存 [pdf:p16–p20]。

### 精确边界条件
- **已验证范围**：TASO 等价验证复现（对比 Z3）[pdf:p6]；32 项 `math`/`lambda` 测例的逐 `merge` vs 每轮重建消融 [pdf:p11–p12]；三项已发表案例：Herbie 1.4 浮点化简（~500 基准，C FFI）[pdf:p20–p22]、Spores 线性/关系代数优化（SystemML）[pdf:p22–p23]、Szalinski CAD 网格反编译（>2,000 模型）[pdf:p23–p25]。
- **显式前置条件**：$(D,\text{join})$ 须为并半格且 `modify` 幂等，否则 `rebuild` 可能不恢复不变量或不终止 [pdf:p13–p14]；`Extractor` 及分析式贪心提取要求**局部**代价函数 [pdf:p5] [pdf:p15–p16]；延迟重建面向无回溯、可分相负载 [pdf:p2] [pdf:p10]；不内置变量绑定（$\alpha$-等价非免费，显式替换开销高）[pdf:p16 fn.7]。
- **本文未涵盖或未报告**：无在线 rebuilding 理论复杂度界（声明依赖负载，仅类比 Downey et al. [1980] 离线界）[pdf:p26]；仅 Sec. 3.4 报主机规格，其余案例硬件及 32 测例逐题表未报告 [pdf:p6] [pdf:p12] [pdf:p21–p25]；未实现 SMT 增量 `e-matching` 索引（`mod-time` 等）[pdf:p26]；Szalinski ~1000× 为轶事性报告且无逐模型基线表 [pdf:p25]；搜索并行化未测多线程加速比 [pdf:p20]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与形式化定义
- **E-graph 与不变量**（Def. 2.1–2.7）：$E=(U,M,H)$ 含并查集 $U$（$\equiv_{\text{id}}$）、映射 $M$ 与 hashcons $H$；单步同余 $f(\bar{a})\cong f(\bar{b})\iff a_i\equiv_{\text{id}}b_i$，同余闭包 $\cong^*$；**同余不变量** $(\equiv_{\text{node}})=(\cong^*)$；**Hashcons 不变量** $n\in M[a]\iff H[\text{canonicalize}(n)]=\text{find}(a)$ [pdf:p3–p4]。
- **摊还示例与终止**（Sec. 3.2）：$n$ 次 `merge(x,y_i)` 更新 $f_1(x),\dots,f_n(x)$ 由 $O(n^2)$ 降至 $O(n)$ 次 hashcons 更新；宽 $w$ 深 $d$ 嵌套项合并全部 $x_k$ 由 $O(wd)$ 降至 $O(d)$ 次 `repair`；Thm. 3.1 令 $I=(\cong^*)\setminus(\equiv_{\text{node}})$，每次 `repair` 使 $(|I|,|W|)$ 字典序降阶至 $(0,0)$ [pdf:p8–p9]。
- **分析不变量**（Sec. 4.1）：$\forall c\in G.\ d_c=\bigwedge_{n\in c}\text{make}(n)\ \text{and}\ \text{modify}(c)=c$（原文约定 $\wedge$ 为并半格 join，$d_c\ge\text{make}(n)$）[pdf:p13]。
- **Spores 关系代数**（Sec. 6.2.1, Fig. 13）：$A\otimes B=\lambda\bar{a}\cup\bar{b}.A(\bar{a})\times B(\bar{b})$，$A\oplus B=\lambda\bar{a}\cup\bar{b}.A(\bar{a})+B(\bar{b})$，$\sum_{a_i}A=\lambda\bar{a}-a_i.\sum_{a_i}A(\bar{a})$；Fig. 13 列 7 条规则 $R_{EQ}$ Eq. (1)–(7)，其中 Eq. (6) $A\otimes\sum_i B=\sum_i(A\otimes B)$ 与 Eq. (7) $\sum_i A=A\otimes\text{dimension}(i)$ 要求 $i\notin A$ [pdf:p22–p23]。

### 实验配置与核心量化表
Sec. 3.4 在 2020 MacBook Pro（2 GHz 四核 i5，16 GB RAM）对比 egg 每次 `merge` 重建与每轮重建（均读写分相、产出相同 e-graph；同余时间 = 应用匹配 + 重建）[pdf:p11–p12]。Herbie 后端为 <500 行 Rust/C FFI 且关超时 [pdf:p21]。

| 场景 / 案例 | 基线与规模 | 原文核心量化结果 | 证据页 |
|---|---|---|---|
| TASO 等价验证 | Z3（复现 TASO 等式验证子集） | Z3 24.65 s；egg 1.56 s（15×）；egg 批处理 0.52 s（47×） | [pdf:p6] |
| Rebuilding 消融 | 逐 `merge` vs 每轮重建；32 测例（8 项达 100 轮上限） | 几何平均：同余快 88×、整体快 21×；`repair` 次数与同余耗时 Spearman $r=0.98$（$p=3.6\times 10^{-47}$）；Fig. 7 示重写数增至 $10^5$–$10^6$ 时加速比渐近上升 | [pdf:p11–p12 Fig. 6–8] |
| Herbie 1.4 浮点化简 | ~500 基准关超时；初始 Racket e-graph | 化简耗时：初始 5022.0 min（98.1%）→ +batching 49.4 min（68.7%）→ +rebuilding 22.4 min（48.8%，再快 2.2×）→ egg 1.4 min（4.8%，>3000×，零超时） | [pdf:p21–p22 Fig. 12] |
| Spores 线性代数 | Apache SystemML；84 条手写规则 | 自动推导全部 84 条手写规则；新重写带来 1.2×–5× 端到端加速；贪心提取编译均 <1 s | [pdf:p23] |
| Szalinski CAD 反编译 | 初版 OCaml e-graph；>2,000 真实 3D 模型 | 轶事性报告约 1000× 加速，支撑求解器重写与逆变换，扩展至 >2,000 模型评测 | [pdf:p25] |

### 原稿版本与排印注记
- **版本与文本层**：源 PDF 首页仅印 `arXiv:2004.03082v3 [cs.PL] 7 Nov 2020`，与绑定 ACM DOI 属预印本/刊本对应 [pdf:p1]；文本层丢失 $\cong/\cong^*/\not\cong$ [pdf:p4] [pdf:p7] [pdf:p9] 且乱码 $\bigwedge$ [pdf:p13]、$\sum$ [pdf:p23]，均按原页像素核正。
- **排印微差**：① Sec. 4.1 以 $\wedge$ 表 join，Rust `Analysis` 对应方法名 `merge` [pdf:p13] [pdf:p19]；② Fig. 4 两栏重复行号 27，Fig. 9 第 31 行写 `self.union`（Fig. 4 为 `self.merge`）[pdf:p8] [pdf:p14]；③ 脚注 6 误印 `Figure 5.2`（实指 Sec. 5.2）[pdf:p10]；④ Sec. 5.2 误写 `is_var`（Fig. 10–11 源码实为 `is_const`），Fig. 10 第 29 行多印右括号 `"(lam x 8))"` 且 `Subst` 未在规则调用 [pdf:p17–p19]；⑤ Fig. 13 Eq. (7) 写 `dimension(i)`、正文写 `dim(i)` [pdf:p23]；⑥ 脚注 2 与 9 分别给 `egraphs-good/egg` 与 `mwillsey/egg` [pdf:p2] [pdf:p16]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名/摘要, Sec. 1 | 题名、作者单位、`arXiv:2004.03082v3` 边注、引言 | 核版本与作者 |
| [pdf:p2] | Sec. 1–2 | ATP 对比、分析动机、四项贡献、脚注 2 | 查贡献定位 |
| [pdf:p3] | Fig. 1, Def. 2.1–2.3 | E-graph 语法、$(U,M,H)$、规范化与项表示 | 核形式化定义 |
| [pdf:p4] | Fig. 2, Def. 2.4–2.7 | 含环 e-graph 重写图、同余与两大不变量 | 核 $\cong/\cong^*$ 与环 |
| [pdf:p5] | Sec. 2.1.3, 2.2 | `add`/`merge`/`find`/`ematch` 与阶段排序 | 查基础接口 |
| [pdf:p6] | Fig. 3, Sec. 2.3, 3 | 等式饱和框图/伪代码、TASO vs Z3 计时 | 查 TASO 数值 |
| [pdf:p7] | Sec. 3.1–3.2 | 向上合并开销、Rebuilding 解耦与分块去重 | 查重建动机 |
| [pdf:p8] | Fig. 4, Sec. 3.2.1 | `add`/`merge`/`rebuild`/`repair` 伪代码与 $O(n)$ 例 | 复现算法细节 |
| [pdf:p9] | Sec. 3.2–3.3, Thm. 3.1 | $O(d)$ 示例、Theorem 3.1 终止与同余证明 | 核证明与 $\cong^*$ |
| [pdf:p10] | Fig. 5, Sec. 3.3 | 传统 vs egg 读写分相伪代码、顺序无关性 | 对比主循环 |
| [pdf:p11] | Fig. 6–8, Sec. 3.4 | 同余耗时、渐近加速曲线、`repair` 相关性 | 核 88×/21× 图 |
| [pdf:p12] | Sec. 3.4, Sec. 4 | 主机配置、`math`/`lambda` 测集、分析引言 | 查实验环境 |
| [pdf:p13] | Sec. 4.1–4.1.1 | `make`/`join`/`modify` 与分析不变量公式 | 核 $\bigwedge$ 与前提 |
| [pdf:p14] | Fig. 9, Sec. 4.1.2 | 分析维护增量伪代码、常量折叠 `Option` 代码 | 核分析传播 |
| [pdf:p15] | Sec. 4.1.2–4.3 | 常量具体化、条件/动态重写、局部提取分析 | 查动态重写 |
| [pdf:p16] | Sec. 4.3, 5–5.1 | 分析代价、egg ~5000 LOC Rust、绑定脚注 7 | 查绑定局限 |
| [pdf:p17] | Fig. 10 | $\lambda$-演算 `define_language!`、`test_fn!`、`rw!` | 看 Rust DSL |
| [pdf:p18] | Sec. 5.1–5.2 | `Runner`/`Extractor`、退避调度与扩展性 | 核 `is_var` 误 |
| [pdf:p19] | Fig. 11 | `LambdaAnalysis`、`eval`、`is_const`、`CaptureAvoid` | 看 trait 源码 |
| [pdf:p20] | Sec. 5.3, 6–6.1 | 扁平内存、VM 匹配、批处理与 Herbie 背景 | 查工程优化 |
| [pdf:p21] | Sec. 6.1.1–6.1.2 | Herbie Rust/C FFI（<500 LOC）与有理数折叠 | 查 FFI 集成 |
| [pdf:p22] | Fig. 12, Sec. 6.2 | Herbie 四方案柱图（5022→1.4 min）、Spores $\otimes$ | 看 Herbie 柱图 |
| [pdf:p23] | Fig. 13, Sec. 6.2–6.3 | RA 规则 $R_{EQ}$ Eq. (1)–(7)、$\oplus/\Sigma$、SystemML | 核 $\sum$ 与规则 |
| [pdf:p24] | Fig. 14, Sec. 6.3 | Szalinski 网格→CSG→Caddy 管线与 3D 打印图 | 看 CAD 管线 |
| [pdf:p25] | Fig. 15, Sec. 6.3.2, 7 | 五立方体 `Tabulate`、逆变换、~1000×、项重写 | 查逆变换边界 |
| [pdf:p26] | Sec. 7–8 | E-matching、Downey 离线同余、Denali/PEG | 查未证复杂度 |
| [pdf:p27] | Sec. 8, Ack., Refs | 结论收束、致谢（shepherd/基金）与引文前半 | 查致谢与引文 |
| [pdf:p28] | Refs 续 | 参考文献后半（Kozen–Wu et al. 2019） | 查引文终止页 |
