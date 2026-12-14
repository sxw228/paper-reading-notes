# Grid-Orch: An LLM-Powered Orchestrator for Distribution Grid Simulation and Analytics

**作者**：Boming Liu, Jin Dong, Jianming Lian
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 13, pp. 727–738
**年份**：2026
**DOI**：10.1109/oajpe.2026.3721083
**Zotero key**：6XCRL832

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

论文针对配电网工程人力短缺（引述 IEEE PES 与 Kearney 预测至 2030 年缺口达 150 万名工程师）以及 OpenDSS 需编写脚本、商业软件许可成本高、现有 LLM 电力工具缺乏标准协议与气隙本地部署支持等痛点，提出基于模型上下文协议（MCP）的配电网仿真与分析编排框架 Grid-Orch [pdf:p1–p2 Sec. I]。系统将自然语言查询转化为带类型校验的 MCP 工具调用，由底层 OpenDSS 执行全部数值计算，从而将语言编排与物理求解解耦 [pdf:p3–p4 Sec. III-A]。

方法采用四层解耦架构与三层 Web 部署（图 2–5）：Layer 1（Next.js 16 / React / Recharts 前端）提供对话面板、五标签页 QSTS 仪表盘与交互式拓扑图；Layer 2（FastAPI 0.110 后端）通过供应商无关适配器支持云端（Gemini、Claude）与本地（Ollama、llama-cpp）四类模型，满足 NERC CIP 气隙运行需求；Layer 3（MCP Server）通过 JSON-RPC 2.0 暴露 11 大类共 36 个 OpenDSS 工具（Tools）、电路 DSS 文件（Resources）与电力工程提示模板（Prompts），充当能力防火墙，禁止任意代码执行，并通过结构化错误提示支持 LLM 自纠错；Layer 4 通过 `opendssdirect.py` 进程内调用 OpenDSS，配合 PostgreSQL 与 MinIO 持久化会话与电路包 [pdf:p4–p7 Sec. III–V]。为避免多步复杂分析中 LLM 编排的非确定性，系统在工具之上引入 Skills 层（图 4、表 4），以 Python 类封装确定性多步流水线（电容器 PSO 优化配置、电压越限分析、过电压治理），由 LLM 仅负责选择技能与参数 [pdf:p6–p7 Sec. IV-B]。

精确边界与未报告项：
- **分析范围边界**：当前实现仅集成 OpenDSS（稳态潮流与 QSTS），明确未覆盖电磁暂态（EMT）、暂态稳定、短路电流或完整 IEEE 1547 保护配合评估（如 Use Case 1 仅做稳态电压合规筛查）；电压越限分析技能仅报告正序电压幅值，未在技能层暴露三相不平衡分相分析（虽工具层支持） [pdf:p7 Sec. IV-B]（亦见 [pdf:p10 Sec. VI-B] 与 [pdf:p11 Sec. VII-B]）。
- **并发与扩展边界**：单服务进程仅维护单个 OpenDSS 引擎实例，多会话并发经队列串行化，并行扩展需多容器水平部署；作者指出随着工具目录扩大，描述重叠可能导致工具选择准确率下降，尚未实现语义工具检索层 [pdf:p5 Sec. III-D]（局限见 [pdf:p11 Sec. VII-B]）。
- **可靠性与未报告项**：作者明确声明 MCP 边界、Skills 与错误提示仅降低而非消除 LLM 选错工具、误解中间结果或臆断参数的风控风险，输出须经人工工程复核；全文未报告正式用户研究、多轮任务准确率/错误率统计、Token 成本、LLM 超参数（温度/采样设置）、具体本地硬件规格（GPU/CPU）及源码仓库链接 [pdf:p10–p11 Sec. VI-E, VII-B]。

## 2. 关键公式、实验配置与核心量化表

**核心公式与判据**：过电压治理技能按优先级依次执行调压器分接头调节（范围 $-16$ 至 $+16$）、并联电抗器配置与多余电容器切除，其中并联电抗器无功容量定容公式为 [pdf:p6 Sec. IV-A]（公式见 [pdf:p7 Sec. IV-B]）：
$$Q_{\text{reactor}} = \frac{V_{\text{actual}}^2 - V_{\text{target}}^2}{X}$$
电压合规标准范围为 $0.95\text{–}1.05\text{ p.u.}$；电压越限分析技能将偏差分级为严重（$>3\%$）、中度（$2\%\text{–}3\%$）和轻度（$<2\%$） [pdf:p6–p7 Sec. IV]。电容器配置技能采用粒子群优化（PSO）迭代寻优 `(bus, kvar)` 组合并排除过电压母线 [pdf:p7 Sec. IV-B]（应用见 [pdf:p10 Sec. VI-D]）。

**工具库与实验配置**：MCP 工具库共 36 个工具、11 类：Core Circuit（6）、LoadShape（6）、QSTS Simulation（4）、Profile Library（3）、Results Export（2）、Capacitor Mgmt（3）、Reactor Mgmt（3）、Regulator/Tap（3）、Circuit Library（2）、Topology（1）、Skill Invocation（3） [pdf:p7 Table 3]。内置 10 条源自 End-Use Load Profiles 的合成负荷曲线，支持 IEEE 13 节点、IEEE 123 节点及 2,356 节点 SmartDS 馈线（支持 CSV/JSON 导出与 JWT 鉴权） [pdf:p8–p9 Sec. V-B–C]。演示用例覆盖 IEEE 13 节点（2 MW 光伏接入母线 675 筛查、负荷 671 的 24 小时居民负荷 QSTS、PSO 电容器电压优化）与 IEEE 123 节点可扩展性评估（云端：Gemini 2.5 Flash；本地：Ollama 运行 Llama 3.1 8B） [pdf:p10 Sec. VI]。

| 实验场景 / 工作流（IEEE 123 节点基准与 13 节点演示） | 关键结果与数值一致性 | 云端耗时（Gemini 2.5 Flash） | 本地耗时（Llama 3.1 8B / Ollama） |
| :--- | :--- | :--- | :--- |
| IEEE 13 节点：2 MW 光伏接入母线 675 [pdf:p10 Sec. VI-B] | 自主修改模型、潮流与越限分析，与 OpenDSS 直接脚本数值一致 | $<2\text{ min}$（文中定性报告） | 未报告 |
| IEEE 13 节点：24h QSTS（负荷 671 居民曲线） [pdf:p10 Sec. VI-C] | 检出 5 个越限时步，最低电压 0.9608 p.u.，自动填充 5 标签页仪表盘 | 未单列 | 未报告 |
| IEEE 13 节点：电容器 PSO 优化 [pdf:p10 Sec. VI-D] | 优化后全部节点电压处于 0.95–1.05 p.u. 合规区间 | 未单列 | 未报告 |
| IEEE 123 节点：全网电压分析 [pdf:p10 Table 5] | 最小、最大及平均标幺电压与直接 OpenDSS 脚本一致 | 4.2 s | 8.3 s |
| IEEE 123 节点：24 小时 QSTS 分析 [pdf:p10 Table 5] | 完整工具链自主执行 | 9.1 s | 12.1 s |
| IEEE 123 节点：电压越限检测 [pdf:p10 Table 5] | 全部 28 个欠电压母线准确检出，与直接脚本一致 | 5.3 s | 9.5 s |
| IEEE 123 节点：电容器优化 [pdf:p10 Table 5] | 消除全部 28 处欠电压越限（完整故障分析会话端到端 19.6 s） | 7.5 s | 15.6 s |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位（章节 / 公式 / 图表） | 回查价值 |
| :--- | :--- | :--- |
| p1 | 题名、作者单位、DOE 资助声明、摘要、Sec. I 引言 [pdf:p1 Abstract] | 核对期刊名（IEEE OAJPE）、DOI、卷页码（Vol. 13, 727–738） |
| p2 | Sec. I 四大缺口与四项贡献；Sec. II 相关工作与 MCP 概述 [pdf:p2 Sec. I] | 核对 4 项研究缺口及与 PowerAgent 的定位差异 |
| p3 | Fig. 1 流程对比，Table 1 系统对比，Table 2 与 PowerAgent 对比；Sec. III-A [pdf:p3 Table 1] | 核对 7 个竞品系统协议/工具数及与 PowerAgent 四维对比 |
| p4 | Fig. 2 总体原理图，Fig. 3 四层架构图；Sec. III-A–B MCP 三原语 [pdf:p4 Fig. 3] | 回查 MCP JSON-RPC 2.0 能力防火墙与四层模块划分 |
| p5 | Fig. 4 Skills 架构，Fig. 5 三层 Web 技术栈；Sec. III-C–D，Sec. IV [pdf:p5 Fig. 4] | 核对前端/后端/数据层技术栈版本与单实例串行并发说明 |
| p6 | Fig. 6 聊天界面，Fig. 7 六步端到端管道；Sec. IV-A–B [pdf:p6 Fig. 7] | 回查工具调用自纠错回路与典型工具链调用序列 |
| p7 | Table 3 36 工具清单，Table 4 Tool 与 Skill 对比；Sec. IV-B 公式与 Sec. V-A [pdf:p7 Table 3] | 核对 11 类工具分布、$Q_{\text{reactor}}$ 公式及三类技能机制 |
| p8 | Fig. 8 对话内嵌柱状图，Algorithm 1 交互流程，Fig. 9 IEEE 13 拓扑；Sec. V-B–C [pdf:p8 Algorithm 1] | 回查 JSON 接地渲染机制、内置负荷曲线与拓扑编码规则 |
| p9 | Fig. 10–11 QSTS 仪表盘，Fig. 12 IEEE 123 拓扑；Sec. V-C，Sec. VI-A [pdf:p9 Fig. 10] | 核对五标签页仪表盘功能与会话初始化流程 |
| p10 | Sec. VI-B–E 三个演示用例与 123 节点评估，Table 5 耗时表；Sec. VII-A [pdf:p10 Table 5] | 核对云端/本地耗时精确数值与 28 处欠压消除结果 |
| p11 | Sec. VII-A–C 讨论、局限性、未来工作与结论；致谢；Ref. [1] [pdf:p11 Sec. VII-B] | 核对 LLM 风险三层缓解、未覆盖 EMT/保护及未来路线 |
| p12 | References [2]–[48] [pdf:p12 References] | 查证 MCP、PowerAgent、OpenDSSDirect.py 与 SmartDS 文献 |
