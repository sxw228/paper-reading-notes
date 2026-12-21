# Real-Time Electromagnetic Transient Simulation of Multi-Terminal HVDC–AC Grids Based on GPU

**作者**：Jingfan Sun, Suman Debnath, Maryam Saeedifard, Phani R.V. Marthi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 68, No. 8, pp. 7002–7011
**年份**：2021
**DOI**：10.1109/tie.2020.3005059
**Zotero key**：KNNWTF78

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
大规模跨洲际多端柔性直流–交流混联电网（MTdc–ac）的高带宽控制与保护研究需要微秒级步长、全元件电磁暂态（EMT）精细建模 [pdf:p1–p2 Sec. I]。现有 CPU+FPGA 实时仿真平台每块高端 FPGA 仅能仿真约 1500–3000 个子模块（约 1 台 MMC），随终端数线性扩展成本高昂，且 FPGA 不擅长频变输电线路（ULM）的密集矩阵–向量运算；同时现有平台常将交流电网和输电线路简化并以较大步长运行 [pdf:p2 Sec. I, Table I]。本文提出基于 CPU-GPU 异构架构的 MTdc–ac 全网实时 EMT 仿真平台，在统一 $5\ \mu\text{s}$ 步长下同时实现详细 MMC、频变线路及同步机/变压器 EMT 仿真，达到 1 s 尺度上的实时速度 [pdf:p1–p3 Sec. I]。

### 1.2 核心方法与架构机制
1. **全网统一 EMT 建模**：以美国三端跨洲际 MTdc 电网（连接 WI、EI、ERCOT）为对象，含 3 台 MMC（每桥臂 400 个半桥子模块）、2 条 $\pm 320\ \text{kV}$ 直流线路/电缆（径向连接）、3 条交流线路、3 台同步机（含励磁与 TGOV1 汽轮机调速器）及 Y-$\Delta$ 变压器 [pdf:p3–p5 Fig. 1–4, Sec. II–III]。MMC 采用基于数值刚度的前向/后向欧拉混合离散详细等效模型，支持开关管闭锁态仿真 [pdf:p4 Sec. III-A, Eq. (1)–(3)]；交直流线路采用频变通用线路模型（ULM），以矢量拟合有理函数（通常低于 20 阶）离散为等效导纳与历史电流源 [pdf:p4 Fig. 3, Sec. III-B, Eq. (4)–(6)]；同步机 DAE 同样采用混合欧拉离散 [pdf:p4 Sec. III-C, Eq. (7)]。
2. **持久 GPU Kernel 与片上共享内存优化**：在 GPU 侧为 3 台 MMC 的 18 个桥臂启动 18 个持久（persistent）CUDA kernel，为 5 条交直流线路启动 5 个持久 kernel，核间通过全局内存通信 [pdf:p5–p7 Sec. IV-B–D, Fig. 9]。每桥臂的开关信号 $u$（400 个整型）与电容电压 $v_c$（400 个双精度）常驻 SM 片上共享内存（每核 $<10\ \text{KB}$，远低于 P100 单 SM 64 KB 上限）[pdf:p5 Sec. IV-B]。子模块均压排序（Algorithm 1）将 400 个电压按 32 线程 warp 分组，用 CUDA warp 级原语逐次选出前 $\Delta N_{\text{on}}$ 个极值，后续轮次仅重算发生状态变更的单个 warp（$\Delta N_{\text{on}}=3$ 时提速超 50%）；桥臂总电压求和同样采用 warp 级并行归约 [pdf:p6 Sec. IV-B, Algorithm 1]。线路核在共享内存分配反射电流延迟缓冲区与拟合参数矩阵（2/3/6 导体估算占用 5464 / 9264 / 25752 字节），以 $32\times 32$ 线程块均分为 16 个极点子块并行计算 [pdf:p6–p7 Fig. 7–8, Sec. IV-C]。
3. **CPU-GPU 乒乓同步与多核分工**：4 个 CPU 核通过 MPI 并行，其中 3 核分别求解 3 个交流子系统（同步机、变压器及对应 MMC 桥臂电流控制与桥臂电流微分方程），1 个专用核负责通过映射锁页主机内存（mapped pinned CPU memory）和双标志位乒乓协议每步与 GPU 交换数据（MMC 侧交换 $r_{\text{arm}}, v_{\text{arm}}$ 与 $m_{\text{arm}}, i_{\text{arm}}, v_s$）[pdf:p6–p7 Fig. 6, Fig. 9, Sec. IV-B & IV-D]。

### 1.3 验证边界与未报告项
- **已验证范围**：系统级离线对比 PSCAD/EMTDC 基准，包含正常工况（MMC2 施加 100 MW 有功调度指令并均分至 MMC1/MMC3）与 MMC1–MMC2 直流电缆中点极间短路故障，以及 MMC1 端永久性极间与单极接地故障（$t=1.05\ \text{s}$ 触发并闭锁子模块）[pdf:p7–p8 Sec. V-A–B, Fig. 10–13]。实时性能指 1 s 仿真总耗时低于 1 s（0.94 s / 0.97 s），作者明确指出尚未接入真实物理控制器开展硬件在环（HIL）测试，并将其列为未来工作 [pdf:p9 Table II, Sec. VI]。
- **未报告项**：未报告单步最坏执行时间（WCET）与每步抖动分布（jitter），未提供 PCIe/锁页内存通信延迟的独立测量值，未给出交流/直流线路具体长度、导体数与拟合阶数 $N_H, N_Y$，未给出同步机/变压器/MMC 具体电气参数值，亦未报告单卡成本估算公式中的具体采购单价。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **MMC 桥臂电流、桥臂电压与子模块电容电压** [pdf:p4 Eq. (1)–(3)]：$(L_o+L_s)\frac{di_{p,j}}{dt}-L_s\frac{di_{n,j}}{dt}=-(R_o+R_s)i_{p,j}+R_s i_{n,j}+\frac{V_{dc}}{2}-v_j-v_{cm}-v_{p,j}$（下桥臂同理）；$v_{y,j}=\sum_{i=1}^N[\{(1-S_{yi1,j})(1-S_{yi2,j})v_{cy,i,j}\operatorname{sgn}(i_{y,j})\}+S_{yi1,j}v_{cy,i,j}]$；$C_{SM}\frac{dv_{cy,i,j}}{dt}=-\frac{v_{cy,i,j}}{R_p}+S_{yi1,j}i_{y,j}+\operatorname{sgn}(i_{y,j})(1-S_{yi1,j})(1-S_{yi2,j})i_{y,j}$（$y\in\{p,n\}, j\in\{a,b,c\}$）。
- **频变线路（ULM）时域离散接口** [pdf:p4 Eq. (5)–(6)]：频域行波 $I_1 = Y_c V_1 - H(I_2 + Y_c V_2)$；时域端电流 $i_k = G\cdot v_k - i_{\text{hist},k}$，$i_{\text{hist},k}=\sum_{i=1}^m\left(\sum_{j=1}^{N_H} h_{j,i,k}\right)-\sum_{i=0}^{N_Y} y_{i,k}$（$k\in\{1,2\}$，$m$ 为模态组数，$N_H, N_Y$ 为 $H, Y_c$ 拟合阶数）。
- **同步机混合欧拉离散 DAE** [pdf:p4 Eq. (7)]：$(M-Ah)\cdot x[k]=M\cdot x[k-1]+hBu[k]$，状态 $x=\{\psi_d,\psi_q,E'_q,\psi_{1d},E'_d,\psi_{2q},I_d,I_q\}'$，输入 $u=\{V_d,V_q,E_{fd}\}'$。

### 2.2 实验硬件、配置与基线
- **硬件配置 1（商用级）**：IBM POWER8 CPU + NVIDIA Tesla P100 GPU（Pascal GP100，3584 CUDA 核，56 个 SM，每 SM 64 KB 共享内存，16 GB HBM2，FP64 5.3 TFLOPS / FP32 10.6 TFLOPS，PCIe 互联）[pdf:p5 Sec. IV-A]、[pdf:p9 Table II]。
- **硬件配置 2（消费级）**：Intel Core i5 CPU + NVIDIA GeForce GTX 1080 Ti GPU [pdf:p9 Table II]。
- **仿真步长与精度基线**：全网统一时间步长 $h=5\ \mu\text{s}$；双精度浮点（$v_c$ 明确声明为 double precision）[pdf:p1 Abstract]、[pdf:p5 Sec. IV-B]。精度基线为 PSCAD/EMTDC 离线仿真 [pdf:p7 Sec. V]。

### 2.3 核心量化结果

| 评测维度 | 测试对象/平台 | 量化指标与原文结果 | 证据出处 |
| :--- | :--- | :--- | :--- |
| 1 s 实时仿真耗时（商用平台） | IBM POWER8 + NVIDIA Tesla P100（$5\ \mu\text{s}$ 步长） | 0.94 s（快于实时） | [pdf:p9 Table II] |
| 1 s 实时仿真耗时（消费平台） | Intel Core i5 + NVIDIA GeForce GTX 1080 Ti（$5\ \mu\text{s}$ 步长） | 0.97 s（快于实时） | [pdf:p9 Table II] |
| 稳态/调度仿真误差 | 相对 PSCAD/EMTDC（100 MW 有功调度） | 有功、直流电压与电流误差 $<1\%$ | [pdf:p7 Sec. V-A] |
| 均压排序优化加速 | Algorithm 1 仅重算变更 warp（$\Delta N_{\text{on}}=3$） | 提速超过 50% | [pdf:p6 Sec. IV-B] |
| 单计算单元实时容量对比 | GPU 单 SM vs DSP [17] vs CPU 单核 [18]–[20]（$5\ \mu\text{s}$） | GPU 1000 SMs/arm/SM；DSP 425 SMs/arm/core；CPU 最佳 230 SMs/arm/core | [pdf:p9 Sec. V-C] |
| 单位硬件成本对比（作者估算） | 按“每仿真 SMs/arm·每步长成本”衡量 | GPU 成本仅为 CPU 平台的 $1/2$、FPGA 平台的 $1/10$ | [pdf:p9 Sec. V-C] |
| 线路核共享内存估算 | 2 / 3 / 6 导体 ULM 线路 | 5464 / 9264 / 25752 字节（$<64\ \text{KB}$/SM） | [pdf:p7 Sec. IV-C] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心图表/公式定位 | 何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Sec. I] | 标题、作者、摘要、Sec. I 引言 | 核对 4 项主要贡献声明、基金与作者单位信息 |
| [pdf:p2 Sec. I] | Table I（现有与本文 MTdc 实时仿真平台规格对比）、Sec. I | 核对文献 [17]–[24] 的步长、MMC 模型、子模块数与硬件平台横向对比 |
| [pdf:p3 Sec. II–III] | Fig. 1（美国跨洲际三端 MTdc 电网拓扑）、Fig. 2（三相 MMC 电路图）、Sec. II & III-A | 核对 WI/EI/ERCOT 三端径向连接结构与 MMC 桥臂电路符号 |
| [pdf:p4 Sec. III] | Sec. III-A–C、Eq. (1)–(7)、Fig. 3（频变线路时域等效电路） | 核对 MMC、ULM 与同步机离散方程及全部状态变量定义 |
| [pdf:p5 Sec. III–IV] | Fig. 4（TGOV1 调速器框图）、Fig. 5（CPU-GPU 硬件架构）、Sec. IV-A–B | 核对 P100 硬件参数、MMC 四子系统拆分与共享内存分配 |
| [pdf:p6 Sec. IV-B–C] | Fig. 6（MMC 混合仿真流程）、Fig. 7（线路仿真流程）、Algorithm 1（并行均压排序） | 核对持久 kernel 乒乓锁页通信逻辑与 warp 级极值选取算法 |
| [pdf:p7 Sec. IV–V] | Fig. 8（$32\times 32$ 线程块极点映射）、Fig. 9（全网 23 个 GPU kernel + 4 CPU 核总架构）、Sec. IV-C–D & V-A–B | 核对整网任务分配（18 MMC 核 + 5 线路核 + 3 交流核 + 1 通信核） |
| [pdf:p8 Sec. V-A–C] | Fig. 10–11（与 PSCAD 正常/故障波形对比）、Fig. 12–13（极间/单极接地故障与闭锁波形） | 核对行波捕捉效果、故障时刻 $t=1.05\ \text{s}$ 及子模块闭锁态电流/电压曲线 |
| [pdf:p9 Sec. V–VI] | Table II（1 s 实时仿真耗时）、Sec. V-C（容量与成本对比）、Sec. VI 结论、References [1]–[27] | 核对 P100 与 GTX 1080 Ti 实测耗时、1000 SMs/arm/SM 容量声明与成本比 |
| [pdf:p10 References] | References [28]–[39]、作者简介 | 核对参考文献及作者背景信息 |
