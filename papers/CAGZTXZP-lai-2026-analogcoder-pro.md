# AnalogCoder-Pro: Unifying Analog Circuit Generation and Optimization via Multi-modal LLMs

**作者**：Yao Lai, Souradip Poddar, Sungyoung Lee, Guojin Chen, Mengkang Hu, Bei Yu, Ping Luo, David Z. Pan
**出处**：arXiv:2508.02518v2 [cs.LG]（2025-08-31 预印本；对应 IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems 2026 DOI）
**年份**：2025
**DOI**：10.1109/TCAD.2026.3673493
**Zotero key**：CAGZTXZP

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：将大语言模型（LLM）用于模拟前端电路自动化设计面临五大障碍：器件行为与多维折衷复杂、缺乏类似 Verilog 的高层次抽象（需器件级互联）、公开 SPICE 网表数据稀缺（GitHub 中 Verilog 占比尚不足 0.1%，SPICE 更少）、波形/频响等非文本多模态仿真信息未充分利用，以及拓扑生成与器件尺寸优化彼此割裂 [pdf:p1 Sec. I]。
- **AnalogCoder-Pro 免训练端到端多模态框架**：以 Python `PySpice` 代码（对接 Ngspice）统一表示模拟电路，分为“拓扑生成”与“器件尺寸优化”两阶段 [pdf:p2 Fig. 1]；[pdf:p3 Sec. II-A]；[pdf:p4 Fig. 3]：
  1. **提示词设计（Sec. III-B）**：采用 `PySpice` Python 生成替代原始 SPICE 网表，结合单样本上下文学习（一个两级放大器示例）与思维链（CoT，先出设计规划再写代码） [pdf:p3 Sec. III-B]。
  2. **五阶段多模态反馈诊断修复流（Sec. III-C）**：按序执行（1）需求检查（端口与必需器件存在性）、（2）仿真与工作点检查（浮空节点与 MOSFET $V_{gs}>V_{th}$、$V_{ds}>V_{gs}-V_{th}$）、（3）DC 扫描检查（验证输入输出通路与偏置点）、（4）功能检查（增益、周期性等数值指标）、（5）波形检查（用 Matplotlib 绘制瞬态/AC/FFT/DC 扫描/DC 传输图，交由多模态 LLM 视觉诊断异常波形），通过预定义模板反馈错误信息，最多允许 3 次尝试（初版 + 2 次修订） [pdf:p3–p4 Sec. III-C]；[pdf:p4 Table II]；[pdf:p5 Fig. 4]。
  3. **可复用电路工具库（Sec. III-D）**：将验证通过的基础电路按“描述+指标（Key）—调用代码（Value）”归档（同任务保留指标更优者）；设计复合电路（如任务 9 与 22–28）时按任务描述检索相关子电路（如运放）并注入提示词实现模块化复用 [pdf:p4 Sec. III-D]；[pdf:p6 Fig. 5]；[pdf:p8 Sec. IV-A]。
  4. **LLM 辅助器件尺寸优化与多分辨率偏置搜索（Sec. III-F）**：由 LLM 解析功能正确网表、提取可调参数及合理搜索范围（如 $W \in [1, 500]L$）并改写为参数化函数模板，随后接入 Optuna 贝叶斯优化（TPE 采样器） [pdf:p8 Sec. III-F]；[pdf:p9 Sec. IV-A]。为避免输入偏置 $V_{\text{in}}$ 高度敏感拖慢优化，将 $V_{\text{in}}$ 从优化变量解耦，每次评估前以粗—中—细三级多分辨率 DC 扫描（20 / 200 / 2000 步，限幅 $0.25V_{dd}$–$0.75V_{dd}$）自动定位使单端单电源输出最接近 $V_{DD}/2$ 的偏置点 [pdf:p8 Fig. 7]；[pdf:p9 Sec. IV-C]。
- **已验证边界与局限**：全部实验基于 `BPTM 45nm PDK` 与 `PySpice`/Ngspice 仿真；拓扑生成评测覆盖 13 类模拟电路共 28 项任务（简单 1–13、中等 14–19、困难 20–28），统一生成优化评测覆盖 4 类放大器/运放架构 × 3 项指标（Gain、GBW、FoM）共 12 条指令 [pdf:p8–p9 Sec. IV-A]；[pdf:p10 Table III]。文中正本与图表存在两处轻微数据不一致：正文称排行榜从 GPT-3.5 的 14 个翻倍至 GPT-5 的 28 个，而 Fig. 9 柱顶标注 GPT-3.5 为 15（且 DeepSeek-V3 在 Fig. 9 标为 27，在 Table IV 为 28） [pdf:p9 Sec. IV-B]；[pdf:p9 Fig. 9]；[pdf:p10 Table IV]。
- **未报告项**：未涉及后端版图（layout）、工艺角/蒙特卡洛 PVT 鲁棒性验证及流片实测；未报告端到端单任务运行耗时、仿真总时长及多模态 API 令牌成本；未测试电力电子功率变换器或电磁暂态电路 [pdf:p2 Sec. II-A]；[pdf:p9 Sec. IV-A]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - 多模态 LLM 编码与生成 [pdf:p3 Sec. II-B]：$z_{\text{vision}} = E_{\text{vision}}(I)$，$z_{\text{text}} = E_{\text{text}}(T)$，$y = \text{LM}([z_{\text{vision}}, z_{\text{text}}])$。
  - 拓扑生成通过率 [pdf:p8 Sec. IV-A]：$\text{Pass@}k = 1 - C_{n-c}^{k} / C_{n}^{k}$（实验设采样总数 $n = 30$，$c$ 为通过次数）。
  - 器件优化指标 [pdf:p9 Sec. IV-A]；[pdf:p11 Table VII]：
    $$\text{Gain (dB)} = 20\log_{10}(V_{\text{out}}/V_{\text{in}}), \quad \text{GBW (MHz)} = \text{Gain}_{\text{linear}} \times \text{BW}, \quad \text{FoM} = \frac{\text{GBW} \times C_L}{\text{Power}}\;(\text{MHz}\cdot\text{pF}/\mu\text{W},\; C_L = 100\text{ pF})$$
- **实验超参数** [pdf:p9 Sec. IV-A]：拓扑生成 temperature `0.5`、`top_p` `1.0`；参数提取 temperature `0.0`；反馈上限 3 次尝试；Optuna TPE 采样 1000 次试验（含 25% 即 250 次随机初始化与多变量采样），统一生成优化每指令重复 30 轮取最优；无原生视觉能力的模型分别搭配辅助多模态模型（DeepSeek-V3 配 GPT-4o，Qwen-Coder 配 Qwen-VL） [pdf:p9 Sec. IV-A]。
- **核心量化结果汇总**：

| 评测维度 | 模型 / 方案配置 | 关键指标结果 | 来源定位 |
| :--- | :--- | :--- | :--- |
| 28 项拓扑生成主表（Pass@1 / Pass@5 / 解决数） | GPT-5 / Claude-3.7-Sonnet / GPT-4.1 | 91.1% / 98.6% / 28；91.9% / 97.5% / 28；81.4% / 98.5% / 28 | [pdf:p10 Table IV] |
| 28 项拓扑生成主表（Pass@1 / Pass@5 / 解决数） | DeepSeek-V3 / Gemini-2.5-Flash / GPT-4.1-nano / Qwen-2.5-Coder-32B | 82.0% / 94.5% / 28；83.1% / 92.9% / 28；39.3% / 69.5% / 25；35.5% / 62.1% / 21 | [pdf:p10 Table IV] |
| 组件消融（GPT-4.1-nano：Pass@1 / Pass@5 / 解决数） | Full vs SPICE / w/o ICL / w/o CoT / w/o Feedback / w/o Lib | Full 39.3/69.5/25；SPICE 14.4/33.2/20；w/o ICL 25.8/47.3/22；w/o CoT 25.0/50.8/22；w/o FB 18.8/45.0/19；w/o Lib 24.0/45.1/20 | [pdf:p10 Table V] |
| 组件消融（DeepSeek-V3：Pass@1 / Pass@5 / 解决数） | Full vs SPICE / w/o ICL / w/o CoT / w/o Feedback / w/o Lib | Full 82.0/94.5/28；SPICE 77.6/89.8/27；w/o ICL 64.2/83.0/27；w/o CoT 75.2/89.4/26；w/o FB 69.8/80.3/27；w/o Lib 75.0/84.8/24 | [pdf:p10 Table V] |
| 多模态波形反馈消融（7 类电路平均 Pass@1） | Qwen2.5-32B / GPT-4.1 / DeepSeek-V3 / Claude-3.7（无 $\rightarrow$ 有 MLLM） | 17.4% $\rightarrow$ 24.6%；68.8% $\rightarrow$ 73.7%；70.8% $\rightarrow$ 72.0%；84.1% $\rightarrow$ 90.2% | [pdf:p10 Table VI] |
| 多级运放 FoM 统一生成优化（1k 仿真） | CktGNN / AnalogGenie(>1k) / AnalogCoder-Pro（GPT-4o / DeepSeek-V3 / Claude-3.7 目标引导） | 10.9 / 36.5 / 37.4 / 36.2 / **73.9**（Claude-3.7 最佳网表 Gain 49.3 dB、BW 0.34 MHz、Power 0.13 mW；平均排名 DeepSeek-V3 2.5、Claude-3.7 2.6） | [pdf:p11 Table VII]；[pdf:p11 Fig. 10] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心元素定位 | 内容要点与回查触发场景 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Table I, Sec. I | 原题、8 位作者与单位、arXiv 印记、五大挑战与 17 项 LLM 模拟电路方法能力对比表（Table I）；核对定位与相关工作时回查。 |
| [pdf:p2] | Fig. 1, Sec. I, Sec. II-A | 五项贡献、电路图/SPICE/PySpice 等价表示（Fig. 1）及拓扑-尺寸耦合综述；引用表示方式时回查。 |
| [pdf:p3] | Fig. 2, Sec. II-B, Sec. III-A–C | MLLM 编码公式、噪声三角波文本误判 vs 视觉识别示例（Fig. 2）及 Prompt/五阶段反馈概述；核对多模态动机时回查。 |
| [pdf:p4] | Fig. 3, Table II, Sec. III-C–E | 两阶段总框图（Fig. 3）、7 类电路对应波形类型表（Table II）、工具库机制及 RC 相移振荡器第 1 轮提示词；核对总架构时回查。 |
| [pdf:p5] | Fig. 4, Sec. III-E | 五阶段多模态反馈诊断修复详细流程图（含各阶段错误模板与施密特触发器异常波形示例）；复现检查流水线时回查。 |
| [pdf:p6] | Fig. 5, Sec. III-E | 电路工具库键值存储与复合检索框图（Fig. 5）及 RC 振荡器第 1 轮 LLM 响应与初始 PySpice 代码；核对工具库结构时回查。 |
| [pdf:p7] | Fig. 6, Sec. III-E–F | RC 振荡器衰减波形 MLLM 诊断、第 2 轮加增益/起振电容修复对话及修复后稳态振荡波形（Fig. 6）；查阅完整多模态纠错实例时回查。 |
| [pdf:p8] | Fig. 7, Sec. III-F, Sec. IV-A | 参数化模板提取对话示例、粗-细多分辨率输入偏置搜索曲线（Fig. 7）、28 项任务划分及 Pass@k 定义；核对优化前置机制时回查。 |
| [pdf:p9] | Fig. 8, Fig. 9, Sec. IV-A–D | 12 条统一生成优化提示模板（Fig. 8）、超参设定、LLM 排行榜（Fig. 9）及统一优化与偏置搜索实验说明；核对实验配置时回查。 |
| [pdf:p10] | Table III, Table IV, Table V, Table VI | 28 项基准电路难度表、7 模型主表（Table IV）、两骨干 5 项消融表（Table V）及多模态波形反馈消融表（Table VI）；引用主定量表时回查。 |
| [pdf:p11] | Table VII, Fig. 10, Sec. V, References | 统一生成与优化 12 指标总对比表（Table VII）、生成的最高 FoM 运放与放大器电路拓扑（Fig. 10）与结论；核对 FoM 对比与拓扑图时回查。 |
| [pdf:p12] | Fig. 11, References | 4 种输入偏置选择策略在 Gain/GBW/FoM 下的 5 种子收敛曲线对比（Fig. 11）及参考文献 [12]–[41]；核对偏置搜索消融时回查。 |
| [pdf:p13] | References | 参考文献 [42]–[82]（含模拟自动化、版图、LLM 基准与 Optuna）；核对引文出处时回查。 |
