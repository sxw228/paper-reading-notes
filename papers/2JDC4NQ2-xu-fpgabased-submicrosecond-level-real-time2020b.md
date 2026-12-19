# FPGA-Based Submicrosecond-Level Real-Time Simulation of Solid-State Transformer With a Switching Frequency of 50 kHz

**作者**：Jin Xu, Keyou Wang, Pan Wu, Zirun Li, Yadong Liu, Guojie Li, and Weijie Zheng
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, vol. 9, no. 4, pp. 4212–4224, Aug. 2021
**年份**：2021
**DOI**：10.1109/JESTPE.2020.3037233
**Zotero key**：2JDC4NQ2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：固态变压器（SST）双有源桥（DAB）开关频率达 10–100 kHz，50 kHz 需约 200 ns 步长，CPU 实时仿真器难胜任且插值难兼容 [pdf:p1–p2]。传统 EMTP 移植 FPGA 有两瓶颈：（1）小步长下全诺顿等效使电容导纳远大于电感，稳态电容历史电流极大，节点求和易淹没电感小历史电流并推高定点（FXP）位宽；（2）五步串行延迟长，稀疏矩阵在器件级小系统 FPGA 收益有限 [pdf:p3–p4] [pdf:p6–p7]。

**方法机制**：
1. **混合伴随建模**：电感、并联小导纳电流源与广义 ADC 开关用 Norton 等效，电阻纯阻模型，**电容**与**小内阻电压源**改用 Thevenin 等效 [pdf:p4 Table II, Fig. 3]。电容历史电压 Vh 与 Vb 同量级，抑位宽膨胀并消节点求和舍入淹没 [pdf:p6–p7 Fig. 6]；开关用广义 ADC 模型与历史电流重初始化 [pdf:p5 Sec. III-C]。
2. **Compact-EMTP 与 FPGA 映射**：消去中间变量 In^k、Vb^k，合并为并行输出与状态更新，预存矩阵 K1–K5，仅按开关状态切换对角阵 L1、L2 [pdf:p5–p7 Fig. 5]。全定点流水：对角阵乘（n×n）需 n 乘法器、1 周期；非对角阵乘（m×n）按列乘累加，需 m 乘法器、n+1 周期；LabVIEW 解析 .txt 并预算矩阵后编译比特流 [pdf:p7–p8 Sec. IV, Fig. 8–9]。
3. **直流电容分割**：整套 SST 超 40 支路，整体求解仅矩阵乘需 ≥40 周期（≥200 ns）[pdf:p7 Sec. III-E]。将直流电容 C1、C2 解耦为后向欧拉单步延迟电压源，拆为整流、DAB、逆变 3 个并行子电路，步长取决于最慢子电路 [pdf:p7–p8 Fig. 7]。

**边界、未报告项与口径注记**：
- **验证范围**：单台三级式 SST（250 ns 步长）；开环 DAB 对标 PLECS（5–50 kHz）；HIL 仅 DAB 控制器外置 sbRIO-9607（整/逆控制仍在 PXIe-8135 CPU，SPWM 在 FPGA），测跌落、短路、交/直流调压 4 工况 [pdf:p2–p3] [pdf:p8–p11]。
- **局限与未报告项**：Compact-EMTP 不支持稀疏矩阵，适于小系统 [pdf:p8]；Virtex-7 485T/690T 仿 4/6 台 SST 仅按 DSP48 外推，未实测 [pdf:p11]。未报告与 PLECS 量化误差（如 RMSE）、3 子电路资源/周期分解、传统 EMTP 同平台基线、Yeq_sw 取值、sbRIO 控制周期与 HIL 总延迟，未测非线性/感性负载、磁饱和或全外置三控制器 HIL [pdf:p5] [pdf:p8–p11]。
- **口径注记**：(1) Fig. 16 正文与图面均为工况 4 的 (a) 示波器 HIL vs (b) PLECS，图注误印为 Traditional/Hybrid companion circuit modeling [pdf:p10–p11 Fig. 16]；(2) Table VII 漏感 Lt 印为 `160uF`（Eq. (1) 为漏感）[pdf:p3] [pdf:p11]；(3) Sec. III-A `Section IV-B` 实指 III-B [pdf:p4]；(4) Sec. V-A 广义 ADC 引 [18]（电机文献），Sec. I/III-C 引 [20] [pdf:p1] [pdf:p5] [pdf:p10] [pdf:p12]；(5) Eq. (17)、(22) 首项未印负号，须回查原页 [pdf:p5–p7]。

## 2. 关键公式、实验配置与核心量化表

**核心方程与定点**：
- DAB 功率：Pt = Nt·Udc1·Udc2·ddelay·(1−ddelay) / (2·Lt·fh) [pdf:p3 Eq. (1)]；电容解耦（后向欧拉）：ei(t) = ei(t−Δt) + (Δt/Ci)·∑_{j∈Si} iji(t−Δt) [pdf:p7 Eq. (19)]。
- 混合伴随（梯形法）：电感 Yeq = Δt/(2L)，Ih(t) = Yeq·Vb(t−Δt) + Ib(t−Δt)；电容 Req = Δt/(2C)，Vh(t) = −Req·Ib(t−Δt) − Vb(t−Δt) [pdf:p4 Eq. (2)–(7)]。
- Compact-EMTP：Vn^k = K1·Is'^k，Ib^k = K2·Is'^k（K1=−Yn⁻¹M'E'，K2=−Yeq·MᵀYn⁻¹M'E'+E'）；状态 Ih_L、Vh_C、Ih_sw 由 K3–K5 与 L1=α+β、L2=β 更新 [pdf:p5–p7 Eq. (15)–(18), (20)–(26)]。梯形法 κ=λ=E、μ=ν=−E；广义 ADC ON 态 α=1+√2、β=1，OFF 态 α=−1、β=−1+√2 [pdf:p5]。
- 定点：变量 `<±,24,14>`（分辨率 2⁻¹⁰）；除 K4 外系数 `<±,35,15>`（每乘 2 个 25×18 DSP48）；K4∈{0,±1} 用 `<±,2,2>` 逻辑实现 [pdf:p7 Sec. IV-A]。

**平台与参数**：
- 硬件/基准：NI PXIe-8135（CPU）+ PXIe-7975R（Kintex-7 410T @ 160 MHz：508,400 FF、254,200 LUT、795×36 Kb RAM、1,540 DSP48）；模拟 I/O 800 kS/s（16 bit），数字 4 MS/s；DAB 控制器 sbRIO-9607；PLECS 变步长（≤500 ns，Core i5 仿 1 s 约 500 s）[pdf:p2] [pdf:p10–p11]。
- SST 参数（Table VII–VIII）：整/逆 2 kHz，DAB 50 kHz（开环 ddelay=0.2）；输入 110 V rms、高压直流 400 V、输出 55 V rms；Lf1=10 mH，C1=3200 μF，Lt 印 `160uF`，Nt=2:1，C2=800 μF，Lf2=Lf3=1 mH，Cf=200 μF，Rl=6 Ω/相；PI 整流压/流 (1,10)、DAB (0.05,0.1)、逆变压 (2,20)、流 (0.2,10)。HIL：跌落 110→80 V（500 ms）、A 相短路 100 ms、交流 ±5%–15% 阶跃、直流参考突增 25% [pdf:p8–p11]。

| 类别 | 对象/工况 | 核心实测结果 | 来源 |
|---|---|---|---|
| 实时延迟 | SST 环路（160 MHz） | 允许 40 周期（250 ns）；实测 38 周期（237.5 ns）；空闲 2 周期（12.5 ns） | [pdf:p11 Table VI] |
| FPGA 资源 | SST（Kintex-7 410T） | FF 178,808（35.2%）；LUT 123,611（48.6%）；RAM 91（11.4%）；DSP48 644（41.8%） | [pdf:p11 Table IV] |
| 规模对照 | Boost(6)/2L(22)/3L(30) | FF 11.0/22.7/29.0%；LUT 20.7/36.4/43.1%；RAM 11.4%；DSP48 6.2/20.2/28.0% | [pdf:p11 Table V] |
| 虚拟损耗 | DAB 5/10/20/50 kHz | PLECS 效率均 99.5%；实时仿真器 98.6% / 98.2% / 97.5% / 95.5% | [pdf:p9 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 核心内容与回查要点 |
|---|---|---|
| [pdf:p1] | 首页/Abstract/I | 题名、作者、DOI、出版日（2020-11-16 在线，2021-08 刊）与背景 |
| [pdf:p2] | Sec. I–II/Fig. 1 | 实机照片、PXIe 型号、I/O 速率与 SST 三级结构 |
| [pdf:p3] | II-C/Fig. 2/Eq. (1) | 软硬件架构、SST 拓扑（含 LCL 与 sbRIO 移相）与 DAB 功率式 |
| [pdf:p4] | III-A–C/Tab. I–II/Fig. 3 | CPU/FPGA 对比、六元件分类、L/C 等效与 `Section IV-B` 笔误 |
| [pdf:p5] | III-C/Fig. 4/Eq. (8)–(16) | 节点六支路图、EMTP 推导、关联阵 M 方向与广义 ADC 系数 |
| [pdf:p6] | III-C–D/Fig. 5–6/Eq. (17)–(18) | Compact-EMTP 数据流、状态更新（核 Eq. (17) 符号）与舍入误差 |
| [pdf:p7] | III-E/IV-A–B/Fig. 7/Eq. (19)–(26) | 电容解耦图、Eq. (19)、定点格式、预存矩阵与 DSP48 映射 |
| [pdf:p8] | IV-B–C/V-A/Fig. 8–10 | 矩阵乘流水电路、LabVIEW 流程、整流器交流电压对比 |
| [pdf:p9] | V-A/Fig. 11–14/Tab. III | 整流电流、输出电压、各级功率、50 kHz DAB 实拍叠加与效率表 |
| [pdf:p10] | V-A–C/Fig. 15 | 4 组 HIL 定义、工况 1–3 示波器实拍（100 ms/div, 2 s/div）与 [18] 误引 |
| [pdf:p11] | V-C/VI/Fig. 16/Tab. IV–VIII | 工况 4 对比（Fig. 16 图注误印）、资源/延迟/参数表（`160uF`）与 PLECS 500 s |
| [pdf:p12] | VI/Appendix/Refs [1]–[36] | 结论收尾、附录索引及前 36 条文献（核 [18]/[20]/[33]） |
| [pdf:p13] | Refs [37]–[40]/Bio | 末 4 条文献与 7 位作者简历照片（上海交大与电科院） |
