# A Topology-Reconfigurable LLC Resonant Converter for Wide Output Range Applications

**作者**：Guangdi Li, Dongsheng Yang, Bowen Zhou, and Huaguang Zhang
**出处**：IEEE Transactions on Vehicular Technology, Vol. 71, No. 10, pp. 10389–10399
**年份**：2022
**DOI**：10.1109/tvt.2022.3178712
**Zotero key**：4CJFU6DG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：在电动汽车充电等宽输出电压直流变换应用中，传统变频调制（PFM）LLC 谐振变换器在谐振频率 $f_r$ 以上丧失副边零电流开关（ZCS）且增益曲线趋平，为覆盖宽输出电压范围需大幅拉宽开关频率范围，并需减小励磁电感以抬升增益，导致励磁环流增大、磁性与开关损耗上升 [pdf:p1 Sec. I]。现有宽范围方案或难以实现模式间实时切换，或需更高耐压器件、更多元件与复杂控制 [pdf:p1–p2 Sec. I]。

**方法机制**：
- **矩阵变压器原并副可重构拓扑**：提出基于矩阵变压器的拓扑可重构 LLC 谐振变换器，原边由公共开关单元、共用谐振电感 $L_r$ 及并联连接的各变压器原边（各自串联独立谐振电容 $C_{r1}, C_{r2}, \dots, C_{rn}$）组成；副边整流单元通过选通开关控制实现串联或并联重构 [pdf:p2 Sec. II-A, Fig. 2]。文章以全桥开关单元（$S_1$–$S_4$）与双变压器（$T_1, T_2$）结构为分析与实验对象，副边配置 4 只整流二极管（$D_{o1}$–$D_{o4}$）、2 只辅助二极管（$D_{aux1}, D_{aux2}$）及 1 个双向选通开关 $S_5$ [pdf:p2–p3 Sec. II-B, Fig. 3]。
- **HV 与 LV 双模式切换**：导通 $S_5$ 时，$D_{aux1}, D_{aux2}$ 反向阻断，两路副边中心抽头整流单元串联，进入高压（HV）模式，FHA 电压增益为 LV 模式的两倍，变压器原边钳位电压为 $\pm nV_{out}/2$ [pdf:p3–p5 Sec. II-C, Sec. III-A, Figs. 4–6, Eq. (13)]；关断 $S_5$ 时，$D_{aux1}, D_{aux2}$ 导通，两路副边整流单元并联，进入低压（LV）模式，原边钳位电压为 $\pm nV_{out}$ [pdf:p4–p5 Sec. II-D, Sec. III-A, Figs. 7–9, Eq. (14)]。通过按输出电压区间切换 HV 与 LV 模式，可在较窄的开关频率范围内覆盖宽输出电压 [pdf:p6 Sec. III-A, Fig. 11]。
- **并联原边与共用电感自动均流**：原边并联结构允许单台变压器采用更大励磁电感，作者指出这有助于降低励磁电流与磁性损耗；同时两路谐振支路共用同一谐振电感 $L_r$，依据已有文献 [27] 的 FHA 结论实现原边谐振电流与负载电流的自动均流 [pdf:p6 Sec. III-B–C]。

**精确边界条件**：
- **已验证范围**：① MATLAB Simulink 仿真对比了传统 LLC 与所提拓扑在 $V_{in}=400\text{ V}$、满载 $150\text{ V}$ 与 $500\text{ V}$ 下的频率与波形 [pdf:p7–p8 Sec. IV-B, Figs. 13–16]，并在 $C_r, L_m$ $\pm 5\%$ 失配下验证了 LV（$300\text{ V}$）与 HV（$400\text{ V}$）满载均流 [pdf:p6–p7 Sec. III-C, Table I, Fig. 12]；② 搭建 $400\text{ VDC}$ 输入、$150\text{ VDC}/14\text{ A}$–$500\text{ VDC}/4.2\text{ A}$（$2.1\text{ kW}$）样机，实测 $150, 200, 400, 500\text{ V}$ 满载稳态与原边 ZVS、HV↔LV 实时切换、$150$–$500\text{ V}$ 效率曲线及 $400\text{ V}/2100\text{ W}$ 损耗分布 [pdf:p7–p10 Sec. IV-C–G, Table II, Figs. 17–24]。
- **显式前置条件**：时域模态分析假设忽略死区时间、两路参数完全对称（$C_{r1}=C_{r2}$，$L_{m1}=L_{m2}$，$n_1=n_2=n$）、忽略二极管压降与等效电阻、工作于谐振频率 $f_r$ [pdf:p3 Sec. II-C]；增益分析与参数设计基于 FHA [pdf:p5 Sec. III-A] [pdf:p7 Sec. IV-A]。
- **本文未涵盖或未报告**：未报告闭环控制结构、HV 与 LV 切换阈值/迟滞策略、模式切换实验（Fig. 22）负载功率、$S_5$ 与 $D_{aux1}, D_{aux2}$ 独立器件型号及损耗项、传统 LLC 硬件对比实测效率、$n>2$ 多变压器矩阵验证，以及轻载 ZVS 与副边二极管 ZCS 实测过零波形 [pdf:p7–p10 Sec. IV-C–G, Table II, Figs. 22–24]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**：
- **HV 与 LV 模式 FHA 电压增益** [pdf:p5 Sec. III-A, Eqs. (13)–(15)]：
  $$M_{HV}=\frac{2}{n\sqrt{\left(1+k-\frac{k}{f_n^2}\right)^2+Q^2\left(f_n-\frac{1}{f_n}\right)^2}},\quad M_{LV}=\frac{1}{n\sqrt{\left(1+k-\frac{k}{f_n^2}\right)^2+Q^2\left(f_n-\frac{1}{f_n}\right)^2}}$$
  其中电感比 $k=L_r/L_m$，品质因数 $Q=\sqrt{L_r/C_r}/R_{oac}$，归一化频率 $f_n=f_s/f_r$，$n$ 为单台变压器变比。
- **并联等效参数与设计方程** [pdf:p6 Eq. (16)] [pdf:p7 Eqs. (17)–(20)]：总励磁电感 $L_m=L_{m1}/2$，总谐振电容 $C_r=2C_{r1}$；匝比按 $V_{out}=400\text{ V}$ 单位增益设计为 $n=2\times 400/400=2$（原文 Eq. (17) 符号端印作 $n=V_{in}/V_{out}=2\times 400/400=2$）；交流等效负载电阻 $R_{oac}=(8n^2/\pi^2)(V_{out}/I_{out})$；谐振参数 $C_r=1/(2\pi Q f_r R_{oac})$，$L_r=1/((2\pi f_r)^2 C_r)$（原文未单列计算 $C_r=66\text{ nF}$ 时选取的具体 $Q$ 值）。
- **时域模态方程原稿口径注记**：HV 模式 Interval 1–2 为 Eqs. (1)–(6) [pdf:p4]，LV 模式 Interval 1–2 为 Eqs. (7)–(12) [pdf:p5]。原稿在 Eq. (4) 与 Eq. (10) 第二项均印作 $\sin(\omega_r(t-t_2))$（同式其余项及对应电流式均为 $t-t_1$），且 LV 模式 Interval 2 的 Eq. (12) 励磁电流斜率分母印作 $2L_m$（而同模式 Interval 1 的 Eq. (9) 为 $L_m$）[pdf:p4–p5]。

**实验与仿真配置**：
- **硬件样机与控制器**：2.1 kW 全桥双变压器可重构 LLC 样机，输入 $V_{in}=400\text{ VDC}$，输出 $150\text{ VDC}/14\text{ A}$–$500\text{ VDC}/4.2\text{ A}$，谐振频率 $f_r=100\text{ kHz}$，数字控制器为 TMS320F28335 [pdf:p7–p8 Sec. IV-A, Sec. IV-C, Table II, Fig. 17]。
- **样机主电路参数（Table II）**：$L_r=37\ \mu\text{H}$，$C_{r1}=C_{r2}=33\text{ nF}$（$C_r=66\text{ nF}$），$L_{m1}=L_{m2}=290\ \mu\text{H}$（$L_m=145\ \mu\text{H}$），$n_1=n_2=2:1$，MOSFET 型号 IPW65R041CFD，二极管型号 FDCY25S65，输出电容 $C_{out}=500\ \mu\text{F}$ [pdf:p7 Table II]。
- **参数失配仿真配置（Table I）**：$C_{r1}=35\text{ nF}$、$C_{r2}=31\text{ nF}$、$L_{m1}=305\text{ mH}$、$L_{m2}=276\text{ mH}$（原稿 Table I 将 $L_{m1}, L_{m2}$ 单位印为 $\text{mH}$，而正文称取额定值 $\pm 5\%$ 且 Table II 额定值为 $290\ \mu\text{H}$）[pdf:p6 Sec. III-C, Table I] [pdf:p7 Table II]。

**核心量化结果表**：

| 指标 / 工况 | 传统 LLC（仿真基线） | 所提可重构 LLC（仿真 / 实测） | 证据来源 |
|---|---|---|---|
| 满载 $V_{out}=150\text{ V}$ 开关频率 $f_s$ | $124\text{ kHz}$（仿真） | $124\text{ kHz}$（仿真，LV 模式） | [pdf:p7–p8 Sec. IV-B, Figs. 13, 15] |
| 满载 $V_{out}=500\text{ V}$ 开关频率 $f_s$ | $43\text{ kHz}$（仿真） | $80\text{ kHz}$（仿真，HV 模式） | [pdf:p7–p8 Sec. IV-B, Figs. 14, 16] |
| 满载交流等效电阻 $R_{oac}$ | 未报告 | $385.99\ \Omega$（$400\text{ V}$ HV）；$34.74\ \Omega$（$200\text{ V}$ LV） | [pdf:p7 Sec. IV-A] |
| 原边开关 ZVS 实测验证点 | 未报告 | $150\text{ V}, 200\text{ V}, 400\text{ V}, 500\text{ V}$ 满载均实现 ZVS 开通 | [pdf:p8–p9 Sec. IV-D, Figs. 18–21] |
| 样机峰值效率 | 未报告 | $97.6\%$（HV 最高在 $400\text{ V}$，LV 最高在 $200\text{ V}$） | [pdf:p9–p10 Sec. IV-F, Fig. 23] |
| 全范围效率口径 | 未报告 | 正文称全输出范围 $>94\%$；Fig. 23 曲线在 $P_{out}/P_{max}=0.1$ 轻载点低于 $0.94$（约 $0.84$–$0.92$，未标精确值），$P_{out}/P_{max}\ge 0.4$ 后各电压曲线均高于 $0.94$ | [pdf:p9–p10 Sec. IV-F, Fig. 23] |
| 满载损耗分布（$400\text{ V}, 2100\text{ W}$） | 未报告 | 总损耗 $62.1\text{ W}$：$P_{Trans}=37\%$，$P_{Lr}=31\%$，$P_{Do1\text{–}Do4}=19\%$，$P_{S1\text{–}S4}=13\%$（实测电流结合手册估算） | [pdf:p10 Sec. IV-G, Fig. 24] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文定位 / 视觉资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 元数据、宽范围 LLC 矛盾综述；Fig. 1 两级式 EV 充电机拓扑 | 核对题名、作者与两级式应用背景 |
| [pdf:p2] | Sec. I, Sec. II-A–B, Fig. 2 | 宽范围拓扑综述；Fig. 2 通用 $n$ 台矩阵变压器可重构 LLC 拓扑 | 核查通用矩阵架构及 Sec. II 标题原稿拼写（RAGNE） |
| [pdf:p3] | Sec. II-B–C, Figs. 3–6 | Fig. 3 双变压器拓扑；Figs. 4–5 HV 等效电路与模态路径；Fig. 6 HV 波形与假设 | 核对双变压器接线、$S_5$ 双向开关符号与 HV 路径 |
| [pdf:p4] | Sec. II-C–D, Eqs. (1)–(6), Figs. 7–9 | HV 时域方程 Eqs. (1)–(6)；Figs. 7–8 LV 等效电路与路径；Fig. 9 LV 波形 | 复核 HV 公式（含 Eq. (4) 中 $t-t_2$）与 LV 模态图 |
| [pdf:p5] | Sec. II-D, Sec. III-A, Eqs. (7)–(15), Fig. 10 | LV 时域方程 Eqs. (7)–(12)；Fig. 10 FHA 等效电路；增益 Eqs. (13)–(15) | 复核 FHA 增益与 LV 公式（含 Eqs. (10), (12) 印制细节） |
| [pdf:p6] | Sec. III-A–C, Eq. (16), Table I, Figs. 11–12 | Fig. 11 HV/LV 增益曲线；Table I（图像表）失配参数；Fig. 12 $300/400\text{ V}$ 失配均流仿真 | 必看页图：文本层缺 Table I，核对 $L_m$ 单位印作 $\text{mH}$ |
| [pdf:p7] | Sec. IV-A–B, Eqs. (17)–(20), Table II, Figs. 13–14 | 参数设计公式；Table II（图像表）样机完整参数；Figs. 13–14 传统 LLC 仿真波形 | 必看页图：文本层缺 Table II，核对器件型号与传统 LLC 基线 |
| [pdf:p8] | Sec. IV-B–D, Figs. 15–18 | Figs. 15–16 所提拓扑仿真；Fig. 17 样机照片；Fig. 18 $150\text{ V}$ 实测电流与 ZVS | 核对样机实物与 $150\text{ V}$ 示波器刻度 |
| [pdf:p9] | Sec. IV-D–F, Figs. 19–21 | Figs. 19–21 分别为 $200, 400, 500\text{ V}$ 满载实测电流与原边 $v_{ds}, v_{gs}$ ZVS 波形 | 核查各电压点电流对称性及 ZVS 开通细节 |
| [pdf:p10] | Sec. IV-F–G, Sec. V, Figs. 22–24, Refs. [1]–[13] | Fig. 22 HV↔LV 切换波形；Fig. 23 效率曲线；Fig. 24 损耗饼图；结论 | 核对切换瞬态、轻载效率口径差及 Fig. 24 饼图百分比 |
| [pdf:p11] | Refs. [14]–[29], Biographies | 参考文献 [14]–[29] 与作者简介 | 追溯关键引文（如 [26] 矩阵变压器、[27] 共用电感均流） |
