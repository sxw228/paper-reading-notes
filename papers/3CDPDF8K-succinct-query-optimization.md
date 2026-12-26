# Succinct Structure Representations for Efficient Query Optimization

**作者**：Zhekai Jiang*, Qichen Wang*, Christoph Koch（*共同第一作者）
**出处**：Proc. ACM Manag. Data 4(3), Article 240 (SIGMOD 2026)（arXiv:2603.15465v1 含附录版；ACM 正式版 27 页，本 PDF 共 44 页）
**年份**：2026
**DOI**：10.1145/3802117
**Zotero key**：3CDPDF8K
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：44 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：多表连接排序一般为 NP-hard，DP 呈指数爆炸，启发式无理论保障；连接树/超树分解与 Yannakakis 虽有最坏渐近界，但同一无环查询可有超指数棵连接树（n 表星型查询达 n^{n-1} 棵 [pdf:p5 Thm 2.2]），不同分解实际代价悬殊，且主流系统执行二元计划而非半连接全约简，致代价搜索与结构求值割裂 [pdf:p1–p3]。
- **方法机制**：
  1. **计划宽度与 width-1 计划**：定义二元计划节点 p 的接口 I(p) 及覆盖 I(p) 的最少关系数 w(p)，令 w(P)=max w(p) [pdf:p7]。证明 w(P)=1 当且仅当 P 由某连接树 T 诱导，且查询存在 width-1 计划当且仅当无环 [pdf:p7–p8 Def.3.4, Thm 3.5–3.6]。每步投影消去非输出且非接口属性，无需半连接全约简即可保证布尔查询中间结果 O(N^{w(P)}) 与关系主导查询 O(|db|) 求值 [pdf:p7–p9 Thm 3.2, 3.9]；给定 T 可按节点局部优化 [pdf:p8 Thm 3.8]、[pdf:p30 Alg.4]。
  2. **元分解与枚举**：对无环超图 H 定义满足覆盖(C1)、连通(C2)、宽度1(C'3)/(C''3)、最高父节点接口(C4)与次节点(λ=∅)唯一性(C5)的树 M=(V,r,E,λ,χ,κ) [pdf:p10 Def.4.3]。Alg.1 将互可约简耳集替换为特殊超边 e_m=o（保无环 [pdf:p11–p12 Prop.4.7]）并同步消耳，以 O(|E(H)|^3) 时间、|V(M)|<2|E(H)|-1 空间构树 [pdf:p12–p13 Thm 4.8–4.10]、[pdf:p35]。Alg.2/5–7 借 Prüfer 序列与换根重分支完备枚举全部连接树 [pdf:p13–p15]、[pdf:p30–p32]。
  3. **代价优化（metaDecomp）**：Alg.3 在 M 上自底向上与自顶向下遍历，于全部边 (p,q)∈E(M) 取 plan(T_{p→q})⋈plan(T_{q→p}) 最小代价者，避免显式枚举 [pdf:p15–p16]。星型局部优化 optimizeLocal 仍 NP-hard，低扇出用精确 DP（Õ(2^{f(q)})），高扇出可退化为贪心 GOO（Alg.8）[pdf:p16–p17]、[pdf:p39]；主算法略去罕见重分支（JOB 0 条、TPC-H 1 条），附录 D.1 用状态位扩展 [pdf:p15]、[pdf:p38]。
- **精确边界**：
  - **已验证范围**：逻辑无自连接、无笛卡尔积的无环 SPJ 查询；4 基准（DSB、JOB、Musicbrainz、JOBLarge，2–34 表、扇出 1–9、连接树至 >10^8）于 DuckDB 1.2.2 对比 6 基线，含基数误估、枚举耗时及 Yannakakis+ 联用实验 [pdf:p18–p24]。
  - **显式前置条件**：输入无环；单表选择与投影最低层下推；C_out 代价；O(|db|) 限于关系主导查询；精确线性优化依赖有界扇出 f(M) [pdf:p4–p9]、[pdf:p17]。
  - **未涵盖或未报告**：未涵盖有环查询、聚合、top-k、差集、跨表比较谓词及非 C_out 代价 [pdf:p24]；原文未报告 JOBLarge 保留查询总数、因全方法超 5 min 剔除条数、DP 切贪心 Alg.8 的扇出阈值及各方法单方法超时条数 [pdf:p17–p22]。

## 2. 关键公式、实验配置与核心量化表

- **公式与复杂度**：Q←π_ȳ(σ_1(R_1[x̄_1])⋈…⋈σ_n(R_n[x̄_n])) [pdf:p4]；C(P)=c(r(P))⊕C(P_1)⊕C(P_2)（单表为 c(r(P))），⊕=+ 得 C_out [pdf:p6]。I(p)=V(H_p)∩V(H̄_p)，w(p)=min{|S|:S⊆E(H_p),I(p)⊆∪S}，布尔最坏中间结果 O(N^{w(P)}) [pdf:p7 Thm 3.2]。界：给定 T 最优 width-1 为 O(f(T)2^{f(T)}|Q|)（App.B.3 推导 O(f(T)2^{f(T)-1}|Q|)）[pdf:p8]、[pdf:p30]；关系主导求值 O(|db|) [pdf:p9]；构树 O(|E(H)|^3)、线性空间 [pdf:p12–p13]；枚举延迟 O(f(M)|V(H)|) [pdf:p15]；局部 DP Õ(2^{f(q)}) [pdf:p17]；误估 Ĉ=C·e^ε，ε~N(0,10^2) [pdf:p22–p23]。
- **实验配置**：Apple M4 Pro（14 核、48 GB、macOS Tahoe 16.0）；DuckDB 1.2.2、Scala 3.6.3、GraalVM 17.0.12、LLVM 20.1.3 [pdf:p18]。基线：DPconv、DuckDB（≤12 表 DPccp 否则 GOO）、UnionDP（阈值 12）、Yannakakis+、LearnedRewrite、LLM-R² [pdf:p18–p19]。数据/基数预加载不计 I/O；metaDecomp/DPconv/UnionDP 以临时视图固定计划并统一选择/投影下推；DSB（10 GB，240/300 无环）与 JOB（113/113）用真实基数，Musicbrainz（243/375，至多 5 随机输出属性）与 JOBLarge（合并含共享输出属性成对 JOB 查询且 DuckDB ≥50 ms）用 DuckDB EXPLAIN 估计基数；每查询 10 次取中位，超时 5 min（枚举 1 h）[pdf:p19–p20]、[pdf:p24]。
- **基准结构**：6 基准 8,125 条中 7,929 条（97.59%）无环（TPC-H 21/22、JOB 113/113、STATS-CEB 2603/2603、Spider-NLP 4709/4712、DSB 240/300、Musicbrainz 243/375）[pdf:p3 Table 1]。评测 4 基准（表数 Min–Med–Max/最大扇出/树数 Med–Max）：DSB 5–6–9/4/7–54；JOB 4–8–17/5/144–352,512；MB 2–10–26/9/22,500–>10^8；JL 8–18–34/5/40,000–>10^8 [pdf:p19 Table 2]。
- **主性能表（Table 3，时间 Mean 算术均值，加速比 Mean 几何均值；MB=Musicbrainz，JL=JOBLarge，>5m 即 >5 min）[pdf:p22 Table 3]**：

|方法|DSB总(Mean/99th)|JOB总(Mean/99th)|MB总(Mean/99th)|JL优化(Mean/99th)|JL总(Mean/Med/99th)|JL加速比(Mean/Med/99th)|
|---|---|---|---|---|---|---|
|metaDecomp|0.01/0.04s|0.04/0.11s|1.09/13.75s|0.59/4.17ms|1.02/0.17/23.84s|—|
|DPconv|0.02/0.10s|0.05/0.12s|8.78/246.63s|42.17s/>5m|58.26/4.32/>5m|27.61/21.23/5014.14x|
|DuckDB|23.85s/>5m|0.04/0.13s|95.93s/>5m|0.62/3.81ms|22.46/0.13/>5m|1.46/0.82/1872.97x|
|UnionDP|0.03/0.11s|0.05/0.12s|58.75s/>5m|0.29/1.18ms|25.04/0.15/>5m|1.91/0.94/2328.21x|
|Yannakakis+|0.03/0.08s|0.06/0.15s|13.63s/>5m|3.55/10.89ms|5.11/0.13/232.60s|0.76/0.73/22.05x|
|LearnedRew.|24.84s/>5m|27.87s/>5m|54.93s/>5m|1.09/1.42s|43.12/1.28/>5m|13.65/8.85/7240.85x|
|LLM-R²|26.82s/>5m|3.79/24.99s|99.43s/>5m|3.40/6.84s|33.34/3.41/>5m|23.98/21.60/3632.91x|

- **专项量化与原稿注记**：① 基数误估（σ=10）JOB 执行 Mean/99th（真→误）：metaDecomp 0.04/0.11→0.05/0.15s、DPconv 0.04/0.11→0.46/2.07s、UnionDP 0.05/0.12→0.48/1.86s；DSB 99th 为 0.04→0.12、0.10→0.14、0.11→0.14s [pdf:p23 Table 4]。② JOB 17f 上 width-1 较 DP width-2 快 1.72x [pdf:p17]；>10^7 树枚举朴素 GYO >1h vs metaDecomp 2s–1min（至多快 4 数量级）；metaDecomp 树驱动 Yannakakis+ 在 JOB 平均快 1.11x [pdf:p23–p24]。③ 原稿细节：Table 3 中 DPconv JL（Opt 42.17+Exec 17.50 vs Overall 58.26s）与 LearnedRew. MB（1.11+42.47 vs 54.93s）均值非直加 [pdf:p22]；Sec.1.1 写 O(|Q|) 而 Thm 3.8 含扇出因子 [pdf:p3]、[pdf:p8]；原稿见 Thm 3.2 `V(H_p)` [pdf:p7]、Def.4.3 `hyergraph` [pdf:p10]、Alg.3 L10 `children(r)` [pdf:p16]、Alg.5 L10/18 `S`/`T_c` [pdf:p31]、Alg.6 L8–17 索引 [pdf:p32]、App.D/E `IN ??` 及 E.1.1 误引 Sec.6.2.4 [pdf:p38–p39]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产定位|内容与回查场景|
|---|---|---|
|[pdf:p1]|摘要,Sec.1|作者/DOI、arXiv:2603.15465v1 44页版标识|
|[pdf:p2]|Fig.1,Ex.1.1|Q1.1超图/连接树/查询图与width-1/2计划|
|[pdf:p3]|Table 1,Sec.1.1|6基准8,125查询无环占比与贡献总述|
|[pdf:p4]|Sec.2.1–2.2|合取查询公式、超图与GYO无环定义|
|[pdf:p5]|Fig.2,Thm 2.2|连接树(C1)–(C3)、扇出与星型n^{n-1}树|
|[pdf:p6]|Sec.2.3,Sec.3|下推假设、代价公式C(P)/C_out、Ex.3.1|
|[pdf:p7]|Fig.3,Thm 3.2|Q3.1计划图、I(p)/w(p)公式、Def.3.4(1)|
|[pdf:p8]|Thm 3.5–3.8|width-1与无环充要定理、局部优化界|
|[pdf:p9]|Thm 3.9,Sec.4|关系主导O(|db|)界、对比Yannakakis|
|[pdf:p10]|Fig.4–5,Def.4.3|Q2.3/Q3.1元分解图与定义(C1)–(C5)|
|[pdf:p11]|Fig.6,Ex.4.5–4.6|Q4.4元分解/3连接树及特殊超边e_m|
|[pdf:p12]|Alg.1,Prop.4.7|元分解构造伪码、保无环命题、Thm 4.8|
|[pdf:p13]|Thm 4.9–4.10|正确性/线性空间定理、Sec.4.2枚举自由度|
|[pdf:p14]|Alg.2,Ex.4.11|连接树递归枚举伪码与Q4.4走查|
|[pdf:p15]|Thm 4.12–4.14|枚举正确/完备/延迟界、重分支统计|
|[pdf:p16]|Alg.3,Ex.5.2|双遍代价优化伪码(L10笔误)与走查|
|[pdf:p17]|Sec.5.3–5.4|局部优化NP-hard/GOO与JOB 17f案例|
|[pdf:p18]|Fig.7,Sec.6.1.1|JOB 17f计划图、RQ1–4、环境与基线(1)–(5)|
|[pdf:p19]|Table 2,Sec.6.1|4基准结构表、基线(6)–(7)、视图与基数|
|[pdf:p20]|Fig.8,Sec.6.2.1|4基准优化耗时曲线(DPconv 25表起超时)|
|[pdf:p21]|Fig.9–10|全局最优与width-1代价比及加速比直方图|
|[pdf:p22]|Table 3,Fig.11|主结果全表(4基准×7方法)与总加速比|
|[pdf:p23]|Fig.12,Table 4|总耗时散点图与误估基数(σ=10)耗时表|
|[pdf:p24]|Fig.13,Sec.6.2.5|枚举散点图、Yannakakis+ 1.11x、Sec.7|
|[pdf:p25]|Ref.[2]–[20]|纯参考文献页|
|[pdf:p26]|Ref.[21]–[42]|纯参考文献页|
|[pdf:p27]|Ref.[43]–[61]|参考文献末页(对应ACM 27页正文边界)|
|[pdf:p28]|App.A,Table 5|全文术语与符号双栏速查表|
|[pdf:p29]|App.B(B.1–B.3)|Thm 3.2、3.5及3.8引理B.1证明|
|[pdf:p30]|Alg.4,App.C.1|给定连接树DP伪码、推导与Prüfer说明|
|[pdf:p31]|Alg.5|详版枚举伪码(含L10/18符号笔误)|
|[pdf:p32]|Alg.6–7,Lem.C.1|enumerateTrees(L8–17笔误)与rerootings|
|[pdf:p33]|App.C.2–C.4|Prop.4.7、Thm 4.8(T_1,T_2)与Thm 4.9|
|[pdf:p34]|App.C.4续|引理C.2、推论C.3及(C2)/(C'3)/(C4)(a)|
|[pdf:p35]|App.C.4–C.6|Thm 4.10顶点数界与Thm 4.12归纳证明|
|[pdf:p36]|App.C.6–C.7|Thm 4.12证毕及Thm 4.13引理C.4–C.7|
|[pdf:p37]|App.C.7续|引理C.7证毕与引理C.8情形(1)证明|
|[pdf:p38]|App.C.7,App.D|引理C.8证毕、App.D`IN ??`与重分支扩展|
|[pdf:p39]|Alg.8,App.E,Fig.14|贪心局部优化、App.E`IN ??`、DPconv直方图|
|[pdf:p40]|Fig.15–17|vs DPconv散点图及vs DuckDB图表|
|[pdf:p41]|Fig.18–19|App.E.1.3 vs UnionDP直方图与散点图|
|[pdf:p42]|Fig.20–21|App.E.1.4 vs Yannakakis+直方图与散点图|
|[pdf:p43]|Fig.22–23|App.E.1.5 vs LearnedRewrite图表|
|[pdf:p44]|Fig.24–25|App.E.1.6 vs LLM-R²图表与录用日期|
