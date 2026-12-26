# SEER: Super-Optimization Explorer for HLS using E-graph Rewriting with MLIR

**作者**：Jianyi Cheng, Samuel Coward, Lorenzo Chelini, Rafael Barbalho, Theo Drane
**出处**：arXiv 预印本（arXiv:2308.07654v1 [cs.PL]，2023-08-15；对应后续会议版 DOI 10.1145/3620665.3640392）
**年份**：2023
**DOI**：10.1145/3620665.3640392
**Zotero key**：NIXIUIRE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
现有 HLS 工具对输入程序套用固定 Pass 序列，面临阶段排序（phase-ordering）问题 [pdf:p1 Sec. 1] [pdf:p3 Sec. 3.1]：高层控制通路（循环融合、if 转换）与底层数据通路优化相互干扰，局部次优变换可导向全局最优；且源码级难以评估综合指标，常规探索需反复调用下游工具 [pdf:p1–p2 Sec. 1–2]。三循环融合例中，`loop_1` 与 `loop_3` 存在数组 `x` 依赖，仅能二选一与 `loop_2` 融合，最优解取决于下游变换后函数 `f`、`h` 的延迟 [pdf:p2 Fig. 2, Table 1]。

### 方法机制
SEER 是源码到源码的 HLS 超优化工具链，用等价图（e-graph）并行探索多粒度等价程序与 Pass 排序 [pdf:p1–p2 Sec. 1] [pdf:p4 Fig. 5]：
1. **十步流程与 SeerLang**：① 用 Polygeist（及扩展 SystemC 子集 Pass）将 C、C++ 或 SystemC 转为 MLIR `affine` 或 `scf`；② SEER 前端转为 S 表达式语言 SeerLang（支持 `affine`、`scf`、`memref`、`arith` 子集，用 `seq` 显式编码访存序）；③ 在 `egg` 建初始 e-graph；④–⑥ 经 e-matching、合法性校验与 union 扩展；⑦ 按两阶段硬件代价提取最优表示；⑧–⑨ 经 SEER 后端转回 MLIR 并用扩展 `emitC` 输出 SystemC；⑩ 用 `egg` 证明生成与 Synopsys VC Formal 做 SystemC 级翻译验证 [pdf:p4–p5 Sec. 4.1–4.2] [pdf:p9 Sec. 4.7]。
2. **多粒度重写**：内部规则在 `egg` 中执行（含 106 条复用自 ROVER、依赖符号与位宽的数据通路与门级规则，及 `seq` 结合律）；外部规则以动态重写封装 10 个 MLIR 控制流 Pass，二者交替迭代 [pdf:p6 Sec. 4.3–4.4, Table 2]。控制流 Pass 含循环完全展开、融合、交换、展平、循环完美化、if 转换、扩展冗余读写消除（memory forward），以及定制的 if 相关性合并、只读访存外提（memory reuse）与控制流多路复用共享 [pdf:p6 Sec. 4.3]。
3. **跨等价表示分析增益**：利用 e-graph 保留多形态，在多面体分析前用分析友好代价提取仿射索引（`(i<<1)+i` 转 `3*i`），融合后再按硬件代价提取回移位加；还可从未展开循环提取分支体相同等不变量，赋能展开后 if 合并 [pdf:p7–p8 Sec. 4.5, Fig. 8–9]。
4. **两阶段提取**：默认全部循环流水线化，仅对初始程序调用一次 HLS 调度，再解析近似新循环约束，先贪心最小化控制流延迟得子集 $E'$；再在 $E'$ 中用 ROVER 位宽门数面积代价，由 Coin-Or CBC 求解 ILP 最小化数据通路面积 [pdf:p8–p9 Sec. 4.6]。

### 精确边界条件
- **已验证范围**：在 Cadence Stratus HLS 22.02（内置 45 nm ASIC 库）评测 9 个低层核（`seq_loops`、Intel 片段 `byte_enable_calc`、7 个 MachSuite 基准），对比 Stratus HLS、ROVER 与 Intel 专家手工版（仅 `byte_enable_calc`）[pdf:p9–p11 Sec. 5]。
- **显式前置条件**：输入须可转为 MLIR `affine` 或 `scf`（SystemC 仅子集）；任意两访存保守假设有依赖并以 `seq` 串联；默认全循环流水线化、静态调度常数 $(P, l)$ 且单端口 BRAM；默认关闭多因子部分展开（仅完全展开，部分展开可选）并限制门级规则数 [pdf:p4–p6 Sec. 4.1–4.3] [pdf:p8–p9 Sec. 4.6]。
- **本文未涵盖或未报告**：未在 FPGA HLS 评测，未与 ScaleHLS、POLSCA 实测对比 [pdf:p9 Sec. 5]；代价函数不含功耗，致短循环（如 `sort (radix)`）功耗大增 [pdf:p11 Sec. 5.3]；未报告 VC Formal 通过率与耗时、e-graph 迭代上限、宿主机配置及大规模应用评估 [pdf:p9 Sec. 4.7] [pdf:p11 Sec. 5–6]。注：源 PDF 为 arXiv 预印本，首页题名含 `with MLIR` [pdf:p1]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
1. **问题形式化** [pdf:p3 Sec. 2]：设 $P$ 为 Pass 集，$P^{\mathbb{N}}$ 为全部 Pass 序列，$R$ 为等价程序集。固定序列 $t\in P^{\mathbb{N}}$ 仅得 $R'\subseteq R$；SEER 并行探索 $P^{\mathbb{N}}$ 得 $R''$（$R'\subseteq R''\subseteq R$）并定制 $t'\in P^{\mathbb{N}}$。
2. **流水线循环延迟与变换近似** [pdf:p8–p9 Sec. 4.6, Eq. (1)]：$L=(N-1)\times P+l$，其中 $P$ 为启动间隔（II），$l$ 为迭代延迟，$N$ 为迭代次数，$A$ 为访存集，$M(A)$ 为单数组最大访存数（单端口 BRAM）。近似规则：循环融合（p008 记下标 $1,2$，p009 混用 $0,1$ 与 $1,2$，照录）$l'=\max(l_0,l_1), N'=\max(N_0,N_1), A'=A_0\cup A_1, P'=\max(P_1,P_2,M(A'))$；完美嵌套展平 $(P_{\text{in}},l_{\text{in}},N_{\text{in}}N_{\text{out}},A_{\text{in}})$；完全展开 $(1,N\times l,1,N\times A)$ [pdf:p8–p9 Sec. 4.6]。
3. **两阶段提取** [pdf:p9 Sec. 4.6, Eq. (2)–(4)]：控制流阶段对循环节点赋 $L(n)=(N_n-1)P_n+l_n$（其余为 0），贪心求 $\min_{e\in E}\sum_{n\in e}L(n)$ 得同控制流子集 $E'$；数据通路阶段用 Coin-Or CBC 求解 ILP $\min_{e\in E'}\sum_{n\in e}A(n)$（$A(n)$ 为位宽相关门数面积）[pdf:p9 Sec. 4.6]。

### 实验配置
Cadence Stratus HLS v22.02 + 内置 45 nm ASIC 库；总周期取协同仿真，面积与功耗取 Post & Route 报告；各方案采用相同 Stratus 配置（假设无硬件背景）[pdf:p9 Sec. 5]。对比 Baseline（默认 Stratus）、ROVER（`SEER (D)`）、仅控制流 `SEER (C)`、联合 SEER、Intel 专家手工 Manual 及 `SEER (Manual)` [pdf:p9–p10 Sec. 5, Table 3]。

### 核心量化表

**表 2A：`byte_enable_calc` 消融与专家手工对比**（CP 关键路径，ET 执行时间，PPA 性能功耗面积乘积）[pdf:p10 Table 3]

| 方案 | Area ($\mu\text{m}^2$) | Cycles | CP (ns) | ET (ns) | Power (mW) | PPA ($\text{yW}\cdot\text{m}^2\cdot\text{s}$) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 1.94 | 119 | 0.976 | 116 | 0.49 | 110 |
| SEER (D) | 1.94 | 119 | 0.976 | 116 | 0.49 | 110 |
| SEER (C) | 1.44 | 81 | 1.09 | 87.9 | 0.475 | 60.4 |
| SEER | 1.36 | 29 | 0.831 | 24.1 | 0.51 | 16.7 |
| Manual | 1.33 | 42 | 0.831 | 34.9 | 0.552 | 25.6 |
| SEER (Manual) | 1.44 | 34 | 0.976 | 33.2 | 0.44 | 20.8 |

*注*：正文称 `SEER (Manual)` 推进了性能与面积极限 [pdf:p10 Sec. 5.2]，但表 3 显示其面积（1.44）高于 `Manual`（1.33），Cycles、ET、Power、PPA 更优 [pdf:p10 Table 3]。

**表 2B：全基准 ASIC 综合与搜索开销**（合并 Table 4 与 5；Area $\mu\text{m}^2$，Cyc $\times 10^3$，CP ns，Pwr mW）[pdf:p11 Table 4, Table 5]

| Benchmark | B-Area | B-Cyc | B-CP | B-Pwr | S-Area | S-Cyc | S-CP | S-Pwr | Nodes | Time(s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `byte_enable_calc` | — | — | — | — | — | — | — | — | 31769 | 161 |
| `seq_loops` | 1.77 | 1.5 | 0.943 | 0.224 | 2.42 | 0.203 | 0.883 | 0.238 | 11906 | 0.3 |
| `kmp` | 8.09 | 357 | 1.53 | 0.581 | 7.72 | 292 | 1.42 | 0.546 | 504 | 2.59 |
| `gemm (blocked)` | 14.4 | 4620 | 1.16 | 0.735 | 16.3 | 537 | 1.11 | 3.44 | 10947 | 20.2 |
| `gemm (ncubed)` | 11.8 | 3410 | 0.971 | 0.972 | 12.7 | 535 | 0.971 | 5.83 | 114 | 1.3 |
| `md (grid)` | 132 | 1480 | 1.55 | 2.31 | 180 | 346 | 1.54 | 5.07 | 44328 | 61.4 |
| `md (knn)` | 107 | 303 | 1.19 | 2.34 | 127 | 8.25 | 1.14 | 1.62 | 43580 | 52.2 |
| `sort (merge)` | 26.4 | 238 | 1.42 | 1.56 | 14.8 | 153 | 1.24 | 1.36 | 310 | 2.59 |
| `sort (radix)` | 10.8 | 223 | 1.39 | 0.262 | 9.05 | 136 | 1.28 | 1.02 | 273 | 2.5 |
| **Norm. Geom. Mean** | **1×** | **1×** | **1×** | **1×** | **1.06×** | **0.34×** | **0.95×** | **2.54×** | — | — |

*注*：ROVER 仅在 `seq_loops` 降面积（1.61，Cyc 1.6k）、`md (knn)` 微降功耗（2.27 mW）、`sort (radix)` 功耗升至 1.06 mW，几何均值 Area 0.99×、Cyc 1.01×、CP 1×、Pwr 1.4× [pdf:p11 Table 4]。摘要与引言报最高 38× 加速（1.4× 面积内，对应 `md (knn)`）[pdf:p1–p2]；Sec. 5.3 报均值 2.9× 加速、0.06× 面积开销及 “PPA of 8.9×”（未附公式，表 4 四项几何均值连乘约 0.87×）[pdf:p11 Sec. 5.3, Table 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | Abstract, Sec. 1, Fig. 1 | arXiv:2308.07654v1 水印；固定序列与 SEER e-graph 对比 | 核实预印本版本与真实题名 |
| [pdf:p2] | Fig. 2, Table 1, Sec. 2 | 三循环融合代码及不同 $f,g,h$ 延迟周期（1196 vs 701） | 查证阶段排序反转数值例 |
| [pdf:p3] | Fig. 3, Fig. 4, Sec. 2–3.2 | HLS 三步流程；`(x<<1)+x` 至 `x*3` e-graph 结构 | 查证 SEER 定位与 e-graph 图示 |
| [pdf:p4] | Fig. 5, Sec. 3.2–4.1 | SEER 十步工具链总览与 MLIR、CIRCT 背景 | 回查工具链数据流与接口 |
| [pdf:p5] | Sec. 4.1–4.2, Fig. 6 | C、MLIR `affine`、SeerLang 三联对照（含 `seq`） | 核对 SeerLang 语法与映射 |
| [pdf:p6] | Table 2, Sec. 4.2–4.4 | 内部规则（原图含上划线：$-a\to\bar{a}+1$、$\overline{a\&b}\to\bar{a}\parallel\bar{b}$）；10 Pass | 核查真实符号（文本丢上划线） |
| [pdf:p7] | Fig. 7–9, Sec. 4.4–4.5 | 动机例重写；分析 vs 综合双提取；不变量赋能 if 合并 | 理解动态重写与分析友好提取 |
| [pdf:p8] | Sec. 4.5–4.6, Fig. 10, Eq. (1) | 流水线调度图（$P=2,l=5,N=3$）、Eq. (1) 与单端口假设 | 核实调度参数与融合约束 |
| [pdf:p9] | Sec. 4.6–5.1, Eq. (2)–(4) | 融合展平展开近似、Eq. (2)–(4)、VC Formal、Stratus 45 nm | 查证提取公式、下标笔误与配置 |
| [pdf:p10] | Fig. 11–12, Table 3, Sec. 5.1–5.2 | `byte_enable_calc`（第 10 行笔误 `ennable[3]`）、图 12、表 3 | 核对 Intel 案例六步链与表 3 |
| [pdf:p11] | Table 4–5, Fig. 13, Sec. 5.3, 6 | 8 基准全表、柱图、e-graph 节点与耗时、未来工作 | 核查全量数据与图 13 标签对应 |
| [pdf:p12] | References [1]–[22] | 参考文献第 1 页（ROVER [10–12]、Z3、AutoPhase） | 按需追踪上游引用 |
| [pdf:p13] | References [23]–[43] | 参考文献第 2 页（MLIR [31]、Polygeist [35]、MachSuite） | 按需追踪基准与前端文献 |
| [pdf:p14] | References [44]–[57] | 参考文献第 3 页（egg [51]、ScaleHLS [54]、POLSCA [57]） | 按需追踪对比文献 |
