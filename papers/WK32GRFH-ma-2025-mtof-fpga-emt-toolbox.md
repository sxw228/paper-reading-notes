# MTOF: A Novel FPGA-Based EMT Toolbox in MATLAB

**作者**：Xin Ma, Xiao-Ping Zhang
**出处**：IEEE Transactions on Power Systems, Vol. 40, No. 5, pp. 3736–3749, September 2025
**年份**：2025
**DOI**：10.1109/TPWRS.2025.3535841
**Zotero key**：WK32GRFH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：FPGA 电磁暂态（EMT）实时仿真需手工编写数千行 VHDL 并处理并行逻辑、资源分配、时序与布线，初学者常需至少 6 个月；商用实时仿真器（如 RTDS、RT-LAB）不向终端用户公开底层 FPGA 源码，而高层次综合工具（如 Xilinx AccelDSP、HDL Coder）不支持含可变离散时延的分布式传输线且需反复优化 [pdf:p1 Sec. I] [pdf:p4 Sec. II-D1b] [pdf:p6–p7 Sec. III-A, Fig. 14]。论文提出基于 MATLAB 计算引擎的 MATLAB-to-FPGA（MTOF）工具箱，从用户输入的浮点参数数组自动生成透明 VHDL 与 `.COE` 文件，面向教学与科研 [pdf:p1 Sec. I] [pdf:p7 Sec. III-B, Fig. 15]。
- **内置 EMT 元件模型**：覆盖六类元件与网络方程，均采用 IEEE-754 浮点运算：（1）梯形法离散 RLC 支路 [pdf:p2 Eq. (1)–(2)]；（2）三相变压器（支持 YY/YD/DY/DD，文中给出忽略励磁的 YY 公式）[pdf:p2 Eq. (3)–(6)]；（3）有损分布式传输线行波模型及线性插值 [pdf:p2 Eq. (7)–(11)]；（4）节点导纳矩阵方程 [pdf:p2–p3 Eq. (12)]；（5）dq0 同步发电机与机电耦合线性预测及高斯消元求解 [pdf:p3 Eq. (13)–(24)]；（6）构网型变流器（GFM）电压源开关模型、有功/无功环及虚拟摇摆方程 [pdf:p3 Sec. II-B6, Fig. 2, Eq. (25)–(30)]。
- **硬件数据格式器与优化机制**：MTOF 将 EMT 方程拆分为三类硬件单元 [pdf:p4 Sec. II-D, Fig. 4]：
  - **存储单元（Memory Unit）**：仅提取必要常数转为一维向量与预计算地址，支持二进制/十六进制/浮点及 `.VHD`/`.COE`；分布式传输线历史电流表采用固定深度 `g_max = a*b*c` 并于每步末尾移位 `a*b` 个元素，避免存储随仿真时长增长 [pdf:p4–p5 Sec. II-D1, Fig. 5–Fig. 6, Eq. (31)–(33)]。
  - **子模块（Sub Module）**：简单高频运算（>30 次，如传输线）采用流水线设计；复杂低频运算（<10 次，如高斯消元）采用非流水线串行复用设计 [pdf:p5 Sec. II-D2a, Fig. 7]。矩阵分解对开关变矩阵预存稳态/故障逆阵（1-bit `Fault_en` 切换）并借传输线解耦仅存 `n x n` 块，省 `m^2 - n` 个乘加器；对时变矩阵（如 7×7 同步机矩阵 `R(t)`）离线预计算常量块 `D*`，FPGA 仅实时求 3×3 变块逆 `A*(t)`，至少省 42 个除法器 [pdf:p5 Sec. II-D2b, Fig. 8]。另通过补零实现维度复用、改变常数符号实现不同 RLC 支路复用 [pdf:p6 Sec. II-D2c, Fig. 9–Fig. 10]。
  - **主控制器（Main Controller）**：以有限状态机（FSM）编排非流水线交错调度（如 10 台 10 状态/100 周期同步机需 2000 周期）与流水线读写地址同步 [pdf:p6–p7 Sec. II-D3, Fig. 11–Fig. 13]。
- **工具箱架构与代码生成流程**：采用四阶段架构（输入→模型→综合→下载），核心 M 文件为 `Input.m`、`Parameter.m`、`Address.m`、`Initial.m`（支持零起动与稳态起动）、`Model.m`（正则识别公式端口并自动例化 IP 核）与 `Setting.m`（修改常量声明适配流水/非流水时序），最终导出 `.VHD`/`.COE` 交由 Xilinx ISE 编译生成 `.bit` 下载至 FPGA [pdf:p7–p10 Sec. III-B, Sec. IV, Sec. V-B, Fig. 15–Fig. 23]。相关开源代码与说明托管于 IEEE Dataport [pdf:p9 Sec. IV-F] [pdf:p14 Ref. 20]。
- **验证边界、作者声称与未报告项**：
  - **实验测得**：在单块 Xilinx ML605（100 MHz）上完成 4 机 11 节点、10 机 39 节点及含 1 台 IBR 的改进 39 节点系统单相故障仿真，全部满足 50 us 步长实时约束且平均相对误差 < 2% [pdf:p10–p13 Sec. V, Table I–III, Fig. 24–Fig. 31]。
  - **原文内部数值差异（据实记录）**：4 机 11 节点步内耗时正文记 `25.4 us`、Fig. 30(a) 标注 `24.9 us`；10 机 39 节点 `v_q` 最大绝对误差正文记 `0.0589`、Fig. 28(b) 图内标注 `0.0229`；4 机 11 节点正文称观测 `SG1` 而 Fig. 27 图题写 `G2` [pdf:p10–p12 Sec. V-D–E, Fig. 27–Fig. 28, Fig. 30(a)]。
  - **作者声称与未报告项**：“无 MTOF 需 ≥6 个月”系作者针对初学者的经验估计而非受控实验 [pdf:p1 Sec. I] [pdf:p13 Table II]；未报告宿主机 CPU/内存配置、Xilinx ISE 编译综合耗时、ML605 所用具体器件型号（仅给资源总量）及 32 位/64 位浮点在各算例中的具体位宽选择（Fig. 31 文件名含 `64bits`，Fig. 19 含 `single`）[pdf:p9–p10 Sec. IV-D, Sec. V-A] [pdf:p12 Fig. 31]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与指标**：
  - 传输线历史电流存储索引与移位 [pdf:p5 Eq. (31)–(33)]：`g(t) = p*q*w <= g_max = a*b*c`；`I_TL(g(t)) = I(g(t) + a*b)`（`t = dt`）。
  - 同步机 dq0 求解与 GFM 摇摆离散方程 [pdf:p3 Eq. (22)–(23), Eq. (29)–(30)]：`i_dq0(t) = inv(R(t)) * (v_dq0^out(t) - v_hist(t-dt))`；`omega(t) = c1*P(t) + c1*P(t-dt) + c2*omega(t-dt) + c3`。
  - 平均相对误差指标 [pdf:p10 Eq. (34)]：`eps = [sum_{t=0}^n (|V_FPGA(t) - V_MATLAB(t)| / |V_MATLAB(t)|) * 100%] / (n / dt)`。
- **软硬件环境与基线**：
  - **软件**：Host PC 运行 MATLAB 2018b（安装 MTOF 工具箱）与 Xilinx ISE（编译 `.VHD`/`.COE` 生成 `.bit`）[pdf:p9–p10 Sec. V-A, Fig. 22]。
  - **硬件**：单块 ML605 FPGA 开发板（768 DSP、416 RAM、301,440 registers、150,720 LUTs，系统时钟 100 MHz，采用 IEEE-754 浮点与分布式存储 IP 核）[pdf:p10 Sec. V-A]。
  - **仿真步长与故障工况**：步长 `dt = 50 us`（5000 时钟周期）；4 机 11 节点在 Bus 7 施加 1.0–1.1 s 单相故障，10 机 39 节点在 Bus 6 施加 1.0–1.1 s 单相故障，1-IBR 39 节点（Bus 1 接 1 台 VSG-IBR，其余同步机换为电压源）在 Bus 6 施加 0.8–0.9 s 单相故障 [pdf:p4 Sec. II-Cf] [pdf:p10–p11 Sec. V-C–E, Fig. 24–Fig. 26]。
  - **对比基线**：精度对比参考 MATLAB 与 Simulink 模型；开发时间与代码量对比手工编写 VHDL [pdf:p10–p13 Sec. V-D, Table II–III]。

| 测试系统（ML605, 100 MHz, dt=50 us） | 单步耗时 | Reg / LUT / RAM / DSP (%) | 代码生成耗时 | M 文件数（行数）/ FPGA 文件数（行数）/ 代码比 | 误差指标 | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| 4-machine 11-bus | 25.4 us（Fig. 30a: 24.9 us） | 34 / 78 / 12 / 91 | 50 s | 3（2,280）/ 87（94,572）/ 2.4% | `v_q` 最大绝对误差 0.0224，平均相对误差 0.30% | [pdf:p11 Sec. V-D1, V-E] [pdf:p12 Table I, Fig. 30(a)] [pdf:p13 Table II–III] |
| 10-machine 39-bus | 47.0 us | 34 / 87 / 12 / 92 | 300 s | 3（2,431）/ 87（97,352）/ 2.5% | `v_q` 最大绝对误差正文 0.0589（Fig. 28b: 0.0229），平均相对误差 1.49% | [pdf:p11 Sec. V-D2, V-E] [pdf:p12 Table I, Fig. 28(b), Fig. 30(b)] [pdf:p13 Table II–III] |
| 1-IBR 39-bus | 17.0 us | 23 / 94 / 11 / 14（乘法器未用 DSP48E） | 30 s | 14（4,591）/ 93（72,427）/ 6.3% | 标幺有功绝对误差 < 2%，频率绝对误差 < 1% | [pdf:p11 Sec. V-D3, V-E] [pdf:p12 Table I, Fig. 29, Fig. 30(c)] [pdf:p13 Table II–III] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与图/表/公式定位 | 回查要点 |
| --- | --- | --- |
| [pdf:p1 Abstract, Sec. I] | 题名、作者、Abstract、Sec. I | 核对卷期（Vol. 40, No. 5, Sep. 2025）、DOI 与工具箱定位 |
| [pdf:p2 Sec. II-A–B4, Fig. 1, Eq. (1)–(11)] | Sec. II-A–B4、Fig. 1、Eq. (1)–(11) | 核对 MTOF 三层建模映射（Fig. 1）及 RLC/变压器/分布参数线路方程 |
| [pdf:p3 Sec. II-B4–C, Fig. 2, Eq. (12)–(30)] | Sec. II-B4–C、Fig. 2、Eq. (12)–(30) | 核对节点方程、同步机线性预测与 GFM 双闭环框图及方程 |
| [pdf:p4 Sec. II-C–D1b, Fig. 3–Fig. 5] | Sec. II-C–D1b、Fig. 3–Fig. 5 | 核对 MATLAB 与 FPGA 对比表、数据格式器及存储标准化框图 |
| [pdf:p5 Sec. II-D1b–D2b, Fig. 6–Fig. 8, Eq. (31)–(33)] | Sec. II-D1b–D2b、Fig. 6–Fig. 8、Eq. (31)–(33) | 核对传输线循环移位存储、流水/非流水子模块及矩阵分解省资源机制 |
| [pdf:p6 Sec. II-D2c–D3, Sec. III-A, Fig. 9–Fig. 12] | Sec. II-D2c–D3、Sec. III-A、Fig. 9–Fig. 12 | 核对维度/符号硬件复用设计、主控 FSM 与非流水线调度公式 |
| [pdf:p7 Sec. III-A–B, Fig. 13–Fig. 15] | Sec. III-A–B、Fig. 13–Fig. 15 | 核对流水线调度、MTOF/HDL Coder/ISE 数据流对比与四阶段总架构 |
| [pdf:p8 Sec. III-B, Sec. IV-A–D, Fig. 16–Fig. 18] | Sec. III-B、Sec. IV-A–D、Fig. 16–Fig. 18 | 核对 `Input`、`Address.m`、`Parameter.m` 的 MATLAB 实现示例 |
| [pdf:p9 Sec. IV-D–F, Sec. V-A, Fig. 19–Fig. 21] | Sec. IV-D–F、Sec. V-A、Fig. 19–Fig. 21 | 核对 `Initial.m`、`Model.m`、`Setting.m` 代码片段与 MATLAB 2018b 环境 |
| [pdf:p10 Sec. V-A–D1, Fig. 22–Fig. 24, Eq. (34)] | Sec. V-A–D1、Fig. 22–Fig. 24、Eq. (34) | 核对 ML605 资源规格、9 步工作流、4 机 11 节点拓扑与误差定义式 |
| [pdf:p11 Sec. V-D1–E, Fig. 25–Fig. 27] | Sec. V-D1–E、Fig. 25–Fig. 27 | 核对 10 机/1-IBR 39 节点拓扑、4 机故障波形及精度/耗时正文叙述 |
| [pdf:p12 Sec. V-E–F, Table I, Fig. 28–Fig. 31] | Sec. V-E–F、Table I、Fig. 28–Fig. 31 | 核对 10 机与 IBR 波形、ML605 资源表、三算例实时时序图与 VHDL 清单 |
| [pdf:p13 Sec. V-F–H, Sec. VI, Table II–III, Ref. 1–12] | Sec. V-F–H、Sec. VI、Table II–III、Ref. 1–12 | 核对代码生成耗时表、代码行数/压缩比表、结论与前 12 条文献 |
| [pdf:p14 Ref. 13–20] | Ref. 13–20、作者简介 | 核对 IEEE Dataport 开源代码链接（Ref. 20）及作者背景 |
