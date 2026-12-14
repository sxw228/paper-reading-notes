# A Large Language Model-Based Framework for Generating Simulation Models of Power Systems

**作者**：Duange Guo, Shanyu Li, Yushi Liu, Xingyu Shi, Shan Jiang, Ye Zhu, Georgios Konstantinou, Mengxuan Shi
**出处**：2025 IEEE PES GTD Grand International Conference and Exposition Asia (GTD Asia), pp. 257–261
**年份**：2025
**DOI**：10.1109/gtdasia60461.2025.11313242
**Zotero key**：5GC6TK97

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统电力系统动态仿真建模高度依赖领域专家将技术规格与方程手工转译至 Simulink、PSCAD、PowerFactory 等平台，耗时易错且难以扩展 [pdf:p1 Sec. I]。现有电力系统 LLM 研究多聚焦于潮流计算、稳态分析或控制器设计，尚未覆盖需要多步推理的时域动态/电磁暂态（EMT）模型自动构建 [pdf:p1 Sec. I]。
- **双 LLM 智能体与双反馈闭环框架（Sec. II）**：将自然语言建模需求 $U$ 转化为可执行仿真脚本 $C_{\text{final}}$，由规划智能体（Agent I）、执行智能体（Agent II）、验证器（Validator）及代码记忆模块（Memory Module）协同完成 [pdf:p2 Sec. II-A]；[pdf:p2 Algorithm 1]：
  1. **Agent I（Plan Maker）**：遵循高优先级提示词 $\mathcal{A}$（Listing 1，限制输出不超过 2000 字符、仅给概念流程），将自然语言需求 $U$ 解析为有序子任务序列 $\mathcal{P} = (p_1, p_2, \dots, p_N)$ 与依赖拓扑；若下游验证失败则接收错误反馈触发重规划 [pdf:p2 Sec. II-B]；[pdf:p2 Algorithm 1]；[pdf:p4 Listing 1]。
  2. **Agent II（Performer）**：遵循高优先级提示词（Listing 2，限定仅输出代码且仅调用 `BasicPerformer` 类方法），结合软件 API 文档 $\mathcal{D}$ 与代码记忆库 $\mathcal{M}$ 将子任务 $p_i$ 转为草稿代码 $C_{\text{draft}}$，并在沙盒预执行反馈驱动下迭代自纠 [pdf:p2–p3 Sec. II-C–D]；[pdf:p4 Listing 2]。
  3. **沙盒验证与代码记忆库（Sec. II-D, III-C）**：验证器按规则 $\mathcal{R}$ 在隔离沙盒中预执行代码并监控状态，通过后将代码并入 $C_{\text{current}}$ 并按标准化格式（函数名、功能说明、输入输出名与数据结构）存入代码数据库 $\mathcal{M}$ 供后续任务优先检索复用，以减少 LLM API 调用与令牌消耗 [pdf:p2 Algorithm 1]；[pdf:p3 Sec. II-D]；[pdf:p3–p4 Sec. III-C]。
- **基于 AST 节点的 Simulink 三层自动建模实现（Sec. III）**：
  - 将元件非线性微分-代数方程（DAE）表示为抽象语法树（AST）节点（运算符 `ADD`/`SUB`/`MUL` 等、常量/参数、输入/输出/状态变量），通过递归自动构建平台模块 [pdf:p3 Sec. III-A]；[pdf:p3 Fig. 1]。
  - 预定义三类核心 API 模块：（1）**模型生成模块**，分“方程层（调用 Simulink `add_block` 与 `set_param` 递归搭块）$\rightarrow$ 结构层（拼接方程块成设备）$\rightarrow$ 设备层（互联设备成全网）”三层；（2）**参数文件生成模块**，按系统/元件/仿真三级层次生成配置；（3）**潮流计算模块**，通过 Excel/JSON 接口读取标准化 IEEE 潮流数据以初始化仿真平衡点 [pdf:p3 Sec. III-B]。
- **已验证边界与局限**：全文仅在 MATLAB/Simulink 平台上对单一基准算例（IEEE 9 节点系统，含 3 台同步发电机）执行 1 次端到端建模与 0.5 s 端口电压大扰动（约 $t=1\text{ s}$ 施加于 SG1）时域仿真验证，生成模型公开于 `https://github.com/gdg1999/Appendix` [pdf:p4 Sec. IV-B]；[pdf:p5 Table I]。作者在摘要与结论中声称记忆模块可为未来“自演化 LLM”奠基，但全文并未执行模型权重微调或跨多算例自演化实验 [pdf:p1 Abstract]；[pdf:p5 Sec. V]。
- **未报告项**：未说明本地模型 `DeepSeek-r1:14b` 与在线 API `DeepSeek-V3.1-Terminus` 在 Agent I / Agent II 间的具体分工；未报告最大纠错迭代次数 `iter_max`、温度/采样参数及验证规则 $\mathcal{R}$ 的具体内容；未报告 IEEE 9 节点模型的具体求解器类型、仿真步长、元件阶数与参考模型（如人工标准模型）的定量波形误差（RMSE/MAE）；未与任何基线 LLM 或单智能体方法做横向对比，亦未报告多任务统计成功率 [pdf:p4 Sec. IV]；[pdf:p5 Table I]。

## 2. 关键公式、实验配置与核心量化表

- **关键数学与评价公式**：
  - 电力系统动态元件 DAE 表达与参数层次 [pdf:p3 Eqs. (1)–(2)]：
    $$\dot{\boldsymbol{x}} = \boldsymbol{f}(\boldsymbol{x}, \boldsymbol{u}), \quad \boldsymbol{y} = \boldsymbol{g}(\boldsymbol{x}, \boldsymbol{u}); \qquad \mathcal{P} = \{\mathcal{P}_{\text{system}}, \mathcal{P}_{\text{component}}, \mathcal{P}_{\text{simulation}}\}$$
  - 三项框架性能评价指标（跨 $N$ 项任务的平均令牌消耗 $\bar{T}$、平均纠错迭代次数 $\bar{R}$ 与平均单任务响应时间 $\bar{t}$） [pdf:p4 Eqs. (3)–(5)]：
    $$\bar{T} = \frac{1}{N}\sum_{i=1}^{N}\left(T_{\text{input},i} + T_{\text{output},i}\right), \qquad \bar{R} = \frac{1}{N}\sum_{i=1}^{N} K_i, \qquad \bar{t} = \frac{1}{N}\sum_{i=1}^{N}\left(t_{\text{end},i} - t_{\text{start},i}\right)$$
  - AST 递归生成示例方程（Fig. 3 中 SG9 机械转矩微分方程） [pdf:p5 Fig. 3]：
    $$\frac{dT_m}{dt} = -\frac{T_{m,\text{SG},D,1} - T_0 + \frac{\text{SpeedPara}\cdot(w_{\text{SG},D,1} - w_{\text{ref}})}{2 f_0 \pi}}{T_{\text{speed}}}$$
- **软硬件实验配置** [pdf:p4 Sec. IV]：仿真平台 MATLAB/Simulink；在线 API 模型 `DeepSeek-V3.1-Terminus`，本地模型 `DeepSeek-r1:14b`；硬件平台 Intel Core i9-14900HX CPU、96 GB RAM、NVIDIA RTX 4060 8 GB Laptop GPU；测试指令为“Please generate an IEEE 9-Buses system with power flow calculated.” [pdf:p4 Sec. IV-B]。
- **核心量化结果（IEEE 9 节点单任务实测）** [pdf:p4 Sec. IV-B]；[pdf:p5 Table I]：

| 评价指标 | 实测数值 | 单位 | 备注与来源 |
| :--- | :---: | :---: | :--- |
| 总令牌消耗（$\bar{T}$） | 2,169 | tokens | 单任务平均值 [pdf:p5 Table I] |
| 纠错迭代次数（$\bar{R}$） | 1 | iterations | 闭环自纠 1 次通过 [pdf:p5 Table I] |
| 总响应时间（$\bar{t}$） | 240 | seconds | 含 LLM 推理与内部验证 [pdf:p4 Sec. IV-A]；[pdf:p5 Table I] |
| 任务结果（Task Outcome） | Success | — | 完成潮流初始化及 5 s 扰动仿真（SG1–SG3 转速约 377 rad/s 附近跌落振荡） [pdf:p5 Fig. 4]；[pdf:p5 Table I] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素定位 | 内容要点与回查触发场景 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 论文原题、8 位作者与三列排布单位、GTD Asia 2025 出处与 DOI、资助号、GitHub 链接及动态仿真建模动机；核对元信息与定位时回查。 |
| [pdf:p2] | Algorithm 1, Sec. I, Sec. II-A–C | 三项核心贡献、双智能体协作闭环伪代码（Algorithm 1）以及 Agent I（Plan Maker）与 Agent II（Performer）职责定义；核对工作流逻辑时回查。 |
| [pdf:p3] | Fig. 1, Eqs. (1)–(2), Sec. II-D, Sec. III-A–C | 沙盒自纠流程、AST 节点层次结构示意图（Fig. 1）、DAE 与参数分类公式、Simulink 三层 API 生成机制及代码记忆库规范；复现 AST 转 Simulink 设计时回查。 |
| [pdf:p4] | Eqs. (3)–(5), Listing 1, Listing 2, Sec. IV-A–B, Sec. V | DeepSeek 模型与 PC 硬件配置、三项评价指标公式（$\bar{T}, \bar{R}, \bar{t}$）、Agent I/II 高优先级提示词原文（Listings 1–2）及 IEEE 9 节点实验描述；核对 Prompt 与配置时回查。 |
| [pdf:p5] | Fig. 2, Fig. 3, Fig. 4, Table I, Sec. V, References | IEEE 9 节点潮流电压幅值与相角图（Fig. 2）、`d_T_m_SG_D_1` Simulink 递归模块与公式（Fig. 3）、三机转子角与转速扰动曲线（Fig. 4）、单任务指标表（Table I）及 11 篇参考文献；核对仿真结果与引文时回查。 |
