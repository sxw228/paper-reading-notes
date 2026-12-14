# Physics-Informed Autonomous LLM Agents for Explainable Power Electronics Modulation Design

**作者**：Junhua Liu, Fanfan Lin, Xinze Li, Shuai Zhao, Kwan Hui Lim
**出处**：Proceedings of the AAAI Conference on Artificial Intelligence (AAAI 2026; arXiv:2411.14214v2)
**年份**：2026
**DOI**：10.1609/aaai.v40i47.41441
**Zotero key**：H6CGSD35

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：新能源直流微网中双有源桥（DAB）等电力电子变换器的移相调制设计维度高、目标冲突（效率、电流应力、软开关等）；现有 AI 调制方法（XGBoost+DE、离线 Q-learning、纯上下文学习）存在数据依赖重、训练算力高、黑盒不可解释、局限于单一调制策略且人工介入多等问题 [pdf:p1–p2 Introduction]。
- **系统架构（PHIA）**：前端由对话界面与 GPT-4 推理规划器组成，经多轮交互采集并校验三类规格——工况条件（$P_r, P_a, V_{1r}, V_{2r}, V_{2a}$）、调制策略 $S$（SPS/DPS/EPS1/EPS2/TPS/Hybrid，1–3 个自由度）与优先目标 $O$ 及优化器（PSO/DE/GA）[pdf:p2–p4 Problem Statements & Methodology] [pdf:p3 Fig. 2] [pdf:p3 Table 1] [pdf:p11 Table 5]。后端由分层物理信息代理模型（ModNet + CirNet）、优化器与可视化器组成，闭环迭代寻优并输出参数与性能曲线 [pdf:p3 Fig. 2] [pdf:p4 Methodology] [pdf:p6 Sec. Circuit Performance Evaluation]。
- **分层代理机理**：两级网络均采用带层归一化的门控循环单元（LN-GRU）[pdf:p4 Fig. 3] [pdf:p5 Methodology]。开关级 **ModNet** 自回归预测原/副边交流端电压 $\hat{v}_p(t_k), \hat{v}_s(t_k)$，以物理同步损失与示波器实测损失联合训练，捕捉寄生振荡与过冲 [pdf:p5 Eq. (2)]；系统级 **CirNet** 接收 ModNet 输出与上一时刻状态，迭代预测电感电流 $\hat{i}_L$ 及电容电压，训练损失融合实测数据误差 $l_d$ 与电路微分方程残差 $l_p$ [pdf:p5 Eqs. (3)–(7)]。基于 $\hat{i}_L(t)$ 可直接计算峰峰值电流应力、导通损耗积分 $\frac{1}{T_s}\int [s_1(t)i_L(t)]^2\mathrm{d}t$ 与换流时刻软开关约束 [pdf:p4 Fig. 3] [pdf:p6 Sec. Circuit Performance Evaluation]。
- **实验与用户研究边界**：定量建模仅在 DAB 三重移相（TPS）电感电流 $i_L(t)$ 的 200 条硬件原型实测波形序列上验证（原型与采数细节引用 Lin et al. 2023b）[pdf:p6 Experiments Setup]；低数据（5%/10%/85%，仅 10 条训练）与高数据（50%/10%/40%，100 条训练）划分下均显著优于 12 个基线及单级 CirNet Only [pdf:p7–p8 Tables 3–4]。用户研究含 20 名无 AI 辅助经验的工程师（10 名初级 $<3$ 年、10 名资深 $>5$ 年），每人完成两版 DAB TPS 设计（先 PHIA 后传统解析/手工法，以 30 分钟时间块计）[pdf:p8 User Study]。
- **未报告项**：未报告硬件原型额定参数与开关频率（仅引外部文献，图 5 波形横轴为 $10\,\mu\mathrm{s}/\text{div}$）[pdf:p6 Experiments Setup] [pdf:p7 Fig. 5]；未报告损失权重 $\lambda_d, \lambda_p$ 取值、ModNet 具体物理损失表达式、$v_{C1}/v_{C2}$ 预测精度、优化器（PSO/DE/GA）寻优收敛耗时与最终设计实测效率对比，亦未对用户研究顺序效应（先 PHIA 后手工）做交叉平衡 [pdf:p5 Methodology] [pdf:p8 User Study]。

## 2. 关键公式、实验配置与核心量化表

- **状态空间与 DAB 电路动力学** [pdf:p5 Eqs. (1)–(5)]：
  $$\frac{\partial u(t)}{\partial t}=g(x(t);\theta)u(t)+h(x(t);\theta), \qquad L\frac{\partial i_L(t)}{\partial t}=-R_L i_L(t)+v_p(t)-nv_s(t)$$
  输入/输出电容二阶方程（$s_{\mathrm{pri}}, s_{\mathrm{sec}}$ 为开关函数，$C_1, C_2$ 为输入/输出电容，$n$ 为变比） [pdf:p5 Eqs. (4)–(5)]：
  $$C_1\frac{\partial^2 v_{C1}(t)}{\partial t^2}=-\left(\frac{\partial s_{\mathrm{pri}}}{\partial t}-\frac{s_{\mathrm{pri}}R_L}{L}\right)i_L(t)+\frac{\partial i_1}{\partial t}-\frac{s_{\mathrm{pri}}}{L}(v_p-nv_s)$$
  $$C_2\frac{\partial^2 v_{C2}(t)}{\partial t^2}=n\left(\frac{\partial s_{\mathrm{sec}}}{\partial t}-\frac{s_{\mathrm{sec}}R_L}{L}\right)i_L(t)-\frac{\partial i_2}{\partial t}+\frac{ns_{\mathrm{sec}}}{L}(v_p-nv_s)$$
- **分层推理与 CirNet 物理损失**（$N$ 条序列、$T$ 个时间步，$i_{L,j}^*$ 为实测真值）[pdf:p5 Eqs. (2), (6), (7)]：
  $$(\hat{v}_p(t_k),\hat{v}_s(t_k))=\mathrm{ModNet}(\hat{v}_p(t_{k-1}),\hat{v}_s(t_{k-1});\theta_{\mathrm{mod}}), \qquad \hat{i}_L(t_{k+1})=\mathrm{CirNet}(\hat{i}_L(t_k),\mathrm{ModNet}(\hat{v}_p(t_k),\hat{v}_s(t_k);\theta_{\mathrm{mod}});\theta_{\mathrm{cir}})$$
  $$l_{\mathrm{Cir}}=\frac{\lambda_d}{NT}\sum_{j,k}\left[\hat{i}_{L,j}(t_{k+1})-i_{L,j}^*(t_{k+1})\right]^2+\frac{\lambda_p}{NT}\sum_{j,k}\left[L(\hat{i}_{L,j}(t_{k+1})-i_{L,j}^*(t_k))-(\hat{v}_{p,j}(t_{k+1})-n\hat{v}_{s,j}(t_{k+1})-R_L i_{L,j}^*(t_k))\Delta t_k\right]^2$$
- **超参配置**：验证集网格搜索后，PHIA 选 2 层 32 隐单元（总参数 19,857，CirNet 单体 9,930），每模型最优超参独立重复跑 10 次取平均 MAE，并与 PHIA 做 $t$ 检验（文称显著性水平 0.02）[pdf:p6 Fig. 4] [pdf:p6 Table 2] [pdf:p7 Experimental Results]。

| 模型（精选对比） | 参数量 | 低数据测试 MAE (5% 训练 / 10 样本) | 低数据 $p$ 值 | 高数据测试 MAE (50% 训练 / 100 样本) | 高数据 $p$ 值 |
| --- | --- | --- | --- | --- | --- |
| XGBoost | — | $2.792 \pm 0.0$ | $3.83\times 10^{-11}$ | $1.986 \pm 0.0$ | $1.27\times 10^{-13}$ |
| LSTM | 21,671 | $1.560 \pm 0.095$ | $7.23\times 10^{-8}$ | $1.193 \pm 0.098$ | $1.89\times 10^{-6}$ |
| LN-GRU | 13,319 | $1.257 \pm 0.117$ | $1.71\times 10^{-6}$ | $0.527 \pm 0.086$ | $2.33\times 10^{-4}$ |
| MiniRocket | — | $0.763 \pm 0.338$ | $0.0131$ | $0.646 \pm 0.343$ | $0.0246$ |
| TST（次优基线） | 6,913 | $0.666 \pm 0.063$ | $1.47\times 10^{-6}$ | $0.264 \pm 0.031$ | $3.93\times 10^{-3}$ |
| CirNet Only | 9,930 | $0.310 \pm 0.013$ | $1.442\times 10^{-3}$ | $0.234 \pm 0.007$ | $3.98\times 10^{-3}$ |
| **PHIA (ModNet+CirNet)** | **19,857** | **$0.245 \pm 0.029$**（降 63.2%） | N/A | **$0.201 \pm 0.006$**（降 23.7%） | N/A |

来源：[pdf:p6 Table 2]、[pdf:p7 Table 3]、[pdf:p8 Table 4]。

- **用户研究结果**（20 人全部完成两项任务，每块 30 分钟）：初级工程师 PHIA 均值 1.2 块 vs 解析法 115.5 块（提速 96.3 倍）；资深工程师 PHIA 均值 0.9 块 vs 解析法 30.5 块（提速 33.9 倍）[pdf:p8 User Study]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 原文定位 | 核心内容与回查时机 |
| --- | --- | --- |
| [pdf:p1 Abstract] | 首页, Abstract, Introduction | 核对 5 位作者、单位、AAAI 2026 版权与 arXiv:2411.14214v2 印记及问题动机 |
| [pdf:p2 Fig. 1] | Introduction 续, Problem Statements | 查 DAB 直流变压器拓扑与微网接口图、三项核心贡献及规格定义要素 |
| [pdf:p3 Fig. 2] | Table 1, Problem Statements, Related Work | 查 PHIA 对话-规划-工具集架构图、6 种移相策略 DoF 表与 LLM 智能体综述 |
| [pdf:p4 Fig. 3] | Related Work, Methodology | 查 ModNet/CirNet/性能评估三级结构图与 LN-GRU 单元细节、GPT-4 规划流程 |
| [pdf:p5 Eq. (1)] | Methodology (Eqs. 1–7) | 核对 DAB 电感/电容微分方程、ModNet/CirNet 递推式与物理+数据联合损失函数 |
| [pdf:p6 Fig. 4] | Table 2, Experiments Setup | 查 CirNet 层数/隐单元超参敏感性图、10 模型参数量表及 200 样本划分与 12 基线 |
| [pdf:p7 Table 3] | Fig. 5, Experimental Results, Interpretation | 查 $i_L(t)$ 实测对比波形图（10 $\mu$s/div）与低数据（5% 训练）14 模型 MAE 详表 |
| [pdf:p8 Table 4] | User Study, Conclusion, Acknowledgement | 查高数据（50% 训练）MAE 详表与 20 名工程师时间块提速实验细节 |
| [pdf:p9 References] | References | 核对 DAB 调制、PE-GPT（ECCE'24）及 PINN/LLM 基线文献 |
| [pdf:p10 References] | References 续 | 核对时序基线（TST/MiniRocket/tsai）与电力电子 PINN 文献 |
| [pdf:p11 Table 5] | Appendix A | 查 5 轮多轮对话采集 DAB 规格（1000 W/200 V/600 W/160 V/PSO）与三联结果图示例 |
