# FPGA-Based Real-Time Simulation of Microgrids with a State-Space Splitting Approach

**作者**：Xiaopeng Fu, Jiaming Wang, Peng Li, Jiang Yu, Chengshan Wang
**出处**：2026 IEEE Power & Energy Society General Meeting (PESGM)
**年份**：2026
**DOI**：10.1109/PESGM58988.2026.11733891
**Zotero key**：2MFNNB7H

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对含多变换器微电网电磁暂态（EMT）实时仿真中高频开关导致拓扑频繁切换、小步长计算与预存矩阵内存开销过大的问题，提出一种基于状态空间分裂与指数积分器的无延时解耦 FPGA 实时仿真框架 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. II]。

方法包含三部分：
1. **增广状态空间分裂与指数积分**：针对直流或工频交流激励的分段线性状态方程，引入辅助状态变量将其转为增广自治系统，消去卷积项并采用单步指数积分器求解 [pdf:p2 Sec. II-A, Eqs. (1)–(4)]。按矩阵元素是否随开关状态变化，将增广系统矩阵拆分为常值矩阵 $\mathbf{M}$ 与稀疏时变矩阵 $\mathbf{N}_i$ [pdf:p2 Sec. II-B, Fig. 1, Eq. (5)]。利用 Suzuki–Trotter 算子分裂将 $e^{h(\mathbf{M}+\mathbf{N}_i)}$ 拆分为离线预存的常值稠密矩阵 $e^{h\mathbf{M}}$ 与时变项 $e^{h\mathbf{N}_i}$，再对后者做一阶展开近似 $\mathbf{I}+h\mathbf{N}_i$，使数值潜在不稳定局限于开关邻接局部支路并显著压缩预存规模 [pdf:p2–p3 Sec. II-B, Eqs. (6)–(9)]。
2. **算法-硬件协同 FPGA 求解架构**：总体架构由全局控制、电力系统求解器、控制系统求解器与数据交换 4 个模块组成；电力与控制求解器步内并行执行，控制系统仅对反馈环插入单步延时以转为显式顺序求解 [pdf:p3 Sec. III-A, Fig. 2]。电力系统求解器将计算顺序调整为先算 $\tilde{\mathbf{x}}(t_n)+h\mathbf{N}_i\tilde{\mathbf{x}}(t_n)$（保持 $h\mathbf{N}_i$ 稀疏性并按器件边界分块压缩存储），再与行分块复用的预存稠密矩阵 $e^{h\mathbf{M}}$ 相乘，并复用两阶段的向量累加单元；输出矩阵 $\tilde{\mathbf{C}}_i$ 采用 CSR 稀疏格式存储与流水乘加 [pdf:p3–p4 Sec. III-B, Fig. 3]。
3. **流水线开关状态同步预测**：引入端口电感电流作为附加观测量，通过流水线结构预测下一拍同步开关行为并提前修正开关信号，避免不合理的桥臂导通状态 [pdf:p4 Sec. III-C]。

**边界与未报告项**：
- 增广自治化依赖输入源为直流或工频交流的前提 [pdf:p2 Sec. II-A]；电力网络求解采用无延时数值分裂解耦，但控制反馈环保留单步延时 [pdf:p3 Sec. III-A]。
- 算例 B（直流微电网，7 变换器 22 开关）中，作者指出节点分析法因超出 FPGA 容量而无法实现，故仅给出状态空间分裂法相对 EMTP-RV 的误差与资源占用 [pdf:p4–p5 Sec. IV-B, Tables II–III]。
- **未报告项**：未报告 FPGA 工作时钟频率、数据格式（定点/浮点位宽）、开发工具链（HDL/HLS）、两个算例的具体电路元件参数（开关频率、电感/电容/额定功率）、算例 A 设定仿真步长（仅报告单步总耗时 1.960 $\mu$s）及算例 B 各子模块耗时；均未开展接入外部物理控制器的闭环 HIL 实验 [pdf:p3–p5 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 增广自治系统与分裂递推 [pdf:p2 Eqs. (3)–(6)]、[pdf:p3 Eqs. (7)–(8)]：$\tilde{\mathbf{A}}_i=\mathbf{M}+\mathbf{N}_i$，$e^{h\tilde{\mathbf{A}}_i}=e^{h\mathbf{M}}e^{h\mathbf{N}_i}+O(h^2)$，$e^{h\mathbf{N}_i}\approx\mathbf{I}+h\mathbf{N}_i$；单步推进为 $\tilde{\mathbf{x}}(t_{n+1})=e^{h\mathbf{M}}(\mathbf{I}+h\mathbf{N}_i)\tilde{\mathbf{x}}(t_n)$，$\mathbf{y}(t_{n+1})=\tilde{\mathbf{C}}_i\tilde{\mathbf{x}}(t_{n+1})$。
- 截断与分裂误差上界 [pdf:p3 Eq. (9)]：$\|\mathbf{E}_s\tilde{\mathbf{x}}_n\|\approx\|(\mathbf{N}_i\mathbf{M}-\mathbf{M}\mathbf{N}_i+\mathbf{N}_i^2)\tilde{\mathbf{x}}_n\|\cdot h^2/2\le(2\|\mathbf{M}\|\|\mathbf{N}_i\|+\|\mathbf{N}_i\|^2)\|\tilde{\mathbf{x}}_n\|\cdot h^2/2$。

**硬件平台与离线基准**：Altera Stratix V `5SGSMD5K2F40C2` FPGA（172,600 ALMs、片上存储 44.27 Mb / 表中标称 41,246,720 bits、1,590 DSP blocks）；离线精度基准为 EMTP-RV [pdf:p4 Sec. IV, Table I]、[pdf:p5 Table III]。

**算例 A：并网光伏系统（20 kV/0.4 kV，9 节点，$t=0.06\text{ s}$ 并网）性能对比** [pdf:p4 Sec. IV-A, Figs. 4–5, Table I]：

| 指标 | 状态空间分裂法（本文） | 节点分析法（ADC 开关） |
| --- | --- | --- |
| 逻辑资源（172,600） | 51.63% | 89.24% |
| 存储位（41,246,720） | 11.98% | 20.14% |
| DSP 块（1,590） | 14.97% | 25.79% |
| 电力 / 控制 / 交换耗时 | 1.392 / 1.864 / 0.096 $\mu$s | 2.328 / 1.864 / 0.096 $\mu$s |
| 单步总耗时（并行后） | 1.960 $\mu$s | 2.424 $\mu$s |
| 平均相对误差（vs EMTP-RV） | 0.0714% | 0.2143% |

**算例 B：直流微电网（7 变换器、22 开关、$t=2\text{ s}$ 直流负载降 20%、步长 3 $\mu$s）误差与资源** [pdf:p4–p5 Sec. IV-B, Figs. 6–7, Tables II–III]：

| 相对误差（vs EMTP-RV） | 直流母线电压 | 直流负载电流 | 光伏并网线电流 | 储能变换器电流 |
| --- | --- | --- | --- | --- |
| 最大相对误差 | 0.9350% | 0.3087% | 2.3832% | 0.7752% |
| 平均相对误差 | 0.1650% | 0.0393% | 0.4418% | 0.1400% |

算例 B FPGA 资源占用：逻辑资源 62.20%、DSP 块 15.60%、存储位 10.64%（其中稠密矩阵占 10.30%、稀疏矩阵仅占 0.13%；作者指出不分裂则稠密矩阵数按 $2^{22}\approx 4\text{M}$ 倍增长）[pdf:p5 Table III]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者（天津大学）、PESGM 2026 页脚、DOI、Abstract、Sec. I（节点法/状态空间法与开关建模综述） | 核对元数据、基金资助与研究定位 |
| [pdf:p2 Sec. II-A–B, Eqs. (1)–(6), Fig. 1] | Eqs. (1)–(6)（增广状态方程、指数积分与 Suzuki–Trotter 分裂）、Fig. 1（状态矩阵分裂与常/时变子电路示意） | 核对分裂原理与常/时变元素映射关系 |
| [pdf:p3 Sec. II-B–III-B, Eqs. (7)–(9), Fig. 2] | Eqs. (7)–(9)（一阶近似与误差上界）、Fig. 2（四模块总体硬件架构）、Sec. III-B（稠密/稀疏映射与模块复用） | 核对误差边界公式与控制反馈单步延时说明 |
| [pdf:p4 Sec. III-B–IV-B, Figs. 3–6, Table I] | Fig. 3（电力求解器硬件结构）、Fig. 4–5（算例 A 拓扑与直流电压对比）、Table I（算例 A 对比表）、Fig. 6（算例 B 拓扑） | 核对硬件流水数据流、算例 A 全指标与算例 B 拓扑 |
| [pdf:p5 Sec. IV-B–V, Fig. 7, Tables II–III, Refs. 1–13] | Fig. 7（算例 B 四组波形与局部放大）、Table II（算例 B 误差表）、Table III（算例 B 资源表）、Sec. V、Refs. [1]–[13] | 核对算例 B 精确误差、0.13% 稀疏存储占比与参考文献 |
