# An LLM-Powered Multi-Agent Framework for Automated Controller Tuning and Calibration

**作者**：Dihong Huang, Yong Chen, Jianbiao Li, Ningyi Dai
**出处**：2025 IEEE 3rd International Power Electronics and Application Symposium (PEAS), pp. 1596–1601
**年份**：2025
**DOI**：10.1109/peas66638.2025.11403728
**Zotero key**：CNK47NVX

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子控制器离线代理优化与实时数字仿真器（RTDS）高保真验证之间存在显著的“仿真到现实差距（sim-to-real gap）”，纯离线最优参数在 RTDS 上失效率高；而直接在 RTDS 上执行在线遗传算法（GA）或强化学习调参计算代价过高（单任务约 8 小时、3000 次 RTDS 仿真）[pdf:p1 Sec. I] [pdf:p4 Table V]。
- **四层多智能体架构**：由用户层（需求输入与报告）、编排层（Orchestrator Agent 解析目标并调度流程）、执行层（离线优化智能体 + LLM 校准智能体）与工具平台层（神经网络代理模型/GA 优化器 + RTDS 平台）构成 [pdf:p2 Fig. 1] [pdf:p2 Sec. II-A]。
- **两阶段优化机制**：
  - **阶段 1（离线初值搜索）**：离线优化智能体在预训练 MLP 代理模型上运行遗传算法，平均 1.6 s/题输出初始 PI 参数 [pdf:p2 Sec. II-B] [pdf:p4 Sec. IV-A]。
  - **阶段 2（RTDS 在线知识驱动校准）**：LLM 校准智能体将控制参数调优重构为控制理论知识驱动的因果推理；每次根据 RTDS 实测指标与约束缺口，按 6 段结构化提示词（Role、Task、Current state、Tools、Requirement、Output format）分析偏差成因并给出带物理解释的定向参数跳跃，直至全部约束满足或达到上限 10 次迭代 [pdf:p2 Sec. II-B–C] [pdf:p3 Table III] [pdf:p5 Fig. 7]。
- **验证对象与边界**：验证对象为并网模块化多电平换流器（MMC）级联双闭环控制，仅优化外环功率 PI 参数（$K_{pP}, K_{iP}, K_{pQ}, K_{iQ}$），内环电流 PI 固定（$K_p=2, K_i=50$）[pdf:p2 Fig. 2] [pdf:p2 Sec. III-A] [pdf:p3 Table I]。测试集以单一有功功率阶跃（1 MW $\to$ 2 MW）为工况，经全因子组合构造 108 道优化题（4 个主目标 $\times$ 其余 3 指标各 3 档约束）[pdf:p3 Sec. III-C–D]。
- **作者指出的局限与未报告项**：复杂累积指标 IAE 的校准成功率相对最低（66.7%）[pdf:p4 Fig. 5] [pdf:p5 Sec. V]；在线 GA+RTDS 基线因耗时约 8 小时/题未在 108 题上实测成功率 [pdf:p4 Table V]；未报告 RTDS 具体型号/仿真步长、LLM 完整提示词文本、API 费用与多模型对比，且未在物理控制器硬件或其他变换器拓扑上验证 [pdf:p5 Sec. V]。另需注意原文 Table II 中 Rise Time 的 strict/moderate/relaxed 栏数值依次印为 0.2 / 0.05 / 0.1（未标注单位，正文中上升时间单位为 ms）[pdf:p2 Sec. III-B] [pdf:p3 Table II]。

## 2. 关键公式、实验配置与核心量化表

- **控制结构与参数边界**：并网 MMC 额定直流电压 20 kV、电网线电压 10 kV、20 个子模块（$C=10\text{ mF}$）、桥臂电感 10 mH、网侧电感 25 mH、开关频率 2 kHz；外环按 $P=v_{sd}i_{sd}+v_{sq}i_{sq}$ 与 $Q=-v_{sd}i_{sq}+v_{sq}i_{sd}$ 经 $G_{PI}^P(s), G_{PI}^Q(s)$ 生成内环参考，内环含 $\omega L$ 交叉解耦与 PLL 同步 [pdf:p2 Fig. 2] [pdf:p3 Table I]。LLM 校准器采用 Qwen-Flash，温度 0.1，最大迭代 10 次，输出强制约束在 $K_p \in [0.01, 99.9]$、$K_i \in [0.01, 999.9]$ [pdf:p3 Table III]。
- **代理模型与离线 GA 配置**：拉丁超立方采样 2,000 组参数在 RTDS 运行 1 MW $\to$ 2 MW 阶跃，清洗保留 1,676 条，按 7:1:2 划分训练两层 MLP（每层 64 神经元，Adam，学习率 0.0001，批大小 32，早停耐心 300 轮）[pdf:p3 Sec. III-C]。离线 GA 种群 50、进化 100 代，锦标赛选择、模拟二进制交叉（$p=0.8$）、多项式变异（$p=0.1$）[pdf:p3 Sec. III-C]。
- **代理模型测试精度**（Table IV）：Overshoot（RMSE 0.984 / MAE 0.733 / $R^2$ 0.987）、Rise Time（0.031 / 0.014 / 0.969）、IAE（4.499 / 2.900 / 0.958）、SSE（0.036 / 0.025 / 0.975）[pdf:p4 Table IV]。

| 方法 / 评测维度 | 总成功率 (108 题) | 计算开销 | Overshoot 成功率 | Rise Time 成功率 | SSE 成功率 | IAE 成功率 |
| --- | --- | --- | --- | --- | --- | --- |
| Offline GA+NN（代理预期） | 58.3% | 1.6 s（纯离线） | 85.2% | 44.4% | 37.0% | 66.7% |
| Offline GA+NN（RTDS 实测） | 13.0% (14/108) | 13.6 s（1 次 RTDS） | 18.5% | 18.5% | 11.1% | 3.7% |
| Online GA+RTDS（估算基线） | 未实测 | $\approx 8\text{ h}$（3000 次 RTDS） | — | — | — | — |
| **Proposed LLM-RTDS** | **79.6% (86/108)** | **57.7 s（均 4.56 次 RTDS）** | **88.9%** | **81.5%** | **81.5%** | **66.7%** |

来源：[pdf:p4 Table V]、[pdf:p4 Fig. 4]、[pdf:p4 Fig. 5]（成功用例均需 3.16 次迭代，22 例在 10 次上限内未满足约束 [pdf:p4 Sec. IV-B] [pdf:p4 Fig. 6]）。

- **代表案例（Problem No. 39）**：约束 Rise Time $\le 0.2\text{ ms}$、SSE $\le 0.02\%$、IAE $\le 57$；初始参数 RTDS 实测超调 1.29%、上升时间 0.3 ms、IAE 61.08、SSE 0.016%，经 LLM 2 轮定向调节（共 3 次 RTDS 验证、耗时 37.62 s）收敛至 $K_{pP}=30.8, K_{pQ}=60.5, K_{iP}=910.5, K_{iQ}=540.3$，实测超调 1.22%、上升时间 0.2 ms、IAE 56.87、SSE 0.014% [pdf:p5 Sec. IV-C] [pdf:p5 Fig. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 原文定位 | 核心内容与回查时机 |
| --- | --- | --- |
| [pdf:p1 Sec. I] | 首页, Abstract, Sec. I | 核对 4 位作者、澳门大学/珠海供电局单位、PEAS 2025 页脚与四项贡献 |
| [pdf:p2 Fig. 1] | Sec. II, Fig. 2, Sec. III-A–B | 查四层多智能体框图、并网 MMC 双闭环控制拓扑图与前两项性能指标定义 |
| [pdf:p3 Table I] | Sec. III-B–E, Fig. 3, Table II–III | 查 MMC 电路参数、2000 采样分布图、108 题约束档位表与 Qwen-Flash 配置表 |
| [pdf:p4 Table V] | Sec. IV-A–B, Table IV, Fig. 4–6 | 查代理 $R^2$ 表、sim-to-real 落差柱图、总对比表、分指标成功率与迭代直方图 |
| [pdf:p5 Fig. 7] | Sec. IV-C, Sec. V–VI, Refs | 查 Problem No. 39 完整 3 轮 LLM 推理轨迹截图、IAE 局限讨论与资助信息 |
| [pdf:p6 References] | References 续 | 核对 RL-PID、电力电子多智能体与 MMC 同步控制参考文献 |
