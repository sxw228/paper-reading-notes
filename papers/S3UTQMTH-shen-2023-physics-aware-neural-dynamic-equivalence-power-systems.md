# Physics-Aware Neural Dynamic Equivalence of Power Systems

**作者**：Qing Shen, Yifan Zhou, Qiang Zhang, Slava Maslennikov, Xiaochuan Luo, and Peng Zhang
**出处**：IEEE Transactions on Power Systems (Vol. 39, No. 1, Power Engineering Letters)
**年份**：2024
**DOI**：10.1109/tpwrs.2023.3328162
**Zotero key**：S3UTQMTH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：针对互联电网未知外部子系统（ExSys）动态等值，旨在基于离散时间量测（如 PMU）解决：(1) 保留连续时间动力学；(2) 训练期保障与内部系统（InSys）闭环仿真精度 [pdf:p1 Sec. I]。

**方法机制（NeuDyE）**：
- **ODE-Net 混合建模**：以神经常微分方程 $N_\theta$（全连接网络）描述 ExSys 动态，与 InSys 微分-代数方程联立为物理-神经混合闭环系统 [pdf:p1–p2 Sec. II, III-B, Eq. (1)–(2)]。
- **物理信息闭环训练（PI-NeuDyE）**：纯数据开环训练忽略 ExSys 对 InSys 反作用，双向误差累积易致闭环失真；PI-NeuDyE 将双方状态误差纳入目标并以耦合微分方程为约束，由伴随法推导连续反向传播（continuous BP），用 ODE 求解器积分伴随状态 $\lambda,\mu$ 与参数梯度，免额外验证模块即可约束闭环精度 [pdf:p1–p2 Sec. III-A–B, Fig. 1(a), Eq. (3)–(7)]。
- **物理引导无解析梯度训练（PG-NeuDyE）**：当 InSys 建于 TSAT/PSS/E 无解析雅可比时，在典型运行点对消元动力学 $\tilde{P}$ 一阶泰勒展开并按梯形法则离散，按电网稀疏结构 $S(\cdot)$ 逐行最小二乘回归估计雅可比以驱动连续 BP [pdf:p2–p3 Sec. III-C, Fig. 1(b), Eq. (8)–(9)]。

**验证边界与未报告项**：
- **范围与前提**：仅在 NPCC 机电暂态离线仿真验证，故障均设于 InSys；负荷变化工况经 70%–130% 随机负荷**重训**后测试 [pdf:p3–p4 Sec. IV-A–B]。PI-NeuDyE 依赖 InSys 解析梯度；PG-NeuDyE 依赖稀疏结构已知及一阶泰勒近似有效 [pdf:p2–p3 Sec. III-B–C]。
- **原文未报告**：$N_\theta$ 及基线（离散 DNN、纯数据法）的层数、宽度、激活函数、参数量、优化器与学习率；步长、采样率、计算耗时与硬件；量测噪声/丢包/时延、ExSys 故障与拓扑变化；Fig. 4、8 分位数。
- **图文核注**：Sec. III-C 误将 PG-NeuDyE 引为 Fig. 1(a)（实为 Fig. 1(b)）；Eq. (5) 印作 $\mu^T(x_{in}-\tilde{P})$ 漏点号，Eq. (6) 实对 $\dot{x}_{in}$ 求导 [pdf:p2]；Sec. IV-A 与 Fig. 3 训练故障含 bus 21（bus 18–21、28），Fig. 2 图例印作 `bus1,18,19,20,28` [pdf:p3]。

## 2. 关键公式、实验配置与核心量化表

**关键公式** [pdf:p1–p3 Eq. (1)–(9)]：
- 混合系统：$\dot{x}_{in}=P(x_{in},y_{in},y_b)$，$\dot{x}_{ex}=N_\theta(x_{ex},s_{in})$，$G(x_{in},x_{ex},y_{in},y_b)=0$（$x,y,y_b$ 为动态/代数/边界状态，$s_{in}$ 为 InSys 特征） [pdf:p1 Eq. (1)–(2)]。
- 闭环目标：$\min_\theta\sum_{i=1}^n(\|x_{ex,i}-\hat{x}_{ex,i}\|_2+\|x_{in,i}-\hat{x}_{in,i}\|_2)$（开环仅前项；$\hat{\cdot}$ 表量测） [pdf:p1–p2 Eq. (3)–(4)]。
- 伴随连续 BP（消元得 $\tilde{P}$）：$\dot{\lambda}^T=-\lambda^T\partial_{x_{ex}}N-\mu^T\partial_{x_{ex}}\tilde{P}$，$\dot{\mu}^T=-\lambda^T\partial_{x_{in}}N-\mu^T\partial_{x_{in}}\tilde{P}$，$\frac{d}{dt}(\partial_\theta L)=\lambda^T\partial_\theta N$，积分至 $t=0$ 更新 $\theta$ [pdf:p2 Eq. (5)–(7)]。
- 稀疏回归：$A\approx[\partial_{x_{ex}}\tilde{P},\partial_{x_{in}}\tilde{P}]$，$S(A_k^T)\approx(S(X_k)S(X_k)^T)^{-1}S(X_k)p_k$ [pdf:p3 Eq. (8)–(9)]。

**实验配置**：NPCC 系统（140 节点、48 机：27 机电 + 21 暂态电抗后电势模型，对齐 ISO NE TSAT）；InSys 为 bus 1–36（9 机），ExSys 为 bus 37–140（39 机），联络线 bus 29–37、35–73 [pdf:p3 Sec. IV, Fig. 2]。Matlab R2022b + PST 仿真，梯形法则积分；$s_{in}$ 取 InSys 机/励/调状态与线电流，$x_{ex}$ 取联络线电流；20 训练短路（bus 18–21、28）、108 测试短路（bus 2、5、9、16、25、28、32、34、35，随机清除时间）；对比真值、离散 DNN 与纯数据法 [pdf:p3–p4 Sec. IV]。

| 场景与条件 | 指标 | 原文数值或图示边界 | 出处 |
|---|---|---|---|
| bus 21，清除 0.5400 s（0–60 s） | 2 号机频率 / bus 29,35 电压 Mean Error | **0.0503%** / **0.0456%** | [pdf:p3 Fig. 3(a)] |
| bus 21，清除 0.6108 s（0–60 s） | 2 号机频率 / bus 29,35 电压 Mean Error | **0.1706%** / **0.1363%** | [pdf:p3 Fig. 3(b)] |
| 108 新故障（[1,20]/[20,40]/[40,60] s） | 电压/转速/功角相对误差箱线图 | 纵轴 -1%–1%，主体与须线在 ±1% 内，中后期趋近 0%（分位数未报） | [pdf:p3 Fig. 4] |
| 负荷 70%–130% 重训，+28%（0–60 s） | 母线电压 Mean Error（母线号未报） | **0.0561%** | [pdf:p4 Fig. 5] |
| PI vs. PG（200 Epoch；0.55–12 s） | Final Loss / 归一化 $x_{ex}$ 轨迹 | PI：**0.9969**；PG：**1.0738**；两轨迹近乎重合 | [pdf:p4 Fig. 6] |
| NeuDyE vs. DNN（0.6158–12 s） | 开环 $dx_{ex}/dt$ 与闭环 $x_{ex}$ | 开环均贴合；闭环 DNN 偏离失真，NeuDyE 贴合（无误差值） | [pdf:p4 Fig. 7] |
| PI vs. 纯数据法（10 故障，10–60 s 五窗） | 联络线电流相对误差箱线图 | 纵轴 -20%–20%；PI 集中于 0% 窄带，纯数据法前期离群点触及 ±20% | [pdf:p4 Fig. 8] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 内容摘要 | 建议直看原页图场景 |
|---|---|---|---|
| [pdf:p1] | Sec. I–III-A, Eq. (1)–(3) | 作者单位、背景、混合模型与开环公式 | 核对题名、基金、通信作者与 Eq. (3) L2 范数 |
| [pdf:p2] | Fig. 1, Sec. III-A–C, Eq. (4)–(7) | PI/PG 框图、闭环目标与伴随连续 BP | 核对数据流、Fig. 1(a)/(b) 误引与 Eq. (5) 点号漏印 |
| [pdf:p3] | Fig. 2–4, Eq. (8)–(9), Sec. IV–IV-B2 | 稀疏回归、NPCC 拓扑、bus 21 波形与箱线图 | 必看 Fig. 2 查 9/39 机、联络线与图例差异；看 Fig. 3 取 4 项误差 |
| [pdf:p4] | Fig. 5–8, Sec. IV-B3–V, Ref. [1]–[7] | +28% 负荷、PI/PG、DNN/纯数据对比与文献 | 必看 Fig. 5–6 取嵌入值（0.0561%、0.9969、1.0738）；看 Fig. 7–8 核对失效 |
