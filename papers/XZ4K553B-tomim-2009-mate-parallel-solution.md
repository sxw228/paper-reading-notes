# Parallel solution of large power system networks using the Multi-Area Thévenin Equivalents (MATE) algorithm

**作者**：M.A. Tomim, J.R. Martí, L. Wang
**出处**：International Journal of Electrical Power & Energy Systems (Electrical Power and Energy Systems), Vol. 31, pp. 497–503
**年份**：2009
**DOI**：10.1016/J.IJEPES.2009.02.002
**Zotero key**：XZ4K553B

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 研究问题
本文针对大规模电力系统在线暂态安全评估（TSA）中单个故障仿真网络求解耗时的瓶颈，验证基于多区域戴维南等值（MATE）的分网并行框架在商用 PC 集群上的加速可行性 [pdf:p1 Abstract] [pdf:p1 Sec. 1]。作者指出，尽管在线 TSA 可将不同故障分配至多 CPU 并行计算，单个故障中电气网络方程求解仍占总耗时很大比例，因此成为并行化首要目标 [pdf:p1 Sec. 1]。

### 方法机制
1. **MATE 非迭代直接分网求解** [pdf:p2–p3 Sec. 2.1–2.2, Fig. 1]：将全网撕裂为若干仅通过少量联络支路（links）互联的独立子系统，子系统以稀疏节点导纳方程描述，联络支路以回路阻抗方程与关联矩阵 $P_k$ 描述 [pdf:p2 Sec. 2.1]。通过对增广系统矩阵的联络电流行施以高斯消元，将各子系统降阶为面向联络口的戴维南等值 $(Z_{th}^k, e_{th}^k)$；在联络求解器中汇总形成稠密联络方程求得联络电流 $i_{lnk}$，再回注各子系统并行求解节点电压 $v_k$ [pdf:p2–p3 Sec. 2.1–2.2]。只要各子系统可解，MATE 为非迭代直接法，给出原未撕裂网络的精确解 [pdf:p1 Sec. 1]。
2. **分布式并行实现与通信流水** [pdf:p3–p4 Sec. 2.3, Sec. 3.1–3.4, Fig. 2]：采用 METIS 4.0（多级递归二分与多级 k-way 两种图划分算法）将网络划分为 2–15 个子系统 [pdf:p4 Sec. 3.1]。各子系统进程使用 SuperLU 3.0（对比 COLAMD、MMDS、MMDP 三种重排序）与 GotoBLAS 1.10 计算稀疏 LU 分解及戴维南等值；进程间通过基于 MPICH2 的 NMPI 1.2 在 SCI 高速网络上通信；单进程联络求解器采用 GotoBLAS 1.10 配套优化 LAPACK 求解稠密联络方程并将 $i_{lnk}$ 打包分发回各子系统 [pdf:p4–p5 Sec. 3.2–3.4]。

### 边界条件、验证范围与未报告项
- **已核实假设与瓶颈**：(a) 所有 1000 步测试均假设全网导纳矩阵 $Y$ 恒定线性（仅在仿真初始做一次排序与 LU 分解），仅发电机与负荷节点注入电流 $i$ 随时间变化，故未包含非线性元件或拓扑切换导致的 $Y_k / Z_{th}^k / Z_{lnk}$ 重分解开销 [pdf:p2 Sec. 1] [pdf:p4 Sec. 3] [pdf:p5 Sec. 4]；(b) 联络求解器由单个 CPU 串行执行，随分区数与联络支路数增加成为瓶颈（14 分区时 $i_{lnk}$ 分发与打包占总耗时约 20%） [pdf:p5–p6 Sec. 4] [pdf:p6 Sec. 5]；(c) METIS 4.0 仅均衡子系统节点数并最小化全局联络数，未均衡单个子系统的局部联络数（14 分区时局部联络数在 7 至 51 之间波动），导致戴维南等值计算负载不均 [pdf:p4 Sec. 3.1] [pdf:p5 Sec. 4] [pdf:p6 Sec. 5]。
- **验证范围**：北美西部电力协调委员会（WECC）单一运行工况下的相量节点方程（14,327 节点、47,541 支路、7,378 注入），在 16 节点集群上测试 2–15 个分区（单节点用于联络求解器，最多 15 个子系统） [pdf:p2 Sec. 1] [pdf:p4 Sec. 3.1] [pdf:p5 Sec. 4]。
- **未报告项**：未报告单步数值精度/与串行解的最大残差、未报告包含动态微分方程（发电机/控制器）耦合求解的端到端 TSA 加速比、未报告节点数或拓扑时变工况下的 $Y_k$ 与 $Z_{lnk}$ 重分解耗时、未报告单机内存占用及 MPI 通信带宽实测值 [pdf:p4–p6 Sec. 3–5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **MATE 分网增广方程与高斯消元降阶**（以子系统集合 $S=\{A,B,C\}$ 为例） [pdf:p2 Eq. (1)–(5)]：
  $$\begin{bmatrix} Y_A & & & P_A \\ & Y_B & & P_B \\ & & Y_C & P_C \\ P_A^T & P_B^T & P_C^T & -Z_{lnk}^0 \end{bmatrix}\begin{bmatrix} v_A \\ v_B \\ v_C \\ i_{lnk} \end{bmatrix} = \begin{bmatrix} i_A \\ i_B \\ i_C \\ 0 \end{bmatrix} \xrightarrow{\text{消元}} \begin{bmatrix} Y_A & & & P_A \\ & Y_B & & P_B \\ & & Y_C & P_C \\ & & & Z_{lnk} \end{bmatrix}\begin{bmatrix} v_A \\ v_B \\ v_C \\ i_{lnk} \end{bmatrix} = \begin{bmatrix} i_A \\ i_B \\ i_C \\ e_{lnk} \end{bmatrix}$$
  关联矩阵 $P_k(i,j) \in \{1, -1, 0\}$（联络 $j$ 注入/流出节点 $i$ 或不相连）；总联络等值 $Z_{lnk} = Z_{lnk}^0 + \sum_{k\in S} Z_{th}^k$、$e_{lnk} = \sum_{k\in S} e_{th}^k$，其中 $Z_{th}^k = P_k^T Y_k^{-1} P_k$、$e_{th}^k = P_k^T Y_k^{-1} i_k$ [pdf:p2 Eq. (2), (4)–(5)]。
- **子系统与联络求解步骤** [pdf:p3 Eq. (6)–(10)]：
  $$Y_k Z_k = P_k,\; Y_k e_k = i_k;\quad Z_{th}^k = P_k^T Z_k,\; e_{th}^k = P_k^T e_k;\quad Z_{lnk} i_{lnk} = e_{lnk};\; i_{lnk}^k = P_k i_{lnk};\; Y_k v_k = i_k + i_{lnk}^k$$
- **总执行时间估计模型**（由最耗时子系统 $S_{\max}$ 与联络求解器 $L$ 决定） [pdf:p3 Eq. (11)–(13)]：
  $$T_{\text{MATE}} = T_{comp}^{th}(S_{\max}) + T_{comm}^{th}(L) + T_{comp}^i(L) + T_{comm}^i(L) + T_{comp}^v(S_{\max})$$

### 实验配置与核心量化结果
测试平台：UBC Power Engineering Lab 机架式 PC 集群，16 台 AMD Athlon 64 2.5 GHz PC，SCI 网卡互联；代码为 ANSI C/C++（GCC），串行基线采用 SuperLU 3.0 稀疏求解器 [pdf:p2 Sec. 1] [pdf:p3–p4 Sec. 3] [pdf:p5 Sec. 4]。测试算例：WECC 系统（14,327 节点、47,541 支路、7,378 注入）连续求解 1,000 次；最优并行配置为多级 k-way 划分 14 子系统（平均 1,023 节点/子系统，全局 187 条联络，单子系统局部联络 7–51 条） [pdf:p5 Sec. 4, Table 2]。

| 求解器与任务项（1000 次求解，单位：s） | COLAMD | MMDS | MMDP | 源页 |
| :--- | :---: | :---: | :---: | :--- |
| **串行稀疏基线**：$Y$ 分解 / $v$ 求解 / $i$ 更新 | 0.0240 / 4.4032 / 0.1000 | 0.0311 / 4.5120 / 0.1003 | 0.0236 / 4.4350 / 0.0985 | [pdf:p5 Table 1] |
| **串行稀疏基线总耗时** | **4.5273** | **4.6439** | **4.5571** | [pdf:p5 Table 1] |
| **MATE 14 子系统平均**：$Y$ 分解 / $Z_{th}$ / $e_{th}$ | 0.0023 / 0.0032 / 0.2178 | 0.0022 / 0.0033 / 0.2132 | 0.0026 / 0.0032 / 0.2219 | [pdf:p5 Table 2] |
| **MATE 14 子系统平均**：$Ze_{th}$ 汇总 / $i_{lnk}$ 接收 / $v$ 求解 | 0.0105 / 0.2590 / 0.2202 | 0.0104 / 0.2461 / 0.2154 | 0.0105 / 0.2543 / 0.2242 | [pdf:p5 Table 2] |
| **MATE 14 子系统总耗时** | **0.7130** | **0.6906** | **0.7167** | [pdf:p5 Table 2] |
| **MATE 联络求解器**：$Z_{lnk}$ 分解 / $i_{lnk}$ 求解 / $i_{lnk}$ 分发（总计） | 0.0062 / 0.0963 / 0.1422（0.2447） | 0.0062 / 0.0968 / 0.1422（0.2452） | 0.0062 / 0.0964 / 0.1422（0.2448） | [pdf:p5 Table 2] |
| **最高加速比（作者报告）** | 约 7×（最优为 14 分区 k-way + MMDS，0.6906 s vs 约 4.6 s） | — | — | [pdf:p1 Abstract] [pdf:p2 Sec. 1] [pdf:p6 Sec. 4, Fig. 4] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心图表/公式 | 何时回查 |
| :---: | :--- | :--- |
| [pdf:p1 Title/Abstract] | 题名、作者、单位、Abstract、Sec. 1（EMS/DSA/TSA 背景与 MATE 定位） | 核对元数据（Vol. 31, 2009, pp. 497–503）、DOI 与 7× 加速核心主张 |
| [pdf:p2 Eq. (1)–(5)] | Sec. 1 结尾（16 节点集群与 4.6 s vs 0.7 s 概览）；Sec. 2–2.1、Fig. 1、Eq. (1)–(5) | 核对 MATE 分网增广矩阵 Eq. (1)、消元矩阵 Eq. (3) 及 $P_k$ 符号定义 |
| [pdf:p3 Eq. (6)–(13)] | Sec. 2.2 算法步骤 Eq. (6)–(10)；Sec. 2.3 通信时序 Eq. (11)–(13)、Fig. 2；Sec. 3 开头 | 核对子系统与联络求解器并发/空闲时序图及 $T_{\text{MATE}}$ 时间分解公式 |
| [pdf:p4 Sec. 3.1–3.4] | Sec. 3.1 METIS 4.0 划分、Sec. 3.2 并行代码三阶段流程、Sec. 3.3 串行基线、Sec. 3.4 重排序开头 | 核对软件栈（SuperLU 3.0、GotoBLAS 1.10、NMPI 1.2/SCI）与算法步骤清单 |
| [pdf:p5 Table 1–2] | Sec. 3.4 排序方法定义；Sec. 4 WECC 规模、Table 1（串行耗时）、Table 2（14 分区详表）、Fig. 3 | 精确查取 14,327 节点算例参数、Table 1–2 各项秒级耗时与 2–15 分区柱状图 |
| [pdf:p6 Fig. 4–5] | Sec. 4 续、Fig. 4（加速比曲线）、Fig. 5（联络求解器占比随 29–238 条联络变化）；Sec. 5 结论 | 核对各划分/排序组合的加速比趋势、单核联络瓶颈及局部联络不均衡局限 |
| [pdf:p7 Refs] | Acknowledgements（BCTC、Powertech Labs、CAPES）与 References [1]–[17] | 核对原始 OVNI/MATE 文献 [4]–[7] 及软件库版本引用 [8]–[17] |
