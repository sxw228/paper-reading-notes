# An Equivalent Switching Model for FPGA-Based Real-Time Simulation of SiC MOSFET Transient Behaviors in Power Electronic Converters

**作者**：Shinan Wang, Xizheng Guo, Kai Li, Yongjie Yin, Zonghui Sun, Xiaojie You
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 9, pp. 13063–13074, September 2025
**年份**：2025
**DOI**：10.1109/TPEL.2025.3573128
**Zotero key**：69CY3T2T
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究问题与方法机制
SiC MOSFET 开关暂态约 ≤100 ns 且受寄生参数影响大，实时仿真（RTS）需 ≤10 ns 步长 [pdf:p1 Sec. I]。传统理想开关、ADC 与 Ron/Roff 模型不含暂态，物理模型难实时求解，现有时间分段、前向欧拉（FE）或 ANN 暂态模型在延迟、数值稳定、泛化或资源上存在局限 [pdf:p1–p2 Sec. I]。本文提出以半桥为单元、基于等效电导与后向欧拉（BE）离散的无迭代模型 [pdf:p2 Sec. I–II]：

1. **单管诺顿等效**：计及结电容 Cgs/Cgd/Cds、内外栅阻 Rg=Rg(in)+Rg(ext) 与串联电感 Ld，以 Ciss/Coss/Crss 重写回路微分方程，并将沟道与反并联体二极管统一为三态等效电导 Gsw（线性/体二极管区 Gon、有源区跨导折算值、截止区 Goff）[pdf:p2–p3 Eq. (1)–(3)]。经 BE 离散并消去 vgs(k) 后，单管（不含杂散电感）等效为时变电导 G*sw(k) 并联历史电流源 ihis_d(k) [pdf:p3 Fig. 1(b), Eq. (4)–(6)]。
2. **半桥降阶与并行化**：代入半桥基尔霍夫方程得到 2×2 代数式，再消去中间变量 i*h、v*h，改写为由真实输入 z(k)、ihis_d(k) 与上拍电流 id(k-1) 并行求解的矩阵式，单步共 44 次乘法、无需迭代 [pdf:p3–p5 Eq. (7)–(12)]。
3. **三态判定与非线性拟合**：方程结构恒定，每拍按上拍 (vds, vgs) 选定两管工作区（单管 3 态、半桥 9 种组合，含误导通）[pdf:p4 Fig. 3(b)]、[pdf:p7–p8 Sec. III-B]。Ciss 近似恒定，Coss/Crss 按手册曲线均匀采样并离线预计算矩阵系数存 FPGA LUT，按上拍 vds 索引 [pdf:p7 Sec. III-A1]、[pdf:p8 Fig. 9]；有源区（Vth–Vmiller）二次转移特性在 ich=iL/2 处切线线性化，高功率应用可分段逼近 [pdf:p7 Sec. III-A2, Fig. 8]。
4. **整机解耦与 FPGA 实现**：采用延迟插入法将半桥与 BE 离散的外部无源网络解耦并行求解 [pdf:p5 Sec. II-C]、[pdf:p8 Fig. 9]；基于 Vivado/Verilog 在 XC7K325TFFG900-2 实现 10 ns 步长，I/O 用 35 位、LUT 系数用 21 位有符号定点数 [pdf:p6 Sec. III]、[pdf:p9 Sec. IV]。

### 1.2 验证边界、近似局限、未报告项与原稿微差
- **验证范围**：Simulink 1 ns 离线对标 LTSpice/SPS 验证 Buck（G3R30MT12J、CAB006M12GM3，含 5–45 A 损耗）[pdf:p5–p6 Sec. II-C]；FPGA 10 ns 对标硬件实验验证双脉冲（DPT）三工况与全桥 LLC 200/250 kHz 软开关 [pdf:p8–p10 Sec. IV]。
- **近似与局限**：体二极管导通电阻/关断电导近似等于沟道，长续流会增大损耗误差 [pdf:p3 Sec. II-A]；输出 vgs 为 Cgs 电压、不含 Rg(in) 压降 [pdf:p6 Sec. II-C]；有源/线性区交界沟道电流难连续表达，大电流拐点误差更明显 [pdf:p6 Sec. II-C]；线性化未反映短沟道效应 [pdf:p7 Sec. III-A2]；受 DSP48 与布线延迟限制，10 ns 步长无法复现杂散高频尾振 [pdf:p8 Sec. IV]；不含热耦合，曲线采样于 Tj=25°C [pdf:p7 Fig. 8]。
- **未报告项**：DPT/LLC 实测器件型号及 DPT 电路参数 [pdf:p8–p9]；vds 查表点数/步距与 BRAM 占用（Table II/V 未单列）[pdf:p7–p9]；Buck 开关频率 [pdf:p5 Table I]；LLC 两半桥 DSP48（192）低于单半桥（132）两倍的复用细节 [pdf:p8–p9 Table II, V]。
- **原稿微差**：① [pdf:p9 Table III] 引文号 `[10]`–`[14]` 较 [pdf:p2 Sec. I]/[pdf:p11 References] 实际对应文献 `[14]`–`[18]` 偏移 4 位，且正文称 [15] 用 FE 而表写 BE；② 时钟在 [pdf:p6 Sec. III] 写 200 MHz，[pdf:p8 Fig. 9] 同时标 `FPGA Frequency 200MHz` 与 `CLK: 100MHz`；③ [pdf:p7 Sec. III-B] 误将三态电导引为 Eq. (15)（实为 [pdf:p3 Eq. (3)]）；④ [pdf:p5 Sec. II-C] 写 Fig. 2(b)（[pdf:p4 Fig. 2] 未分子图），图 1/2 绘 Ls 但 Eq. (7)–(11) 与附录仅含 Ld；⑤ [pdf:p10 Table VI] 250 kHz 时 iLr 误差 5.14%（正文 `<5.2%`），[pdf:p10 Sec. V] 笼统写 `<5%`。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式与算例参数
- **Eq. (1)–(2)** [pdf:p2–p3]、[pdf:p10 Appendix]：`Rg*Ciss*dvgs/dt - Rg*Crss*dvds/dt = Vdr - vgs`；`Coss*dvds/dt - Crss*dvgs/dt = id - ich`（`Crss=Cgd, Ciss=Cgd+Cgs, Coss=Cgd+Cds`）。
- **Eq. (3)、(5)–(6)** [pdf:p3]：`Gsw` 分段取 `Gon`、`gfs*(vgs-Vth)/vds`、`Goff`（正文例 `1e-5 S`，Table I 用 `Roff=1e4 Ω`）；BE 离散消去 vgs(k) 得 `id(k)=G*sw(k)*vds(k)+ihis_d(k)`，`G*sw=Gsw+Coss/h-Rg*Crss^2/(h^2+h*Rg*Ciss)`。
- **Eq. (10)–(12)** [pdf:p4–p5]、[pdf:p10 Appendix]：`vds(k)=N*(k)*z(k)+N*i_his(k)*ihis_d(k)+N*i_d*id(k-1)`，单步 44 次乘法。
- **Eq. (14)–(15)** [pdf:p7]：`ich=kfs*(vgs-Vth)^2 ≈ gfs*(vgs-V'th)`，切点 `ich=iL/2`，`gfs=sqrt(2*kfs*iL)`。
- **Buck（1 ns，G3R30MT12J / CAB006M12GM3）**[pdf:p5 Table I]：Vin=600/1200 V、R=4.5 Ω、L=0.28 mH、C=300 μF、Ron=30/5.3 mΩ、Roff=1e4 Ω、Rg(in)=5/2.5 Ω、Rg(ext)=1.2/1.12 Ω、vdr=-5~+15 V、Vth=2.7/2.5 V、gfs=21/162 A/V、Ld=20/10 nH。
- **FPGA 与 LLC**[pdf:p6 Sec. III]、[pdf:p8 Fig. 10]、[pdf:p9 Table IV, Fig. 13]：XC7K325TFFG900-2（203,800 LUT、407,600 FF、445 BRAM、840 DSP48、500 IO）+ 14-bit DAC；LLC 参数 us=375 V、Lr=3 μH、Lm=450 μH、Cr=8 nF、Co=650 μF、Ro=9 Ω、n=1.25、CW=1525.5 pF、Ferrite UU93/76/30、fsw=200/250 kHz、Tdead=250 ns。

### 2.2 核心定量结果表
| 评测项 | 对象 / 基准 | 量化结果 | 来源 |
|---|---|---|---|
| Buck 开关时长 | G3R30MT12J / CAB006M12GM3 | 关断 71 / 63 ns；开通 89 / 100 ns | [pdf:p6 Fig. 6] |
| Buck 开关损耗误差 | G3R30MT12J（5–45 A，vs LTSpice） | 开通平均 11.1%；关断平均 9.8% | [pdf:p6 Sec. II-C, Fig. 7] |
| 单半桥 FPGA 资源 | XC7K325T（10 ns） | LUT 11,206 (5.50%)；FF 1,142 (0.28%)；DSP48 132 (15.71%)；IO 36 (7.2%) | [pdf:p8 Table II] |
| LLC 资源对比 | 所提 vs 时间分段（同位宽步长） | LUT 24,527 (12.03%) vs 27,965 (13.72%)；FF 1,860 (0.46%) vs 2,082 (0.51%)；DSP48 192 (22.86%) vs 359 (42.74%)；IO 36 (7.2%) | [pdf:p9 Table V] |
| LLC 暂态 RMS 误差 | 150 ns 窗，200 / 250 kHz vs 实验 | 200 kHz：iLr 4.43%，vds_H 2.38%；250 kHz：iLr 5.14%，vds_H 2.48% | [pdf:p10 Table VI] |
| LLC 放大转换时长 | 实验 vs RTS（Zone I–IV） | I: 83 vs 99；II: 80 vs 96；III: 110 vs 126；IV: 116 vs 132 ns | [pdf:p9 Fig. 13] |
| 文献对比 | Table III 5 篇 vs 本文 LLC | 步长 5 ns–(1 μs+5 ns)、DSP48 176–704 vs 本文 BE、10 ns、192 DSP48、非迭代 | [pdf:p9 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 印刷页 | 主要内容与图表/公式定位 | 回查场景 |
|---|---|---|---|
| [pdf:p1] | 13063 | 标题、作者、摘要、Sec. I（SiC 100 ns 暂态、≤10 ns 需求与传统模型局限） | 核元数据、资助号（NSFC 52477173）与背景 |
| [pdf:p2] | 13064 | Sec. I 综述 [14]–[18] 与贡献；Sec. II-A 方程 Eq. (1)–(2) | 核 Table III 对应文献 [14]–[18] 与原方程 |
| [pdf:p3] | 13065 | Fig. 1（单管拓扑与诺顿等效）、Eq. (3) 电导、Eq. (4)–(6) BE 离散 | 复核单管等效图、体二极管近似与 G*sw |
| [pdf:p4] | 13066 | Fig. 2（半桥等效）、Eq. (7)–(11) 半桥矩阵、Fig. 3（时间分段 vs 三态） | 核半桥 Ld 纳入方式与三态切换逻辑 |
| [pdf:p5] | 13067 | Fig. 4（Buck）、Eq. (12) 并行式（44 乘法）、Eq. (13)、Table I、Fig. 5 | 查 Buck 参数表及 SPS/LTSpice 稳态对比 |
| [pdf:p6] | 13068 | Fig. 6（Buck 开关放大与串扰）、Fig. 7（损耗曲线）、Sec. III FPGA 规格 | 核串扰偏差（Rg(in)）、损耗误差与芯片参数 |
| [pdf:p7] | 13069 | Sec. III-A 结电容 LUT 与 Eq. (14)–(15) 线性化、Fig. 8（拟合图）、Sec. III-B | 复核结电容采样与切点 iL/2 推导 |
| [pdf:p8] | 13070 | Fig. 9（FPGA 架构）、Table II（单半桥资源）、Fig. 10（实物）、Fig. 11（DPT） | 查架构与 200/100 MHz、单半桥资源、DPT 尾振 |
| [pdf:p9] | 13071 | Table III（对比）、Fig. 12（LLC）、Table IV/V（参数与资源）、Fig. 13 | 查 LLC 参数、资源对比、35/21 bit 与波形 |
| [pdf:p10] | 13072 | Table VI（150 ns RMS 误差）、Sec. V 结论、Appendix（完整推导与矩阵） | 核误差表与 Eq. (12) 完整矩阵表达式 |
| [pdf:p11] | 13073 | 参考文献 [1]–[22] 与前四位作者简历 | 追溯 [14]–[18] 题录与作者信息 |
| [pdf:p12] | 13074 | 后两位作者简历（Zonghui Sun, Xiaojie You） | 作者履历归档，无技术正文 |
