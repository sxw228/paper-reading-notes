# Definition and Classification of Power System Stability – Revisited & Extended

**作者**：N. Hatziargyriou, J. V. Milanović, C. Rahmann, V. Ajjarapu, C. Cañizares, I. Erlich, D. Hill, I. Hiskens, I. Kamwa, B. Pal, P. Pourbeik, J. J. Sanchez-Gasca, A. Stanković, T. Van Cutsem, V. Vittal, C. Vournas
**出处**：IEEE Transactions on Power Systems（Accepted / Early Access 版，PDF 页眉印载 DOI 10.1109/TPWRS.2020.3041774，未印卷期与页码，CC BY 4.0）
**年份**：2020
**DOI**：10.1109/TPWRS.2020.3041774
**Zotero key**：NXQT6MI2

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

本文总结 2016 年成立的 IEEE PES 专项工作组（Task Force）核心成果及 2020 年 5 月技术报告 PES-TR77 [pdf:p1 Abstract] [pdf:p10 Ref. 3]，在 2004 年 IEEE/CIGRE 经典电力系统稳定性定义与分类 [pdf:p10 Ref. 1] 基础上，纳入高比例变流器接口电源（CIG）、电力电子负荷及 HVDC/FACTS 带来的快速电磁暂态动态，提出修订与扩展后的稳定性分类体系 [pdf:p1–p2 Sec. I-A–B]。

**时间尺度扩展与建模边界**：CIG 控制时间尺度涵盖微秒至数毫秒，跨越波过程与电磁暂态 [pdf:p1–p2 Sec. I-B, Fig. 1]。本文聚焦“电磁（electromagnetic）”与“机电（electromechanical，分短期/长期）”两大时间尺度：传统 50/60 Hz 准稳态相量近似适用于原有三类机电稳定性（及可能的慢交互变流器主导稳定性），但不直接适用于电磁暂态、快交互变流器主导稳定性与电气谐振稳定性 [pdf:p2 Sec. I-B] [pdf:p4 Sec. IV-A]。明确排除范围包括：(i) 配网侧分布式电源对输电网的影响（见 PES-TR22）；(ii) 控制参数误设导致的局部失稳；(iii) 无需建模电网即可表征的孤立控制环失稳；(iv) 微电网稳定性（见 PES-TR66）；(v) 机电与电磁波传播现象 [pdf:p2 Sec. I-C]。

**定义延续与混杂系统扩展**：2004 年电力系统稳定性正式定义保持不变（给定初始运行条件下受物理扰动后恢复平衡、主要变量有界且系统整体保持完整），单台远端 CIG 失稳而未引发主网连锁失稳时仍适用该定义 [pdf:p3 Sec. III-A–C]。针对含逆变器开关与保护动作的混杂动态系统，补充了混杂 Lyapunov 稳定性条件（离散事件发生时 Lyapunov 函数须非增），并区分数值建模伪影（如非抗饱和滞后环节导致的 deadlock / 无限 Zeno 切换）与实际物理抖振（chattering）[pdf:p3 Sec. III-D]。

**五大分类体系**：分类依据系统内在物理动态时间常数，而非诱发扰动或故障场景 [pdf:p9 Sec. V]。在保留功角、电压、频率三类原有定义（补充 CIG 影响）的基础上，新增“谐振稳定性（Resonance stability）”与“变流器主导稳定性（Converter-driven stability）”两类 [pdf:p3–p5 Sec. IV-A, Table 1, Fig. 2]：
1. **功角稳定性（暂态 / 小扰动）**：CIG 替代同步机降低总惯量、改变联络线潮流与机电模式并置换 PSS，但现有研究对其影响利弊尚无普适共识 [pdf:p4–p5 Sec. IV-B1]。
2. **电压稳定性（大/小扰动；短期/长期）**：短期（数秒级）含感应电机堵转及弱电网下 LCC-HVDC 换流站电压失稳（$\le 1\ \text{s}$，VSC-HVDC 可拓宽弱网运行极限）；长期（数分钟级）含分接头、限流器及轻载容性网络过电压失稳 [pdf:p5–p6 Sec. IV-B2]。
3. **频率稳定性（短期/长期）**：CIG 无固有惯量且预留一次调频备用存在弃风弃光经济代价，但 PV/BESS 电子响应快、调差可更小，风电可提供惯量型快速调频 [pdf:p6–p7 Sec. IV-B3]。
4. **谐振稳定性（扭振 / 电气）**：扭振含串补轴系 SSR 及 HVDC/SVC/STATCOM/PSS 引发的装置相关次同步振荡（DDSSO，亦可改善阻尼）；电气谐振为串补电容与直连感应电机等效电抗间的纯电气自激（IGE），DFIG 变流器控制引入主导负等效电阻即文献所称 SSCI（2009 年 ERCOT 与明尼苏达 Xcel 电网实测）[pdf:p7–p8 Sec. IV-B4]。
5. **变流器主导稳定性（快交互 / 慢交互）**：快交互（典型数十至数百 Hz 乃至 kHz 级）源于内环电流控制、LCL 滤波器、多机并联谐振或 VSC-HVDC 宽频交互；慢交互（典型 $<10\ \text{Hz}$）源于外环功率/电压控制与 PLL 同弱网及慢动态元件交互，含弱网 PLL 负导纳失步及功率传输/电流限幅失稳 [pdf:p8–p9 Sec. IV-B5]。

**验证范围与未报告项**：本文为概念与分类工作组综述，不含数学公式推导、仿真算例或硬件实验验证；仅在 Sec. IV-C 概括指出机电尺度采用正序暂态/小扰动商业软件，快时间尺度需采用电磁–机电联合仿真（co-simulation）[pdf:p9 Sec. IV-C]。

## 2. 关键公式、实验配置与核心量化表

本文无编号公式及原始实验平台；以下汇总文中明确给出的定量参数边界、时间尺度与实网事故频率，以及原文 Table 1 分类对照。

**文中明确报告的量化参数与实网记录**：
- CIG 短路电流贡献：全变流器型资源通常为 $0$（近端三相金属性短路闭锁）至 $1.5\ \text{p.u.}$；双馈（Type-3 DFIG）因定子直连电网可提供更大短路电流 [pdf:p2 Sec. II-B]。
- 弱电网振荡典型短路比阈值：$\text{SCR}<1.5\text{–}2$（原文多处提及 $\text{SCR}<2$ 为弱网振荡风险区）[pdf:p3 Sec. II-B] [pdf:p9 Sec. IV-B5.2]。
- CIG 频率范围：开关频率典型为 kHz 级；上层控制环带宽典型为 $1\text{–}10\ \text{Hz}$ [pdf:p3 Sec. II-B]。
- 频率响应三阶段时间尺度（Fig. 3，引自 [32]）：$0\ \text{s}$ 扰动后由系统惯量决定初始下降斜率，典型 $5\text{–}10\ \text{s}$ 到达最低点；一次调频典型 $20\text{–}30\ \text{s}$；AGC 恢复典型 $5\text{–}10\ \text{min}$；引述 WWSIS 建议 2/3 停机与 1/3 减载调度以缓解惯量下降 [pdf:p7 Sec. IV-B3, Fig. 3]。
- 实网/文献典型振荡频段：大规模风电经 VSC-HVDC 并网高频振荡 $500\ \text{Hz}\text{–}2\ \text{kHz}$ [pdf:p8 Sec. IV-B5.1]；中国南方电网 STATCOM 与弱交直流系统交互振荡 $2.5\ \text{Hz}$ 与 $97.5\ \text{Hz}$ [pdf:p8 Sec. IV-B5.1]；中国新疆直驱永磁风电（PMG）与弱交流网自 2014 年起持续振荡 $20\text{–}40\ \text{Hz}$ [pdf:p9 Sec. IV-B5.2]。

**表 A：扩展后的电力系统稳定性分类总览（核自原文 Table 1 与 Fig. 2）** [pdf:p4 Table 1] [pdf:p5 Fig. 2]

| 稳定性大类 | 子类细分 | 相对 2004 版 [1] 的修订与补充 |
| :--- | :--- | :--- |
| 功角稳定性 | 暂态、小扰动 | 定义不变；突出 CIG 对两类子问题的影响 |
| 电压稳定性 | 大/小扰动；短期、长期 | 定义不变；补充 HVDC 链路对短期电压稳定性的影响 |
| 频率稳定性 | 短期、长期 | 定义不变；补充 CIG 对频率动态的影响及控频潜力 |
| 谐振稳定性 | 电气、扭振 | 新增类别；含 HVDC/FACTS 对扭振及 DFIG 控制对电气谐振（IGE/SSCI）影响 |
| 变流器主导稳定性 | 快交互、慢交互 | 新增类别；区分电力电子控制与快/慢响应系统元件的动态交互 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 定位与内容 | 回查触发条件 |
| :--- | :--- | :--- |
| [pdf:p1 Abstract, Sec. I-A] | 论文首页、16 位作者、摘要、缩略语表 | 核实 Early Access 标头、DOI、缩略语定义及 2016 Task Force 背景 |
| [pdf:p2 Sec. I-B–II-B, Fig. 1] | 时间尺度图（Fig. 1）、范围排除与 CIG 特性 | 核实波/电磁/机电/热力时间尺度分布、四项排除边界及短路电流 $0\text{–}1.5\ \text{p.u.}$ |
| [pdf:p3 Sec. II-B–IV-A] | 弱网 SCR 阈值、正式定义、混杂系统稳定 | 核实 $\text{SCR}=1.5\text{–}2$、2004 原文定义及混杂 Lyapunov/Zeno 讨论 |
| [pdf:p4 Sec. IV-A–B1.1, Table 1] | 稳定性类别对照表（Table 1）与功角定义 | 核实准稳态相量适用边界、Table 1 逐项描述及同步/阻尼转矩机理 |
| [pdf:p5 Fig. 2, Sec. IV-B1.2–B2.2] | 稳定性分类树状图（Fig. 2）与 CIG 功角影响 | 核实五大类及全部子类层级结构、CIG 四条功角影响机理与电压稳定定义 |
| [pdf:p6 Sec. IV-B2.2–B3] | 短期/长期电压稳定（含 HVDC）与频率稳定 | 核实感应电机堵转、LCC/VSC-HVDC 电压稳定、过电压失稳与 CIG 调频 |
| [pdf:p7 Fig. 3, Sec. IV-B3–B4.2] | 频率响应示意图（Fig. 3）与谐振稳定性 | 核实惯量/一次调频/AGC 时间窗、WWSIS 2/3–1/3 策略及 SSR/DDSSO/IGE 定义 |
| [pdf:p8 Sec. IV-B4.2–B5.2] | SSCI 实网案例与快交互变流器主导稳定 | 核实 ERCOT 2009、Xcel 事故及 $500\ \text{Hz}\text{–}2\ \text{kHz}$、$2.5/97.5\ \text{Hz}$ 案例 |
| [pdf:p9 Sec. IV-B5.2–V] | 慢交互稳定、分析工具（Sec. IV-C）与结论 | 核实新疆 $20\text{–}40\ \text{Hz}$ 案例、弱网 PLL 负导纳、联合仿真说明及分类原则 |
| [pdf:p10 Refs 1–41] | 参考文献 [1]–[41] | 追溯 [1] 2004 定义、[3] PES-TR77、[4] TR22、[5] TR66、[15] TR68、[32] TR1 等 |
| [pdf:p11 Refs 42–83] | 参考文献 [42]–[83] | 追溯 [44]–[69] SSR/SSCI、[71] Wang & Blaabjerg (2019) 谐波稳定综述等 |
| [pdf:p12 Refs 84–98] | 参考文献 [84]–[98] | 追溯 [85] 南网 STATCOM、[86]–[91] 弱网低频振荡/新疆 PMG、[95] PLL 导纳等 |
