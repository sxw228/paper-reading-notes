# A Delay-Free Decoupling Method for FPGA-Based Real-Time Simulation of Power Electronic Systems

**作者**：Yiming Yang, Jin Xu, Keyou Wang, Pan Wu, Zirun Li, Guojie Li
**出处**：IEEE Journal of Emerging and Selected Topics in Industrial Electronics, Vol. 6, No. 1, pp. 391–402
**年份**：2025
**DOI**：10.1109/JESTIE.2024.3481270
**Zotero key**：Z6PB3WNQ

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **针对问题**：电力电子（PE）系统（如级联 H 桥、MMC、PET、ISOP-DAB）开关频率高（DAB 可达 100 kHz）且级联规模大，传统基于自然传输延时或人工插延时的解耦方法在延时线长度不足或接口电压/电流高频变化时会出现数值失稳与波形畸变；稀疏矩阵 LU 分解因串行特性难以满足 ≤1 μs 实时步长（如引用文献 [20] 在 FPGA 上求解线性方程需 2.6 μs）；现有无延时解耦（如 MATE）仍包含较多串行步骤与中间变量计算 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  1. **串/并联接口无延时解耦**：基于 diakoptics 在子模块串联或并联接口处拆分网络，为子模块增加接理想电流源的扩展端口表示外部电路作用，并以接口回路 KVL 方程与节点电压方程联立求解边界电流向量 `I_u(t)`（串联接口独立边界变量维数 `M=1`，并联接口 `M=N-1`）[pdf:p2–p3 Sec. II-A, Fig. 1, Eq. (1)–(2)]。采用二值电阻开关模型时，解耦系统开关状态总数由未解耦的 `2^{\sum m_i}` 降至 `\sum 2^{m_i}`，且结构参数相同的子模块可共享预存矩阵 [pdf:p3 Sec. II-A]。
  2. **含边界变量的紧凑离散状态空间方程**：动态元件用梯形法离散为 Norton 等效支路，基于线性电路叠加定理将节点电压、支路电流及历史电流源拆分为内部源分量（`in`）与外部边界源分量（`ex`）[pdf:p3–p4 Sec. II-B, Fig. 2, Eq. (3)–(14)]。消去中间节点注入电流与未观测支路变量，按各开关状态在 Host PC 离线预计算并预存系数矩阵 `A_in, B_in, C_in, A_ex, B_ex, C_ex` 至 FPGA BRAM，实时步长内按开关状态查表选矩阵，避免在线求逆 [pdf:p4–p6 Sec. II-B, Sec. III-B]。
  3. **边界变量分段并行求解与 FPGA 流水架构**：将 `I_u^t` 拆分为 `N` 个独立分段 `I_{u,i}^t` 分配至各子模块计算核并行计算，仅保留分段向量累加 `I_u^t = \sum I_{u,i}^t` 作为全局串行步 [pdf:p4–p5 Sec. II-C, Fig. 3–4, Eq. (15)–(17)]。FPGA 单步循环分 Step 0–4：状态变量相加、完全展开的内部量与分段边界变量并行乘加、边界变量树形累加、外部量并行乘加、内外分量合并输出 [pdf:p6–p7 Sec. III-B, Fig. 6–7]。
- **验证范围与前提**：实测仅覆盖两种级联直流变压器拓扑（MMC-PET 与 ISOP-DAB），开关频率 20 kHz、FPGA 步长 250 ns、CPU 闭环控制步长 100 μs，离线精度对比基线为 PSCAD 未解耦模型及延时间隔解耦，资源对比基线为未解耦节点分析与 MATE [pdf:p5–p10 Sec. III–IV]。作者声称方法不限制拓扑、步长及硬件平台（亦适用于 GPU），但实测仅在单一 Kintex-7 FPGA 平台与两种级联拓扑上完成 [pdf:p5 Sec. III-A]、[pdf:p10–p11 Sec. V]。
- **未报告事实与原文印误记录**：未报告 FPGA 顶层时钟频率与单步精确周期数 `N_ticks`（仅给符号表达式）[pdf:p6 Sec. III-B]；未报告二值电阻模型 `R_on`/`R_off` 取值 [pdf:p3 Sec. II-A]、[pdf:p11 Tables I–II]；未以表格给出 LUT/DSP/BRAM 绝对数量（仅 Fig. 12/17 百分比曲线）[pdf:p9–p10 Fig. 12, Fig. 17]；未给出 MMC-PET 子模块维度参数（仅给 ISOP-DAB：`N_b=9, N_n=7, N_vn=2, N_bn=1, N_st=1`）[pdf:p6 Sec. III-B]。原文存在三处印刷细节：Eq. (5) 电阻支路印为 `Y_b = R` [pdf:p4 Eq. (5)]；Eq. (16) 与 Fig. 3 在 `I_{u,i}^t` 右端多印求和号 `\sum_{i=1}^N` [pdf:p5 Eq. (16), Fig. 3]；Fig. 15(c) 纵轴单位印为 `v_{t,h}(kA)` [pdf:p10 Fig. 15]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与变量**：
  - 接口增广方程与解 [pdf:p3 Eq. (1)–(2)]：由各子模块节点导纳阵 `Y_{n,i}`、边界关联阵 `Q_i` 联立 KVL 约束 `\sum Q_i^T V_{n,i}(t)=0`，解得 `I_u(t) = -(\sum Q_i^T Y_{n,i}^{-1} Q_i)^{-1}(\sum Q_i^T Y_{n,i}^{-1} I_{inj,i}(t))` 与 `V_{n,i}(t) = Y_{n,i}^{-1}(I_{inj,i}(t) + Q_i I_u(t))`。
  - 紧凑离散状态空间方程 [pdf:p4 Eq. (9)–(14)]：
    `V_n^t = A_in (I_h^t + I_s^t) + A_ex I_u^t`，`I_b^t = B_in (I_h^t + I_s^t) + B_ex I_u^t`，`I_h^t = C_in (I_h^{t-\Delta t} + I_s^{t-\Delta t}) + C_ex I_u^{t-\Delta t}`，其中 `A_in = -Y_n^{-1} M`、`B_in = -Y_b M^T Y_n^{-1} M + I`、`C_in = (\alpha+\beta)B_in - \alpha`、`A_ex = -Y_n^{-1} Q`、`B_ex = -Y_b M^T Y_n^{-1} Q`、`C_ex = (\alpha+\beta)B_ex`。
  - 边界变量分段与复杂度 [pdf:p5 Eq. (15)–(17)]、[pdf:p6 Sec. III-B]：`I_u^t = \sum_{i=1}^N I_{u,i}^t`，`D_i = (\sum Q_i^T Y_{n,i}^{-1} Q_i)^{-1} Q_i^T A_{in,i}`。单核 Step 1 乘法数 `(N_vn+N_bn+N_st+M) \times N_st`、串行步 `\lceil \log_2(N_st) \rceil + 1`；Step 2 串行步 `\lceil \log_2(N) \rceil`；Step 3 乘法数 `(N_vn+N_bn+N_st) \times M`、串行步 `\lceil \log_2(M) \rceil + 1`。
- **实验平台与参数配置** [pdf:p5–p6 Sec. III-A, Fig. 5, Sec. IV]、[pdf:p11 Tables I–II]：
  - 实时平台：PXIe 机箱集成嵌入式 CPU 模块 `PXIe-8135`（Intel i7-3610QE，控制步长 100 μs）与嵌入式 FPGA 模块 `PXIe-7975R`（Xilinx Kintex-7 `XC7K410T`，电气步长 250 ns，内置 20 kHz PWM 发生器，定点数格式 `<±24,14>`，每次乘法消耗 2 个 25b×18b DSP 单元）；Host PC 经 TCP FIFO 下载矩阵至 BRAM，CPU/FPGA 经 PXIe FIFO 异步通信。离线主机：Intel Core i7-8550U @ 1.80 GHz / 2.00 GHz，8.00 GB RAM，PSCAD。
  - MMC-PET（Table I）：每桥臂子模块数 3（Fig. 8 共 8 桥臂、5 个边界电流 `i_{u,1}..i_{u,5}`），输入直流 10 kV，负载电阻 40 Ω，输出电容 500 μF，子模块电容 20 μF、电阻 0.05 Ω，桥臂电感 10 μH、电阻 0.001 Ω，变压器变比 2:1、漏感 600 μH，开关频率 20 kHz，步长 250 ns；工况为输出电压 4.2 kV→2.6 kV（0.075 s）与负载切至 8 Ω（0.15 s）[pdf:p7 Sec. IV-A]、[pdf:p8 Fig. 8]、[pdf:p11 Table I]。
  - ISOP-DAB（Table II）：子模块数 3，输入直流 1.2 kV，负载电阻 20 Ω，输出电容 1800 μF，变压器变比 2:1、漏感 160 μH，开关频率 20 kHz，步长 250 ns；工况为输出电压 900 V→600 V（0.075 s）与 0.1 Ω 输出短路故障（0.15 s）[pdf:p8 Sec. IV-B]、[pdf:p9 Fig. 13]、[pdf:p11 Table II]。

| 算例与指标 | 所提无延时解耦法 | MATE [27] | 未解耦节点分析 / PSCAD | 延时解耦法 | 来源位置 |
|---|---|---|---|---|---|
| MMC-PET 相对误差（对比 PSCAD） | `< 2%`（稳态与暂态） | 未报告 | 基准 | 桥臂电感解耦数值失稳（发散） | [pdf:p7 Sec. IV-A]、[pdf:p8 Fig. 9–10] |
| MMC-PET 最大子模块规模（XC7K410T, 250 ns） | `72`（未解耦 2.25×，MATE 1.5×） | `48` | `32` | 未报告 | [pdf:p7–p8 Sec. IV-A]、[pdf:p9 Fig. 12]、[pdf:p10 Sec. IV-B] |
| ISOP-DAB 相对误差（对比 PSCAD） | 约 `0.2%`（最大） | 未报告 | 基准 | 输出稳态电压可拟合，电流及暂态显著畸变 | [pdf:p8 Sec. IV-B]、[pdf:p9 Fig. 14]、[pdf:p10 Fig. 15] |
| ISOP-DAB 最大子模块规模（XC7K410T, 250 ns） | `70`（未解耦 5.84×，MATE 4.67×） | `15` | `12` | 未报告 | [pdf:p9–p10 Sec. IV-B, Fig. 17] |
| FPGA 主要资源瓶颈 | Logic Slices 与 DSP 主导，BRAM 占比极低 | Logic Slices 与 DSP 主导 | Logic Slices 与 DSP 主导 | 未报告 | [pdf:p9 Fig. 12]、[pdf:p10 Sec. IV-B, Fig. 17] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表/公式定位 | 核心内容与何时值得回查 |
|---|---|---|
| p1 | [pdf:p1 Title, Abstract, Sec. I] | 论文元数据、高频 PE/MMC/PET 实时仿真背景、CPU/FPGA/等效建模/稀疏矩阵文献梳理；核对作者单位与摘要声明时回查。 |
| p2 | [pdf:p2 Sec. I, Fig. 1, Sec. II-A] | 延时解耦与无延时解耦对比、三项理论贡献、Fig. 1 串/并联接口无延时解耦原理与扩展端口及 KVL 回路示意；核对接口解耦定义时回查。 |
| p3 | [pdf:p3 Eq. (1)–(3), Fig. 2, Sec. II-A–B] | 增广矩阵方程 Eq. (1)–(2)、二值电阻开关状态数缩减推导、Fig. 2 含扩展边界变量子模块离散与叠加分解图；核对叠加与状态数公式时回查。 |
| p4 | [pdf:p4 Eq. (4)–(14), Sec. II-B–C] | 梯形法支路离散 Eq. (4)–(6)、EMTP 关联阵 Eq. (7)–(8)、内外分量及完整紧凑状态空间方程 Eq. (9)–(14)；核对矩阵维度与 Eq. (5) 原文印误时回查。 |
| p5 | [pdf:p5 Fig. 3–4, Eq. (15)–(17), Sec. III-A] | 边界变量分段并行示意 Fig. 3、分段公式 Eq. (15)–(17)、全流程框图 Fig. 4、PXIe-CPU/FPGA 硬件规格与 `<±24,14>` 定点格式；核对分段并行与硬件规格时回查。 |
| p6 | [pdf:p6 Fig. 5, Sec. III-B, Sec. IV] | Fig. 5 实时仿真平台架构图（含 PXIe-8135/7975R 型号）、Step 0–4 乘加运算量与串行步长公式、ISOP-DAB 维数举例；核对复杂度公式与平台连接时回查。 |
| p7 | [pdf:p7 Fig. 6–7, Sec. IV-A] | Fig. 6 单子模块 FPGA 流水计算框图、Fig. 7 矩阵向量全展开乘加树结构、MMC-PET 精度/实时/效率验证文字结论；核对 FPGA 数据流时回查。 |
| p8 | [pdf:p8 Fig. 8–10, Sec. IV-B] | Fig. 8 MMC-PET 拓扑与 5 边界电流解耦图、Fig. 9 延时解耦数值失稳对比、Fig. 10 MMC-PET 电压/变压器电流电压波形及局部误差放大；核对 MMC 拓扑与波形时回查。 |
| p9 | [pdf:p9 Fig. 11–14, Sec. IV-B] | Fig. 11 MMC-PET 示波器实时波形与离线对比、Fig. 12 MMC-PET 资源占比曲线、Fig. 13 ISOP-DAB 拓扑与边界电流、Fig. 14 ISOP-DAB 延时解耦畸变对比；核对示波器与资源曲线时回查。 |
| p10 | [pdf:p10 Fig. 15–17, Sec. V] | Fig. 15 ISOP-DAB 精度波形、Fig. 16 ISOP-DAB 示波器实时与离线对比、Fig. 17 ISOP-DAB 资源占比曲线、两拓扑最大规模对比讨论及结论；核对规模扩展机理时回查。 |
| p11 | [pdf:p11 Sec. V, Appendix, Tables I–II] | 适用场景讨论、Appendix 完整仿真参数表 Table I（MMC-PET）与 Table II（ISOP-DAB）、参考文献 [1]–[18]；核对精确电路参数时回查。 |
| p12 | [pdf:p12 Refs 19–37, Biographies] | 参考文献后半（含 MATE [27]–[30]、MMC-PET [34]–[37] 等）及全体作者简历；追溯基线文献出处时回查。 |
