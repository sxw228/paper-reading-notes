# Hardware Emulation Building Blocks for Real-Time Simulation of Large-Scale Power Grids

**作者**：Yuan Chen, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Informatics, Vol. 10, No. 1, pp. 373–381
**年份**：2014
**DOI**：10.1109/TII.2013.2243742
**Zotero key**：2TKT64RA

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文针对大规模电力系统电磁暂态（EMT）与机电动态多尺度、多域实时仿真中传统顺序 x86/DSP 算力与带宽受限问题，提出基于 FPGA 的模块化硬件仿真构建模块（HEBB），以 VHDL 和 IEEE 32 位浮点精度实现硬连线并行与深度流水线实时仿真 [pdf:p1 Abstract, Sec. I] [pdf:p2 Sec. III]。

架构包含 6 类组件 HEBB 与系统级集成模块（PS HEBB）[pdf:p2–p6 Sec. III]：
- **LPE HEBB（线性集总无源元件）**：梯形积分将 R/L/C（含负载、变压器等效阻抗）离散为等效电导 $G$ 并联历史电流源，由并行 RAM 与流水线浮点乘加器（FPMA）更新历史电流 [pdf:p2–p3 Sec. III-A, Fig. 2]。
- **MAC HEBB（电机）**：8 阶通用电机（UM）模型表示带励磁器/PSS 的同步机；机械侧等效为集总 RLC 网络，电气侧在 $dq0$ 系求解，经补偿法与 EMT 网络迭代至转速 $\omega$ 满足容差；含 Speed & Angle、FrmTran（$abc\leftrightarrow dq0$）、Comp$i_{dq0}$（并行 Gauss-Jordan 消元 GJE）、Flux & Torque、Update 与 CompVc 六单元 [pdf:p3–p4 Sec. III-B, Fig. 3–4]。
- **T-L/C HEBB（输电线）**：相域频率相关通用线路模型（ULM），以有限阶有理函数拟合 $\boldsymbol{Y}_c$ 与 $\boldsymbol{H}$，利用行波时延将首末端 $k/m$ 解耦并行并流水线执行多相卷积 [pdf:p3–p4 Sec. III-C, Fig. 5]。
- **NE HEBB（非线性元件）**：面向非线性电感与避雷器，支持分段（PNR）或连续（CNR）Newton-Raphson 迭代与补偿法联立，含 NLFunc（查表插值）、CompJF、并行 GJE 与 CompVc [pdf:p4–p5 Sec. III-D, Fig. 6]。
- **CB HEBB（断路器）**：理想时间控制开关；100 MHz 时钟 1000 分频为 $10\ \mu\text{s}$ 时基，与 RAM 中 `cbtime` 比较翻转 `CBste`（0 开/1 合），并输出步长超时标志 `dTover` [pdf:p4–p5 Sec. III-E, Fig. 7]。
- **NWS HEBB（线性网络求解器）与 PS HEBB**：预计算各开关组合下 $\boldsymbol{Y}^{-1}$，每步用稀疏浮点乘累加（FPMAC）求节点电压 $\boldsymbol{v}_n$（文中称资源充足时亦可采用稀疏 LU） [pdf:p5 Sec. III-F, Fig. 8]。PS HEBB 经 $S_0$–$S_6$ 状态机分三阶段调度：线性网络求解（$S_0, S_1$）、电机与非线性补偿求解（$S_2, S_3$）、历史项更新与 `dTover` 检查（$S_4$–$S_6$） [pdf:p5–p6 Sec. III-G, Fig. 9–10]。多 FPGA 扩展利用输电线行波时延分区，相邻 PS HEBB 每步经双口 RAM（DPRAM）交换边界节点电压 [pdf:p6–p7 Sec. IV, Fig. 11]。

精确边界与未报告项：单颗 Altera Stratix III EP3SL340 受逻辑与 DSP 限制须多 FPGA 扩展 [pdf:p6 Sec. III-G, Table I]（Sec. II 中 Stratix V 仅作架构示例 [pdf:p2 Sec. II, Fig. 1]）。算例为改进 IEEE 39 节点扩展的 1260 三相母线系统，变压器按等效 RLC 建模，$\Delta t = 45\ \mu\text{s}$ [pdf:p6–p7 Sec. IV, Table II]。作者称示波器与离线 EMTP 微小差异主因是 14 位定点 DAC 分辨率，并声称 FPGA RAM 导出的 32 位浮点结果与离线仿真几乎一致，但未报告定量误差指标；正文亦未报告精确主频（仅 CB 提及 100 MHz 输入时钟）、单步总周期数、预存 $\boldsymbol{Y}^{-1}$ 覆盖的开关组合数及 DPRAM 通信延迟实测值 [pdf:p5–p7 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- LPE 离散方程：$i(t) = Gv(t) + i_{pe}(t-\Delta t)$ [pdf:p2 Eq. (1)]。
- UM 电气/机械方程：$\boldsymbol{v}_{dq0}(t) = -\boldsymbol{R}\boldsymbol{i}_{dq0}(t) - \frac{2}{\Delta t}\boldsymbol{\lambda}_{dq0}(t) + \boldsymbol{u}(t) + \boldsymbol{v}_{\mathrm{hist}}$，$T_m = J\frac{d\omega}{dt} + D\omega + T_e$ [pdf:p3 Eq. (2)–(3)]。
- ULM 频域拟合与时域卷积：$\boldsymbol{Y}_{c,(i,j)}(s) = \sum_{m=1}^{N_p} \frac{\boldsymbol{r}_{Y_c,(i,j)}(m)}{s - \boldsymbol{p}_{Y_c}(m)} + \boldsymbol{d}_{(i,j)}$，$\boldsymbol{H}_{(i,j)}(s) = \sum_{k=1}^{N_g}(\sum_{n=1}^{N_{p,k}}\frac{\boldsymbol{r}_{H,(i,j),k}(n)}{s-\boldsymbol{p}_{H,k}(n)})e^{-s\tau_k}$；$\boldsymbol{i}_{tlc\_k} = \boldsymbol{Y}_c*\boldsymbol{v}_k(t)-2\boldsymbol{H}*\boldsymbol{i}_m(t-\tau)$，$\boldsymbol{i}_{tlc\_m} = \boldsymbol{Y}_c*\boldsymbol{v}_m(t)-2\boldsymbol{H}*\boldsymbol{i}_k(t-\tau)$ [pdf:p3 Eq. (4)–(6)]。
- 非线性补偿与 NR：$\boldsymbol{v} = \boldsymbol{v}_n - \boldsymbol{R}_{thev}\boldsymbol{i}$，$\boldsymbol{v} = \boldsymbol{f}(\boldsymbol{i})$，$\boldsymbol{J}(\boldsymbol{i}^{k+1}-\boldsymbol{i}^k) = \boldsymbol{v}_n - \boldsymbol{R}_{thev}\boldsymbol{i}^k - \boldsymbol{f}(\boldsymbol{i}^k)$ [pdf:p4 Eq. (7a)–(8)]；线性网络：$\boldsymbol{Y}\boldsymbol{v}_n = \boldsymbol{i}$ [pdf:p5 Eq. (9)]。

**实验配置**：10 颗 Altera Stratix III EP3SL340 组成 $2\times 5$ 阵列（板卡 7.5 in. × 22 in.），相邻子网由 2 条输电线互联；线路 $\boldsymbol{Y}_c,\boldsymbol{H}$ 用 9 阶有理拟合，电机用 8 阶 UM，$\Delta t = 45\ \mu\text{s}$（满足 10 kHz 带宽 $50\ \mu\text{s}$ 奈奎斯特要求）；经 125 MHz 4 通道 14 位 DAC 接示波器对比离线 EMTP。工况为 Bus 2 三相故障（$t_1 = 0.5\ \text{s}$ 发生、$t_2 = 0.6\ \text{s}$ 切除），实测 Bus 3 电压（200 ms 及放大）、Bus 2 故障电流（b/c 相最大 4.3 kA）及 $G_1, G_2, G_{10}$ 功角 $\delta$（500 ms） [pdf:p6–p8 Sec. IV, Fig. 11–13]。

**单 FPGA 资源占用（EP3SL340，Table I）[pdf:p6 Table I]**：

| HEBB 配置 | 组合 ALUTs（总 270,400） | DSP 18-bit（总 576） | 存储 Kbits（总 16,272） |
| :--- | :--- | :--- | :--- |
| 1×LPE | 33,481 (12.38%) | 64 (11.11%) | 842.16 (5.18%) |
| 2×T-L/C | 89,737 (33.19%) | 192 (33.33%) | 1,407.74 (8.65%) |
| 2×MAC | 49,951 (18.47%) | 176 (30.56%) | 1,745.18 (10.73%) |
| 2×NE | 23,384 (8.65%) | 32 (5.56%) | 406.80 (2.50%) |
| 1×CB | 50 (0.02%) | 0 (0%) | 408 (2.50%) |
| 1×NWS | 35,212 (13.02%) | 64 (11.11%) | 808.28 (4.97%) |
| **合计** | **231,814 (85.73%)** | **528 (91.67%)** | **5617.54 (34.53%)** |

**系统规模（单子网 Table II 与 10-FPGA 总计）[pdf:p6–p7 Sec. IV, Table II]**：

| 三相元件/节点 | 单 FPGA 子网 | 10-FPGA 总计（$\Delta t=45\ \mu\text{s}$） |
| :--- | :--- | :--- |
| 线性集总无源元件 | 99 | 990 |
| 同步发电机（8 阶 UM） | 30 | 300 |
| 输电线（9 阶 ULM） | 117 | 1,170 |
| 非线性元件（避雷器） | 9 | 90 |
| 三相母线 / 单相节点 | 126 / 378 | 1,260 / 3,780 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 关键内容与何时值得回查 |
| :--- | :--- | :--- |
| [pdf:p1 Abstract, Sec. I] | 题名、摘要、Sec. I | 论文元数据、1260 三相母线规模、32 位浮点与 VHDL 声明；核对背景与作者信息时回查。 |
| [pdf:p2 Sec. II–III-A, Fig. 1, Eq. (1)] | Fig. 1, Sec. II, Sec. III-A, Eq. (1) | Stratix V 硬件架构示例、HEBB 定义与 LPE 方程 Eq. (1)；核对 FPGA 基础概念时回查。 |
| [pdf:p3 Sec. III-B–C, Fig. 2–3, Eq. (2)–(6)] | Fig. 2–3, Sec. III-B/C, Eq. (2)–(6) | LPE 流水线框图、UM 机电迭代框图及 Eq. (2)–(3)、ULM 拟合与卷积 Eq. (4)–(6)；核对数学模型时回查。 |
| [pdf:p4 Sec. III-C–E, Fig. 4–5, Eq. (7a)–(8)] | Fig. 4–5, Sec. III-D/E, Eq. (7a)–(8) | MAC HEBB 与 T-L/C HEBB 硬件数据通路及周期标注、非线性补偿与 NR Eq. (7)–(8)；核对硬件流水线时回查。 |
| [pdf:p5 Sec. III-D–G, Fig. 6–8, Eq. (9)] | Fig. 6–8, Sec. III-E/F/G, Eq. (9) | NE/CB/NWS HEBB 框图、`dTover` 检测与预存 $\boldsymbol{Y}^{-1}$ 稀疏求解 Eq. (9)；核对线性求解与控制机制时回查。 |
| [pdf:p6 Sec. III-G–IV, Fig. 9–10, Table I] | Fig. 9–10, Table I, Sec. III-G, Sec. IV | PS HEBB 互联、$S_0$–$S_6$ 状态机、EP3SL340 资源表 Table I 与 45 $\mu$s 整网配置；核对资源瓶颈与调度时回查。 |
| [pdf:p7 Sec. IV, Fig. 11–12, Table II] | Fig. 11–12, Table II, Sec. IV | 10-FPGA 板卡与 DPRAM 拓扑、改进 39 节点大电网分区图、单子网规模 Table II；核对多卡硬件与拓扑时回查。 |
| [pdf:p8 Sec. IV, Fig. 13] | Fig. 13(a)–(h) | Bus 3 电压、Bus 2 故障电流（最大 4.3 kA）及 $G_1/G_2/G_{10}$ 功角示波器与离线 EMTP 对比；核对波形一致性时回查。 |
| [pdf:p9 Sec. V, References] | Sec. V 结论、参考文献 [1]–[25]、作者简介 | 结论总结与作者团队前期 FPGA 求解器文献 [12][15][16][20]；溯源前序工作时回查。 |
