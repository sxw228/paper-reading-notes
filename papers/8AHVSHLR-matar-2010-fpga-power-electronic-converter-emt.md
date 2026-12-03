# FPGA Implementation of the Power Electronic Converter Model for Real-Time Simulation of Electromagnetic Transients

**作者**：Mahmoud Matar, Reza Iravani
**出处**：IEEE Transactions on Power Delivery, Vol. 25, No. 2, pp. 852–860, April 2010
**年份**：2010
**DOI**：10.1109/TPWRD.2009.2033603
**Zotero key**：8AHVSHLR

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：在面向数字控制/保护平台的硬件在环（HIL）电磁暂态实时仿真中，传统基于通用处理器或 DSP 并行架构的实时仿真器因指令顺序执行、访存开销与处理器间通信时延，仿真步长通常处于微秒级 [pdf:p1–p2 Sec. I]、[pdf:p3 Sec. III]。由于仿真时间网格与外部数字控制器异步，微秒级步长易产生步长内开关事件（ITS），而在 8–10 kHz 等较高开关频率下进一步演变为单步长多开关事件（MITS）[pdf:p1 Sec. I]、[pdf:p3–p4 Sec. III]。传统基于插值/外推的 ITS 校正算法无法回溯修正事件发生步长内已输出的错误变量，且在 MITS 场景下带来显著计算负担，制约带宽与模型精细度 [pdf:p1 Sec. I]、[pdf:p3–p4 Sec. III]。

**方法与机制**：
- **恒定导纳开关建模**：面向系统级外部暂态分析，采用二值开关的伴随离散电路（ADC）模型逐个表征开关与二极管（导通时等效为小电感，关断时等效为小电容），经后向欧拉（backward Euler）离散化为固定电导 $G_s$ 与受控历史电流源 $I_h$ 并联，使节点导纳矩阵 $Y$ 在任意开关状态下保持恒定 [pdf:p2 Sec. II, Fig. 1, Eqs. (1)–(2)]、[pdf:p3 Fig. 3, Eq. (3)]。网络导纳逆矩阵 $Y^{-1}$ 在 FPGA 实现前离线预计算，硬件侧无需在线矩阵求逆或 LU 分解 [pdf:p4 Sec. IV]。
- **两级硬件并行架构**：第一级并行基于方程依赖分析，将系统分解为相互独立的节点电压方程组与历史电流更新方程组（仅二者之间存在流依赖），为每个方程映射独立处理单元（Voltage PE 与 Current PE）[pdf:p4 Sec. IV, Fig. 6]；第二级并行在单个 PE 内部对节点电压乘积和（SOP）实施原语级并行，由并行常系数乘法器、加法器及输出寄存器构成算术单元，利用已知常系数节省 FPGA 逻辑面积 [pdf:p4–p5 Sec. IV, Eq. (5), Fig. 7]。
- **定点算术与同步互联**：采用 VHDL 实现 35 位有符号定点格式 Q14.20（14 位整数、20 位小数）以换取高执行速度与低资源消耗 [pdf:p5 Sec. IV]。PE 间通过单向点对点静态互联网络直接传递数据并由单一全局时钟同步：时钟上升沿触发所有电压 PE 读取输入并计算节点电压，下降沿触发所有电流 PE 读取更新后电压并更新历史电流 [pdf:p5 Sec. IV]。

**验证范围、前提与未报告项**：
- **已验证边界**：实验在 Altera Cyclone EP1C20F324C8 与 Stratix II EP2S180F1508C3 上，以 500 ns 步长、2 kHz SPWM、无 ITS 校正算法条件验证了两电平三相 VSC（Case I）与二极管箝位三电平三相 VSC（Case II）带对称 RL 负载的实时仿真，并与 Matlab/SimPowerSystems 变步长离线基准对比 [pdf:p5–p7 Sec. V]；Case III 在 Stratix II 上并行实例化 1–6 个独立 VSC 单元验证单步计算时间的可扩展性 [pdf:p7 Sec. V-C, Fig. 14]。
- **模型前提与局限**：模型仅针对主机系统级电磁暂态，未表征开关器件内部详细开通/关断特性 [pdf:p2 Sec. II]；ADC 模型中导通/关断开关形成 LC 支路易引发人工数值振荡，需配合阻尼元件（如缓冲电阻）抑制 [pdf:p2 Sec. II]、[pdf:p5 Sec. V]；作者指出更小步长需要更多定点位宽，受限于所用 FPGA 面积，实测采用 500 ns 步长（引言中“低至 100 ns”为方法能力声明而非本文实测）[pdf:p2 Sec. I]、[pdf:p5 Sec. V]。
- **未报告项**：全文未报告 $G_s$ 与 $G_d$ 的具体数值、二极管自然换流状态判定的硬件实现细节、接驳真实外部数字控制器的闭环 HIL 实测、Cyclone 芯片绝对逻辑单元数、以及多变流器存在电气耦合网络（非独立并行）时的矩阵扩展资源开销 [pdf:p5–p7 Sec. V]。关于仿真含电机与传输线的大型系统仍保持纳秒级步长、整机成本“数百美元”与功耗“低于 1 W”的论述属于作者讨论与引文引用，本文未提供对应实验数据 [pdf:p7–p8 Sec. V-C]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**：
- ADC 开关历史电流源（后向欧拉离散化）[pdf:p2 Eqs. (1)–(2), Fig. 1]：
  - 导通状态（ON）：$I_h(t) = -(G_s v(t) - I_h(t - \Delta t))$ [pdf:p2 Eq. (1)]
  - 关断状态（OFF）：$I_h(t) = G_s v(t)$ [pdf:p2 Eq. (2)]
  - 其中 $G_s$ 为开关固定等效电导，$v(t)$ 为开关端电压，$I_h(t)$ 为并联历史电流源，$\Delta t$ 为仿真步长 [pdf:p2 Sec. II, Fig. 1]。
- 节点网络方程：$Y v(t) = i(t) - I$，其中 $Y$ 为恒定节点导纳矩阵，$v(t)$ 为节点电压向量，$i(t)$ 为电流源向量，$I$ 为历史电流源向量 [pdf:p3 Eq. (3)]。
- 相对误差指标（欧几里得范数）：$\text{error} = \frac{\|a - b\|_2}{\|a\|_2} \times 100$，其中 $a$、$b$ 分别为离线基准与仿真器的交流侧电流向量 [pdf:p3 Eq. (4)]。
- 第 $i$ 节点电压乘积和（SOP）展开：$V_i = \sum_{j=1}^{n} Y^{-1}(i, j) I(j)$ [pdf:p4 Eq. (5)]。

**实验与仿真配置**：
- **测试拓扑与参数**：Case I 为两电平三相 VSC（6 开关配反并联二极管）[pdf:p3 Fig. 2]、[pdf:p6 Sec. V-A]；Case II 为二极管箝位三电平三相 VSC（每相 4 开关配箝位二极管，双 $V_{dc}$ 直流侧）[pdf:p5 Fig. 8]、[pdf:p6–p7 Sec. V-B]。两套拓扑均带三相 RL 负载（$10\ \Omega$、$10\ \text{mH}$），直流电源 $115\ \text{V}$（内阻 $0.0156\ \Omega$），每个电力电子器件配 $100\ \text{k}\Omega$ 缓冲电阻，调制方式为 $2\ \text{kHz}$ SPWM，零初始条件启动 [pdf:p5 Sec. V]、[pdf:p6 Sec. V-A–V-B]。
- **工具链与硬件**：采用 Quartus II v7.1 完成设计输入、功能/时序仿真、综合、布局布线与烧录；VHDL 定点格式为 35 位有符号 Q14.20；仿真步长 $\Delta t = 500\ \text{ns}$，无 ITS 校正算法；外接 LTC1668 DAC（建立时间约 $20\ \text{ns}$）[pdf:p5 Sec. IV–V]、[pdf:p7 Sec. V-C]。
- **基准对照**：精度对比基准为 Matlab/SimPowerSystems 变步长双精度浮点离线仿真（无 ITS 误差）[pdf:p3 Sec. III]、[pdf:p5–p6 Sec. V]；平台横向对比引用 RTDS GPC（双 1 GHz IBM 750GX RISC，ADC 模型）及 University of Alberta PC 集群仿真器 [pdf:p7 Sec. V-C]。

**核心定量结果汇总**：

| 评估维度 / 案例 | 目标平台 / 对比对象 | 仿真步长 $\Delta t$ | 单步计算时间 / 总延时 | 资源占用 / 误差与关键结果 | 原文位置 |
|---|---|---|---|---|---|
| ITS 步长敏感性分析（Case I VSC，无校正） | 离线对比（2 kHz 与 8 kHz 开关频率） | 250 ns – 100 $\mu$s | — | 步长越小相对误差越低；约小于开关周期 1/100 时 ITS 误差可忽略 | [pdf:p3 Sec. III, Fig. 5] |
| Case I（2L VSC）与 Case II（3L VSC） | Altera Cyclone EP1C20F324C8 | 500 ns | 计算时间 60 ns（Quartus II 时序分析） | 逻辑单元占用：2L 占 73%，3L 占 90%；相对误差均 $< 0.8\%$（主因为定点量化） | [pdf:p5–p7 Sec. V, Figs. 9–13] |
| Case I（2L VSC）与 Case II（3L VSC） | Altera Stratix II EP2S180F1508C3 | 500 ns | 计算时间 45 ns；含 LTC1668 DAC 总延时 $< 100\ \text{ns}$ | 逻辑单元占用：2L 占 3%，3L 占 4% | [pdf:p6 Sec. V]、[pdf:p7 Sec. V-C] |
| Case III（1–6 个 VSC 可扩展性） | Altera Stratix II EP2S180F1508C3（含 768 个 DSP 块） | 500 ns | 44.8 ns – 47.45 ns（1–6 单元几乎恒定） | 单单元需 280 DSP 块；1–2 单元用 560 DSP，第 3 单元用余下 208 DSP 加逻辑单元，4–6 单元纯逻辑单元线性增长 | [pdf:p7 Sec. V-C, Fig. 14] |
| 文献对比：RTDS GPC | 双 1 GHz IBM 750GX RISC（ADC 模型） | 约 $1.67\ \mu\text{s}$ | 门极脉冲至模拟输出总延时 $4$–$5\ \mu\text{s}$ | 引自文献 [25], [34] | [pdf:p7 Sec. V-C] |
| 文献对比：PC 集群仿真器 | 商用货架硬件（University of Alberta） | $10\ \mu\text{s}$ | 通信开销高达 $4\ \mu\text{s}$ | 引自文献 [11] | [pdf:p7 Sec. V-C] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 期刊页码 | 章节与核心元素定位 | 页面内容摘要与何时回查 |
|---|---|---|---|
| [pdf:p1 Sec. I] | 852 | 标题、作者、摘要、Sec. I | 论文元数据、DOI、摘要量化声称（两单元 $< 60\ \text{ns}$、六单元可扩展性）及实时仿真器 ITS/MITS 与并行处理器局限；核对立意与出处时回查。 |
| [pdf:p2 Sec. II, Fig. 1] | 853 | Sec. I（续）、Sec. II、Fig. 1、Eqs. (1)–(2) | 提出方法的三项设计哲学与步长声明；ADC 开关等效电路（Fig. 1）及后向欧拉开关 ON/OFF 历史电流源公式（Eqs. (1)–(2)）；核对 ADC 开关公式与 LC 振荡说明时回查。 |
| [pdf:p3 Sec. III, Figs. 2–5] | 854 | Sec. II（续）、Fig. 2、Fig. 3、Eq. (3)、Sec. III、Fig. 4、Fig. 5、Eq. (4) | 两电平三相 VSC 电路（Fig. 2）及 ADC 等效电路（Fig. 3）、节点方程（Eq. (3)）；ITS 时序示意（Fig. 4）、2 kHz/8 kHz 相对误差随步长变化曲线（Fig. 5）与欧氏范数误差定义（Eq. (4)）；核对误差公式与 ITS 曲线时回查。 |
| [pdf:p4 Sec. IV, Fig. 6] | 855 | Sec. III（续）、Sec. IV、Eq. (5)、Fig. 6 | 两级并行分解原理、SOP 展开式（Eq. (5)）、离线 $Y^{-1}$ 预计算说明及 FPGA 变流器模型总体架构框图（Fig. 6，含 Voltage PE、开关/非开关 Current PE 与 $Z^{-1}$ 延迟单元）；核对架构图时回查。 |
| [pdf:p5 Sec. IV–V, Figs. 7–8] | 856 | Sec. IV（续）、Fig. 7、Sec. V、Fig. 8 | 电压 PE 内部常系数乘法器与加法器结构（Fig. 7）、VHDL Q14.20 定点格式与时钟上下沿双相触发同步；三电平 NPC VSC 拓扑（Fig. 8）；Case Studies 电路参数、Quartus II v7.1 与 Cyclone 60 ns 计算时间；核对电路参数与硬件微架构时回查。 |
| [pdf:p6 Sec. V-A–V-B, Figs. 9–11] | 857 | Sec. V（续）、V-A、V-B、Figs. 9–11 | Cyclone 与 Stratix II 逻辑资源占用及 45 ns 计算时间；Case I 示波器实拍相电流波形（Fig. 9）、FPGA 与 SimPowerSystems 三相电流（Fig. 10）及线电压（Fig. 11）对比（误差 $< 0.8\%$）；核对 Case I 波形与定点量化误差分析时回查。 |
| [pdf:p7 Sec. V-C, Figs. 12–14] | 858 | Sec. V-B（续）、V-C、Figs. 12–14 | Case II 三电平三相电流（Fig. 12）与线电压（Fig. 13）对比；Case III 1–6 单元归一化逻辑资源与计算时间曲线（Fig. 14，280/768 DSP 拐点、44.8–47.45 ns）；与 RTDS GPC 及 PC 集群的量化对比及 LTC1668 DAC 延时；核对可扩展性与横向对比数据时回查。 |
| [pdf:p8 Sec. VI] | 859 | Sec. V-C（续）、Sec. VI、References [1]–[33] | 便携性/成本/功耗讨论、全文结论（重申 $\le 500\ \text{ns}$ 步长与约 60 ns 计算时间）及参考文献 [1]–[33]；核对结论口径与引文时回查。 |
| [pdf:p9 Refs/Bios] | 860 | References [34]–[36]、作者简介 | 参考文献 [34]–[36] 及作者 Mahmoud Matar 与 Reza Iravani 学术履历；核对作者背景与自引文献时回查。 |
