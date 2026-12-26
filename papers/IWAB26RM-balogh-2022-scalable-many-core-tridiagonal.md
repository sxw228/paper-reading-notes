# Scalable Many-Core Algorithms for Tridiagonal Solvers

**作者**：Gábor D. Balogh, Tobias S. Flynn, Sylvain Laizet, Gihan R. Mudalige, István Z. Reguly
**出处**：Computing in Science & Engineering (IEEE Computer Society, Theme Article: The ExCALIBUR Project), Jan.–Feb. 2022, pp. 26–35
**年份**：2022
**DOI**：10.1109/mcse.2021.3130544
**Zotero key**：IWAB26RM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多维 PDE 求解（如 CFD、计算电磁学、计算金融 ADI 与图像处理）需沿多轴频繁解大批量独立三对角方程组（如 Xcompact3d 在 $1024^3$ 网格每步需解多达 150 批、每批 $1024^2$ 条长 1024 的系统，百亿亿次规模将达 $100\text{–}1000\times 10^9$ 网格点） [pdf:p1]。现有单节点多核 CPU 与众核 GPU 求解器难以跨节点扩展，而分布式库 TridiagLU 仅支持 Z 向打包布局（X 与 Y 向需额外转置）且受归约通信制约 [pdf:p1] [pdf:p4–p5]。本文提出开源分布式三对角求解库 **Tridsolver**（Zenodo DOI: 10.5281/zenodo.5564551），系统对比 CPU 与 GPU 集群在多规模下的精确与近似算法权衡 [pdf:p1–p2] [pdf:p9]。

### 方法机制
1. **单节点与混合基础算法**：回顾串行 Thomas（$2N$ 步，Algorithm 1）、并行循环归约 PCR（$\lceil \log_2 N \rceil$ 步，Algorithm 2）、循环归约 CR、混合 Thomas-PCR（Algorithm 3–4）及近似迭代 Jacobi（Algorithm 5，每点每步 5 次运算并附收敛检验） [pdf:p2–p4]。混合法将系统切分为大小为 $M$ 的子系统，前向消元构造仅含子系统首尾未知量的缩减三对角系统（Fig. 1），求解后再回代 [pdf:p3]。
2. **分布式缩减系统策略**：各 MPI 进程本地执行无通信前后向扫描，仅在缩减系统阶段通信，提供四种变体：Gather-Scatter (GS) 与 AllGather (AG) 通过全局集合通信求精确解，通信开销大；分布式 PCR 通过点对点 MPI 逐步倍增跨度求精确解，通信量随求解轴进程数对数增长；分布式 Jacobi 仅需近邻通信求近似解，可固定迭代步数或以全局归约判收敛 [pdf:p4–p6]。
3. **单行缩减改进前向扫描（Algorithm 6）**：融合混合 Thomas 与 TridiagLU 前向过程，以 $u_0$ 和 $u_{i+1}$ 表示未知量，将每 MPI 进程缩减系统由 2 行压至 1 行，后向仍单扫无额外访存；Tridsolver 在 GPU 端配合 Jacobi 与 PCR 时采用该算法 [pdf:p4–p5]。
4. **3-D 原生多方向访存优化**：针对行主序或列主序 3-D 数组，Tridsolver 原生支持 X、Y、Z 三向求解免全局转置；CPU 端对 Y 与 Z 向分条并用 `pragma omp simd` 向量化；GPU 端针对 X 向非合并访存，由单个 warp（32 线程）加载 YZ 平面 $32 \times 16$（单精度）或 $32 \times 8$（双精度）块，经 `__shfl_xor()` 在寄存器内完成局域转置与逆转置 [pdf:p5–p6]。

### 精确边界条件
- **已验证范围**：标量三对角系统；ARCHER2（Cray EX，AMD Rome）纯 MPI 测至 128 节点（Z 向对比 TridiagLU）；Cirrus（NVIDIA V100）测至 32 GPU（对比 HC 与 GD），单 V100 对比 cuSPARSE [pdf:p2] [pdf:p6–p8]。
- **显式前置条件**：Jacobi 要求矩阵对角占优；评测固定 Jacobi 迭代 10 次（含收敛检查 allreduce）以消除规模收敛差异；计时包含覆写前 $a, b, c$ 数组拷贝；弱扩展仅沿单求解轴排布节点 [pdf:p3] [pdf:p6]。
- **本文未涵盖或未报告**：块三对角仅提及可推广未实测；未报告基准测试的浮点精度（单或双精度）与收敛残差阈值；多 GPU 未对比其他外部库（作者称当时未见其他 MPI GPU 三对角库）；各求解器绝对耗时仅绘于折线图未列全表；OPS 与 OpenSBLI、Xcompact3d 端到端集成性能未报告（正处集成阶段） [pdf:p2] [pdf:p7] [pdf:p9]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与算法关系
- **标量三对角线性系统** [pdf:p2 Eq. (1)–(2)]：
  $$a_i u_{i-1} + b_i u_i + c_i u_{i+1} = d_i, \quad i = 0, 1, \dots, N-1, \quad a_0 = c_{N-1} = 0$$
  矩阵形式为 $Au = d$（注：原稿 Eq. (1) 右端印刷为 $d$ 而非 $d_i$，Eq. (2) 右端向量为 $[d_0, d_1, \dots, d_{N-1}]^T$；第 3 页与第 4 页正文中未知量记为 $x$） [pdf:p2–p4]。
- **PCR 核心更新（归一化 $b_i = 1$，$s = 2^{p-1}$，$p = 1, \dots, P$，$2^P \ge N$）** [pdf:p2 Algorithm 2]：
  $$r = \frac{1}{1 - a_i^{(p-1)} c_{i-s}^{(p-1)} - c_i^{(p-1)} a_{i+s}^{(p-1)}}, \quad a_i^{(p)} = -r a_i^{(p-1)} a_{i-s}^{(p-1)}, \quad c_i^{(p)} = -r c_i^{(p-1)} c_{i+s}^{(p-1)}$$
  $$d_i^{(p)} = r\left(d_i^{(p-1)} - a_i^{(p-1)} d_{i-s}^{(p-1)} - c_i^{(p-1)} d_{i+s}^{(p-1)}\right)$$
- **原始混合前向消元表示（子系统大小 $M$，每子系统 2 行缩减方程）** [pdf:p3 Algorithm 3–4]：
  $$a_i^* u_0 + u_i + c_i^* u_{M-1} = d_i^*, \quad i = 1, 2, \dots, M-2$$
- **改进前向扫描表示（Algorithm 6，每子系统 1 行缩减方程）** [pdf:p5 Algorithm 6]：
  $$a_i^* u_0 + u_i + c_i^* u_{i+1} = d_i^*, \quad i = 1, 2, \dots, M-1$$
  （核对高清原图：Algorithm 2、3、6 文本层均丢失部分负号，实际递推中 $a_i^*$ 与 $c_0^*$ 更新项含负号，如 Algorithm 6 第 6、10、14、18 行分别为 $c_0^* \leftarrow -c_0 c_1^*$、$a_i^* \leftarrow -r a_i a_{i-1}^*$、$c_0^* \leftarrow -c_0^* c_i^*$、$a_{M-1}^* \leftarrow -r a_{M-1} a_{M-2}^*$） [pdf:p2–p3] [pdf:p5]。

### 实验平台与测试配置
| 平台 | 硬件与互联配置 | 软件与并行配置 | 弱扩展规模 | 强扩展规模 | 基线对比 | 证据位置 |
|---|---|---|---|---|---|---|
| **ARCHER2**（CPU 集群） | Cray EX；每节点 $2 \times 64$ 核 AMD Rome CPU（理论带宽每路 204.8 GB/s，BabelStream Triad 实测 288 GB/s），256 GB RAM；共 1024 节点（4 机柜） | 纯 MPI，每节点 128 进程（按 X、Y、Z 分布为 $4 \times 4 \times 8$） | 每节点 $512^3$ 网格点，沿求解轴单线扩展至 128 节点 | 求解轴 8192 点，其余两轴 512 点，1 至 128 节点 | TridiagLU（Z 方向，GS 与 Jacobi 10 次迭代） | [pdf:p6–p7] |
| **Cirrus**（GPU 集群） | HPE SGI；36 个 GPU 节点，每节点 $4 \times$ NVIDIA V100 16 GB（BabelStream Triad 实测 821 GB/s），节点内 NVLink，节点间 FDR InfiniBand | MPI+CUDA；主机拷贝（HC，MPT 2.22）对比 GPU Direct（GD，OpenMPI 4.1.0）；仅沿求解轴 MPI 划分 | 每 GPU $512^3$ 网格点，1 至 32 GPU | 求解轴 2048 点，其余两轴 512 点（单 GPU 最大可容纳），1 至 32 GPU | 单 GPU 对比 cuSPARSE；多 GPU 无外部库对比 | [pdf:p6–p8] |

### 核心量化结果汇总
| 评测维度 | 配置与求解器 | 原文报告量化结果 | 证据 |
|---|---|---|---|
| **ARCHER2 单节点带宽** | Hybrid Thomas 前向与后向（X、Y、Z） | 前向：270.2 GB/s（X 与 Y）、225 GB/s（Z）；后向：307.7 GB/s（X）、275.8 GB/s（Y，原稿印为 `275.8 GB6s`）、268.5 GB/s（Z） | [pdf:p6] |
| **ARCHER2 弱扩展** | 方向差异；AG、GS、Jacobi、PCR | X 向比 Y 向慢至 $1.7\times$；TridSlv AG 与 GS 效率 60%，TridiagLU GS 48%–94%；Jacobi 整机 90%–98%（缩减阶段 92%–96%）；PCR 缩减阶段 70%–74%，求解轴至多 16 节点近理想扩展 | [pdf:p6] [pdf:p9] |
| **ARCHER2 强扩展** | 1 至 128 节点（Z 向） | $\le 8$ 节点现超线性扩展（102%–108%，TLB 与 LLC 缺失减少）；$>32$ 节点 Jacobi 80%、PCR 82%–56%；128 节点缩减求解占总时 60%（Jacobi）与 85%（PCR）；AG 与 GS 提前 OOM | [pdf:p6–p7] |
| **Cirrus 单 V100 带宽** | Tridsolver 对比 cuSPARSE | Tridsolver：458（X）、731（Y）、739 GB/s（Z）；cuSPARSE：`gtsv2StridedBatch` 525.5 GB/s（X）、`gtsvInterleacedBatch`（原稿拼写）725.6 GB/s（Z） | [pdf:p7] |
| **Cirrus 单 GPU 改进前向** | PCR 与 Jacobi 对比 AG（1 GPU） | 改进前向扫描（Algorithm 6）实现 $1.8\times$ 加速 | [pdf:p8–p9] |
| **Cirrus 弱扩展** | Y 与 Z 向（1 至 32 GPU） | 总时 0.13–0.21 s（Jacobi）、0.13–0.33 s（PCR），计算 0.13 s；通信占比 $\le 4$ GPU 为 $<8\%$（Jacobi）与 $<4\%$（PCR），$>4$ GPU 升至 22%–27% 与 27%–53% | [pdf:p8] |
| **Cirrus 强扩展** | 1 至 32 GPU | $\le 4$ GPU 效率 $>93\%$；$>4$ GPU 降至 55%–66%（Jacobi）与 39%–57%（PCR）；32 GPU 通信占比 72%（Jacobi）与 86%（PCR） | [pdf:p8–p9] |
| **GD 对比 HC 加速** | Jacobi 与 PCR | 弱扩展最高 $1.69\times$；强扩展最高 $3.25\times$ | [pdf:p8–p9] |
| **GPU 对比 CPU 节点** | Y 与 Z 向（V100 对比 ARCHER2 节点） | 单卡比单节点快 $4.6\times$；32 GPU 对比 32 节点收窄至 $3\times$（Jacobi）与 $2.1\times$（PCR） | [pdf:p8] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 印刷页 | 原文资产编号与章节 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 26 | 题名、作者、摘要、引言 | 研究动机、Xcompact3d 算例规模（$1024^3$ 每步 150 批）与百亿亿次背景 | 核对作者变音符号与 DOI |
| [pdf:p2] | 27 | Tridiagonal Systems Solver Algorithms；Eq. (1)–(2)；Alg. 1–2；Fn. a | 标量三对角定义、Thomas 与 PCR 伪代码、Zenodo 开源地址 | 核对 Alg. 1–2 原图负号 |
| [pdf:p3] | 28 | Fig. 1；Alg. 3–4；Hybrid Algorithms；Iterative Solutions | $M=4$ 缩减系统稀疏结构图（粗体）、混合前后向伪代码与带宽受限分析 | 查看缩减矩阵结构与 Alg. 3 符号 |
| [pdf:p4] | 29 | Alg. 5；Distributed Memory Algorithms | Jacobi 伪代码、TridiagLU 剖析、Tridsolver 四种分布式缩减策略 | 核对分布式通信模式差异 |
| [pdf:p5] | 30 | Alg. 6；3-D Applications；Evaluation（起始） | 单行缩减前向伪代码、3-D 访存布局、CPU `omp simd` 与 GPU `__shfl_xor()` 转置 | 核对 Alg. 6 负号与 3-D 优化 |
| [pdf:p6] | 31 | Evaluation；Weak & Strong Scaling—ARCHER2；Fn. b–c | ARCHER2 与 Cirrus 规格、评测口径、单节点带宽与弱扩展效率 | 核对实验口径与弱扩展数字 |
| [pdf:p7] | 32 | Fig. 2(a)–(d)；Strong Scaling—ARCHER2（续）；Weak—Cirrus（起始） | ARCHER2 弱与强扩展四联折线图（含 AG 与 GS 8 节点 OOM）、单 V100 对比 cuSPARSE | 核查各求解器曲线趋势与 OOM 节点 |
| [pdf:p8] | 33 | Fig. 3(a)–(d)；Weak & Strong Scaling—Cirrus | Cirrus 弱与强扩展四联图（X、Y、Z 与 HC 对比 GD）、4 GPU 拐点与通信占比 | 核查 4 GPU 跨节点拐点与曲线形态 |
| [pdf:p9] | 34 | Strong—Cirrus（续）；Conclusion；Acknowledgments；Ref. 1–7；Fn. d–h | 强扩展通信占比、GD $3.25\times$ 加速、结论与 OPS 集成及资助信息 | 核对结论数值与开源脚注 |
| [pdf:p10] | 35 | References 8–12；Author Biographies | 核心基线文献（TridiagLU、ADI、BabelStream、OPS、OpenSBLI）与作者简介 | 追溯基线出处与作者背景 |
