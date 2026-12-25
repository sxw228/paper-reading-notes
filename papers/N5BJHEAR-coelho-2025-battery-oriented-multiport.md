# A Battery-Oriented Multiport DC-DC Converter for Enhanced Power Management in SST

**作者**：Sergio Coelho, Saghir Amin, Vitor Monteiro, Joao L. Afonso
**出处**：2025 IEEE 19th International Conference on Compatibility, Power Electronics and Power Engineering (CPE-POWERENG)
**年份**：2025
**DOI**：10.1109/CPE-POWERENG63314.2025.11027285
**Zotero key**：N5BJHEAR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：可再生能源（RES）与负荷波动导致发用电错配；传统三阶段固态变压器（SST）隔离级多采用双有源桥（DAB），储能（ESS）分散接于单条馈线时，跨电压等级调度需额外变换级，影响效率与动态响应 [pdf:p1 Abstract, Sec. I]、[pdf:p3 Sec. III]。本文在 SST 隔离级直接集成电池，兼顾中压（MV）与低压（LV）电气隔离、直流母线稳压及按需双向功率路由 [pdf:p1 Abstract]、[pdf:p3 Sec. III]。

**方法机制**：
- **系统架构与储能定位**：采用三阶段 SST，由 4 个后端变换器分别连接 MVAC、MVDC、LVAC 及 LVDC 混合配电网，共享直流母线电容 C1、C2 [pdf:p2 Sec. III]、[pdf:p3 Fig. 2]。储能布局介于集中式（CESS）与分布式（DESS）之间，依托 SST 枢纽协同支撑 MV 与 LV 两侧 [pdf:p2 Sec. II, Table I]、[pdf:p5 Sec. V]。
- **隔离拓扑与控制**：用三有源桥（TAB）替代 DAB，三组全桥经三绕组高频变压器（HFT，匝比 N1:N2:N3）及串联合成电感 L1、L2、L3（外接电感加漏感）互联，采用 Δ 等效电路建模功率流与损耗 [pdf:p3 Sec. III, Fig. 3–Fig. 4]、[pdf:p4 Eq. (1)–(9)]。双移相（DPS）调制在 HFT 端生成三电平（three-level）方波，滞后端口吸收超前端口功率；充电采用 CC-CV 配 PI 调 ϕ13，放电由 PI 调 ϕ23 稳压 vdc2 [pdf:p3 Sec. III]、[pdf:p5 Sec. IV.C]。

**精确边界条件**：
- **已验证范围**：仅以 PSIM 离线仿真验证 5 kW、800 V/400 V、50 kHz 的孤立 TAB 级运行，含 MV 给电池 CC-CV 充电及随后向 LV 阻性负载放电两项工况 [pdf:p4 Sec. IV.B, Table II]、[pdf:p5 Sec. IV.C]。
- **前置假设**：Eq. (5)–(8) 忽略损耗；L1–L3 按母线电压平方反比 Eq. (10) 折算；电池模型不含自放电电阻 RSD，取 CP=1 F 在 3 s 内压缩演示完整充放电（实际需数分钟至数小时）；更高电压需以 MMC、NPC、级联或原文所称 input-single output-parallel（ISOP）替代单全桥 [pdf:p3 Sec. III]、[pdf:p4 Sec. IV.A, Eq. (5)–(10)]、[pdf:p5 Sec. IV.C]。
- **未涵盖与未报告**：仿真排除 4 个网侧后端变换器联动 [pdf:p4 Sec. IV.B, Sec. IV.C]；无硬件样机；第 V 节讨论的 MV+LV 联合充电、向 MV 反向支撑及旁路 ESS 直通均未仿真 [pdf:p5–p6 Sec. V]；未报告仿真步长、开关器件型号、DPS 内移相角公式与取值、PI 增益、C3 数值、效率/损耗量化值、软开关区间及端口解耦控制。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：端口 1,2,3 依次对应 MV、LV、ESS，Vi 为直流电压，MV 为基准，ϕij = ϕi − ϕj ∈ [−π/2, π/2]（ϕ23 = ϕ13 − ϕ12，最大功率在 |ϕ| = π/2） [pdf:p3 Sec. III]、[pdf:p4 Eq. (1)–(10)]：
- Δ 等效电感：$L_{12}=(L_1L_2+L_1L_3+L_2L_3)/L_3$，$L_{13}=(L_1L_2+L_1L_3+L_2L_3)/L_2$，$L_{23}=(L_1L_2+L_1L_3+L_2L_3)/L_1$ [pdf:p4 Eq. (1)–(3)]。
- 端口功率（$i\ne j$）：$P_{ij}=\frac{N_i^2}{N_iN_j}\frac{V_iV_j}{2\pi f_{sw}L_{ij}}\phi_{ij}(1-|\phi_{ij}|/\pi)$ [pdf:p4 Eq. (4)]。
- 无损守恒与焦耳损耗（Iij 为支路电流 RMS）：P1+P2+P3=0，P1=P12+P13，P2=−P12+P23，P3=−P13−P23；Ploss = R12·I12² + R13·I13² + R23·I23² [pdf:p4 Eq. (5)–(9)]。
- 电感折算：$L_i = L_j (V_j/V_i)^2$ [pdf:p4 Eq. (10)]。

**仿真配置与拓扑核对**：PSIM 仿真（步长/求解器未报告），仅含孤立 TAB 与电池模型，无对比基线 [pdf:p4 Sec. IV, Sec. IV.B]。目视核对：MV 全桥 S1–S4 配 C1,L1（Vw_MV），LV 全桥 S5–S8 配 C2,L2（Vw_LV），ESS 全桥 S9–S12 配 C3,L3（Vw_ESS） [pdf:p3 Fig. 3]；电池戴维南模型为 VOC 串 RS 再串 RP∥CP，端电压 vESS [pdf:p4 Fig. 5]。

**表 1：仿真电气参数（核对自 Table II）** [pdf:p4 Table II]

| Symbol | Description | Value | Unit |
|---|---|---|---|
| Pmax | Maximum operating power | 5 | kW |
| vdc1 / vdc2 | MVDC / LVDC voltage | 800 / 400 | V |
| VEOC / VOC | End-of-charge / open-circuit voltage | 192 / 140 | V |
| RS / RP / CP | Battery series R / parallel R / C | 0.1 / 1 / 1 | Ω / kΩ / F |
| fsw / C1,C2 | Switching freq / MV & LV bus cap | 50 / 500 | kHz / µF |
| N1:N3 / N3:N2 | Turns ratio MV-ESS / ESS-LV | 4.16:1 / 1:2.08 | — |
| L1 / L2 / L3 | Combined inductance MV / LV / ESS | 0.231 / 0.925 / 4 | µH |
| C3,R12,R13,R23 | ESS cap & Δ-branch R | 原表未单列 | — |

**表 2：两项仿真工况与报告结果** [pdf:p5 Sec. IV.C, Fig. 6–Fig. 9]

| 工况 | 控制设定 | 报告数值 | HFT 相位关系 | 未报告项 |
|---|---|---|---|---|
| 1. MV 充电 | CC-CV + PI 调 ϕ13 | vESS: 140→192 V；CC 26.04 A；CV 趋零；时长 3 s | vw_ESS 滞后 vw_MV（ϕ13>0），三电平峰值对应 vESS,vdc1 | 效率、Ploss、内移相角、纹波 |
| 2. LV 放电 | 稳压 vdc2 + PI 调 ϕ23 | 负载 85 Ω；电流约 11 A；vESS 起 192 V（下限高出 VOC 5%–10%）；vdc2 参考 400 V | vw_ESS 超前 vw_LV（ϕ23<0），三电平波形 | 效率、超调、调节时间、内移相角 |

**原稿口径微差注记**：
- **Fig. 8 子图号互换**：正文称 Fig. 8(a) 示 11 A 放电与 vESS、Fig. 8(b) 示 vdc2 稳压 400 V；实图与图注相反，(a) 为 vdc2，(b) 为 vESS 与 iESS [pdf:p5 Sec. IV.C, Fig. 8]。
- **放电时刻与电流符号**：正文写 t=3 s 后放电、电流 11 A；Fig. 8 横轴 `ESS Discharge` 虚线对齐 3.05 s 刻度，且 iESS 位于负半轴 [pdf:p5 Sec. IV.C, Fig. 8]。
- **公式与 DPS 自由度**：Eq. (4) 仅含单外移相角 ϕij（匝比印为 N_i²/(N_i·N_j)），而 Fig. 7 与 Fig. 9 为三电平零平台 DPS 波形，原文未给含内移相角功率式或取值 [pdf:p4 Eq. (4)]、[pdf:p5 Fig. 7, Fig. 9]。
- **元件与缩写**：Fig. 3 含 C3 但 Table II 未列其值；正文将 ISOP 写为 input-single output-parallel [pdf:p3 Sec. III, Fig. 3]、[pdf:p4 Table II]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 题录、Abstract、Sec. I、Fig. 1 | 作者单位、CPE-POWERENG 2025 与 DOI、SST 概念图 | 核对官方题录、DOI 与概念图 |
| [pdf:p2] | Sec. II、Table I、Sec. III 起始 | 多端口 SST 综述、CESS/DESS 定性对比表 | 核对 CESS/DESS 条目与文献脉络 |
| [pdf:p3] | Sec. III、Fig. 2–Fig. 4 | SST 框图、12 管 TAB 电路、Δ 等效电路与移相定义 | 核对后端连接、器件标号与支路方向 |
| [pdf:p4] | Eq. (1)–(10)、Sec. IV、Fig. 5、Table II | 10 个方程、电池模型、仿真范围与 15 项参数表 | 核对公式印刷、电池拓扑与原表 |
| [pdf:p5] | Sec. IV.C、Fig. 6–Fig. 9、Sec. V 起始 | 充放电 vESS/iESS/vdc2 与 HFT 三电平波形 | 核对三电平平台、Fig. 8 互换与 3.05 s 切入 |
| [pdf:p6] | Sec. V 结语、Ack.、Refs [1]–[26] | 扩展工况讨论、基金资助与 26 篇参考文献 | 核对未仿真工况声称与引文出处 |
