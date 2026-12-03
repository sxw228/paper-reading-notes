# Scalable and Real-Time Power System Simulation Based on Heterogeneous CPU-FPGA Co-operation

**作者**：Hangyu Yang, Jiyuan Liu, Mingwang Xu, Wei Gu, Yongming Tang, He Li
**出处**：2025 IEEE International Symposium on Circuits and Systems (ISCAS)
**年份**：2025
**DOI**：10.1109/ISCAS56072.2025.11043656
**Zotero key**：AD4UYL5V

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：含 GaN/SiC 开关的现代电力电子系统需纳秒至亚微秒级实时步长（开关频率的 20–100 倍），CPU 仿真器受 PCI 总线传输延迟限制难以满足低于 $1\text{ ms}$ 的实时步长；而既有 FPGA 加速器通常针对单一变换器拓扑固化优化，缺乏免重生成比特流的多拓扑灵活仿真与可扩展能力 [pdf:p1 Sec. I] [pdf:p2 Sec. II-C] [pdf:p4 Sec. IV-C]。
- **方法机制**：
  1. **CPU-FPGA 异构分工与 DPDK 零拷贝通信**：CPU 负责延时不敏感的大步长系统级电网仿真、结果汇总与控制，并将开关状态矩阵 $G_{\text{nodal}}^i$ 传至 FPGA；FPGA 执行高频开关器件的细粒度小步长实时仿真，多块 FPGA 通过以太网交换机互连并采用 DPDK 零拷贝技术降低通信延时 [pdf:p2–p4 Sec. III-A–B, Sec. IV-A, Fig. 5]。
  2. **拓扑感知与灵活矩阵分解**：基于节点分析法（NAM），开关与二极管用二值电导 $G_{\text{on}}/G_{\text{off}}$ 表示，电容、电感与电压源化为诺顿伴随电路 [pdf:p2 Sec. II-B, Fig. 2]；将电路拓扑建模为有向图矩阵 $M_{\text{nodal}}$，FPGA 端利用乒乓缓冲存储 $G_{\text{nodal}}^i$ 与 $M_{\text{nodal}}$，经行优先零元素比较器（Zero-CMP）与计数器生成非零索引，并基于区域分解将矩阵拆分为低维子块（利用对角块稀疏性与转置块冗余），以压缩稀疏行（CSR）格式存放以支持多拓扑切换而无需重新生成比特流 [pdf:p2–p3 Sec. III-A, Fig. 3] [pdf:p4 Sec. IV-C]。
  3. **四级流水线 MVM 计算数据通路**：单步 NAM 迭代拆分为四个矩阵向量乘法模块——MVM (A) 算历史电流、MVM (B) 算注入电流、MVM (C) 算节点电压、MVM (D) 算支路电压；各 MVM 采用按列串行输入、行级并行乘加（调用 DSP 核）的流水线架构，$M$ 维矩阵向量乘需 $M$ 个时钟周期 [pdf:p2–p3 Sec. III-B, Fig. 4]。
  4. **动态定点量化（DFP）**：基于对 10,000 组实际电力系统数据的数值范围与振荡分析，针对电流计算易溢出而电压更新需高小数精度的差异，对 MVM (A)/(B) 采用 $Q(48,20)$、对 MVM (C)/(D) 采用 $Q(48,30)$，中间经移位寄存器阵列调整定标，48 位宽与 FPGA 的 DSP48 架构对齐 [pdf:p3 Sec. III-C, Table I]。
- **验证边界与未报告项**：
  - 验证对象为 4 种基本变换器拓扑：Boost、半桥（HB）、全桥（FB）与三相电压源换流器（VSC），开关频率均设 $100\text{ kHz}$，对比步长 $0.5\,\mu\text{s}$、$1\,\mu\text{s}$、$5\,\mu\text{s}$，精度基准为 PSCAD 离线仿真 [pdf:p3–p4 Sec. IV-A–B, Table III]。
  - 硬件平台为双路 AMD EPYC 9554 CPU + 256 GB DDR5 内存服务器经以太网连接两块 XCKU060 FPGA（另在 XC7K325T 上对比评估），实测含计算延时在内的 DPDK 数据传输总延时为 $0.3\,\mu\text{s}$，满足 $0.5\,\mu\text{s}$ 实时步长 [pdf:p3–p4 Sec. IV-A, Fig. 5, Table II]。
  - **未报告与口径差异项**：全文未给出 4 种拓扑的具体电路参数（$R,L,C$、额定电压/功率、$G_{\text{on}}/G_{\text{off}}$）、未展示任何时域对比波形图、未给出相对误差定义公式，也未报告多机/多 FPGA 联合大电网算例实测数据 [pdf:p3–p4 Sec. IV]；文中未说明 $G_{\text{nodal}}^{-1}$ 在多开关状态下的预计算与片上存储开销如何随开关数扩展；此外，摘要与 Sec. I 所述 $0.41\%$ 相对误差对应 Table II 中 64-bit 定点（$0.4148$），而 DFP 对应 $0.5746$（即 Table III 在 $0.5\,\mu\text{s}$ 下平均 $0.57\%$），且 Sec. IV-C 给出 $30.8\%$ LUT 降幅对应 XCKU060（$7489\to 5184$）、$43.8\%$ DSP 降幅对应 XC7K325T（$192\to 108$）[pdf:p1 Abstract, Sec. I] [pdf:p4 Sec. IV-C, Table II–III]。

## 2. 关键公式、实验配置与核心量化表

- **NAM 核心离散方程** [pdf:p2 Eq. (1)–(6)]：
  - 等效导纳：$G_{\text{eq}}^n=\alpha\frac{2C}{\Delta t}+\beta\frac{\Delta t}{2L}+\xi\frac{1}{R_s}$（$C$: $\alpha=-1$；$L$: $\beta=1$；电压源: $\xi=1$，其余系数为 0）。
  - 单步迭代：$I_{\text{his}}^{t_{n+1}}=G_{\text{nodal}}V_s^{t_n}+I_{\text{inj}}^{t_n}$，$I_s^{t_{n+1}}=U_s^{t_{n+1}}G_{R_s}$（电压源支路），$I_{\text{inj}}^{t_{n+1}}=M_{\text{nodal}}(I_{\text{his}}^{t_{n+1}}+I_s^{t_{n+1}})$，$V_{\text{nodal}}^{t_{n+1}}=G_{\text{nodal}}^{-1}I_{\text{inj}}^{t_{n+1}}$，$V_s^{t_{n+1}}=M_{\text{nodal}}V_{\text{nodal}}^{t_{n+1}}$。
- **DFP 量化配置（Table I）[pdf:p3 Table I]**：MVM (A) 历史电流与 MVM (B) 注入电流范围 $[2^{-5}, 2^{16}]$，量化 $Q(48,20)$；MVM (C) 节点电压与 MVM (D) 支路电压范围 $[2^{-8}, 2^{12}]$，量化 $Q(48,30)$。
- **核心量化对比（Table II 与 Table III）**：

| 指标 / 方案 | 平台与量化 | FMAX / 延时 | 资源（LUT / FF / BRAM / DSP） | 相对误差（vs. PSCAD） | 证据页 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ours（Fixed 64-bit） | XC7K325T，Boost/HB/FB/VSC | 150 MHz / 134 ns | 7566 / 13305 / 36 / 192 | 0.4148（%） | [pdf:p4 Table II] |
| Ours（DFP） | XC7K325T，Boost/HB/FB/VSC | 150 MHz / 134 ns | 5290 / 9742 / 28 / 108 | 0.5746（%） | [pdf:p4 Table II] |
| Ours（Fixed 64-bit） | XCKU060，Boost/HB/FB/VSC | 200 MHz / 100 ns | 7489 / 13305 / 36 / 108 | 0.4148（%） | [pdf:p4 Table II] |
| Ours（DFP） | XCKU060，Boost/HB/FB/VSC | 200 MHz / 100 ns | 5184 / 9743 / 28 / 108 | 0.5746（%） | [pdf:p4 Table II] |
| 既有对比（代表项） | XC7K410T [7] Boost；XC7A200T [12] HB/FB；XC7K325T [15] VSC | [7] 100 ns；[12] 50 ns；[15] 500 ns | [7] 5173/9742/0/135；[15] 23731/15753/31/128 | [12] 4%；[13][14] 1% | [pdf:p4 Table II] |
| Ours 分拓扑精度（$0.5\,\mu\text{s}$） | $100\text{ kHz}$ 开关频率，4 种拓扑 | — | — | Boost $1.28\%$，HB $0.42\%$，FB $0.32\%$，VSC $0.27\%$，均值 $0.57\%$ | [pdf:p4 Table III] |
| Ours 分拓扑精度（$1\,\mu\text{s}$ / $5\,\mu\text{s}$） | $100\text{ kHz}$ 开关频率，4 种拓扑 | — | — | $1\,\mu\text{s}$ 均值 $0.50\%$（$0.24\%\text{–}1.07\%$）；$5\,\mu\text{s}$ 均值 $0.47\%$（$0.19\%\text{–}1.04\%$） | [pdf:p4 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/公式 | 内容与回查用途 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I, Sec. II-A, Fig. 1 | 元数据、三点贡献摘要与实时/非实时步长调度时序图（Fig. 1）；核对实时步长定义与摘要宣称数据时回查 |
| [pdf:p2] | Sec. II-B–C, Sec. III-A–B, Fig. 2, Eq. (1)–(6) | 开关/二极管/RLC/电压源等效模型图（Fig. 2）、NAM 六个核心离散式（Eq. (1)–(6)）及拓扑有向图与 CSR 矩阵分解文字说明；复现求解方程时必查 |
| [pdf:p3] | Sec. III-B–C, Sec. IV-A, Fig. 3–4, Table I | 拓扑感知灵活矩阵分解硬件流（Fig. 3）、四级 MVM 求解回路与流水线时序（Fig. 4）、DFP 位宽配置表（Table I）及服务器/FPGA 配置；复现硬件架构与定标时必查 |
| [pdf:p4] | Sec. IV-A–C, Sec. V–VI, Table II–III, Fig. 5 | 跨文献 FPGA 加速器资源/延时/误差总表（Table II）、三步长四拓扑相对误差表（Table III）、实物系统照片（Fig. 5）、结论与国网资助号；引用量化指标与核对口径时必查 |
| [pdf:p5] | References [3]–[22] | 参考文献列表（含多种 FPGA 实时仿真与开关建模对比文献 [7], [11]–[22]）；追溯对比基线原文时回查 |
