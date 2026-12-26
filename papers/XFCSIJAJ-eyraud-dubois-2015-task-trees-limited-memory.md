# Parallel scheduling of task trees with limited memory

**作者**：Lionel Eyraud-Dubois, Loris Marchal, Oliver Sinnen, Frédéric Vivien
**出处**：INRIA Research Report n° 8606（Project-Team ROMA；arXiv:1410.0329v1 [cs.DC]）
**年份**：2014
**DOI**：10.1145/2779052
**Zotero key**：XFCSIJAJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：37 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **版本与问题**：源 PDF 为 2014-10 INRIA RR 8606 / arXiv:1410.0329v1（37 页，正文 1–34 页，IPDPS 2013 扩展稿；DOI 10.1145/2779052 未印于源 PDF）`[pdf:p1]` `[pdf:p3]` `[pdf:p6]`。研究在 p 核共享单主存平台调度 n 节点入树（等价出树），协同优化完工时间 Cmax 与峰值内存 M，面向稀疏矩阵多前沿分解与科学工作流 `[pdf:p5–p8]`。
- **理论结果（Sec. 4）**：鹅卵石模型（fi=wi=1,ni=0）下由 3-Partition 证双目标判定 NP 完全（Thm. 1）`[pdf:p8–p9]`，证无常数双目标近似（Thm. 2）`[pdf:p10–p11]`，给 p≥2 不可近似界（Thm. 3–4、Lem. 2）`[pdf:p11–p16]`。
- **方法与界（Sec. 5）**：提出 6 主算法及 3 变体。① 无界（4 配置）：ParSubtrees（Alg. 1–2）按子树权 Wi 降序拆树取最优（Lem. 3），并行以串行最优法处理 ≤p 棵极大子树、余部串行，O(n^2) 或 O(n(log n+p))，内存 ≤pMseq 紧（Lem. 4）、Cmax 紧 p-近似；ParSubtreesOptim 将全部分出子树贪心分给 p 核（无新界）`[pdf:p16–p19]`。ParInnerFirst（内节点优先、叶按最优后序）与 ParDeepestFirst（加权深优先、平局先内后序）为 O(n log n) 列表调度（Alg. 3），Cmax 具 (2−1/p)-近似但内存无界（Fig. 7–8）`[pdf:p19–p21]`。② 内存受限（5 配置）：先经 Sec. 5.3.1 加零时长叶消 ni 并归约化（逆变换保 Cmax 不变、M 不增）`[pdf:p22–p23]`；ParInnerFirstMemLimit 与 ParDeepestFirstMemLimit（Alg. 4）直启内节点，叶仅当 Mused+fc≤M 启（Optim 放宽至 InIN+0.5OutLF+InIdle+fc≤M），在 M≥同序串行峰值时保 ≤2M（Thm. 5），Cmax 为 p-近似（Lem. 5 证前者紧，后者未证紧）`[pdf:p23–p25]`；MemBookingInnerFirst（Alg. 5）依后序 PO 预算 Contrib[j]，O(n log n) 维护前缀和 R，在 M≥Mseq(PO) 时严格保 ≤M（Lem. 6、Thm. 6），Cmax 紧 p-近似（Lem. 7）`[pdf:p25–p29]`。
- **精确边界**：已验证 608 棵稀疏矩阵装配树（2000–10^6 节点、深 12–70000、最大度 2–175000）在 p∈{2,4,8,16,32} 的模拟调度 `[pdf:p29–p34]`。前置：入树纯串行任务（单任务占 1 核）、共享主存、忽略通信/带宽；受限法须无 ni 归约树且 M≥对应串行峰值 `[pdf:p7]` `[pdf:p22–p28]` `[pdf:p35]`。未涵盖/未报告：无真实硬件求解器实测，未报调度耗时、主机及编译器，未覆一般 DAG、分布式内存与单节点并行任务树 `[pdf:p29–p30]` `[pdf:p35]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：① 节点 i 内存：(∑_{j∈Ch(i)}fj)+ni+fi（完工释输入与 ni，留 fi 至父完）`[pdf:p7]`；② 下界（Lem. 1）：Cmax≥(1/p)∑wi，M·Cmax≥∑(ni+fi+∑fj)wi（鹅卵石：n/p,2n−1）`[pdf:p10]`；③ 不可近似（p≥2）：鹅卵石 αβ≥2p/(⌈log2 p⌉+2)（Thm. 3），α=1 时 β≥p−1（Thm. 4），一般 αβ≥p（Lem. 2）`[pdf:p11–p15]`；④ 归约树 Eq.(1)：fi≤inputs(i)=∑fj `[pdf:p22]`，先消 ni 后归约增幅 ≤p·max_i{0,fi−inputs(i)−ni} `[pdf:p23]`；⑤ 预订：非叶 Contrib[j]=min(inputs(j),fi−∑_{PO(j')>PO(j)}Contrib[j'])，叶取第二项，和为 fi `[pdf:p26]`；⑥ 装配树权：ni=η^2+2η(μ−1)，wi=(2/3)η^3+η^2(μ−1)+η(μ−1)^2，fi=(μ−1)^2 `[pdf:p30]`。
- **实验配置**：C 实现（二叉堆 PQ）与 Liu 串行最优法 `[pdf:p29]`。UF 库筛 76 个非二值/非图/对称方阵（行 2×10^4–2×10^6、行均非零元 ≥2.5、总非零元 ≤5×10^6、同组最大），经 MeTiS/amd 排序、symbfact 建树及 1/2/4/16（节点 >1.6×10^5）阶合并得 608 树，测 p=2–32 `[pdf:p29–p30]`。内存按原树最优串行内存、Cmax 按 max((1/p)∑wi,关键路径) 归一化；受限测试按最优后序 Mseq 设 B=xMseq，Fig. 12 仅绘成功率 >95% 点 `[pdf:p30]` `[pdf:p32]`。

**Table 1 精确值（608 树 × 5 档 p）** `[pdf:p30]`：

|Heuristic|Best mem|≤5% mem|Norm mem|Best Cmax|≤5% Cmax|Norm Cmax|
|---|---|---|---|---|---|---|
|ParSubtrees|81.1%|85.2%|2.34|0.2%|14.2%|1.40|
|ParSubtreesOptim|49.9%|65.6%|2.46|1.1%|19.1%|1.33|
|ParInnerFirst|19.1%|26.2%|3.79|37.2%|82.4%|1.07|
|ParDeepestFirst|3.0%|9.6%|4.13|95.7%|99.9%|1.04|

- **趋势与微差**：Fig. 10 除 76 离群树（CPM/Mulvey/QY/TSOPF，见 Fig. 11），离群树上两列表法内存达最优 100 倍 `[pdf:p31–p32]`。Fig. 12–13 示 B<2Mseq 仅 MemBookingInnerFirst 达 >95% 成功率且用满预算；2Mseq≤B<5Mseq（高 p 至 10Mseq）ParInnerFirstMemLimit 类最优；充裕时 ParDeepestFirstMemLimit 最优 `[pdf:p32–p34]`。微差：① Sec. 5 `[pdf:p16]` 误印 ParInnerFirst and ParSubtrees（实为 ParDeepestFirst `[pdf:p19–p21]`）；② Table 1 注称 best achieved makespan 而正文用经典下界 `[pdf:p30]`；③ Thm. 4 `[pdf:p13]` 关键路径 δ+k 与 `[pdf:p14]` 最优 Cmax=k+δ−1 差 1；④ Alg. 4 第 6 行 Done 为新就绪节点而第 9 行减 ∑_{j∈Done}inputs(j)（实指刚完成节点）`[pdf:p24]`。

## 3. 视觉与证据地图（逐页回查索引）

|页码|资产|直看要点|
|---|---|---|
|[pdf:p1]|封面|RR 8606(2014-10)/arXiv:1410.0329v1|
|[pdf:p2]|空白页|封面后衬页|
|[pdf:p3]|英文题名|机构/34页注/Abstract|
|[pdf:p4]|法文题名|Résumé/Mots-clés|
|[pdf:p5]|Sec.1|动机/入出树等价/MUMPS|
|[pdf:p6]|Sec.1–2|IPDPS13扩展/四贡献/综述|
|[pdf:p7]|Sec.2–3|节点内存公式/共享模型|
|[pdf:p8]|Fig.1/Thm.1|NP完全归约树/鹅卵石|
|[pdf:p9]|Thm.1证|3-Partition归约证明|
|[pdf:p10]|Lem.1/Thm.2|下界公式/无常数近似|
|[pdf:p11]|Fig.2/Thm.3|Thm.2树/αβ下界(取整)|
|[pdf:p12]|Fig.3/Thm.3|p=13梳链图与极限|
|[pdf:p13]|Fig.4/Thm.4|α=1下β≥p−1构造树|
|[pdf:p14]|Thm.4续|k公式与无重叠规约|
|[pdf:p15]|Thm.4/Lem.2|[k,k+1]内存/一般αβ≥p|
|[pdf:p16]|Fig.5/Alg.1|Lem.2树/误印/ParSubtrees|
|[pdf:p17]|Alg.2/Lem.3|SplitSubtrees(4/10/12行)|
|[pdf:p18]|Lem.3–4|复杂度与M≤pMseq前半|
|[pdf:p19]|Fig.6/5.2|紧反例/Optim/InnerFirst|
|[pdf:p20]|Alg.3/Fig.7|列表代码/InnerFirst反例|
|[pdf:p21]|Fig.8/5.2.2|长链反例/受限引言|
|[pdf:p22]|5.3.1/Eq.1|消ni/归约树定义与变换|
|[pdf:p23]|5.3.1/Thm.5|增幅界/逆变换/2M定理|
|[pdf:p24]|Alg.4/Thm.5|灰黑伪列表(6/9行)/完备|
|[pdf:p25]|Optim/Lem.5|放宽准入/紧p-近似/预订|
|[pdf:p26]|Fig.9/Contrib|最坏Cmax树/预订递推|
|[pdf:p27]|Alg.5/Lem.6|MemBooking代码/不死锁|
|[pdf:p28]|Thm.6证|严格M内完树反证|
|[pdf:p29]|Lem.7/6.1–2|R维护/C环境/UF筛|
|[pdf:p30]|6.2/Table 1|权值公式/608树/主表|
|[pdf:p31]|Fig.10–11|532常规与4类离群曲线|
|[pdf:p32]|6.3–6.4|100倍异常/受限口径|
|[pdf:p33]|Fig.12(横)|9配置预算-Cmax对数图|
|[pdf:p34]|Fig.13/Sec.7|5受限利用率与总结|
|[pdf:p35]|Sec.7/Ref.1–10|展望/致谢/前10文献|
|[pdf:p36]|Ref.11–22|Liu等与IPDPS 2013[19]|
|[pdf:p37]|封底|INRIA出版/ISSN 0249-6399|
