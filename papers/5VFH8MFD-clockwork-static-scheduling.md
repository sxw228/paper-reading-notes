# Clockwork: Resource-Efficient Static Scheduling for Multi-Rate Image Processing Applications on FPGAs

**作者**：Dillon Huff, Steve Dai, Pat Hanrahan
**出处**：2021 IEEE 29th Annual International Symposium on Field-Programmable Custom Computing Machines (FCCM)
**年份**：2021
**DOI**：10.1109/fccm51124.2021.00030
**Zotero key**：5VFH8MFD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
图像处理算法在高级语言或 DSL（Python、C++、Halide、Polymage、Hipacc）中常写为顺序循环嵌套，而高效 FPGA 加速器需以行缓冲（line-buffer）衔接的流式流水架构 [pdf:p1 Sec. I, Fig. 1]。现有硬件编译器存在三类局限：Halide-HLS、Rigel、Polymage-FPGA、Hipacc-FPGA 与 SODA 将各级独立调度并以级间 FIFO 互联，引入额外资源/能耗开销并阻碍跨级综合优化；Darkroom 与 SODA 不支持多速率（上/下采样）；Aetherling 虽支持多速率静态调度但规模难以超过约 5 级 [pdf:p1–p2 Sec. I–II, Fig. 2]。本文提出静态调度算法与全自动编译器 Clockwork，将数十级多速率应用编译为单一扁平静态调度模块，消除级间 FIFO 并保证固定延迟与无死锁 [pdf:p1 Sec. I]。

### 方法机制
Clockwork 输入循环嵌套序列与目标吞吐 $T$（pix/clk），输出面向 Vivado HLS 的可综合 C++，含四环节 [pdf:p3–p5 Sec. III]：
1. **多面体到 SDF 的循环融合**：避免 Farkas 引理生成难以硬件综合的任意仿射调度，借鉴 SDF 无限重复思想去掉迭代上界，将线性调度 $s(i)=q i + d$ 约简为平衡方程组；矩阵秩等于循环嵌套数减一时存在全正速率解 $q$，代入消去全称量词后用线性规划最小化 $d_C - d_P$ 以最小化重用缓冲 [pdf:p4 Sec. III-A, Eq. (1)–(9)]。
2. **吞吐驱动循环展开**：由速率 $q_P, q_C$ 按 $u_P = T q_P$ 展开生产者最内层，再按向上取整规则求下游展开因子 $u_C$（欠利用下游级低吞吐下无需复制 PE）；先展开最内层，再从外向内逐维投影依赖并增量融合 [pdf:p3 Sec. III] [pdf:p5 Sec. III-B–C, Eq. (10)]。
3. **多嵌套与分数步长处理**：循环层数不匹配时在内层填充单次迭代循环；含上采样分数步长时将平衡方程组同乘所有上采样因子的最小公倍数后求解 [pdf:p5 Sec. III-C]。
4. **单完美循环代码生成与缓冲优化**：用 ISL 做内存依赖分析，参考滑动窗口方法将重用缓冲优化为移位寄存器；因 ISL 内置代码生成器在数十级应用中常拆出多循环或复杂嵌套分支导致 Vivado HLS 依赖分析失效，作者自研代码生成器始终输出单一完美循环嵌套以稳定达到 $II=1$ [pdf:p3–p5 Sec. III, Fig. 6, Sec. III-D]。

### 精确边界条件
- **已验证范围**：Xilinx UltraScale+ VU9P（AWS F1，Vitis，AMI 1.8.1，250 MHz），验证 4 个纯模板应用（Blur 2 级、Sobel 3 级、CP 10 级、Jacobi 15 级，1080×1080、16-bit，1/16/32 pix/clk）和 3 个多速率应用（MP 1 级 128×128×64、GP 8 级与 SEF 53 级 1920×1080，16-bit，1–32 pix/clk），最大实测 141,419 LUTs（占片上 12.5%），全部达成 $II=1$ [pdf:p5–p7 Sec. IV, Table I–II]。
- **显式前置条件**：各循环嵌套须为模板（stride = 1）、上采样（stride < 1）或下采样（stride > 1），步长在索引变量上呈线性；输入按光栅顺序到达（$q \ge 1$）；平衡方程组须有全正速率解，否则编译报错退出 [pdf:p3–p5 Sec. III, Fig. 5, Eq. (3)–(6)]。
- **本文未涵盖或未报告**：不支持跨级资源共享与超大规模动态调度（列为未来工作）[pdf:p8 Sec. V]；未将 Clockwork 依赖信息直传 Vivado HLS，当“吞吐 × 级数”超 200 时 HLS 耗时陡增（SEF 32 的 HLS 耗时 36,348 s，依赖分析超 7 小时）[pdf:p7 Sec. IV-B, Table II]；因 SODA 不支持查表与坐标读取，CP 对比版简化了部分计算单元 [pdf:p6 Sec. IV-A]；未报告具体片上延迟周期数及非 16-bit 位宽结果 [pdf:p6–p7 Sec. IV-B]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
以 1D 提亮（生产者 $P$）接 2 倍下采样（消费者 $C$）为例，$s_P(j), s_C(i)$ 为仿射调度函数，$q_P, q_C \ge 1$ 为发放间隔（速率倒数），$d_P, d_C \ge 0$ 为启动延迟，$T$ 为目标吞吐（pix/clk），$u_P, u_C$ 为展开因子 [pdf:p4–p5 Sec. III-A–B]：
- **加强后的无限域依赖约束与线性展开** [pdf:p4 Eq. (2)–(5)]：
  $$s_C(i) \ge s_P(j)\ \forall i,\ \forall j \in [2i, 2i+1], \quad s_C(i)=q_C i + d_C,\quad s_P(j)=q_P j + d_P$$
  由单调性化简为 $s_C(i) \ge s_P(2i+1)\ \forall i$，展开得 $(q_C - 2q_P)i + (d_C - q_P - d_P) \ge 0\ \forall i$。
- **SDF 平衡方程与最小缓冲线性规划** [pdf:p4 Eq. (6)–(9)]：
  $$q_C = 2q_P; \qquad \min (d_C - d_P) \quad \text{s.t.}\ d_C \ge 1 + d_P,\ d_C \ge 0,\ d_P \ge 0$$
  解得 $q_P=1, q_C=2, d_P=0, d_C=1$，最终调度向量 $S_C(i)=[2i+1, 1]$，$S_P(j)=[j, 0]$。
- **吞吐目标对应的循环展开因子** [pdf:p5 Eq. (10)]：
  $$u_P = T q_P, \qquad u_C = \left\lceil \frac{u_P}{q_C} \right\rceil$$

### 实验配置与基线
AWS FPGA Developer AMI 1.8.1，Vitis / Vivado HLS，VU9P（AWS F1，PCIe Gen3 ×16 理论峰值 16 GB/s，静息 7 W），250 MHz，未用 URAM；除 GP/SEF 的 HLS 基线因 BRAM 超限取综合后数据外，其余均为 post-PnR 数据 [pdf:p5–p6 Sec. IV] [pdf:p8 Sec. IV-B]。基线含：SODA（AWS 实测吞吐与 CW 差 ≤5%）[pdf:p5–p6 Sec. IV-A]；常规软件风格 HLS 基线（逐级嵌套+小内循环展开+pipeline）[pdf:p6 Sec. IV-B]；8 线程 2.3 GHz Xeon E5-2686 CPU（Halide CPU 自动调度，16-bit 整数）与 NVIDIA K80/V100 GPU（Halide GPU 自动调度，16-bit 存/32-bit 浮点算，功耗含片外 DRAM；CPU 与 FPGA 不含专用 DRAM）[pdf:p8 Sec. IV-B]。

### 核心量化表

**表 1：纯模板应用资源对比（CW vs. SODA，250 MHz，1080×1080，16-bit，1 / 32 pix/clk）** [pdf:p5 Table I] [pdf:p6 Sec. IV-A]

| 应用 (级) | 编译器 | LUT (1 / 32) | LUTAsMem (1 / 32) | FF (1 / 32) | BRAM (1 / 32) | DSP (1 / 32) |
|---|---|---:|---:|---:|---:|---:|
| Blur (2) | SODA / CW | 2,456 / 25,786 vs. 1,827 / 9,634 | 505 / 9,117 vs. 150 / 2,044 | 3,002 / 23,200 vs. 2,775 / 16,435 | 3 / 30 vs. 3 / 15 | 2 / 64 (同) |
| Sobel (3) | SODA / CW | 2,969 / 40,148 vs. 2,000 / 13,506 | 683 / 14,081 vs. 150 / 1,938 | 3,237 / 28,649 vs. 2,921 / 16,267 | 3 / 30 vs. 3 / 15 | 2 / 64 (同) |
| CP (10) | SODA / CW | 6,648 / 111,548 vs. 2,988 / 29,626 | 1,971 / 38,423 vs. 167 / 4,112 | 5,779 / 58,696 vs. 3,733 / 34,317 | 13 / 176 vs. 11 / 87 | 4 / 128 (同) |
| Jacobi (15) | SODA / CW | 8,505 / 172,001 vs. 5,294 / 73,693 | 2,311 / 52,601 vs. 260 / 2,054 | 7,124 / 97,399 vs. 5,482 / 64,031 | 18 / 272 vs. 16 / 223 | 15 / 480 (同) |

*注：16 pix/clk 见原表；全测试点 CW 较 SODA 平均减 55% LUT、30% FF、22% BRAM（1 pix/clk 减 38%/19%/6%；32 pix/clk 减 65%/37%/42%），DSP 相同 [pdf:p5 Table I] [pdf:p6 Sec. IV-A]。*

**表 2：多速率应用资源、执行时间与编译耗时摘要（250 MHz，16-bit）** [pdf:p7 Table II]

| 应用 (级) | 配置 | LUT (LUTAsMem) | FF | BRAM | DSP | 耗时 (ms) | CW / HLS / PnR 总耗时 (s) |
|---|---|---:|---:|---:|---:|---:|---|
| MP (1) | HLS | 2,726 (215) | 3,741 | 1,025 | 0 | 6.3 | - / 223 / 4,769 (4,992) |
| MP (1) | CW 1 / 32 | 1,617 (161) / 8,970 (1,198) | 2,715 / 18,095 | 1 / 37 | 0 / 0 | 4.19 / 0.131 | 0.244/171/3,880；8.04/219/4,246 |
| GP (8) | HLS | 11,615 (1,189) | 9,914 | 2,577 X | 75 | 27.8 | - / 174 / - |
| GP (8) | CW 1 / 32 | 2,568 (235) / 13,938 (2,905) | 3,965 / 15,929 | 6 / 8 | 8 / 34 | 8.397 / 0.274 | 1.56/240/3,879；17.9/1,426/4,004 |
| SEF (53) | HLS | 40,616 (1,567) | 20,406 | 22,284 X | 176 | 371 | - / 359 / - |
| SEF (53) | CW 1 / 16 | 13,337 (994) / 56,672 (2,853) | 15,256 / 65,118 | 40 / 218 | 43 / 154 | 8.464 / 0.539 | 100/463/2,611；192/7,114/3,408 |
| SEF (53) | CW 32 | 141,419 (23,844) | 158,313 | 55 | 300 | 0.276 | 367 / 36,348 / 7,818 (总 44,533) |

*注：2/4/8 pix/clk 见原表；X 示超片上资源无法 PnR；CW 自身编译均 <5%（最高 SEF 2 为 3.272%）；SEF 2 的 DSP（41）低于 SEF 1（43），因展开 2 倍消除了部分 $\lfloor 1/2 \rfloor$ 步长地址生成 DSP [pdf:p7 Sec. IV-B, Table II]。*

**表 3：跨平台能效对比（GPix/Joule，F1 理论峰值 1.14 GPix/Joule）** [pdf:p8 Sec. IV-B, Fig. 7–8]

| 应用 | Clockwork | V100 | K80 | Xeon CPU | 关键比例与功耗补充 |
|---|---:|---:|---:|---:|---|
| MP | 0.782 | 1.24 | 0.27 | 0.12 | V100 超 F1 理论峰值；CW 达峰值 69% |
| GP | 0.78 | 0.91 | 0.23 | 0.064 | V100 高于 CW；CW 显著高于 K80/CPU |
| SEF (53 级) | 0.52 | 0.22 | 0.03 | 0.002 | CW 为 CPU 260×、K80 17×、V100 2.4×（扣 V100 约 60 W DRAM 估算仍 1.25×） |

*注：FPGA 功耗 9–13 W，CPU/GPU 为 95–130 W（V100 跑 SEF 为 127 W）；SEF 高吞吐下实测双向带宽约达理想值 80% [pdf:p8 Sec. IV-B, Fig. 8]。*

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 提亮+2×2 下采样循环代码与流式行缓冲硬件架构图 | 核对摘要宣称、出处页眉与多速率流式架构 |
| [pdf:p2] | Sec. I–II, Fig. 2 | 级间 FIFO（dataflow）vs. 单循环融合（shift_register）的 HLS 代码与框图 | 核对动态 FIFO 与单静态块 HLS/硬件差异 |
| [pdf:p3] | Sec. II–III, Fig. 3–5 | 1D 循环与 SDF 图、三阶段融合调度变换、三类访存模式示例 | 核对 SDF 令牌权重、词典序变换与步长定义 |
| [pdf:p4] | Sec. III-A, Fig. 6, Eq. (1)–(9) | 2 pix/clk 三阶段优化代码；多面体转 SDF 平衡方程与最小缓冲 LP | 核对 Eq. (1)–(9) 推导及融合代码细节 |
| [pdf:p5] | Sec. III-B–D, IV-A, Eq. (10), Table I | 展开因子向上取整 Eq. (10)；代码生成器说明；SODA vs. CW 全量资源表 | 核对 Eq. (10) 向上取整（文本层缺失）与 16 pix/clk 数据 |
| [pdf:p6] | Sec. IV-A–B | 基准定义、AWS/Vitis 250 MHz 配置、BRAM 合并与 32 pix/clk 映射转折 | 核对实验口径、CP 简化局限与内存映射机理 |
| [pdf:p7] | Sec. IV-B, Table II | 多速率应用资源/执行时间/编译耗时全表；Vivado HLS 依赖分析瓶颈 | 核对 2/4/8 pix/clk 数据、超限 X 标记与 $\lfloor 1/2 \rfloor$ 步长 |
| [pdf:p8] | Sec. IV-B, V–VI, Fig. 7–8 | 跨平台能效柱状图（含 1.14 GPix/J 理论线）与 SEF 双向带宽曲线 | 核对 Fig. 7 柱值（文本层乱序）、功耗与 Fig. 8 带宽趋势 |
| [pdf:p9] | References [1]–[36] | 36 篇参考文献（Halide、SODA、Aetherling、Darkroom、ISL、SDF 等） | 追查对比基线与多面体/SDF 原始文献 |
