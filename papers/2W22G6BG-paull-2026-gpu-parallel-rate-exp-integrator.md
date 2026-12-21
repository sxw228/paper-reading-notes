# GPU Parallel-Rate Exponential Integrator Algorithm for Efficient Simulation of Power Electronic Systems

**作者**：Jared Paull, Walid Hatahet, Liwei Wang, Wei Li
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 13, pp. 121–134
**年份**：2026
**DOI**：10.1109/oajpe.2026.3659790
**Zotero key**：2W22G6BG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：既有 GPU 电磁暂态（EMT）方法多聚焦大型电网的节点分析法（低阶梯形法/后向欧拉），对中小规模电力电子系统反而慢于 CPU 且大步长下精度劣化；而传统离散状态事件驱动（DSED）指数积分器（EI）仅在开关事件时刻更新状态，会遗漏高刚性变流器在两次开关事件之间的高频暂态纹波 [pdf:p2 Sec. I]、[pdf:p4 Sec. II-B, Fig. 2]。
- **多粒度并行速率指数积分（Parallel-Rate EI）**：基于分段线性状态空间方程 $\dot{x}=Ax+Bu$，利用高阶、无条件稳定（L-stable）、无数值振铃的指数积分及 $\varphi$ 函数强迫项展开，在相邻两次主动开关事件之间，以同一初始状态 $x_k$ 和系统矩阵并行计算多个等距离散输出点 $T_{s,\min}, 2T_{s,\min}, \dots, iT_{s,\min}$（步间并行）[pdf:p3–p5 Sec. II-A, Sec. III-A, Fig. 3–4]。同时在每个步长内部将齐次项 $x_{\text{homg}}$ 与 $p$ 个强迫项 $x_{\text{FF},j}$ 的矩阵-向量乘法分配至 $nm(p+1)$ 线程网格并行求解（步内并行）；由于并行求和不支持逐项截断误差检验，需预先固定强迫项数（典型取 3–5 项）[pdf:p5 Sec. III-B]、[pdf:p7 Sec. III-D1]。
- **免迭代二极管过零检测与全 GPU 闭环执行**：每个并行输出块计算完毕后同步评估所有二极管偏置状态，利用原子最小值函数记录首个导通状态翻转索引；若发生翻转则丢弃后续输出点，由 CPU 读取映射锁页内存（mapped-pinned memory）标志并从翻转点重启 `computePoints` 直至下一主动开关事件，从而免去迭代求根或插值 [pdf:p6 Sec. III-C, Fig. 5]、[pdf:p8 Sec. III-D1]。全部电路与数字控制器（含 `computePoints`、`updateController`、`updateGlobalMatrix` 三个单流 CUDA 内核）驻留 GPU，CPU 仅负责同步与内核发射，避免 PCIe 数据拷贝 [pdf:p6–p8 Sec. III-D, Fig. 6]。
- **分层有向无环图（LDAG）$\varphi$ 函数 GPU 并行预计算**：利用增广矩阵 $e^{hH}$ 同步提取 0 至 $q_{\max}$ 阶 $\varphi$ 函数，并基于半群性质 $e^{2i T_{s,\min}H} = e^{i T_{s,\min}H}e^{i T_{s,\min}H}$ 将 $2^\ell(\text{numSteps}-1)$ 次昂贵的矩阵指数替换为矩阵乘法 [pdf:p9 Sec. IV-A/B]。按层构建 $\lceil\log_2(\text{numSteps})\rceil$ 层 LDAG（第 $j$ 层含 $2^j$ 个独立节点），在 GPU 上同时并行计算各拓扑与同层各步长的矩阵乘法 [pdf:p9–p10 Sec. IV-C, Fig. 7]。
- **验证范围与未报告边界**：作者明确声明因 GPU 对外通信延迟高，本算法**仅适用于离线仿真** [pdf:p5 Sec. III]。验证对象为两套中小规模电路（多桥臂全桥 D 类放大器 MFB-CDA 配全波整流器；两级全波整流-Boost 闭环变流器），均与 Simulink/Simscape Electrical `ode8` 极小步长参考解对标，未测试含数百开关的大规模变流器网络（作者指出 $2^\ell$ 组合爆炸需结合未来解耦或缓存策略）[pdf:p10–p12 Sec. IV-D, Sec. V]。未报告两算例的具体电路元件参数值、状态维数 $n$、GPU 显存占用及单内核耗时拆分；表 2 中 Simulink `ode23t` 在 MFB-CDA 算例记为 `N/A`（未说明原因）[pdf:p10–p12 Sec. V-A/B, Table 2]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **EI 截断公式与并行分解**：$x_{k+1} = e^{A_k h}x_k + \sum_{j=1}^{p}\varphi_j(A_k h)h^j B_k \frac{d^{(j-1)}u_k}{dt^{(j-1)}} = x_{\text{homg}} + x_{\text{FF},1} + \dots + x_{\text{FF},p}$ [pdf:p4 Eq. (6)]、[pdf:p5 Eq. (8)]。
- **$\varphi$ 函数同步提取与预计算规模**：通过单次矩阵指数 $e^{hH}$ 提取 $e^{A_k h}$ 及 $h^j\varphi_j(A_k h)$（$j=1,\dots,q_{\max}$）；含 $\ell$ 个开关时最多需预计算 $(2^\ell q_{\max})(\text{numSteps})$ 个 $\varphi$ 函数，其中 $\text{numSteps}=1/(f_{\text{SW,max}}T_{s,\min})$ [pdf:p9 Eq. (9)–(10)]、[pdf:p10 Sec. IV-D]。
- **系统级相对误差指标**：单状态 2-范数相对误差 $\varepsilon_{\text{rel},i}=\|x_{\text{GPU-EI},i}-x_{\text{ref},i}\|_2/\|x_{\text{ref},i}\|_2$，全系统取几何平均 $\varepsilon_{\text{tot}}=\sqrt[n]{\prod_{i=1}^n \varepsilon_{\text{rel},i}}$ [pdf:p11–p12 Eq. (11)–(12)]。

### 实验平台与算例配置
- **软硬件环境**：NVIDIA GeForce RTX 4070（CUDA）对比单线程 C++（BE/TR）及 Simulink/PLECS，主机为 Intel Core i7-14700F（5.4 GHz）、32 GB RAM、Windows 11，以挂钟时间（wall clock time）衡量效率 [pdf:p12 Sec. V-B]。
- **两套电路算例**：(1) MFB-CDA（60 Hz 交流电网、100 kHz 开关、1 kHz 正弦输出），仿真 2.5 ms，$T_{s,\min}=10\text{ ns}$，最大步长 $2.5\,\mu\text{s}$（最大并行比 250），参考解 `ode8` 1 ns，总体相对误差 $\varepsilon_{\text{tot}}=2.01\times 10^{-3}$ [pdf:p10 Sec. V-A]、[pdf:p12 Table 1, Sec. V-B]；(2) 两级整流-Boost（5 kHz 开关、数字 PI 闭环），仿真 50 ms，$T_{s,\min}=100\text{ ns}$，最大步长 $200\,\mu\text{s}$（最大并行比 2000），参考解 `ode8` 10 ns，总体相对误差 $\varepsilon_{\text{tot}}=1.41\times 10^{-3}$ [pdf:p11 Sec. V-A]、[pdf:p12 Table 1, Sec. V-B]。

### 核心定量对比表

| 求解器（表 2 仿真耗时） | MFB-CDA 耗时 (s) | MFB-CDA 相对加速比 | 整流-Boost 耗时 (s) | 整流-Boost 相对加速比 | 来源 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| GPU Parallel-rate EI (CUDA) | 0.325 | 1 | 0.015 | 1 | [pdf:p12 Table 2] |
| Backwards Euler (C++, 固定步长) | 1.769 | 5.44x | 0.208 | 13.87x | [pdf:p12 Table 2] |
| Trapezoidal Rule (C++, 固定步长) | 2.118 | 6.52x | 0.250 | 16.67x | [pdf:p12 Table 2] |
| Simulink ode15s | 33.281 | 102.40x | 34.453 | 2,296.87x | [pdf:p12 Table 2] |
| Simulink ode23t | N/A | N/A | 10.109 | 673.93x | [pdf:p12 Table 2] |
| PLECS DOPRI | 0.531 | 1.63x | 0.687 | 45.80x | [pdf:p12 Table 2] |

| $\varphi$ 预计算算法（$8\times 8$ 矩阵、4 阶 $\varphi$、100 拓扑） | 10 唯一步长 (s) | 100 唯一步长 (s) | 1000 唯一步长 (s) | 来源 |
| :--- | :---: | :---: | :---: | :--- |
| Parallelized GPU (RTX 4070) | 0.00423 | 0.01387 | 0.08651 | [pdf:p13 Table 3] |
| Improved CPU (i7-14700F C++) | 0.0801 | 0.379 | 3.577 | [pdf:p13 Table 3] |
| Naïve CPU (i7-14700F C++) | 0.2391 | 2.103 | 21.64 | [pdf:p13 Table 3] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 主要内容与何时值得回查 |
| :---: | :--- | :--- |
| [pdf:p1] | 摘要、Sec. I 引言、页眉元数据 | 论文身份、UBC/OPAL-RT 作者单位与多粒度 GPU EI 动机；核对出处与投稿日期时回查。 |
| [pdf:p2] | Sec. I 续 | 既有 CPU/FPGA/GPU EMT 文献评述及 EI/DSED 局限分析；查小规模电路 GPU 瓶颈综述时回查。 |
| [pdf:p3] | Sec. I 四点贡献、Sec. II-A、Eq. (1)–(5) | 四项核心贡献、状态空间模型与 EI/$\varphi$ 函数递推及泰勒展开；查公式定义时回查。 |
| [pdf:p4] | Fig. 1–2、Eq. (6)–(7)、Sec. II-B | 局部截断误差估计、数字 PWM 变步长选择图与传统 DSED 漏抓纹波示意图；查 DSED 缺陷时回查。 |
| [pdf:p5] | Fig. 3–4、Eq. (8)、Sec. III/III-A/III-B | 单步并行输出与 DSED 融合框架图、离线定位声明与步内强迫项并行拆分；查双层并行原理必看。 |
| [pdf:p6] | Fig. 5、Sec. III-C、Sec. III-D | 二极管电流过零检测与重算示意图、全 GPU 控制器放置判据与 mapped-pinned 内存机制；查过零策略必看。 |
| [pdf:p7] | Fig. 6、Sec. III-D1 | 完整算法流程图（CPU 同步+三类 GPU 内核）、`computePoints` $nm(p+1)$ 线程网格与合并访存；查 CUDA 实现必看。 |
| [pdf:p8] | Sec. III-D1 续、III-D2/D3、Sec. IV | 原子最小值防竞态、`updateController` 与 `updateGlobalMatrix` 双版本设计；查内核职责边界时回查。 |
| [pdf:p9] | Fig. 7、Eq. (9)–(10)、Sec. IV-A/B/C | 增广矩阵 $e^{hH}$、半群矩阵乘法替换与 LDAG 分层并行预计算图；查预计算数学机制必看。 |
| [pdf:p10] | Fig. 8、Sec. IV-D、Sec. V/V-A | 预计算复杂度与大规模开关解耦讨论、MFB-CDA 拓扑图与 10 ns/1 ns 精度配置；查电路拓扑与扩展限制时回查。 |
| [pdf:p11] | Fig. 9–12、Eq. (11)、Sec. V-A 续 | MFB-CDA 与整流-Boost 波形对标图、Parallel-rate EI vs DSED 纹波放大图、两级电路图；查波形精度时回查。 |
| [pdf:p12] | Table 1–2、Eq. (12)、Sec. V-B、Sec. V-C | 总体相对误差表、6 种求解器耗时与加速比完整对比表、硬件配置与饱和效应分析；核对主量化结果必看。 |
| [pdf:p13] | Table 3、Fig. 13、Sec. V-C 续、Sec. VI、文献 [1]–[11] | 三种 $\varphi$ 预计算算法耗时表、单拓扑至 $10^5$ 步长对数缩放曲线与结论；核对预计算加速必看。 |
| [pdf:p14] | 文献 [12]–[48] | 参考文献列表（含 Paull 2025 前期 EI 系列与主流 GPU/DSED 工作）；追踪引文时回查。 |
