# AutoSizer: Automatic Sizing of Analog and Mixed-Signal Circuits via Large Language Model (LLM) Agents

**作者**：Xi Yu, Dmitrii Torbunov, Soumyajit Mandal, Yihui Ren
**出处**：Proceedings of the 43rd International Conference on Machine Learning (ICML 2026), PMLR 306（arXiv:2602.02849v2 [cs.AI], 28 May 2026）
**年份**：2026
**DOI**：10.48550/arxiv.2602.02849
**Zotero key**：WZB7TMTK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：26 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
AMS 晶体管尺寸优化面临高维非线性空间与严苛多目标约束 [pdf:p1 Abstract, Sec. 1]。传统方法（GA、BO、TuRBO、RL）将设计空间视为静态黑盒，可行域稀疏时效率低 [pdf:p1–p3 Sec. 1, Sec. 2.1]；既有 LLM 代理多用固定算法或单阶段流程，缺仿真驱动的闭环反思与空间重构，且多仅验于少数电路类 [pdf:p1–p3 Sec. 1, Sec. 2.3, Table 1]。

### 方法机制（AutoSizer 双层反思元优化）
AutoSizer 构建四模块多智能体双层闭环 [pdf:p4 Fig. 1, Sec. 3.2]：
1. **电路理解（CU）**：由网表、测试平台与规格生成严格 JSON，含拓扑、变量到晶体管映射、指标敏感度、变量交互及 3–5 条优化洞察 [pdf:p4–p5 Sec. 3.3, Fig. 2] [pdf:p18–p19 Appendix B.1]。
2. **搜索空间构建（SSD）**：按目标影响力排序，初轮仅激活高优先级变量（各 3–7 离散点）并固定次要变量；套筒式 OTA 首轮由 $9^4=6561$ 缩至 $5\times4\times4=80$（约 $82\times$）[pdf:p4–p5 Sec. 3.4, Fig. 3] [pdf:p19–p21 Appendix B.2]。
3. **内循环优化引擎（OE）**：LLM 依样本量、收敛趋势、平台期与空间规模，从工具池（Appendix B.3 列 `lhs`、`genetic`、`bayesian`、`adaptive`、`annealing`、`multistart`，策略规则另提 `Optuna` 与 `LLM Direct`）动态选算法、批大小与超参，经 Ngspice 评估并跨算法共享历史 [pdf:p4–p5 Sec. 3.5, Algorithm 1] [pdf:p21–p23 Appendix B.3]。
4. **外循环反思重构（SRL）**：提取 5 类程序化信号（FoM 轨迹、停滞标志、高分变量收敛度、边界聚集率、最优明细），按优先级择一执行 6 动作（解冻、扩界、切换变量侧重、续行、收窄、收敛），必要时重理解电路并重构空间 [pdf:p4 Fig. 1] [pdf:p6 Sec. 3.6, Fig. 4] [pdf:p9 Sec. 4.6, Table 6, Table 7] [pdf:p23–p26 Appendix B.4]。

### 精确边界条件
- **已验证范围**：开源 `AMS-SIZINGBENCH`（SKY130 + Ngspice）24 电路（Easy 5、Medium 6、Hard 13；1–35 管），含放大器 12、逻辑门 4、Sallen–Key 滤波器 3、振荡器 2、开关电容 1、带隙 1、LDO 1；全实验单用 `Gemini-2.5-Flash` [pdf:p6 Sec. 4.1] [pdf:p8 Table 2] [pdf:p12 Table 8]。
- **显式前置条件**：须预置标准化子网表、测试平台、固定工艺参数（如 `L=0.15`）、有限离散集、宽度倍率及 FoM 与约束表达式；总预算 300 仿真（最多 3 外循环×100 内循环样本）[pdf:p3–p4 Sec. 3.1] [pdf:p6–p7 Sec. 4.1] [pdf:p12–p14 Appendix A.2]。
- **本文未涵盖或未报告**：仅做固定拓扑离散尺寸优化，不含拓扑综合；YAML 示例虽有 ALIGN 与 Magic 寄生提取脚本字段，正文仅报原理图级仿真（示例 `tt` 角），未报版图、PEX、多角 PVT 或蒙特卡洛良率 [pdf:p12–p14 Appendix A.2] [pdf:p15–p17 Table 9]；未报 API 令牌成本、跨 LLM 对比、24 电路逐一结果与消融 5 电路名，未实测闭源 AmpAgent、LLM-USO、LLMACD [pdf:p6–p8 Sec. 4.1, Sec. 4.3, Table 3]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与实验配置
- **问题建模**：尺寸向量 $\mathbf{x}\in\mathcal{X}$，仿真指标 $\mathbf{y}=f(\mathbf{x})$，最大化集 $\mathcal{D}$、最小化集 $\mathcal{M}$，归一化 $\tilde{y}_i=y_i/y_{i,\mathrm{spec}}$。标量 FoM 为 $\mathrm{FoM}(\mathbf{y})=(\prod_{i\in\mathcal{D}}\tilde{y}_i)/(\prod_{j\in\mathcal{M}}\tilde{y}_j)$ [pdf:p3 Eq. (1)]；约束优化为 $\max_{\mathbf{x}\in\mathcal{X}}\mathrm{FoM}(f(\mathbf{x}))$ s.t. $\tilde{y}_i\ge1\;(\forall i\in\mathcal{D}),\;\tilde{y}_j\le1\;(\forall j\in\mathcal{M})$ [pdf:p4 Eq. (2)]。
- **实验与基线**：SKY130 + Ngspice，每电路 3 次试验均值±标准差，总预算 300 样本 [pdf:p6–p7 Sec. 4.1]。AutoSizer 与复现的 ADO-LLM、LEDRO、EE-Sizer 均用 `Gemini-2.5-Flash`（`temperature=0.4`、`top-p=0.85`、`top-k=20`、上限 `8192` tokens）；EE-Sizer 为 10 轮×30 候选，AutoSizer 最多 3 外循环×100 样本 [pdf:p6–p7 Sec. 4.1]。传统基线：GA（种群 20、交叉 0.8、变异 0.1、锦标赛与精英保留）、BO（Matérn $\nu=2.5$ + UCB $\beta=2.0$，10 初始随机点）、TuRBO（初信赖域 0.8，成败 $2\times$ 与 $0.5\times$ 缩放）[pdf:p6 Sec. 4.1]。

### 核心量化表

**表 A：AMS-SIZINGBENCH 主实验结果（3 次试验均值±标准差）[pdf:p8 Table 2]**

|方法|E-FOM↑|E-Evals↓|E-Time(s)↓|E-SR↑|M-FOM↑|M-Evals↓|M-Time(s)↓|M-SR↑|H-FOM↑|H-Evals↓|H-Time(s)↓|H-SR↑|
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|Genetic|4.0±1.2|110.5±42.9|515.6±28.5|93.3%|33.6±28.0|193.7±47.9|1638.6±18.4|73.3%|3.4±1.3|165.6±49.2|1689.2±65.1|50.0%|
|BO|3.2±1.5|84.0±21.4|415.0±55.8|80.0%|34.1±39.5|153.6±59.8|1492.5±48.7|73.3%|3.5±0.2|151.3±51.2|1875.1±73.5|50.0%|
|TuRBO|2.1±1.5|20.6±6.9|141.0±15.6|39.8%|30.0±47.6|75.7±25.1|1450.2±18.3|39.8%|2.7±1.9|107.2±19.1|2105.2±42.7|25.0%|
|ADO-LLM|3.3±0.5|87.2±11.5|527.2±20.8|80.0%|31.9±30.5|148.5±23.5|1328.6±25.8|80.0%|3.5±0.7|162.3±42.3|1478.5±68.5|41.0%|
|LEDRO|4.1±1.1|65.6±13.4|385.6±15.5|100%|34.6±56.8|142.5±32.5|1150.7±25.4|80.0%|3.8±0.6|140.8±23.2|1350.8±62.5|80.0%|
|EE-Sizer|4.0±1.3|95.3±21.8|756.2±34.2|100%|33.3±52.9|165.2±37.4|1485.3±37.5|80.0%|3.7±0.9|170.8±20.5|1872.6±54.6|56.4%|
|AutoSizer|4.4±1.6|38.9±31.8|257.0±16.4|100%|36.3±58.8|42.2±51.0|1359.9±29.7|100%|4.5±2.7|63.6±62.5|1473.2±39.3|100%|

（表注：E、M、H 对应 Easy、Medium、Hard；Evals 为达最优解评估数。）

**表 B：5 电路消融实验（1 Easy、2 Medium、2 Hard，3 次试验均值）[pdf:p8 Table 3]**

|配置|CU|SSD|OE|SRL|FOM↑|Evals↓|Time(s)↓|SR%↑|
|---|:-:|:-:|:-:|:-:|---:|---:|---:|---:|
|AutoSizer (Full)|✓|✓|✓|✓|35.47|127.5|925.8|100%|
|w/o CU|✗|✓|✓|✓|28.65|137.5|1206.4|73.4%|
|w/o CU & SSD|✗|✗|✓|✓|33.43|145.2|1053.8|86.8%|
|w/o OE|✓|✓|✗|✓|27.00|175.4|1881.4|50.0%|
|w/o SRL|✓|✓|✓|✗|25.32|150.9|956.8|50.0%|
|w/o CU & SSD & SRL|✗|✗|✓|✗|21.51|136.5|857.6|20.0%|

- **机制动态量化**：平均自反思轮数与空间缩减率为 Easy `1.8±0.7` 轮与 `90.8%`、Medium `2.0±0.6` 轮与 `83.7%`、Hard `2.5±0.5` 轮与 `80.8%` [pdf:p8 Fig. 5c]。外循环扩展或解冻占比由 Easy `36.4%`（`+1.5%`，`104±41` 步）升至 Medium `52.4%`（`+2.5%`，`104±80` 步）和 Hard `57.1%`（`+16.4%`，`105±40` 步）；Easy 多续行（`50.5%`，`+0.0%`）；Hard 收窄占 `10.0%`（`-3.8%`，`180±48` 步），切换侧重占 `20.0%`（`+2.9%`，`183±52` 步）[pdf:p9 Table 7]。带隙三轮最优 FoM：`0.1085`（3 变量，110 步）→ `0.1152`（`+6.2%`，5 变量，135 步）→ `0.1209`（`+11.5%`，4 变量，60 步）[pdf:p9 Table 4]。

### 原稿口径微差中性并列注记
- **消融对应行微差**：Sec. 4.3 称移除 SRL 致 FoM 降 `39.4%`、SR `100%→20%` [pdf:p7 Sec. 4.3]；Table 3 中 `w/o SRL` 实为 FoM `25.32`（`-28.6%`）、SR `50.0%`，而 `21.51`（`-39.4%`）与 `20.0%` 对应 `w/o CU & SSD & SRL` [pdf:p8 Table 3]。
- **预算与轨迹微差**：Sec. 4.1 声明统一 300 预算 [pdf:p6–p7 Sec. 4.1]；Table 4 带隙三轮评估之和为 `110+135+60=305` [pdf:p9 Table 4]。
- **标注与提示词微差**：Table 2 仅在 AutoSizer 行加粗与下划线，Medium 耗时 `1359.9 s` 标次优但慢于 LEDRO（`1150.7 s`）与 ADO-LLM（`1328.6 s`），Easy 组 LEDRO 与 EE-Sizer 的 `100%` SR 未加粗 [pdf:p8 Table 2]；Fig. 4 图注称 4 轮、框内写 5 轮 72 设计，分项和为 `25+15+18+15=73` [pdf:p6 Fig. 4]；App. B.4 第 23 页禁解冻 Fixed Parameters，而第 25 页约束第 7 条称可解冻（编号由 4 跳至 6）[pdf:p23] [pdf:p25]。

## 3. 视觉与证据地图（逐页回查索引）

|PDF页|资产与章节|核心内容与直看场景|
|---|---|---|
|[pdf:p1]|题名、Abstract、Sec. 1|ICML 2026（PMLR 306）与 arXiv v2 身份、单位与动机|
|[pdf:p2]|Sec. 1–2.1|三项贡献、无利益冲突声明、传统尺寸优化综述|
|[pdf:p3]|Table 1、Sec. 2.2–3.1、Eq. (1)|7 代理能力与基准覆盖表；FoM 定义 Eq. (1)|
|[pdf:p4]|Fig. 1、Eq. (2)、Sec. 3.2–3.4|AutoSizer 双层多智能体总图；约束优化 Eq. (2)|
|[pdf:p5]|Fig. 2–3、Sec. 3.5、Alg. 1|套筒 OTA 理解与首轮 82× 缩减框；双层伪码|
|[pdf:p6]|Sec. 3.6、Fig. 4、Sec. 4.1|外循环评估反馈框；基准、基线超参与 Gemini 配置|
|[pdf:p7]|Sec. 4.2–4.4|主实验、消融排序与环振文字（对 p8 核微差）|
|[pdf:p8]|Table 2、Fig. 5、Table 3|24 电路主表、环振雷达与收敛图、难度柱图、消融表|
|[pdf:p9]|Table 4–7、Sec. 4.5–5|带隙轨迹、自适应行为、5 信号、6 动作统计与结论|
|[pdf:p10]|Impact、References|流片验证边界声明；参考文献前半（Ahmadzadeh–Liu）|
|[pdf:p11]|References（续）|参考文献后半（Liu et al.–Zhang et al.）|
|[pdf:p12]|App. A.1、Table 8、A.2 首|24 电路清单（类、难度、管数）与 OTA YAML 首段|
|[pdf:p13]|App. A.2（YAML 续）|宽度倍率、引脚映射、指标格式与子网表头|
|[pdf:p14]|App. A.2（SPICE 脚本）|10 管 SKY130 子网表与 `tt` 角 `.op` 及 AC 脚本|
|[pdf:p15]|App. A.3、Table 9（1–9）|反相器、缓冲、NAND、两单管放、环振、带隙、两 OTA|
|[pdf:p16]|Table 9 续（10–16）|套筒 OTA、开关电容、LDO、VCO、XOR、AZC、DFCFC|
|[pdf:p17]|Table 9 续（17–24）|FDGB、IAC、NMCNR、SMC、折叠 OTA 与三类滤波器|
|[pdf:p18]|App. B.1（Prompt 前）|Circuit Understanding 模板与 5 项分析指令|
|[pdf:p19]|App. B.1 续、B.2 首|理解 JSON 规范；Initial Search Space 输入模板|
|[pdf:p20]|App. B.2（Prompt 续）|变量排序、3–7 离散点选择与固定变量 JSON 架构|
|[pdf:p21]|App. B.2 尾、B.3 首|算法编排 Prompt 6 类工具说明与超参指引|
|[pdf:p22]|App. B.3（Prompt 续）|诊断框架、调参规则、停止准则与搜索模板 1|
|[pdf:p23]|App. B.3 尾、B.4 首|停止模板 2；Search Space Regeneration 硬约束|
|[pdf:p24]|App. B.4（Prompt 续）|优化反馈槽位、6 类外循环动作定义与触发阈值|
|[pdf:p25]|App. B.4（Prompt 续）|动作优先级、关键约束（含第 7 条冲突）与输出前半|
|[pdf:p26]|App. B.4（Prompt 尾）|空间重构输出 JSON 后半（固定变量、缩减比、置信度）|
