# Real-Time Simulation Method Based on Voltage Controlled Current Source for Power Electronic Converters With Low Resource Consumption

**作者**：Zonghui Sun, Zhuolan Li, Yu Zhang, Guangsen Wang
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 11, pp. 16894–16905
**年份**：2025
**DOI**：10.1109/tpel.2025.3590196
**Zotero key**：QLM3QRG5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：FPGA 实时仿真中，高精度 RON/ROFF 模型的状态矩阵随开关组合 σ 时变，导致存储需求指数增长、二极管状态需迭代，且矩阵向量乘占用稀缺 DSP48 [pdf:p1–p3 Sec. I–II]。已有去迭代法 [18]–[21] 仍依赖 DSP48；已有零乘法器法 [22] 用移位加（SAO）替代常数乘，但每半桥更新受控源需 12 次 SAO，工作量与 LUT 消耗高 [pdf:p2 Sec. I]、[pdf:p5 Sec. III]；传统 VCCS 模型 [23]–[25] 虽具常矩阵，但开关电压与受控源耦合需迭代且乘法量更高 [pdf:p2–p3]。

**方法机制**：① 开关建为 Rsn 并联受控源 $j_{sw}=G_{sw}v_{sw}$ 并沿用 RON/ROFF 状态机，按通断电流相等推得等效条件 Eq. (4) [pdf:p2 Fig. 1]、[pdf:p3 Sec. II-A]。② 对半桥臂将 RON/ROFF 开关电压式代入 VCCS，以端口量 (ih, vh) 直接算通态受控源，省去开关电压计算与迭代；排除双管共导并将常数因子并入常矩阵 FJ，引入中间源 $j_{swa}^*,j_{swb}^*$，使每半桥受控源更新仅需 1 次 SAO（vh/Roff），共母线桥臂可共享 [pdf:p3–p5 Sec. III]、[pdf:p10 Sec. V-C]。③ 显式前向欧拉法配合无迭代不等式判别，以定点数和手工 Verilog 单周期实现（Δt=1/fclk，无硬件复用）：`clk` 上升沿经 SAO 更新 x(k)，组合逻辑并行算 $j_{sw}^{on*}$ 与 σh(k) 再经逻辑选通输出 $j_{sw}^*(k)$，常数乘全映射至 LUT，零 DSP48 [pdf:p4–p6 Sec. III–IV]。

**精确边界条件**：
- **已验证范围**：三相两电平 LC 滤波逆变器（正常、S2 开路故障及切除）与双有源桥 DAB [pdf:p6–p9 Sec. V]；离线对比 20/100/400 ns，XC7K325T 20 ns 同步 PWM 联测；SAO 对比 [22]，资源同片对比 [20]（20 ns）、[21]（25 ns）与 [22]（20 ns）[pdf:p9–p11]。
- **显式前置条件**：理想双值开关（忽略杂散电感、寄生电容与开关振荡）及 DAB 理想变压器 [pdf:p6]、[pdf:p8]；满足 Eq. (4) 且双管关断不共导（直通由实时采样检测）[pdf:p3–p4]；一阶前向欧拉误差随 Δt 增大，高精度需小步长 [pdf:p8]；需定点数、手工 Verilog 与 `(*KEEP = "TRUE"*)` [pdf:p5]、[pdf:p7]；SAO 降幅主要针对半桥臂拓扑 [pdf:p10]。
- **未涵盖或未报告**：非半桥/多电平/级联大系统；闭环反馈 HIL（联测为单控制器开环发同步 PWM）[pdf:p6–p9]；最高主频/时序裕量、BRAM、功耗及 I/O 延时 [pdf:p11 Table V]；Simulink 参考步长、实测定量误差、含 Rsn 项前向欧拉稳定步长解析界与自动 SAO 代码生成。

## 2. 关键公式、实验配置与核心量化表

**关键公式** [pdf:p3–p5 Eqs. (1)–(4)]、[pdf:p4–p5 Eqs. (18)–(22)]：
- 等效条件：$j_{sw}=G_{sw}v_{sw}$（通 Gon，断 0）；$G_{on}=(R_{off}-R_{on})/(R_{on}R_{off})$，$R_{sn}=R_{off}$。
- 中间源与状态更新：$j_{swa}^{on*}=i_h-v_h/R_{off}$，$j_{swb}^{on*}=-i_h-v_h/R_{off}$（断取 0）；$x(k)=F_Ax(k-1)+F_Bu(k-1)+F_Jj_{sw}^*(k-1)$，$F_A=I+\Delta tA_1$、$F_B=\Delta tA_2$、$F_J=\Delta tA_3(R_{off}-R_{on})/(R_{on}+R_{off})$ 为常矩阵（算例矩阵见 [pdf:p11 Appendix]）。
- 无迭代判别：ga=gb=0 时按 vh 与 ±ih·Roff、±ih·Ron 四分区不等式判定 σh0–σh3。

**实验配置**：RON=1 mΩ、ROFF=100 kΩ；离线用 System Generator MCode 对比 [22] 与 Simulink Discrete TBE [pdf:p6]。本文与 [22] 变量 40 bit（1S+9I+30F），矩阵小数位三相 25 bit（[20]、[21] 共 27 bit）、DAB 30 bit（[20]、[21] 共 32 bit）[pdf:p6]、[pdf:p8]、[pdf:p10]。平台：AX7325B（XC7K325TFFG900-2：203,800 LUT、407,600 FF、840 DSP48、445 BRAM）、AN9767（AD9767 14-bit 125 MSPS DAC）、TMS320F28335 与 IKW50N60T 样机 [pdf:p5–p8]。三相：La,b,c=400 μH、Ca,b,c=20 μF、Ra,b,c=5 Ω、vin=60 V、fs=20 kHz、死区 1 μs、调制比 0.8、200 W [pdf:p6 Table I]。DAB：Lp=200 μH、Co=1 mF、Ro=50 Ω、vin=200 V、n=1、fs=20 kHz、死区 1 μs、SPS 移相比 0.3、1.4 kW [pdf:p8 Table II]。

**离线绝对误差上界（本文与 [22] 重合，相对 Ref）** [pdf:p6–p9]：20/100/400 ns 下三相 ia 分别 <0.0011 / <0.008 / <0.025 A；DAB iLp <0.083 / <0.33 / <1.31 A，vo <0.9072 / <4.5353 / <9.678 V。

**SAO 数量（[22]/本文，合并公共乘）** [pdf:p9–p10 Tables III–IV]：三相状态 10/10、受控源 12/1、状态组合 4/4、总 26/15（降 42.3%）；DAB 状态 4/4、受控源 24/2、状态组合 4/4、总 32/10（降 68.8%）。

**FPGA 资源（XC7K325T，BRAM 未单列；[21] 20 ns 时序错改 25 ns）** [pdf:p10–p11 Table V]：

| 拓扑 | 方法 | Δt | DSP48s | LUTs | Flipflops |
|---|---|---|---|---|---|
| 三相 | [20] | 20 ns | 57 (6.79%) | 1925 (0.94%) | 579 (0.14%) |
| 三相 | [21] | 25 ns | 165 (19.64%) | 1275 (0.63%) | 302 (0.07%) |
| 三相 | [22] | 20 ns | 0 (0%) | 5466 (2.68%) | 329 (0.08%) |
| 三相 | 本文 | 20 ns | 0 (0%) | 3373 (1.66%) | 449 (0.11%) |
| DAB | [20] | 20 ns | 26 (3.10%) | 795 (0.39%) | 297 (0.07%) |
| DAB | [21] | 25 ns | 55 (6.55%) | 998 (0.49%) | 417 (0.10%) |
| DAB | [22] | 20 ns | 0 (0%) | 4380 (2.15%) | 359 (0.09%) |
| DAB | 本文 | 20 ns | 0 (0%) | 1990 (0.98%) | 428 (0.11%) |

较 [22] LUT 降幅：三相 38.3%，DAB 原文报 54.7% [pdf:p10–p11]（按 Table V 原数算 54.57%，约 54.6%）。**印刷注记**：Eq. (15) 右列漏印 Gon（Eq. (16) 已计入）[pdf:p4]；Eq. (20) 前多印 `≠` [pdf:p4]；Eq. (23) 第三行误印 `(ga == 0) and (gb == 0)` [pdf:p5]；Eq. (24) 第 3、4 对角元漏前缀 1 且 Eq. (25) 下 m1 分母印 Lr [pdf:p11]；正文将 Fig. 6(l)、Fig. 10(l) 均误引为 (i) [pdf:p6]、[pdf:p8]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 内容摘要与直看场景 |
|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I | 题录元数据、DSP48 瓶颈及 40×30 bit 占 6 DSP48 例 |
| [pdf:p2] | Sec. I–II-A、Fig. 1 | 综述 [13]–[25]、三项贡献；Fig. 1 VCCS 电路与状态机 |
| [pdf:p3] | Sec. II–III、Eqs. (1)–(8) | Eq. (4) 等效推导及两类模型存储与乘法对比 |
| [pdf:p4] | Sec. III、Fig. 2、Eqs. (9)–(20) | Fig. 2 半桥对照与单 SAO 推导；核对 Eq. (15) 漏 Gon |
| [pdf:p5] | Sec. III–IV、Eqs. (21)–(23)、Fig. 3 | 离散式、判据与并行流程；核对 Eq. (23) 笔误 |
| [pdf:p6] | Sec. IV–V-A、Fig. 4–5、Table I | 硬件架构、SAO 树、三相拓扑与 Table I（缺表） |
| [pdf:p7] | Sec. V-A–V-B、Fig. 6–7 | Fig. 6 三相离线 12 子图与 Fig. 7 联测平台照 |
| [pdf:p8] | Sec. V-B、Fig. 8–9、Table II | Fig. 8 三相正常/故障/切除实拍、DAB 与 Table II（缺表） |
| [pdf:p9] | Sec. V-C、Fig. 10–12、Table III | DAB 离线、实测与 Table III 三相 SAO（缺表） |
| [pdf:p10] | Sec. V-C–VI、Table IV | Table IV DAB SAO（缺表）、位宽对齐与 [21] 25 ns 说明 |
| [pdf:p11] | Table V、Sec. VI、Appendix | Table V 资源表（缺表）与 Eqs. (24)–(32)（Eq. (24) 缺 1） |
| [pdf:p12] | References [6]–[25]、作者简介 | 完整参考文献（含 [12]、[20]–[25]）及作者履历 |
