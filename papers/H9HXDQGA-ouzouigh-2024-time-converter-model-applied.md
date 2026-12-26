# A New Time-Based Converter Model Applied to Converter Automated Design

**作者**：Meriem Ouzouigh, Timothé Delaforge, Vinicius Kremer, Alain Lacarnoy, Jean-Luc Schanen
**出处**：2024 IEEE Design Methodologies Conference (DMC)
**年份**：2024
**DOI**：10.1109/dmc62632.2024.10812144
**Zotero key**：H9HXDQGA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向直接原型制作的变换器自动化设计中，连续解析模型依赖虚拟器件需繁复后处理；离散商用器件解析模型在多拓扑/控制律下推导繁琐；电路仿真器（PSpice、PSIM）耦合优化存在暂态耗时、多软件联动与无效点不收敛问题 [pdf:p1 Sec. I]。本文在 MATLAB 中提出半解析时域模型，基于商用器件库构建自动化设计工具，并以带正弦滤波器的三电平复用逆变器（SNPC）完成 PLECS 对标、15 kW 样机实测与三目标优化 [pdf:p1 Abstract] [pdf:p2 Sec. II.A] [pdf:p4 Sec. III.D]。

### 方法机制
1. **LF/HF 时域波形重构**：将电压电流拆为负载决定的低频分量（LF）与 PWM 调制产生的高频分量（HF）[pdf:p2 Fig. 1]。由负载规格计及电感低频压降得参考电压，经 SVM 生成 PWM 与输出相电压，去共模得差模与电感高频电压，再结合磁芯 $B(H)$ 饱和特性、匝数 $N$ 与磁芯参数（或线性电感假设）数值积分求高频电感电流，叠加 LF 电流导出电容、半导体与负载电流；微积分均在 MATLAB 中数值完成 [pdf:p2 Sec. II.A]。
2. **半导体动态电热模型**：基于手册半桥 ODE 开关模型 [13] 离线标定各器件在不同电流、电压和温度下的开关损耗并存为 LUT [pdf:p3 Sec. III.A]。运行时按高频周期遍历，结合 $R_{dson}$ 导通损耗与查表开关损耗，再求解手册瞬态热阻拟合的 4 支路 Cauer 热网络 ODE，得工频周期结温演化、最高结温与温升脉动 [pdf:p3 Fig. 5]。
3. **无源器件模型**：电感限定标准环形磁芯，磁芯损耗经磁通密度波形与 iGSE 计算，绕组损耗对电流 FFT 后用 Dowell 模型计算 [14]，以磁芯损耗密度与电流密度施加约束 [pdf:p3 Sec. III.B]；目录电容按波形与 ESR 算损耗，并校验电流谐波低于手册电流-频率曲线 [pdf:p3–p4 Sec. III.C]。
4. **模块化优化框架**：独立 MATLAB 函数块对接绿色拓扑核心块、3 类蓝色损耗块与商用器件库 [pdf:p4 Fig. 6]。采用网格精英多目标遗传算法（Grid Elitist MOGA [6]）以成本、损耗、体积求取可行 BOM 的 Pareto 前沿，并用 $T_{ah}$ 最高结温与温升脉动色标辅助选型 [pdf:p5 Fig. 8–10]。

### 精确边界条件
- **已验证范围**：单类拓扑——带 $L_f$-$C_f$ 正弦滤波器的三电平复用（SNPC）逆变器（6 开关 $T_{ph}, T_{pl}, T_{nh}, T_{nl}, T_{ah}, T_{al}$）[pdf:p2 Fig. 2]；含 PLECS 稳态电感电流对比 [pdf:p3 Fig. 4]、15 kW 样机单工况实测 [pdf:p4 Table I]及 15 kW 三目标优化 [pdf:p5 Fig. 8–10]。
- **显式前置条件**：假定可行设计与有效闭环控制（平衡正弦输出、母线稳压、中线无电流），优化中以纹波与电感压降约束维持 [pdf:p3 Sec. II.B]；不含散热器模型，假定热界面材料（TIM）均匀恒温 80 °C [pdf:p3 Sec. III.A]；电感限环形磁芯 [pdf:p3 Sec. III.B]，器件并联上限 6 [pdf:p4 Sec. IV.B]。
- **本文未涵盖或未报告**：未报模型/LUT/优化耗时、相对电路仿真器加速比及 GA 种群/代数 [pdf:p1 Sec. I] [pdf:p5 Sec. IV.C]；未给 Fig. 4 波形量化误差与 $f_{sw}$ [pdf:p3 Sec. II.B]；未披露样机器件型号、滤波参数、测损仪器、分项分离法及多工况实测 [pdf:p4 Sec. III.D]；Fig. 6 含 `Heatsink` 与 `Drivers` 块，但正文无散热器热模型，未报驱动库条目与驱动损耗 [pdf:p3 Sec. III.A] [pdf:p4 Fig. 6]；Fig. 8–10 三轴为相对单位，未给基准与代表性 BOM [pdf:p5 Fig. 8–10]；无第二种拓扑验证 [pdf:p6 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
正文无编号方程，波形微积分由 MATLAB 数值完成 [pdf:p2 Sec. II.A]。唯一显式公式见 Fig. 5(a) 双层（低频/高频）电热循环框图 [pdf:p3 Fig. 5(a)]：
- 电流片段：$i_{t(HF,k)} = i_{switch}(t_{HF,k} - t_{HF,k+1})$ [pdf:p3 Fig. 5(a)]
- 导通与开关损耗：
  $$P_{cond,HF,k+1} = i_{t(HF,k)}{}^{2} R_{dson}(i_{t(HF,k)}, v_g, T_{HF,k})$$
  $$P_{sw,HF,k+1} = \frac{1}{t_{HF}}(E_{on}(i_{t(HF,k)}, v_{ds}, T_{HF,k}) + E_{off}(i_{t(HF,k)}, v_{ds}, T_{HF,k}))$$
- 4 支路 Cauer 热网络更新：$T_{HF,1:k+1} = \text{Solve ODE}$ [pdf:p3 Fig. 5(a)]。

### 实验与仿真配置
- **波形与 PLECS 对标**：Fig. 3 工况 $P=15$ kW、$\text{PF}=1$、$V_{rms}=230$ V、$V_{DC}=750$ V [pdf:p2 Fig. 3]；Fig. 4 对比 0–0.02 s 与 6.00–6.08 ms 稳态电感电流（未注 $f_{sw}$）[pdf:p3 Fig. 4]。
- **15 kW 样机实测**：$V_{DC}=750$ V、$V_{load}=230$ Vrms、$\cos(\phi)=1$、$f_{sw}=70$ kHz，同配置同器件比对 [pdf:p4 Sec. III.D]。
- **优化变量与器件库**：$f_{sw}\in[10,100]$ kHz、多控制策略 [9]、器件选型与串并联数（并联 $\le 6$），复用桥臂不同应力开关独立选型 [pdf:p4 Sec. IV.B]。器件库：32 款 SiC/GaN 半导体、21 种复合合金磁材、200+ 种 Cu/Al 线材（利兹/实心）、17 款电解 + 20 款薄膜电容及标准环形磁芯列表（未报条数）[pdf:p4–p5 Sec. IV.B]。

### 核心量化表

**表 A：15 kW 样机实测与模型对比（Table I）[pdf:p4 Table I]**

| 指标（原表 Entity） | 实验值 | 模型值 | 原表误差 | 口径注记 |
| --- | --- | --- | --- | --- |
| Converter efficiency | 98.5% | 98.77% | 0.27 % | 百分点绝对差 0.27 |
| Inductor losses | 13 W | 14.8 W | 13 % | 实验分母 13.85%，模型分母 12.16% |
| Semiconuctor losses（原拼写） | 120 W | 124 W | 3.33 % | $(124-120)/120=3.33\%$ |

**表 B：优化约束与设计规范（Table II–III）[pdf:p5 Table II–III]**

| 类别 | 项目（符号） | 单位 | 设定值 | 口径注记 |
| --- | --- | --- | --- | --- |
| 约束 | 负载 / 母线电压纹波（$\tilde{V}_{load}$ / $\tilde{V}_{dc}$） | Vrms / % | 4 / 4 | 维持稳态假设 |
| 约束 | 最高结温（$T_{j,max}$） | °C（表印 `C`） | 120 | — |
| 约束 | 电感磁芯损耗 / 电流密度 | mW/cc / A/mm² | 750 / 6(Cu) & 3(Al) | — |
| 规范 | 有功功率 / 功率因数（$P_a$ / $\cos\phi$） | kW / — | 15 / 0.85 | 实验为 $\cos\phi=1$ [pdf:p4 Sec. III.D] |
| 规范 | 参考电压 / 直流母线（$v_{ref}$ / $V_{DC}$） | Vrms / `Vrms`（字面） | 230 / 750 | 直流母线单位误印 `Vrms` |
| 规范 | 电网频率 / 散热器温度（$f_g$ / $T_{hs}$） | Hz / °C（表印 `C`） | 50 / 80 | TIM 恒温 [pdf:p3 Sec. III.A] |

- **原稿微差**：(1) Fig. 3(c) 正文与图内标题为差模电压（`Inverter DM phase voltage`），子图注写作 `(c) Phase voltage : Common mode` [pdf:p2 Fig. 3(c)]；(2) Fig. 8–10 下方图注完全相同（`3-Level multiplex optimization pareto`），实际以图内标题与色标区分（Fig. 8 无色标；Fig. 9 为 $T_{ah}$ 结温约 85–115；Fig. 10 为 $T_{ah}$ 温升脉动约 2–20，色标均无单位）[pdf:p5 Fig. 8–10]；(3) Fig. 5(b) 为 $T_{ah}$ 单工频周期损耗（0–60 W，双线无图例），横轴 0–700 未标物理量与单位 [pdf:p3 Fig. 5(b)]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 关键图表 / 资产 | 展示内容摘要 | 建议直看原页场景 |
| --- | --- | --- | --- |
| [pdf:p1 Sec. I] | 题名、作者、Abstract、Sec. I | 署名、2024 IEEE DMC 版权行与 DOI；三类优化建模综述 | 核对出处、单位与问题定位 |
| [pdf:p2 Sec. II.A] | Fig. 1–3 | LF/HF 分解；SNPC 6 开关与正弦滤波电路；15 kW 电压波形 | 核对拓扑命名、LF/HF 链路与 Fig. 3(c) 微差 |
| [pdf:p3 Sec. II.B–III.C] | Fig. 4–5 | PLECS 稳态电流对比；Fig. 5(a) 电热公式框图；$T_{ah}$ 损耗与结温 | 必看 Fig. 5(a) 像素核对公式及 PLECS/结温波形 |
| [pdf:p4 Sec. III.D–IV.B] | Fig. 6–7, Table I | MATLAB 模块架构图；15 kW 样机双角度照；Table I 对比；器件库 | 核对 Fig. 6 接口信号、样机细节与 Table I 口径 |
| [pdf:p5 Sec. IV.C–V] | Table II–III, Fig. 8–10 | 约束与规范表；相对单位 Pareto；叠加 $T_{ah}$ 结温与脉动色标 | 核对约束规范及低成本区结温脉动分布 |
| [pdf:p6 Sec. V/Refs] | Sec. V（续）、Refs [1]–[14] | 宽禁带建模结论与换拓扑泛化说明；14 篇参考文献 | 追溯 GA [6]、SNPC [9]、ODE [13] 与磁件 [14] 文献 |
