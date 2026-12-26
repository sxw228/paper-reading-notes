# Comprehensive Mapping of Continuous/Switching Circuits in CCM and DCM to Machine Learning Domain Using Homogeneous Graph Neural Networks

**作者**：Ahmed K. Khamis, Mohammed Agamy
**出处**：IEEE Open Journal of Circuits and Systems, vol. 4, pp. 50–69
**年份**：2023
**DOI**：10.1109/ojcas.2023.3234244
**Zotero key**：SWBQS25Q

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
本文针对连续电路及 CCM、DCM 开关变换器，解决物理拓扑、元件类型与参数值向机器学习（ML）域的通用映射问题 [pdf:p1]。作者指出三类瓶颈：定长输入破坏置换不变性与可扩展性；缺少同时刻画拓扑连接与参数变化（尤其谐振特性）的特征提取与表达力度量；电路网表属非欧氏图，需采用图神经网络直接建模 [pdf:p2–p3]。本文是作者 ISIE 2022 与 ECCE 2022 两篇会议前作的期刊扩展 [pdf:p1] [pdf:p18]。

### 方法机制
1. **键合图（BG）建模**：对比图论、导纳矩阵（Y-Matrix）与键合图后，作者指出 Y-Matrix 合并支路使节点数与元件数解耦，图论缺占空比及 CCM、DCM 基础且需三矩阵定义；键合图具线性变换与结构可辨识性，支持双向映射且仅需单邻接矩阵 [pdf:p3–p5] [pdf:p4 Fig. 1] [pdf:p5 Table 2]。连续电路映射 Se、Sf、R、I、C，0-junction 表并联共压、1-junction 表串联共流 [pdf:p4] [pdf:p8 Table 4]。
2. **开关与 DCM 扩展**：对比 MTF、理想开关与开关功率结（SPJ）后选用 SPJ（无因果冲突、无需附阻消代数环）：SPDT 拆为两 SPST，每只以 1s 结连零值流源 $S_f=0$ 与控制键（$D$、$\bar{D}$），组合以 0s、1s 结实现 [pdf:p8–p9] [pdf:p9 Fig. 3]。DCM 下电感电流归零且双开关关断时，引入虚拟开关与互斥信号 $D_1,D_2,D_3$，在 $D_3$ 期间短接电感维持电压平衡 [pdf:p9] [pdf:p10 Fig. 5]。
3. **同构图与统一特征**：元件与 0、1（含 0s、1s）结均作图节点，键作边 [pdf:p9] [pdf:p11 Fig. 8]。节点特征拼接 7 维 one-hot 元件码（Table 6 序 V、I、L、R、C、1、0；Fig. 7 序 Se、Sf、I、C、R、1、0）与归一化数值向量（元件值、稳态仿真 $V_x$ 与 $I_x$、频率 $F$、相移 $\phi$）[pdf:p9–p11] [pdf:p10 Table 6] [pdf:p11 Fig. 7]。连续电路边权为 1；开关电路连 0s、1s 边权取占空比，$S_f$ 节点存开关频率与相移，统一编码互补（Case 1，$\phi=0$）与移相（Case 2，延时附 $\phi$）[pdf:p9 Table 5] [pdf:p10 Fig. 6]。存为框架无关图数据表后导入 PyTorch-Geometric [pdf:p11]。
4. **消融与同构 GCN**：12 项连续电路消融确定最优表示为边权取 1、电容节点取 $1/C$（电感保留 $L$）[pdf:p13–p15]。采用 3 层同构 GCN + GM-Readout + FC + Softmax 分类 [pdf:p12–p13] [pdf:p15–p16]，另附电网与 65 nm 放大器映射示意 [pdf:p12 Fig. 9]。

### 精确边界条件
- **已验证范围**：仅作图级分类验证，覆盖 7 类二至四元件谐振电路（Class 0–6）7 分类 [pdf:p8 Fig. 2] [pdf:p16–p17] 及 Buck、Boost、Buck-Boost 的 CCM、DCM 共 6 分类 [pdf:p10 Fig. 5] [pdf:p17–p18]。
- **显式前置条件**：须先完成网表转键合图及外部稳态仿真采样以获取归一化电压与电流 [pdf:p10–p11] [pdf:p15]；实际规模受张量稀疏稠密形式、内存与层深制约 [pdf:p13 Sec. VI-F]。
- **本文未涵盖或未报告**：回归、聚类、电路综合、状态监测、磁件联合优化、反混淆及电网、放大器与 Case 2 移相开关仅作示意或讨论 [pdf:p9–p12] [pdf:p17–p18 Sec. VIII]。未报告仿真软件、参数与工况区间、归一化基准、隐藏层维数 $d$、batch size、计算硬件与耗时、开关数据集总样本数及切分比，亦无同数据集基线对比 [pdf:p13–p18]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **GCN 更新（源图含 $\Theta^l$，文本层缺）** [pdf:p13 Eq. (1)–(2)]：$X^{(0)}=E(X)$，$X^{(l+1)}=\sigma(\hat{D}^{-1/2}\hat{A}\hat{D}^{-1/2}X^l\Theta^l)$；$\hat{A}=A+I$，$\hat{D}$ 为对角度阵，$\Theta^l$ 为第 $l$ 层权阵，$\sigma$ 举例 ReLU、案例实选 tanh 避 dying ReLU [pdf:p16]。
- **$L$ 层复杂度**（节点 $N$、边 $E$、均度 $d$、维数 $F$）：特征投影 $O(NF^2)$、聚合 $O(NdF)=O(EF)$、激活 $O(N)$，总计 $O(LNF^2+LNdF+LN)=O(LNF^2+LEF)$ [pdf:p13 Sec. VI-F]。
- **分类器映射、损失与指标** [pdf:p16 Eq. (3)–(11)] [pdf:p17 Eq. (12)–(14)]：$Y=\text{classifier}(X,A)$，$X\in R^{N\times d_{in}}$，$Y\in R^{C\times 1}$；依次经 $\text{GCN}^{(k)}:R^{N\times d_{in}}\to R^{N\times d}$、$\text{GM-Readout}:R^{N\times d}\to R^{1\times d}$、$\text{FC}:R^{1\times d}\to R^{1\times C}$ 与 Softmax（$\sigma(z_i)=e^{z_i}/\sum_{j=1}^K e^{z_j}$）；$\text{CrossEntropy}=-\sum_{c=1}^M y_{o,c}\log(p_{o,c})$；$\text{Precision}=TP/(TP+FP)$、$\text{Recall}=TP/(TP+FN)$、$\text{F1}=2PR/(P+R)$。

### 实验配置
PyTorch-Geometric 实现 3 层 GCN（tanh）+ GM-Readout + FC + Softmax [pdf:p11] [pdf:p15–p16]。连续电路 6000 图（6000 次稳态仿真，7 类谐振拓扑），打乱后 70% 训练、30% 测试无重叠，Adam（lr=0.02）+ 交叉熵，1200 epoch [pdf:p13] [pdf:p15–p16]。开关电路含 3 种 DC-DC 的 CCM、DCM 共 6 类，200 epoch（总图数与切分比未单列）[pdf:p17 Sec. VII-2b]。

### 核心量化表

**表 2-1 连续电路 12 组特征探索结果（源图红字标值）[pdf:p14–p15 Fig. 11–Fig. 14]**

| 组别 | 类数 | 特征设定 | 训练 | 测试 |
|---|---|---|---|---|
| 1(a) | 3 | 边权 = 频率 | 0.6898 | 0.6906 |
| 1(b) | 3 | 边权 = 1 | 0.8606 | 0.8669 |
| 1(c) | 3 | 边权 = 归一化频率（工作比谐振） | 0.7574 | 0.7709 |
| 2(a) | 3 | 边权 = 归一化频率，电容边权取倒数；节点不变 | 0.722 | 0.72 |
| 2(b) | 3 | 同 2(a)，电容节点 $1/C$ | 0.9112 | 0.9175 |
| 2(c) | 3 | 同 2(a)，电容节点 $-1/C$ | 0.9107 | 0.9163 |
| 3(a) | 3 | 电容 $1/C$；边权 = 1000（替比例因子） | 0.6385 | 0.6434 |
| 3(b) | 3 | 电容 $1/C$；边权 = 1 | 1.0000 | 1.0000 |
| 3(c) | 3 | 电容 $1/C$；边权 = 1，电感 $1/L$ | 0.7928 | 0.7817 |
| 4(a) | 4 | 边权 = 1，电容 $1/C$ | 0.9230 | 0.9246 |
| 4(b) | 5 | 边权 = 1，电容 $1/C$ | 0.9592 | 0.9611 |
| 4(c) | 7 | 边权 = 1，电容 $1/C$ | 0.9737 | 0.9710 |

**表 2-2 案例分类器评估汇总（Table 7 与 Table 8）[pdf:p16 Table 7] [pdf:p17 Fig. 18–Fig. 19] [pdf:p17 Table 8]**

| 任务与类别 | Prec | Rec | F1 | Support | 备注 |
|---|---|---|---|---|---|
| 连续 Class 0、1、4、5、6 | 均 1.00 | 均 1.00 | 均 1.00 | 310、247、225、289、282 | 串联 LC、L 并 CR、LCL、LCLC、两级 LC 梯形，零误分 |
| 连续 Class 2（LCC） | 1.00 | 0.77 | 0.87 | 226 | 174 正确，52 误分至 Class 3 |
| 连续 Class 3（LLC） | 0.80 | 1.00 | 0.89 | 213 | 全召回，含 52 项 Class 2 误入 |
| 连续 Macro / Weighted | 0.97 / 0.98 | 0.97 / 0.97 | 0.97 / 0.97 | 1792 | 训练 97.37%，测试 97.10%（表列 0.97） |
| DC-DC CCM（Buck、Boost、Buck-Boost） | 均 1.00 | 均 1.00 | 均 1.00 | 1008、1015、1027 | 200 epoch 训练测试均 100% |
| DC-DC DCM（Buck、Boost、Buck-Boost） | 均 1.00 | 均 1.00 | 均 1.00 | 981、1013、1031 | 200 epoch 训练测试均 100% |
| DC-DC 总计（Macro、Weighted、Acc） | 1.00 | 1.00 | 1.00 | 6075 | Fig. 19 混淆矩阵无误分 |

### 原稿口径微差注记
- **样本与误差**：连续电路 6000 图 70% 训练（理论测试 1800），Table 7 与 Fig. 18 总 Support 为 1792；正文误分率写 2.63%（训练误差 100%-97.37%），测试实错 52 项（97.10%）[pdf:p16–p17]。开关电路正文称 Fig. 20 绘 1800 测试图，同页 Fig. 19 与 Table 8 总 Support 为 6075 [pdf:p17]。
- **阶数与图号**：Fig. 2 将 Class 0–1 归二元件、Class 2–4 归三元件、Class 5–6 归四元件，正文称 Class 4、6 为四阶，Class 2、3 为二阶 [pdf:p8] [pdf:p17]。Sec. VI-D 误引 Fig. 8 实指 Fig. 9 [pdf:p12]；Fig. 5 图题仅写 CCM 实含 CCM（Class 0–2）与 DCM（Class 3–5），Sec. VII 误引 Fig. 3 [pdf:p10] [pdf:p15]；Fig. 7、15 池化框印作 $R^{N\times d_{in}}\to R^{1\times d}$，Eq. (7) 为 $R^{N\times d}\mapsto R^{1\times d}$ [pdf:p11] [pdf:p15–p16]；p17 称公式 (13-14) 实含 Eq. (12)–(14) [pdf:p17]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 展示内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. I | 期刊归属、ISIE 与 ECCE 前作注、摘要精度（97.37%、100%） | 核版本与摘要 |
| [pdf:p2] | Sec. I、Sec. II A–B | 6 条贡献、置换不变与可扩展基础、数据集表达力 | 核问题与贡献 |
| [pdf:p3] | Sec. II-C、Sec. III A1–A2 | 选 GNN 动机；图论与 Y-Matrix 综述及局限 | 查传统建模 |
| [pdf:p4] | Table 1、Fig. 1、Sec. III-A3–IV | 图版 Table 1（BG 术语）、Fig. 1（Y-Matrix 反例） | 看表 1 与反例 |
| [pdf:p5] | Table 2、Sec. IV-B1–V | 图版 Table 2（三法对比）、图定义与 GNN 综述 | 核三法优劣表 |
| [pdf:p6] | Table 3、Sec. V 续 | 图版 Table 3（11 篇电路 GNN 与本文对比） | 检索电路 GNN |
| [pdf:p7] | Sec. V 总结、Sec. VI | 既有电路图表示 8 条缺陷与本文三步框架 | 速览现有缺陷 |
| [pdf:p8] | Table 4、Fig. 2、Sec. VI-A | 图版 Table 4、Fig. 2（Class 0–6 拓扑与 BG）、SPJ | 核 7 类拓扑 |
| [pdf:p9] | Fig. 3–4、Table 5、Sec. VI-A–C | SPJ 开关单元、转图示意、Table 5 与 DCM 虚拟开关 | 核 SPJ 与 DCM |
| [pdf:p10] | Fig. 5–6、Table 6、Sec. VI-C1 | Fig. 5（6 类 CCM、DCM 键合图）、时序、Table 6 | 核开关 BG 与表 6 |
| [pdf:p11] | Fig. 7–8、Sec. VI-C2–D1 | 端到端流程图、7 维 one-hot 表、LCC 与 Buck 示例 | 复现特征维度 |
| [pdf:p12] | Fig. 9、Sec. VI-D–E | 电网与 65 nm 放大器（正文误引 Fig. 8）、选 GCN 理由 | 查跨领域示意 |
| [pdf:p13] | Fig. 10、Eq. (1)–(2)、Sec. VI-E–G | 3 层消息传递树、Eq. (1)–(2)（含 $\Theta^l$）、复杂度 | 核原公式复杂度 |
| [pdf:p14] | Fig. 11–13、Sec. VI-G | 第 1–3 组 9 项特征消融曲线与红字精度（文本缺） | 核各消融标值 |
| [pdf:p15] | Fig. 14–15、Sec. VI-G–VII | 第 4 组 4、5、7 分类曲线与精度、3 层 GCN 框图 | 核多分类框图 |
| [pdf:p16] | Eq. (3)–(11)、Fig. 16–17、Table 7 | 分类器公式、连续电路精度、2-D 嵌入与图版 Table 7 | 核求和号与表 7 |
| [pdf:p17] | Fig. 18–19、Eq. (12)–(14)、Table 8 | 两混淆矩阵、评估公式、图版 Table 8 与误分分析 | 核 52 误分口径 |
| [pdf:p18] | Fig. 20、Sec. VIII–IX、Refs. [1]–[6] | 开关电路精度与 2-D 聚类、讨论展望、结论与引文 | 看聚类与局限 |
| [pdf:p19] | Refs. [7]–[53] | AI 电力电子、图论、Y-Matrix、BG 与 GNN 文献 | 溯源基线文献 |
| [pdf:p20] | Refs. [54]–[78] | SPJ、虚拟开关、PyG、电网 GNN 与反混淆文献 | 溯源 SPJ 工具 |
