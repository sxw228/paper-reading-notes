# HGBO-DSE: Hierarchical GNN and Bayesian Optimization based HLS Design Space Exploration

**作者**：Huizhen Kuang, Xianfeng Cao, Jingyuan Li, Lingli Wang
**出处**：2023 International Conference on Field Programmable Technology (ICFPT)（pp. 106–114）
**年份**：2023
**DOI**：10.1109/icfpt59805.2023.00017
**Zotero key**：6JSNDWH8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
针对高层次综合（HLS）指令配置空间呈指数爆炸、既有研究缺少算子级细粒度优化、RTL 实现前难以准确估计布局布线后 PPA 以及多目标权衡耗时的问题，本文提出自动化设计空间探索框架 HGBO-DSE，在函数、循环、数组与算子四个层级搜索帕累托最优指令配置 [pdf:p1 Sec. I]。

### 方法机制
HGBO-DSE 包含训练、推理与 DSE 三种模式，由 TDM、HGP 与 BOME 三大模块及数据集生成器组成 [pdf:p3 Sec. III Fig. 1]：
1. **树状设计空间建模器（TDM）**：解析用户编写的 `config.yaml` 与 `params.yaml`，覆盖 Vitis HLS 四级指令空间 [pdf:p3 Table I] [pdf:p4 Sec. IV-B]。针对嵌套循环指令依赖（如外层循环流水线化会自动完全展开内层循环），TDM 将其建模为树结构并剪除无效配置，以字典供 BOME 调用；以 `gemm`（展开因子 $N=4$）为例，总配置空间由 $5.9 \times 10^{10}$ 缩减至 $1.2 \times 10^{10}$ [pdf:p4 Sec. IV-B Fig. 2]。
2. **层次图神经网络预测器（HGP）**：将布局布线后 PPA 预测建模为图级回归任务 [pdf:p2 Sec. II-A]。数据集生成器随机采样配置并生成 Tcl 脚本，经 Vitis HLS 输出 `.adb` 中间表示、RTL 与 HLS 报告，再经 Vivado 实现提取真实 PPA；图构造器将 `.adb` 解析为含 8 类节点特征（类别独热编码、数值直入）与二进制边特征（边类型、是否回边）的 CDFG [pdf:p4–p5 Sec. V-A–B Table II Fig. 3]。相比既往平坦池化（flat pooling）GNN，HGP 堆叠 3 个“GraphSAGE + ReLU + SAGPool（$k=0.5$）”块逐层粗化图，各层经 Readout 聚合相加后，与 HLS 报告全局特征（资源与关键路径延迟）拼接，经三层 MLP 回归器输出 PPA 预测 [pdf:p2 Sec. II-A] [pdf:p5 Sec. V-C Fig. 4]。
3. **贝叶斯优化多目标探索引擎（BOME）**：联合优化功耗、时钟周期延迟（latency）、关键路径延迟（delay）与面积（area）[pdf:p3 Sec. II-C] [pdf:p8 Sec. VII-C]。BOME 支持浮点（FE）与离散（DE）两种指令编解码 [pdf:p6 Sec. VI-A Fig. 6]；初始采样采用增强拉丁超立方采样（EnhancedLHS），5 轮迭代最大化最小点距 `maxminDist` [pdf:p6 Sec. VI-B Alg. 1]；搜索过程以 MOTPE 为代理模型、EHVI 为采集函数，通过非支配排序与贪婪超体积子集选择划分 $D_l$ 与 $D_g$，最大化 $l(x_i)/g(x_i)$ 迭代选点，并以 HGP 推理替代 Vivado 完整实现流加速评估 [pdf:p2–p3 Sec. II-B] [pdf:p6–p7 Sec. VI-C Alg. 2 Fig. 5]。

### 精确边界条件
- **已验证范围**：10 个 MachSuite 公开基准（参数维度 25 至 72），工具链为 Vitis HLS 2022.1 与 Vivado 2022.1，目标器件 Xilinx Virtex-7 VC707（`xc7vx485tffg1761-2`），目标频率 100 MHz；标准数据集共 10,000 样本（每基准随机采样 1,000 组）[pdf:p7 Sec. VII-A Table III]。
- **显式前置条件**：TDM 需用户手工提供 `config.yaml` 与 `params.yaml`；循环展平仅适用于完美或半完美循环 [pdf:p3–p4 Sec. IV-A–B]。HGP 推理依赖 Vitis HLS 生成的 `.adb` 及 HLS 报告全局特征，仍需执行至 HLS 阶段，省去的是后端 Vivado 实现阶段 [pdf:p3 Fig. 1] [pdf:p5 Sec. V-C]。
- **本文未涵盖或未报告**：未报告运行平台（CPU、GPU、内存与并行度）、HGP 参数量、单次推理与训练耗时及 10,000 样本采集总耗时 [pdf:p7–p8 Sec. VII]；未报告 BOME 的 $N_i$、$N_t$、$n_c$、$\gamma$ 超参及面积公式中各资源具体权重 [pdf:p6–p8 Sec. VI–VII]；未明确 80% 训练与 20% 测试划分是否含跨未见应用泛化，亦未验证其他 FPGA 器件或频率 [pdf:p7 Sec. VII-A–B]；未单列 Table VI 与 Table VII 中 BOME+HGP 帕累托解经 Vivado 复核的误差 [pdf:p8 Sec. VII-C–D]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **MOTPE 与 EHVI** [pdf:p2–p3 Eq. (2)–(3)]：按分位集 $Y^*$（$P((y \prec Y^*) \lor (y \parallel Y^*)) = \gamma$）将样本密度拆为 $l(x_i)$ 与 $g(x_i)$，采集函数 $\text{EHVI}_{Y^*} \propto (\gamma + (1-\gamma)g(x_i)/l(x_i))^{-1}$，最大化等价于最大化 $l(x_i)/g(x_i)$。
- **GraphSAGE、SAGPool 与 Readout** [pdf:p5 Eq. (5)–(8)]：
  $$h_v^l = \sigma(W^l \cdot \text{concat}(h_v^{l-1}, \text{mean}(h_u^{l-1}, \forall u \in N(v)))), \quad Z = \sigma(\tilde{D}^{-\frac{1}{2}} \tilde{A} \tilde{D}^{-\frac{1}{2}} X \Theta)$$
  $$idx = \text{top-rank}(Z, \lceil kN \rceil), \quad Z_{\text{mask}} = Z_{idx}, \quad r^l = \frac{1}{N^l}\sum_{i=1}^{N^l} x_i^l \parallel \max_{i=1}^{N^l} x_i^l$$
  其中 $\tilde{A}$ 为含自环邻接矩阵，$\tilde{D}$ 为度矩阵，HGP 取池化比 $k=0.5$ [pdf:p5 Sec. V-C]。*原稿微差*：Eq. (8) 含 $1/N^l$ 均值系数而正文称为 summation；正文取 $k=0.5$ 而 Fig. 4(b) 示意节点数为 $14 \to 10 \to 7 \to 4$ [pdf:p5 Sec. V-C Fig. 4]。
- **损失与评估指标** [pdf:p7 Eq. (9)] [pdf:p8 Eq. (10)]：HGP 采用 Huber 损失 $L_\delta(y, \hat{y})$（$\delta = 1$）；BOME 采用参考集平均距离 $\text{ADRS}(\Gamma, \Omega) = \frac{1}{|\Gamma|} \sum_{\gamma \in \Gamma} \min_{\omega \in \Omega} f(\gamma, \omega)$ 及相对 Vitis HLS 默认实现归一化的 PLDA（功耗、延迟、关键路径延迟与面积之积）。

### 实验配置与基线
- **数据与工具**：10 个 MachSuite 基准（`aes`、`bfs_bulk`、`fft_strided`、`gemm_ncubed`、`md_knn`、`nw`、`sort_radix`、`spmv_ellpack`、`stencil3d`、`viterbi`），10,000 样本标签跨度为功耗 0.241–3.334 W、关键路径 1.481–11.875 ns、LUT 19–107,717、FF 26–87,312、DSP 0–540、BRAM 0–384；基于 PyTorch Geometric 与 Optuna 实现（脚注 1 提供开源代码）[pdf:p2 Sec. I] [pdf:p7 Sec. VII-A Table III]。
- **训练与对比**：80% 训练、20% 测试，500 epochs，batch size 32，Adam（初始学习率 0.005，每 10 epochs 衰减因子 0.001）；HGP 对比 PowerGear、扩展后的 IronMan-Pro、PNA-R 及消融变体（HGP+SAGE、HGP+TF+GF、HGP+SAGE+GF）；BOME 对比 SA、NSGA-II、编码采样消融（MOTPE-D、MOTPE-F、MOTPE-FL）及实现流评估（BOME+IMPL）[pdf:p7–p8 Sec. VII-B–D]。

### 核心量化结果汇总
1. **HGP 测试集预测误差**（Table IV；`—` 表示原文未报告）[pdf:p7 Table IV]：

| 模型 | LUT MAPE (%) | FF MAPE (%) | CP MAPE (%) | Power MAPE (%) | DSP MAE | BRAM MAE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| PowerGear | — | — | — | 7.64 | — | — |
| IronMan-Pro | 16.53 | 19.99 | 10.49 | 8.83 | 6.58 | 1.63 |
| PNA-R | 16.96 | 17.42 | **3.97** | — | — | — |
| HGP+SAGE | 11.15 | 11.35 | 7.08 | 8.32 | 3.86 | 0.30 |
| HGP+TF+GF | 8.88 | 4.84 | 6.28 | 7.88 | 1.32 | 0.11 |
| **HGP+SAGE+GF** | **7.72** | **4.21** | 5.39 | **7.39** | **0.57** | **0.09** |

*口径注记*：摘要与引言“4.21%~7.72%”对应 HGP+SAGE+GF 四项 MAPE，DSP 与 BRAM 因含零值改用 MAE [pdf:p1 Abstract] [pdf:p7 Sec. VII-B]。

2. **BOME 多目标 DSE 质量与加速**（10 基准均值，Table V–VII；`—` 表示原文未报告或无对应基准）[pdf:p8 Table V–VII]：

| 方法 | 平均 ADRS | 较 SA 降幅 | 较 NSGA-II 降幅 | 平均归一化 PLDA | 较 Vitis HLS | 较 SA | 较 NSGA-II | 平均耗时 (min) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SA | 1.6459 | — | — | 1.6251 | — | — | — | — |
| NSGA-II | 0.2306 | — | — | 0.6544 | — | — | — | — |
| MOTPE-D | 0.1872 | 88.63% | 18.85% | 0.5852 | 41.48% | 63.99% | 10.58% | — |
| MOTPE-F | 0.1288 | 92.17% | 44.15% | 0.4987 | 50.13% | 69.31% | 23.80% | — |
| **MOTPE-FL (BOME+HGP)** | **0.0881** | **94.65%** | **61.81%** | **0.4551** | **54.49%** | **72.00%** | **30.47%** | **31** (17–70) |
| BOME+IMPL | — | — | — | 0.4719 | — | — | — | 425 (323–696) |

*口径注记*：BOME+HGP 较 BOME+IMPL 加速 8×（`viterbi`）至 24×（`md_knn`），均值 14×；正文所称 PLDA 改善 1.68% 系两均值绝对差值（$0.4719 - 0.4551 = 0.0168$），Table VI 改善百分比为相对降幅 [pdf:p8 Sec. VII-C–D]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与视觉资产 | 页面核心事实 | 建议直看原页场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、Abstract、Sec. I | ICFPT 2023 题录与摘要核心指标；四级 DSE 动机与既有工作梳理 | 核对作者单位、DOI 与摘要数值口径 |
| [pdf:p2] | Sec. I 贡献、Sec. II-A–B、Eq. (1)–(2) | 四项贡献与开源脚注；GNN 消息传递与池化对比；MOTPE 密度定义 | 核对开源链接、资助号及 Eq. (2) 定义 |
| [pdf:p3] | Sec. II-B–C、Eq. (3)–(4)、Sec. III、Fig. 1、Table I | EHVI 与多目标问题定义；Fig. 1 框架总图；Table I Vitis HLS 四级指令表 | 查 Fig. 1 三模式数据流与 Table I 全指令集 |
| [pdf:p4] | Sec. IV-B、Fig. 2、Sec. V-A–B、Fig. 3 | `config.yaml` 标签；Fig. 2 `gemm` 树剪枝；Fig. 3 数据集生成器流程 | 文本层 Fig. 2(b) 数学字符乱码，须看原图核组合数 |
| [pdf:p5] | Table II、Sec. V-C、Fig. 4、Eq. (5)–(8) | Table II 节点特征；Fig. 4 HGP 与 SAGPool 结构；Eq. (5)–(8) 公式 | 核对 HGP 拓扑及 Eq. (8) 公式与正文微差 |
| [pdf:p6] | Sec. VI、Fig. 5–6、Alg. 1–2 | Fig. 5 BOME 流程；Fig. 6 编解码示意；Alg. 1–2 EnhancedLHS 与 DSE 伪代码 | 复核伪代码细节（正文 `dist` 与 Alg. 2 `dict` 差异） |
| [pdf:p7] | Sec. VII-A–B、Table III–IV、Eq. (9) | VC707 实验平台；Table III 10 基准统计；Huber 损失；Table IV 误差对比 | 查核 10 基准维度、数据集跨度与 Table IV 明细 |
| [pdf:p8] | Sec. VII-C–D、Eq. (10)、Table V–VII、Sec. VIII | ADRS 与 PLDA；Table V–VII 逐基准质量、耗时与加速比；结论 | 核对逐基准 ADRS、PLDA、分钟数及 1.68% 口径 |
| [pdf:p9] | References ([1]–[38]) | 38 篇参考文献（含 IronMan-Pro、PowerGear、PNA-R、MOTPE、MachSuite） | 追溯对比基线与上游方法原文 |
