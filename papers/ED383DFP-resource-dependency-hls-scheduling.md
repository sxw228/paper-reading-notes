# Resource Dependency-Aware Scheduling for High-Level Synthesis with GNN and SDC

**作者**：Aoxiang Qin, Minghua Shen, Nong Xiao
**出处**：2024 International Conference on Field Programmable Technology (ICFPT)
**年份**：2024
**DOI**：10.1109/ICFPT64416.2024.11113459
**Zotero key**：ED383DFP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高层次综合（HLS）的数据流图（DFG）调度需确定操作执行顺序与时钟周期（CLC），在约束下兼顾延迟与功能单元（FU）占用 [pdf:p1–p2 Sec. I, Sec. II-A]。精确整数线性规划（ILP）可扩展性弱；手工启发式难全局优化；强化学习（RL）或图神经网络（GNN）近似在电路结构变化时精度不稳 [pdf:p1 Sec. I]。差分约束系统（SDC）利用全幺模矩阵在多项式时间内求解线性规划（LP），但经典 SDC 的启发式约束变换会引入多余资源依赖而增大延迟，且消去资源变量后无法在 SDC 内优化资源 [pdf:p1–p3 Sec. I, Sec. III]。

### 方法机制
本文融合双向 GNN 与 SDC 公式，推理分三模块串联 [pdf:p3–p4 Sec. IV-A, Fig. 3]：

1. **GNN 编码器**：含属性分析、消息传递与聚合三阶段 [pdf:p4 Sec. IV-B, Fig. 4]。节点提取 6 维特征（前驱数、后继数、FU 延迟、ASAP 最大 FU 占用、ASAP/ALAP 周期），边提取 1 维特征（源与目的操作周期差），分别按操作总数或延迟约束归一化 [pdf:p4 Sec. IV-B]。消息传递采用双向 GAT，聚合一阶前驱/后继及连边特征，末层汇聚多尺度子图特征以缓解过平滑，再聚合为全局程序图嵌入 [pdf:p4 Sec. IV-B] [pdf:p7 Table I]。
2. **资源依赖生成器**：执行三项辅助任务（均含预处理与后处理） [pdf:p4–p5 Sec. IV-C, Fig. 5, Fig. 6]：
   - **任务 1（定制资源约束）**：MLP 将 $g$ 维图嵌入映射为 $r$ 维（FU 类型数）并经 Sigmoid 归一化至 $[0,1]$；后处理乘 ASAP 资源占用并取整 [pdf:p5 Sec. IV-C]。
   - **任务 2（定制调度优先级）**：MLP 将 $e$ 维节点嵌入映射至 $[0,1]$ 并经 Softmax 输出分布；后处理按概率降序排定顺序，再将违规后置的前驱按 ASAP 周期升序插回对应操作之前 [pdf:p5 Sec. IV-C, Fig. 6]。
   - **任务 3（依赖有效性概率）**：对前驱节点嵌入做同维 MLP 变换后与后继节点嵌入内积，经 Sigmoid 得方向敏感的 $n \times n$ 矩阵 $\mathbf{P}$；后处理置自环 $\mathbf{P}[i][i]=0$，对直接数据依赖及衍生数据依赖（$\text{ALAP}(o_s) < \text{ASAP}(o_d)$）置正反向为 $1$ 与 $0$ [pdf:p5 Sec. IV-C, Fig. 6]。
   - **操作关系感知变换与三重剪枝**：按定制资源约束与优先级检测同 FU 冲突并转为候选资源依赖，再依次剪枝：① 剪除与数据依赖冲突者；② 用 BFS 迭代找环，剪除环中首个源 ASAP 不小于目的 ALAP 的依赖；③ 剪除有效性概率低于随机采样基线概率的依赖 [pdf:p2–p3 Sec. III] [pdf:p5–p6 Sec. IV-C]。
3. **SDC 调度器与迭代重采样**：将剩余资源依赖、数据依赖与延迟约束构造为 SDC，用 COIN-OR Cbc 求解最小延迟 $L$；随后反复重采样基线概率并重跑剪枝与求解，直至达最大迭代数或连续多轮无提升 [pdf:p3–p4 Sec. III, Sec. IV-A] [pdf:p6 Sec. IV-D]。

### 精确边界条件
- **已验证范围**：在 200,000 个合成 DFG（100–300 节点，连边概率 0.5）训练，在 LegUp、HLS-bench 与 PolyBench/C 的 10 个基本块 DFG（B1–B10，111–454 节点，97–387 边，$L_{\text{cp}}$ 为 5–34 CLC）测延迟（CLC 数）与资源（FU 数），均取 10 次均值 [pdf:p7 Sec. V-A, Table II]。
- **显式前置条件**：训练需先求解训练集 ILP 与 ASAP 调度生成标签 [pdf:p6 Sec. IV-E, Fig. 7]；推理假定输入为静态基本块 DFG（实验 $L = 10 L_{\text{cp}}$，默认资源约束为 ASAP 最大占用 $N_f^{\max}$） [pdf:p7 Sec. V-A]；公平对比时对 NeuroSchedule、基础 SDC 与 `No_Res_Const` 分别手动调参资源约束为 $0.24 N_f^{\max}$、未单列系数的手动值及 $0.22 N_f^{\max}$ [pdf:p7–p8 Sec. V-B, Sec. V-C, Sec. V-D]。
- **本文未涵盖或未报告**：未报告推理/求解耗时及与 ILP 的时间对比；未报告重采样最大迭代数、早停步数、BCE 权重 $w$、训练总耗时、验证集划分与各 MLP 宽度；未做 FPGA 综合或上板（无 LUT/FF/DSP/BRAM/主频数据）；未单列各基准 FU 类型延迟明细，未涉及跨基本块或循环流水线 [pdf:p7–p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与监督标签构造
- **通用 SDC 约束形式** [pdf:p2 Sec. II-B]：
  $$a_i x_i - a_j x_j \le b_{i,j}, \quad a_i, a_j \in \{0, 1\},\ b_{i,j} \in \mathbb{Z}^+$$
  系数矩阵全幺模，线性目标下 LP 可在多项式时间内得到最优整数解 [pdf:p2 Sec. II-B] [pdf:p6 Sec. IV-D]。
- **操作依赖与延迟差分约束** [pdf:p6 Sec. IV-D]：
  - 资源依赖与数据依赖 $o_i \to o_j$：$x_i - x_j \le -d_i$（$x_i$ 为操作 $i$ 起始 CLC，$d_i$ 为操作 $i$ 延迟）。
  - 目标延迟约束（限定操作 $o_i$ 在 $[\text{CLC}_1, \text{CLC}_L]$ 内完成）：$x_i - L \le 1 - d_i$。
- **三任务训练标签与总损失**（三项损失相加构成总损失） [pdf:p6 Sec. IV-E, Fig. 7]：
  - 归一化资源约束标签：对每种 FU 取 ILP 调度资源占用除以 ASAP 调度资源占用；损失采用 L1Loss：$\ell_{L1}(x, y) = \frac{1}{n}\sum_{i=1}^{n} |y_i - f(x_i)|$。
  - 优先级分布标签：对拓扑排序结果按 ILP 调度 CLC 升序重排后经 Softmax 映射；损失采用 KLDivLoss：$\ell_{KL}(x, y) = \frac{1}{n}\sum_{i=1}^{n} y_i (\log y_i - \log x_i)$。
  - 依赖有效性标签：同 FU 且 $x_j > x_i$ 视为有效，按每个起始 CLC 分层仅保留最小周期差依赖（其余可由后续周期传递推导）；因有效样本仅占 5%–10%，采用加权 BCEWithLogitsLoss：$\ell_{BCE}(x, y) = \frac{1}{n}\sum_{i=1}^{n} -(w \cdot y_n \cdot \log \sigma(x_n) + (1 - y_n)\cdot \log(1 - \sigma(x_n)))$（原稿公式求和下标为 $i$ 而被加项写作 $x_n, y_n$，保留原稿写法注记）。

### 实验配置与超参数
- **软件与硬件平台**：PyTorch 实现，RAdam 优化器，ILP 与 SDC 均由 COIN-OR Cbc 求解；训练运行于 Linux 服务器（NVIDIA Titan V GPU、24 核 2.30 GHz Intel Xeon CPU、64 GB 内存） [pdf:p7 Sec. V-A]。
- **模型超参数** [pdf:p7 Table I]：训练轮数 $N = 100$，批大小 16，激活与归一化函数为 LeakyReLU、Sigmoid 与 Softmax，GNN 类型为双向 GAT，GNN 层数 $K = 6$，GNN 隐藏层配置列为 `{7x32, 32x32, 32x32, 32x64}`（原稿表中共列 4 组维度，未展开说明与 $K=6$ 的对应关系），学习率 $\eta = 10^{-3}$。
- **对比基线与消融项** [pdf:p7–p8 Sec. V-B, Sec. V-C, Sec. V-D]：ML 基线为 DeepRL（RL 调度）与 NeuroSchedule（GNN 列表调度）；LP 基线为基础 SDC 与最优 ILP；消融项为 `No_Res_Const`（去掉定制资源约束，手动设为 $0.22 N_f^{\max}$）与 `Validity_only`（仅用有效性概率 $\ge 0.5$ 直接判定资源依赖）；超参对照包括 GNN 类型（GCN、GINE 对比 GAT）与消息传递层数（3 层、9 层对比 6 层）。

### 核心量化结果汇总表（10 个基准 B1–B10、10 次试验均值）

| 对比对象 | 对照设置说明 | 本文方法延迟变化 | 本文方法资源占用变化 | 依据位置 |
| --- | --- | --- | --- | --- |
| DeepRL（RL） | 默认设置 | 平均降低 6.8% | 平均降低 38.7% | [pdf:p7 Sec. V-B, Fig. 8] |
| NeuroSchedule（GNN） | 手动调参 $0.24 N_f^{\max}$ | 平均降低 8.5% | 平均降低 0.7% | [pdf:p7 Sec. V-B, Fig. 8] |
| NeuroSchedule（未调参） | 默认资源约束 | 原文未单列 | 对手高出本文 300.7% | [pdf:p7 Sec. V-B] |
| 基础 SDC | 手动调参资源约束 | 平均降低 17.1% | 平均降低 0.7% | [pdf:p7 Sec. V-C] [pdf:p8 Fig. 9] |
| 基础 SDC（未调参） | 默认资源约束 | 原文未单列 | 对手高出本文 300.7% | [pdf:p7 Sec. V-C] |
| 最优 ILP | 全解空间精确求解 | 平均增加 12.3% | 平均降低 14.0% | [pdf:p8 Sec. V-C, Fig. 9] |
| `No_Res_Const`（消融 1） | 去掉任务 1，手动设 $0.22 N_f^{\max}$ | 平均降低 6.1% | 持平（相同资源占用） | [pdf:p8 Sec. V-D, Fig. 10] |
| `Validity_only`（消融 2） | 仅任务 3，阈值 $\ge 0.5$ 直接判定 | 平均降低 15.4% | 平均降低 70.84% | [pdf:p8 Sec. V-D, Fig. 10] |
| 双向 GCN（超参对照） | 替换 GAT | 平均降低 36.4% | 平均增加 3.8% | [pdf:p8 Sec. V-D] |
| 双向 GINE（超参对照） | 替换 GAT | 平均降低 22.4% | 平均降低 45.8% | [pdf:p8 Sec. V-D] |
| 3 层双向 GAT（超参对照） | 替换 6 层 | 平均降低 37.6% | 平均降低 0.7% | [pdf:p8 Sec. V-D] |
| 9 层双向 GAT（超参对照） | 替换 6 层 | 平均降低 53.9% | 平均降低 32.9% | [pdf:p8 Sec. V-D] |

**原稿图表口径注记**：在 Fig. 10 (b) 柱状图中，绿色柱（图例标注 `No_Res_Const`）在多数基准上显著高于黄色柱（`Ours`）与蓝色柱（`Validity_only`），而蓝色柱与黄色柱接近，在 Fig. 10 (a) 中绿色柱在 B6、B8 等基准也高于蓝色柱；这与 Sec. V-D 正文描述（`No_Res_Const` 资源与本文持平、延迟仅高 6.1%，而 `Validity_only` 资源高出、本文降 70.84% 资源与 15.4% 延迟）存在图例颜色与文字反向对应的现象，回查时须以原文对照核实 [pdf:p8 Sec. V-D, Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 主要章节与视觉资产 | 页面核心内容 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 题名、Abstract、Sec. I | 书目信息、问题背景、RL 与 GNN 与 SDC 局限、三任务构想与核心降幅摘要 | 核对 ICFPT 2024 归属与引言立论 |
| [pdf:p2] | Fig. 1、Sec. II、Sec. III（前半） | 三类约束调度示例；SDC 全幺模性背景；9 节点动机例题与基础 SDC 缺陷 | 理解资源依赖约束与动机例题前四步 |
| [pdf:p3] | Fig. 2、Sec. III（后半）、Sec. IV-A | 动机例题三联对比图（最优、SDC、本文方法）；方法总体概述 | 核对启发式失真与三步剪枝、重采样 |
| [pdf:p4] | Fig. 3、Fig. 4、Sec. IV-A–C | 推理与训练总框图（图内拼写微瑕 `Prunning`、`LP Sover`）；GNN 编码器结构 | 复现数据流、双向消息传递与 6 节点 1 边特征 |
| [pdf:p5] | Fig. 5、Fig. 6、Sec. IV-C(1)–(2) | 三任务预处理网络图（Fig. 5 (c) 标 `MLP n→n`）与后处理规则示例 | 核对优先级修复与 $\mathbf{P}$ 矩阵掩码修正 |
| [pdf:p6] | Fig. 7、Sec. IV-C(3)–E | 三重剪枝；SDC 约束公式；ILP 与 ASAP 三任务标签生成图与三项损失公式 | 复现监督标签、SDC 公式与损失函数 |
| [pdf:p7] | Table I–II、Fig. 8、Sec. V-A–C | 超参表、10 基准统计表（B1–B10）、训练平台、与 DeepRL 与 NeuroSchedule 柱图 | 核对超参、基准规模与 ML 基线对比 |
| [pdf:p8] | Fig. 9–10、Sec. V-C–VII | 与基础 SDC、ILP 及消融对比柱图（含 Fig. 10 图例与正文反向对应）；超参消融与结论 | 核对 LP 基线与消融，回查 Fig. 10 差异 |
| [pdf:p9] | References（[1]–[20]） | 20 篇参考文献（ILP、SDC、DeepRL、NeuroSchedule、Cbc 与基准套件出处） | 追溯基线与基准来源 |
