# A Benchmark System for Hardware-in-the-Loop Testing of Distributed Energy Resources

**作者**：Panos Kotsampopoulos, Dimitris Lagos, Nikos Hatziargyriou, M. Omar Faruque, Georg Lauss, Onyi Nzimako, Paul Forsyth, Michael Steurer, F. Ponci, A. Monti, V. Dinavahi, and Kai Strunz (IEEE PES Task Force on Real-Time Simulation of Power and Energy Systems)
**出处**：IEEE Power and Energy Technology Systems Journal, Vol. 5, No. 3, pp. 94–103
**年份**：2018
**DOI**：10.1109/JPETS.2018.2861559
**Zotero key**：X5A2JZWW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：现有 IEEE 与 CIGRE 参考网面向离线数字仿真，缺乏面向分布式能源（DER）实时硬件在环（HIL）测试的通用基准系统、设备规范与参考实验室规程 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  1. **基准网与 DRTS 实时化**：基于 [18] 的 CIGRE 欧洲低压（LV）微电网，针对数字实时仿真器（DRTS）算力与建模深度给出准则：长线按行波时延解耦并行，短线紧耦合配网以单相等效、化简、无延迟分区节点求解器 [23] 或软硬件分割降维；DER 在 P-Q 源、一次能源动态、变流器平均值/子周期平均值 [24] 与全 PWM 开关模型（含 FPGA 器件级建模 [25]–[27]）间折中 [pdf:p2–p3 Sec. II, Fig. 1–2]。
  2. **CHIL/PHIL 规范与规程**：界定 CHIL（低电平 I/O 或以太网，无功率传输）与 PHIL（D/A、线性 LN 或开关 SM 功放、传感器与 A/D 闭环）要求，给出 7 步 CHIL 规程与 9 步 PHIL 规程（含 Nyquist/虚拟动态仿真稳定性与精度评估、软硬件保护及反馈滤波补偿核查、功放启动与合闸闭环）；接口算法以 ITM、DIM 最常用 [pdf:p3–p5 Sec. III, Fig. 3–4, Table 1–2]。
  3. **基准 HIL 验证**：在单相等效 DRTS 模型上验证两类案例——CHIL 测试硬件集中控制器 24 h 削峰与协调电压控制（最小化电压偏差与线变有功损耗，扩展自 [36]）[pdf:p5–p7 Sec. IV-A, Fig. 5–12]；PHIL 将 3 kVA 商用单相光伏逆变器接入负荷母线，测试并网 $Q(U)$ 调压（实测额定点附近受视在功率限幅削减有功以吸无功、诱发电压波动）与并网转孤岛 $P(f)$/$Q(U)$ 辅助服务 [pdf:p7–p9 Sec. IV-B, Fig. 13–23]。
- **精确边界条件**：
  - **已验证范围**：单相等效 LV 微电网 CHIL 24 h 调度，及 3 kVA 单相逆变器 PHIL 并网控压与孤岛过渡 [pdf:p5–p9 Sec. IV]。
  - **显式前置条件**：假设三相对称（单相等效），仿真 DG 均简化为 P-Q 源光伏，未建一次能源动态与开关模型 [pdf:p3 Sec. II-A]、[pdf:p5 Sec. IV-A]、[pdf:p7 Sec. IV-B1]。
  - **未涵盖或未报告**：未报 DRTS 型号与步长、控制器型号与 24 h 缩放比、功放/逆变器型号、实测环路延时、所用接口算法（ITM/DIM）及滤波参数、优化权重与下垂斜率/死区，无误差/资源表，未测不对称与故障 [pdf:p5–p9 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：正文无编号数学推导；仅图 2(b) 平均值 VSC 框图标注 $V_i = m_i V_{\text{dc}}\ (i=a,b,c)$ 与 $P_{\text{ac}} = P_{\text{dc}}$（$m_i$ 调制比，$V_{\text{dc}}$ 直流压，$V_i$ 交流相压，$P_{\text{ac}}/P_{\text{dc}}$ 交直流有功）[pdf:p3 Fig. 2]。集中优化目标与下垂特性 $Q(U)$（死区与 $\pm Q_{\max}$）、$P(f)$（50.2 Hz 降载）及储能 $f(P)$/$V(Q)$ [15] 仅作文字或分段图示意，未印显式方程 [pdf:p6 Sec. IV-A]、[pdf:p7 Fig. 14]、[pdf:p8–p9 Sec. IV-B2]。
- **实验配置（目视核对）**：原始 CIGRE LV 网含 20/0.4 kV、50 Hz、400 kVA Dyn11 变压器（$u_k=4\%, r_k=1\%$，19–21 kV 5 档，3 Ω 接地）、`4×120 mm² Al XLPE` 主干（杆距 35 m，接地 40/10/2 Ω）、5 组 30 m 负荷（$S_{\max}=15/72/50/15/47\text{ kVA}$，$S_D=5.7/57/23/5.7/25\text{ kVA}$）及储能 30 kW、微燃机 30 kW、风机 10 kW、燃料电池 10 kW、光伏 4×2.5 kW 与 3 kW [pdf:p2 Fig. 1]。DRTS 简化为 13 母线单相网（BUS0–BUS12，`Elg=11.54 kV`，挂 5 组可控负荷、BESS 与 PV #1–#4，线路 $R/L$ 印于图面无单位）[pdf:p6 Fig. 5]。CHIL 经 A/D、D/A 交互 $P_{\text{Load}}, Q_{\text{Load}}, P_{\text{PV}}, \text{SoC}$ 与 $P_{\text{Bat}}, Q_{\text{Bat}}, Q_{\text{PV}}$ [pdf:p6 Fig. 6]；PHIL 经 D/A、线性功放、电流传感器与 A/D 接入 3 kVA 逆变器（直流配 `PV Sim.`）[pdf:p7 Fig. 13]。
- **核心量化表（仅录原文实印值）**：

| 类别 | 参数 / 指标 | 原文实印规格与结果 | 定位 |
|---|---|---|---|
| DRTS 步长/带宽 | 常规动态 / 开关瞬态 | 约 `50 µs`（DC–约 `3 kHz`）/ `<5 µs` | [pdf:p2 Sec. II-A] |
| 解耦最小线长 | `>50 µs` / `>2 µs`（架空/电缆） | `15 km`/`5 km`；`0.6 km`/`0.2 km` | [pdf:p3 Sec. II-A] |
| PHIL 频带分级 | 潮流分析 / 瞬态研究 | `0.05–1 kHz` / `2–5 kHz` | [pdf:p4 Sec. III-A] |
| 基准网额定 | 变压器 / 单相电源 `Elg` | `20/0.4 kV, 50 Hz, 400 kVA, uk=4%, rk=1%` / `11.54 kV` | [pdf:p2 Fig. 1]、[pdf:p6 Fig. 5] |
| CHIL 集中控制 | 削峰时段与控压降损 | `t ∈ [18:00 h; 22:30 h]`（改善量原表未单列，见曲线） | [pdf:p6 Sec. IV-A, Fig. 7–12] |
| PHIL 硬件/下垂 | HUT 容量 / 过频阈值 | `3 kVA` 单相逆变器 / `50.2 Hz`（极值原表未单列） | [pdf:p7 Sec. IV-B1, Fig. 14]、[pdf:p9 Sec. IV-B2] |

- **原稿口径注记**：(1) 首页刊发日印为 `27 August 2017`、版权 `2017 IEEE`，早于 `Received 3 April 2018` 且与卷期 `September 2018` 不符 [pdf:p1]；(2) 图 3 PHIL 反馈通道框误标 `D/A`，与图 4 `A/D CARD`、图 13 `A/D` 不一致 [pdf:p4 Fig. 3–4]、[pdf:p7 Fig. 13]；(3) PV 编号跨图有微差：图 5 为 Load #4/PV #3、Load #5/PV #4，图 6 互换为 Load #4/PV #4、Load #5/PV #3，图 13 与正文将 HUT 接 Load #4，图 19/22 绘出仿真 `Ppv/Qpv #1, #2, #4` [pdf:p6 Fig. 5–6]、[pdf:p7 Fig. 13, Sec. IV-B1]、[pdf:p8 Fig. 19, Fig. 22]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 首页, Sec. I | 题名、12 位 Task Force 作者、DOI、摘要及引言 | 核对署名与出版日期印误 |
| [pdf:p2] | Sec. I–II-A, Fig. 1 | CIGRE 综述、图 1 LV 基准网单线图与参数、步长引言 | 提取电缆、变压器、接地与 DER 额定值 |
| [pdf:p3] | Sec. II-A–III-A, Fig. 2 | 50/2 µs 解耦长度、短线化简、DER 分级（含 FPGA）、图 2 VSC | 核对解耦门槛与图 2(b) 公式 |
| [pdf:p4] | Sec. III-A–B, Fig. 3–4 | 图 3 CHIL/PHIL 框图、图 4 PHIL 接口、功放与频带分级 | 核对滤波位置与图 3 `D/A` 笔误 |
| [pdf:p5] | Table 1–2, Sec. III-C, IV-A | 表 1 CHIL 7 步与表 2 PHIL 9 步规程（图像表）、ITM/DIM | **必看原页图**读 Table 1–2（文本层缺失） |
| [pdf:p6] | Sec. IV-A, Fig. 5–9 | 图 5 单相参数网、图 6 CHIL 架构、图 7–9 主网有功与 BESS | 复现单相线路参数与 CHIL 波形 |
| [pdf:p7] | Fig. 10–15, Sec. IV-B1 | 图 10–12 CHIL 无功/电压；图 13 PHIL、图 14 下垂、图 15 电压 | 对比控压及并网电压波动波形 |
| [pdf:p8] | Fig. 16–22, Sec. IV-B2 | 图 16 HUT 降有功吸无功；图 17–22 孤岛过渡各量波形 | 查看视在功率限幅与孤岛瞬态 |
| [pdf:p9] | Fig. 23, Sec. IV-B2–V, Ref. [1]–[19] | 图 23 硬件无功、结论、致谢与文献 [1]–[19] | 看硬件无功波形与早期文献 |
| [pdf:p10] | Ref. [20]–[37] | 参考文献 [20]–[37]（DRTS、解耦、FPGA 与 PHIL） | 追溯解耦、稳定性与下垂文献 |
