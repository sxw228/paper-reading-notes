# Shifted frequency analysis based, faster-than-real-time simulation of power systems on graphics processing unit

**作者**：Junjie Zhang, Marcel Mittenbühler, Andrea Benigni
**出处**：International Journal of Electrical Power and Energy Systems, Vol. 159, Article 110014
**年份**：2024
**DOI**：10.1016/j.ijepes.2024.110014
**Zotero key**：SX8S4SN6

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
可再生能源与电力电子器件大规模接入导致电力系统仿真规模扩大、步长缩小，而常规电磁暂态（EMT）及动态仿真中每步更新 LU 分解会制约可扩展性 [pdf:p1 Sec. 1]。此外，既有 GPU 仿真方案多局限于单一厂商 CUDA 生态，并行元件写回节点注入向量时易产生数据竞争（锁或原子操作会严重拖慢性能），且对数据并行与任务并行的协同发掘不足 [pdf:p2 Sec. 1]。本文结合移频分析（SFA，动态相量）与基于延迟的线性多步复合法（LB-LMC），提出同时利用数据并行、任务并行与图关联矩阵无锁归约的跨厂商 GPU 超实时（FTRT）电力系统仿真框架 [pdf:p1–p2 Sec. 1]。

### 1.2 核心方法与架构机制
1. **SFA 建模与 LB-LMC 粗粒度解耦**：利用 Hilbert 变换构造解析信号并频移 $-f_s$ 至零频（动态相量），从而在保留电磁暂态特性的同时支持更大仿真步长（最高测试至 1 ms）[pdf:p2 Sec. 2.1]、[pdf:p5 Sec. 5.2]。采用 LB-LMC 方法将系统解耦为**元件步**（非线性动态元件用显式积分并行求解受控电流/电压源）与**网络步**（线性网络用隐式积分与改进节点分析 MNA 求解，避免每步重新 LU 分解）[pdf:p1–p3 Sec. 1, Sec. 2.2, Eq. (4)–(6)]。
2. **数据并行、图安全归约与任务并行**：全流程驻留 GPU 以免主机–设备每步通信 [pdf:p3 Sec. 3.1]。元件步按元件类型设计 SIMT 计算核，每线程处理一个同类元件实例以保持线程同质性 [pdf:p3 Fig. 1, Sec. 3.1]。为消除多元件接入同一母线写入右端向量 $b$ 的数据竞争，引入**图关联矩阵归约步**：将网络映射为有向图 $G=(V,E)$，各动态元件并发写入独立输出向量 $e$，再通过稀疏关联矩阵 $D$ 的矩阵–向量乘 $b=De$ 无锁汇聚（调用 cuSPARSE/rocSPARSE）[pdf:p3 Fig. 2, Sec. 3.2, Eq. (7)]、[pdf:p7–p8 Sec. 6.3]。在更高层级，离线分析核间数据依赖构建任务图，将无数据竞争的核提交至不同命令队列/流并通过事件同步实现并发执行（在 2× IEEE-118 算例上带来约 17%–20% 额外提速）[pdf:p4 Fig. 3, Sec. 3.3]、[pdf:p7 Sec. 6.2, Table 3]。
3. **编译期跨厂商转译层**：程序基于 OpenCL 编写以保障可移植性，并通过扩展 CLCudaAPI 与编译指令工具在**编译期**将 OpenCL 主机 API 与内核零运行时开销地转译为 NVIDIA CUDA（NVRTC + cuBLAS/cuSPARSE）或 AMD HIP/ROCm（clang + rocBLAS/rocSPARSE），从而同时兼容多厂商 GPU 并直接调用厂商优化数学库 [pdf:p4–p5 Sec. 4.2, Fig. 4]。

### 1.3 验证边界与未报告项
- **已验证范围**：精度验证在 IEEE 14 节点系统（$t=0.1\ \text{s}$ 断开 Line\_0001\_0005，仿真 20 s）上对比 DIgSILENT PowerFactory 50 μs EMT 基准，并评估 SFA 在 100 μs、500 μs、1 ms 步长下相对 50 μs SFA 的重建信号误差 [pdf:p5–p7 Sec. 5.1–5.2, Fig. 6–8, Table 1–2]。性能与 Roofline 扩展性验证在 2× 至 64× IEEE-118 互联合成电网（最大 64× 含 7552 节点、3328 台同步机、43 456 个动态元件）上展开，对比单核自动向量化 Eigen+OpenBLAS 串行基线 [pdf:p4 Sec. 4.1]、[pdf:p7–p9 Sec. 6, Fig. 9–11, Table 3–6]。
- **明确局限与未报告项**：作者指出，当电网中元件类型高度异构、同类元件数量稀少时，按元件类型划分的 SIMT 数据并行效率会受限，需更多依赖任务并行与更复杂元件实现 [pdf:p9–p10 Sec. 7]。此外，性能测试仅包含同步机、电感与电容，未纳入电力电子变流器高频开关模型或故障导致导纳矩阵变化的场景；未报告单卡显存占用与多 GPU 扩展实测数据 [pdf:p7 Sec. 6.2]、[pdf:p9–p10 Sec. 7]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **SFA 解析信号与频移** [pdf:p2 Eq. (2)–(3)]：$x_a(t)=x(t)+j\mathcal{H}[x(t)]$，$x_{a\text{-shifted}}(t)=x_a(t)\cdot e^{-j\omega_s t}=A(t)e^{j\theta}$；信号重建与相对绝对误差 $a(t)=\operatorname{Re}\{\langle a\rangle(t)e^{j\omega_c t}\}$，$e(t)=\left|\frac{a(t)-a(t)_{ref}}{a(t)_{ref}}\right|$ [pdf:p5 Eq. (8)–(9)]。
- **LB-LMC 元件步、图归约步与网络步** [pdf:p2–p3 Eq. (4)–(7)]：受控源更新 $I_n(k+1)=\mathbf{f}(v(k),i(k),x(k),u(k),k)$、$V_n(k+1)=\mathbf{f}(\cdot)$；图归约 $b=De(V_n(k+1),I_n(k+1))$；MNA 求解 $YX(k+1)=b$。
- **超实时因子与 Roofline 指标** [pdf:p8 Sec. 6.3–6.4]：$k_{ft}=h/\bar{t}_{step}$（$h$ 为步长，$\bar{t}_{step}$ 为单步平均耗时）；计算强度 $I=W/Q\ [\text{FLOP/byte}]$，吞吐 $P=W/T\ [\text{FLOP/s}]$（Table 5–6 给出 FP64 复数运算及电容/电感、同步机、稀疏归约、网络步的 $W, Q_r, Q_w$ 估算）[pdf:p8–p9 Table 5–6]。

### 2.2 实验硬件与软件栈配置
- **服务器平台**：双路 AMD EPYC 7H12 CPU（2.6 GHz 基频，每颗 64 核，关闭超线程），256 GB DDR4 3200 MHz 内存；1 块 NVIDIA A100-40 GB GPU，1 块 AMD MI100 GPU [pdf:p7 Sec. 6]。
- **软件环境**：Ubuntu 20.04.5 LTS（内核 5.15.0-67-generic），CUDA Toolkit 11.8.89，AMD HIP 5.1 / ROCm 5.1，C++17（ROCm 用 clang 10.0.0，其余用 GCC 9.4.0 最高优化）；CPU 串行基线采用单线程 Eigen 3.3.7-2 + OpenBLAS（启用 SIMD 自动向量化，且不含归约步开销）[pdf:p4 Sec. 4.1]、[pdf:p7 Sec. 6 & 6.1]。

### 2.3 核心量化结果

**表 A：IEEE 14 节点断线扰动下重建电压相对绝对误差 $e(t)$** [pdf:p5 Table 1–2]

| 统计窗口 | 100 μs（vs 50 μs SFA） | 500 μs（vs 50 μs SFA） | 1 ms（vs 50 μs SFA） | 50 μs SFA vs PowerFactory EMT |
| :--- | :--- | :--- | :--- | :--- |
| 事件后第 1 周期 $t\in[0.1,0.116]\ \text{s}$ 均值 / 中位数 | $2.46\times 10^{-3}$ / $1.04\times 10^{-4}$ | $9.06\times 10^{-3}$ / $3.11\times 10^{-4}$ | $1.26\times 10^{-2}$ / $3.75\times 10^{-3}$ | $1.38\times 10^{-1}$ / $8.84\times 10^{-2}$ |
| 事件后 10 周期 $t\in[0.26,0.276]\ \text{s}$ 均值 / 中位数 | $1.72\times 10^{-5}$ / $1.94\times 10^{-5}$ | $7.11\times 10^{-5}$ / $7.87\times 10^{-5}$ | $1.50\times 10^{-4}$ / $1.54\times 10^{-4}$ | $9.73\times 10^{-4}$ / $1.08\times 10^{-3}$ |

**表 B：CUDA + cuBLAS/cuSPARSE（NVIDIA A100）在 IEEE-118 扩展电网上的性能汇总** [pdf:p8 Table 4]

| 电网规模（IEEE-118 倍数） | 2× | 4× | 8× | 16× | 32× | 64× |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 最小超实时步长 $dt_{\min}$ | 0.17 ms | 0.17 ms | 0.27 ms | 0.50 ms | 1.37 ms | 4.82 ms |
| 1 ms 步长下超实时因子 $k_{frt}$ | 5.91 | 5.86 | 3.66 | 2.00 | 0.73 | 0.21 |
| 相对单核优化串行加速比 | 2.24× | 12.12× | 26.44× | 46.53× | 65.03× | 82.16× |

- **任务并行收益（2× IEEE-118）**：HIP(ROCm) 单步平均耗时由 0.576 ms 降至 0.493 ms（1.17×）；CUDA 由 0.203 ms 降至 0.169 ms（1.20×）[pdf:p7 Table 3]。
- **Roofline 性能**：4× IEEE-118 起 GPU 实际吞吐即超过单核 CPU 理论 FP64 峰值；在大规模电网下 A100 趋近 HBM 内存带宽上限，实测接近 1 TFLOPS [pdf:p8–p9 Sec. 6.4, Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心图表/公式定位 | 何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. 1] | 标题、作者、摘要、Sec. 1 引言 | 核对 SFA+LB-LMC 动机及与动态并行 [14]、细粒度并行 [7,13] 的差异定位 |
| [pdf:p2 Sec. 1–2] | Sec. 1 三大贡献、Sec. 2 & 2.1–2.2（SFA 与 LB-LMC 推导）、Eq. (1)–(4) | 核对 Hilbert 移频推导及本文任务并行与文献 [12,13] 的区别说明 |
| [pdf:p3 Sec. 2–3] | Eq. (5)–(7)、Fig. 1（SIMT 元件核设计）、Fig. 2（有向图与关联矩阵 $D$ 示例）、Sec. 3.1–3.2 | 核对图安全归约矩阵 $D$ 的构造实例与 MNA 方程形式 |
| [pdf:p4 Sec. 3–4] | Fig. 3（离线任务图与多队列同步）、Sec. 3.3、Sec. 4.1–4.2 | 核对任务并行调度机制、单核 SIMD 基线设定与编译期转译实现 |
| [pdf:p5 Sec. 4–5] | Fig. 4（OpenCL→CUDA/HIP 编译期转译架构）、Fig. 5（CPU SIMD 示意）、Sec. 5.1–5.2、Eq. (8)–(9)、Table 1–2 | 核对跨厂商转译层框图与 IEEE 14 节点不同步长误差汇总表 |
| [pdf:p6 Sec. 5] | Fig. 6（PowerFactory IEEE 14 节点图）、Fig. 7（断线后电流/转速/电压/电磁转矩对比波形） | 核对 SFA 与 PowerFactory EMT 暂态波形吻合细节 |
| [pdf:p7 Sec. 5–6] | Fig. 8（Bus 5 电压幅值及误差随步长演变）、Fig. 9（IEEE-118 串联扩展图）、Sec. 6 & 6.1–6.3、Table 3 | 核对软硬件版本号、43 456 个动态元件规模及任务并行 1.17×/1.20× 实测表 |
| [pdf:p8 Sec. 6] | Fig. 10（6 种后端单步耗时与加速比曲线）、Table 4（$dt_{\min}, k_{frt}$, 加速比）、Table 5（FP64 算强）、Sec. 6.3–6.4 | 核对 A100/MI100 与 OpenCL/CUDA/ROCm 稠密/稀疏 BLAS 全面对比数据 |
| [pdf:p9 Sec. 6–7] | Fig. 11（CPU/GPU Roofline 模型）、Table 6（各阶段 $W, Q_r, Q_w$ 估算）、Sec. 7 结论与局限 | 核对内存带宽瓶颈结论（近 1 TFLOPS）与元件异构性局限声明 |
| [pdf:p10 References] | References [1]–[34] | 核对 SFA、LB-LMC、CLCudaAPI 与 Roofline 原始文献 |
