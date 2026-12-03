# ModSolAgent: Automated Finite Element Code Generation for Abaqus via LLM-Based Agent

**作者**：Zidi Li, Hongwei Ge, Guozhi Tang, and Yuxuan Liu
**出处**：IEEE Transactions on Industrial Informatics, Vol. 22, No. 6, pp. 4693–4704, June 2026
**年份**：2026
**DOI**：10.1109/TII.2026.3669495
**Zotero key**：BUZUVJV4

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：将自然语言需求转为可执行 Abaqus Python 二次开发脚本，自动化有限元前处理（几何、材料、网格、装配）与求解（分析步、边界、载荷、提交作业） [pdf:p1–p3 Sec. I–II, Fig. 1–2]。通用 LLM 零样本生成易虚构 API 或出错。
- **架构与三阶段机制**：ModSolAgent 独立于 Abaqus 运行，通过官方 Python API 在命令行执行 `.py` 脚本，并以 Abaqus GUI 录制的 `abaqus.rpy` 为真值来源 [pdf:p3 Sec. II-B, Sec. III]。
  1. **结构化指令推理**：单次 LLM 调用将非结构化需求解析为分块指令 $I_r$，显式推理面（`face.getNormal()`/`face.pointOn()`）、线（`edge.pointOn()`）、点（`vertices.findAt()`/`DatumPointByMidPoint`）及局部/全局坐标变换 [pdf:p3–p4 Sec. III-A1]。
  2. **动态检索引导**：人工重构 `.rpy`（以几何邻近、法向、容差匹配替代硬编码 `fromSequenceMask`/`findAt` 并去冗余）建立可扩展指令–代码库 $D_{db}$ [pdf:p4 Sec. III-A2]。推理时用 `all-mpnet-base-v2` 余弦检索 Top-1 案例，槽位填充用户参数得引导模板 $\text{Guid}(Q)$ [pdf:p4–p5 Sec. III-A2, Fig. 3]。
  3. **迭代验证生成**：输入 $\langle I_r,\text{Guid}(Q)\rangle$ 生成脚本 $C$，经 `abqpy` 静态 API/语法检查与 Abaqus 运行日志反馈闭环迭代（上限 3 轮） [pdf:p5 Sec. III-A3]、[pdf:p8 Sec. IV-C2]。
- **轨迹蒸馏与轻量微调（AbqInstruct）**：由人工种子任务经 Evol-Instruct 模板扩充与人工精修提示词，采用 `GPT-4o`（文称约 70–120B 参数）作教师模型在 ModSolAgent 下生成轨迹，经 LLM 校验与 MinHash 去重得 1,105 条指令–代码对（95% 训练、5% 验证） [pdf:p5–p6 Sec. III-B1, Fig. 4]。在单张 NVIDIA A100 GPU 上用 LoRA 对 `Qwen2.5-Coder-7B`（chat 版，7B）和 `Llama3.1-8B`（chat 版，8B）做 SFT：冻结主干，在注意力与前馈层插入低秩适配器（新增参数 < 5%），仅对最终轮输出 token 计算损失 [pdf:p6 Sec. III-B2, Sec. IV-A4]。
- **验证边界与未报告项**：
  - **验证范围**：自建 36 题（12 领域 × 3 题，含复合/模糊/鲁棒三类）基准，覆盖悬臂梁、焊接梁、非线性材料、轴对称壳、平面应力/应变、壳梁单元、梁/盘模态与热应力分析 [pdf:p4 Sec. III-A2]、[pdf:p6 Sec. IV-A1]、[pdf:p9 Sec. IV-C3]。
  - **已声明局限**：反馈仅捕获语法与运行时报错，无法检出“运行收敛但违背物理/工程约束”的语义错误（22 次失败中 11 次未触发反馈） [pdf:p8 Sec. IV-C2]、[pdf:p10 Sec. VI]；检索库为静态专家库，未做在线自演化更新以防错误记忆污染 [pdf:p10–p11 Sec. VI]；未实测 ANSYS/Nastran 等非 Abaqus 求解器 [pdf:p11 Sec. VII]。
  - **未报告项**：LoRA 秩 $r$、$\alpha$、学习率、batch size、轮数、Abaqus 版本、检索库条目总数 $n$、推理耗时及表 I 与表 III 同模型分数差异的原因均未报告 [pdf:p4–p8 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：检索库 $\hat{I}_{db}=\{I_1,\dots,I_n\},\ \mathbf{h}_{I_i}^{(0)}\in\mathbb{R}^d,\ \hat{C}_{db}=\{C_1,\dots,C_n\}$ [pdf:p4 Eq. (1)]；余弦相似度 $\text{sim}(Q,I_i)=\frac{E(Q)\cdot E(I_i)}{\|E(Q)\|\|E(I_i)\|}$ [pdf:p5 Eq. (2)]；引导模板与生成 $\text{Guid}(Q)=\text{Temp}(I^*,C^*)$、$C=F(\text{Guid}(Q),I_r)$ [pdf:p5 Eq. (3)–(4)]；$\text{pass@}k=\mathbb{E}[1-\binom{n-c}{k}/\binom{n}{k}]$，实验取 $k=1,n=3,t=1$（共 108 次运行），脚本须同时通过无错执行、参数一致、物理量（如最大应力/位移）对齐真值三级校验 [pdf:p6 Sec. IV-A2, Eq. (5)]。
- **主结果（Table I & II，API 模型不微调；开源模型经 AbqInstruct LoRA 微调；基线 `GPT-5 + ILCG` 仅提供官方文档与示例）** [pdf:p7 Table I–II]：

| 模型 / 配置 | Modeling | Material | Meshing | Step | Boundary | Loading | Overall Pass@1 | 出处 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| GPT-5 + ModSolAgent | 87.96 | **99.07** | 97.22 | **98.14** | **94.44** | **96.67** | **83.33** | [pdf:p7 Table I] |
| Claude-Sonnet-4.5 + ModSolAgent | 91.67 | **99.07** | 98.15 | 95.37 | 90.74 | 93.33 | 82.41 | [pdf:p7 Table I] |
| DeepSeek-V3.1 + ModSolAgent | **93.35** | 97.22 | **99.07** | 95.37 | 90.74 | 86.67 | 79.63 | [pdf:p7 Table I] |
| Gemini-2.5-Pro + ModSolAgent | 76.85 | 91.67 | 88.89 | 86.11 | 77.78 | 70.00 | 69.44 | [pdf:p7 Table I] |
| Llama3.1-8B (LoRA) + ModSolAgent | 73.15 | 90.74 | 86.11 | 87.04 | 73.15 | 76.67 | 60.19 | [pdf:p7 Table I] |
| Qwen2.5-Coder-7B (LoRA) + ModSolAgent | 75.93 | 93.52 | 79.63 | 87.04 | 73.15 | 76.67 | 60.19 | [pdf:p7 Table I] |
| GPT-5 + ILCG（基线） | 78.70 | 89.81 | 88.89 | 89.81 | 77.78 | 74.44 | 65.74 | [pdf:p7 Table I] |

- **关键消融与对比结果**：
  - **组件消融（Table III）**：GPT-4o（Full 81.7 / w/o Reasoning 70.0 / Direct 8.3）；DeepSeek-V3（80.0 / 71.7 / 6.7）；Llama3.1-8B（Full 65.0 / w/o Reasoning 61.7 / w/o Reasoning & FT 53.3）；Qwen2.5-Coder-7B（61.7 / 55.0 / 50.0） [pdf:p8 Fig. 5, Table III]。
  - **反馈闭环（Table IV，108 次）**：初始 86/108（79.63%）；11 例触发反馈，`abqpy` 修 1/1（+0.93%），运行日志修 3/10（+2.77%），修复率 36.36%（4/11），最终 90/108（83.33%），共 25 次额外迭代且成功修复均在第 1 轮完成 [pdf:p8–p9 Table IV]。
  - **难度分层（Table V，Easy/Medium/Hard）**：GPT-5（92.59/84.44/72.22）、Claude-Sonnet-4.5（100/80.00/72.22）、DeepSeek-V3.1（100/75.55/69.44）、Gemini-2.5-Pro（88.89/73.33/47.20） [pdf:p9 Fig. 6, Table V]。
  - **检索消融（Table VI，Recall@1，cos/dot/euc）**：`all-mpnet-base-v2`（1.00/1.00/1.00）、`all-MiniLM-L6-v2`（0.97/0.97/0.97）、`msmarco-distilbert-base-v4`（0.55/0.53/0.55） [pdf:p9 Table VI]。
  - **智能体范式对比（Table VII，GPT-5，上限 3 轮）**：ModSolAgent 83.33%（1.23 轮，多物理场耦合失效）；Reflexion 69.44%（1.25 轮，建模/空间推理与坐标映射错）；ReAct 66.67%（2.00 轮，建模/分区与选面选边错） [pdf:p10 Table VII]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位 | 核心内容 | 何时回查 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 标题、Abstract、Sec. I | 卷期页码（Vol. 22, No. 6, p. 4693）、DOI、作者单位与问题定义 | 核对元信息与引言 |
| [pdf:p2] | Fig. 1、Sec. I–II-A | 传统 FEA/朴素 LLM 与 ModSolAgent 三阶段对比图；三大贡献 | 查流程对比与贡献声明 |
| [pdf:p3] | Fig. 2、Sec. II-B、Sec. III-A1 | Abaqus 六模块流程图；`abaqus.rpy` 原理；几何图元与坐标推理 | 查空间推理 API 规则 |
| [pdf:p4] | Fig. 3、Sec. III-A2、Eq. (1) | ModSolAgent 完整架构图（含软约束样例）；检索库定义与领域 | 核对架构图与检索库 |
| [pdf:p5] | Sec. III-A2–B1、Eq. (2)–(4) | 余弦检索、模板构造与代码生成公式；`abqpy`+日志闭环 | 查公式与 `abqpy` 闭环 |
| [pdf:p6] | Fig. 4、Sec. III-B、Sec. IV-A、Eq. (5) | AbqInstruct 蒸馏图；1,105 样本；7B/8B LoRA 与 A100；36 题与 `pass@k` | 核对蒸馏、LoRA 与评测标准 |
| [pdf:p7] | Table I–II、Sec. IV-B | 六维分步与总 Pass@1 主结果表；模块开关表与 ILCG 基线 | 核对主表与基线配置 |
| [pdf:p8] | Fig. 5、Table III、Sec. IV-C1–C2 | 组件消融柱图与数值表；108 次运行反馈统计分析 | 核对消融与语义漏检数 |
| [pdf:p9] | Table IV–VI、Fig. 6、Sec. IV-C3–C4 | 反馈明细表；Easy/Medium/Hard 折线图与表；嵌入检索消融表 | 核对反馈、难度与检索表 |
| [pdf:p10] | Table VII、Sec. IV-C5、Sec. V–VI | ReAct/Reflexion 对比表；相关工作；静态库与物理有效性风险 | 核对智能体对比与讨论 |
| [pdf:p11] | Sec. VI（续）、Sec. VII、Refs [1]–[19] | ANSYS/Nastran 迁移局限（APDL/PCL、硬编码日志）与适配规划 | 核对跨求解器局限 |
| [pdf:p12] | Refs [20]–[29]、作者简介 | 其余参考文献（至 p. 4704）与四位作者简介 | 核对终页页码与引文 |
