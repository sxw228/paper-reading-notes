# Multi-Rate Real-Time Simulation Method Based on the Norton Equivalent

**作者**：Junjie Zhu, Bingda Zhang
**出处**：Energies (Vol. 13, Issue 17, Article 4562)
**年份**：2020
**DOI**：10.3390/en13174562
**Zotero key**：WSWEB4XQ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：交直流混联电网中，电力电子暂态为几 µs 级，交流网与换流阀开关为几十至数百 µs 级 [pdf:p1–p2 Sec. 1–2]。单步长浪费算力或超指令预算 [pdf:p2 Sec. 1–2]，[pdf:p10–p11 Table 3]；串行多速率不可实时 [pdf:p3 Fig. 1]；理想源等效法将边界 L/C 等效为全预测源，依赖大 L/C，否则误差大甚至失稳 [pdf:p4–p5 Sec. 3.1]，[pdf:p14 Sec. 4.3]。
- **方法机制**：
  1. **双侧诺顿联立**：慢侧（步长 ΔT，下标 s）与快侧（步长 Δt，下标 f，ΔT=nΔt）经 k 节点互联 [pdf:p5–p6 Fig. 3–4]，建导纳 Gs、Gf 与电流源 Iss、Isf，按端口电流守恒联立求接口电压 u(t) 并回代求内部状态 xs、xf [pdf:p6 Eq. (6)–(11)]。
  2. **导纳冻结与增量递推**：大步内小步 mΔT+kΔt（k=1,…,n-1）冻结 Gs(mΔT)，将慢侧状态外推与独立源跨步插值合为恒定增量 ΔIss(mΔT) 递推，每大步仅矩阵计算一次 Iss 以降算量 [pdf:p6–p7 Eq. (12)–(17)]。
  3. **慢侧提前计算**：交流慢侧节点多、难在 Δt 内算完诺顿等效，故于 mΔT-ΔS 提前采样并启动计算以确保 mΔT 前交付 Gs、Iss；ΔS 初取 0.5ΔT，按耗时余量增减寻优 [pdf:p7–p8 Sec. 3.3, Fig. 5]。
- **精确边界**：
  - **已验证范围**：FRTDS（VC709，200 MHz）上四机 11 节点交直流系统（50/10 µs）的指令时钟、交/直流故障波形及 L∈{0.5, 0.1, 0.02} H 误差 [pdf:p9–p14 Sec. 4]。
  - **显式前提**：线性含源网络 [pdf:p5 Sec. 3.2]；ΔT=nΔt [pdf:p6 Sec. 3.2]；慢侧大步内冻结 Gs 且对变态时刻不敏感 [pdf:p6–p7 Sec. 3.2–3.3]；增量项需下步独立源 isint(mΔT+ΔT) [pdf:p7 Eq. (14)]。
  - **未报告项**：ΔS 取值、微处理器核数、FPGA 资源（LUT/FF/DSP/BRAM）与负荷参数；Fig. 6 示出 HIL 结构，但 Sec. 4.3 未报告实物闭环实测或通信延迟；未给误差公式及 Fig. 8–10 量测支路/相别 [pdf:p9–p14 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 理想源等效（method 2，电感 L 欧拉差分，i1=-i2=iL）[pdf:p4–p5 Eq. (1)–(5)]：大步同步 iL(t)=iL(t-ΔT)+(ΔT/L)[u1(t)-(1/n)Σu2(t-ΔT+kΔt)]；慢侧 i1(t+ΔT)=i1(t)+(ΔT/L)[u1(t)-u2(t)]；快侧用慢侧外推 u1(t+(k-1)Δt)=u1(t)+((k-1)/n)[u1(t)-u1(t-ΔT)] 更新 i2(t+kΔt)。
  - 诺顿等效接口与子步递推（method 3，t=mΔT，k=0,…,n-1）[pdf:p6–p7 Eq. (6)–(17)]：端口方程 is=Gs·u+Iss、if=Gf·u+Isf 与 is=-if 联立得 (Gs+Gf)u(t+kΔt)=-[Iss(t+kΔt)+Isf(t+kΔt)]；基步源 Iss(t)=Cs·xs(t-ΔT)+Ds·isint(t)，快侧源 Isf(t+kΔt)=Cf·xf(t+(k-1)Δt)+Df·ifint(t+kΔt)（C/D 为参数矩阵，x 为状态，isint/ifint 为独立源）。慢侧外推 xs(mΔT-ΔT+kΔt)=xs(mΔT)+(k/n)[xs(mΔT)-xs(mΔT-ΔT)] [pdf:p6 Eq. (12)]；k≠0 时 Iss(t+kΔt)=Iss(t)+kΔIss(t)，ΔIss(mΔT)=(1/n){Cs[xs(mΔT-ΔT)-xs(mΔT-2ΔT)]+Ds[isint(mΔT+ΔT)-isint(mΔT)]} [pdf:p7 Eq. (13)–(15)]。
- **平台与算例**：FRTDS 基于 Virtex-7 VC709（200 MHz），以微处理器核封装算子并配 QT C++ 工具链；上位机 UDP、保护 IEC61850 SV/GOOSE（光纤+交换机）、控制器 Aurora [pdf:p8–p9 Sec. 4.1, Fig. 6]。四机 11 节点系统 [pdf:p9 Fig. 7]：慢侧（50 µs）含 G1–G4 及升压变（1–2/6–5/7–8/11–10）、L1(2–3)/L2(4–5)/L3(8–9)/L4(9–10)/L5(2–8)/L6(9–5) 及母线 2/5/8/9/10 负荷；快侧（10 µs）跨母线 3–4，含换流变、77 电平 NLM MMC1（定 P/Q）与 MMC2（定 Udc/Q）、双极直流线、滤波器与无功电容 [pdf:p9–p10 Sec. 4.2, Fig. 7]。
- **主要参数**：直流换流器 500 MVA、换流变 700 MVA、交流 230 kV/50 Hz、直流 ±320 kV、桥臂 50 mH、76 子模块（3 mF）、直流线电容 1 µF [pdf:p10 Table 1]；交流线 0.0502 Ω/km、1.0335 mH/km、0.000227 µF/km（长 10/10/30/20/15/20 km），升压变 720 MVA（Uk%=14, I0%=0.1, ΔP0=1279.1 kW, ΔPk=278.4 kW），同步机 350 MVA（Xd/X'd/X''d=2.27/0.3/0.22、Xq/X'q/X''q=2.21/0.45/0.22 p.u.）[pdf:p10 Table 2]。
- **对照与扰动**：method 1（10 µs 单步长，作精度离线基准）、method 2（理想源，故障对比 L=0.1 H）与 method 3（诺顿）；t=2 s 设 0.2 s 故障（母线 3 三相接地、直流线接地，总长 4 s）并扫参 L∈{0.5, 0.1, 0.02} H [pdf:p10–p13 Sec. 4.3, Fig. 8–10]。

### 核心量化表
| 方法 | 步长 | Maximum Clocks | Task Clocks | 实时性 | L=0.5 H | L=0.1 H | L=0.02 H |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| method 1（单步长） | 10 µs | 2000 | 2810 | 超限 | 基准 | 基准 | 基准 |
| method 2（理想源） | 50/10 µs | 10,000 | 9080 | 满足 | 2% | >5% | up to 11% |
| method 3（诺顿） | 50/10 µs | 10,000 | 9530 | 满足 | <1% | <1% | <1% |

注：时钟出自 Table 3 [pdf:p10–p11 Table 3]（原列名 Maximum/Task Instruction Clocks）；右三列为 Sec. 4.3 对应 Fig. 10 报告的最大误差 [pdf:p13–p14 Fig. 10, Sec. 4.3]；FPGA 资源原表未单列。

- **原稿口径注记**：Eq. (9) 误印 xf(t-ΔT) 与 `ifintt`，同页正文作 xf(t-Δt)、ifint(t) 且 Eq. (16) 为 t+(k-1)Δt [pdf:p6 Eq. (9)]，[pdf:p7 Eq. (16)]；Eq. (12) 用 xs(mΔT)-xs(mΔT-ΔT)，Eq. (14) 用 xs(mΔT-ΔT)-xs(mΔT-2ΔT) 且与 Fig. 5 一致 [pdf:p6 Eq. (12)]，[pdf:p7 Eq. (14)]，[pdf:p8 Fig. 5]；Eq. (4) 下误称 u1 为 `current` [pdf:p4 Sec. 3.1]；Sec. 4.1 印有一处 `FTRDS` [pdf:p9 Sec. 4.1]；Table 1 两列表头均印 `Parameter` [pdf:p10 Table 1]；method 1 在 Table 3 超限后改称离线基准 [pdf:p10–p11 Sec. 4.3]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. 1 | 题名、作者、DOI、摘要 | 核对元数据与日期 |
| [pdf:p2] | Sec. 1–2 | 多速率评述与时间尺度 | 核查既有方案局限 |
| [pdf:p3] | Fig. 1, Sec. 2 | 串/并行计算时序图 | 直看步骤①–④对齐 |
| [pdf:p4] | Sec. 3.1, Fig. 2, Eq. (1)–(4) | 理想源解耦与差分式 | 核对电流方向与符号 |
| [pdf:p5] | Eq. (5), Sec. 3.2, Fig. 3–4 | 外推式、k 节点与诺顿图 | 直看 is/if 与独立源 |
| [pdf:p6] | Eq. (6)–(12) | 诺顿接口、外推与 Gs 冻结 | 核对 Eq. (9) 与滞后项 |
| [pdf:p7] | Eq. (13)–(17), Sec. 3.3 | 增量公式与 ΔS 准则 | 核对 Eq. (14) 与 ΔS |
| [pdf:p8] | Fig. 5, Sec. 4.1 | 任务时序大图与 FRTDS | 高清看 ΔS 提前流水 |
| [pdf:p9] | Sec. 4.1–4.2, Fig. 6–7 | HIL 结构与四机拓扑 | 直看外设与母线 3/4 |
| [pdf:p10] | Table 1–2, Sec. 4.3(1) | 交直流设备参数表 | 复现提取全套参数 |
| [pdf:p11] | Table 3, Sec. 4.3, Fig. 8 | 时钟表与母线 3 故障 | 直看放大窗曲线偏差 |
| [pdf:p12] | Sec. 4.3, Fig. 9 | 直流线故障波形 | 直看跌落恢复放大窗 |
| [pdf:p13] | Fig. 10 | 三档 L 误差对比图 | 看纵轴跳变与包络 |
| [pdf:p14–p15] | Sec. 4.3–5, Refs. 1–23 | 误差结论、资助与文献 | 核对误差与 FRTDS 文献 |
