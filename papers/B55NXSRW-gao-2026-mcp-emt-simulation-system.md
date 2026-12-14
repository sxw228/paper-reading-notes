# Design and Implementation of a Large Language Model-Driven Electromagnetic Transient Simulation System Based on the Model Context Protocol

**作者**：Yan Gao, Jin Xu
**出处**：2026 6th Power System and Green Energy Conference (PSGEC), pp. 464–468
**年份**：2026
**DOI**：10.1109/psgec70194.2026.11719174
**Zotero key**：B55NXSRW

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

针对传统商业电磁暂态（EMT）仿真软件（如 PSCAD、EMTP-RV）学习曲线陡峭、依赖人工配置、底层数值求解器封闭且难以定制的问题，以及现有 LLM 电力系统研究多停留在潮流/规划或外部商业平台封装、缺乏对 EMT 底层时域数值内核直接控制的空白，本文提出基于模型上下文协议（MCP）与自研开源 Python EMTP 内核的 LLM 驱动 EMT 仿真系统 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. I]。

系统采用四层解耦架构：用户交互层（Claude Desktop 自然语言输入与波形/表格/文本闭环反馈）、协议通信层（MCP 双向通信、意图解析、JSON Schema 与参数绑定）、接口适配层（`emtp_api.py` 提供 `create_circuit()`、`add_elem()`、`add_control()`、`delete_circuit()`、`list_circuits()` 等语义与防御式原子接口）以及 EMT 仿真核心层（基于改进节点分析 MNA、梯形法离散与伴随电路模型 $Gx=b$ 的自研 Python EMTP 求解器，不依赖任何商业软件）[pdf:p2 Sec. III, Fig. 1]。中间件引入三项机制：声明式物理感知工具接口、基于哈希的自动节点映射与拓扑合法性检查，以及面向复杂电力电子系统的参数化拓扑模板 [pdf:p1 Abstract]、[pdf:p2 Sec. III-B–C]。

模板实例化被形式化为“语义编译”过程：固定拓扑骨架与连接关系，由 LLM 从非结构化提示中提取物理参数并绑定至 MCP 工具槽位；结构违规由 MCP 工具 Schema 在接口层拦截，而超出物理合理范围但类型合法的数值（如负电阻、80 m/s 极端风速）目前在 Schema 层放行，仅依赖 LLM 语义推理给出警告 [pdf:p2 Sec. III-C]、[pdf:p5 Sec. IV-F]。

验证范围、局限与未报告项：论文在 RC 暂态充电电路、并网光伏 Boost 逆变系统与直驱永磁同步发电机（PMSG）风电系统三类算例上验证了数值精度与参数传递能力 [pdf:p3–p5 Sec. IV]。公开代码仓仅开放 MCP 通信与 API 适配层，未说明完整 Python EMTP 内核是否开源 [pdf:p3 Sec. IV-A]；参数传递评测采用“干跑（dry-run）”日志拦截且仅做每算例每层级 1 题、共 12 次单模型（Claude Sonnet 4.6）试验，未做跨模型对比、重复随机种子统计或端到端运行耗时与 Token 成本报告 [pdf:p3 Sec. IV-A–B, Table I]；作者明确指出当前接口层缺乏数值合理性前置硬约束（导致 L2 出现“先传参再警告”而非拦截），且未报告光伏与风电算例与商业软件（如 PSCAD/EMTP-RV）的逐点数值误差对标（仅 RC 算例给出解析解误差）[pdf:p3–p5 Sec. IV-C–F, Sec. V]。

## 2. 关键公式、实验配置与核心量化表

**模板语义编译形式化与物理关系**：电力电子仿真模板定义为三元组 $\mathcal{T} = \langle \mathcal{S}, \mathcal{P}, \mathcal{C} \rangle$，其中 $\mathcal{S}$ 为固定拓扑骨架，$\mathcal{P}$ 为带单位声明的物理参数槽位集合，$\mathcal{C}$ 为 MCP Schema 强制执行的结构约束；LLM 作为语义编译器执行映射 $\phi : u \mapsto \boldsymbol{\theta} \in \mathcal{P}$ [pdf:p2 Sec. III-C]。EMTP 核心求解线性节点方程 $Gx=b$，并在 L3 耦合推理评测中验证了 RC 时间常数 $\tau = RC$、光伏稳态功率近似正比于辐照度 $P \propto G$ 及风电气动功率立方律 $P_{\text{aero}} \propto v^3$ [pdf:p2 Fig. 1]、[pdf:p4–p5 Sec. IV-E–F]。

**实验环境与四层评测协议**：硬件为 Intel Core i5-13500H（2.60 GHz）+ 16 GB RAM 笔记本；软件为 Python 3.11（NumPy、SciPy）、FastMCP 服务端与 Claude Desktop 客户端（Claude Sonnet 4.6）[pdf:p3 Sec. IV-A]。干跑四层协议覆盖 L1 基线（精确匹配）、L2 异常识别（结构越界应拒调，数值越界应传参并附语义警告）、L3 耦合推理（仅给动态指标，允许误差 $\le 5\%$）与 L4 场景补全（高层描述补全工程合理默认值），共 3 算例 × 4 层 = 12 项试验 [pdf:p3 Sec. IV-B]。

| 验证算例 / 评测维度 | 核心设定与 MCP 绑定参数 | 实测波形指标与干跑评测结果 | 来源 |
| :--- | :--- | :--- | :--- |
| 案例 1：RC 暂态电路 | $V_s=100\,\text{V}$，$R=10\,\Omega$，$C=100\,\mu\text{F}$，时长 10 ms（梯形法） | 电容电压收敛至 **99.9954 V**（理论 100 V），时间常数 $\approx 1\,\text{ms}$，最大绝对误差 **0.497 V**（出现在初始步并迅速衰减）；R1/R3/R4 通过（R3 由 $\tau=2\,\text{ms}$ 推导出 $R=20\,\Omega, C=100\,\mu\text{F}$），R2（$R=-10\,\Omega$）传参并警告 | [pdf:p3 Sec. IV-C, Table I, Fig. 2] |
| 案例 2：并网光伏 Boost+MPPT | `build_pv_case` 5 参数：$G_1=1000\to G_2=700\,\text{W/m}^2$（$t=0.5\,\text{s}$），时长 1.0 s，$u_{\text{dc,ref}}=80\,\text{V}$ | 光伏电流 $7.7\to 5.4\,\text{A}$，功率 $\approx 235\to 160\,\text{W}$，P&O 占空比维持 **0.622–0.631**；直流母线启动超调峰值 $\approx 84\,\text{V}$，切换跌落 $\approx 2\,\text{V}$ 后数十毫秒恢复；三相滤波电流幅值 $\approx 5.5\to 3.5\,\text{A}$；P1–P4 全通过（P2 双步辐照度越界成功拒调，P3 推得 $G_2\approx 500\,\text{W/m}^2$） | [pdf:p3 Table I]、[pdf:p4 Sec. IV-D, Fig. 3] |
| 案例 3：直驱 PMSG 风电系统 | 风速序列 9/11/8 m/s（每段 6 s），时长 20 s，$u_{\text{dc,ref}}=700\,\text{V}$ | 转速平滑跟踪风速，发电功率与并网功率紧密匹配，直流母线稳控在 700 V 附近无明显超调，稳态功率系数 $C_p$ 保持 **0.435–0.438**；W1/W3/W4 通过（W3 推得 $v_2=11.34\,\text{m/s}$，满足 $v_2^3/v_1^3=2.00$），W2（80 m/s 异常风速）传参并附台风级语义警告 | [pdf:p3 Table I]、[pdf:p4–p5 Sec. IV-E, Fig. 4] |
| 12 次干跑总计 | 3 算例 × 4 层（L1–L4），严格参数传递标准 | 严格传递准确率 **10/12 (83.3%)**；2 例非严格项（R2、W2）均为缺少接口层数值范围约束所致“传参+警告”行为 | [pdf:p3 Table I]、[pdf:p5 Sec. IV-F] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码定位 | 原文定位 | 核心内容与回查用途 |
| :--- | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I | 核对作者 Yan Gao & Jin Xu（上海交通大学）、PSGEC 2026 会议出处（pp. 464–468）、DOI 与研究动机 |
| [pdf:p2] | Sec. I–III, Fig. 1 | 回查四层系统架构图（Fig. 1，含 5 个原子 API 与 6 步闭环数据流）、MCP 集成与模板三元组 $\mathcal{T}=\langle\mathcal{S},\mathcal{P},\mathcal{C}\rangle$ 定义 |
| [pdf:p3] | Sec. IV-A–C, Table I, Fig. 2 | 回查软硬件配置、开源仓库地址、四层干跑评测表（Table I，12 试验全记录）与 RC 电压及误差波形（Fig. 2） |
| [pdf:p4] | Sec. IV-D–E, Fig. 3 | 回查 `build_pv_case` MCP 工具签名源码、并网光伏 5 通道 EMT 波形图（Fig. 3）及 PMSG 风电设定 |
| [pdf:p5] | Fig. 4, Sec. IV-F, Sec. V, Refs [1]–[14] | 回查直驱 PMSG 风电 4 通道 EMT 波形图（Fig. 4）、L2 二分行为总结、未来工作与 14 篇参考文献 |
