# Hybrid Data-Physics-Driven Modeling Method for Real-Time Simulation of Cascaded Power Electronics Systems

**作者**：Chenxiang Gao, Pan Wu, Jin Xu, Keyou Wang, Yubo Song, Frede Blaabjerg
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 3, pp. 3666–3680, March 2026
**年份**：2026
**DOI**：10.1109/TPEL.2025.3597458
**Zotero key**：4XBSVW9U

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：级联电力电子系统（MMC、SST、C3L-NPC）的 EMT 实时仿真中，物理驱动法需大量人工推导与完整拓扑/参数，纯数据驱动法（神经网络）需大数据集与长训练时间 [pdf:p1–p2 Sec. I, Fig. 1–Fig. 2]。论文提出混合数据-物理驱动（HDPD）方法：模块级采用数据驱动，系统级采用物理驱动 [pdf:p2 Fig. 3]。
- **模块级数据驱动建模**：开关采用电阻开关模型（RSM），磁滞/涡流等非线性采用分段线性模型；梯形法（TR）离散后用状态转移矩阵 T^k 表示单模块，每步按两周期选择信号 s_combine^k = [s^{k-1}, s^k] 查表执行一次矩阵乘法 [pdf:p3 Sec. II-A, Eq. (1)–(6), Fig. 4]。通过对短时离线仿真数据 (x, u, y, s) 按 s_combine_i 分组并用最小二乘法（MATLAB mldivide 反斜杠算子）直接求解各状态组合的 T_combine_i，免去人工推导 A, B, C, D [pdf:p3–p4 Sec. II-B, Eq. (7)–(9)] [pdf:p6–p7 Fig. 11]。
- **离线建模约束与等效释义**：（1）各组合样本数 n >= L2，离线时长 T_offline >= L2 * T_period（通常小于 0.5 s）[pdf:p4 Eq. (10)]；（2）外网须为含独立源的有源戴维南/诺顿电路，禁纯电阻以免人为引入端口电压电流固定线性约束 [pdf:p4 Fig. 5]；（3）电感型（I-type）接口选电压为输入、电流为输出以避开输入导数项 du/dt，电容型（V-type）反之，直流/单相宜采用端口量降维 [pdf:p4–p5 Fig. 6–Fig. 8, Table I, Eq. (11)]；（4）选择信号 s 综合可控开关触发、二极管阈值与分段线性区间，可借桥臂与调制约束缩减组合（HB 为 2^1、FB 为 2^2、SPS-DAB 为 2^2）[pdf:p5 Fig. 9]。分块提取的外部等效在纯 I-type、纯 V-type 和混合接口下分别对应诺顿等效（导纳阵）、戴维南等效（阻抗阵）和混合参数等效，并可转为导纳网络 [pdf:p5–p6 Eq. (12)–(15), Table II, Fig. 10]。
- **系统级物理驱动与分级并行**：利用串联电压求和/电流共享、并联电流求和/电压共享关系直接累加模块等效；若串联侧为 I-type 或并联侧为 V-type，须先将串联电感与并联电容移入外网合并 [pdf:p7–p8 Sec. III-A–B, Fig. 12–Fig. 13, Eq. (16)–(18)]。整网求解支持耦合模式（预存时变 T_tot^k, T_his^k）与解耦模式（引入 1 步延时，外网求解仅依赖外网矩阵 Y_ex1, Y_ex2，局部截断误差由 O(dt^3) 降为 O(dt^2) 即一阶精度）[pdf:p8–p9 Sec. III-C–D, Eq. (19)–(21), Fig. 14] [pdf:p13–p14 Appendix B]。另给出后向欧拉（BE）适配公式及结合 Diakoptics 的块加边对角矩阵形式 [pdf:p11–p12 Eq. (22)–(29)]。
- **验证边界、作者声称与未报告项**：
  - **实验测得**：ISOP 3 模块 CHB-DAB SST 在 NI PXIe CPU–FPGA 平台完成 250 ns 实时仿真波形验证（相对 Simulink 详细模型瞬态最大相对误差 < 3.8%、平均 < 0.05%），单颗 XC7K410T 最多支持 52 模块 [pdf:p9–p11 Sec. IV, Table III–V, Fig. 15–Fig. 18]；Boost 与两电平 VSC 完成离线建模耗时与离线波形误差验证，GitHub 公开 TR/BE 示例代码 [pdf:p7 Table VI] [pdf:p11–p12 Fig. 19] [pdf:p13 Appendix A]。
  - **作者声称（非实测）**：采用 Virtex-7 485T（如 OP5700）时 SST 规模“有望超过 100 模块”系按资源约 2 倍推算 [pdf:p10 Sec. IV-D]；方法不适用于内部状态 x 不可测的完全黑盒系统，且电路参数频繁变动时需重算 T [pdf:p13 Sec. V-C]。
  - **未报告项**：未报告 FPGA 数值格式（定点/浮点位宽）、Boost/VSC 仿真步长与开关频率，亦未明确区分 52 模块配置是否执行闭环波形实测 [pdf:p7 Table V–VI] [pdf:p10–p12 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - TR 状态转移 [pdf:p3 Eq. (3)–(5)]：`[x^k; y^k] = T^k [x^{k-1}; u^{k-1}; u^k]`，维数 `L1 = num(x)+num(y)`、`L2 = num(x)+2*num(u)`，其中 `T_11^k = (I - (dt/2)A^k)^{-1}(I + (dt/2)A^{k-1})`、`T_13^k = (I - (dt/2)A^k)^{-1}(dt/2)B^k`。
  - 最小二乘辨识 [pdf:p4 Eq. (8)–(9)]：`V_solved^i = V_known^i * (T_combine_i)^T`，`min_T ||V_solved^i - V_known^i * (T_combine_i)^T||_2^2`。
  - 级联累加与解耦 LTE [pdf:p8 Eq. (18)] [pdf:p14 Eq. (38)]：`T_ee_tot^k = sum_{j=1}^m T_ee_j^k`；`||eps_Delay(t)|| <= O(dt^3) + alpha * ||du/dt(t-dt)|| * dt^2 = O(dt^2)`。
- **实验配置与基线**：
  - **建模机与模块维度**：12th Gen Intel Core i9-12900H、MATLAB/Simulink；CHB-DAB 离线 0.2 s，2 状态/2 输入/4 输出，T 维数 6x6；CPWM+SPS 下 s^k 含 3 信号、s_combine_i 共 32 组 [pdf:p9–p10 Sec. IV-A]。
  - **硬件平台**：NI PXIe-1082 机箱（PXIe 总线 8 GB/s，读写 100 us）、CPU NI PXIe-8135（Intel i7，控制步长 100 us）、FPGA NI PXIe-7975R（Xilinx Kintex-7 XC7K410T，160 MHz，508,400 FF / 254,200 LUT / 795×36 Kb BRAM / 1,540 DSP48E，电路求解器与 PWM 步长 250 ns、< 40 周期）[pdf:p10 Sec. IV-B & IV-D, Fig. 16]。
  - **SST 主电路参数（Table III）**：V_ac = 7.2 kV，f_ac = 50 Hz，L_ac = 30 mH，f_CHB = 3 kHz，f_DAB = 10 kHz，变比 k = 10:1，L_s = 14 uH，C_in = 3000 uF，C_out = 1000 uF，3 模块，80 kVA/模块，R_load = 1 Ohm [pdf:p7 Table III] [pdf:p9 Fig. 15]。
  - **对比基线**：精度对比 Simulink 离线 DM；FPGA 资源对比同平台广义 ADC 开关 DM（文献 [17]）[pdf:p10 Sec. IV-C–D]。

| 算例与工况 | 建模总耗时（采集 / 求解） | 相对 DM 误差（最大 / 平均） | 来源 |
| --- | --- | --- | --- |
| CHB-DAB SST（v_dc 4→5 kV、v_o 400→500 V、1 ms 直流接地故障） | 5.02 s（2.35 s / 2.67 s） | < 3.8%（瞬态） / < 0.05% | [pdf:p7 Table IV] [pdf:p10 Sec. IV-C] [pdf:p11 Fig. 17] |
| Boost（开环 12 V，占空比 0.25→0.5，离线对比） | 2.05 s（2.05 s / 0.01 s） | 1.13% / 0.02% | [pdf:p7 Table VI] [pdf:p11–p12 Fig. 19(a)–(b)] |
| 两电平 VSC（双闭环 380 V，A 相接地 0.06 s，离线对比） | 3.30 s（2.81 s / 0.49 s） | 2.24% / 0.03% | [pdf:p7 Table VI] [pdf:p11–p12 Fig. 19(c)–(d)] |

| 模型（XC7K410T, 160 MHz, 250 ns） | 模块数 | LUT (%) | FF (%) | BRAM (%) | DSP48E (%) | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| 等效模型 EM | 2 / 10 / 20 / 30 / 40 / 50 / **52** | 10.6 / 14.9 / 20.3 / 25.7 / 31.1 / 36.5 / **37.6** | 22.1 / 31.3 / 42.9 / 54.5 / 66.2 / 77.1 / **79.7** | 12.6（恒定） | 4.53 / 19.5 / 38.3 / 57.1 / 76.0 / 94.2 / **98.2** | [pdf:p7 Table V] [pdf:p11 Fig. 18] |
| 详细模型 DM [17] | 1 / **2** / 3（超限） | 48.6 / **58.1** / 67.6 | 35.2 / **50.6** / 66.0 | 11.4（恒定） | 41.8 / **83.6** / 125.4 | [pdf:p7 Table V] [pdf:p11 Fig. 18] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与图/表/公式定位 | 回查要点 |
| --- | --- | --- |
| [pdf:p1 Abstract, Nomenclature, Sec. I] | 题名、Abstract、Nomenclature、Sec. I | 核对卷期（Vol. 41, No. 3, Mar. 2026）、DOI 与符号表 |
| [pdf:p2 Sec. I, Fig. 1–Fig. 3] | Sec. I、Fig. 1–Fig. 3 | 核对级联拓扑、建模分类及 HDPD 总架构图 |
| [pdf:p3 Sec. II-A–B, Eq. (1)–(6), Fig. 4] | Sec. II-A–B、Eq. (1)–(6)、Fig. 4 | 核对 TR 离散 T^k 分块解析式与递推流程 |
| [pdf:p4 Sec. II-B–C3, Eq. (7)–(10), Fig. 5–Fig. 6] | Sec. II-B–C3、Eq. (7)–(10)、Fig. 5–Fig. 6 | 核对最小二乘堆叠、有源外网与节点/端口分类 |
| [pdf:p5 Sec. II-C3–D, Eq. (11)–(12), Fig. 7–Fig. 9, Table I] | Sec. II-C3–D、Eq. (11)–(12)、Fig. 7–Fig. 9、Table I | 核对 I/V 接口选型表、RLC 反例与选择信号结构 |
| [pdf:p6 Sec. II-D–E, Eq. (13)–(15), Table II, Fig. 10–Fig. 11] | Sec. II-D–E、Eq. (13)–(15)、Table II、Fig. 10–Fig. 11 | 核对诺顿/戴维南/混合释义、导纳等效与自动化流程 |
| [pdf:p7 Sec. II-E, Sec. III-A, Table III–VI, Fig. 12] | Sec. II-E、Sec. III-A、Table III–VI、Fig. 12 | 核对 SST 参数、建模耗时、FPGA 资源表与串并联拓扑 |
| [pdf:p8 Sec. III-A–D, Eq. (16)–(21), Fig. 13] | Sec. III-A–D、Eq. (16)–(21)、Fig. 13 | 核对级联求和、电感/电容外移与耦合/解耦求解公式 |
| [pdf:p9 Sec. III-D, Sec. IV-A, Fig. 14–Fig. 15] | Sec. III-D、Sec. IV-A、Fig. 14–Fig. 15 | 核对分级并行框架、ISOP CHB-DAB 拓扑与 6x6 配置 |
| [pdf:p10 Sec. IV-B–D, Fig. 16] | Sec. IV-B–D、Fig. 16 | 核对 NI PXIe 平台框图、工况、误差结论与 FPGA 规格 |
| [pdf:p11 Sec. V-A1–A2, Eq. (22)–(25), Fig. 17–Fig. 18] | Sec. V-A1–A2、Eq. (22)–(25)、Fig. 17–Fig. 18 | 核对 SST 离线/实时波形、资源曲线与 BE 推导 |
| [pdf:p12 Sec. V-A2–B3, Eq. (26)–(29), Fig. 19] | Sec. V-A2–B3、Eq. (26)–(29)、Fig. 19 | 核对 Boost/VSC 拓扑与波形误差、块加边对角形式 |
| [pdf:p13 Sec. V-B4–C, Sec. VI, Appendix A–B, Eq. (30)–(34)] | Sec. V-B4–C、Sec. VI、Appendix A–B、Eq. (30)–(34) | 核对黑盒/变参局限、GitHub 链接与 LTE 推导前半段 |
| [pdf:p14 Appendix B, Eq. (35)–(38), Ref. 1–28] | Appendix B、Eq. (35)–(38)、Ref. 1–28 | 核对单步延时一阶精度结论与前 28 条文献 |
| [pdf:p15 Ref. 29–38] | Ref. 29–38、作者简介 | 核对剩余文献与作者背景 |
