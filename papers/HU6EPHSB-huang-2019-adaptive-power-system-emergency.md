# Adaptive Power System Emergency Control using Deep Reinforcement Learning

**作者**：Qiuhua Huang, Renke Huang, Weituo Hao, Jie Tan, Rui Fan, Zhenyu Huang
**出处**：arXiv 预印本（arXiv:1903.03712v2 [cs.LG]）
**年份**：2019
**DOI**：10.48550/arxiv.1903.03712
**Zotero key**：HU6EPHSB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与缺口**：传统紧急控制靠离线定值/查表，难适应电网不确定性；SC-ACOPF 静态难扩展，最优控制/MPC 强依赖精确模型，表格式 RL 受限维数灾难、人工特征与观测噪声，且电力 RL 缺公开平台 [pdf:p1–p4 Sec. I, II-A, III-A]。
- **RLGC 平台（RLGC-Project/RLGC）**：解耦 Python RL 模块（OpenAI Gym 扩展 PowerDynSimEnv，复用 Baselines DQN/PPO）与 Java 仿真模块（封装 InterPSS），经 Py4J 内存通信，2 份配置文件定仿真与 RL 参数 [pdf:p4–p5 Sec. III, Fig. 1]。核心接口 initStudyCase、applyAction、nextStepDynSim、getEnvObversations（原文拼写）、getReward、isSimulationDone、reset 对接 Alg. 1；仿真步长（1 ms–半周波，本文 0.002 s）小于交互步长（0.1 s），nextStepDynSim 内嵌仿真循环；支持任务并行 [pdf:p5 Sec. III-B, Fig. 2]、[pdf:p7 Sec. V-A]。
- **MDP/DQN 与两类控制**：将 DAE 紧急控制 P1 映为部分可观 MDP，用含回放池 D、目标网络 Q̂ 与线性衰减 ε-贪婪的 DQN；共用双隐层 ReLU 网络（Ni→Nh1→Nh2→No），堆叠近 Nr 步 Nm 维观测（Ni=Nm×Nr）[pdf:p3–p6 Sec. II-B–C, IV-A–C, Fig. 3]。(1) **动态制动**：直用各机转速功角（代 [8] 伪状态）控电阻制动器（RB）0/1 投切 [pdf:p5–p6 Sec. IV-B]；(2) **协调 UVLS 抑 FIDVR**：观测母线电压与剩余负荷比例，协调 n 站每步切 0% 或 20% 初始负荷（2^n 动作），按 PJM/Exelon TVRC 设分段奖励 [pdf:p6–p7 Sec. IV-C, Fig. 4]。
- **边界与未报告项**：纯 RLGC/InterPSS 离线仿真，无现场/HIL 验证；仅测离散 DQN（2/8 动作），PPO 连续动作与更大电网未实证；安全约束仅靠奖励软惩罚（含 -1000），无硬约束/安全探索；奖励权重靠随机预仿真加人工试错；训练均单机无并行 [pdf:p4 Sec. III-A]、[pdf:p7–p11 Sec. IV-C, V–VII]。未报告：DQN 的 γ、|D|、minibatch、τ、ε 衰减步数与优化器；Q-learning 网格粒度、UVLS 定值/延时、MIP-MPC 时域与求解器；220 场景奖励均值、462 场景绝对均奖/TVRC 违规率/切负荷均值、另 498 无需切场景误切统计及 Table I 测试硬件与单步最坏延迟 [pdf:p3 Sec. II-B]、[pdf:p7–p10 Sec. V, Table I]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 回报与 DQN：Rt=Σγ^{t'-t}r_{t'}，Q_{t+1}=E[r+γ max_{a'}Q_t]（Eq. (3) 含 η）[pdf:p2 Eq. (1)–(3)]；Li(θi)=E[(yi-Q)^2]，非终止态 yj=rj+γ max_a Q̂(s_{j+1},a;θ)，终止态 yj=rj，Eq. (5) 为梯度 [pdf:p3 Eq. (4)–(5), Alg. 1]。
  - P1 与 MDP：min ∫_{T0}^{Tc}C(xt,yt,at)dt，s.t. ẋt=f、0=g 及上下界 (6c)–(6e)；st⊂{xt∪yt}，rt=h(xt,yt,at) [pdf:p3–p4 Eq. (6)–(7)]。
  - 动态制动奖励：|δ|≤π rad 时 r=-|ω|-cu，否则 -1000（ω,δ 为 [33] 平均转速功角，u∈{0,1}）[pdf:p6 Eq. (8)]。
  - UVLS 奖励：故障清除 Tpf 后 t>Tpf+4 且任一 Vi<0.95 则 rt=-1000；否则 rt=c1ΣΔVi-c2ΣΔPj(p.u.)-c3 u_ivld，ΔVi=min{Vi-Vth,0}，Vth 在 Tpf+(0,0.33)、(0.33,0.5)、(0.5,1.5)、(1.5,∞) 为 0.7、0.8、0.9、0.95 p.u.，u_ivld 为归零后无效动作惩罚 [pdf:p6 Eq. (9)]。

| 配置 | 动态制动 `[pdf:p7–p8 Sec. V-A]` | 协调 UVLS `[pdf:p8–p9 Sec. V-B]` |
|---|---|---|
| 系统 | 两区域四机 10 母线；bus 6 RB g=4.0 p.u. mhos（100 MVA 基，400 MW） | 改进 IEEE 39 节点；bus 4、7、18 降压变低压侧 50% 单相 A/C 电机 [39]+50% 恒阻抗 |
| 网络 | 4 机转速功角，Nm=8, Nr=4, Ni=32, No=2；Nh1=Nh2=128；c=2（p7 误引 Eq. (6)） | bus 4、7、8、18 及低压侧电压+4、7、18 剩余负荷（原文标 Nm=11），Nr=10, Ni=110, No=8；Nh1=Nh2=256；c1=260, c2=150, c3=3 |
| 步长与训练 | 0.002/0.1 s，回合 ≤30 s；900k 步，η=1e-4，ε_min=0.02；t=1 s bus 3 故障 0.581–0.585 s（CCT 0.583 s）；32 核 Opteron 1.44 GHz、64 GB 单机无并行 **9 h**（~4,400 回合） | 0.002/0.1 s，事件 8 s；1.2M 步，η=5e-5，ε_min=0.02；t=1 s bus 4、15、21 故障 0、0.05、0.08 s；同机无并行 **21 h**（~14,000 回合） |
| 测试 | **220 场景**：原潮流、负荷 ±50、100、180 MW、联络线 ±20、40、70、100 MW；10 母线；0.3–0.7 s；加 1% 零均值高斯噪声 | **960 场景**：4 负荷（80/90/110/120%）×2 电机参数（真值 vs T_stall、V_stall +10%）×30 母线×4 时长（0.02、0.05、0.08、0.1 s）；**462** 需切（Set A 229 无误差，Set B 233 +10% 误差） |

| 评测项 | DRL（DQN） | 基线与量化结论 |
|---|---|---|
| 动态制动（220 含噪） | 220/220 稳定；正常不误动 | 无制动 CCT 0.583 s；全集优于 2D Q 表 [8] 且 RB 动作更少（均值未报）[pdf:p7–p8 Sec. V-A, Fig. 7] |
| UVLS 胜率（462/A/B） | **92.22%** / **57.22%** / **90.56%** | 对比 UVLS 继电器（462）、精确 MIP-MPC（Set A）与 +10% 误差 MIP-MPC（Set B）[pdf:p9 Sec. V-B, Fig. 10] |
| 决策耗时（8 s） | **0.13 s** | MIP-MPC **23.73 s**（UVLS 未列）；满足实时需求 [pdf:p9–p10 Table I] |
| 39 节点个案（120% 负荷、bus 3 0.1 s、+10% 误差、1% 噪声） | 奖励 **-1271.61**（bus 4 切 0%） | MPC **-1548.14**，UVLS **-3778.80**；较 UVLS 高 **2507.19**（bus 4 少切 **60%/120 MW**，bus 18 少切 **20%（14.64 MW）**）；较 MPC 高 **276.53**（bus 7 少切 **20%/26 MW**，bus 18 少切 **20%（14.64 MW）**）；含噪不改决策，均超 TVRC 包络 [pdf:p10–p11 Sec. V-B, Fig. 11–12] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产定位 | 概要与建议直看场景 |
|---|---|---|
| `[pdf:p1]` | 首页、Sec. I | 题名、PNNL/Duke/Google Brain 脚注、arXiv v2 印戳 |
| `[pdf:p2]` | Sec. I–II-A、Eq. (1)–(3) | DRL 综述、三大贡献与 MDP/Q-learning 式 |
| `[pdf:p3]` | Sec. II-B–C、Eq. (4)–(6e)、Alg. 1 | DQN 损失/梯度、Alg. 1 伪代码与 DAE P1 |
| `[pdf:p4]` | Eq. (7)、Sec. III、**Fig. 1** | RLGC 架构图（Gym/PowerDynSimEnv↔Py4J↔InterPSS） |
| `[pdf:p5]` | Sec. III-B、**Fig. 2**、Sec. IV | RLGC 训练测试流程图（接口与并行框）、双步长循环 |
| `[pdf:p6]` | **Fig. 3–4**、Eq. (8)–(9)、Sec. IV | ReLU 网络、Eq. (8)、TVRC 包络（Fig. 4）与 Eq. (9) |
| `[pdf:p7]` | Sec. IV–V-A、**Fig. 5–6** | 两区域四机含 RB 拓扑（Fig. 5）、训练曲线（Fig. 6） |
| `[pdf:p8]` | Sec. V-A–B、**Fig. 7–8** | G3 转速/功角/RB（Fig. 7）、39 节点拓扑（Fig. 8） |
| `[pdf:p9]` | Sec. V-B、**Fig. 9–10** | 39 节点训练曲线（Fig. 9）、奖励差分布（Fig. 10） |
| `[pdf:p10]` | **Table I**、**Fig. 11**、Sec. V–VI | 耗时（Table I）、个案分析与 bus 4、7、18 电压（Fig. 11） |
| `[pdf:p11]` | **Fig. 12**、Sec. VI–VIII、Ref [1]–[11] | 个案负荷 MW 曲线（Fig. 12）、讨论与结论 |
| `[pdf:p12]` | References [12]–[43] | 文献（DQN、Gym、RLGC、InterPSS、TVRC、WECC） |
