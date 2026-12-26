# Simulation of FACTS controllers using the MATLAB Power System Blockset and Hypersim real-time simulator

**作者**：Gilbert Sybille, Pierre Giroux
**出处**：IEEE PES Panel Session: Digital Simulation of FACTS and Custom-Power controllers (Winter Meeting, New York, pp. 488–491)
**年份**：2002
**DOI**：10.1109/pesw.2002.985048
**Zotero key**：6KHK2GNK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文为 Hydro-Québec IREQ 电力系统仿真实验室的 IEEE PES 专题报告，阐述用于 FACTS（柔性交流输电系统）与用户电力（custom power）控制器设计与实时测试的数字仿真工具链及多频段求解方法，以解决电力电子开关频繁动作带来的离线计算开销与实时闭环测试需求之间的矛盾 [pdf:p1–p2 Sec. 1–2]。

### 方法机制
1. **三工具协同设计闭环（PSB + RTW + Hypersim）**：离线阶段在 MATLAB/Simulink 与 Power System Blockset（PSB，采用状态变量法统一仿真电力系统与控制系统，内置 IGBT/GTO 桥、PLL、方波与 PWM 脉冲发生器等模块）中搭建简化电网与详细控制器；通过 MATLAB Real-Time Workshop（RTW）将 Simulink 控制器自动生成 C 代码并编译，接入 Hypersim（或 EMTP）平台；在 Hypersim（基于 EMTP 节点分析法，在 Origin 3000 SGI CC-NUMA 多处理器系统上自动任务映射实现离线或实时运行，并配备高速 I/O 接口用于实物控制器闭环测试）中完成详细电网与控制器的实时/离线验证，并将结果反馈至 PSB 端进行设计优化 [pdf:p1 Sec. 1, Fig. 1]。
2. **PSB 三级频段求解方法（按关注频率由低到高）**：
   - **相量求解法（Phasor solution method）**：面向 0.02–2 Hz 机电振荡与暂态稳定研究；发电机、原动机及调节器的低频模态用微分方程描述，电网与电压源换流器用基频代数方程及基频电压/电流源表示，步长取 1 个工频周期即可满足要求 [pdf:p2 Sec. 2]。
   - **平均模型法（Average modeling technique）**：面向 10 Hz 至数 kHz 的开关暂态与控网交互研究；全系统采用状态空间建模，当不关注电压源换流器产生的高次谐波时，用在一个开关周期内输出相同平均电压的简单电压源替代开关器件，避免高频开关触发状态空间矩阵频繁重算（文中举例：双 48 脉波三电平 GTO UPFC 每周期至少 72 次开关；1.8 kHz PWM 六开关两电平 IGBT 逆变器每周期多达 180 次开关），从而允许采用约 50 µs 量级的较大步长 [pdf:p2 Sec. 2]。
   - **详细模型法（Detailed modelling）**：逐一仿真全部开关器件，以减小步长换取最高精度；例如 2 kHz PWM 换流器采用理想开关与 2 µs 步长即可获得可接受的谐波精度；若需精确仿真开关损耗，则须使用类似 PSpice 的详细开关模型，步长低至 0.1 µs [pdf:p2 Sec. 2]。

### 精确边界条件
- **已验证范围**：全文仅展示两个 PSB 离线算例的波形结果——① 500 kV 双机 700 km 输电系统加装 200 Mvar SVC 的暂态稳定相量法仿真与 50 µs 离散详细模型耗时对比 [pdf:p2–p3 Sec. 3, Fig. 2–3]；② 25 kV 配电网 3 Mvar D-STATCOM 在电源电压阶跃下的平均模型与详细开关模型动态波形对比 [pdf:p3–p4 Sec. 4, Fig. 4–5]。作者同时陈述该工具链曾应用于 SVC、STATCOM、UPFC 及静态转换开关、D-STATCOM、DVR 的设计测试，且 IREQ 过往 20 年混合（模拟/数字）实时仿真器曾测试 SVC、HVDC、AEP Inez UPFC 与 NYPA Marcy CSC [pdf:p1 Sec. 1]。
- **显式前置条件**：相量法仅适用于忽略高次谐波与电磁暂态的低频机电振荡（0.02–2 Hz）；平均模型以高次谐波不重要为前提，仅保留控网交互与基波/中频动态；精确开关损耗仿真须依赖 PSpice 级器件模型与 0.1 µs 步长 [pdf:p2 Sec. 2]。
- **本文未涵盖或未报告**：全文未给出任何 Hypersim 实时闭环测试的实测波形、实时步长、处理器核数占用或 I/O 延迟数据；未报告 RTW 生成 C 代码的执行时间或资源开销；D-STATCOM 算例未给出平均模型与详细模型的具体 CPU 耗时数值及定量误差指标（仅以波形目视无明显差异定性说明）[pdf:p1–p4]；未列出参考文献表 [pdf:p4]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与数值关系
本文为工程应用报告，正文中未给出编号数学公式 [pdf:p1–p4]。涉及的关键离散步长与谐波频率关系如下：
- D-STATCOM 详细模型框图标注离散步长 $T_s = 1 \div 60 \div 360 \div 8 = 5.787\times 10^{-6}\text{ s}$（约 $5.8\ \mu\text{s}$），其 8 倍步长为 $46.3\ \mu\text{s}$ [pdf:p3 Fig. 4] [pdf:p4 Sec. 4]。
- 双 IGBT 桥 PWM 逆变器调制频率为 $1.68\text{ kHz}$，双桥结构使首组特征谐波位于 $3.36\text{ kHz}$ 附近 [pdf:p3 Sec. 4]。

### 实验配置
1. **算例一（500 kV 双机输电系统 + SVC，相量法 vs. 离散详细模型）**：两座等效水电站 M1（1000 MVA，Pref1 = 0.9526，经 1000 MVA、13.8 kV 升 500 kV 变压器接入）与 M2（5000 MVA，Pref2 = 0.8110，经 5000 MVA、13.8 kV 升 500 kV 变压器接入），均含详细水轮机、调速器、励磁电压调节器与 PSS；两条 350 km（共 700 km）500 kV 输电线 L1、L2 互联，中点母线 B2 挂 200 Mvar SVC，M2 侧挂 5000 MW 负荷；在 M1 侧线路端施加 6 周期故障，仿真时长 5 s，运行硬件为 Pentium III 500 MHz [pdf:p2 Sec. 3, Fig. 2]。
   - *原稿口径微差注记*：Sec. 3 正文与 Fig. 3 标题均写明故障类型为三相故障（3-phase, 6-cycle fault），但 Fig. 2 框图内 Fault Breaker 图标文本显示为 `Fault A-G` [pdf:p2 Sec. 3, Fig. 2] [pdf:p3 Fig. 3]。
2. **算例二（25 kV 配电网 + 3 Mvar D-STATCOM，平均模型 vs. 详细开关模型）**：25 kV、100 MVA 等效系统经 21 km 馈线（B1 至 B2，B2 挂 3 MW、0.2 Mvar 负荷）及 2 km 馈线至母线 B3，再经变压器 Tr1 接 600 V 母线 B4（挂 1 MW 星形负荷与可变负荷）；B3 挂 ±3 Mvar D-STATCOM，含 25 kV 变 2.5 kV 耦合变压器、双 IGBT 桥 PWM 逆变器（调制频率 1.68 kHz）、滤波组（Bridge 1 输出串联 800 µH 电感，耦合变压器副边接 100 µF 电容串联电阻，60 Hz 品质因数 Q = 40）、10000 µF 直流母线电容、B3 电压调节器与抗混叠滤波器；激励为 25 kV 等效电源电压阶跃，观测时间窗 0.18–0.23 s [pdf:p3–p4 Sec. 4, Fig. 4–5]。
   - *原稿口径微差注记*：p4 正文将 5.8 µs 步长归于平均模型，并将放大 8 倍的步长（原文印作 `46.3 or µs`）归于含全部 IGBT 开关的详细模型 [pdf:p4 Sec. 4]；而 p2 Sec. 2 明确指出平均模型采用约 50 µs 较大步长、详细模型须减小步长 [pdf:p2 Sec. 2]，且 p3 Fig. 4 含双 IGBT 桥的详细模型框图标注 `Ts=5.787e-006`（约 5.8 µs）[pdf:p3 Fig. 4]。两处表述与 p4 文字存在步长归属倒置及印刷笔误。

### 核心量化表

| 评估维度 / 方法 | 适用频段 / 典型开关规模 | 步长设置 | 测试平台与算例条件 | 核心结果 / 加速比 | 证据定位 |
|---|---|---|---|---|---|
| PSB 相量求解法 | 0.02–2 Hz 机电振荡 | 变步长，最大 1 周期 | Pentium III 500 MHz，500 kV 双机（无 SVC），仿真 5 s | 耗时 10 s，较离散详细模型加速 22 倍；加装 200 Mvar SVC 后故障下恢复稳定 | [pdf:p2 Sec. 2–3] [pdf:p3 Fig. 3] |
| PSB 离散详细模型（算例一基线） | 电磁暂态对比基线 | 固定 50 µs | 同上（无 SVC，5 s） | 耗时 218 s；无 SVC 时系统失步 | [pdf:p2 Sec. 3] [pdf:p3 Fig. 3] |
| PSB 平均模型法（通用指标） | 10 Hz 至数 kHz；如 UPFC ≥72 次/周期、1.8 kHz IGBT 达 180 次/周期 | 约 50 µs 量级 | 以开关周期平均电压源替代开关器件 | 避免状态空间矩阵随开关频繁重算，大幅提速 | [pdf:p2 Sec. 2] |
| PSB 详细开关模型（通用指标） | 含开关谐波（2 kHz PWM）或开关损耗（PSpice 级） | 理想开关 2 µs；损耗模型低至 0.1 µs | 全开关器件建模 | 精度最高但步长开销大 | [pdf:p2 Sec. 2] |
| D-STATCOM 平均 vs. 详细对比 | 25 kV 配网，双桥 1.68 kHz PWM（首谐波 ~3.36 kHz） | 5.8 µs 与 46.3 µs（步长比 8 倍，归属见上方注记） | 电源电压阶跃，0.18–0.23 s 观测窗 | Iq、Vdc、Ia STAT 波形无明显差异，Va Inv 展示 PWM 斩波与平均包络叠加；具体耗时与数值误差原文未报告 | [pdf:p3–p4 Sec. 4, Fig. 4–5] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 印刷页码 | 章节与图表资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 488 | 标题、作者、Sec. 1、Fig. 1、Sec. 2 开头 | 会议专题身份、IREQ 混合与数字工具链（PSB、RTW、Hypersim on Origin 3000 SGI）及 Fig. 1 离线-实时协同闭环框图 | 核对论文会议出处、PSB-RTW-Hypersim 闭环架构与工程应用对象清单 |
| [pdf:p2] | 489 | Sec. 2 续、Sec. 3、Fig. 2 | 三种求解方法频段与步长界定；500 kV 双机 + 200 Mvar SVC 的 PSB 框图（Fig. 2）及 10 s vs. 218 s（22X）耗时对比 | 核对三级建模方法边界、双机系统参数及 Fig. 2 故障图标（Fault A-G）与正文三相故障差异 |
| [pdf:p3] | 490 | Fig. 3、Sec. 4、Fig. 4 | 双机有无 SVC 的 4 轨暂态波形（Fig. 3：功角差、转速、SVC 母线电压与电纳）；25 kV 配网 3 Mvar D-STATCOM 参数与 PSB 详细框图（Fig. 4，含 Ts=5.787e-006） | 核对 SVC 稳态/失步波形走势、D-STATCOM 双桥滤波参数及详细模型实际步长标注 |
| [pdf:p4] | 491 | Sec. 4 续、Fig. 5、Sec. 5 | D-STATCOM 电源电压阶跃下平均与详细模型 4 轨对比波形（Fig. 5：Iq、Vdc、Ia STAT、Va Inv）及结论 | 核对 Fig. 5 波形重合度、PWM 斩波叠加平均电压细节及 p4 正文步长归属倒置原文 |
