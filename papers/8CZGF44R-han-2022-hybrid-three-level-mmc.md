# Real-Time Simulation of Hybrid Three-Level and Modular Multilevel Converter Based on Complete Equivalent Model for High Voltage Direct Current Transmission System

**作者**：Jintao Han, Levi M. Bieber, Jared Paull, Liwei Wang, Wei Li, Jean-Nicolas Paquin
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 9, pp. 42–54, 2022
**年份**：2022
**DOI**：10.1109/OAJPE.2021.3138345
**Zotero key**：8CZGF44R

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题
在 VSC-HVDC 混合三电平与模块化多电平变换器（H3LC）的电磁暂态（EMT）离线与实时仿真中，器件级详细模型（DM）包含大量半导体开关与动态节点，计算负担极大；既有详细等效模型（DEM，文献 [28]）虽用独立等效模块分别表示交流侧级联全桥子模块（CFs）和保护支路全桥子模块（PFs），但仍显式保留 T 型三电平变换器及保护支路开关（三相共 24 个二极管、9 个受控电压源、3 个快速机械开关 FMS、6 个反串联 IGBT 及 12 个三电平 IGBT）[pdf:p2 Sec. I]、[pdf:p4 Sec. III, Fig. 3]。此外，由于 H3LC 拓扑与控制与传统 MMC 不同，现有 MMC 的 CPU-FPGA 联合仿真与半桥排序算法无法直接套用 [pdf:p2 Sec. I]、[pdf:p7 Sec. IV-B]。

### 1.2 核心方法机制
- **完整等效模型（CEM）**：将 T 型三电平变换器、交流侧级联 CFs 与保护支路合并为每相单个等效模块（EM，含全桥二极管电路及两个互补受控电压源 $V_{deblk,j}$ 与 $V_{blk,j}$），并用三相六脉波二极管桥加三个理想开关 $S$ 表征闭锁态下的三电平整流路径 [pdf:p4–p5 Sec. III, Fig. 4, Fig. 5]。三相 CEM 总计仅需 18 个二极管、6 个交流侧受控电压源和 3 个理想开关，移除了全部 IGBT 开关，同时在直流侧用两个受控电压源替代上下极电容 $v_{pc}^{up}$、$v_{pc}^{lo}$ [pdf:p5–p6 Sec. III, Fig. 4, Fig. 5]。
- **CPU-FPGA 多速率实时仿真架构**：在 OPAL-RT OP5700（含 Xilinx Virtex-7 VC707 FPGA）上采用双 CPU 核 + FPGA 架构 [pdf:p6 Sec. IV, Fig. 7]。CPU 1 运行上层与下层控制（生成 $S_{DS}$ 与 $N_{ref}$），CPU 2 运行主电路及交直流电网，双 CPU 通过基板共享 RAM 同步通信；FPGA 以 $T_{FPGA}=250\ \text{ns}$ 步长执行子模块电容电压计算、均压排序及 14 路受控源信号生成，并在每个 $T_{CPU}=30\ \mu\text{s}$ 同步时刻经 PCIe 交换数据（$\tau=T_{CPU}/T_{FPGA}=120$）[pdf:p6 Sec. IV-A, Fig. 7]、[pdf:p8 Sec. V]。为缓解多速率采样误差，FPGA 送往 CPU 的受控源信号取前 $\tau$ 个 FPGA 步长的平均值 [pdf:p6–p7 Sec. IV-A, Eq. (22)]。
- **面向 H3LC 全桥子模块的部分排序均压算法（PS-VBC）**：基于文献 [18] 扩展至全桥子模块的正投（$s_{i,j}=1$）、负投（$-1$）和旁路（$0$）三态 [pdf:p7 Sec. IV-B, Fig. 8]。仅在 $N_{ref,j}\neq N_{pre,j}$ 时触发；正常情况下每个 FPGA 步长仅切换 1 个子模块（依 $N_{ref,j}$ 极性与相电流 $i_j$ 方向寻最大或最小电容电压），但在三电平换相导致全部 CFs 已投入且 $N_{ref,j}$ 极性翻转时，Step 2 在单个 FPGA 步长内将所有已投入 CFs 同步反极性切换 [pdf:p7 Sec. IV-B, Fig. 8]。针对每相 256 个 FBSM 采用串并行排序需 21 个 10 ns 时钟周期（210 ns），再加 4 个周期更新开关函数与电容电压，总计 $T_{FPGA}=250\ \text{ns}$ [pdf:p8 Sec. V]。

### 1.3 验证范围、前提与未报告项
- **已验证对象与工况**：600 kV、1000 MW 经 200 km 直流电缆和 Y-Δ 变压器并网的单端 H3LC 测试系统，每相含 256 个 CFs（三相共 768 个）和 308 个 PFs（按 $N_{PF}=1.2 N_{CF}$ 设计）[pdf:p3 Eq. (8)]、[pdf:p7 Sec. IV-B]、[pdf:p8 Sec. V, Fig. 9]。离线验证以 DEM 为基准对比功率阶跃反转（0→1000 MW 逆变→−1000 MW 整流）及直流电缆中点极间（P-P）短路故障闭锁/恢复 [pdf:p8–p9 Sec. V-A–B]；实时 CEM 以离线 CEM 为基准对比 1000 MW 稳态运行及 0.29 s 触发的直流极间故障闭锁（0.292 s 闭锁 CFs，0.294 s 投入 PFs，0.39 s 故障清除，0.46 s 解锁恢复）[pdf:p9–p11 Sec. V-C–D]。
- **作者声称与约束**：作者指出 CEM 可不改电路结构推广至两电平、NPC、飞跨电容及嵌套 T 型等多电平拓扑（未在本文给出实测验证）[pdf:p2 Sec. I]；$\tau$ 须满足单 CPU 步长内 $|N_{ref,j}-N_{pre,j}|\le\tau$（本例变化小于 10，远小于 $\tau=120$）[pdf:p8 Sec. V]。
- **未报告项**：详细变换器电气参数（如 $C_{SM}$、$C_{SM,PF}$、$C_{pc}$、变压器与电缆参数）未在本文列出（仅引用文献 [3]）[pdf:p8 Sec. V]；未给出实时仿真波形与离线参考之间的定量数值误差指标（如 RMSE 或最大相对误差），仅通过波形叠加目视比对 [pdf:p8–p12 Sec. V]；未接入物理控制器进行 CHIL 实测，且未报告 OP5700 的具体 CPU 型号及实时仿真单步 CPU 实测耗时（仅称 $30\ \mu\text{s}$ 为不超时的最小步长）[pdf:p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与变量
- **H3LC 调制与三次谐波注入**：相电压 $v_j(\theta)=V_{1h,j}\sin(\theta)$，三电平基波幅值 $V_{1h,j}=\frac{2}{\pi}\cos(\alpha)v_{dc}$ [pdf:p3 Eqs. (1)–(2)]；注入三次谐波后链节电压 $v_{cl,j}(\theta)=v_{3lc,j}(\theta)-v_{1h,j}(\theta)-V_{3h,j}\sin(3\theta)$，其中 $V_{3h,j}=\frac{v_{dc}/4-V_{1h,j}\sin(\alpha)}{\sin(3\alpha)}$，将 $|v_{cl,j}|$ 限制在 $\pm v_{dc}/4$ 内 [pdf:p3 Eqs. (4)–(5)]；当最大调制比 $\hat{m}_{max}=1.26$ 时，保护支路闭锁电压 $v_{PF,blk}=0.3v_{dc}$，子模块数 $N_{PF}=1.2N_{CF}$ [pdf:p3 Eqs. (6)–(8)]。
- **CEM 等效受控源与前向欧拉离散**：解锁态（$b=1, \bar{b}=0$）下 $V_{deblk,j}=b(v_{ncl,j}-v_{3lc,j})$，$v_{ncl,j}=\sum_{i=1}^{N_{CF}} s_{i,j}v_{c,j}^i$，$v_{3lc,j}=s_{T1,j}v_{pc}^{up}-s_{T2,j}v_{pc}^{lo}$，$v_{c,j}^i(t+\Delta t)=v_{c,j}^i(t)+i_j\Delta t\frac{s_{i,j}}{C_{SM}}$ [pdf:p5 Eqs. (9)–(13), Eq. (16)]；闭锁态（$b=0, \bar{b}=1$）下 $V_{blk,j}=\bar{b}(v_{bcl,j}+v_{pb,j})$，其中 $v_{bcl,j}(t+\Delta t)=\sum_{i=1}^{N_{CF}}\left(v_{c,j}^i(t)+|i_j|\Delta t\frac{1}{C_{SM}}\right)$，$v_{pb,j}(t+\Delta t)=\sum_{i=1}^{N_{PF}}\left(v_{c,PF,j}^i(t)+|i_j|\Delta t\frac{1}{C_{SM,PF}}\right)$ [pdf:p5 Eqs. (11), (14)–(15)]、[pdf:p6 Table 1]。直流上下极电容电流与电压按 $i_{calc}^{up}=b(i_{dc}-(s_{T1,a}i_a+s_{T1,b}i_b+s_{T1,c}i_c))+\bar{b}i_{pc}^{up}$、$i_{calc}^{lo}=b(i_{dc}+(s_{T2,a}i_a+s_{T2,b}i_b+s_{T2,c}i_c))+\bar{b}i_{pc}^{lo}$ 及前向欧拉更新 [pdf:p6 Eqs. (17)–(20), Table 1]。
- **多速率同步平均**：$\tau=T_{CPU}/T_{FPGA}$，送往 CPU 的受控源均值 $\bar{v}_{cs}(t+T_{CPU})=\frac{1}{\tau}\sum_{k=1}^{\tau} v_{cs}(t+kT_{FPGA})$ [pdf:p6 Eqs. (21)–(22)]。

### 2.2 FPGA 资源占用（Table 2，768 个 FBSMs，100 MHz 时钟，Virtex-7 VC707）[pdf:p6 Sec. IV]、[pdf:p7 Sec. IV-B, Table 2]

| 资源类型 | 已用（Used） | 占比 | 可用总量（Available） |
| :--- | :--- | :--- | :--- |
| Slices | 59,791 | 78.78% | 75,900 |
| Registers | 163,663 | 26.95% | 607,200 |
| LUTs | 182,110 | 59.98% | 303,600 |
| RAM36 | 218 | 21.17% | 1,030 |
| RAM18 | 51 | 2.48% | 2,060 |
| DSP Blocks | 0 | 0% | 2,800 |

### 2.3 离线仿真执行耗时对比（Table 3，1 s 仿真，步长 30 µs，MATLAB/Simulink 2014b，Intel Core i5-7440HQ 2.8 GHz / 8 GB RAM / Win10）[pdf:p7–p8 Sec. V]、[pdf:p11–p12 Sec. V-E, Table 3]

| 每相 FBSM 数量 | DM 耗时 | DEM 耗时 | CEM 耗时 | CEM 相对 DEM 效率提升 |
| :--- | :--- | :--- | :--- | :--- |
| 30 | 123 s | 44 s | 32 s | 27.3% |
| 60 | 1204 s | 61 s | 47 s | 23.0% |
| 90 | 2506 s | 76 s | 59 s | 22.4% |
| 120 | 4624 s | 95 s | 75 s | 21.1% |
| 256 | 30464 s | 168 s | 139 s | 17.3% |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/表格定位 | 核心内容与何时值得回查 |
| :--- | :--- | :--- |
| `[pdf:p1]` | [pdf:p1 Title, Abstract, Nomenclature] | 核对题名、作者单位（UBC 与 OPAL-RT）、资助、出版卷期（Vol. 9, 2022, p. 42）及全文缩写表。 |
| `[pdf:p2]` | [pdf:p2 Sec. I] | 核对 HCMC/H3LC 背景、DM/DEM 文献综述及作者声称的 CEM 跨拓扑扩展能力。 |
| `[pdf:p3]` | [pdf:p3 Sec. I, Sec. II-A, Fig. 1, Eqs. (1)–(8)] | 回查四项核心贡献清单、Fig. 1 H3LC 主电路拓扑（含保护支路 FMS 与反串联 IGBT、CFs、T 型三电平）及调制/闭锁公式 (1)–(8)。 |
| `[pdf:p4]` | [pdf:p4 Sec. II-B, Sec. III, Fig. 2, Fig. 3, Fig. 4] | 回查 Fig. 2(a)–(d) 下层控制框图（DS 触发、三次谐波注入、链节能量均衡、NLC/VBC）；对比 Fig. 3 DEM 与 Fig. 4 CEM 电路结构差异。 |
| `[pdf:p5]` | [pdf:p5 Sec. III, Fig. 5, Fig. 6, Eqs. (9)–(16)] | 回查 Fig. 5(a)–(b) CEM 等效模块与直流极电容计算框图、Fig. 6 三电平工作模式及 Eqs. (9)–(16)（注意 Eq. (14)–(15) 含 $|i_j|$）。 |
| `[pdf:p6]` | [pdf:p6 Sec. III, Sec. IV-A, Table 1, Fig. 7, Eqs. (17)–(22)] | 回查 Table 1 解锁/闭锁受控源信号总表、Fig. 7 双 CPU+FPGA 多速率架构及 PCIe/RAM 信号流、Eqs. (17)–(22)。 |
| `[pdf:p7]` | [pdf:p7 Sec. IV-B, Fig. 8, Table 2, Sec. V] | 回查 Fig. 8 PS-VBC 五步流程图（含全桥正/负/旁路及 Step 2 极性翻转逻辑）与 Table 2 FPGA 资源占用明细。 |
| `[pdf:p8]` | [pdf:p8 Sec. V, Sec. V-A–B, Fig. 9, Fig. 10] | 回查 21+4 时钟周期（250 ns）时序核算、$\tau=120$ 依据、Fig. 9 测试系统图（600 kV / 200 km 电缆）及 Fig. 10 离线功率反转波形。 |
| `[pdf:p9]` | [pdf:p9 Sec. V-B–C, Fig. 11, Fig. 12] | 回查 Fig. 11 离线直流极间故障波形（含 −42 kA 峰值电流与 0.56 s 清除）及 Fig. 12 实时 vs 离线稳态总电容电压、极电压与 10 个 CF 单体电压波形。 |
| `[pdf:p10]` | [pdf:p10 Sec. V-C–D, Fig. 13, Fig. 14] | 回查 Fig. 13 稳态 $v_{ncl,a}$、$v_{3lc,a}$、$V_{deblk,a}$ 波形及 Fig. 14 实时 vs 离线直流故障（0.29 s 故障、0.39 s 清除、0.46 s 解锁）宏波形。 |
| `[pdf:p11]` | [pdf:p11 Sec. V-D–E, Fig. 15, Fig. 16] | 回查 Fig. 15 故障期间 6 路受控源切换细节（含 0.292 s 与 0.294 s 两级阶跃）及 Fig. 16 闭锁瞬间相电流与 10 个 CF/PF 电容电压微观对比。 |
| `[pdf:p12]` | [pdf:p12 Sec. V-E, Sec. VI, Fig. 17, Table 3, References] | 回查 Fig. 17 故障恢复阶段相电流与 10 个 CF 电压波形、Table 3 离线 DM/DEM/CEM 耗时与加速比表及全文结论。 |
| `[pdf:p13]` | [pdf:p13 References, Biographies] | 回查参考文献 [17]–[29]（重点包括 DEM 来源 [28] 与部分排序来源 [18]）及作者简介。 |
