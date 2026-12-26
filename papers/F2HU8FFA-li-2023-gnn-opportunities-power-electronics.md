# From Graph Theory to Graph Neural Networks (GNNs): The Opportunities of GNNs in Power Electronics

**作者**：Yuzhuo Li, Cheng Xue, Faraz Zargari, Yunwei Ryan Li
**出处**：IEEE Access (Topical Review), Vol. 11, pp. 145067–145084
**年份**：2023
**DOI**：10.1109/ACCESS.2023.3345795
**Zotero key**：F2HU8FFA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：18 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子图论研究已有 50 余年历史，覆盖元件、变换器与系统三级；但面向非欧氏图结构数据，图神经网络（GNN）在电力电子中的通用工作流与场景仍缺乏系统综述 [pdf:p1 Abstract] [pdf:p2–p4 Section I–II]。本文衔接图论演进与 GNN，提出电力电子 GNN 通用工作流，梳理电力电子现有 GNN 与集成电路（IC）可迁移实践，并以高频分布式滤波器逆向设计、IEEE 14/118 节点电压波动预测三项算例展示从变换器级到系统级的应用路径 [pdf:p1 Abstract] [pdf:p3 Section I] [pdf:p8–p12 Section V]。

### 方法机制与综述脉络
1. **图论演进与文献计量（Section II）**：按三层级归纳图论方法——元件级（SiC 多芯片布局、PowerSynth 2 约束图、电路决策图）、变换器级（等效辨识、同构与广义对偶推导、DC–DC 与多端口自动搜索、潜电路分析、故障诊断及统一 FCS-MPC）、系统级（直流配电优化、智能变压器控制、多线圈 WPT 图集法、低压配电网拓扑辨识）[pdf:p3–p4 Section II-A–B, Fig. 2]。基于 IEEE Xplore 统计 2009–2023 年 GNN 发文量（2023 年 7318 篇，含 944 篇 Early Access）及 2018–2023 年主题演化 [pdf:p2 Fig. 1] [pdf:p4–p5 Section II-C, Fig. 3]。
2. **电力电子 GNN 工作流与跨领域迁移（Section III）**：
   - **三阶段工作流**：① 图识别与表征（结构化拓扑与非结构化电/热/磁信号映射为节点/边/图特征或谱图）；② 计算与训练设计（GNN 消息传递生成节点嵌入并接节点/边/图预测头）；③ 损失函数设计（依监督/无监督分类回归任务反向传播更新）[pdf:p5–p6 Section III-A, Fig. 4]。
   - **现有电力电子 GNN 文献**：变换器级含键合图+GCN 分类 [68]、GNN+RL 多端口（6/8/10 端口）拓扑推导 [69]、牵引整流器 IGBT 开路故障先验知识 GCN 与防过平滑改进 [70] [71]；系统级含网状低压直流微电网 GCN 故障定位 [73]、多微电网隐私保护增强 GCN+PPO 电压调节 [74] [pdf:p5–p6 Section III-B]。
   - **IC/电路设计可迁移实践**：电磁仿真与分布式滤波器逆向设计 [75]、射频多模态 GCN/GAT 策略网络 [76]、拓扑/几何双边异构图电路表征 [77]、GAT+DiffPool 版图布局与寄生感知尺寸优化 [78] [79]、异构 GCN 老化估计 [80]、IC 硬件安全 [82] 及跨工艺/拓扑 GCN-RL 与 GIN 迁移学习 [55] [84] [pdf:p6–p7 Section III-C]。
   - **四条演进方向**：身份/位置感知建模、非欧氏神经网络控制、应对非线性/开关精度/宽时间常数/寄生敏感性的设计自动化、谱域 GNN 故障诊断与容错 [pdf:p7 Section III-D]。
3. **GNN 基础与设计空间（Section IV）**：阐明邻域聚合（MEAN/MAX/SUM）消息传递及四项特性（局部/全局上下文感知、置换不变性、强表达力、最优逼近）[pdf:p8 Section IV, Fig. 5]；提出分层设计空间：层内（Linear、BatchNorm、Dropout、Activation、Aggregation）、层间（直连堆叠、跳跃连接）与学习配置（预处理/后处理 MLP 与训练超参）[pdf:p8 Section IV, Fig. 6]。
4. **跨领域应用与九大挑战（Section VI–VII）**：综述药物/材料、Google Maps ETA、PinSage 及交通、无线/IoT、VLSI EDA、电力系统潮流与风光预测等应用 [pdf:p12–p13 Section VI]；归纳九项挑战：领域知识数字化、非欧氏数据集匮乏、图建模与降维、计算复杂度理论缺失、先验规则嵌入、实时低算力实现、超参搜索、约束目标导向与可解释可信 GNN [pdf:p13–p14 Section VII]。

### 精确边界条件
- **已验证范围**：① 3/4/5 谐振器 GHz 级分布式参数滤波器（含 260–290 GHz 目标带通）的监督式 Circuit-GNN 逆向设计 [pdf:p9 Section V-A]；② 基于 OPFLearnData 的 IEEE 14 节点与 118 节点无向图三层 GCN 节点电压越限二分类预测 [pdf:p10–p12 Section V-B–C, Table 1]。
- **显式前置条件**：算例 1 直接沿用文献 [75] 监督式 Circuit-GNN 算法；算例 2 与 3 将节点电压经均值预处理与阈值分类器转为二值标签，采用邻接矩阵转换的稀疏 `edge_index` 输入，且算例 3 在训练时采用节点标签掩码（masked nodes）以提升新图泛化鲁棒性 [pdf:p9–p10 Section V-A–C]。作者明确指出三个算例仅作机会演示，未做深度超参精调 [pdf:p11 Section V-C]。
- **本文未涵盖或未报告**：未在真实开关级电力电子变换器硬件/仿真平台或闭环控制/实时硬件在环（HIL）中开展 GNN 实验验证；算例 1 未报告训练集/测试集样本总数与完整误差分布，仅给出 4/5 谐振器平均 dB 误差与两个示例图；算例 2 与 3 未报告电压越限阈值具体数值、训练/验证/测试划分比例、单次推理耗时，亦未给出与其他 ML/GNN 基线的横向量化对比表 [pdf:p9–p12 Section V]。

## 2. 关键公式、实验配置与核心量化表

### 核心数学表述
全文仅给出 1 个正式编号公式，即图拓扑的邻接矩阵定义 [pdf:p10 Eq. (1)]：
$$A = \begin{bmatrix} a_{11} & \cdots & a_{1n} \\ \vdots & \ddots & \vdots \\ a_{n1} & \cdots & a_{nn} \end{bmatrix}$$
其中节点 $i$ 与节点 $j$ 存在边连接时 $a_{ij}=1$，否则 $a_{ij}=0$；实现时将稀疏矩阵转为标准 `edge_index` 形式输入 GNN [pdf:p10 Section V-B]。其余 GNN 传播与损失函数仅作概念/文字描述，原文未给出显式公式 [pdf:p8 Section IV] [pdf:p10 Section V-B]。

### 实验平台与算例配置
- **计算环境**：算例 1 运行于本地计算机（Intel i9-11980HK 2.60/3.30 GHz + NVIDIA GeForce RTX 3080 Laptop GPU）；算例 2 与算例 3 运行于 Google Colab 环境（具体 GPU 型号原文未报告）[pdf:p8–p9 Section V]。
- **算例 1（高频分布式滤波器逆向设计）**：采用文献 [75] 监督式 GNN，3 层 GNN，节点属性维数 11，边属性维数 20，隐藏层 400 神经元，激活函数 Leaky ReLU，Batch Size = 128，学习率 $2\times 10^{-4}$，训练 117 epochs（约 60 epochs 后趋稳）[pdf:p9 Section V-A, Fig. 8]。
- **算例 2 & 3（微电网/配电网电压波动二分类）**：数据源均为 OPFLearnData [107]，网络架构为 3 层 GCN + Mean 聚合 + 2 层全连接层，损失函数为二元交叉熵（BCE），超参经网格搜索与试错确定 [pdf:p10–p11 Section V-B–C, Table 1]。

### 核心量化结果表（算例 1–3，核自正文及原图 Table 1 / Fig. 10 / Fig. 15 / Fig. 18）

| 算例与任务 | 数据集与图结构 | 模型与关键超参 | 核心实测指标 |
|---|---|---|---|
| **Case 1**：GHz 分布式滤波器逆向设计 [pdf:p9] | 3/4/5 谐振器分布参数滤波器（样本量原文未报告） | 3 层 Circuit-GNN，400 隐藏单元，Leaky ReLU，BS=128，LR=2e-4，117 epochs | 4 谐振器平均误差：训练约 1.1 dB / 验证测试约 1.7 dB；5 谐振器：训练约 1.3 dB / 验证测试约 2.2 dB；260–290 GHz 目标带通实得 255–293 GHz（图注标示 IOU 80.9，插损 0.9 dB）；单次设计耗时数分钟（相对专家数天至数周）[pdf:p9–p10 Fig. 8–10] |
| **Case 2**：微电网节点电压波动预测 [pdf:p10–p11] | PGLIB-Case 14 IEEE，10000 样本，无向图，14 节点 / 20 边，图直径 5，度范围 1–4 [pdf:p11 Table 1] | 3 层 GCN + Mean 聚合 + 2 层 FC，隐层 ReLU / 输出 Sigmoid，Dropout=0.25，BS=64，LR=0.01，约 50 epochs [pdf:p11 Table 1] | 最终分类准确率约 **92.85%**；混淆矩阵（归一化）：实际 Out of Limit 预测正确 0.91 / 误判 0.091，实际 In the Limit 误判 0.67 / 预测正确 0.33 [pdf:p10 Section V-B] [pdf:p11 Fig. 15] |
| **Case 3**：大系统节点电压波动预测 [pdf:p10–p12] | PGLIB-Case 118 IEEE，10000 样本，无向图，118 节点 / 186 边，图直径 14，度范围 1–9 [pdf:p11 Table 1] | 同 Case 2，差异为训练采用节点掩码、LR=0.005、约 200 epochs [pdf:p10 Section V-C] [pdf:p11 Table 1] | 最终分类准确率约 **90.67%**；混淆矩阵（归一化）：实际 Out of Limit 预测正确 0.95 / 误判 0.048，实际 In the Limit 误判 0.24 / 预测正确 0.76 [pdf:p11 Section V-C] [pdf:p12 Fig. 18] |

> **原稿口径微差注记**：① 摘要写为“IEEE-13 bus and 118 bus systems”[pdf:p1 Abstract]，正文 Section V-B、Table 1 及图题实际均为 IEEE 14-bus [pdf:p10–p11]；② Section V 引言列表编号写作 `(1)... (1)... (2)...` 且称 Case 3 扩展自“the first one”，实则扩展自 Case 2 [pdf:p8 Section V] [pdf:p10 Section V-C]；③ Fig. 14 标题写作 `(Case 1, Microgrid with IEEE 14-BUS)`，实际对应 Case 2 [pdf:p11 Fig. 14]；④ Fig. 18 标题写作 `for IEEE 14-bus case`，但位于 Section V-C 且横轴为 0–200 epochs，实际对应 Case 3（IEEE 118-bus）[pdf:p12 Fig. 18]；⑤ Table 1、Table 2、Table 3 均为嵌入式位图表格，PDF 文本层无单元格文字，以上及附录信息均直接核自原页图像 [pdf:p11] [pdf:p14]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 对应章节 / 资产编号 | 页面核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Section I | IEEE Access Topical Review 元数据、摘要与引言开篇 | 核对题名、DOI 与摘要“IEEE-13 bus”微差 |
| [pdf:p2] | Fig. 1、Section I | 2009–2023 GNN 发文趋势与 944 篇 Early Access 期刊环图；GNN 优势 | 核对能源/电力期刊 GNN 发文分布 |
| [pdf:p3] | Section I 续、II-A–B | 全文结构导览；图论基础及元件/变换器级进展 | 追溯图论三层级综述索引 |
| [pdf:p4] | Fig. 2、Section II-B–C、III | 电力电子图论三层级方法总览树状图；文献计量 | 查阅图论三层级经典方法分类 |
| [pdf:p5] | Fig. 3、Section III-A–B | 2018–2023 “graph theory”主题占比图；GNN 工作流与现有文献 | 核查电力电子现有 6 篇 GNN 文献 |
| [pdf:p6] | Fig. 4、Section III-B–C | 电力电子 GNN 工作流与三层级应用映射框图；IC 可迁移 GNN | 直看 Fig. 4 核对全流程与任务映射 |
| [pdf:p7] | Section III-C–D、IV | IC 安全/迁移；电力电子 GNN 四方向与 IC/电力电子四点差异 | 查阅电力电子与 IC 的四项本质差异 |
| [pdf:p8] | Fig. 5–6、Section IV、V | 邻域消息传递示意图；GNN 分层设计空间图；算例平台说明 | 直看 Fig. 5–6 核对 GNN 设计空间 |
| [pdf:p9] | Fig. 7–10、Section V-A | 分布式滤波器图建模、损失曲线、3 谐振器 S21 与 260–290 GHz 设计图 | 核验 Case 1 曲线及 Fig. 10 IOU/插损 |
| [pdf:p10] | Fig. 11、Eq. (1)、V-B–C | 交流耦合微电网 IFC 架构图；邻接矩阵 (1)；14/118 节点设置 | 核对微电网架构、Eq. (1) 与训练差异 |
| [pdf:p11] | Fig. 12–15、Table 1 | IEEE 14 节点工作流、图建模、预测演化、损失/混淆矩阵；**Table 1 位图** | **必看原图**：读 Table 1、Fig. 14 笔误与 Fig. 15 数值 |
| [pdf:p12] | Fig. 16–18、Section VI-A | IEEE 118 节点接线/标签图、预测演化、损失/混淆矩阵；工业应用 | **必看原图**：核查 Fig. 18 笔误与 118-bus 混淆矩阵 |
| [pdf:p13] | Section VI-A–B、VII | 工业与学术跨领域 GNN 应用；九大开放挑战前六项 | 追溯能源/EDA 综述与前六项挑战 |
| [pdf:p14] | Section VII–VIII、Table 2–3 | 后三项挑战、结论；**附录 Table 2（11 算法）与 Table 3（8 数据集）位图** | **必看原图**：读位图 Table 2–3 |
| [pdf:p15] | References [2]–[42] | 图论与基础 GNN 参考文献 | 按编号回查图论原文 |
| [pdf:p16] | References [43]–[82] | 跨领域、电力电子与 IC GNN 参考文献 | 按编号回查 [68]–[82] 原文 |
| [pdf:p17] | References [83]–[126] | GNN 理论、OPFLearnData 与能源/EDA 综述文献 | 回查 [107] 数据集与综述 |
| [pdf:p18] | References [127]–[143]、简介 | 附录数据集文献与四位作者简历 | 核对附录引文与作者背景 |
