# Computational Efficiency–Accuracy Trade-Offs in EMT Modeling of ANPC Converters: Comparative Study and Real-Time HIL Validation

**作者**：Xinrong Yan, Zhijun Li, Jiajun Ding, Ping Zhang, Jia Huang, Qing Wei, Zhitong Yu
**出处**：Energies, vol. 18, no. 19, 5173 (MDPI)
**年份**：2025
**DOI**：10.3390/en18195173
**Zotero key**：WNESRKY6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：18 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向新能源并网三电平 ANPC 变流器 EMT 仿真效率—精度权衡，在同一三相算例下对比传统迭代法（IM）与开关状态预测法（SPM）、伴随离散电路（ADC）、时间平均法（TAM）开关函数模型，并遴选模型开展实物控制器 HIL 验证 `[pdf:p1–p2 Sec. 1]`。
- **方法机制**：
  - **ANPC 换流**：每相 6 组反并联 IGBT/二极管（T1–T6、D1–D6），用两只主动管替 NPC 钳位二极管；按调制分短换流（T2/T3 基频、余管高频）与长换流（T2/T3 高频、余管基频），含 P/O1/O2/N 四态 `[pdf:p2–p4 Fig. 1–2, Table 1–2]`。
  - **SPM**：基于二值电阻等效，先对每组开关建三状态机（0 关断、1 二极管通、2 IGBT 通），再按 $I_{ac},V_{out}$ 四象限极性预判同步开关连锁事件，单步直解稳定开关组合，消除 IM 步内迭代 `[pdf:p4–p6 Fig. 3–4]`。
  - **ADC**：导通等效小电感 $L_{SW}$，关断等效小电容 $C_{SW}$ 串阻尼电阻 $R_{SW}$，以后向欧拉法构建通/断恒导纳诺顿等效以免频繁 LU 分解；作者指出后向欧拉需亚微秒步长、人工 $L/C$ 易致虚拟振荡、阻尼与导纳耦合难调参 `[pdf:p6–p8 Fig. 5–7]`。
  - **TAM 开关函数**：按交直流外特性建受控源等效以减维，并在单步长 $\Delta t$ 内积分开关信号求占空比 $D(k\Delta t)$，缓解 PWM 与步长不同步时序误差；HIL 侧由接口设备内嵌积分器在线平均 `[pdf:p8–p10 Fig. 8–10]` `[pdf:p14–p15]`。
- **精确边界条件**：
  - **已验证范围**：单台三相 ANPC 并网系统离线对比（2 µs 步长，稳态及 $t=2$ s 单相短路暂态） `[pdf:p10–p13 Sec. 3]`；仅部署 TAM 的 CPU 单核实时 HIL 测试（5 µs 步长，对称/不对称各 2 组故障） `[pdf:p14–p16 Sec. 4]`。
  - **显式前置条件**：SPM 依赖 ANPC 四象限换流逻辑；ADC 受恒导纳匹配与小步长约束（离线对比统取 2 µs）；TAM 面向不关注开关纹波的系统级与 HIL 仿真，需高频 PWM 采样积分接口（10 ns 采样、5 µs 平均） `[pdf:p5–p7]` `[pdf:p11–p12]` `[pdf:p14–p15]`。
  - **未涵盖或未报告**：离线 10 s 耗时测试主机硬件与软件版本未单列；PI 参数、电压给定、额定功率、故障阻抗与切除时刻、物理控制器型号与闭环延迟均未报告；Table 3 直流 700 V 与 7.875×10⁻³ F 未明示总母线或单半桥口径；Table 4 误差未分列电压/电流项及过零点阈值；SPM/ADC 未上 HIL，HIL 无定量误差；弱电网阻抗稳定性及大电网扰动列为未来工作 `[pdf:p10–p16]`。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 节点方程：$v=Y^{-1}i$ `[pdf:p4 Eq. (1)]`。
  - ADC 导通诺顿等效：$i_{SW}(t)=(\Delta t/L_{SW})u_{SW}(t)+i_{SW}(t-\Delta t)$，$Y_L=\Delta t/L_{SW}$，$i_{hL}(t-\Delta t)=-i_{SW}(t-\Delta t)$ `[pdf:p7 Eq. (2)–(3)]`。
  - ADC 关断与恒导纳：$u_{SW}(t)-i_{SW}(t)R_{SW}=u_{SW}(t-\Delta t)+(\Delta t/C_{SW})i_{SW}(t)-i_{SW}(t-\Delta t)R_{SW}$，$Y_C=C_{SW}/(\Delta t+C_{SW}R_{SW})$，$i_{hC}(t-\Delta t)=Y_C[u_{SW}(t-\Delta t)-R_{SW}i_{SW}(t-\Delta t)]$，$Y_{SW}=Y_L=Y_C$（按 [24] 取 $Y_{SW}=0.15$，分项值未报） `[pdf:p7 Eq. (4)–(6)]` `[pdf:p11]`。
  - 开关函数：$V_a=U_{dcp}S_1S_2-U_{dcn}S_3S_4$（B/C 相为 $S_7S_8,S_9S_{10}$ 与 $S_{13}S_{14},S_{15}S_{16}$）；$I_p=S_1S_2I_a+S_7S_8I_b+S_{13}S_{14}I_c$，$I_n=S_3S_4I_a+S_9S_{10}I_b+S_{15}S_{16}I_c$，$I_o=I_a+I_b+I_c-I_p-I_n$（正文称 S1–S18 为开关信号，式中未显式含钳位管 S5/S6/S11/S12/S17/S18） `[pdf:p8–p9 Eq. (7)]`。
  - TAM 与误差：$D(k\Delta t)=\frac{1}{\Delta t}\int_{(k-1)\Delta t}^{k\Delta t}S(t)dt$；最大相对误差 $\max(|X_{model}-X_{IM}|/|X_{IM}|)$（1 s 窗，瞬时电压或电流） `[pdf:p10 Eq. (8)]` `[pdf:p13 Table 4]`。
- **实验配置**：
  - **离线算例** `[pdf:p10–p13 Table 3, Fig. 11–13]`：AC 电网 RMS 400 V / 50 Hz，Lg=2.286×10⁻⁴ H，Rg=1.436×10⁻² Ω，Lf=6.8×10⁻⁵ H，Δ 接 Cf=2.232×10⁻⁴ F；DC 700 V，Cdc=7.875×10⁻³ F。控制含 PLL、双闭环 PI（带 ωCf/ωLf 解耦）与题注称 SVPWM（Fig. 13 示 refa 与 0 比得基频 S2/S3、双层载波得 S1/S4 及与门得 S5/S6，对应短换流），开关频率 3300 Hz；统一 2 µs 步长、10 s 时长。
  - **实时 HIL** `[pdf:p14–p15 Fig. 16–17]`：CloudPSS ProRT（AMD Ryzen 7000 CPU 单核运行 CloudPSS EMT v4.5，7K325T FPGA 仅通信）经 SFP/Aurora 接 CloudPSS I/O Signal Hub（D/A + PWM 时间平均积分）硬线连实物控制器；仅部署 TAM，步长 5 µs，平均周期 5 µs，积分采样 10 ns。
- **核心量化表**：

| 模型 | 稳态误差 | 暂态误差 | 10 s 耗时 | 加速比 | 口径注记（2 µs 离线 `[pdf:p13 Table 4]`） |
| --- | --- | --- | --- | --- | --- |
| IM（基准） | / | / | 28.92 s | / | 二值电阻迭代模型 `[pdf:p11]` |
| SPM | 0.0047% | 0.0179% | 6.99 s | 4.14 | 摘要/结论圆整写 ≤0.005% / ≤0.018% `[pdf:p1]` `[pdf:p16]` |
| ADC | 3.36% | 13.39% | 4.96 s | 5.83 | YSW=0.15；人工 L/C 致畸变与波动 `[pdf:p11–p13]` |
| TAM | 2.42% | 2.62% | 4.52 s | 6.40 | 摘要/正文/结论亦写 6.4× / 6.4:1；用于 HIL `[pdf:p1]` `[pdf:p16]` |

- **HIL 验证（TAM，5 µs）**：对称电压跌至 20%（625 ms）与 50%（1214 ms） `[pdf:p15 Fig. 18]`，A 相（180 ms）与 AB 相间（180 ms）接地短路 `[pdf:p15–p16 Fig. 19]`；4 工况均不脱网且故障清除后恢复至故障前状态。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 | 内容摘要与直看场景 |
| --- | --- | --- |
| `[pdf:p1]` | 首页、Abstract | 题名、作者、DOI 与摘要指标；核对题录与圆整口径 |
| `[pdf:p2]` | Sec. 1–2.1 | ANPC/EMT/HIL 综述与章节结构 |
| `[pdf:p3]` | Fig. 1、Table 1–2 | 单相 ANPC 拓扑、短/长换流开关表；核对管号与四态 |
| `[pdf:p4]` | Fig. 2、Eq. (1) | 四象限换流路径彩图与节点方程 |
| `[pdf:p5]` | Fig. 3–4 | 三状态机与同步开关判定图；查 SPM 逻辑 |
| `[pdf:p6]` | Fig. 5–6、Sec. 2.3 | ADC L/C/R 等效与诺顿电路；核对 ih 方向 |
| `[pdf:p7]` | Eq. (2)–(6) | 后向欧拉推导 ADC 诺顿式、恒导纳约束与局限 |
| `[pdf:p8]` | Fig. 7–8 | 单相 ADC 诺顿拓扑与三相 18 管拓扑；核对 S1–S18 |
| `[pdf:p9]` | Eq. (7)、Fig. 9–10 | 开关函数、受控源电路与 TAM 原理；查钳位管省略 |
| `[pdf:p10]` | Eq. (8)、Fig. 11、Table 3 | TAM 积分式、主电路与参数；核对 Δ 接 Cf 与双直流源 |
| `[pdf:p11]` | Fig. 12–13、Sec. 3.2–3.3 | 双闭环控制、A 相调制逻辑（3300 Hz）与 2 µs/YSW 设定 |
| `[pdf:p12]` | Fig. 14 | 4 模型稳态电压/电流波形及放大窗；观 ADC 畸变 |
| `[pdf:p13]` | Fig. 15、Table 4 | t=2 s 单相短路暂态波形与主量化表；查误差脚注 |
| `[pdf:p14]` | Fig. 16–17、Sec. 4.1 | HIL 实拍、SFP/Aurora 框图；核实 CPU 单核与 FPGA 分工 |
| `[pdf:p15]` | Fig. 18、Sec. 4.1–4.2 | HIL 5 µs/10 ns 参数及对称跌落 20%/50% 波形 |
| `[pdf:p16]` | Fig. 19、Sec. 5 | A/AB 接地短路（180 ms）HIL 波形与结论口径 |
| `[pdf:p17]` | Funding、Abbr.、Ref. [1–8] | 资助编号、COI、缩略语表与文献 [1–8] |
| `[pdf:p18]` | References [9–25] | 文献 [9–25]（含 SPM [13]、ADC [17, 24]、TAM [23]、CloudPSS [25]） |
