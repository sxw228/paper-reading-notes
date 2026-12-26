# AnalogAgent: Self-Improving Analog Circuit Design Automation with LLM Agents

**作者**：Zhixuan Bao, Zhuoyi Lin, Jiageng Wang, Jinhai Hu, Yuan Gao, Yaoxin Wu, Xiaoli Li, Xun Xu
**出处**：Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2 (KDD ’26)
**年份**：2026
**DOI**：10.1145/3770855.3818993
**Zotero key**：XWQDCAZE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
现有 LLM 模拟电路设计自动化面临三类瓶颈：单模型循环将代码生成、诊断与修正耦合；多轮迭代产生上下文衰减（context attrition），模型倾向压缩历史规范与诊断细节；依赖外部拓扑库或专家数据库，在无库或私有环境下受限 [pdf:p1 Abstract] [pdf:p2 Sec. 1]。本文提出免训练框架 AnalogAgent，耦合多智能体系统（MAS）与自演化记忆（SEM），无需额外专家反馈、外部数据库或预建电路库，实现可执行 SPICE/PySpice 脚本的自动生成、修复与跨任务迁移 [pdf:p1 Abstract] [pdf:p2–p3 Sec. 1–2.2]。

### 方法机制
问题形式化为带仿真验证的免训练代码生成：输入 $I=(x,\tau,\Omega,\Phi_{\text{task}})$，输出满足硬约束与功能断言的脚本 $c\in\mathcal{P}$ [pdf:p3 Sec. 3.1]。闭环流程含四个环节 [pdf:p3–p5 Sec. 3.2–3.5] [pdf:p10 Appendix B]：
1. **Code Generator Agent**：将任务描述 $x$ 与 SEM 检索的知识 $r_t$ 拼接为提示词 $P_t$，生成可执行 PySpice/SPICE 脚本 $c_t$ [pdf:p3 Sec. 3.3]。
2. **Design Optimizer Agent**：执行五阶段检查——（a）需求与网表合规、（b）仿真与直流工作点、（c）DC 扫描传输验证、（d）任务功能测试、（e）波形合理性 [pdf:p3 Sec. 3.3] [pdf:p11 Fig. 6]；需传输曲线验证时额外经 DC 扫描筛选可行偏置并注入重评 [pdf:p3 Sec. 3.3]；失败时将诊断日志与波形反馈转为局部修复指令 [pdf:p10 Algorithm 1] [pdf:p11 Fig. 6]。
3. **Knowledge Curator Agent 与 SEM**：将成功与失败反馈束 $f_t$ 提炼为结构化规则与代码模式 $\Delta_t$（含基于 DC 扫描图的模态反思）[pdf:p3–p4 Sec. 3.3] [pdf:p11 Fig. 6]，在自适应设计手册（Adaptive Design Playbook）中经面向 $\Omega$ 的冲突检查、过滤与去重完成增量更新；检索时优先按电路类型 $\tau$ 精确匹配，否则回退至子串匹配 [pdf:p4 Sec. 3.4]。
4. **参数优化**：可行电路沿用 AnalogCoder-Pro 流程，由 LLM 选定可调器件参数与范围，调用 Optuna TPE 贝叶斯优化迭代寻优 [pdf:p4 Fig. 2] [pdf:p5 Sec. 3.5]。

### 精确边界条件
- **已验证范围**：30 项模拟电路基准（Easy 8、Medium 5、Hard 17，源自 AnalogCoder 与 AnalogCoder-Pro）的主结果、5 次试验稳定性、开销与消融 [pdf:p5–p7 Sec. 4.1–4.3] [pdf:p11 Table IV]；Qwen3 1.7B/4B-Instruct/8B/14B 紧凑开源模型适配 [pdf:p8 Sec. 4.6]；源自 AnalogGenie 的 5 类未见复杂放大器与运放跨问题迁移 [pdf:p10 Appendix C]。
- **显式前置条件**：需给定自然语言指令、任务类型、明确接口/API 约束 $\Omega$ 及可执行仿真验证脚本与断言 $\Phi_{\text{task}}$ [pdf:p3 Sec. 3.1]；后端依赖 PySpice 检查流 [pdf:p10–p11 Appendix B, Fig. 6]；主基准固定 $n=30$ 计算 Pass@k，Fig. 2 标注 `Max Attempts = 3` [pdf:p4 Fig. 2] [pdf:p5 Sec. 4.1]。
- **本文未涵盖或未报告**：未报告 Sec. 3.5 Optuna TPE 参数优化阶段的独立定量结果（增益、带宽、功耗等）[pdf:p5–p8 Sec. 3.5, Sec. 4]；未涵盖真实商业 PDK、版图寄生与流片验证（列为未来工作）[pdf:p8–p9 Sec. 4.6, Sec. 5]；未说明 Algorithm 1 预算 $K$ 与 `Max Attempts = 3` 的映射，未注明 Appendix C 未见拓扑实验的骨干模型 [pdf:p4 Fig. 2] [pdf:p10 Appendix B–C]；Fig. 5 右图 Pass@5 未给精确数值 [pdf:p8 Fig. 5, Sec. 4.6]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **通过判定与执行** [pdf:p3 Eq. (1)–(5)]：$\text{PASS}(c)=1 \iff (e=0)\wedge(s=0)\wedge(\bigwedge_{k=1}^{K}\varphi_k(z)=1)$（$e,s\in\{0,1\}$ 为程序与仿真错误标志，$z$ 为仿真输出，$\varphi_k$ 为断言）；生成与偏置重评为 $P_t=P_{\text{task}}(x)\oplus r_t$，$r_t=\mathcal{R}(M_t,\tau)$，$c_t=\mathcal{G}(P_t)$，$(e_t,s_t,\ell_t,z_t)=\mathcal{E}(c_t)$，$v_t=\mathcal{B}(\mathcal{D}(c_t))$，$\tilde{c}_t=\mathcal{T}(c_t,v_t)$。
- **SEM 更新、检索与闭环** [pdf:p4 Eq. (6)–(9)]：$f_t=(x,c_t,e_t,s_t,\ell_t,z_t,\text{PASS}(c_t))$，$\Delta_t=\phi(f_t)$，$M_{t+1}=\mathcal{U}(M_t,\Delta_t)=\text{Dedup}(\text{Filter}(M_t\parallel\Delta_t;\Omega))$（按源页图还原嵌套括号）；检索 $r(\tau)$ 优先精确匹配 $\mathcal{R}[\tau]$，否则取最小子串键 $\mathcal{R}[k^*]$（$k\prec\text{str}(\tau)$）或 $\varnothing$；随后由 $M_{t+1}$ 构造 $r_{t+1},P_{t+1},c_{t+1}$。
- **指标与环境** [pdf:p5 Sec. 4.1] [pdf:p10 Appendix A]：$\text{Pass@}k = 1 - \binom{n-c}{k}/\binom{n}{k}$（固定 $n=30$）。环境为 Ubuntu 20.04、Python 3.10、2×RTX A6000（CUDA 12.4），本地开源模型用 vLLM，API 模型用厂商 SDK；基线含 SPICEPilot、AnalogCoder、AnalogCoder-Pro。

### 核心量化表

**表 A：30 任务主结果（Table I）与 5 次试验均值±标准差及首次成功开销（Table II，框架用 Gemini-2.5-Flash）** [pdf:p6 Table I–II]

| 方法（骨干） | T-I P@1 | T-I P@5 | T-II Easy | T-II Med | T-II Hard | T-II Avg | Tokens(K) | Time(min) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| DeepSeek-V2-Lite | 6.7 | 11.4 | 12.7±2.9 | 10.0±2.9 | 3.4±1.3 | 6.4±2.5 | NA | NA |
| Llama3-8B | 8.6 | 27.0 | 18.9±11.9 | 10.1±5.6 | 1.8±1.2 | 7.8±4.5 | NA | NA |
| SPICEPilot (Gemini) | 50.1 | 96.5 | 48.4±15.0 | 47.1±13.1 | 40.7±6.3 | 43.7±9.3 | 251.5 | 2.6 |
| AnalogCoder (Gemini) | 47.6 | 66.4 | 87.6±4.8 | 34.0±4.2 | 39.1±1.9 | 50.9±2.6 | NA | NA |
| AnalogCoder (GPT-5) | 60.8 | 71.5 | — | — | — | — | — | — |
| AnalogCoder-Pro (Gemini) | 81.7 | 93.0 | 91.9±3.4 | 83.2±4.4 | 73.3±1.7 | 81.7±1.1 | 40.2 | 2.1 |
| AnalogCoder-Pro (GPT-5) | 88.6 | 98.2 | — | — | — | — | — | — |
| AnalogAgent (Gemini) | 92.0 | 99.9 | 98.3±1.6 | 87.1±2.9 | 88.7±0.9 | 92.3±0.6 | 32.0 | 1.3 |
| AnalogAgent (GPT-5) | 97.4 | 100.0 | — | — | — | — | — | — |

注：Gemini 指 Gemini-2.5-Flash；NA 表至少一任务未解出；“—”为 Table II 未单列 [pdf:p6 Table II]。

**表 B：消融（Table III，Gemini-2.5-Flash）、紧凑模型（Sec. 4.6）与未见电路迁移（Appendix C）** [pdf:p7 Table III] [pdf:p8 Sec. 4.6] [pdf:p10 Appendix C]

| 组别 | 配置/模型 | 分组或对比结果 | 总 Pass@1 (%) | 总 Pass@5 (%) |
|---|---|---|---:|---:|
| 消融 | Gemini-2.5-Flash（基座） | Easy 78.3/85.2；Med 60.0/60.0；Hard 34.5/41.0 | 50.4 | 56.0 |
| 消融 | w/o MAS, w/o SEM | Easy 82.9/97.7；Med 64.7/80.0；Hard 43.7/52.8 | 63.8 | 76.8 |
| 消融 | w/ MAS, w/o SEM | Easy 94.2/100.0；Med 75.3/92.5；Hard 68.8/70.9 | 79.4 | 87.8 |
| 消融 | w/o MAS, w/ SEM | Easy 88.8/98.6；Med 56.0/66.2；Hard 45.1/54.3 | 58.6 | 68.1 |
| 消融 | AnalogAgent（完整版） | Easy 100.0/100.0；Med 86.7/99.6；Hard 89.8/100.0 | 92.0 | 99.9 |
| 紧凑模型 | Qwen3 1.7B/4B/8B/14B | Base Pass@1: 2.4/28.2/23.3/35.3 → AnalogAgent: 22.2/62.3/72.1/76.7 | 8B 达 72.1 (+48.8%) | 未报告数值 |
| 未见迁移 | 5 类未见复杂电路 | w/o SEM 44.7%；空手册 Task $i$ 70.7%；含先验 SEM 92.4% | 92.4 | 未报告 |

**原稿口径微差注记**：（1）Fig. 1 中 Task 25 的 AnalogCoder-Pro 标为 53.3、AnalogAgent 标为 86.7，而 Table I 中 Task 25 为 AnalogCoder-Pro (GPT-5) 40.0、AnalogCoder-Pro (Gemini) 3.3、AnalogAgent (Gemini) 53.3、AnalogAgent (GPT-5) 86.7 [pdf:p2 Fig. 1] [pdf:p6 Table I]；（2）Table III 中 `w/o MAS, w/ SEM` 总 Pass@1 为 58.6（低于 `w/o MAS, w/o SEM` 的 63.8），正文 Sec. 4.3 仅强调其 Easy 提升 [pdf:p5 Sec. 4.3] [pdf:p7 Table III]；（3）Fig. 4 中 Task 9 纵轴标为 `Pass@1` 且终值 99.8，而 Table I 中 Task 9 的 AnalogAgent (Gemini) Pass@1 为 66.7、Pass@5 为 99.8，GPT-5 Pass@1 为 100.0 [pdf:p6 Table I] [pdf:p8 Fig. 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与资产 | 展示内容 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. 1 | 题名、8 位作者与单位、KDD ’26 出处、DOI、代码链接及引言 | 核验题录、摘要声明与开源地址 |
| [pdf:p2] | Fig. 1、Sec. 1–2.1 | Hard Task 25 上下文衰减曲线（3.8K→1.4K vs 4.1K；7 min vs 17.13 s）与 EDA 综述 | 核对衰减曲线及与 Table I 口径差异 |
| [pdf:p3] | Sec. 2.2、Sec. 3.1–3.3、Eq. (1)–(5) | LLM 电路设计综述、问题形式化及生成/优化公式 | 核查通过条件与五阶段检查公式 |
| [pdf:p4] | Fig. 2、Sec. 3.3–3.4、Eq. (6)–(9) | 框架总览图（含 `Max Attempts = 3` 与尺寸优化）及 SEM 更新检索公式 | 查系统总架构及 Eq. (7) 括号形式 |
| [pdf:p5] | Sec. 3.5、Sec. 4.1–4.3 | Optuna TPE 优化、30 任务设置、Pass@k 定义与主结果/消融分析 | 核实基准划分、$n=30$ 与文字结论 |
| [pdf:p6] | Table I–II、Sec. 4.4–4.5 | 30 任务逐项 Pass@1/Pass@5 主表、5 次试验方差及 Token/耗时表 | 查单任务明细与成本统计 |
| [pdf:p7] | Table III、Fig. 3、Sec. 4.5 | MAS/SEM 四组消融表与 Task 25 迭代 0–30 修复及规则演进案例 | 核对消融完整数值与报错修复轨迹 |
| [pdf:p8] | Fig. 4–5、Sec. 4.6 | Task 1 规则 R1–R5 向 Task 9/10 迁移网表与电路图，Qwen3 缩放曲线 | 核验迁移电路图、网表与小模型趋势 |
| [pdf:p9] | Sec. 5、Ack、Ref [1]–[26] | 结论、未来工作（复杂电路、AI 安全与本地隐私）、致谢与参考文献 | 查证作者自述局限与引用来源 |
| [pdf:p10] | Ref [27]–[35]、App. A–C、Alg. 1 | 复现环境、推理伪代码 Algorithm 1 与 5 类未见拓扑迁移数据 | 核查硬件配置、伪代码与未见迁移 |
| [pdf:p11] | Table IV、Fig. 6 | 30 任务清单（Easy/Med/Hard 着色）与 MAS–SEM 端到端 PySpice 工作流详图 | 查全部电路类型与五阶段脚本细节 |
