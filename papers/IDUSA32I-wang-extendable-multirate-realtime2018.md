# Extendable multirate real-time simulation of active distribution networks based on field programmable gate arrays

**作者**：Zhiying Wang, Chengshan Wang, Peng Li, Xiaopeng Fu, Jianzhong Wu
**出处**：Applied Energy, Vol. 228, pp. 2422–2436
**年份**：2018
**DOI**：10.1016/j.apenergy.2018.07.099
**Zotero key**：IDUSA32I

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **问题**：含大量 DG/ESS 与高频变流器的有源配电网（ADN）具多时间尺度动态（数十 μs 至工频级），传统单步长与顺序处理器实时仿真器难以兼顾规模与精度 `[pdf:p1–p2 Sec. 1]`。本文提出多 FPGA 可扩展多速率实时仿真框架、解耦接口算法及通用硬件架构 `[pdf:p3 Sec. 1]`。
- **分区与建模**：按时间尺度将 ADN 分为慢速网络子系统（线路、变压器、电容器等）与快速 DG 单元子系统（能量转换/储能、变流器与控制器），映射至独立 FPGA 并行求解 `[pdf:p3 Sec. 2, Fig. 1]`。线性支路用根匹配法（$z=e^{s\Delta t}$ 与终值定理定增益 $k$）推导指数差分方程与诺顿等值以消除梯形法截断误差与振荡（附录中纯 $L$、$C$ 仍为梯形系数）`[pdf:p3–p4 Sec. 2.1, Eq. (1)–(10)]` `[pdf:p14 Appendix A]`。电力电子开关采用伴随离散电路（ADC：导通电感、关断串联 RC，匹配电导保持 $\mathbf{G}$ 恒定）；连续非线性元件置于控制模块，经一拍步长延迟的伪非线性化免去迭代 `[pdf:p4 Sec. 2.2]` `[pdf:p8 Sec. 3.3]`。
- **解耦与多速率接口**：对短线 RL 支路引入虚拟分布电容 $C'$ 与人工长度 $d$ 构造 Bergeron 模型，设传播时延 $\tau=\Delta T=N\Delta t$ 隔离慢/快子系统（要求 $X_c$ 远大于周边阻抗）`[pdf:p5 Sec. 3.1, Eq. (11)–(22)]` `[pdf:p6 Fig. 4–5]`。慢→快接口在 $\Delta T$ 内对慢侧历史电流线性插值（4 RAM + 1 ROM + 1 FIFO 流水线）；快→慢接口在同步时刻对快侧 $N$ 步历史电流求平均（浮点/定点互转 + 2 FIFO + 1 RAM + 1 ROM + 单周期定点累加器）`[pdf:p6–p8 Sec. 3.2, Fig. 6–9]`。
- **通用 5 模块 FPGA 架构**：电气求解（64 bit，断路器多状态 $\mathbf{G}_1^{-1}\dots\mathbf{G}_N^{-1}$ ROM 与 MxV）、控制求解（32 bit，经 `FP convert` 衔接）、多速率接口（64 bit，MUX 选插值/平均）、数据交换（高速光收发器）及全局控制（主从同步）`[pdf:p7–p8 Sec. 3.3]` `[pdf:p9 Fig. 10]`。
- **验证边界与未报告项**：已在 4 块 Stratix V 板上完成两套改进 IEEE 33 节点光储算例并与 PSCAD/EMTDC 对比 `[pdf:p8–p13 Sec. 4]`。>4 块 FPGA 扩展性及外接物理控制器闭环 HIL 测试仅作声称/应用说明而未实测 `[pdf:p11–p12 Sec. 4.3, 5]`；具体 Stratix V 型号、HDL/综合工具、ADC 开关参数、Bergeron 虚拟参数 $C'$、$d$、$Z$、算例 2 资源与耗时及全时段误差指标（RMSE/MAE/精确峰值）均未报告 `[pdf:p8–p13 Sec. 4]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 统一指数支路与节点方程：$i(t)=G_{\text{eq}}v(t)+A_1v(t-\Delta t)+A_2i(t-\Delta t)+A_3i(t-2\Delta t)$（RL：$G_{\text{eq}}=(1-e^{-\Delta t R/L})/R,\;A_2=e^{-\Delta t R/L},\;A_1=A_3=0$）；$\mathbf{G}\mathbf{v}(t)=\mathbf{i}(t)-\mathbf{I}_{\text{hist}}$ `[pdf:p4 Eq. (8)–(10)]` `[pdf:p14 Appendix A]`。
  - Bergeron 解耦：$Z=\sqrt{L'/C'}$，$\tau=d\sqrt{L'C'}=\Delta T=N\Delta t$；$B_1=\frac{-R/4}{(Z+R/4)^2},\;B_2=\frac{-Z}{(Z+R/4)^2},\;B_3=\frac{-R/4(Z-R/4)}{(Z+R/4)^2},\;B_4=\frac{-Z(Z-R/4)}{(Z+R/4)^2}$ `[pdf:p5 Eq. (11)–(15), (21)–(22)]`。
  - 接口与耗时：插值 $\hat{\mathbf{I}}_{\text{f,s}}(t+k\Delta t-\Delta T)=\mathbf{I}_{\text{f,s}}(t-\Delta T)+\frac{k}{N}(\mathbf{I}_{\text{f,s}}(t)-\mathbf{I}_{\text{f,s}}(t-\Delta T))$（$k=1,\dots,N$）；平均 $\hat{\mathbf{I}}_{\text{s,f}}(t-N\Delta t)=\frac{1}{N}\sum_{k=1}^{N}\mathbf{I}_{\text{s,f}}(t-(k-1)\Delta t-N\Delta t)$；$t_s=\max(t_c,\;t_e+t_{\text{comn}}+t_{\text{in}}+t_{\text{ave}})$ `[pdf:p6 Eq. (24)]` `[pdf:p7 Eq. (26)]` `[pdf:p10 Sec. 4.2]`。
- **平台与算例**：4 块 Altera Stratix V DSP 板（125 MHz，每板 4 路 2.5 Gbps 光纤；FPGA 1 发 `syn_sig`，同步间隔 2 μs；HSMC+DA 接示波器或 USB/JTAG 接 PC）`[pdf:p8–p10 Sec. 4.1–4.2, Fig. 11]`。算例 1：IEEE 33 节点 + 节点 18 光储（DC 750 V、有功 6 kW、初始 SOC 60%，MPPT+P-Q）+ 节点 33（PV 1）与节点 22（PV 2）单级光伏；共 10 源、124 RLC、96 线、21 IGBT、22 二极管、28 仪表（正文印作“28 m”）、9 变压器、9 接口、1 断路器；步长 8/4 μs `[pdf:p9–p11 Sec. 4.2, Fig. 12(a), Table 1]` `[pdf:p14 Appendix B–C]`。算例 2：节点 22 并联同构 PV 3（与 PV 2 共占 1 板），步长 8/4 μs `[pdf:p10–p11 Sec. 4.2, Fig. 12(b)]`。扰动：2.0 s PV 2 滤波器输出 A 相接地故障（0.2 s 切除）；2.4 s 光照 500→1000 W/m²；基线为 PSCAD/EMTDC（主对比 4.0 μs；8/12/16 μs 步长对比参考 2.0 μs）`[pdf:p11 Sec. 4.3]`。
- **算例 1 规模、资源与单步耗时（时间单位 μs）** `[pdf:p11 Table 1–3]`：

| 子系统 | 维数 | Logic (172,600) | DSP (1,590) | Mem (41,246,720) | Xcvr (36) | $t_e$ | $t_c$ | $t_{\text{comn}}$ | $t_{\text{in}}$ | $t_{\text{ave}}$ | $t_s$ | 步长 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Network | 122 | 90% | 31% | 34% | 3 | 4.640 | 0 | 0.928 | 0 | 0.528 | 6.096 | 8 |
| PV/battery | 26 | 68% | 9% | 19% | 1 | 1.04 | 2.256 | 0.832 | 0.288 | 0 | 2.256 | 4 |
| PV unit 1 | 16 | 54% | 6% | 18% | 1 | 0.880 | 2.032 | 0.880 | 0.288 | 0 | 2.048 | 4 |
| PV unit 2 | 16 | 54% | 6% | 18% | 1 | 0.880 | 2.032 | 0.896 | 0.288 | 0 | 2.064 | 4 |

- **波形结果**：算例 1 光照跃升时 PV/battery 光伏有功 5→10 kW、总输出 6 kW、DC 750 V、峰值电流 15.0 A；PV 2 故障时 A 相电压 150→0→150 V，光照跃升时电流 25.0→50.0 A `[pdf:p11 Sec. 4.3]` `[pdf:p12 Fig. 13]`。8/12/16 μs 对比中 PV 1 直流电压相对误差曲线位于 0–1.0% 纵轴内（作者归因于局部单精度、ADC、多速率及 Bergeron 解耦）`[pdf:p11 Sec. 4.3]` `[pdf:p13 Fig. 14]`。算例 2 中 PV 2 电流畸变、无功波动增大，体现并联逆变器控制交互 `[pdf:p11 Sec. 4.3]` `[pdf:p13 Fig. 15]`。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 内容与回查指引 |
| --- | --- | --- |
| [pdf:p1] | 题名/Abstract/Graphical Abstract/Sec. 1 | 元数据、DOI、多 FPGA 映射图形摘要与引言起点 |
| [pdf:p2] | Sec. 1 续、Nomenclature | 商用/文献综述与全局符号表；查矩阵与接口变量定义 |
| [pdf:p3] | Sec. 1 尾、Sec. 2–2.1、Fig. 1 | 三项贡献与 ADN 慢/快分区图（FPGA #1–#7） |
| [pdf:p4] | Sec. 2.1–2.2、Eq. (1)–(10)、Fig. 2 | RL 根匹配推导、诺顿等值图、ADC 与连续非线性 |
| [pdf:p5] | Sec. 3–3.1、Eq. (11)–(22)、Fig. 3 | 虚拟电容 Bergeron 方程、$B_1\text{–}B_4$ 与双子系统样本图 |
| [pdf:p6] | Fig. 4–6、Sec. 3.2(1)、Eq. (23)–(24) | Bergeron 两端口电路、解耦图与慢→快线性插值时序 |
| [pdf:p7] | Sec. 3.2(1)–(2)、Eq. (25)–(26)、Fig. 7–8、Sec. 3.3 | 慢接口硬件 Fig. 7、快→慢平均公式与 Fig. 8 |
| [pdf:p8] | Fig. 9(a)(b)、Sec. 3.3 续、Sec. 4–4.1 | 快接口平均流水线与时序图、伪非线性化、4-FPGA 简介 |
| [pdf:p9] | Fig. 10、Sec. 4.1 续、Sec. 4.2(1) | 通用 FPGA 架构图（64/32/1 bit）、125 MHz 与算例 1 |
| [pdf:p10] | Fig. 11、Sec. 4.2(1)–(2)、Fig. 12(a)(b) | 4-FPGA 光纤/HSMC 平台框图、同步/步长与 33 节点拓扑 |
| [pdf:p11] | Table 1–3、Sec. 4.2(2)、Sec. 4.3 | 规模/资源/耗时三表、扰动设定与四类误差来源 |
| [pdf:p12] | Sec. 4.3 尾、Sec. 5、Fig. 13(a)–(f) | 算例 1 六组 FPGA vs PSCAD 波形（含放大窗）与结论 |
| [pdf:p13] | Fig. 14(a)–(d)、Fig. 15(a)(b)、Ack. | 8/12/16 μs 误差曲线、算例 2 交互波形与致谢 |
| [pdf:p14] | Appendix A–C、Refs [1]–[10] | 7 类支路指数系数表与光储/光伏主电路拓扑 |
| [pdf:p15] | Refs [11]–[41] | 第 11–41 条文献（根匹配 [26]、ADC [29]、同步 [33]） |
