# FOSS: A Self-Learned Doctor for Query Optimizer

**作者**：Kai Zhong, Luming Sun, Tao Ji, Cuiping Li, Hong Chen
**出处**：IEEE ICDE 2024（源 PDF 为 arXiv:2312.06357v2 接收版）
**年份**：2024
**DOI**：10.1109/icde60146.2024.00330
**Zotero key**：6SS8DG4H
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统关系数据库查询优化器（Selinger 架构）在指数级计划空间（仅左深树达 $O(n!)$）中易受基数与代价估计误差影响而反复生成低效计划 [pdf:p1 Sec. I]。现有学习型优化器分两类：**计划构造器**（Neo、Balsa、Loger）从零构造计划，存在学习慢（C1）、真实延迟采样低效或代价模型有偏（C2）及稀疏奖励（C3）[pdf:p1–p2 Sec. I-A]；**计划引导器**（Bao、HybridQO）以粗粒度 hint 引导传统优化器，存在 hint 依赖专家设计（S1）、搜索空间受限（S2）及候选增多拉长优化时间（S3）[pdf:p2 Sec. I-A]。

### 方法机制（Plan-Doctor 白盒专家范式）
FOSS 从传统优化器生成的原始计划 $CP^Q_{ORI}$ 出发，经最多 `maxsteps` 步局部修改生成候选计划，由优势模型择优，并用模拟环境自举加速训练 [pdf:p2–p3 Sec. I-B, Sec. II]。核心含三模块 [pdf:p3 Fig. 1, Sec. II]：
1. **规划器（Planner）**：用 DRL（PPO）迭代修改仅含连接顺序与方法的不完整左深树 $ICP$ [pdf:p4 Fig. 2, Sec. III] [pdf:p8 Sec. VI-A]。动作含表交换 `Swap(T_l, T_r)` 与连接方法覆写 `Override(O_i, Op_j)`，通过 `actionmask` 屏蔽非法动作，且 `Swap` 后下一步仅允许 `Override` 被交换表的父连接节点 [pdf:p4–p5 Sec. III]。新 $ICP_t$ 经 `pg_hint_plan` 由传统优化器补全扫描算子得完整计划 $CP_t$ [pdf:p4 Sec. III] [pdf:p6 Sec. III]。奖励由正反馈 `Bounty` 与最短步数惩罚 `Penalty` 组成，抑制冗余绕路 [pdf:p5–p6 Sec. III, Alg. 1]。
2. **非对称优势模型（AAM）**：兼任模拟环境奖励指示器与候选计划选择器 [pdf:p3 Sec. II]。状态网络 $\phi$ 基于 QueryFormer 树形 Transformer，提取算子、谓词、连接、表四类节点特征（省去直方图与采样），新增节点高度与四类结构类型（左子、右子、无兄弟、根）编码，以可达性二值注意力掩码（0/1）替代层级偏置，拼接步数编码输出 `statevec` [pdf:p6–p7 Sec. IV-A]。AAM 融合左右位置向量后做全连接差分，输出离散优势等级 $\{0,1,2\}$（划分点 $\{0.05,0.50\}$）[pdf:p7 Sec. IV-B]，并用带标签平滑（$\epsilon=0.1$）的非对称损失（$\gamma_+ < \gamma_-$）缓解 0 分样本偏斜 [pdf:p7 Sec. IV-C]。
3. **模拟学习器（Simulated Learner）**：沿用 Dyna 风格 MBRL，将传统优化器 $\Gamma_p$ 与 AAM $\theta_{adv}$ 组成模拟环境 $\hat{E}(\Gamma_p, \theta_{adv})$ [pdf:p8 Sec. V-A] [pdf:p12 Sec. VII]。并发执行规划器训练、AAM 训练与真机执行：规划器在模拟环境采样更新，同时将 AAM 选出的潜力计划与随机采样计划送真机执行（动态超时为原始延迟 $1.5\times$，过滤双超时对）以重训 AAM [pdf:p8 Fig. 3, Sec. V-B]。支持多智能体开关（$m$ 个异策略智能体共享缓冲区与 AAM，推理时独立生成候选再由 AAM 择优）[pdf:p12 Sec. VI-C5]。

### 精确边界条件
- **已验证范围**：PostgreSQL 12.1（`pg_hint_plan`、32 GB `shared_buffers`、关 GEQO），在 JOB（3.6 GB，113 查询，94 训/19 测）、TPC-DS（10 GB，19 模板共 114 查询，95 训/19 测）与 Stack（100 GB，12 模板共 120 查询，96 训/24 测）静态只读基准上对比 PostgreSQL、Bao、HybridQO、Balsa、Loger 并完成消融 [pdf:p8–p12 Sec. VI]。
- **显式前置条件**：仅支持左深树计划，不含浓密树（bushy plans）[pdf:p4 Sec. III]；依赖传统优化器及提示扩展补全计划 [pdf:p4 Sec. III] [pdf:p9 Sec. VI-A]；TPC-DS（99 选 19）与 Stack（16 选 12）按左深约束及对比方法要求筛选模板 [pdf:p8–p9 Sec. VI-A]。
- **本文未涵盖或未报告**：未覆盖浓密树与表扫描算子直接覆写 [pdf:p4 Sec. III] [pdf:p11 Sec. VI-B4]；未报告 $\gamma_+,\gamma_-$、网络层数、隐藏维度、学习率及 PPO 超参具体值 [pdf:p6–p8 Sec. III–VI]；未在 MySQL 或其他 DBMS 实测，未测数据更新、模式变更与并发负载；Table I 标题含“training time”但表内未单列训练时长（训练曲线见 Fig. 5）[pdf:p10 Table I, Fig. 5]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与配置
- **状态与动作**：$State(CP_t) = PlanEncoding(CP_t) \parallel (t/maxsteps)$ [pdf:p4 Eq. (1)]；$a \in [1, I_s+I_o]$（$I_s=n(n-1)/2$，$I_o=|Op|(n-1)$）映射至 `Swap` 或 `Override` [pdf:p4–p5 Sec. III]。
- **优势、奖励与惩罚**：$Adv_{init}(CP_l, CP_r)=(U(CP_l)-U(CP_r))/U(CP_l)$，经 $\{0.05,0.50\}$ 离散为 $Adv\in\{0,1,2\}$ [pdf:p5 Eq. (2)] [pdf:p7 Sec. IV-B]；$Bounty^e_t = pb^e_t + \eta \lfloor t/maxsteps\rfloor eb^e$（$\eta=12$），$Penalty^e_t = \gamma(minsteps(ICP^e_t)-t)$（$\gamma=2$）[pdf:p5–p6 Eq. (3), Sec. III]。
- **AAM 与损失**：$\theta_{adv}(CP_l,CP_r) \to FC^2(FC^1(\phi(s_l)\oplus pos_{left}) - FC^1(\phi(s_r)\oplus pos_{right}))$ [pdf:p7 Sec. IV-B]；$\hat{p}_{i,j}=p_{i,j}$ ($h_{i,j}=1$) 或 $1-p_{i,j}$ ($h_{i,j}=0$)，$L_{i,j}=-(1-\hat{p}_{i,j})^\gamma\log(p_{i,j})$，$LOSS=-\sum\sum \hat{h}_{i,j}L_{i,j}$（$K=3,\epsilon=0.1,\gamma_+<\gamma_-$；原稿分段展开省去外层负号）[pdf:p7 Eq. (4), Sec. IV-C]。
- **指标**：$GMRL=(\prod ET^q_l/ET^q_e)^{1/|W|}$，$WRL=\sum(ET^q_l+OT^q_l)/\sum(ET^q_e+OT^q_e)$，均越小越好 [pdf:p9 Sec. VI-A]。
- **实验环境**：Ubuntu 18.04，Xeon Gold 5118 @ 2.30 GHz，256 GB RAM，RTX 3090；PyTorch + Ray + PPO；PostgreSQL 12.1；默认 `maxsteps=3`，每 900 回合更新（Off-Simulated 为 200），3 随机种子收敛后评估 [pdf:p8–p9 Sec. VI-A–B] [pdf:p11 Sec. VI-C2]。

### 核心量化表

**表 1：三大基准主结果（Table I [pdf:p10]）**

| 方法 | 训 WRL (JOB, TPC-DS, Stack) | 训 GMRL (JOB, TPC-DS, Stack) | 测 WRL (JOB, TPC-DS, Stack) | 测 GMRL (JOB, TPC-DS, Stack) | 测试耗时 s (JOB, TPC-DS, Stack) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| PostgreSQL | 1.00, 1.00, 1.00 | 1.00, 1.00, 1.00 | 1.00, 1.00, 1.00 | 1.00, 1.00, 1.00 | 161.50, 35.59, 36.31 |
| Bao | 0.28, **0.86**, 1.42 | 0.70, 0.92, 0.81 | 0.19, 0.88, 1.50 | 0.71, 0.96, 0.95 | 30.49, 31.32, 54.47 |
| Balsa | 0.30, 1.66, TLE | 1.30, 2.54, TLE | 0.31, 1.72, TLE | 1.69, 2.59, TLE | 49.76, 61.22, TLE |
| Loger | 0.20, 1.20, **0.57** | 0.60, 1.06, 0.64 | 0.18, 1.22, 0.82 | 0.64, 1.09, 0.77 | 29.07, 42.71, 29.77 |
| HybridQO | 0.36, 0.98, 1.56 | 0.65, 0.95, 0.92 | 0.23, 0.98, 1.57 | 0.74, 1.04, 0.97 | 36.92, 34.88, 57.01 |
| **FOSS** | **0.16**, 0.87, **0.57** | **0.48**, **0.90**, **0.63** | **0.12**, **0.87**, **0.80** | **0.61**, **0.91**, **0.72** | **19.38**, **30.96**, **29.05** |

- **加速、收敛与最优计划**：较 PostgreSQL，FOSS 总延迟在训练集加速 $6.25\times$、$1.15\times$、$1.75\times$，测试集加速 $8.33\times$、$1.15\times$、$1.25\times$；相对 Bao、HybridQO、Loger、Balsa 平均加速：训 $1.74\times$、$2.04\times$、$1.21\times$、$1.90\times$，测 $1.49\times$、$1.67\times$、$1.33\times$、$2.28\times$（Balsa 在 Stack 超时 TLE）[pdf:p9 Sec. VI-B1, Fig. 4]。JOB 约 5 h 领先 SOTA、8 h 收敛，TPC-DS 与 Stack 约 1 h 收敛 [pdf:p10 Sec. VI-B2, Fig. 5]。全量 JOB（113 查询）中 FOSS、Balsa、HybridQO、Loger、Bao 分别在 62、61、38、31、29 条省时 $\ge 25\%$，29、29、23、20、14 条省时 $\ge 75\%$（Balsa 有 40 条劣于 PostgreSQL）[pdf:p11 Sec. VI-B4, Fig. 8]。

**表 2：全量 JOB 消融与配置对比（Table II [pdf:p11]）**

| 配置 | 训练 h | 优化 ms | GMRL | 配置 | 训练 h | 优化 ms | GMRL |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| 2-Maxsteps | 8.02 | 182.77 | 0.596 | Off-Simulated | 48.01 | 210.47 | 0.691 |
| 3-Maxsteps (FOSS) | 9.09 | 209.01 | 0.436 | Off-Penalty | 8.65 | 208.29 | 0.465 |
| 4-Maxsteps | 10.37 | 235.14 | 0.487 | Off-Validation | 6.26 | 209.82 | 0.653 |
| 5-Maxsteps | 10.75 | 259.45 | 0.470 | 2-Agents | 12.45 | 280.65 | 0.420 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 核心内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、摘要、Sec. I–I-A | ICDE 2024 接收版（arXiv:2312.06357v2）、优化器痛点与 C1–C2 | 核对版本声明与作者 |
| [pdf:p2] | Sec. I-A–I-C | C3 与 S1–S3；JOB 1b（100.67 ms 降至 0.27 ms）；plan-doctor 定位 | 查证 JOB 1b 案例与对比 |
| [pdf:p3] | **Fig. 1**、Sec. I-C、II | FOSS 总框架图（步骤 1–8）及三模块综述 | 核对数据流与模拟闭环 |
| [pdf:p4] | **Fig. 2**、Sec. III、Eq. (1) | Planner 工作流（$ICP_0 \to ICP_2$）、左深树假设与 Eq. (1) | 核对 $ICP$/$CP$ 与掩码 |
| [pdf:p5] | Sec. III、Eq. (2)–(3) | `Swap`/`Override` 映射、剪枝、Eq. (2) 与惩罚 Eq. (3) | 复现动作映射与奖励推导 |
| [pdf:p6] | **Alg. 1**、Sec. III、IV-A | $\eta=12, \gamma=2$、Env 定义、Alg. 1、QueryFormer 编码起点 | 核对缓冲 $T$ 与伪代码 |
| [pdf:p7] | Sec. IV-A–C、Eq. (4) | 结构标签、可达性掩码、AAM 差分、$\{0.05,0.50\}$、Eq. (4) | 核对 AAM 与 $L_{i,j}$ 符号 |
| [pdf:p8] | **Fig. 3**、Sec. V、VI-A | 并发时序 Fig. 3、模拟环境、$1.5\times$ 超时、硬件与 TPC-DS 模板 | 核对异步调度与模板编号 |
| [pdf:p9] | **Fig. 4**、Sec. VI-A–B1 | Stack 模板、PG 12.1 配置、GMRL/WRL、相对加速柱图 Fig. 4 | 查证 Fig. 4 逐柱标值 |
| [pdf:p10] | **Table I**、**Fig. 5–7**、VI-B2–B4 | 主表 Table I、训练曲线 Fig. 5、优化耗时 Fig. 6、步数 Fig. 7 | 核对全量主指标与曲线 |
| [pdf:p11] | **Fig. 8–9**、**Table II**、VI-B4–C3 | 省时率 Fig. 8、消融收敛 Fig. 9、消融表 Table II 与分析 | 核对消融表与 Fig. 9 图例 |
| [pdf:p12] | Sec. VI-C4–C5、VII、VIII | 潜力验证与 2-Agent、相关工作（Leon、QPSeeker、Dyna）、结论 | 查证多智能体串行开销 |
| [pdf:p13] | References [1]–[40] | 参考文献 1–40（JOB、Balsa、Loger、Bao、QueryFormer 等） | 溯源基线仓库与文献 |
| [pdf:p14] | References [40]–[43] | 参考文献 40–43（AlphaGo、Visuomotor、Sutton Dyna） | 溯源 MBRL 与 Dyna 文献 |
