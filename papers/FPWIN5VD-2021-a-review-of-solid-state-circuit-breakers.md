# A Review of Solid-State Circuit Breakers

**作者**：Rostan Rodrigues, Yu Du, Antonello Antoniazzi, and Pietro Cairoli
**出处**：IEEE Transactions on Power Electronics
**年份**：2021
**DOI**：10.1109/TPEL.2020.3003358
**Zotero key**：FPWIN5VD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：船舶、数据中心、航空、储能、光伏、轨交、国防与 EV 充电等低压（LV，48–1500 V）与中压低段（MV，5–10 kV）直流系统故障电流与 di/dt 极高且无过零点 [pdf:p1 Sec. I]。机电断路器响应需数 ms 至数百 ms；固态断路器（SSCB）以半导体无弧分断，数十 ns 至数十 µs 限流，大降允通能量与电弧危害 [pdf:p1–p2 Sec. I, Fig. 1–2]。

**五大子系统**：通用 SSCB 含功率半导体、栅驱、冷却、电压钳位、检测脱扣与辅助电源 [pdf:p2–p3 Sec. II, Fig. 3–4]：
- **器件**：分双极/单极与 Si/WBG [pdf:p3–p5 Sec. III-A, Fig. 5–6]。Si 双极（SCR/IGBT/GTO/ETO/IGCT/RB-IGCT）阻断 6.5–8.5 kV（IGCT 至 10 kV）、额定 3–6 kA、浪涌强，2.5 kV RB-IGCT 在 1000 A 压降 0.9 V；WBG 单极（SiC JFET/MOSFET、GaN HEMT/双向 FET）比电阻低（SiC 650 V 为 0.9 mΩ·cm²、1.2 kV 为 2.5 mΩ·cm²）；WBG 双极（15 kV SiC ETO）拐点压降高，适高压 [pdf:p4–p5 Sec. III-A]。
- **拓扑**：全控（逆阻/串二极管反并联、全桥单管、逆导反串联）、半控 SCR（电压/电流源换流、Z/T-source、耦合电感、H-bridge）与进阶/混合（DC-DC 常通驱、super-cascode、双管对、自适应阻抗、渐进关断、SGTO+IGBT） [pdf:p5–p6 Sec. III-B, Fig. 7]。
- **钳位**：线性（C/RC/RCD）与非线性（MOV、多 MOV、MOV+Diode/RC/RCD、雪崩 TVS）；极少动作，无损缓冲无效 [pdf:p6–p8 Sec. III-C, Fig. 8–10]。
- **栅驱**：需连续偏置（常断 MOSFET/IGBT 约 +20 V / −5~−20 V；常通 SiC JFET 0 V / −15~−20 V），无死区/串扰与高 dv/dt 隔离苛求；分辅助供电与自驱动，含单管软开关及串联共驱/同步/渐进关断 [pdf:p8–p9 Sec. III-D, Fig. 11–12]。
- **检测脱扣**：直接（霍尔/GMR/分流）与间接（电感/器件压降、反导 JFET 栅流、SiC JFET 发光）；脱扣含推挽、自触发、正反馈、强迫换流、IGCT 抽流；i²t 曲线可由 DSP/MCU/FPGA 整定或 RC/电感静态调 [pdf:p9–p10 Sec. III-E, Fig. 13]。

**精确边界**：覆盖 LV（48–1500 V）与 MV 低段（5–10 kV），排除高段 MV 及高压串联（>10–15 kV 未成熟） [pdf:p1 Sec. I]、[pdf:p10 Sec. IV]。四大瓶颈：① 5–10×（ms–s）浪涌下 WBG 热容低；② 耐压常 1.5–2.5× 降额；③ 与机电/熔断/混合断路器配合难；④ 关断漏电高且耐过压弱，常需串机械隔离开关 [pdf:p10–p11 Sec. IV]。综述无自测样机及成本/体积/效率模型，表 II 未单列开断时间、损耗与热阻 [pdf:p10–p11 Sec. IV, Table II]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：无状态方程推导，仅 1 条文献选型峰值钳位电压范围式 [pdf:p8 Eq. (1)]：
$$1.5\text{ p.u.} < V_{\text{clamp}} < 2.5\text{ p.u.}$$
1 p.u. 为额定电压；提高 V_clamp 加速归零、降吸能，但增器件应力与上游过压 [pdf:p7–p8 Sec. III-C, Eq. (1)]。

**文献汇总**：无自测台，汇总 13 篇实验验证 SSCB（V_n 190 V–10 kV，I_n 1 A–1.5 kA，I_interrupt 10 A–10 kA） [pdf:p10–p11 Sec. IV, Table II]。

表 2-1：电压钳位定性对比 [pdf:p8 Table I]

|Clamping type|Pros|Cons|
|---|---|---|
|C|简单；降 V_clamp/dv/dt|振荡；高放电电流|
|RC|振荡更低|V_clamp 与 dv/dt 更高|
|RCD|低振荡、低 V_clamp/dv/dt|器件更多|
|MOV|钳位优于 RCD|寿命有限；无 dv/dt 控制|
|MOV+RCD|兼得 MOV 与 RCD 优点|器件与成本更高|
|Multiple MOVs|易扩展|需均压均流|
|TVS diode|钳位优于 MOV|成本更高|

表 2-2：实验验证 SSCB 对比（原表列名/单位，未报项标 N/A 或 Not used） [pdf:p11 Table II]

|Power device technology|V_n (V)|I_n (A)|I_interrupt (A)|Power Topology|Voltage clamping method|Fault sensing|Intended Application|
|---|---|---|---|---|---|---|---|
|Si IGBT [24]|10k|800|1k|Series devices|N/A|Current sensor|Shipboard MVDC|
|SiC ETO [41]|4.5k|200|200|Parallel device|MOV|Current sensor|MVDC|
|Si RB-IGCT [28]|1k|1.5k|6.5k|Anti-parallel devices|MOV|Sense resistor|LVDC|
|Si IGBT [74]|1k|1k|2k|Anti-series devices|N/A|di/dt reactor|Marine LVDC|
|SiC MOSFET [37]|850|100|240|Single device|Avalanche Breakdown Diode|Device voltage|Mobile platforms|
|Si IGBT [75]|800|N/A|10k|Parallel devices|N/A|Current sensor|Shipboard MVDC|
|SiC JFET [8]|600|60|234|Anti-series devices|RCD|Gate current|Bidirectional LVDC|
|SiC SIT [76]|400|12.5|N/A|Single device|Not used|Sense resistor|Data center LVDC|
|SiC JFET [35]|400|5|80|Anti-series devices|MOV|GMR sensor|LVAC|
|GaN MOSFET [40]|300|N/A|45|Monolithic bidirectional switch|MOV|Device voltage|LVDC|
|Si SCR [44]|220|13.1|50|Force commutation, anti-parallel devices|MOV+RCD|Current sensor|AC grid|
|Si CoolMOS [72]|220|1|10|Single device|Not used|Current sensor|DC home distribution|
|Si MOSFET [70]|190|N/A|14|Single device|Free-wheeling diode|Inductor voltage|DC microgrid|

**原稿口径微差**：① [40] 正文/图 5 为 650 V/200 mΩ 常通双向 GaN-on-Si HEMT [pdf:p3 Fig. 5]、[pdf:p4–p5 Sec. III-A]，表 II 印 GaN MOSFET；② [35] 正文并入直流（400 V/5 A/200 A/<0.8 µs），表 II 标 LVAC/80 A；③ [28] 正文述 1.5 kA/1 kV 脉动热管（7 kA 属 [17]/[27]），表 II 给 6.5k A；④ [24] 正文给 10 kVdc/1000 A/800 ns，表 II 分 I_n=800 A、I_interrupt=1k A 且无时间 [pdf:p4 Sec. III-A]、[pdf:p11 Table II]；⑤ 表 II 含 SiC SIT [76]/CoolMOS [72] 而图 5 未列；图 8 缺 C 独立支，表 I 含 C 但缺 MOV+Diode/MOV+RC [pdf:p3 Fig. 5]、[pdf:p6 Fig. 8]、[pdf:p8 Table I]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|题录、Sec.I|Vol.36 No.1 pp.364–377、引言|核卷期日期与应用出处|
|[pdf:p2]|Fig.1–3|限流示意、脱扣曲线、SSCB框图|核脱扣区与支路符号|
|[pdf:p3]|Fig.4–5|关断换流波形、器件分类树|查换流时序与器件层级|
|[pdf:p4]|Sec.III-A|Si/SiC/GaN 样机参数综述|查压降、比电阻与原文献|
|[pdf:p5]|Fig.6–7|器件 I–V 图、拓扑分类树|查 V–I 分区与拓扑全貌|
|[pdf:p6]|Fig.8|半控/进阶拓扑、钳位树|核被动换流与钳位分支|
|[pdf:p7]|Fig.9–10|MOV曲线、RC/MOV/TVS对比|比钳位斜率与 T_clamp|
|[pdf:p8]|Table I、Eq.(1)、Fig.11|钳位表、钳位式、栅驱双树|核 Table I 与栅驱结构|
|[pdf:p9]|Fig.12–13|5种栅驱接线、检测脱扣树|看驱动接线与传感分支|
|[pdf:p10]|Sec.III-E、IV|脱扣整定、MV排除、浪涌|核 FPGA 整定与浪涌瓶颈|
|[pdf:p11]|Table II、Sec.IV–V|13篇SSCB表、系统瓶颈|看 Table II 与系统约束|
|[pdf:p12]|Sec.V、Refs.[1]–[32]|结论、五大挑战、文献1–32|核结论与器件/船舶文献|
|[pdf:p13–p14]|Refs.[33]–[88]、Bios|文献33–88与作者简介|溯 WBG/拓扑/浪涌文献|
