# Pure Tensor Program Rewriting via Access Patterns (Representation Pearl)

**作者**：Gus Henry Smith, Andrew Liu, Steven Lyubomirsky, Scott Davidson, Joseph McMahan, Michael Taylor, Luis Ceze, Zachary Tatlock
**出处**：Proceedings of the 5th ACM SIGPLAN International Symposium on Machine Programming (MAPS ’21), June 21, 2021, Virtual, Canada（PDF 含 arXiv:2105.09377v1 [cs.PL] 19 May 2021 水印，正文为 MAPS ’21 会议版）
**年份**：2021
**DOI**：10.1145/3460945.3464953
**Zotero key**：ED5BJCGQ
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
ML 与 HPC 硬件加速器映射依赖布局变换与模式匹配，但现有张量 IR 存在抽象失配：纯 IR（如 Relay）偏高层、不暴露底层布局；低级 IR 为支持内存推理通常有副作用，阻碍项重写 [pdf:p1–p2 Sec. 1]。若用无绑定纯函数式组合子表达高维张量算子，易因按维特化（如 `cartProd2D`、`mapAt2`）引发规则与代码膨胀；若引入 lambda、闭包或索引记号，变量绑定又会导致等式饱和引擎（如 `egg`）上下文分析复杂与搜索空间爆炸 [pdf:p3–p4 Sec. 3.1–3.2]。

### 方法机制
本文提出纯、无绑定、秩多态的张量 IR **Glenside**（开源于 `https://github.com/gussmith23/glenside`），以**访问模式（access pattern）**为核心抽象，支持在 `egg` 中通过等式饱和自动发现底层布局与硬件映射变换 [pdf:p1–p3 Sec. 1, Sec. 2.3]：

1. **访问模式**：用二元组 $(S_A, S_C)$ 刻画形状为 $S_A \mathbin{++} S_C$ 的张量，分别表示**访问（迭代）维度** $S_A$ 与**计算维度** $S_C$，语法 `(access T n_A)` 按 $|S_A|=n_A$ 切分 [pdf:p1 Fig. 1] [pdf:p4 Sec. 4.1]。
2. **变换器（Transformers）**：纯视图/布局重排原语，含 `access`、`transpose`、`cartProd`、`windows`、`slice`、`squeeze`、`flatten`、`reshape`、`pair` 及案例使用的 `concat` [pdf:p4–p5 Sec. 4.2, Table 1] [pdf:p8 Fig. 6–7]。
3. **算子（Operators）**：仅在 `(compute f A)` 中对 $S_C$ 执行计算，保持 $S_A$ 不变，含 `reduceSum`、`reduceMax`、`dotProd` [pdf:p4–p5 Sec. 4.3, Table 2]。
4. **等式饱和重写**：组合保等式的**探索性重写**（`flatten`/`reshape` 或 `slice`/`concat`）与**上浮交换律规则**，配合脉动阵列映射规则，在无相序问题下自动涌现 `im2col` 与矩阵乘法分块 [pdf:p6–p8 Sec. 5.2–5.4, Fig. 3–7]。

### 精确边界条件
- **已验证范围**：① `conv2d`、`matMul`、`maxPool` 的 Glenside 表示 [pdf:p5–p6 Fig. 2]；② 单条规则将 `matMul` 映射至权重固定型 `systolicArray` [pdf:p6–p7 Fig. 3]；③ `egg` 中 3 条通用规则自动由 `conv2d` 发现 `im2col` 并衔接脉动阵列 [pdf:p7 Fig. 4–5]；④ 5 条通用规则将 $32\times 32$ `matMul` 分块为 8 个 $16\times 16$ `matMul` [pdf:p8 Fig. 6–7]。
- **显式前置条件**：脉动阵列规则要求激活为 `((?batch),(?rows))`、权重为 `((?cols),(?rows))`，且权重整体一次读取（`(access ... 0)`）并转置存储 [pdf:p6–p7 Fig. 3]；分块案例假设对每个可用维度精确对半切分且所有维度为 2 的幂次 [pdf:p8 Sec. 5.4]；`reshape` 要求访问与计算维元素积各自守恒，`squeeze` 要求 $a_d=1$ [pdf:p5 Table 1]。
- **本文未涵盖或未报告**：未报告端到端代码生成、真实硬件/仿真性能（时延、吞吐量、能耗、加速比）及与 TVM/Halide/MLIR 的实测对比；未报告 `egg` 饱和耗时、e-graph 规模、代价函数与提取策略；未涉及其他加速器架构或完整模型级编译（含内存分配与控制流）；Table 1 未单列 `concat` [pdf:p1–p9 全文]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与语义
- **访问模式与计算规则** [pdf:p4–p5 Sec. 4.1, 4.3]：张量形状 $S_A \mathbin{++} S_C$；对形状 $((s_0,\dots,s_{m-1}),(s_m,\dots,s_n))$ 施加 $f:(s_m,\dots,s_n)\to(s'_{m'},\dots,s'_{n'})$，`(compute f A)` 输出 $((s_0,\dots,s_{m-1}),(s'_{m'},\dots,s'_{n'}))$。
- **2D 卷积** [pdf:p5 Sec. 5.1]：$\mathrm{out}[n,o,x,y]=\sum_{dx,dy,c}(A[n,c,S[0]\cdot x+dx,S[1]\cdot y+dy]\cdot W[o,c,dx,dy])$。
- **最大池化** [pdf:p6 Sec. 5.1]：$\mathrm{out}[n,c,x,y]=\max_{dx,dy}(\mathrm{activations}[n,c,\mathrm{strides}[0]\cdot x+dx,\mathrm{strides}[1]\cdot y+dy])$。
- **滑窗维度** [pdf:p5 Table 1]：$b'_i=\lceil(b_i-(k_i-1))/s_i\rceil$（输入窗形状记 $(w_0,\dots,w_n)$，步长 $(s_0,\dots,s_n)$）。

### Glenside 核心原语（Table 1 & Table 2）
| 类型 | 名称 | 输入 / 签名 | 输出形状 / 语义 | 源页 |
|---|---|---|---|---|
| 变换器 | `access` | $((a_0,\dots),(\dots,a_n)),\,i\ge 0$ | $((a_0,\dots,a_{i-1}),(a_i,\dots,a_n))$ | [pdf:p5 Table 1] |
| 变换器 | `transpose` | $((a_0,\dots),(\dots,a_n))$, 排列 $\ell$ | $((a_{\ell_0},\dots),(\dots,a_{\ell_n}))$ | [pdf:p5 Table 1] |
| 变换器 | `cartProd` | $((a_0,\dots,a_n),(c_0,\dots,c_p))$, $((b_0,\dots,b_m),(c_0,\dots,c_p))$ | $((a_0,\dots,a_n,b_0,\dots,b_m),(2,c_0,\dots,c_p))$ | [pdf:p5 Table 1] |
| 变换器 | `windows` | $((a_0,\dots,a_m),(b_0,\dots,b_n))$, 窗 $(w_0,\dots,w_n)$, 步长 $(s_0,\dots,s_n)$ | $((a_0,\dots,a_m,b'_0,\dots,b'_n),(w_0,\dots,w_n))$ | [pdf:p5 Table 1] |
| 变换器 | `slice` | $((a_0,\dots),(\dots,a_n))$, 维 $d$, 界 $[l,h)$ | 同维数，仅 $a'_d=h-l$ | [pdf:p5 Table 1] |
| 变换器 | `squeeze` | $((a_0,\dots),(\dots,a_n))$, 索引 $d$ ($a_d=1$) | 移除 $a_d$ | [pdf:p5 Table 1] |
| 变换器 | `flatten` | $((a_0,\dots,a_m),(b_0,\dots,b_n))$ | $((a_0\cdots a_m),(b_0\cdots b_n))$ | [pdf:p5 Table 1] |
| 变换器 | `reshape` | $((a_0,\dots,a_m),(b_0,\dots,b_n))$, 目标 $((c_0,\dots,c_p),(d_0,\dots,d_q))$ | 目标形状（两段元素积各自相等） | [pdf:p5 Table 1] |
| 变换器 | `pair` | 两个同形 $((a_0,\dots),(\dots,a_n))$ | $((a_0,\dots),(2,\dots,a_n))$ | [pdf:p5 Table 1] |
| 算子 | `reduceSum` / `reduceMax` | $(\dots)\to()$ | 计算维元素求和 / 最大值 | [pdf:p5 Table 2] |
| 算子 | `dotProd` | $(t,s_0,\dots,s_n)\to()$ | 逐元素相乘后求和 | [pdf:p5 Table 2] |

### 案例研究配置与重写汇总（无硬件性能基准表）
本文为 Representation Pearl，以 `egg` 中的 4 个案例作功能性验证，未报告定量基准指标 [pdf:p1 Title] [pdf:p5–p8 Sec. 5]：

| 案例 | 起始输入形状 | 规则构成 | 目标产物 | 源页 |
|---|---|---|---|---|
| 核函数表示（5.1） | `conv2d` 激活 $((N),(C,H,W))$、权重 $((O),(C,K_h,K_w))$；`matMul` $((M),(N)),((N),(O))$；`maxPool` $((N,C),(H,W))$ | 0 条重写 | 输出 $((N,O,H',W'),())$、$((M,O),())$、$((N,C,H',W'),())$ | [pdf:p5–p6 Fig. 2] |
| 脉动阵列映射（5.2） | `(compute dotProd (cartProd ?a0 ?a1))` | 1 条带形状条件映射规则 | `(systolicArray ?rows ?cols ?a0 (access (transpose ?a1 (list 1 0)) 0))` | [pdf:p6–p7 Fig. 3] |
| 自动 `im2col`（5.3） | `conv2d` 滑窗与权重访问模式 | 3 条规则（1 条 `flatten`/`reshape` 探索 + 2 条 `reshape` 上浮）+ 脉动规则 | 展平为 $((N\cdot 1\cdot H'\cdot W'),(C\cdot K_h\cdot K_w))$ 与 $((O),(C\cdot K_h\cdot K_w))$ 后映射 | [pdf:p7 Fig. 4–5] |
| 自动分块（5.4） | $(32,32)$ `matMul`（文注脉动阵列常为 $16\times 16$ 至 $256\times 256$） | 5 条规则（1 条 `slice`/`concat` 探索 + 4 条 `concat` 上浮与 `reduceSum`/`pair`） | 8 个 $16\times 16$ `matMul` 归约拼接（Fig. 7 展示 2 个） | [pdf:p8 Fig. 6–7] |

### 原稿口径与符号微差注记
- 首页 ACM Reference Format 中 `Scott Davidson,, Joseph McMahan` 含多余逗号 [pdf:p1]。
- Table 1 `transpose` 行写 $\ell$ 为 `(0,...,n-1)` 置换但下标至 $a_n$；`windows` 行输入窗记 $w_i$ 而公式写作 $k_i$ [pdf:p5 Table 1]。
- 第 5 页正文将 `matMul` 最终形状写作 `((M, N), ())`，而同页前句及 Fig. 2b 为 `((M, O), ())` [pdf:p5 Sec. 4.3] [pdf:p6 Fig. 2b]。
- Sec. 4.1 称 $S_C$ 为 compute dimensions，Fig. 6 条件中写作 `shape dimension`；Fig. 7 第二个子块对 `activations` 与 `weights` 均写作先沿维 0 切 `[16,32)` 再沿维 1 切 `[0,16)` [pdf:p4 Sec. 4.1] [pdf:p8 Fig. 6–7]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与视觉/证据资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名/作者/Abstract、**Fig. 1**、Sec. 1 | 元信息、arXiv 水印、同一 3D 张量 4 种访问模式示意图（(a)–(d)）与引言 | 核对题录或直观理解访问模式 |
| [pdf:p2] | Sec. 1（续）、贡献列表、Sec. 2.1–2.2 | 纯/低级 IR 失配、开源地址、ML 加速器与 Halide/TVM/LIFT/TACO 背景 | 核对贡献声称与相关编译器定位 |
| [pdf:p3] | Sec. 2.2（续）、Sec. 2.3、Sec. 3.1–3.2 | 多面体对比、项重写与 `egg`、纯函数式 `matMul` 演进与 4 条等式规则 | 核对无绑定组合子的维度膨胀痛点 |
| [pdf:p4] | Sec. 3.2（续）、Sec. 4.1–4.3 | Lambda/索引记号绑定痛点、访问模式定义 $(S_A,S_C)$ 与基本变换/算子 | 核对规避变量绑定的依据与语法 |
| [pdf:p5] | **Table 1**、**Table 2**、Sec. 4.3、Sec. 5.1 | 9 个变换器与 3 个算子签名表、`conv2d` 数学公式 | 查证变换器形状约束与窗口公式 |
| [pdf:p6] | **Fig. 2(a)(b)(c)**、**Fig. 3**、Sec. 5.1–5.2 | 三类 ML 核函数完整 Glenside 代码、最大池化公式、脉动阵列映射规则 | 核对完整 IR 写法与脉动阵列条件 |
| [pdf:p7] | **Fig. 4**、**Fig. 5**、Sec. 5.2–5.3 | `im2col` 3 条通用重写规则及 `reshape` 上浮后的 `conv2d` 中间态 IR | 核验探索性重写如何涌现 `im2col` |
| [pdf:p8] | **Fig. 6**、**Fig. 7**、Sec. 5.4、Sec. 6 | 分块 5 条重写规则、$32\times 32\to 16\times 16$ 局部代码与全文结论 | 核对分块前置假设与 Fig. 7 细节 |
| [pdf:p9] | Acknowledgments、References [1]–[22] | DARPA RTML/ADA/CRISP 资助、致谢及前 22 条文献 | 查证资助背景或前 22 篇引文 |
| [pdf:p10] | References [23]–[46]、Broader Impact | 第 23–46 条文献（含 `egg` [42]、Relay [33]）与社会影响声明前半段 | 追溯等式饱和相关文献 |
| [pdf:p11] | Broader Impact Statement（续） | 硬件淘汰电子垃圾、定制芯片环境影响类比 [29] 与垄断隐私讨论 [46] | 核对社会影响讨论原文 |
