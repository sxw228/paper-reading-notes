# Ansor: Generating High-Performance Tensor Programs for Deep Learning

**作者**：Lianmin Zheng, Chengfan Jia, Minmin Sun, Zhao Wu, Cody Hao Yu, Ameer Haj-Ali, Yida Wang, Jun Yang, Danyang Zhuo, Koushik Sen, Joseph E. Gonzalez, Ion Stoica
**出处**：Proceedings of the 14th USENIX Symposium on Operating Systems Design and Implementation (OSDI '20), pp. 863–879
**年份**：2020
**DOI**：未报告
**Zotero key**：M99XG4W2
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：18 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多硬件平台与新型深度学习算子使手工调优核库（cuDNN、MKL-DNN）代价高昂；现有搜索式编译存在两类瓶颈：模板驱动搜索（AutoTVM、FlexTensor）依赖人工模板（TVM 模板超 15K 行），结构受限且难跨多算子融合 [pdf:p2–p3 Sec. 1–2]；序列构造式搜索（Halide auto-scheduler）对不完整程序做束搜索早剪枝，但完整程序训练的代价模型在不完整程序上排序退化（图 3 成对准确率降至 50%、top-10 召回率降至 0%），且难对齐新增节点步数 [pdf:p4 Sec. 2, Fig. 2–3]。此外，整网含数十子图（ResNet-50 为 29 个），均分预算浪费于非瓶颈子图 [pdf:p10 Sec. 6]。

### 方法机制
Ansor 用 Relay 将 ONNX/TensorFlow PB 划分子图 DAG，由三大模块闭环生成程序并下沉至 TVM IR 输出代码（C++ 核心 12K 行：搜索策略 3K、基础设施 9K）[pdf:p5 Fig. 4]、[pdf:p11 Sec. 7]：
1. **分层程序采样器**：解耦高层结构（Sketch）与底层细节（Annotation）[pdf:p5–p6 Sec. 3–4]。Sketch 按输出到输入拓扑序维护 $\sigma=(S,i)$，递归应用规则至 $i=0$，典型子图产出 <10 个 Sketch [pdf:p6 Sec. 4.1]。CPU 含 6 条规则（跳过、强制内联、多级分块 `SSRSRS`、分块融合消费者、写缓存、归约因子分解 `rfactor`）并支持自定义；GPU 用 `SSSRRSRS`（前三层空间分块绑 `BlockIdx`、virtual thread、`ThreadIdx`）并增共享内存缓存与跨线程归约 2 条规则 [pdf:p6–p7 Sec. 4.1, 4.3, Table 1]。随机标注均匀采样分块尺寸、并行、向量化与展开，微调计算位置，并在编译期重写常量权重布局（零运行时开销）[pdf:p7 Sec. 4.2, Fig. 5]。
2. **性能微调器**：迭代运行进化搜索与 GBDT 代价模型。以新采样和历史高分程序为初始种群，按预测吞吐量采样父代，执行 5 类乱序重写：分块尺寸变异（总乘积不变）、并行粒度变异、Pragma 变异（如 `auto_unroll_max_step=N`）、计算位置变异、节点级交叉（合并重写历史并做依赖校验）[pdf:p8–p9 Sec. 5.1]。选高分候选实测后用全部历史样本（整网典型 <30,000）全量重训 GBDT [pdf:p9 Sec. 5.2]。
3. **任务调度器**：单子图单批生成与实测为 1 单位时间，轮询预热至 $t=(1,\dots,1)$ 后，按近似梯度 $|\partial f/\partial t_i|$（结合历史斜率、乐观下界及相似任务峰值算力）选潜力最大子图，辅以 $\varepsilon$-greedy 探索 [pdf:p10–p11 Sec. 6]。

### 精确边界条件
- **已验证范围**：仅评测 `float32` 推理 [pdf:p11 Sec. 7]；覆盖 Intel CPU、NVIDIA V100 GPU、ARM Cortex-A53（Raspberry Pi 3b+）；10 单算子（80 用例）、2 子图（ConvLayer、TBS）、5 整网（ResNet-50、MobileNet-V2、3D-ResNet-18、DCGAN、BERT），批大小 1/16（ARM 仅 1）[pdf:p11–p13 Sec. 7.1–7.3]。
- **显式前置条件**：计算图张量形状须静态已知；仅支持稠密算子；常量布局重写面向推理期常量权重；单机整网调优需数小时离线时间 [pdf:p7 Sec. 4.2]、[pdf:p14 Sec. 7.4]、[pdf:p15 Sec. 9]。
- **本文未涵盖或未报告**：不支持动态/符号形状与稀疏算子（如 SpMM）；未直接生成 Intel VNNI、NVIDIA Tensor Core、ARM Dot 等低/混合精度特殊指令（依赖 LLVM/NVCC）；未与更广泛图级优化联合搜索 [pdf:p15 Sec. 8–9]。代价模型特征清单、算子形状表及梯度推导指向扩展版 arXiv:2006.06762 附录，未载于本版；超参数 $\alpha, \beta, \Delta t, \varepsilon$ 与进化代数/种群大小具体值未报告 [pdf:p9–p11 Sec. 5.2, 6.2, 7.1]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
1. **代价模型加权平方误差损失** [pdf:p9 Sec. 5.2]：$\text{loss}(f, P, y) = w_p (\sum_{s \in S(P)} f(s) - y)^2 = y (\sum_{s \in S(P)} f(s) - y)^2$，其中 $S(P)$ 为程序 $P$ 最内层非循环赋值语句集，$f(s)$ 为 GBDT 单语句预测分，$y \in [0,1]$ 为同 DAG 归一化实测吞吐量且直接作权重 $w_p=y$。
2. **多任务调度目标** [pdf:p10 Sec. 6.1, Table 2]：总计 $n$ 个任务，分配向量 $t \in \mathbb{Z}^n$，任务 $i$ 最低延迟 $g_i(t)$、出现次数 $w_i$；单网目标 $f=\sum_{i=1}^n w_i g_i$。多网（$m$ 个网络，任务集 $S(j)$、约束 $L_j$、参考延迟 $B_j$、早停阈值 $ES(g_i,t)$）目标为 $f_1 = \sum_{j=1}^m \sum_{i \in S(j)} w_i g_i(t)$，$f_2 = \sum_{j=1}^m \max(\sum_{i \in S(j)} w_i g_i(t), L_j)$，$f_3 = -(\prod_{j=1}^m \frac{B_j}{\sum_{i \in S(j)} w_i g_i(t)})^{1/m}$，$f_4 = \sum_{j=1}^m \sum_{i \in S(j)} w_i \max(g_i(t), ES(g_i, t))$。（*原稿笔误*：Sec. 6.1 左栏目标函数写作 `g_3(t)`，右栏为 `g_n` [pdf:p10 Sec. 6.1]。）
3. **近似梯度** [pdf:p10 Sec. 6.2]：$\frac{\partial f}{\partial t_i} \approx \frac{\partial f}{\partial g_i}\big(\alpha \frac{g_i(t_i)-g_i(t_i-\Delta t)}{\Delta t} + (1-\alpha)\min(-\frac{g_i(t_i)}{t_i}, \beta \frac{C_i}{\max_{k \in N(i)} V_k} - g_i(t_i))\big)$，每轮选 $\arg\max_i |\partial f/\partial t_i|$；$\Delta t$ 为回看窗口，$N(i)$ 为相似任务集，$C_i$ 为浮点运算量，$V_k$ 为任务 $k$ 实测 FLOPS。
4. **Top-$k$ 召回率** [pdf:p4 Footnote 1]：$\text{recall@}k = |G \cap P| / k$（$G, P$ 分别为真实与预测 top-$k$ 集）。

### 实验平台、基线与预算
- **硬件与微差**：V100 GPU；ARM 4-core Cortex-A53@1.4GHz（RPi 3b+）；Intel CPU 在 Sec. 7 总述为 18-core Platinum 8124M@3.0 GHz [pdf:p11 Sec. 7]，而 Fig. 6/8 图注为 20-core Intel-Platinum-8269CY [pdf:p12 Fig. 6, 8]（*原稿口径微差并列注记*）。§7.1–7.2 因 Halide 缺 AVX-512 代价模型而关闭 AVX-512；§7.3 整网在 Intel CPU 上全框架开启 AVX-512 [pdf:p11 Sec. 7.1]、[pdf:p13 Sec. 7.3]。
- **基线与预算**：单算子/子图对比 PyTorch v1.5、Halide auto-scheduler（`1f875b0`，GPU 未测）、FlexTensor（`7ac302c`，不支持 NRM 与 TBS）、AutoTVM（`69313a7`），每用例至多 1,000 次实测 [pdf:p11–p12 Sec. 7.1–7.2]。整网对比 PyTorch v1.5（TorchScript）、TF v2.0、TensorRT v6.0（TF 集成）、TF Lite v2.0（ARM 不支持 3D-ResNet 与 DCGAN）、AutoTVM，每网至多 $1,000 \times n$ 次实测 [pdf:p12–p13 Sec. 7.3, Footnote 2]。

### 核心量化结果表

| 评测维度 | 对比对象 / 条件 | 原文明确报告的量化结果 | 出处 |
|---|---|---|---|
| 单算子性能（80 用例，Intel CPU 关 AVX-512） | 现有搜索框架与 PyTorch | 全部最优或并列最优；相对现有搜索框架加速 **1.1–22.5×**（柱图无标值） | [pdf:p11–p12 Fig. 6] |
| 子图性能（ConvLayer、TBS，CPU & V100） | 手动库与现有搜索框架 | 加速 **1.1–14.2×**（柱图无标值） | [pdf:p12 Fig. 8] |
| 整网性能（5 网 × 3 平台，CPU 开 AVX-512） | 最优替代方案 / AutoTVM | 相对最优替代最高加速：Intel CPU **3.8×**、ARM **2.6×**、V100 **1.7×**；相对 AutoTVM **1.0–21.8×** | [pdf:p2 Abstract]、[pdf:p13 Fig. 9] |
| 权重布局重写（ResNet-50，Intel CPU） | 启用 vs. 关闭 | 约 **40%** 性能提升 | [pdf:p13 Sec. 7.3] |
| 搜索实测次数（匹配 AutoTVM，CPU BS=1） | AutoTVM vs. Ansor | ResNet-50: 21,220 vs. 6,403 (**3.3×**); MobileNet-V2: 31,272 vs. 1,892 (**16.5×**); 3D-ResNet: 5,158 vs. 1,927 (**2.7×**); DCGAN: 3,003 vs. 298 (**10.1×**); BERT: 6,220 vs. 496 (**12.5×**) | [pdf:p14 Table 3a] |
| 搜索挂钟时间（匹配 AutoTVM，CPU BS=1） | AutoTVM vs. Ansor（秒） | ResNet-50: 39,250 vs. 4,540 (**8.6×**); MobileNet-V2: 58,468 vs. 660 (**88.6×**); 3D-ResNet: 7,594 vs. 2,296 (**3.3×**); DCGAN: 4,914 vs. 420 (**11.7×**); BERT: 12,007 vs. 266 (**45.1×**) | [pdf:p14 Table 3b] |
| 代价模型质量（ResNet-50 CPU，20k/5k 划分） | 5,000 测试样本 | RMSE **0.079**，$R^2$ **0.958**，成对准确率 **0.851**，recall@30 **0.624** | [pdf:p14 Sec. 7.5, Fig. 11] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与视觉/文本资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | OSDI '20 封面页 | 题名、12 作者与机构、会议日期与 ISBN | 核对出处与署名 |
| [pdf:p2] | Abstract、Sec. 1 | 背景、三大挑战及 3.8×/2.6×/1.7× 最高加速 | 定位立意与声明 |
| [pdf:p3] | Sec. 1–2、Fig. 1 | 4 条贡献；Fig. 1 矩阵乘定义；模板痛点（15K+ 行） | 核对输入与模板局限 |
| [pdf:p4] | Sec. 2、Fig. 2–3、Fn. 1 | Fig. 2 搜索对比（笔误 `Serach`）；Fig. 3 排序曲线；Fn. 1 recall@k | 引用范式对比或失准曲线 |
| [pdf:p5] | Sec. 3–4、Fig. 4 | Fig. 4 系统架构与反馈回路（笔误 `opimized`） | 梳理数据与反馈流 |
| [pdf:p6] | Table 1、Sec. 4.1 | Table 1 6 条 CPU Sketch 规则；4 谓词与 `SSRSRS`（笔误 `IsStrictInliable`、`i>1`） | 核对 $\sigma=(S,i)$ 与规则 |
| [pdf:p7] | Sec. 4.1–4.3 | 3 条推导式；随机标注与权重布局重写；GPU `SSSRRSRS` 及 2 规则 | 查验 CPU/GPU 分块 |
| [pdf:p8] | Fig. 5、Sec. 5–5.1 | Fig. 5 2 输入→3 Sketch→4 采样伪代码（笔误 `TILE_I1`/`C[i,j]`） | 理解 DAG 到程序变换 |
| [pdf:p9] | Sec. 5.1–5.2 | 4 变异+节点级交叉；GBDT 粒度与加权损失式 | 核对进化算子与损失 |
| [pdf:p10] | Sec. 6–6.2、Table 2 | Table 2 多网目标 $f_1$–$f_4$；近似梯度式与预热（笔误 `g_3(t)`） | 查验调度目标与梯度 |
| [pdf:p11] | Sec. 6.2、Sec. 7–7.1 | $\varepsilon$-greedy；C++ 12K 实现；18-core 8124M；单算子 1.1–22.5× | 核对平台与单算子归因 |
| [pdf:p12] | Fig. 6–8、Sec. 7.1–7.3 | Fig. 6 单算子（20-core 8269CY）；Fig. 7 消融；Fig. 8 子图（1.1–14.2×） | 对比柱高与单算子消融 |
| [pdf:p13] | Fig. 9–10、Sec. 7.3、Fn. 2 | Fig. 9 三平台 5 网柱图；Fig. 10 整网消融；布局重写 40% 收益 | 查验跨平台吞吐与消融 |
| [pdf:p14] | Sec. 7.4–7.5、Table 3、Fig. 11 | Table 3 实测次数与挂钟时间；Fig. 11 散点/排序图；4 项精度（笔误 `archives`） | 引用时间表或核查散点 |
| [pdf:p15] | Sec. 8–11 | 相关工作；动态形状/稀疏算子/特殊指令三局限；合入 Apache TVM | 核对显式边界与相关工作 |
| [pdf:p16] | References [1]–[19] | 参考文献（TensorFlow、Halide、TVM、AutoTVM 等） | 追溯基线文献 |
| [pdf:p17] | References [20]–[41] | 参考文献（MKL-DNN、TensorRT、PyTorch 等） | 追溯框架与模型文献 |
| [pdf:p18] | References [42]–[60] | 参考文献（Relay、rfactor、扩展版 [58]、FlexTensor 等） | 追溯扩展版与竞品 |
