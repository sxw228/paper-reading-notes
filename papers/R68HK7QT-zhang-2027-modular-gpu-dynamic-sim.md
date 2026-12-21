# A Modular Approach for GPU-Accelerated Dynamic Simulation of Multi-Energy Systems

**作者**：Junjie Zhang, Yifei Lu, Thiemo Pesch, Andrea Benigni
**出处**：IEEE Open Access Journal of Power and Energy, vol. 14, pp. 109–121
**年份**：2027
**DOI**：10.1109/oajpe.2026.3753990
**Zotero key**：R68HK7QT

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：现有电力与多能系统动态仿真器将元件模型、数值求解器与硬件后端紧耦合，导致扩展新物理域、切换显/隐式求解器及利用 GPU/HPC 集群的成本高昂 [pdf:p1–p2 Sec. I]。

**方法机制**：
- **统一多能建模与解耦盖章接口**：电网基于修正节点分析（MNA）描述，天然气等非电域守恒 PDE 经空间离散后以电类比等效电路转为 DAE，支持单求解器混合仿真或经编排层协同仿真（co-simulation）[pdf:p2–p3 Sec. II-A, Fig. 1–Fig. 2]。统一接口将线性/非线性拆分并与求解器解耦：显式方案为源自 LB-LMC 的半显式直接求解器（SEDS），非线性元件显式积分、线性元件隐式伴随电阻盖章，固定步长且无拓扑变化时左端导纳矩阵恒定可复用分解或求逆 [pdf:p3–p4 Sec. II-B1]；全隐式方案保留连续方程盖章入 $M, A$，以 BDF 离散和牛顿法求解，非线性元件提供残差及可选解析雅可比 [pdf:p4–p5 Sec. II-B2, Sec. II-C]。
- **OOD+DOD 数据中心架构**：开源实现 XNetSim 初始化阶段用 OOD 并行填充连续缓冲区与全局矩阵；仿真阶段用 DOD，不存数据的元元件（meta-component）直接对设备端连续数组发起 JIT 核函数，除读取解外无主机—设备传输 [pdf:p2 Sec. I]；[pdf:p5–p6 Sec. III, Fig. 3]。复数变量（如 SFA）可拆分为实虚部形成统一实数内存布局 [pdf:p5 Sec. III-B1]。
- **空时并行与硬件抽象**：空间并行（PinS）分元件步与网络步，同节点注入竞争采用原子操作或图方法处理 [pdf:p7 Sec. IV-A, Alg. 1]；头文件级硬件抽象层封装 CUDA、HIP/ROCm、OpenCL 的主机/设备 API [pdf:p7–p8 Sec. IV-B, Fig. 7]；时间并行（PinT）基于 XBraid 两级 MGRIT，以 GPU PinS 为细传播子，并通过 NVIDIA MPS 在单 GPU 上共享多 PinT 进程 [pdf:p7–p8 Sec. IV-C, Fig. 6, Alg. 2]；[pdf:p12 Sec. V-D]。

**验证边界与未报告项**：
- 已验证基于 SFA 的 SEDS 在 14–1888 节点纯电网及电—气耦合（含氢浓度追踪）上的超实时（FTRT）性能，并与 PowerFactory 做了 IEEE-14 线路 L1to5 开断转速曲线目视对比（未给定量误差）[pdf:p3 Sec. II-A]；[pdf:p8–p11 Sec. V]。
- 作者明示局限：全隐式求解器（SUNDIALS IDA）与氢气追踪求解器仅在 CPU 运行，耦合加速采用“电网 GPU + 气网 CPU”异构后端；显/隐式自适应切换缺失；PinT 收敛的系统分析与 FPGA 后端留待后续 [pdf:p8 Sec. IV-C]；[pdf:p11–p12 Sec. V-D, Sec. VI]。
- **未报告项**：SEDS GPU 网络步线性求解具体算法/库、IEEE-14 对比数值误差、scigrid-de 元件明细、单机 5 s 基准精确数值表，以及电—气耦合正文称 $t=560\text{ min}$ 断线而 Fig. 10b 横轴为 125–325 min 的差异说明 [pdf:p9–p11 Sec. V-B–V-D, Fig. 10–Fig. 11]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 统一系统与拆分：$F(x,\dot{x},y)=0$，$YV=I$；$M\dot{x}_L+Ax_L-b=0$，$\dot{x}_N=f_x(x_N,x_L)$，$b=f_b(x_N)$，$\operatorname{rank}(M)=r<n_L$，瞬时 EMT 取 $\mathbb{K}=\mathbb{R}$，SFA/相量取 $\mathbb{K}=\mathbb{C}$ [pdf:p2–p3 Eq. (1)–(5)]。
- 显式 SEDS（LB-LMC）：$(M+h\tilde{\gamma}A)x_L^{k+1}=\tilde{b}$，其中 $\tilde{Y}=M+h\tilde{\gamma}A$；节点注入聚合 $b_k=\sum_{j=1}^{m_k} y_{o,j}$ [pdf:p4 Eq. (6)–(8)]；[pdf:p6 Eq. (16)]。
- 全隐式 BDF 与解析雅可比：$\sum_j \alpha_j x^{n+j}=hf(x^{n+j})$，牛顿步 $\mathcal{R}'(x)\Delta x=-\mathcal{R}(x)$，分块雅可比 $\mathcal{R}'(x)$ 四块分别为 $(-\partial f_N/\partial x_N + cI)$、$(-\partial f_N/\partial x_L)$、$(-\partial b_N/\partial x_N)$ 与 $(A+cM)$（其中 $c=\alpha_j/h$）[pdf:p4 Eq. (9)–(13)]。
- SFA 电容盖章：显式 $i_{k+1}=(C/h-j\omega C)u_{k+1}-(C/h)u_k$；隐式 $C\dot{u}+j\omega Cu-i=0$ [pdf:p4 Eq. (14)–(15)]。

**实验配置**：
- 工业基线：PowerFactory 2022 SP2 (Build 22.0.5.0)，Intel i7-10700，Win10 LTSC [pdf:p10 Sec. V-D]。
- 独立服务器（5 s 基准）：AMD EPYC 7H12 + NVIDIA A100-PCIe (40 GB HBM2) [pdf:p11 Sec. V-D, Fig. 11]。
- JURECA 单节点：AMD EPYC 7742 + A100-SXM (40 GB HBM2e)，或 Xeon 8452Y + H100-PCIe (94 GB HBM2e) [pdf:p11 Sec. V-D]。
- JURECA PinTS：至多 4 节点（每节点 4×A100 + 2×EPYC 7742），scigrid-de（585 节点、852 活跃线路、总负荷 51754.1 MW，PyPSA 初始化），两级 MGRIT V-cycle、FCF 松弛、$\Delta t_f=1\ \mu\text{s}$、$\Delta t_c=500\ \mu\text{s}$、$k_c=500$、残差容限 $1\times 10^{-4}$ [pdf:p9 Fig. 9a]；[pdf:p12 Sec. V-D]。
- 耦合算例：IEEE-14（500 $\mu$s，SFA 复数导纳）+ 改进 Irish-13（1 s，氢追踪），Bus11–Node8 接 100 MW 电解槽，每秒同步 [pdf:p10 Sec. V-C]。

**核心量化表（原文精确值）**：

1. 元件级 GPU 基准（$k=32, n=4096$，OOD / DOD）[pdf:p6 Table 1]：

| 算子 | 单步 [ms] | 吞吐 [Mstate/s] | 有效带宽 [GB/s] | 加速比 |
|---|---|---|---|---|
| RK4 | 32.240 / 0.247 | 4.1 / 530.8 | 0.2 / 20.5 | 1.0× / 130.6× |
| axpy | 10.348 / 0.0104 | 12.7 / 12551.2 | 0.2 / 687.4 | 1.0× / 990.9× |
| $\ell_2$-norm | 10.399 / 0.0154 | 12.6 / 8499.0 | 0.1 / 192.8 | 1.0× / 674.3× |

2. JURECA 单节点 20 s SEDS 电网仿真（500 $\mu$s 步长，FTRT = 仿真时长 / 求解耗时）[pdf:p11 Table 2]：

| 算例 | 节点 (变量) | 后端 | 耗时 [s] | FTRT |
|---|---|---|---|---|
| case14 | 14 (196) | GPU (A100) / CPU | 4.476 / 1.452 | 4.469 / 13.774 |
| case118 | 118 (2556) | GPU (A100) / CPU | 4.498 / 23.179 | 4.446 / 0.863 |
| case118 (2×) | 236 (5119) | GPU (A100) / CPU | 4.582 / 61.093 | 4.365 / 0.327 |
| case118 (4×) | 472 (10245) | GPU (A100) / CPU | 5.303 / 192.621 | 3.772 / 0.104 |
| scigrid-de | 585 (8648) | GPU (A100) / CPU | 5.727 / 178.548 | 3.492 / 0.112 |
| case118 (8×) | 944 (20497) | GPU (A100) / CPU | 7.693 / 605.611 | 2.600 / 0.033 |
| case118 (16×) | 1888 (41001) | A100 / H100 / CPU | 18.321 / 14.504 / 2127.776 | 1.092 / 1.379 / 0.009 |

3. JURECA 单节点 30 s 电—气耦合（500 $\mu$s / 1 s，每秒同步）[pdf:p11 Table 3]：
- IEEE14–Irish13（14+13 节点）：GPU+CPU 7.410 s（FTRT 4.049），Seq. CPU 2.202 s（FTRT 13.623）。
- IEEE118(2×)–Irish13（236+13 节点）：GPU+CPU 8.020 s（FTRT 3.741），Seq. CPU 92.244 s（FTRT 0.325）。

4. 关键汇总与 PinTS 精度 [pdf:p11–p12 Sec. V-D, Fig. 12]：case118 (16×) 上 H100 较 A100 耗时降 21%，相对串行 CPU 加速超 146×；scigrid-de PinTS 在 $k_c=500$ 下 2 次迭代达残差 $4.83\times 10^{-6}$、相对 $L_2$ 误差 $6.02\times 10^{-7}$，$k_c=50$ 时 2 次迭代误差 $2.52\times 10^{-8}$，$k_c=2000$ 时 13 次迭代误差 $5.95\times 10^{-5}$，相对单 GPU PinS 额外加速约 3×。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 核心内容 | 何时回查 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、DOI、资助与背景挑战 | 核对元数据与问题界定 |
| [pdf:p2] | Sec. I–II-A, Eq. (1)–(3) | 三项贡献、XNetSim GitLab 链接、DAE/MNA 定义 | 查开源仓库与基础方程 |
| [pdf:p3] | Fig. 1–2, Eq. (4)–(5), Sec. II-B1 | 总体架构图、PDE 电类比电路图、SEDS/LB-LMC | 核对架构分层与耦合方式 |
| [pdf:p4] | Eq. (6)–(15), Sec. II-B1–II-C | LB-LMC 离散、BDF 残差与解析雅可比、SFA 电容盖章 | 核对矩阵盖章与雅可比 |
| [pdf:p5] | Sec. II-C, Sec. III–III-B2 | OOD+DOD 架构、并行初始化、状态分类、元元件 | 查数据结构与实虚部拆分 |
| [pdf:p6] | Fig. 3–5, Eq. (16), Table 1 | 数据中心流程、OOD/DOD 偏移与 GPU 耗时、Table 1 | 核对内存局部性与微基准 |
| [pdf:p7] | Sec. III-B4, Sec. IV, Alg. 1 | OOD/DOD 解释、PinS 伪代码、原子操作、XBraid | 查 PinS 同步与竞争处理 |
| [pdf:p8] | Fig. 6–7, Alg. 2, Sec. IV-C–V-A | 集群空时部署图、硬件抽象图、MGRIT 伪代码 | 核对 PinT/PinS 映射与抽象层 |
| [pdf:p9] | Fig. 8–9, Sec. V-B | IEEE-14 拓扑与 PowerFactory 对比、SciGRID 德国电网 | 核对波形与 Fig. 9a 规模 |
| [pdf:p10] | Fig. 10, Sec. V-C–V-D | IEEE-14+Irish-13 电解槽耦合动态、PowerFactory 配置 | 核对多能绑定与时间步 |
| [pdf:p11] | Fig. 11, Table 2–3, Sec. V-D | 单机 5 s 散点图、JURECA 电网表 Table 2 与耦合表 Table 3 | 查证全部 FTRT 与加速比 |
| [pdf:p12] | Fig. 12, Sec. V-D–VI, Ref. [1]–[7] | PinTS 加速曲线（MPS）、$k_c$ 误差、结论与局限 | 核对 PinTS 精度与局限 |
| [pdf:p13] | Ref. [8]–[31], Biographies | 参考文献与作者简介 | 追踪引文 [2][7][15][17][24] |
