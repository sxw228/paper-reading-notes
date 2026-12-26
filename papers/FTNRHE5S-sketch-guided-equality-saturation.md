# Sketch-Guided Equality Saturation: Scaling Equality Saturation to Complex Optimizations of Functional Programs

**作者**：Thomas Kœhler, Phil Trinder, Michel Steuwer
**出处**：arXiv preprint arXiv:2111.13040v2 [cs.PL]
**年份**：2022
**DOI**：未报告
**Zotero key**：FTNRHE5S
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：25 页）

> **使用边界声明**：本卡仅索引论文事实与证据，不包含对标评价或审稿批判；课题对比与审稿判断须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
函数式数组语言（Lift、Rise）通过保语义项重写优化代码，但面临阶段排序难题，贪心降代价易陷局部最优 [pdf:p1 Sec. 1]。手动重写策略（Elevate）虽编译快（<1s），却需编排数千至数万步重写，开发耗费 2–5 人周，且高度特化（43 行 `reorder` 含 8 个内部策略却仅适应该例）[pdf:p4–p5 Sec. 2.2]。自动等价饱和（egg）在函数式语言上面临双瓶颈：① 朴素 $\lambda$ 编码（显式替换 + 具名变量）引入中间替换步与 $\alpha$-等价项导致图膨胀；② 结合律/交换律或新绑定生成引发广度优先搜索指数爆炸 [pdf:p1–p3 Sec. 1]、[pdf:p7 Sec. 2.3]。

### 方法机制
沿“重写引导”与“高效 $\lambda$ 编码”双轴扩展，落地于受 egg 启发的 Scala 实现 Risegg [pdf:p2 Fig. 1]、[pdf:p12 Sec. 4]：
1. **草图引导等价饱和（SGES）**：将单次搜索拆为 $N+1$ 次顺序等价饱和（$N$ 个中间草图引导 + 1 个目标草图，各配代价 `cost_i` 与规则集 `rules_i`）[pdf:p10 Fig. 7]。草图以 4 构造子声明式语言 SketchBasic（`?`、$F(S,..,S)$、`contains(S)`、$S\vee S$，可加类型草图 $s::pt$）描述目标循环/算子形态，省略数组重塑细节 [pdf:p8–p10 Sec. 3.1–3.2]。每步先破坏性规范化（矩阵乘法用 $\beta\eta$ 范式），在新空 e-graph 中累加应用 `rules_i`，首次满足草图即停，由记忆化递归与 e-class analysis 实现的 `extract` 按单调局部代价提取最优项送入下步 [pdf:p10–p11 Listing 6]。
2. **多态类型 $\lambda$ 演算高效编码**：① **提取式替换**：$\beta$-归约时不建显式替换节点，从 e-class $b,e$ 各提取一项做标准替换再插回，靠迭代覆盖、同余不变式及后续重写弥补近似 [pdf:p12–p13 Sec. 4.1]；② **De Bruijn 索引与提取式移位**：无名索引借同余不变式消除 $\alpha$-等价重复，跨层移位 $\varphi$ 亦采用提取式，规避组合子结合律爆炸与 $O(n^3)$ 膨胀 [pdf:p13–p14 Sec. 4.2]；③ **新鲜性谓词近似**：$\eta$-归约用 $\forall t\in f$ 判定自由变量（e-class analysis 实现），不拆分 e-class [pdf:p14–p15 Sec. 4.3]；④ **单态类型嵌入与规则编译**：每个 e-class 绑定具体单态类型并 hash-consing；具名部分类型规则经类型推导编译为内部索引规则 [pdf:p15–p16 Sec. 4.4–4.5]。

### 精确边界条件
- **已验证范围**：① 无类型原型 `egg-rise` 上 3 个重写目标的 4 种 $\lambda$ 编码消融 [pdf:p17–p19 Sec. 5.1]；② 完整 Rise（Risegg）上对应 TVM 手册与 Hagedorn et al. [2020] 的 7 项矩阵乘法优化，生成 C 代码模变量名等价于 Elevate 版 [pdf:p19–p22 Sec. 5.2]。
- **显式前置条件**：须人工提供草图序列、规则子集 `rules_i`（全规则跑 `blocking` 慢约 25×）与单调局部代价 `cost_i`，可达空间为 $R(s)\cap EQ(t,rules)$ [pdf:p9 Sec. 3.2]、[pdf:p21–p22 Sec. 5.2]；提取式替换/移位与全称新鲜性谓词均为不完备近似，De Bruijn 索引不跨不同外层 $\lambda$ 深度共享子项（如 $f(\lambda x.f)=\%0(\lambda.\%1)$）[pdf:p13–p15 Sec. 4.1–4.3]；Risegg 未用规则调度器（作者指出 egg `BackoffScheduler` 对依赖爆炸规则的 Rise 优化常起反作用）[pdf:p23 Sec. 6]。
- **本文未涵盖或未报告**：未实测生成 C 代码的硬件运行性能（仅以代码等价承接既有 TVM 对标）[pdf:p19 Sec. 5.2]；未测矩阵乘法与二项滤波器外的大型应用；未解决规则集自动选取或草图合成 [pdf:p23 Sec. 7]；未单列 Elevate 实测时间/内存表，未单独消融类型嵌入与 hash-consing；OOM 失败项的规则数与图规模原文未报告 [pdf:p18 Table 2]、[pdf:p20 Table 3]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **SketchBasic 语法语义**（$T$ 为全部项）[pdf:p9 Fig. 6]：$S::=? \mid F(S,..,S) \mid \text{contains}(S) \mid S\vee S$；$R(?)=T$，$R(F(s_1,..,s_n))=\{F(t_1,..,t_n)\mid t_i\in R(s_i)\}$，$R(\text{contains}(s))=R(s)\cup\{F(t_1,..,t_n)\mid \exists t_i\in R(\text{contains}(s))\}$，$R(s_1\vee s_2)=R(s_1)\cup R(s_2)$，$R(s::pt)=R(s)\cap R(pt)$。
- **草图提取 $E(c,s,g)$**（局部单调代价 $c$，返回 e-class 到 `Option[(k,t)]`）[pdf:p11 Sec. 3.4]：① `?` 用 e-class analysis（$make$ 算 $c$，$merge$ 取小 $k$）；② $F(s_1,..,s_n)$ 逐子查 $E(c,s_i,g)[e_i]$；③ `contains(s2)` 以 $E(c,s_2,g)$ 初始化，$make$ 对含 $d_j$ 其余取 $E(c,?,g)[e_i]$ 的组合 `foldl merge None`；④ $s_1\vee s_2$ 直接 `merge`。
- **$\lambda$ 编码与规则编译**：$\lambda x.e$、$e_1 e_2$、$x$ 编为 `lam x`、`app`、`var x` [pdf:p12 Table 1]；$\eta$-归约编译为 $(\lambda.f(\%0 : t_0)):t_0\to t_1\mapsto(\varphi_1^{-1}f):t_0\to t_1$，$\eta$-抽象引入移位 $\varphi_0^1 f$ 与索引 `%0` [pdf:p16 Sec. 4.5]；二项核 $[1,2,1]^T\times[1,2,1]$ [pdf:p18 Sec. 5.1]。

### 实验配置
- **Sec.5.1**：`egg-rise` 无类型原型，Ryzen 5 PRO 2500U、限 2 GB RAM；egg 计时（OOM 回退 GNU `time`），内存用 GNU `time`；3 目标：`reduction`（$\beta/\eta$）、`fission`（+fusion/fission）、`binomial`（+6 规则，Elevate 曾编排 30 条含 17 次 $\eta/\beta$）[pdf:p17–p18 Sec. 5.1]。
- **Sec.5.2**：Scala 版 Risegg（`shine` 仓库 `sges` 分支），`System.nanoTime()` 计时、Java `Runtime` 采样堆；SGES/Elevate 用 Ryzen 5 PRO 2500U（JVM 4 GB），无引导用 Xeon E5-2640 v2（JVM 60 GB）；首获目标草图即停，代价为加权项大小；规则数：`split` 8、`reorder` 9、`store` 4、`lower` 10（含 `map-fusion`、6 向量化、1 展开、1 并行）[pdf:p19 Sec. 5.2]、[pdf:p21–p22 Sec. 5.2]。

### 核心量化表

**表 1：$\lambda$ 编码消融（源 Table 2；`—` 原表 OOM 留空）[pdf:p18 Table 2]**

|Ext|dB|goal|ok|time|RAM|rules|nodes|cls|
|:-:|:-:|:-|:-:|:-:|:-:|:-:|:-:|:-:|
|✗|✗|reduction|✓|0.02s|3 MB|0.5K|0.5K|0.1K|
|✗|✗|fission|✗|16s|>2000 MB|—|—|—|
|✗|✗|binomial|✗|15s|>2000 MB|—|—|—|
|✗|✓|reduction|✓|0.2s|35 MB|28K*|53K|25K|
|✗|✓|fission|✓|0.3s|36 MB|39K|21K|10K|
|✗|✓|binomial|✗|30s|>2000 MB|—|—|—|
|✓|✗|reduction|✓|0.004s|3 MB|0.1K|0.3K|0.2K|
|✓|✗|fission|✓|0.006s|3 MB|0.2K|1K|0.7K|
|✓|✗|binomial|✗|20s|>2000 MB|—|—|—|
|✓|✓|reduction|✓|0.002s|3 MB|0.1K|0.2K|0.1K|
|✓|✓|fission|✓|0.006s|3 MB|0.6K|0.6K|0.3K|
|✓|✓|binomial|✓|0.1s|8 MB|5K|3K|1K|

*注：p018 正文将 `(✗,✓)` `reduction` 规则写作 `25K`，Table 2 实为 `28K` [pdf:p18 Table 2]。*

**表 2：7 项矩阵乘法优化对比（`—` 为 OOM 留空或 Table 5 未单列）[pdf:p20 Table 3–4]、[pdf:p22 Table 5]**

|goal|Unguided(ok,t,RAM,r,n,c)|G|SGES(全✓:t,RAM,r,n,c)|guides→goal|草图,程序|
|:-|:-|:-:|:-|:-|:-:|
|baseline|✓,0.5s,0.02GB,2,51,49|0|0.5s,0.02GB,2,51,49|—|—|
|blocking|✓,>1h,35GB,5M,4M,2M|1|7s,0.3GB,11K,11K,7K|split→reorder1|7,90|
|vectorization|✗,>1h,>60GB,—|2|7s,0.4GB,11K,11K,7K|split+reorder1→lower1|7,124|
|loop-perm|✗,>1h,>60GB,—|2|4s,0.3GB,6K,10K,7K|split+reorder2→lower2|7,104|
|array-packing|✗,35mn,>60GB,—|3|5s,0.4GB,9K,10K,7K|split+reorder2+store→lower3|7-12,121|
|cache-blocks|✗,35mn,>60GB,—|3|5s,0.5GB,9K,10K,7K|split+reorder2+store→lower4|7-12,121|
|parallel|✗,35mn,>60GB,—|3|5s,0.4GB,9K,10K,7K|split+reorder2+store→lower5|7-12,121|

*注：Table 4 标题与 p020 上段称内存“<0.5 GB”、图规模“≤10⁴（少 2 数量级）”，表内 `cache-blocks` 为 `0.5 GB`、`blocking`/`vectorization` e-nodes 为 `11K`（同页下段称 ≤11K、少 3 数量级，摘要/结论称 <1 GB）；4 草图总大小最大 38，省去约 90% 细节（不计 $\lambda$ 应用）[pdf:p20–p22 Sec. 5.2]。*

## 3. 视觉与证据地图（逐页回查索引）

|页|章节与资产|内容与直看场景|
|:-:|:-|:-|
|[pdf:p1]|首页,Sec.1|arXiv:2111.13040v2 [cs.PL] 3 Jun 2022；核对版本与主张|
|[pdf:p2]|Sec.1,Fig.1|重写引导与 $\lambda$ 编码双轴图；把握全文架构|
|[pdf:p3]|Sec.1,Sec.2.1|三项贡献与 Rise 数组原语；查背景口径|
|[pdf:p4]|Sec.2.1–2.2,Fig.2,List.1|矩阵乘法分块代码/循环图与 Elevate 策略|
|[pdf:p5]|Sec.2.2–2.3,式(A)(B)(1)–(3)|Elevate 2–5 人周/43 行 `reorder` 及融合例|
|[pdf:p6]|Sec.2.3,Fig.3(a)–(d)|e-graph 四步累加生长图（红标新增）|
|[pdf:p7]|Sec.2.3,Fig.4–5,`make`/`merge`|同余合并图与 e-class 分析最小尺寸标注|
|[pdf:p8]|Sec.3–3.1,List.2–4|`baseline`、`blocking`、`split` 草图与循环对照|
|[pdf:p9]|Sec.3.1–3.2,Fig.6|SketchBasic 语法语义 $R(\cdot)$ 与类型草图|
|[pdf:p10]|Sec.3.2–3.3,List.5–6,Fig.7–8|草图抽象、SGES 流水线、伪代码与单步红标图|
|[pdf:p11]|Sec.3.3–3.4,Case 1–4|$\beta\eta$ 规范化与 $E(c,s,g)$ 四分支提取公式|
|[pdf:p12]|Sec.4–4.1,Tab.1,Fig.9|$\lambda$ 编码表、4 核心规则与显式替换规则|
|[pdf:p13]|Sec.4.1–4.2,Fig.10|提取替换近似图（正文误写 `id x`，图实缺 `id y`）|
|[pdf:p14]|Sec.4.2–4.3,组合子规则|De Bruijn 移位、组合子 $O(n^3)$ 弊端与新鲜性|
|[pdf:p15]|Sec.4.3–4.5,Fig.11|$\eta$ 全称谓词反例图、单态类型与 hash-consing|
|[pdf:p16]|Sec.4.5,Sec.5,Fig.12|$\eta$ 规则 De Bruijn 编译例与评估路线图|
|[pdf:p17]|Sec.5.1,Fig.13–14|编码消融配置及 `reduction`、`fission` 目标代码|
|[pdf:p18]|Sec.5.1,Fig.15,Tab.2|`binomial` 分离代码/核式与编码主表（`25K`/`28K` 差）|
|[pdf:p19]|Sec.5.1–5.2|Risegg 双平台配置与 C 等价验证口径|
|[pdf:p20]|Sec.5.2,Tab.3–4|7 项矩阵乘法无引导 vs 引导主结果表与注记|
|[pdf:p21]|Sec.5.2,Fig.16(a)–(d)|`blocking`、`parallel` 迭代曲线与规则规模|
|[pdf:p22]|Sec.5.2,Tab.5,Sec.6|6 项优化草图分解尺寸表与相关工作|
|[pdf:p23]|Sec.6–7|与 egg、`BackoffScheduler` 对比、结论与未来工作|
|[pdf:p24]|References|文献 A–M（Adams, Chen, Hagedorn, Koehler 等）|
|[pdf:p25]|References|文献 M–Z（Nandi, Smith, Steuwer, Willsey 等）|
