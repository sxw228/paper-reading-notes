# Short-Circuit Analysis of Solid-State Transformer-Based DC Distribution in Data Center

**作者**：Haiguo Li, Rudy Wang, Peter Barbosa
**出处**：2026 IEEE Applied Power Electronics Conference and Exposition (APEC), pp. 164–170
**年份**：2026
**DOI**：10.1109/APEC51134.2026.11516866
**Zotero key**：PZMEFVMK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：AI 数据中心基于中压固态变压器（SST）的低压直流配电回路阻抗极低、短路电流上升极快，但 SST 无法如工频变压器般持续输出高故障电流，故障电流呈“初期大涌流、稳态极低或归零”特征，难以匹配熔断器与机械断路器的动作电流与时间要求 [pdf:p1 Sec. I]。既有研究多限于两线单缆、短母排或直流微网控制，缺乏面向数据中心多并联电缆与三线制（P/O/N）的精确建模、上游 SST 冲击分析与高电流实验验证 [pdf:p1 Sec. I]。

**方法与物理机制**：
1. **电缆模型筛选**：对比 π、sectional π（图注作 sectional π/τ）、R-L 与 transient 四类模型 [pdf:p1–p2 Sec. II-A, Fig. 1]。电缆寄生电容（pF–nF）远小于端口电容（百 µF–mF），π 退化为 R-L；按 L-C 谐振算得的分段单位长度远超数据中心缆长，sectional π 不适用；Ansys Maxwell 有限元表明邻近效应虽提高初始瞬态电阻，但高阻期电流小、压降主要落在电感上，LTspice 直流参数 R-L 模型与瞬态仿真波形吻合良好 [pdf:p2–p3 Sec. II-B, Fig. 2–5]。
2. **多缆互感与三线耦合**：三线或多并联两线网络仅用独立回路电感会误假设正负解耦，拆分中性线电感会倍增其电感并高估故障电流 [pdf:p3 Sec. II-C, Fig. 6, Fig. 8]。模型须含导体自感与互感；单极对中性线短路时，中性线压降经磁场耦合叠加至健康母线，诱发过压与涌流 [pdf:p3 Sec. II-C, Fig. 7–8]。
3. **SST 两阶段冲击**：Stage 1（电容放电）电流升降速率由自/互感主导、峰值由回路总电阻（电缆、PCB 走线、电容 ESR、连接器、母排等）主导 [pdf:p3–p4 Sec. III-A, Fig. 9]。Stage 2（反向续流）电容电压归零后电感驱动电流反向充电容并经并联半导体沟道或二极管续流：铝电解等有极性电容反压受钳位而发热；薄膜等无极性电容不钳位，反压越过器件压降后由半导体承担续流，二者均有过流风险 [pdf:p4 Sec. III-B, Fig. 10]。
4. **实验与保护边界**：搭建 2 kV DC / 100 kA 短路平台，以预充电电容板加反并联二极管等效 SST 输出级，在 ±400 V DC 下完成三处 +Bus 对中性线短路测试并与 Ansys Maxwell–PLECS 仿真对照 [pdf:p4–p6 Sec. IV, Fig. 11–18]。无硬件过设计时 SST 稳态故障电流有限，建议电容放空后由 SST 维持受控恒定电流配合下游保护（单 SST 供多路独立保护 IT 负载可提高局部电流倍数），SSCB 仍存效率与可靠性挑战 [pdf:p6 Sec. V]。

**精确边界、未报告项与口径注记**：
- **验证边界**：未接入开关运行中的真实 MV-LV SST 功率级与闭环控制，仅用 3 块铝电解电容板与反并联二极管模拟输出级；仅测 ±400 V 单极对中性线金属性短路，未测 800 V 极间或高阻故障 [pdf:p4–p6 Sec. IV, Fig. 11, Fig. 14/16/18]。
- **原文未报告**：电缆型号/截面积/间距、提取的自/互感与电阻数值、PSU 侧 $C_3/C_4/R_3/R_4$ 及二极管/断路器型号、PLECS 步长与求解器、仿真—实验定量误差指标（仅称 good agreement），以及具体 SST 限流控制律与保护整定（留待后续发表）[pdf:p4–p6 Sec. IV–V]。
- **图文口径差异**：① [pdf:p3 Fig. 5] 图注误印为与 Fig. 2 相同的“the unit length and equivalent frequency versus the cable length”，实为 `Ansys Transient` vs `LTspice steady state` 电流对数对比；② [pdf:p5 Fig. 15] 图注误印为“...at the SST bus”，正文 Sec. IV-C、图内标注（`8.4kA`/`1.6kA`/`37V overshoot`）及 Fig. 16 标题均证实为 Main Bus 实测图；③ [pdf:p4 Fig. 11] `Meas4: PSU +Bus voltage` 引线实指 PSU 负母线。

## 2. 关键公式、实验配置与核心量化表

**关键物理关系**（原文无编号公式，均以文字与电路给出）：① 分段单位长度由回路电感 $L$ 与电容 $C$ 的谐振频率决定（$C=17.6$ mF、缆长 0.1 m 时约 1.7 km）[pdf:p2 Sec. II-B, Fig. 2]；② 三线模型含 $R_1\text{–}R_3$、自感 $L_{11}, L_{22}, L_{33}$ 及互感 $M_{12}, M_{23}, M_{13}$，耦合过压示意为 $V_2+V_1/2$ [pdf:p3 Sec. II-C, Fig. 6–7]；③ 放电峰值出现于 $v_C = i_{\text{fault}} R_{\text{loop}}$ [pdf:p3 Sec. III-A, Fig. 9]。

**实验平台与仿真配置**：

| 项目 | 参数 / 配置 | 源页定位 |
|---|---|---|
| 额定与机架 | 绝缘 > 2 kV DC，耐流 100 kA（10 ms @ 25°C）；机架 6×4×10 ft（层间耦合经 Maxwell 确认可忽略） | [pdf:p1 Abstract]、[pdf:p4 Sec. IV-A, Fig. 12] |
| 触发与电源 | 1.6 kA 直流断路器作 crowbar（分断 70 kA @ 1 kV DC）；±400 V DC；铝电解电容约 6.6 mF（`3 cap boards`） | [pdf:p4 Sec. IV-A, Fig. 12]、[pdf:p5 Fig. 14] |
| 拓扑与工具 | Cap boards→SST Bus—(10 m×2)—Main Bus—(10 m×1)—PSU Bus（O-ring 二极管+电容+电阻）；Maxwell 提自互感，LTspice/PLECS 仿真（含电容/PCB/连接器 $R,L$） | [pdf:p2 Sec. II-B]、[pdf:p4 Fig. 11]、[pdf:p5 Sec. IV-B] |

**核心定量结果（±400 V 单极对中性线实测 & 保护参数）**：

| 工况 / 对象 | 电流峰值 / 关键值 | 达峰时间 | 10%–90% 上升率 | 单板二极管涌流 | 健康母线过冲（图面标） | 源页定位 |
|---|---|---|---|---|---|---|
| Fault 1: SST Bus | 17.9 kA | 80 µs | ≈ 300 A/µs | ≈ 2.5 kA | 6 V overshoot | [pdf:p4 Sec. IV-B]、[pdf:p5 Fig. 13–14] |
| Fault 2: Main Bus | 8.4 kA | 1.1 ms | ≈ 8.4 A/µs | 最高 1.6 kA | 37 V overshoot | [pdf:p5 Sec. IV-C, Fig. 15–16] |
| Fault 3: PSU Bus | 5.7 kA | 未报告 | 未报告 | 1.2 kA | 70 V overshoot | [pdf:p5 Sec. IV-D, Fig. 17]、[pdf:p6 Fig. 18] |
| 10 m 电缆 FEA | 2.51 ms 峰值 55155.866 A/cm²；稳态电阻降至 ~10% | — | — | — | — | [pdf:p2 Sec. II-B, Fig. 3–4] |
| 反压与保护判据 | 铝电解反压钳位 ~1.5 V；断路器脱扣 2–5 ms、开断 >10 ms；快熔 0.1 ms 需 ~100×、1 ms 需 ~50× $I_N$；SST 稳态 1.1–1.2 p.u. | 百 µs–数 ms | — | — | — | [pdf:p4 Sec. III-B]、[pdf:p6 Sec. V-A–C] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 核心视觉与证据内容 | 回查场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I、Sec. II-A 头 | Delta MPEL 作者、APEC 2026 DOI、SST 直流保护矛盾及与 [8]–[12] 对比 | 元数据与立论背景 |
| [pdf:p2] | Sec. II-A–B、Fig. 1–4 | 四类电缆电路（Fig. 1）、17.6 mF 单位长度/频率（Fig. 2）、2.51 ms 邻近效应云图（Fig. 3）及瞬态电阻/电流（Fig. 4） | R-L 简化与瞬态阻抗 |
| [pdf:p3] | Sec. II-B 尾、Sec. II-C–D、Sec. III-A、Fig. 5–8 | Ansys vs LTspice 电流对比（Fig. 5，图注错印）、三线回路电感局限（Fig. 6）、互感电路（Fig. 7）及电流对比（Fig. 8） | 三线互感与 Fig. 5 原图 |
| [pdf:p4] | Sec. III-A 尾、Sec. III-B、Sec. IV-A–B、Fig. 9–12 | 放电与反向续流电路（Fig. 9–10）、铝电解 vs 薄膜电容、平台原理图（Fig. 11，含 `Meas4` 错标）及机架实拍（Fig. 12） | 续流路径与台架接线 |
| [pdf:p5] | Sec. IV-B 尾、Sec. IV-C–D、Fig. 13–17 | SST Bus（Fig. 13–14）、Main Bus（Fig. 15–16，Fig. 15 图注错印）及 PSU Bus（Fig. 17）实测与 PLECS 对比 | 实测过冲标注与波形 |
| [pdf:p6] | Sec. IV-D 尾、Sec. V–VI、Ref. [1]–[4]、Fig. 18 | PSU Bus 对比（Fig. 18）、断路器/快熔/SST 1.1–1.2 p.u. 保护配合讨论与结论 | PSU 对比与保护判据 |
| [pdf:p7] | Ref. [4] 续–[12] | 完整参考文献（SST、直流微网、舰船直流保护与 PV 电缆短路分析） | 追溯原始文献 |
