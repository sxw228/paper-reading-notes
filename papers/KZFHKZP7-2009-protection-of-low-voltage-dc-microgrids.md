# Protection of Low-Voltage DC Microgrids

**作者**：Daniel Salomonsson, Lennart Söder, Ambra Sannino
**出处**：IEEE Transactions on Power Delivery, vol. 24, no. 3, pp. 1045–1053
**年份**：2009
**DOI**：10.1109/TPWRD.2009.2016622
**Zotero key**：KZFHKZP7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统电厂与牵引低压直流系统依赖限流整流器，而互联分布式电源（<500 kW）与敏感负荷的低压直流微网须经双向换流器并网；既有研究未计入保护器件对低压直流暂态的影响，本文提出完整设计并仿真验证 [pdf:p1 Abstract, Sec. I]。
- **建模、接地与器件**：数 MW 混合微网分 Zone 1（LV dc）、Zone 2（LV ac）与 Zone 3（ac grid），本文仅研究 Zone 1（数据中心模型：三相两电平双向 VSC、电池、双恒功率负载馈线）[pdf:p1–p3 Fig. 1–2]。接地对比 TN-S（源中点接地，独立 N/PE，低阻大电流易检但压降大）与 IT（正极高阻接地减腐蚀，暂态小但电位偏移难检）[pdf:p2–p3 Fig. 3]。器件对比 Fuse（<2.5 ms 易熄弧、>6 ms 难熄弧）、MCCB（磁脱扣直流为交流有效值 $\sqrt{2}$ 倍，热脱扣同）、高速直流 CB（0.01 s 起动，过流 1–4 p.u.）与混合断路器 [pdf:p3–p4 Sec. III-B–C]。
- **配置与配合**：对极间（F1、F3、F5）与正极接地（F2、F4）配 P1–P2（超快混合 CB 或快熔）、P3–P4（CB）与 P5–P8（Fuse 或 MCCB）[pdf:p3 Fig. 2]；[pdf:p4–p6]。P3–P4 因时间常数大（故障导数仅负荷阶跃 3 倍）用过流+欠压；P1–P2 用 $|di_C/dt|$+欠压；接地测 $i_{CE},i_{battE}$ [pdf:p5–p6]。P1–P4 作 P5–P8 后备：P3–P4 靠幅值与上升率分 F1、F3；换流器电流及导数 1 ms 后难分 F1、F3，须联用 $u_{dc}$；P1–P4 无法区分紧邻 P5–P6 的 F5 与 F1，须使 P5–P6 更快；交流侧可用熔断器作换流器后备，电池无后备 [pdf:p7–p8 Fig. 9]。
- **精确边界**：验证 PSCAD/EMTDC 单套 400 V、320 kVA、TN-S 算例的 F1、F3、F4 暂态及 F1/F3 辨识 [pdf:p3 Table I]；[pdf:p5–p7]。显式假设：理想开关（无延时与电弧）；不含 Zone 2 交流保护；不单列内部故障（视同 F1–F4）；解析忽略极间电缆电容与 $L_C$；IGBT 二极管限值 7 p.u.、10 ms [pdf:p2]；[pdf:p4–p5]。未报告/未涵盖：无实物实验；无 IT 接地、F2 及 F5 波形；未报仿真步长、VSC 控制器参数/带宽、低阻 F4 阻值、馈线器件型号/反时限曲线及高阻漏流定量整定式 [pdf:p5–p8]。

## 2. 关键公式、实验配置与核心量化表

### 公式与实验配置
- **电池 F1**[pdf:p4 Eq. (1)]：$i_{batt}(t)=\frac{u_{batt}}{R_{batt}+R_{LB}}(1-e^{-t/\tau_{batt}})$，$\tau_{batt}=\frac{L_{batt}+L_{LB}}{R_{batt}+R_{LB}}$（$u_{batt}$ 电池压，$R_{batt},L_{batt}$ 内阻感，$R_{LB},L_{LB}$ 电缆阻感）。
- **电容 F1**[pdf:p4–p5 Eq. (2)]：$i_C(t)=\frac{u_{dc}}{2R_C}e^{-t/\tau_C}$，$\tau_C=R_C C_C$（忽略 $L_C$）；$u_{dc}\approx 0$ 时转为二极管整流，受 $R_f,L_f$ 限流 [pdf:p5]。
- **放电导数**[pdf:p5 Eq. (3)]：$\frac{di_C(t)}{dt}=-\frac{u_{dc}}{R^2 C}e^{-t/RC}$（判据取 $|di_C/dt|$）[pdf:p5]。
- **配置**：PSCAD/EMTDC，Fig. 2 拓扑 + Fig. 3(a) TN-S（$\pi$ 型电缆，负载经 $L_L$-$R_L C_L$ 滤波）；整定原则为电池过流 80%、导数检测 1 ms、欠压 40%；表内 — 为原表未单列 [pdf:p1]；[pdf:p3]；[pdf:p5]。

**Table I：系统参数 [pdf:p3 Table I]**

|Component|Data|R|L|C|
|---|---|---|---|---|
|Converter (ac)|320 kVA/190 V|1.356 mΩ|43.2 μH|—|
|Converter (dc)|320 kVA/400 V|2 mΩ|—|56 mF|
|Battery|400 V|0.0134 Ω|40 μH|—|
|Load|160 kW (CP)|50 Ω|0.2 mH|1 mF|
|Cable (battery)|20 m|0.125 Ω/km|0.34 mH/km|0.5 μF/km|
|Cable (L1)|30 m|0.641 Ω/km|0.34 mH/km|0.1 μF/km|
|Cable (L2)|70 m|0.641 Ω/km|0.34 mH/km|0.1 μF/km|
|$U_{base,dc}$/$I_{base,ac}$/$I_{base,dc}$|400 V / 0.8 kA / 1.371 kA|—|—|—|

**Table II：商用 LV DC 保护器件 [pdf:p3 Table II]**

|Type|Manufacturer|$U_n$[V]|$I_n$[A]|$I_{sc}$[kA]|
|---|---|---|---|---|
|Fuse|Ferraz Shawmut|500–1000|1–600|100|
|Fuse|IFÖ ELECTRIC|250–550|2–630|120|
|MCCB|ABB|250–750|25–800|16–70|
|MCCB|Eaton|250–750|15–630|10–42|
|MCCB|Siemens|250–600|26–630|20–32|
|CB|Sécheron|900–3600|1000–6000|80|

**保护整定与故障仿真量化汇总 [pdf:p5–p7 Sec. V]**

|工况|条件与定值|量化结果|证据|
|---|---|---|---|
|F1 解析|P3–P4 27+0.4 p.u.(20 ms)；P1–P2 6.4 p.u./ms+0.4 p.u.(≤2 ms)|电池 34 p.u.、2.96 ms；电容 125 p.u.、0.112 ms；二极管限 7 p.u.、10 ms|[pdf:p5]|
|F1 仿真|0.01 s 故障；P1–P2 2 ms、P3–P4 20 ms 切|电池 34 p.u.；换流器峰 6 p.u.(6.5 ms 归零)；断开后电容压 1.2 p.u.|[pdf:p5]；[pdf:p6 Fig. 4]|
|F2 分析|TN-S 正极接地；测 $i_{CE},i_{battE}$|低阻大电流、$u_{dc}\approx 0.5$ p.u.；高阻小电流受漏流制约|[pdf:p5–p6]|
|F3 快切|0.005 s 故障；熔断器 1.0 ms 切|换流器暂态约 2.1 p.u.；$u_{dc}$ 跌至 0.8 p.u.(<5 ms)；源间振荡|[pdf:p6 Fig. 5]|
|F3 慢切|0.005 s 故障；熔断器 5.0 ms 切|压降更深、振荡加剧，影响非故障馈线（极值未报）|[pdf:p6 Fig. 6]|
|F4 低阻|0.005 s 故障（阻值未报）|电流足以动作；双电容压偏移，稳态 $i_{CE}=0$|[pdf:p6]；[pdf:p7 Fig. 7]|
|F4 高阻|0.005 s 故障；5.0 kΩ|电流极小（标尺 $10^{-4}$ p.u.），网侧电流与 $u_{dc}$ 几不变；宜仅告警|[pdf:p6–p7 Fig. 8]|
|F1 vs F3|0.5 ms 故障，比对四量|1 ms 后单靠 $i_C$ 或 $|di_C/dt|$ 难分，须联用 $u_{dc}$；F5 与 F1 不可分|[pdf:p7 Fig. 9]|

### 原稿口径注记
1. **Table I 基值**：原表印 $I_{base,ac}=0.8$ kA、$I_{base,dc}=1.371$ kA [pdf:p3]，但 320 kVA/400 V=0.8 kA，Eq. (2) 峰值 100 kA 按 0.8 kA 折算方得 Sec. V-A 的 125 p.u. [pdf:p4–p5]。
2. **Eq. (2)/(3)**：Eq. (2) 含系数 2 与下标 $C$，Eq. (3) 实印 $-\frac{u_{dc}}{R^2 C}e^{-t/RC}$，省下标 $C$ 与系数 2 [pdf:p4–p5]。
3. **故障点**：Sec. IV-A 称 Fig. 2 标 F1–F4，图实另标 F5（Sec. V-C 引入）[pdf:p3–p4]；[pdf:p7]。
4. **Fig. 4(c)**：正文称断开后换流器电容压 1.2 p.u.，图绘母线压 $u_{dc}$（0.01 s 后近零）[pdf:p5–p6]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看场景|
|---|---|---|---|
|[pdf:p1]|p.1045；Abstract, I–II|题名、作者、DOI、摘要与动机|核元数据与边界|
|[pdf:p2]|p.1046；Fig. 1, II–III-A|混合微网分区框图与接地初论|核 PCC 与互联|
|[pdf:p3]|p.1047；Fig. 2–3, Table I–II|Zone 1 电路、接地原理、两表|复现拓扑与原表|
|[pdf:p4]|p.1048；III-B–IV-B, Eq. (1)–(2)|器件特性、故障分类与短路式|核时间常数与公式|
|[pdf:p5]|p.1049；IV-B–V-A, Eq. (3)|理想假设、Eq. (3)、整定与 F1/F2|核 Eq. (3) 与限值|
|[pdf:p6]|p.1050；Fig. 4–6, V-A–B|F1 及 F3（1.0/5.0 ms）波形|看双纵轴与振荡|
|[pdf:p7]|p.1051；Fig. 7–9, V-B–C|F4 低/高阻与 F1 vs F3 波形|看 $10^{-4}$ 标尺与判据|
|[pdf:p8]|p.1052；V-C, VI, Ref. [1]–[38]|后备保护、结论与前 38 条文献|核结论与手册出处|
|[pdf:p9]|p.1053；Ref. [39]–[41], 传记|器件/标准文献与作者履历|溯 [40][41] 数据|
