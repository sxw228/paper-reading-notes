# Automatically optimized component model computation for power system simulation on GPU

**作者**：Marcel Mittenbühler, Junjie Zhang, Andrea Benigni
**出处**：Electric Power Systems Research, Vol. 235, Article 110740
**年份**：2024
**DOI**：10.1016/j.epsr.2024.110740
**Zotero key**：XRBQDSWV

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
在空间并行（parallel-in-space）电力系统仿真框架下，动态元件 ODE 与网络方程解耦并在 GPU 上并行执行 [pdf:p1 Sec. 1]。由于电力系统元件模型（如变流器、电解槽、同步机）同时包含稀疏线性状态空间运算与非线性项，且 GPU 代码性能高度依赖目标硬件架构，手工针对不同厂商 GPU 逐模型调优耗时耗力；而通用稀疏 BLAS/ODE 求解库（如 SUNDIALS + cuSparse/hipSparse）难以支持自定义控制逻辑且需多次 kernel 启动 [pdf:p2 Sec. 2]、[pdf:p5–p6 Sec. 5 & 5.2]。本文提出一套面向多厂商 GPU（OpenCL C）的两级自动代码生成与自动调优框架，在不改变模型精度的前提下自动优化单个元件核内部的向量化、混合矩阵存储格式与线程组布局 [pdf:p1–p3 Sec. 1 & 4]。

### 1.2 核心方法与架构机制
1. **线性–非线性拆分与回调机制（Level 1 向量化）**：将离散化后的元件 ODE 改写为类状态空间形式 $\dot{x}=Ax+Bu+\chi_{\dot{x}}$、$y=Cx+Du+\chi_y$ [pdf:p3 Sec. 4.1, Eq. (1)–(2), Fig. 4]。线性矩阵–向量乘（mv）在无全局同步、保持数据局部性的条件下实现多线程向量化（每线程处理 $N_r$ 行；空闲线程充裕时用 $N_v$ 个线程并行处理单行并通过二叉树归约求和），而非线性项 $\chi_{\dot{x}}, \chi_y$ 以回调函数（Pre/Derivative/NextState/OutputCallback）插入单实例内串行执行、跨实例并行执行 [pdf:p3–p4 Sec. 4.1 & 4.3, Algorithm 1, Fig. 6]。
2. **混合稀疏格式与三种多实例存储策略**：矩阵–向量乘受限于显存带宽；本框架允许同一元件的四个矩阵 $A,B,C,D$ 各自选用不同格式（Dense、ELL、CSR、Dia、CDia、COO 等，零阵或单位阵退化为标量），并提出三种多实例存储策略：块对角存储（`-BD`）、拼接存储（`-cat`）和**模式共享存储（Pattern storage）**——当非零结构固定时所有同类实例共享一份非零索引模式、仅存储各自数值，大幅降低访存量 [pdf:p3–p4 Sec. 4.2, Fig. 5]。
3. **搜索空间缩减与粗–细两阶段自动基准寻优（Level 2）**：元件核优化共 6 个自由度（$A,B,C,D$ 格式、工作组大小 $N_g$、每组元件数 $N_j$）[pdf:p4 Sec. 4.3]。通过限制 $N_g$ 为 2 的幂次（如 A100 上 $1\le N_g\le 1024$ 仅 10 档）、$1\le N_j\le N_g$（薄线程策略）且仅测试令 $N_r$ 或 $N_v$ 变化的极大 $N_j$，构造候选集合 $\mathcal{P}$ [pdf:p4–p5 Sec. 4.3, Eq. (3)–(4)]。粗优化阶段独立实测各矩阵与非线性项耗时 $t^{(x)}_F$、$t^{(\chi_x)}$、$t^{(\chi_y)}$；细优化阶段以叠加预测耗时 $t\equiv t^{(A)}+t^{(B)}+t^{(C)}+t^{(D)}+t^{(\chi_x)}+t^{(\chi_y)}$ 筛选排名靠前的组合并实测选出最优核与启动参数 [pdf:p5 Sec. 4.3.1–4.3.2, Eq. (5), Fig. 7]。调优结果与具体模型参数和运行点无关，可缓存复用 [pdf:p2 Sec. 4]。

### 1.3 验证边界与未报告项
- **已验证范围**：仅评测**元件级数值积分内核**（显式前向欧拉，亦实现 RK-4 但正文性能图基于前向欧拉），覆盖 3 类代表性模型（网跟随平均化 DG 逆变器、带三相交错 Buck 变换器的 Randles–Warburg 电解槽、忽略饱和的 $dq0$ 同步机）及三者等量混合算例，规模从 512 扩展至 524 288 个元件（组合算例最高 $3\times 524\,288$）[pdf:p5–p8 Sec. 5, Fig. 9–12, Table 1–2]。
- **对比口径与已知局限**：Library 基线（cuSparse/hipSparse 块对角聚合）为简化起见**忽略了非线性项**，但本方案（含非线性项）单次核启动仍更快 [pdf:p5–p6 Sec. 5 & 5.2]；作者指出自动调优过程单元件需耗时数分钟且针对不同元件规模需重新运行 [pdf:p7 Sec. 6]。
- **未报告项**：未包含全网潮流/节点导纳方程耦合与整网端到端仿真耗时，未给出具体数值误差表（仅称经验证计算误差可忽略）[pdf:p5 Sec. 5]；未报告精确的浮点精度（单/双精度未在 Sec. 5 明示）、具体矩阵维数 $(N_m, N_n)$ 及各算例精确耗时数字（仅以对数坐标图 Fig. 12–14 展示）。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **元件线性–非线性状态空间拆分** [pdf:p3 Eq. (1)–(2)]：$\dot{x}(t)=A(t)x(t)+B(t)u(t)+\chi_{\dot{x}}(t,x(t),u(t))$，$y(t)=C(t)x(t)+D(t)u(t)+\chi_y(t,x(t),u(t))$，其中 $x\in\mathbb{R}^{N_x}, u\in\mathbb{R}^{N_u}, y\in\mathbb{R}^{N_y}$。
- **向量化参数约束与搜索空间** [pdf:p4–p5 Sec. 4.3, Eq. (3)–(5)]：每线程行数 $N_r=\lceil \frac{N_m N_j}{N_g}\rceil$，每行并行线程数 $N_v=2^{\lfloor \log_2 \frac{N_g}{N_m N_j}\rfloor}$，上限 $\hat{N}_v=2^{\lceil N_n\rceil}$（注：原文写法如此）；候选参数集 $\mathcal{P}=\bigcup_{x\in\{A,B,C,D\}} f(N_m^{(x)}, N_n^{(x)}, \hat{N}_g)$；细优化预测总耗时 $t\equiv t^{(A)}+t^{(B)}+t^{(C)}+t^{(D)}+t^{(\chi_x)}+t^{(\chi_y)}$。

### 2.2 实验硬件、算例与基线配置
- **硬件平台**：双路 AMD EPYC 7H12 CPU（2.6 GHz，每颗 64 核，关闭超线程），256 GB DDR4 内存；NVIDIA A100-40 GB（40 GB HBM2）与 AMD MI100（32 GB 显存）[pdf:p5 Sec. 5]。
- **对比基线**：① **Library 实现**：各元件线性矩阵块对角聚合，调用 cuSparse / hipSparse（预先测选单库最优固定稀疏格式，忽略非线性项）[pdf:p5–p6 Sec. 5, Fig. 8]；② **Baseline 实现**：与本文相同的 OpenCL C 线性/非线性拆分核，不做优化，固定 $N_g=32, N_j=32$ [pdf:p6 Sec. 5]。

### 2.3 核心量化结果

| 评测维度 | 对比对象 / 测试条件 | 原文量化结果 | 证据出处 |
| :--- | :--- | :--- | :--- |
| 相对稀疏库加速比 | Optimized（含非线性）vs Library（cuSparse/hipSparse，不含非线性） | 1.3× – 6.7× | [pdf:p6 Sec. 5.2]、[pdf:p7 Sec. 6] |
| 相对未优化基线加速比 | Optimized vs Baseline（$N_g=32, N_j=32$） | 最高达 10.2× | [pdf:p6 Sec. 5.2] |
| Roofline 利用率 | A100 & MI100（512 – 524 288 元件） | 大元件数下计算强度约 0.2–0.4 FLOP/Byte，实测性能逼近带宽峰值；小元件数受调度开销制约未饱和 | [pdf:p7 Sec. 5.2]、[pdf:p9 Fig. 13] |
| 单元件显存占用趋势（A100） | 电解槽 > DG 逆变器 > 同步机 | 小规模时带宽未饱和，优化器会选 Dense-cat 等高内存格式；大规模时带宽饱和，转向 ELL/CSR/Pattern 等高压缩格式以降低单元件显存 | [pdf:p7 Sec. 5.3]、[pdf:p8 Table 1]、[pdf:p9 Fig. 14] |
| 典型最优格式偏好（Table 1–2） | 512 – 524 288 元件（A100 / MI100） | 逆变器与同步机在规模 $\ge 8192$ 时普遍收敛至模式共享存储（`ELL^a` / `CDia^a` / `CSR^a`）；电解槽在 A100 多选 `CSR-BD`/`ELL-BD`，在 MI100 多选 `ELL^a`/`CSR^a` | [pdf:p8 Table 1–2] |
| 离线自动调优开销 | 每类元件、单一规模 | 约数分钟（因需自动执行多项基准测试） | [pdf:p7 Sec. 6] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心图表/公式定位 | 何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. 1] | 标题、作者、摘要、Sec. 1 引言与三大贡献 | 核对问题定位（空间并行元件核自动调优）与作者分工声明 |
| [pdf:p2 Sec. 2–4] | Sec. 2 相关工作、Sec. 3 背景、Fig. 1（硬件/内存抽象）、Fig. 2（OpenCL/CUDA 执行模型）、Sec. 4 引言 | 核对 OpenCL 与 CUDA/HIP 术语对照及 ATLAS 类自动调优背景 |
| [pdf:p3 Sec. 4] | Fig. 3（两级优化总流程图）、Fig. 4（线性状态空间框图）、Sec. 4.1–4.2、Eq. (1)–(2)、Algorithm 1（含回调伪代码） | 核对线性/非线性回调切分结构与整体自动代码生成管线 |
| [pdf:p4 Sec. 4] | Sec. 4.2.1–4.2.3（BD/Concat/Pattern 存储）、Fig. 5（模式共享存储示意）、Fig. 6（$N_v, N_r$ 向量化示意）、Sec. 4.3 | 核对 $N_r, N_v$ 公式、薄线程约束与 6 自由度优化空间定义 |
| [pdf:p5 Sec. 4–5] | Fig. 7（粗–细两阶段寻优流程）、Eq. (3)–(5)、Fig. 8（块对角稀疏库基线示意）、Sec. 5 实验平台与基线 | 核对 A100/MI100 硬件配置及 Library 基线忽略非线性项的口径说明 |
| [pdf:p6 Sec. 5] | Fig. 9（DG 逆变器模型）、Fig. 10（三相交错 Buck 电解槽模型）、Sec. 5.1–5.2、Eq. (6)–(11) | 核对三类测试元件方程与 1.3–6.7× / 最高 10.2× 加速比结论 |
| [pdf:p7 Sec. 5–6] | Fig. 11（同步机 $dq0$ 等效电路）、Sec. 5.2–5.3（Roofline 与显存分析）、Sec. 6 结论与局限 | 核对显存随规模先升后降的机制解释与“单元件调优耗时数分钟”的局限 |
| [pdf:p8 Appendix] | Fig. 12（3 类元件及混合算例在 A100/MI100 的执行时间对数曲线）、Table 1（A100 寻优结果表）、Table 2（MI100 寻优结果表） | 核对各规模下寻优得到的精确 $(N_g, N_j)$ 与 $A,B,C,D$ 混合存储格式组合 |
| [pdf:p9 References] | Fig. 13（Roofline 性能图）、Fig. 14（A100 单元件显存占用曲线）、References [1]–[37] | 核对实测 GFLOP/s、计算强度、单元件字节数对比与参考文献 |
