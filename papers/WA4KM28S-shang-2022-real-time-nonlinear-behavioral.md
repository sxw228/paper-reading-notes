# Real-Time Nonlinear Behavioral Electrothermal Device-Level Emulation of IGBT on Heterogeneous Adaptive Compute Acceleration Platform

**作者**：Bingrong Shang, Tianshi Cheng, Tian Liang, Ning Lin, and Venkata Dinavahi
**出处**：IEEE Open Journal of the Industrial Electronics Society, Vol. 3, pp. 663–673
**年份**：2022
**DOI**：10.1109/ojies.2022.3220248
**Zotero key**：WA4KM28S
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：实时仿真多用简化开关模型，缺器件级电热瞬态；高阶非线性行为电热模型（NBM）需纳秒步长迭代求逆高阶矩阵，开销大且易发散 [pdf:p1–p2]。在 Versal ACAP（XCVC1902）直接部署 NBM 时，PS 多开关扩展性差，PL 受数据依赖延迟高，AIE 标量核浮点效率低 [pdf:p5]。

**方法机制**：(1) 对带反并联二极管的 IGBT 非线性电路做后向欧拉离散与三段沟道偏导线性化，组装 5×5 导纳方程，热侧用 4 阶 R-C 网络由 Ploss 求结温 Tj [pdf:p2–p4]；(2) 在 VCK190 评测 PS（Cortex-A72，OpenCL/XRT）、PL（DDR 3200 MB/s）与 AIE 五核标量图 [pdf:p4–p5]；(3) 用 MATLAB NBM 数据训练单隐层（32 节点、ReLU）ANN，由起止状态拟合瞬态以替代迭代求逆 [pdf:p6]，按 8 路补齐矩阵并用 AIE API/纯 `fpmac` 指令实现列向 SIMD 乘加，以 `mac1`–`relu`–`mac2` 三核流水运行 [pdf:p7–p8]；(4) 在 XCVC1902 以 5 μs 步长验证两电平 VSC 接 4 路直流单元的交直流故障与结温 [pdf:p7–p10]。

**精确边界条件**：
- **已验证范围**：BSM300GA160D 开关瞬态与 200 A/333 A 结温（对照 100 ns SaberRD，结论称误差 <1%）[pdf:p7–p10]；原生 NBM 三域及跨平台乘加对比 [pdf:p5]、[pdf:p9]；1 MVA 系统 AC 故障（两套散热）与 DC 半桥故障（对照 Simulink）[pdf:p8–p10]。
- **显式前置条件**：ANN 针对指定 IGBT 离线训练，5 维输入归一化至 (−1,1) [pdf:p6]；AIE 矢量加速按 8 的倍数补齐维度 [pdf:p6–p7]；333 A 与故障安全结温依赖冷却 2 [pdf:p9–p10]。
- **未涵盖或未报告**：未报告训练集样本量/工况分布/学习率/批大小、输出 80 维物理定义 [pdf:p6–p7]、[pdf:p9]、PS 测速步长与收敛容差 [pdf:p5]、系统开关频率/滤波及 PI 参数、AIE 映射 IGBT 颗数与 AIE-PL 通信开销 [pdf:p7]、[pdf:p9–p10]、Core i7 型号与 ZCU106 时钟/资源 [pdf:p9]、热-电双向反馈、Te 数值与 Ploss 离散式 [pdf:p4]、[pdf:p10]；无实物或 HIL 实测 [pdf:p1]、[pdf:p8–p10]。

## 2. 关键公式、实验配置与核心量化表

**核心公式（据页图核正 Δ 符号）**：
- 电容与沟道 [pdf:p2–p3 Eqs. (1)–(18)]：后向欧拉 G_Ceq=C/Δt，I_ceq=−G_Ceq·v(t−Δt)；Ccg=Ccgo(1+v_Ccg/v_Cgo)^(−m)（v_Ccg>0，m=0.5）。Δv_Cge=v_Cge−V_th，i_mos 分关断(0)、导通(a2·v_d^(z+1)−b2·v_d^(z+2))、瞬态(Δv_Cge²/(a1+b1·Δv_Cge))并求偏导伴随模型；拖尾 I_tail=(V_tail/R_tail−i_mos)·i_rat；汇总 5×5 方程 G_IGBT·v_IGBT=I_IGBTeq；二极管 Id=Is[exp(Vj/Vb)−1]。
- 热网络与 ANN [pdf:p4 Eqs. (19)–(21)]、[pdf:p6 Eqs. (22)–(23)]：Zth=ΣRth(i)(1−exp(−t/τi))，Cth(i)=τi/Rth(i)，Tj(t)=Σ_{i=1}^4[Ploss(t)+I_ci(t−Δt)]/(G_ci+Rth(i)^(−1))+Te（原文印 G_ci=Δt/2Cth(i)）；ANN：Y=f(X·W+b)，MAE=(1/n)Σ|y_pre_i−y_i|。

**实验配置与参数**：
- 平台与基线：VCK190（XCVC1902，7 nm，A72 ≤1700 MHz，400×1 GHz AIE，DDR 3200 MB/s）；对照 ZCU106、Core i7；基线 SaberRD（100 ns）与 Simulink [pdf:p4–p5]、[pdf:p8–p9]。
- 器件/热/系统（Appendix A–B）[pdf:p6–p10]：BSM300GA160D（1600 V/300 A，Vt=6.3 V，Cgeo=40 nF，Ccgo=110 nF，rtail=1 μΩ，Ctail=10 F，irat=0.05）；冷却 1 R={2.1,9.2,42.6,6.3} K/kW、τ={0.0008,0.013,0.05,0.063} s；冷却 2 R={1.33,7.05,5.23,2.8} K/kW、τ={0.00147,0.034,0.168,1.11} s。ANN：5 输入(Vstart/Vend/Istart/Iend/Vg，补 8×1)、1 隐层 32 节点 ReLU、80 维输出、Adam 1000 epochs。系统：490 V/60 Hz，1 MVA(25 kV/490 V)，Cdc=0.0333 F，VSC 接半桥(400+j50 kVA)、Buck(250 kW, D=0.55)、Boost(500 V, D=0.8)、全桥(200+j50 kVA)，步长 5 μs。

**核心量化表（源 PDF 图片表 Table 1–4 及正文，默认 VCK190）**：

| 对象 | 尺寸 / 对比 | 延迟 / 耗时 | 资源占用 / 关键结果 |
|---|---|---|---|
| NBM PS [pdf:p5] | A72 | 0.05 s 耗 0.042 s | 实时比 1.19；资源未报 |
| Table 1 AIE [pdf:p5] | Scalar | 10.946 μs | Tiles 5(1.25%)，Kernels 5 |
| Table 1 PL [pdf:p5] | PL | 3.37 μs | BRAM 28(1.45%), URAM 0, DSP 252(12.80%), LUT 52230(5.80%), FF 21306(1.18%) |
| Table 2 ANN [pdf:p9] | Hid `[32×8]×[8×1]+[32×1]` / Out `[80×32]×[32×1]+[80×1]` / ReLU `[32×1]` | 136 / 1706 / 68 ns | Tile 0.5% / 0.5% / 0.25% |
| Table 3 乘加 [pdf:p9] | 同 Hidden 层尺寸 | AIE 136 / CPU 360 / FPGA 3860 ns | 较 Core i7 快 2.6×、较 ZCU106 快 >28×；未列资源 |
| Table 4 VSC [pdf:p9] | Control / Solver / Conv | 4280 / 8900 / 1510 ns | BRAM/DSP/FF/LUT/URAM(%)：0.21/0.51/0.20/0.40/0；0.10/0.20/0.28/0.62/0；0.41/0.46/0.24/0.51/0 |
| 仿真结果 [pdf:p8–p10] | 100 ns / 5 μs | — | 误差 <1%；AC 故障(0.4 s)电网 600–900→~50 kW、Buck→0、Boost −124→−110 kW、冷却 1 约 220 °C / 冷却 2 <70 °C；DC 故障(0.5–2.5 s)电网→~95 kW、半桥 440→390–420 kW、Vdc 950–1040→940–1050 V |

**原稿口径与印刷注记**：(1) Table 1 [pdf:p5] 与 Table 2–4 [pdf:p9] 为无文字层图片表，全篇公式缺 Δ；Sec. V-B 步长 5 μs 与 Table 4 Solver 8900 ns 并列，未说明流水/多速率口径 [pdf:p9]；(2) Fig. 10(a) 电网 600–900 kW，Fig. 12(a) 纵轴 40–100 kW（同组半桥 340–440 kW）[pdf:p8–p10]；另见 Eq. (21) G_ci=Δt/2Cth(i) [pdf:p4]、误印 “Section I” 与 “gate recurrent unit (GPU)” [pdf:p2]、V_th/Vt 与 Cge/Cgeo 并存 [pdf:p3]、[pdf:p10]，以及 `gird` 拼误与误引 “Fig. 10(b)” [pdf:p9–p10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I | 期刊、作者、DOI、缩略语与引言；核对元数据 |
| [pdf:p2] | Sec. I–II-A、Fig. 1、Eq. (1) | 综述；Fig. 1(a) IGBT 电路与 (b) 4 阶热网络 |
| [pdf:p3] | Sec. II-A–C、Eqs. (2)–(18) | 电容、三段沟道、伴随模型、5×5 矩阵；查含 Δ 公式 |
| [pdf:p4] | Sec. II-C–III-A、Fig. 2、Eqs. (19)–(21) | 热网络公式与 Fig. 2 ACAP/AIE 硬件架构 |
| [pdf:p5] | Sec. III-A–IV、Fig. 3–4、Table 1 | Fig. 3 五核图、Fig. 4 VCK190、Table 1 图片表；必看 |
| [pdf:p6] | Sec. IV-A–B、Fig. 5–6、Eqs. (22)–(23) | Fig. 5 ANN 框图与 Fig. 6 MAE 收敛曲线 |
| [pdf:p7] | Sec. IV-C、Fig. 7–9 | Fig. 7 `fpmac` 三核图、Fig. 8 器件、Fig. 9 系统；必看 |
| [pdf:p8] | Sec. IV-C–V-A、Fig. 10(a)–(f) | AIE 内建指令与 Fig. 10 AC 故障 6 组波形 |
| [pdf:p9] | Sec. V-A–B、Table 2–4、Fig. 11–12 | Table 2–4 图片表、Fig. 11 结温、Fig. 12 DC 故障；必看 |
| [pdf:p10] | Sec. V-B–VI、Appendix A–B、Refs. | DC 故障、结论(<1%)与附录器件/散热/系统参数 |
| [pdf:p11] | Refs. [20]–[26]、作者简介 | 剩余文献（含 Xilinx 手册）与作者履历 |
