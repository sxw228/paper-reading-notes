# Your Simulation Runs but Solves the Wrong Physics: PDE-Grounded Intent Verification for LLM-Generated Multiphysics Simulation Code

**作者**：Zhenghan Song*, Yulong Liu*†, Cheng Wan, Chenjun Li, Lingfu Liu, Yunyi Li, Congcong Yuan
**出处**：arXiv Preprint (arXiv:2605.09360v1 [cs.LG])
**年份**：2026
**DOI**：10.48550/arXiv.2605.09360
**Zotero key**：FAATZDWW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：33 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：LLM 生成多物理场有限元代码（主实例化于 MOOSE）存在理解–生成鸿沟：仅以可运行并收敛作代理会漏检静默物理错误（错 BC、漏源项、非均质系数常数化、瞬态误作稳态、错 IC）[pdf:p1–p2 Fig. 1] [pdf:p12 App. A] [pdf:p23 App. J]。
- **语义契约与映射**：利用 MOOSE Kernel/BC 与弱形式残差的组合对应，确定性重建契约 $P=(T,B,I,C,S,\Omega)$（控制项、BC、IC、系数/材料、时间方案、域）[pdf:p3 Eq. (1)] [pdf:p4 Fig. 2, Eq. (3)]。映射表 $M$ 以归一化算子类型 $o\in O_{\rm PDE}$ 为匹配键，以描述符 $(\tau,\phi,\gamma)$（基数 8/4/3）作审计见证；覆盖 762/766 个 MooseBench 内核实例（99.48%），未覆盖核记入 $U$ 并排除在 IFS 外 [pdf:p4 Sec. 3.1] [pdf:p13 Alg. 1] [pdf:p15–p17 Table 6] [pdf:p19 Def. G.4]。
- **闭环修正与审计**：PDE-Refine 解耦为 $d\to P_{\rm llm}\to c\to P_{\rm code}$：提取 JSON 契约 $P_{\rm llm}$；作检查表合成代码（SpecGen）；AST 重建 $P_{\rm code}$；按算子签名 $\sigma(v)$（辅以 BC/系数消歧）对齐变量名并算 IFS；若 IFS$<\tau_{\rm IFS}$ 则反馈确定性违例报告作局部修订，配回归守卫（仅 IFS 提升接受），至多 $N_{\max}$ 轮；$P_{\rm gt}$ 仅离线评测 [pdf:p5 Fig. 3] [pdf:p13 Alg. 1] [pdf:p20 App. G]。部署审计冻结对象实现注册表（补全参数/材料/默认块，不改 IFS/MCS），对比日志修复（Exec-Repair+Reg）与 PDE 反馈（PDE-Reg）；通用自调试常删报错核致方程退化（如 `mechanics_004` IFS 0.61→0.00）[pdf:p6 Sec. 6.1] [pdf:p13–p14 App. C] [pdf:p21 App. H.1] [pdf:p25 App. M]。
- **边界与未报告项**：IFS 在已覆盖片段具表示相对可靠性与完备性（Thm. G.1–G.3）[pdf:p20–p21 App. G]，仅检结构对应，不验网格、收敛、离散误差、实验吻合度或复杂材料链系数幅值 [pdf:p5 Sec. 4.3] [pdf:p9–p10 Sec. 7.3]。系数盲区由条件诊断 MCS 补充（仅可比事实时定义）[pdf:p17–p19 App. F]。UFL/FreeFEM/FiPy/Devito 为静态符号验证，无运行时求解 [pdf:p8 Sec. 6.4] [pdf:p28 Table 19]。API 耗时、Token 成本与容器哈希正文未报告 [pdf:p21–p22 Table 11]。
- **源 PDF 微差**：(1) [pdf:p5 Fig. 3] 标 STAGE 3/4 为 PDE Reconstruction / IFS Verification，[pdf:p13 App. C] 则标 Stage 3/4 为 Reconstruction and Verification / Error-Guided Refinement；(2) [pdf:p28 Fig. 7] 图内标 DeepSeek GT IFS 0.705→0.766→0.771（Internal 0.666→0.766→0.786），图注写 GT IFS 0.715→0.782→0.786；(3) [pdf:p19 Def. G.4] 称 BC 映射 16 条，[pdf:p18 Table 7] 列 18 行代表性 BC；(4) [pdf:p9 Fig. 5a] 盲区界 IFS=0.9/$E_{L^2}=0.5$，图注称 BC 值误差落盲区外，图内阴影区 IFS≈0.95、$E_{L^2}\approx 0.9\text{--}1.0$ 处可见两点黄色 BC value 散点。

## 2. 关键公式、实验配置与核心量化表

- **公式与权重**：Darcy 弱形式 $(\nabla\psi,\frac{K}{\mu}\nabla p)-\langle\psi,\frac{K}{\mu}\nabla p\cdot\hat{n}\rangle=0$ [pdf:p3 Eq. (1)]；系数匹配 $|\alpha_{\rm ref}-\alpha_{\rm cand}|/\max(|\alpha_{\rm ref}|,\epsilon_0)\le\delta_{\rm coef}$ [pdf:p20 Eq. (14)]；$\Delta_{\rm phys}=\sum w_j\mathbf{1}[{\rm fail}_j]/\sum w_j$，IFS$=1-\Delta_{\rm phys}$ [pdf:p4–p5 Eq. (2),(4),(5)]；六级权重 $w_j$=4.0/3.0/2.0/1.0/0.7/0.5（时间惯性/主算子/耦合及BC,IC/数值/源项/元数据）[pdf:p20 Table 10]；MCS 为可比材料/系数匹配率，$E_{L^2}=\|u_{\rm pert}-u_{\rm gt}\|_2/\max(\|u_{\rm gt}\|_2,10^{-15})$ [pdf:p17 Eq. (7)]。
- **配置**：MooseBench 220 洁净例（总 260 排 40，零 MOOSE 词泄漏），7 家族（瞬态热 66/稳态热 36/TH 30/弹性 28/THM 20/塑性 20/相场 20）与 3 层级（≤4/5–8/≥9 检查点）[pdf:p5–p6 Sec. 5] [pdf:p26 Table 17]。设 temp=0、$N_{\max}=2$、$\tau_{\rm IFS}=0.85$、$\delta_{\rm coef}=0.1$，解析失败 IFS=0；本地 `combined-opt` (`541a9f6f`)；`InitExec2`（退出 0、错前起算或 2 s 无错）；GoodExec（Exec 且 IFS≥0.85）与 FalseExec（Exec 且 IFS<0.85）分母均为 220 [pdf:p6–p7 Sec. 6.1–6.2] [pdf:p22 Table 11]。

|主模型(220例)|Direct|SpecGen|PDE-Refine|难集Δ(n)|Exec-Repair+Reg(IFS/Exec/Good/False)|PDE-Reg(IFS/Exec/Good/False)|
|:---|:---|:---|:---|:---|:---|:---|
|Sonnet 4.6|0.744±.032|0.800±.023|**0.816±.021**|+0.273(84)|0.753/83.2%/43.2%/40.0%|**0.854**/**91.4%**/**60.0%**/31.4%|
|GPT-5.4|0.756±.033|0.769±.028|**0.802±.025**|+0.219(67)|0.757/82.3%/42.3%/40.0%|**0.839**/**86.8%**/**56.8%**/30.0%|
|DeepSeek V4F|0.599±.048|0.668±.045|**0.782±.031**|+0.414(108)|0.626/74.1%/35.0%/39.1%|**0.824**/**87.7%**/**60.0%**/27.7%|

注：主表 [pdf:p7 Table 1–2]，难集（IFS<0.7）与 Wilcoxon（主扫 $p\le 0.003$，注册表 $p\le 1.6\times 10^{-7}$）[pdf:p22 Table 12–13]，无权重消融增量全正（+0.058/+0.021/+0.107）[pdf:p27 Table 18]。附录弱模型（Exec-Repair+Reg→PDE-Reg）：GPT-4.1-mini IFS 0.346→**0.703**（Exec 25.5%→63.2%/Good 3.6%→43.6%/False 21.8%→19.5%，难集 197 例 Δ+0.406）；Haiku 4.5 0.735→**0.811**（74.1%→80.0%/39.1%→48.2%/35.0%→31.8%）；Gemini 3.1 FL 0.671→**0.828**（51.8%→85.0%/23.6%→55.9%/28.2%→29.1%）[pdf:p29 Table 22]。

- **其余对照**：(1) **RAG 对照**（DeepSeek, 220 例, top-8/6000 字）：DocsDirect 0.672/Exec 41.8%/False 16.4%；Docs+ExecRepair 0.660/74.1%/Good 35.9%/False 38.2%；Docs+PDE-Reg **0.816**/**87.3%**/Good **58.6%**/False 28.6% [pdf:p7 Table 3] [pdf:p14 App. D]。(2) **误差与 MCS**：766 不完美 Direct 中 87.5% 含结构误差，12.5% 仅系数/材料（均 IFS 0.94）[pdf:p8 Table 4]；GPT-5.4→DeepSeek 176 可比例中 32 例高 IFS/低 MCS，22 例修复使均 MCS 0.316→0.985（21/22 达 1.0）、IFS 0.959→0.987 [pdf:p9 Fig. 5b] [pdf:p18–p19 Table 8]。(3) **跨 DSL（DeepSeek）**：UFL 五家族(25) 0.779→Deploy 0.851、压测(30) 0.580→0.749(Deploy 0.791, $\Delta_{\rm hard}$+0.486)、文档(12) 0.857→0.984；FreeFEM(11) 0.862→0.926、FiPy(7) 0.769→0.943、Devito(9) 0.793→0.831；后三合并(27) 0.815→0.899(Deploy 0.893, $\Delta_{\rm hard}$+0.262, $n_{\rm hard}$=8)[pdf:p8 Table 5]。(4) **跨模型**：GPT-5.4→DeepSeek 0.772(0 错) 介于 DeepSeek 0.765(12 错) 与 GPT-5.4 0.792 间；Gemini 3.1 FL→DeepSeek 0.784(1 错) 介于 0.765 与 Gemini 0.796 间 [pdf:p9 Sec. 7.2] [pdf:p29 Table 23]。

## 3. 视觉与证据地图（逐页回查索引）

|PDF 物理页|核心对象|回查内容|
|:---|:---|:---|
|[pdf:p1–p3 Sec. 1–3.1]|首页, Fig. 1, Eq. (1)|元数据、5 类空腔静默故障图、相关工作与 Darcy 弱形式|
|[pdf:p4–p5 Sec. 4–5]|Fig. 2–3, Eq. (2)–(5)|1:1 映射图、契约元组、PDE-Refine 架构图与 IFS 公式|
|[pdf:p6–p8 Sec. 5.1–7.1]|Table 1–5|超参、InitExec2 与主结果/部署/RAG/误差/跨 DSL 五表|
|[pdf:p9–p11 Sec. 7–8]|Fig. 4–5, Code, Refs|提取/增益散点、30 对扰动 $E_{L^2}$、MCS 盲区与 28 文献|
|[pdf:p12–p17 App. A–F]|Eq. (6)–(7), Alg. 1, Table 6|空腔方程、重建算法、RAG 防泄漏、762/766 内核映射全表与 MCS|
|[pdf:p18–p21 App. F–I]|Table 7–10, Fig. 6, Thm. G.1–G.3|18 行 BC、MCS 修复图/表、六级权重、变量对齐、证明与注册表|
|[pdf:p22–p25 App. I–N]|Table 11–15|复现清单、Wilcoxon/阈值表、4 例故障、提示词、`mechanics_004` 等|
|[pdf:p26–p29 App. N–P]|Table 16–23, Fig. 7–8|`coupled_012`、7 家族分布、收敛（微差页）、四象限与弱/跨模型表|
|[pdf:p30–p33 App. P]|Table 24–26, Fig. 9–12|7 家族与五维子指标表、热图/三维柱图、雷达与三阶段残差拆解|
