# Flexible, Scalable FPGA-based Real-Time Simulation Model for Solid-State Transformer Studies

**作者**：Zerui Dong, Levi-John Lewis, Juan Paez-Alvarez, Aditya Ashok, Wei Li
**出处**：2025 IEEE Energy Conversion Conference Congress and Exposition (ECCE)
**年份**：2025
**DOI**：10.1109/ECCE58356.2025.11260145
**Zotero key**：3HJ3S9GJ

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对多级、多相、多端口固态变压器（SST）因开关器件数量庞大且工作在中高频而难以在 CPU 上实现微秒/亚微秒级实时仿真的问题，提出一种面向 OPAL-RT 平台的模块化、可扩展 FPGA 实时仿真模型 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. II-A]。

方法包含三部分：
1. **基本变换单元开关函数等效建模**：将 SST 拆分为 H 桥（HB/CHB）、双有源桥（DAB）与多有源桥（MAB）等基本单元 [pdf:p2 Sec. II-A, Fig. 1]。HB/CHB 等效为两组并联受控电压源（$v_{sp}$、$v_{sn}$）分别串联理想二极管，覆盖正投入、负投入、二极管续流及旁路 4 种模式（忽略单管导通模式及开关正向导通压降）[pdf:p2–p3 Sec. II-A, Table I, Fig. 2]。DAB 两侧 H 桥采用相同等效，中频变压器按变比折算为等效电感 $L_{eq}$ 与电阻 $R_{eq}$；MAB 在 DAB 基础上并联附加等效支路 [pdf:p2 Sec. II-A, Fig. 2]。针对 HB-DAB 单元的电容电压与 DAB 电感电流，采用显式前向欧拉形式离散化 [pdf:p3 Sec. II-A, Fig. 3, Eqs. (1)–(6)]。
2. **流水线 FPGA 架构与管理枢纽**：基于 Xilinx 块级离散模型与流水线技术，单套功能模块并行计算多个基本单元的状态变量以节省硬件资源 [pdf:p3 Sec. II-A]。FPGA 内设管理系统（Management System），作为 HB/CHB、DAB/MAB、电容模块、子模块（SM）控制及外部 SFP/I/O 的信号映射枢纽，各功能模块仅交换电压、电流与门极信号，从而通过 CPU 端用户界面灵活配置不同 SST 拓扑 [pdf:p3–p4 Sec. II-A, Fig. 4]。
3. **FPGA-CPU 多步长协同仿真**：SST 物理模型、CHB 均压控制与 DAB 脉冲发生器部署在 FPGA（AMD Virtex-7 VC707），电厂级控制（外环 LVDC 电压/无功/内部能量平衡、内环交流与环流控制、DAB 移相角计算）、电网接口、交流电网及直流负载模型部署在 CPU（50 $\mu$s 步长）[pdf:p4–p5 Sec. III-B–C, Figs. 4–5]。两者通过 PCIe 按 CPU 步长同步通信：FPGA 电压经平均降采样发往 CPU，CPU 电流保持一个 CPU 步长（上采样）发往 FPGA [pdf:p4 Sec. II-A]。

**边界与未报告项**：
- 实测对象为单台 3 MW 两级 MVAC-LVDC SST（每相 10 单元，共 30 HB、30 DAB、31 电容、360 只开关），FPGA 内部共实例化 64 个单元，测试中仅激活 30 个；未测试 64 单元满载运行，亦未测试三阶段 SST 或 MAB 拓扑 [pdf:p4–p5 Sec. III-A, Sec. III-C]、[pdf:p7 Sec. IV]。
- 交流电网简化为理想三相电压源串固定阻抗，直流侧 EV 充电负载简化为等效直流电流源 [pdf:p5 Sec. III-C, Fig. 6]。
- **未报告项**：未报告 FPGA 逻辑资源占用（LUT/FF/DSP/BRAM）、时钟频率与数值位宽；未与离线基准（如 PSCAD/Simulink/PLECS）开展波形叠加对比或给出定量误差指标；虽配置了模拟输出通道并接示波器演示，但未接入实际外部物理控制器完成闭环 C-HIL 测试 [pdf:p5–p7 Sec. III-C–IV]。另注：Table II 标称 DAB 门极频率为 30 kHz，而 Sec. III-D 专项测试与 Fig. 8(a) 示波器实测为 50 kHz [pdf:p4 Table II]、[pdf:p5 Sec. III-D, Fig. 8]。

## 2. 关键公式、实验配置与核心量化表

**核心离散状态方程（HB-DAB 单元，步长 $T_s$）** [pdf:p3 Eqs. (4)–(6)]：
- MVDC 电容电压：$V_{C,MVDC}(t)=V_{C,MVDC}(t-T_s)+\frac{T_s}{C_{MVDC}}\big(S_{HB}I_{HB}(t-T_s)-S_{DAB1}I_{DAB1}(t-T_s)\big)$
- LVDC 电容电压：$V_{C,LVDC}(t)=V_{C,LVDC}(t-T_s)+\frac{T_s}{C_{LVDC}}\big(S_{DAB2}I_{DAB2}(t-T_s)-I_{out}(t-T_s)\big)$
- DAB 电感电流：$I_{L,DAB}(t)=I_{L,DAB}(t-T_s)+\frac{T_s}{L_{DAB}}\big(S_{DAB1}V_{DAB1}(t-T_s)-S_{DAB2}V_{DAB2}(t-T_s)\big)$

**硬件平台与关键系统参数** [pdf:p4 Table II]、[pdf:p5–p6 Sec. III-C–D]：
- 仿真平台：OPAL-RT OP5707XG（RT-LAB），AMD Virtex-7 FPGA（VC707）；模拟输出板 DAC 速率 2 MSPS（电压增益 6.33 $V_{out}/\text{p.u.}$，电流增益 4.16 $V_{out}/\text{p.u.}$ 叠加 4.16 $V_{out}$ 偏置）。
- 多步长配置：30 DAB 步长 40 ns、30 HB 步长 240 ns、CPU 步长 50 $\mu$s；单 FPGA 最多可实例化 64 DAB。
- SST 参数：额定功率 3 MW（单 HB-DAB 单元 100 kW）、交流 23 kV / 60 Hz、CHB 电容额定 2 kV（1 mF）、LVDC 母线 800 V（200 mF）、CHB 开关频率 10 kHz、DAB 开关频率 30 kHz（Table II）/ 50 kHz（Sec. III-D）、DAB 总漏感 106.67 $\mu$H、交流系统阻抗 $3.53\ \Omega$ / $56.13\text{ mH}$。

**实时仿真测试工况与结果摘要**：

| 测试工况 | 激励与条件 | 关键观测结果 | 来源 |
| --- | --- | --- | --- |
| DAB 高频稳态 | 40 ns 步长、50 kHz 门极信号，FPGA Scope + 示波器采样 | 稳态运行稳定；示波器测得周期 $|\Delta X|=20.0\ \mu\text{s}$（50.0 kHz） | [pdf:p5–p6 Sec. III-D, Figs. 7–8] |
| 直流负载阶跃 | $t=5\text{ s}$ 由 3 MW（$-1\text{ p.u.}$）降至 1.5 MW（$-0.5\text{ p.u.}$）；$t=10\text{ s}$ 恢复至 3 MW | 交流有功跟踪负载阶跃，满载时 CHB 电容电压平衡在 $\pm 5\%$（$\pm 100\text{ V}$）内，LVDC 母线维持 800 V | [pdf:p6 Sec. III-E, Fig. 9] |
| V2G 双向与无功 | 初态吸收 1.5 MW；$t=5\text{ s}$ 无功阶跃 $0\to 600\text{ kVar}$（$0.2\text{ p.u.}$）；$t=10\text{ s}$ 有功 $-1.5\to +1.5\text{ MW}$ | 双向有功与无功注入正常；CHB 电容电压与 LVDC 母线均维持在 $\pm 5\%$（$\pm 100\text{ V}$ 与 $\pm 40\text{ V}$）内 | [pdf:p6–p7 Sec. III-F, Fig. 10] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素 | 何时回查 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者（OPAL-RT）、ECCE 2025 页脚、DOI、Abstract、Sec. I（SST 拓扑综述） | 核对元数据、64 DAB / 40 ns 声明及单/两/三级 SST 背景 |
| [pdf:p2 Sec. II-A, Table I, Figs. 1–2] | Fig. 1（两级 SST 原理图）、Table I（HB 等效受控源真值表）、Fig. 2（HB 与 DAB 等效电路） | 核对受控电压源开关模式与变压器 $L_{eq}/R_{eq}$ 简化 |
| [pdf:p3 Sec. II-A, Eqs. (1)–(6), Figs. 3–4] | Fig. 3（HB-DAB 等效电路）、Eqs. (1)–(6)（连续/离散状态方程）、Fig. 4（CPU-FPGA 平台架构） | 核对离散公式符号及 PCIe 跨平台枢纽结构 |
| [pdf:p4 Sec. II-A–III-B, Table II, Fig. 5] | PCIe 升降采样接口、Sec. III-A（30 单元拓扑）、Table II（系统参数表）、Fig. 5（CPU/FPGA 分层控制框图） | 核对测试系统全部参数与控制功能软硬件划分 |
| [pdf:p5 Sec. III-B–D, Figs. 6–8] | Sec. III-C（OP5707XG/VC707 多步长设置）、Fig. 6（测试系统框图）、Fig. 7（FPGA Scope DAB 波形）、Fig. 8（示波器波形） | 核对 40 ns / 240 ns / 50 $\mu$s 步长及 50 kHz 示波器读数 |
| [pdf:p6 Sec. III-D–F, Fig. 9] | DAC 增益与 2 MSPS 参数、Sec. III-E（负载阶跃）、Fig. 9（直流负载阶跃 6 组波形及局部放大） | 核对负载阶跃动态响应与 $\pm 5\%$ 电容均压范围 |
| [pdf:p7 Sec. III-F–IV, Fig. 10] | Fig. 10（V2G 双向有功/无功 6 组波形及局部放大）、Sec. IV（结论与未来基准测试计划）、Refs. [1]–[2] | 核对 V2G 波形与作者明确列出的未来工作边界 |
| [pdf:p8 Refs. 3–16] | Refs. [3]–[16]（含 OPAL-RT MMC 等效电路与 FPGA Scope 文献） | 核对引用文献来源 |
