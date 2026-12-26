# Circuit Dynamics Prediction via Graph Neural Network & Graph Framework Integration: Three Phase Inverter Case Study

**作者**：Ahmed K. Khamis, Mohammed Agamy
**出处**：IEEE Open Journal of Power Electronics（Vol. 5, pp. 987–1001）
**年份**：2024
**DOI**：10.1109/ojpel.2024.3416195
**Zotero key**：64FITWZB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文在作者前期电路图表示框架基础上，将图神经网络（GNN）与键合图（Bond Graph）电路映射相结合，面向开关电力电子变换器开展回归型性能预测，以三相 DC-AC 逆变器（无滤波与带 LC 滤波）为研究案例 [pdf:p1–p2 Sec. I]。论文重点考察：不改网络结构适应拓扑规模增长与多输出回归的可扩展性（scalability）、响应器件参数（负载、源压、MOSFET 寄生参数）与控制参数/调制变化的可用性（usability），并给出复杂度公式与物理样机实验验证 [pdf:p2–p3 Sec. II] [pdf:p5–p6 Sec. IV]。

### 方法机制
1. **开关功率结键合图建模**：用键合图将电路映射为同质图，1-junction 表串联（流变量相同、势变量守恒），0-junction 表并联（势变量相同、流变量守恒）[pdf:p3–p4 Sec. III-A]（原稿 p003 将 1-junction 势变量括注误印为 current）。单只 SPST 开关建为 1s-junction，关断电流中断以零值电流源节点 $I_s$ 表示，占空比 $D$ 经 1s 与 0s 结关联 [pdf:p3 Fig. 2] [pdf:p4 Sec. III-A]。
2. **统一节点与边特征编码**：节点特征由 7 位 One-Hot 类型编码（$V, I, L, R, C, 1, 0$，1s/0s 与 1/0 结共用 ID）拼接模拟特征值构成，空位填 $xx$ 以统一维度 [pdf:p3 Fig. 2] [pdf:p4–p5 Sec. III-D] [pdf:p5 Eq. (1)]。元件/源节点写元件参数（如 $V_s, R$）；$I_s$ 节点写开关频率 $F$ 与调制比 $M$；0/1 及 0s/1s 结写仿真电气量（$I_{sw1}, I_{sw2}, V_{ph}, I_{ph}, I_x, V_{gnd}$），1s 结另加开关寄生参数 $R_{ds}, C_{ds}$；边特征为占空比（0 至 1）[pdf:p4–p5 Sec. III-D–E]。
3. **GNN 回归网络**：输入图 $G$（节点特征 $X$、邻接矩阵 $A$、边特征 $Z$），经初始嵌入、3 层 GCN 消息传递、全局均值读出（GMR，聚合至 $1 \times d$ 维图向量）与 2 层 FC 线性层输出 $C$ 维预测（线电压与效率），以 MSE 损失训练 [pdf:p6 Fig. 6] [pdf:p8–p11 Sec. V-A]。作者认为本场景迁移学习对训练和泛化无帮助 [pdf:p4 Sec. III-C]。

### 精确边界条件
- **已验证范围**：仿真覆盖三相 DC-AC 逆变器带阻性负载（无滤波与 LC 滤波）的单变量（线电压）及多变量（线电压与效率）回归，含方波调制与 SPWM [pdf:p6 Fig. 5] [pdf:p12 Table 2]；实验覆盖物理三相 SiC MOSFET（IMBG120R045M1H）逆变器带阻性负载在 $V_{dc}=50\text{–}200\ \text{V}$、$R_{load}=50\text{–}70\ \Omega$、$10/20\ \text{kHz}$ 下的效率预测对比 [pdf:p13 Fig. 15] [pdf:p14 Sec. VII, Table 3]。
- **显式前置条件**：所有节点特征向量须等长（缺项补 $xx$）[pdf:p5 Sec. III-D]；结节点特征依赖仿真提取的电流/电压量 [pdf:p4–p5 Sec. III-D–E, Eq. (1)]；数据集参数范围需适中，过窄限制泛化、过宽降低精度 [pdf:p11 Sec. V-C]。
- **本文未涵盖或未报告**：未报告总样本数、训练超参数（学习率、优化器、批大小、轮数）、硬件算力平台及实际训练/推理耗时与内存；未报告测试集 MSE 具体数值（仅摘要写 tending to zero）[pdf:p1 Abstract]；未报告 Leaky ReLU 参数 $\alpha$ 取值及完整隐层维度配置（复杂度式隐含 128）[pdf:p11–p12 Sec. V-A, VI-B]；未验证感性负载、并网控制、逐点暂态波形预测或其他变换器拓扑的回归实验，亦未与解析模型、数值仿真器或 MLP/CNN/GAT/GraphSAGE 等基线做同口径对比。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与复杂度
- **单相桥臂特征矩阵** [pdf:p5 Eq. (1)]：12 节点特征矩阵前 7 列为 $(V, I, L, R, C, 1, 0)$ 独热编码，后接模拟值列（$V_s, I_x, I_{sw1}, I_{sw2}, R_{ds}, C_{ds}, F, M, V_{ph}, I_{ph}, R, V_{gnd}$）。
- **回归与 GCN 传播** [pdf:p8 Eq. (2)–(6)] [pdf:p10 Eq. (7)–(10)]：$Y=\text{Regression}(X,A,Z)$，$X\in\mathbb{R}^{N\times d_{in}}$，$Y\in\mathbb{R}^{C\times 1}$；$\text{GCN}^{(k)}:\mathbb{R}^{N\times d_{in}}\mapsto\mathbb{R}^{N\times d}$，$\text{GMR}:\mathbb{R}^{N\times d}\mapsto\mathbb{R}^{1\times d}$，$\text{FC}:\mathbb{R}^{1\times d}\mapsto\mathbb{R}^{1\times C}$；$X^{(0)}=E(X)$，$X^{(k+1)}=\sigma(\hat{D}^{-1/2}\hat{A}\hat{D}^{-1/2} X^k \Theta^k)$，节点级更新 $\mathbf{x}'_i=\Theta^\top \sum_{j\in\mathcal{N}(v)\cup\{i\}} \frac{e_{j,i}}{\sqrt{\hat{d}_j \hat{d}_i}}\mathbf{x}_j$，其中 $\hat{A}=A+I$，$\hat{d}_i=1+\sum_{j\in\mathcal{N}(i)} e_{j,i}$。
- **FC 层、激活与评价指标** [pdf:p11 Eq. (11)–(14)]：$f^{(1)}(\mathbf{x})=\sigma(w_0^{(1)}+\sum_{n=1}^N w_n^{(1)} x_n)$，$f^{(2)}(f^{(1)}(\mathbf{x}))=w_0^{(2)}+\sum_{i=1}^{U_1} w_i^{(2)} f_i^{(1)}(\mathbf{x})$，$f(\mathbf{x})=\max(\alpha\mathbf{x},\mathbf{x})$；$R^2=1-\frac{\sum_i(y_i-\hat{y}_i)^2}{\sum_i(y_i-\bar{y}_i)^2}$。
- **时间与空间复杂度** [pdf:p12 Sec. VI-B]：时间 $O(3(E+NF^2)+(N+128N)+128\times 128+128\times 128+128\times 2)$；空间 $O(N+E+NF+128+128+128+2)$（$N$ 节点数，$E$ 边数，$F$ 特征长度）。

### 实验与仿真配置
- **仿真参数范围（Table 1）** [pdf:p5 Table 1]：$R\in[1,100]\ \Omega$，$F\in[10\ \text{kHz},1\ \text{MHz}]$，$R_{ds}\in[50\ \text{m}\Omega,2\ \Omega]$，$C_{ds}\in[10,200]\ \text{pF}$，$C_f=10\ \text{nF}$，$L_f=50\ \mu\text{H}$，$M\in[0.05,1]$（注：Fig. 9(b) 与 Fig. 12 中 $C_{ds}$ 含 $1\ \text{pF}$ 采样点 [pdf:p8 Fig. 9] [pdf:p10 Fig. 12]）。
- **实验用仿真数据** [pdf:p14 Sec. VII-A-1]：基于 Infineon 公开的 IMBG120R045M1H LTspice 模型生成，按 70% 训练与 20% 测试划分（未说明其余 10% 归属）。
- **硬件平台（Table 3）** [pdf:p11 Fig. 13] [pdf:p14 Table 3]：三相逆变板 REF-DR3KIMBGSICMA（额定 $350\text{–}800\ \text{VDC}$ / $220\text{–}480\ \text{VAC}$），MOSFET IMBG120R045M1H（$45\ \text{m}\Omega$ @ $25^\circ\text{C}$, $1200\ \text{V}$, $47\ \text{A}$），直流源 $50\text{–}200\ \text{V}$，输出电感 $40\ \mu\text{H}$，负载 $50\text{–}70\ \Omega$，频率 $10\text{–}20\ \text{kHz}$，单变量独立扫描采集。

### 核心量化结果表
| 拓扑 / 场景 | 任务与调制 | 扫描变量 | 线电压（$R^2$ / $\mu, \sigma$） | 效率（$R^2$ / $\mu, \sigma$） | 定位 |
|---|---|---|---|---|---|
| 总体测试集 | 回归汇总 | 综合 | $R^2=99.49\%$（未拆分输出） | 同左 | [pdf:p11 Sec. VI-A] |
| R-Load | 单变量、方波 | $V_{in}, R_{load}, F$ | $\mu=0.5735\%, \sigma=4.89\%$（Fig. 7 印 $4.8958$） | N/A | [pdf:p7 Fig. 7] [pdf:p12 Table 2] |
| R-Load+LC | 单变量、方波 | $V_{in}, R_{load}, F$ | $\mu=1.2405\%, \sigma=12.8741\%$ | N/A | [pdf:p12 Table 2] |
| R-Load+LC | 多变量、方波 | $R_{ds}, C_{ds}, F$ | $R^2=99.93\%$；$\mu=0.5815\%, \sigma=0.7395\%$ | $R^2=99.72\%$；Table 2 记 $\mu=0.0792\%$（Fig. 10(d) 记 $-0.0792$），$\sigma=0.2791\%$ | [pdf:p8 Fig. 9(a)] [pdf:p9 Fig. 10(d)] [pdf:p12 Table 2] |
| R-Load+LC | 多变量、SPWM | $R_{ds}, C_{ds}, M$ | $R^2=99.85\%$；Table 2 记 $\mu=0.2675\%$（Fig. 11(b) 记 $0.6275$），$\sigma=6.3749\%$ | $R^2=98.24\%$；$\mu=0.0984\%, \sigma=0.6218\%$ | [pdf:p9 Fig. 11] [pdf:p12 Table 2] |
| 物理 SiC 样机 | 实测对比（10/20 kHz） | $V_{dc}, R_{load}, F$ | 正文提及测试但 Fig. 15 仅绘效率 | 误差落于 $+0.5\%$ 至 $-2\%$ | [pdf:p13 Fig. 15] [pdf:p14 Sec. VII-B] |

- **原稿口径微差**：Table 2 [pdf:p12] 与 Fig. 10(d)/Fig. 11(b) [pdf:p9] 存在两处均值微差（效率 $+0.0792\%$ vs $-0.0792$；SPWM 线电压 $0.2675\%$ vs $0.6275$）；实验正文 Sec. VII-A 称电路同 Fig. 5(a) 无滤波结构，但 Table 3 列出 $40\ \mu\text{H}$ 输出电感 [pdf:p14 Sec. VII-A, Table 3]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心资产 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头、Abstract、Sec. I | 题名、作者、OJPEL Vol. 5 p. 987、摘要与 GNN 电路综述 | 核对出处、DOI 与引文 [1]–[10] |
| [pdf:p2] | Fig. 1、Sec. I–II | GNN 通用框图；仿真器/解析模型与 ML 代理对比 | 核对作者主张的 ML 四大优势 |
| [pdf:p3] | Fig. 2–3、Sec. II–III-A | DPST 开关单元键合图映射、单相 12 节点图、键合图定义 | 查核 One-Hot 编码与 1-junction 笔误 |
| [pdf:p4] | Sec. III-A–D | 开关结 $I_s$ 建模、GNN 机制、迁移学习论证与特征赋值 | 复核特征定义与迁移学习取舍 |
| [pdf:p5] | Eq. (1)、Fig. 4、Table 1、Sec. III-E、IV | 单相特征矩阵、三相全特征图、参数范围图片表 Table 1 | 必看：Table 1 为图片表且含 Eq. (1) |
| [pdf:p6] | Fig. 5–6、Sec. IV | 无滤波与 LC 滤波原理图/键合图；3-GCN+GMR+2-FC 框图 | 核对两种拓扑连接与网络架构 |
| [pdf:p7] | Fig. 7–8、Sec. IV-A–B、V | R 负载线电压误差直方图；时间/空间复杂度热力图 | 查核两拓扑在复杂度热力图落点 |
| [pdf:p8] | Fig. 9(a)–(b)、Eq. (2)–(6)、Sec. V-A | 线电压/效率真值散点图；寄生参数-频率效率曲线与维度式 | 核对多变量拟合及高频效率衰减 |
| [pdf:p9] | Fig. 10(a)–(d)、Fig. 11(a)–(e) | 方波与 SPWM 分层误差直方图及 SPWM 散点图 | 必看：核对 $\mu,\sigma$ 及 Table 2 口径差 |
| [pdf:p10] | Fig. 12(a)–(b)、Eq. (7)–(10)、Sec. V-A | LC 滤波多变量预测曲线；GCN 传播与节点聚合公式 | 必看：文本层丢失 Eq. (9)–(10) $\Theta$ 符号 |
| [pdf:p11] | Fig. 13、Eq. (11)–(14)、Sec. V-B–VI-B | 物理实验台实拍图；FC 与 $R^2$ 公式；总体 $R^2=99.49\%$ | 查核实验台布置与公式原貌 |
| [pdf:p12] | Fig. 14(a)–(f)、Table 2、Sec. VI-B | 6 组示波器实测波形屏拍；汇总图片表 Table 2；复杂度公式 | 必看：Table 2 为图片表，Fig. 14 含实测读数 |
| [pdf:p13] | Fig. 15(a)–(c)、Sec. VI-C | 10/20 kHz 实测 vs 预测效率曲线与误差箱线图；敏感性分析 | 核对实验效率箱线图（$+0.5\%$ 至 $-2\%$） |
| [pdf:p14] | Table 3、Sec. VII–VIII | 实验器件规格图片表 Table 3；LTspice 划分与实验分析、结论 | 必看：Table 3 为图片表，核对器件规格 |
| [pdf:p15] | Sec. VIII、References | 结论末 2 项展望（MCU 估计、AI 生成电路）与 38 篇参考文献 | 追踪前期工作 [13],[22],[23] 及 [37] |
