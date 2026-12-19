# Design and Implementation of Real-Time Mpsoc-FPGA-Based Electromagnetic Transient Emulator of CIGRÉ DC Grid for HIL Application

**作者**：Zhuoxuan Shen, Tong Duan, and Venkata Dinavahi
**出处**：IEEE Power and Energy Technology Systems Journal, Vol. 5, No. 3, pp. 104–116
**年份**：2018
**DOI**：10.1109/JPETS.2018.2866589
**Zotero key**：9PFHAKN7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **对象与问题**：针对完整 CIGRÉ B4 直流电网（3 个直流子系统、11 台 AC-DC MMC、2 台 DC-DC，含双端、非网状与网状多端拓扑）[pdf:p1–p2]、[pdf:p5 Fig. 3]，在有限资源与步长下兼顾局部器件级热电与全网系统级动态，支撑实时 EMT 与 HIL[pdf:p1–p2]、[pdf:p4]。
- **硬件与通信**：Xilinx VCU118（XCVU9P FPGA）与 ZCU102（XCZU9EG MPSoC：四核 A53 APU、双核 R5 RPU、Mali-400 GPU 及 PL）双板平台[pdf:p3 Fig. 1, Table 1]。两板经 QSFP–4×SFP 与 Aurora 64B/66B 建 4 通道 64-bit AXI-4 链路（256-bit `AXI4_TDATA[0:255]`，GTY/GTH，500 Mb/s–>254 Gb/s）[pdf:p3–p4 Fig. 2]、[pdf:p10]。设计混用 Vivado HLS（流水线/展开）与 HDL（计数器等时序模块）[pdf:p4]、[pdf:p8]。
- **混合建模**：① 换流器：`Cb-A1` 用器件级电热模型（Infineon `FZ400R33KL2C_B5` 25/125 °C 拟合、线性插值、6 阶共散热器热网与线性化开关波形）[pdf:p5–p7]、[pdf:p11]；邻近 `Cb-B1`、`Cb-C2`、`Cm-A1` 用梯形法等效电路逐臂聚合[pdf:p7]；余 7 台远端 MMC 与 2 台 DC-DC（`Cd-B1`、`Cd-E1`）用平均值模型（AVM）以单步延迟解耦交直流[pdf:p5 Fig. 3]、[pdf:p7]。② 线路：研究区用 ULM，短线与远端交流用 BLM，不用无延迟 PI 模型[pdf:p7]。
- **解耦与分工**：借 ULM/BLM 传播时延与 AVM 延迟拆为 20 子系统（2×2–13×13 共 20 子矩阵，配 13×13、6×6、2×2、3×3 四类求解器）[pdf:p7–p9 Fig. 7]。FPGA 按功能流水线划分：VCU118 算直流网主体、全部换流器电路、三类求解器与 Aurora；ZCU102 四核 APU 算 11 台 MMC 系统级控制，PL 算 4 台细化 MMC 电容排序与脉冲生成，及 `Ba-A0`、`Ba-B0` 电源、BLM 与 3×3 求解器[pdf:p8–p9 Fig. 7–8]。电路与热网用 32 位浮点，器件波形用定点在 100 MHz 实现 10 ns 刷新[pdf:p6–p7]、[pdf:p10]。
- **边界、未报告项与微差**：
  - **工况与前提**：65 电平（384 SM，10 并 7 串）验稳态、`Cb-C2` 潮流变化（3.5–4.5 s）及 `Bb-A1` 故障（1.0 s）；经 FMC-DAC 接示波器，系统级比 PSCAD/EMTDC（无电热），器件级因 SaberRD 全网不收敛改由外部波形驱动单 SM 验证[pdf:p7]、[pdf:p10–p12]。要求线路时延大于 20 µs 步长及通信时延[pdf:p8]；AVM 延迟在故障期具数值影响且无法验阀级控制[pdf:p7]；高温高流参数系外推，超 150 °C 后结温仅粗略估计[pdf:p12]；未接外部物理控保设备实测闭环 HIL[pdf:p8–p9]。
  - **未报告项**：单步总墙钟时间、BRAM 占用与整板利用率、系统级定量误差、DAC 型号/位宽及 APU 频率/调度[pdf:p9–p12]。
  - **原文微差**：① 首页印 `24 August 2017` 出版，收稿/录用/卷期均为 `September 2018`[pdf:p1]；② Sec. II-B 印 `XCZU9ZG`、II-C 印 `ZCU118`（余处 `XCZU9EG`/`ZCU102`），Fig. 1(b) 标 ZCU102 口为 `QSFP` 而 II-C/Fig. 9 记 `SFP`/`4×SFP`[pdf:p3]、[pdf:p10]；③ 故障在 Fig. 3(a) 标 `Pole-to-pole`，在 V-C 述 `DC ground fault of both poles`[pdf:p5]、[pdf:p12]；④ `Cb-C2` 功率在 V-B 写 `600MW`，在 Fig. 12 标 `-600 MW` 至 `0 MW`[pdf:p11–p12]。

## 2. 关键公式、实验配置与核心量化表

- **公式**[pdf:p6–p7 Eq. (1)–(19)]：电热拟合（Eq. (1),(2),(9) 原式求和下标与电流共用 i、幂次印 n）：v=Σ α_n·i^n，r_on=Σ β_n·i^n，v_on=v−r_on·i（25/125 °C 插值）；G·V=I；P_loss=r_on·i²+v_on·i+(Σ α_n·i^n)·v/(v_rated·Δt)；6 阶热网 T_vj=Σ(i=1..5)[α_i(P_loss+P_loss^prev)+β_i·ΔT_i^prev]+α_6(P_sum+P_sum^prev)+β_6·ΔT_6^prev+T_amb，α_i=R_t^i·Δt/(2τ_t^i+Δt)，β_i=(2τ_t^i−Δt)/(2τ_t^i+Δt)，T_amb=30 °C，P_sum 为共散热器上下 SM 总损耗[pdf:p6]。等效：r_SMeq=r_i+kR_cap，v_SMeq=v_i+kv_cap^Hist，v_arm=Σ(v_SMeq+r_SMeq·i_arm^prev)；AVM：v_{p/n,i}=(1∓m_i)v_dc/2，C_avm=6C_sm/n，i_avm=0.5Σ(m_i·i_i)[pdf:p7]。
- **硬件与基准**：XCVU9P（LUT 1,182,240、FF 2,364,480、DSP 6,840、Mem 345.9 Mb、I/O 832）；XCZU9EG（LUT 274,080、FF 548,160、DSP 2,520、Mem 32.1 Mb、I/O 328）[pdf:p3 Table 1]。PL 100 MHz，步长 20 µs，波形 10 ns；PSCAD（Xeon E5-2609 @ 2.4 GHz, Win7）3 s 用时 63 s[pdf:p10]。

| 模块（V=VCU118, Z=ZCU102）[pdf:p9] | DSP | FF | LUT | 延迟(µs) |
|---|---:|---:|---:|---:|
| V·Src、Tf、ULM、BLM | 213、156、76、63 | 17、19、22、6K | 27、15、47、6K | 0.84、0.21、3.77、1.56 |
| V·MMC 电热、等效 | 3,824、1,260 | 543、133K | 596、188K | 3.36、0.8 |
| V·AVM、DC-DC、Arm IF | 64、8、660 | 8、2、53K | 12、4、49K | 0.13、0.89、0.1 |
| V·13/6/2 求解、Aurora | 405、45、15、0 | 105、13、3、2K | 56、8、4、7K | 4.53、2.21、0.45、4.0 |
| Z·PS 4核APU(系统控制) | 未单列 | 未单列 | 未单列 | 4.9 |
| Z·PL 排序、脉冲、Aurora | 0、0、0 | 27、0.07、3K | 143、2、7K | 1.69、0.24、4.0 |
| Z·PL Src、BLM、3×3 | 174、29、55 | 9、3、9K | 20、3、9K | 0.44、0.38、0.73 |

| Cb-A1 首 SM 对比 | 参数 | 实时 | SaberRD | 定位 |
|---|---|---:|---:|---|
| 稳态 1.0 s T_vj | S1,S2; D2,D1 | 47.7,34.0; 47.9,34.6 °C | 48.2,34.1; 47.7,34.2 °C | [pdf:p11] |
| 稳态开关（S1） | t_r,t_vf; t_vr,t_f | 0.09,2.0; 1.0,1.3 µs | 0.11,1.8; 0.9,3.1 µs | [pdf:p11] |
| 故障达 150.0 °C | D2,S1 | 3.50, 4.98 ms | 3.42, 4.94 ms | [pdf:p12] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 内容 | 图表/公式 | 回查价值 |
|---|---|---|---|
| [pdf:p1] | 题录、摘要、术语、Sec. I | DOI、Nomenclature | 核题录与出版年份微差 |
| [pdf:p2] | Sec. I 贡献、Sec. II | 文本 | 核三项“首次”与 20 子系统 |
| [pdf:p3] | Sec. II 架构与通信 | Fig. 1, Table 1 | 核双板框图、资源与笔误 |
| [pdf:p4] | Sec. II-C/D；Sec. III | Fig. 2(a)–(b) | 核 Aurora 与 AXI 波形 |
| [pdf:p5] | Sec. III-C 分区与电热 | Fig. 3–5 | 核全网拓扑/模型与控制 |
| [pdf:p6] | Sec. III-C-1 拟合/热网 | Fig. 6, Eq. (1)–(12) | 核 I-V 曲线与电热原式 |
| [pdf:p7] | Sec. III-C-2/3/4；IV-A | Eq. (13)–(19) | 核等效/AVM 与 65 电平 |
| [pdf:p8] | Sec. IV 解耦与划分 | 文本 | 核 20 µs 约束与分工 |
| [pdf:p9] | Sec. IV-C 双板实现 | Fig. 7(a)–(b) | **重点**：核资源与延迟 |
| [pdf:p10] | Sec. IV 流程/实物；V | Fig. 8, Fig. 9 | 核流程图、实物与 PSCAD |
| [pdf:p11] | Sec. V-A 稳态；V-B | Fig. 10, Fig. 11 | **重点**：核结温/开关 |
| [pdf:p12] | Sec. V-B/C 潮流/故障 | Fig. 12, Fig. 13 | 核损耗与达 150 °C 用时 |
| [pdf:p13] | Sec. VI、文献与简介 | Refs. [1]–[25] | 追查 [4]、[9]、[23] |
