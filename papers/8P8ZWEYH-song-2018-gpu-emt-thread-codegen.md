# Efficient GPU-Based Electromagnetic Transient Simulation for Power Systems With Thread-Oriented Transformation and Automatic Code Generation

**作者**：Yankan Song, Ying Chen, Shaowei Huang, Yin Xu, Zhitong Yu, Wei Xue
**出处**：IEEE Access, Vol. 6, pp. 25724–25736
**年份**：2018
**DOI**：10.1109/access.2018.2833506
**Zotero key**：8P8ZWEYH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：全 GPU 电磁暂态（EMTP 类）仿真在早期实现中存在两大瓶颈：一是按多端口电气元件类型分配线程导致 warp 内指令发散与跨 warp 负载不均（线程异构性）；二是基于 `while` 循环的统一分层有向无环图（LDAG）控制系统核函数在每层执行时引入多层寻址与高额访存开销，且需为不同层预留线程组导致单块可用算力受限、难以扩展用户自定义元件 [pdf:p2 Sec. I]、[pdf:p3–p4 Sec. II-B]。

**方法机制**：
1. **电气系统面向线程的归一化变换（FMA 均质化）**：将任意 $m$ 端口电气元件的状态空间方程 $\dot{\mathbf{x}} = \mathbf{Ax} + \mathbf{Bu}$ 经线性状态扩展变换为 $\dot{\mathbf{z}} = \mathbf{Kv},\,\mathbf{y} = \mathbf{Nz} + \mathbf{Du}$，要求矩阵 $\mathbf{K}$ 每行仅含一个非零元、$\mathbf{N}$ 仅含 $0,1,-1$，从而将变压器等复杂元件统一拆解为电阻、电感、电容、半互感与受控源等一维原语电气元件 [pdf:p5–p6 Sec. III-A, Table 1, Fig. 6]。每个原语元件由 1 条 GPU 线程在单一 SIMT 组内执行统一融合乘加（FMA）计算支路电流与诺顿历史电流，并通过共享内存 `atomicAdd` 汇总节点注入电流；网络方程求解按规模自适应切换：小规模（$N_e < 10$）预存节点阻抗稠密逆矩阵执行 `gemv`，大规模采用预分解稀疏右看 LU 的前后代回 [pdf:p5–p7 Sec. III-A, Fig. 5]、[pdf:p10 Sec. IV-D1]。
2. **控制系统 LDAG 分层与同构聚类**：在代数反馈环插入单步时延以构建无环图，采用最长路径搜索得到最小层高 $h$ 的分层拓扑；同层同类原语控制指令归为 SIMT 组并发执行，层间通过共享内存（超限时回退全局内存）与同步屏障交换数据并复用线程 [pdf:p7–p8 Sec. III-B, Fig. 7–9]。
3. **电气与控制 GPU 核函数自动代码生成**：仿真前针对具体算例运行代码生成工具并经 NVCC 编译为静态二进制：电气核自动分配全网 $Th$ 条均质线程并拼接节点方程求解代码；控制核按 DAG 同构性将独立子图聚类为 $n$ 组映射至 $n$ 个线程块，将原 `while` 层循环完全展开写死到指令流中，消除指令寻址、减少条件分支并释放每块全部线程资源（单块并发线程组 GPB 由 9 提升至 15）[pdf:p6 Algorithm 1]、[pdf:p8–p9 Sec. III-B3–4, Algorithm 2, Fig. 10]、[pdf:p11 Sec. IV-D2]。

**已验证边界、前提与未报告项**：
- **验证范围**：基于多套 IEEE 33 节点配电网互联（$N_e=1\text{–}30$，单相节点 195–5,763）并接入光伏逆变器（$N_c=1\text{–}300$，最多 23,400 条控制原语，层数 34），在 NVIDIA K20x 与 P100 上与 PSCAD/EMTDC、多核 CPU（P1）、CPU-GPU 混合（P2）及循环核全 GPU（P3）对比，验证单相 20% 电压跌落与辐照度 1000→600 W/m² 突变工况 [pdf:p9–p11 Sec. IV]。
- **关键前提与局限**：逆变器采用平均值模型（AVM）以维持节点电导矩阵恒定，且全部 LU 分解或求逆在仿真前离线完成，**不计入单步耗时 $T_1$**，因此未验证高频开关变拓扑重分解场景 [pdf:p9 Sec. IV-B]、[pdf:p10 Sec. IV-D1]；控制系统单层原语数受限于单线程块上限 1,024，超过则当前算法失效 [pdf:p11 Sec. IV-E1]；测试基于单卡独占理想环境，作者指出多 GPU 分区与多任务批处理尚待后续研究 [pdf:p12 Sec. V]。
- **未报告项**：未给出精度验证（Fig. 13）的定量误差指标（如最大相对误差或 RMSE），仅给出波形目视一致对比；未报告自动代码生成与 NVCC 预编译耗时，亦未给出精度验证算例的具体仿真步长（实时基准测试明确取 50 μs 与 100 μs）[pdf:p10 Sec. IV-C, Fig. 13]、[pdf:p11 Sec. IV-E2]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**：
- **状态扩展归一化变换**：由 $\dot{\mathbf{x}}=\mathbf{Ax}+\mathbf{Bu},\,\mathbf{y}=\mathbf{Cx}+\mathbf{Du}$ 引入 $\mathbf{x}=\mathbf{Mz},\,\mathbf{MKv}=\mathbf{Ax}+\mathbf{Bu},\,\mathbf{N}=\mathbf{CM}$ 得 $\dot{\mathbf{z}}=\mathbf{Kv},\,\mathbf{y}=\mathbf{Nz}+\mathbf{Du}$（$p \ge n, q \ge m$）[pdf:p5 Sec. III-A1, Eq. (4)–(6)]。
- **原语电气元件统一 FMA 递推**：$i_b(t) = G_b u_b(t) + i_{ne}(t-\Delta t)$，$i_{ne}(t+\Delta t) = A u_b(t) + B i_b(t)$；对应参数：电阻 $(1/R,0,0)$、电感 $(\Delta t/(2L), G_b, 1)$、电容 $(2C/\Delta t, -G_b, -1)$、半互感 $(\Delta t/(2M_{12}), G_b, 1)$、受控源 $(1/r, -, -)$ [pdf:p5 Table 1, Sec. III-A1]。
- **算例规模公式**：单相电气节点 $3+192N_e+11N_c$；原语电气元件 $3+480N_e+17N_c$；原语控制元件 $78N_c$；LDAG 层数 $34$ [pdf:p10 Table 3]。

**软硬件测试环境**：
- **CPU**：Intel Xeon E5-2620（12 核，2.0 GHz，32 GB / 1.6 GHz，Linux），P1 使用 Intel MKL [pdf:p9 Sec. IV-A, Table 2]。
- **GPU 1**：NVIDIA K20x（Kepler，2688 CUDA 核心，732 MHz，5 GB GDDR5）[pdf:p9 Table 2]、[pdf:p10 Sec. IV-D1]。
- **GPU 2**：NVIDIA P100（Pascal，3584 CUDA 核心，1.3 GHz，12 GB HBM2），NVCC 编译，NVIDIA Profiler 测时 [pdf:p9 Table 2]、[pdf:p10 Sec. IV-D]。

**核心效率与实时性量化表**：

| 测试维度 | 算例规模 | P1 (CPU) | P3 (GPU1 循环核) | P4 (GPU1 K20x) | P4 (GPU2 P100) | 证据定位 |
| --- | --- | --- | --- | --- | --- | --- |
| 电气系统 $T_1 / T_2$ (μs) | $N_e=1$（195 节点） | 14.3 / 63.7 | 10.5 / 38.6（97 线程） | 10.5 / 21.5（483 线程） | **7.3 / 11.2**（483 线程） | [pdf:p11 Table 4] |
| 电气系统 $T_1 / T_2$ (μs) | $N_e=10$ | 224.6 / 745.3 | 191.5 / 96.6（961 线程） | 191.5 / 40.2（4803 线程） | **136.6 / 17.3**（4803 线程） | [pdf:p11 Table 4] |
| 电气系统 $T_1 / T_2$ (μs) | $N_e=30$（5,763 节点） | 512.2 / 2167 | 414.6 / 272.9（2881 线程） | 414.6 / 77.2（14403 线程） | **378.6 / 41.2**（14403 线程） | [pdf:p11 Table 4] |
| 控制系统单步耗时 (μs) | $N_c=1$（$N_e=1$） | 25.5 | 69.3（GPB=9） | 53.1（GPB=15） | **22.8**（GPB=15） | [pdf:p11 Table 5] |
| 控制系统单步耗时 (μs) | $N_c=50 / 100$ | 1235 / 2486 | 151.3 / 196.4 | 94.5 / 94.7 | **23.5 / 55.8** | [pdf:p11 Table 5] |
| 控制系统单步耗时 (μs) | $N_c=300$（23,400 原语） | 7315 | 428.1 | 225.7 | **117.6** | [pdf:p11 Table 5] |
| 整步实时边界（$N_e=1$） | $\Delta t=50\,\mu\text{s}$ 与 $100\,\mu\text{s}$ | 非实时 | — | 较 P1 显著加速 | **50 μs 达标 ≤50 PV；100 μs 达标 ≤100 PV** | [pdf:p11–p12 Sec. IV-E2, Fig. 14] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表 / 公式定位 | 页面核心内容与回查价值 |
| --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. I | 论文元信息、资助（NSFC 51607100/91530323、SGCC）与传统 EMTP 粗粒度并行局限 |
| [pdf:p2] | Sec. I (cont.), Sec. II-A | 既有 GPU EMTP 综述、两大贡献（原语 FMA 变换+代码自动生成）与 CUDA 多级并行模型 |
| [pdf:p3] | Fig. 1, Fig. 2, Sec. II-A–B1, Eq. (1)–(3) | GPU 多级执行模型、EMTP 三步串行流程与传统多端口诺顿等效并行公式 |
| [pdf:p4] | Fig. 3, Sec. II-B1–2, Sec. III | 控制系统 LDAG、竞争机制与循环核对比示意图，以及线程异构与寻址开销分析 |
| [pdf:p5] | Table 1, Fig. 4, Sec. III-A1, Eq. (4)–(6) | 原语电气元件统一计算公式表（Table 1）、全仿真框架图（Fig. 4）与状态空间扩展变换 |
| [pdf:p6] | Fig. 5, Fig. 6, Algorithm 1, Sec. III-A2–3, Eq. (7)–(8) | 电气核 SIMT 线程结构、单相变压器拆解示例与电气代码自动生成算法（Algorithm 1） |
| [pdf:p7] | Fig. 7, Fig. 8, Sec. III-A3, Sec. III-B1 | 稠密逆/稀疏 LU 求解切换说明、控制系统分层 DAG 拓扑与 SIMT 线程复用结构图 |
| [pdf:p8] | Fig. 9, Algorithm 2, Sec. III-B2–4 | V-Q 控制器 5 层 LDAG 变换实例（Fig. 9）与控制核同构聚类/代码自动生成算法（Algorithm 2） |
| [pdf:p9] | Table 2, Fig. 10, Fig. 11, Fig. 12, Sec. IV-A–B | 循环核与展开核对比、CPU、K20x 与 P100 硬件表（Table 2）、IEEE 33 节点及 AVM 光伏拓扑图 |
| [pdf:p10] | Table 3, Fig. 13, Sec. IV-C–D2 | 算例规模表（Table 3）、PSCAD 与 P1–P4 电压/电流及光伏直流响应精度对比波形（Fig. 13） |
| [pdf:p11] | Table 4, Table 5, Sec. IV-D2–E2 | 电气与控制系统单步耗时主表（Table 4–5）、1024 线程/块上限与 50/100 μs 实时规模结论 |
| [pdf:p12] | Fig. 14, Sec. V, References [1]–[28] | 含光伏配电网单步总耗时与加速比曲线（Fig. 14）、单卡/多任务局限讨论与全部参考文献 |
| [pdf:p13] | Biographies | 六位作者（清华大学、北京交通大学、清华能源互联网研究院）简介 |
