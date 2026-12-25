# Real-time Model Development of the IEEE Benchmark Distribution Feeder Test System for Microgrid Stability and Controls

**作者**：Hamed Nademi, James Choi, Prottay Adhikari, Luigi Vanfretti, Shehab Ahmed, and Kourosh Sedghisigarchi
**出处**：IECON 2021 - 47th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2021
**DOI**：10.1109/IECON48115.2021.9589817
**Zotero key**：TSRQUTF7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高比例 PV、BES、柴油机等 DERs 与电力电子负荷接入低惯量微电网易诱发谐波与失稳，需基于 IEEE PES-TR66（2018）基准算例构建面向 OPAL-RT 的实时仿真模型，支撑稳定性分析与 HIL/CHIL 验证 [pdf:p1 Abstract, Sec. I]、[pdf:p5 Ref. 7–8]。

**方法机制**：
1. **基准移植与负荷改造**：在 MATLAB/Simulink 与 RT-LAB 中搭建 400 V 公共母线并网微电网，PV、BES 及 VSD 变换器采用开关等效电路建模 [pdf:p1 Abstract, Sec. I]。60 kW 负荷均分为三类（各 20 kW）：DOL 风机感应电机、SVM 逆变器驱动 VSD 泵电机，及替代原 TR66 ZIP 负荷的可变负荷，用于评估电机启动与功率冲击 [pdf:p1 Sec. I–II]、[pdf:p2 Sec. II]、[pdf:p4 Sec. III]。
2. **BES 双向 DC-DC 与双闭环**：PV/BES 按 DC-DC + DC-AC 两级考虑，重点展示 BES 四开关（S1–S4/D1–D4）双向 Buck-Boost 变换器与 RT-LAB 内置 Corvus AT6500 锂电池模型 [pdf:p3 Sec. II-A, Fig. 3–4]。电压外环依直流母线电压（880–1050 V 死区不充放，越限启 PI）与 SOC% 分段限幅生成电流参考；电流内环按充/放电方向及 Vbus、Vbattery 大小，在四工况下指定唯一“leading”开关生成各 IGBT 占空比 [pdf:p3 Sec. II-B]、[pdf:p4 Sec. II-B, Table III–IV]。

**精确边界条件**：
- **已验证范围**：OPAL-RT 10 min 实时仿真，含 DER 有功、BES（参考 1030 V，响应 1 min）与 PV（参考 480 V）直流跟踪、4 模块充电，及 t=4 min 切柴油机叠加 t=7 min VSD 转矩阶跃（11→16.5 Nm）或可变负荷阶跃（15→25 kW）暂态 [pdf:p4 Sec. III, Fig. 5–7]、[pdf:p5 Fig. 8–10]。
- **显式前置条件**：电池组电压维持 924–1050 V 需 SOC > 60% [pdf:p3 Sec. II-A]；母线死区 880–1050 V，SOC 95%–100% 禁充、0–65% 禁放 [pdf:p4 Sec. II-B, Table IV]。
- **未涵盖或未报告**：无外接硬件实测 HIL/CHIL 数据；未报告离散步长（Fig. 2 `powergui` 步长不可辨）、OPAL-RT 实测机型/求解器/核分配与单步耗时；各 DER 内部详模留待后续发表 [pdf:p2 Fig. 2]、[pdf:p5 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

**公式与逻辑**：本文无形式化数学推导。单模块放电图顶栏印出内置模型参数 E0=48.1019, R=0.00592, K=0.0033418, A=3.7721, B=0.81416（标称率 0.43478C/32.6087 A，绘 50/120/300 A 曲线），正文未给方程 [pdf:p3 Fig. 4]；控制逻辑由表 2–3 定义 [pdf:p4 Table III–IV]。

**拓扑与配置**：MATLAB/Simulink + RT-LAB 建模，OPAL-RT 运行（引用 OP5600）[pdf:p1 Sec. I]、[pdf:p5 Ref. 8]。TR66 原图：11 kV 网经 1000 kVA Dy11 变压器与 500 m 线（0.0425+j0.0796，未标单位）接 400 V 母线，挂 80 kW PV（80 kVA+LCL）、50 kWh 电池（20 kVA+LCL）与 50 kW 柴油机；经 400 m 线（0.0785+j0.0818）接下游 400 V 母线，挂 4×5 kVAr 电容、30 m 线（0.2686+j0.0893）接 20 kW ZIP 负荷、20 m 线（印作 0.2686+0.0893）接 20 kW VSD 与 DOL 电机 [pdf:p2 Fig. 1]。RT-LAB 图用可变负荷替 ZIP 负荷，各电源、电容及 30/20 m 支路共接单条 400 V AC Bus，未单列 400 m 线 [pdf:p2 Fig. 2]。BES DC-DC 桥臂中点接 L1，两侧配 L2/L3 与阻尼电容 C1/C2 [pdf:p3 Fig. 3]。无离线 EMT 对照组。

**核心量化表**：

表 1：微电网规格（前 4 行 Table I）与 BES 双向 DC-DC 参数（后 2 行 Table II）[pdf:p3 Table I–II]

| Parameter | Value | Parameter | Value |
|---|---|---|---|
| PV Inverter Power | 80kVA | Battery Inverter Power | 20kVA |
| Diesel Generator Power | 50kW | LI-ion Battery Capacity | 50kWh |
| Variable Load Capacity | 15kW-25kW | VSD / DOL Motor Rating | 20kW |
| Busbar Voltage | 400V | Utility Transformer Ratio | 11kV / 400V |
| Converter Inductance, L1 | 40mH | Bus Cap. & Res., C1,C2,RC1,RC2 | 2mF, 0.013 Ω |
| Bus Inductances, L2, L3 | 400μH | Switching Frequency | 4kHz |

表 2：BES 四工况开关方案（Table III）[pdf:p4 Table III]

| Current Reference Status | Vbus > Vbattery | Vbus < Vbattery |
|---|---|---|
| Positive (Battery Charge Mode) | Buck mode: S1–Pulsing (leading), S2–Pulsing, S3–On, S4–Off | Boost mode: S1–On, S2–Off, S3–Pulsing, S4–Pulsing (leading) |
| Negative (Battery Discharge Mode) | Boost mode: S1–Pulsing, S2–Pulsing (leading), S3–On, S4–Off | Buck mode: S1–On, S2–Off, S3–Pulsing (leading), S4–Pulsing |

表 3：SOC 电流参考限幅（Table IV；原表未单列单位）[pdf:p4 Table IV]

| Range of SOC% | Imax | Imin |
|---|---|---|
| 95%-100% | 0 | -110 |
| 65%-95% | 110 | -110 |
| 0-65% | 110 | 0 |

补充参数：VSD 逆变器开关频率 4.5 kHz；AT6500 数据手册 90 Ah、单模块 44.4 V；超调、实测调节时间、误差与 THD 原稿未单列 [pdf:p3 Sec. II-A, Fig. 4]、[pdf:p4 Sec. III]。

**原稿口径注记**：
- 负荷阶跃：Sec. III 正文写 t=7 min 由 15 增至 25 kW（+66.7%），Fig. 10 图注写增容 70% [pdf:p4 Sec. III]、[pdf:p5 Fig. 10]。
- 电池电压：Sec. II-A 称 SOC > 60% 时电池组 924–1050 V（Fig. 6 参考 1030 V），而 Fig. 4 单模块 44.4 V、Fig. 7 四模块充电电压位于 170 V 附近 [pdf:p3 Sec. II-A, Fig. 4]、[pdf:p4 Sec. III, Fig. 6–7]。
- 电池容量：正文引述 AT6500 为 90 Ah，Fig. 4 顶栏 0.43478C (32.6087 A) 折合约 75 Ah [pdf:p3 Sec. II-A, Fig. 4]。
- 馈线细节：Fig. 1 中 20 m 线印作 0.2686+0.0893（缺 j）且含 400 m 线，Fig. 2 未单列 400 m 线 [pdf:p2 Fig. 1–2]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 元数据, Abstract, Sec. I–II | 题录、作者单位、IECON 2021 与 DOI、摘要、TR66 背景与负荷概况 | 核对题录、单位及三类 20 kW 负荷界定 |
| [pdf:p2] | Sec. II (续), Fig. 1–2 | 原始 TR66 单线图（阻抗/LCL/电容）与 RT-LAB 顶层框图 | 核查馈线参数，对比 Fig. 1 与 Fig. 2 拓扑差异 |
| [pdf:p3] | Table I–II, Sec. II-A–B, Fig. 3–4 | 规格表、BES 电路表、四开关拓扑与双闭环图、44.4 V 放电曲线 | 复现四开关与双环接口，核查嵌图表格与电池参数 |
| [pdf:p4] | Sec. II-B, Table III–IV, Sec. III, Fig. 5–7 | 死区/PI、四工况开关表、SOC 限幅表、DER 出力、直流跟踪与充电波形 | 核对嵌图开关/限幅表，查验 10 min 波形及 170 V 口径 |
| [pdf:p5] | Fig. 8–10, Sec. IV–V, Ref. 1–12 | VSD 转矩、柴油机标幺值、负荷有功波形、结论、致谢与 12 篇文献 | 查验启动转矩峰、切机/阶跃波形及 TR66/OP5600/AT6500 引文 |
