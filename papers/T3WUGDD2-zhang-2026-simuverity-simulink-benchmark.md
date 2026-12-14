# SimuVerity: Benchmarking Agents for Engineering-Grade Simulink Model Generation

**作者**：Ruiqi Zhang, Jiahao Wang, Mingxuan Li, Haichen Luo, Chaoting Wang, Guoyu Mou, Keyu Lai, Hanchao Lv, Jiaxu Wang, Yibo Zheng, Aijun Yang, Xiaohua Wang
**出处**：arXiv preprint arXiv:2610.02304v1 [cs.SE]
**年份**：2026
**DOI**：10.48550/arXiv.2610.02304
**Zotero key**：T3WUGDD2

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：现有 Simulink 基准（SLGPT、SimuGen、SimuBench）主要检验模型交付/编译执行或与单一参考模型的结构相似度，无法验证候选模型在规定工况域内是否满足工程需求；ASWE-Bench 仅限汽车软件逻辑与控制 [pdf:p1–p3 Sec. 1–2] [pdf:p13 Table 6]。
- **基准与构建**：构建跨 10 工程领域的 101 项文本到 `.slx` 任务（电力电子与控制 9、机械 11、机器人 10、热力学 11、流体 11、汽车 11、电池 10、航空航天 10、通信 9、生物医学 9），按规范构建且不限模块选型、布局与子系统层级 [pdf:p3–p4 Sec. 3.1] [pdf:p4 Table 1]。参考系统源于公开项目、论文制品与专家自建，经依赖修复与去重后，由专家运行原生仿真生成可执行系统画像，据此编写提示词并构造 595 个原生仿真场景：工况包络（205）、交互与故障（189）、时序过程（79）与机理因果检验（122） [pdf:p3 Fig. 2] [pdf:p4–p5 Sec. 3.2–3.3] [pdf:p14 Table 7]。
- **分层评估**：三道前置门禁为交付 $r_t^{\mathrm{del}}$、原生可执行 $r_t^{\mathrm{exe}}$ 与工程合格门禁 $r_t^{G}$（检必需功能角色、信号连通与合规输出）；过 $G$ 模型按六维打分：目标精度 $A$（101 题）、输出质量 $Q$（101 题）、机理保真 $M$（93 题）、控制因果 $C$（35 题）、工况鲁棒 $R$（101 题）、动态恢复 $D$（98 题） [pdf:p5–p6 Sec. 3.4] [pdf:p14 Table 8]。两位专家盲评 30 例分层样本，专家间加权 Cohen's $\kappa=0.90$，评估器与专家均分 Spearman $\rho=0.94$（18 例非零分 $\rho=0.88$） [pdf:p6 Sec. 3.4] [pdf:p17 Table 11]。
- **关键实证发现**：
  - 六系统最高分仅 42.86（参考均值 96.01），经成对自助法分为四档（相邻档位 Wilcoxon $p\le 0.012$） [pdf:p6 Table 2] [pdf:p18 Table 14]。
  - 结构相似度不可靠：Opus 4.8 Run 1 的 95 例交付模型中 58.95%（56/95）非参考一致；结构迥异组过 $G$ 均分 61.20 高于参考一致组 59.80，且参考一致组有 7 例 0 分（含 2 例过 $G$） [pdf:p7–p8 Sec. 4.3] [pdf:p8 Table 4] [pdf:p22 Table 21]。
  - 布局混乱：Opus 4.8 Run 1 中 31 个 $\ge 70$ 分模型有 8 例严重混乱；仅重排坐标与连线后，8 例重叠均降为 0，交叉密度降 22.7%–85.1% [pdf:p8–p9 Sec. 4.5] [pdf:p23 Table 22]。
- **验证边界与未报告项**：原生 MATLAB/Simulink R2025a 仿真评测较慢 [pdf:p10 Sec. 5] [pdf:p17 Appendix D.1]；评测以“模型+框架”整体计（GPT-5.5 用 Codex，其余用 Claude Code），未做同框架解耦 [pdf:p17 Appendix D.1]；未报告单任务耗时、Token 与费用。

## 2. 关键公式、实验配置与核心量化表

- **评分公式**：$\mathcal{V}_t(x)=(r_t^{\mathrm{del}}, r_t^{\mathrm{exe}}, r_t^{G}, \mathbf{v}_t)$，观测量映射为效用 $u_{t,s,k}=\phi_{t,s,k}(z_{t,s,k})\in[0,1]$，经多对多关系 $\mathcal{R}_t\subseteq \mathcal{S}_t\times\mathcal{K}_t\times\mathcal{P}$ 聚合为 0–100 维度分 $v_t^d=\mathrm{Agg}_{t,d}(\{u_{t,s,k}\mid (s,k,d)\in\mathcal{R}_t\})$，总分为加权几何平均 [pdf:p5–p6 Sec. 3.4]：
  $$S_t(x)=\Gamma_t(r_t^{\mathrm{del}}, r_t^{\mathrm{exe}}, r_t^{G})\prod_{d\in\mathcal{P}_t}(v_t^d)^{w_{t,d}}, \qquad \sum_{d\in\mathcal{P}_t}w_{t,d}=1$$
  示例权重：XAUTO-07 为 $0.25/0.10/0.25/0.20/0.10/0.10$ [pdf:p16 Eq. (1)]；XAERO-04（不含 $C$）为 $0.20/0.15/0.30/0.20/0.15$ [pdf:p5 Fig. 3]。
- **实验设置**：MATLAB/Simulink R2025a，Claude Code 2.1.238 / Codex 0.149.0，各模型用最高推理档（`max`/`xhigh`）与官方上下文（262k–1.05M）；每任务跑 3 次取均，阻断外网与示例目录并隐藏参考 `.slx` 与评分脚本 [pdf:p7 Sec. 4.1] [pdf:p17 Table 12]。

| 系统 | 总分 (95% CI) | 交付/可执行/G通过 | 端到端 A/Q/M/C/R/D | 过G A/Q/M/C/R/D | 一致G率 |
| --- | --- | --- | --- | --- | --- |
| Opus 4.8 + Claude Code | 42.86 [37.03, 48.73] | 94.72% / 86.47% / 76.90% | 47.95/63.24/52.34/48.82/46.72/45.90 | 62.28/82.21/65.25/58.92/60.73/58.65 | 92.08% |
| GPT-5.5 + Codex | 41.72 [35.29, 48.31] | 98.68% / 94.72% / 75.58% | 48.80/61.94/56.34/44.87/46.05/44.81 | 64.57/81.96/72.43/53.62/60.92/59.07 | 89.11% |
| DeepSeek-V4-Pro + CC | 28.40 [22.01, 34.76] | 97.03% / 88.12% / 61.39% | 36.08/49.31/38.05/38.57/33.75/33.93 | 58.78/80.32/59.32/57.59/55.07/54.50 | 82.18% |
| Qwen3.8-Max + CC | 25.01 [18.85, 31.37] | 89.77% / 80.86% / 53.80% | 31.24/42.20/34.62/29.15/29.77/32.41 | 58.03/78.46/60.57/48.47/55.40/59.14 | 86.14% |
| GLM-5.3-Flash + CC | 4.98 [2.40, 8.04] | 96.04% / 48.18% / 13.20% | 7.03/9.72/7.25/8.92/7.02/6.60 | 54.23/75.01/50.62/55.33/53.45/52.14 | 81.19% |
| Qwen3.8-27B-FP8 + CC | 1.60 [0.41, 2.99] | 30.36% / 13.53% / 6.27% | 3.09/4.38/3.34/4.91/2.81/3.28 | 49.51/68.50/51.81/57.25/45.14/51.00 | 89.11% |
| Reference (101 例) | 96.01 | 100% / 100% / 100% | 未报告 | 未报告 | — |

来源：[pdf:p6 Table 2]、[pdf:p8 Table 3]、[pdf:p18 Table 13]。

- **工具消融（Opus 4.8，10 领域各 1 高分题，3 次均）**：Full MCP 交付/可执行/G通过 100%/100%/100%，总分 78.46；No-Simulation MCP 降至 53.33%/33.33%/13.33%，总分 7.88（10/10 下降，$p=0.002$）；Batch-only 为 60.00%/50.00%/40.00%，总分 18.23（8/10 下降，$p=0.010$） [pdf:p9 Table 5] [pdf:p18 Table 16]。
- **跨领域瓶颈（Opus 4.8）**：电力电子（总分 25.99，G 44.44%，过 G 58.49）与流体（48.92）为门禁主导；电池（33.13，G 86.67%，过 G 38.29）与航空（42.49）为过 G 性能瓶颈；机械（32.85）与通信（33.16）为复合瓶颈 [pdf:p20 Table 18]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 原文定位 | 核心内容与回查时机 |
| --- | --- | --- |
| [pdf:p1 Fig. 1] | 首页, Abstract, Sec. 1 | 核对作者/单位/arXiv 印记与 10 领域/6 系统雷达图 |
| [pdf:p2 Sec. 1] | Sec. 1 续 | 查基准缺口论证与三项主要贡献 |
| [pdf:p3 Fig. 2] | Sec. 2, Sec. 3.1 | 查端到端流水线框图、相关工作与任务定义 |
| [pdf:p4 Table 1] | Sec. 3.2–3.3 | 查 10 领域任务数、画像构建/质控与前两类场景 |
| [pdf:p5 Fig. 3] | Sec. 3.3–3.4 | 查 XAERO-04 评测案例图与 $\mathcal{V}_t$/$\mathbf{v}_t$/$\mathcal{R}_t$ 定义 |
| [pdf:p6 Table 2] | Sec. 3.4, Sec. 4.1 | 查主总分/门禁表、评分聚合公式与专家效度验证 |
| [pdf:p7 Sec. 4.1] | Sec. 4.1–4.3 | 查 MCP/隔离/3 次重跑协议与结构相似度统计 |
| [pdf:p8 Table 3] | Table 4, Sec. 4.4–4.5 | 查六维得分详表、结构分组表与布局混乱概述 |
| [pdf:p9 Table 5] | Fig. 4, Sec. 4.6, Sec. 5 | 查 XROBO-08 布局前后图与工具消融主表 |
| [pdf:p10 Sec. 5] | AI Use, Reproducibility, Refs | 查局限声明、开源仓库内容与首批文献 |
| [pdf:p11 References] | References 续 | 核对可执行工程基准与 MATLAB MCP 文献 |
| [pdf:p12 References] | References 续 | 核对模型发布注记与评测方法论文献 |
| [pdf:p13 Table 6] | Appendix A, Appendix B | 查 7 个相关基准对比表与 XAERO-04 任务卡 |
| [pdf:p14 Table 7] | Appendix B, C.1–C.2, Table 8 | 查 XAERO-07/XAUTO-07 任务卡、595 场景与维度适用数 |
| [pdf:p15 Table 9] | Appendix C.2–C.3 | 查 G 门禁细则与 XAUTO-07 五场景映射表 |
| [pdf:p16 Eq. (1)] | Appendix C.3 (Table 10), C.4 | 查 XAUTO-07 算分推导、示例公式与 30 例盲评协议 |
| [pdf:p17 Table 11] | Appendix C.4, D.1–D.2 (Table 12) | 查 Spearman $\rho$ 详表、推理/上下文配置与隔离审计 |
| [pdf:p18 Table 13] | Appendix D.2 (Table 14–16) | 查单跑分/CI、Wilcoxon $p$ 值、聚合敏感性与消融检验 |
| [pdf:p19 Table 17] | Appendix D.3 | 查 6 系统在 10 领域的端到端与过 G 分域详表 |
| [pdf:p20 Table 18] | Appendix D.3, Fig. 5 | 查 Opus 4.8 跨领域瓶颈表与实验总览四联图 |
| [pdf:p21 Table 19] | Appendix E.1–E.2 (Table 20) | 查 4 例代表模型六维分与 RA/PS/SD 判定准则 |
| [pdf:p22 Table 21] | Appendix E.2, F.1–F.2 | 查结构多样性/欺骗性相似详表与布局三指标定义 |
| [pdf:p23 Table 22] | Appendix F.2–F.3 (Fig. 6) | 查 8 例布局优化量化表与 QPSK 链路对比图 |
| [pdf:p24 Fig. 7] | Appendix F.3 (Fig. 7–9) | 查波浪能、CPU 散热、双患者呼吸机布局对比图 |
| [pdf:p25 Fig. 10] | Appendix F.3 (Fig. 10–12) | 查两电平逆变器、混动车、NPC 逆变器布局对比图 |
| [pdf:p26 Table 23] | Appendix G.1–G.2 (Table 24) | 查工具消融定义、10 题逐题得分与六维消融表 |
