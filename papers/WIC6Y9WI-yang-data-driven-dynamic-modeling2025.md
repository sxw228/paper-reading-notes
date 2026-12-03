# Data-driven dynamic modeling for inverter-based resources using neural networks

**作者**：Ke Yang, Xin Wang, Xunjun Chen, Renshun Wang, Guangchao Geng & Quanyuan Jiang
**出处**：Nature Communications, 16:11696
**年份**：2025
**DOI**：10.1038/s41467-025-66604-z
**Zotero key**：WIC6Y9WI

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：大规模电网相量域/机电暂态（RMS、正序）时域仿真中，WECC/IEC 第二代通用物理模型受限于厂商控制算法保密、跟网型（GFL）与构网型（GFM）控制多样、以及毫秒级仿真与微秒级逆变器内部过程的时间尺度失配 [pdf:p1–p2]。纯神经网络缺乏物理约束易产生不合理输出；PINN 依赖显式简化控制方程且基于 MLP，不适合时序回归 [pdf:p2]。

**方法机制（LSTMCI）**：由 LSTM、Cross 层、全连接层（FC）与嵌入式物理逆变器模型（WECC `REGC_A`，作者声称可替换其他模型）串联而成 [pdf:p2–p3 Fig. 1]、[pdf:p10]。
- **输入与隐状态**：输入 $x_{(t)}$ 含电压幅值 $V$、相角 $\theta$ 及外部量 $\Phi$（风速、光照或调度指令）；相量域中频率隐含于 $\Delta f=\frac{1}{2\pi}\frac{d\theta}{dt}$，故省略频率输入 [pdf:p3 Fig. 1]、[pdf:p10]。LSTM 由 $(h_{(t-1)},c_{(t-1)},x_{(t)})$ 输出 $h'_{(t)},c_{(t)}$ [pdf:p10]。
- **Cross 层与物理约束**：Cross 层对隐状态、$x_{(t)}$ 与 $y_{(t-1)}$ 构造双线性二次交互以表达功率乘积与 $d/q$ 变换非线性，输出 $h_{(t)}$；FC 将其映射为电流指令 $I_{pcmd},I_{qcmd}$ 送入 `REGC_A`，输出并网电流 $y_{(t)}=[I_p,I_q]$（$I_p=P/V, I_q=Q/V$）[pdf:p3 Fig. 1]、[pdf:p10 Eqs. (3)–(4)]、[pdf:p11 Fig. 8a]。
- **控制兼容与仿真耦合**：GFL 与 GFM 统一采用仿真器“电压输入—电流注入输出”接口，不设模式开关，分别用对应数据训练独立实例；通过交替迭代法接入自研时域仿真器，收敛后传递 $(c_{(t)},h_{(t)},y_{(t)})$ 至下一时步 [pdf:p11 Fig. 8b]。

**验证边界与未报告项**：
- **正文已验证**：中国东南实际 59 节点电网（70 线路、6 同步机 G1/G2/G6–G9、3 座 IBR：G5 400 MW PMSG 风电、G4 500 MW 光伏、G3 规划中 100 MW/200 MWh GFM 储能）的 4 类 LVRT/HVRT、G1 三相故障低频振荡及风电连续 LVRT 外推 [pdf:p2–p9]。
- **仅正文简述（细节在附件）**：5,075 节点区域电网（496 机、10,718 线）、57.8% IBR 渗透率系统、大功率不平衡、增量学习、实测适应性及超实时并行计算基准置于 Supplementary Notes 2–3、5–13 [pdf:p3–p4]、[pdf:p6]、[pdf:p8–p9]。
- **作者明示局限**：训练数据源自厂商模型（可能偏离实测）；老化/固件更新引发概念漂移；Cross 层参数量随 LSTM 隐层数立方增长（本文取 8 隐层）；对逆变器初始参数敏感（限幅参数仅触发时更新）；测试平均 TVE 4.81%（对照 IEEE C37.118.1-2011 <1%），噪声敏感性待研 [pdf:p8–p9]。
- **正文未报告**：样本量与划分、仿真步长 $\Delta t$、Eq. (6) 权重 $\lambda_k$、`REGC_A` 具体参数、FC 维度、多任务辅助目标（直流电压/PLL 状态）在主实验的启用情况、训练硬件/耗时及涉密实测与 5,075 节点参数 [pdf:p3]、[pdf:p8–p11]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**（反归一化至 p.u. 后算误差）[pdf:p4]、[pdf:p10–p11]：
- $\mathcal{L}_{\mathrm{MAE}}=\frac{1}{N}\sum_{i=1}^N |\xi_i-\hat{\xi}_i|$，$\mathcal{L}_{\mathrm{MSE}}=\frac{1}{N}\sum_{i=1}^N (\xi_i-\hat{\xi}_i)^2$ [pdf:p4 Eqs. (1)–(2)]。
- Cross 层：$\mathcal{I}=(M_h\otimes l^T)W_I l$，$l=[h_{(t)}^T,x_{(t)}^T,y_{(t-1)}^T]^T$（文字称含 $h'$，Eq. (4) 印作 $h_{(t)}^T$），$M_h\in\mathbb{R}^{n_h\times n_h}$ 为酉矩阵 [pdf:p10 Eqs. (3)–(4)]。
- 均值中心化归一化：$z^*=\frac{z-z_{\min}}{z_{\max}-z_{\min}}-\frac{1}{N_i}\sum_{i=1}^{N_i}\frac{z-z_{\min}}{z_{\max}-z_{\min}}$ [pdf:p10–p11 Eq. (5)]。
- 损失函数：$\mathcal{L}=\mathcal{L}_{\mathrm{MAE}}(\xi,\hat{\xi})+\lambda_k\mathcal{L}_{\mathrm{MAE}}(\xi_k,\hat{\xi}_k)$，关键时段 $\xi_k$ 取故障前（pre-fault）[pdf:p11 Eq. (6)]。

**实验与基线配置**：风电（112×3.57 MW PMSG，0.69/37/220 kV，35 km 集电线）与光伏（500×1.05 MW，1.14/37 kV）PCC 实测 100 Hz 采样+1 Hz 低通滤波；储能用现场测试+1 Hz 滤波 [pdf:p3–p4]。对照为 PSD-BPA 默认第二代通用模型（针对场景 a、c 调优）[pdf:p3–p4]。PyTorch 训练：Xavier normal 初始化（LSTM 状态置零、`REGC_A` 按额定值与潮流初始化），Adam（batch size 4、lr 0.001、$\beta_1=0.9,\beta_2=0.999$，Fig. 7d 训至 10,000 epochs）同步优化 [pdf:p9 Fig. 7d]、[pdf:p10–p11]。Table 2 参数量与原文结构：LSTM-16(1922, 16 hidden layers)、RNN(1946, 24 hidden layers)、GRU(1964, 18 hidden layers)、TCN(1946, 3 卷积层×13 通道)、MLP(1924, 7×17, Hardtanh)、PINN(1924, 二代模型硬约束)、Transformer(1939, 5 编解码层/7 头/输入维 7/FFN 8/dropout 0.1)；消融：LSTM-8(578)、LSTM+Inv.(588)、LSTM+Cro.(1207)、RNN+Cro.+Inv.(1628)、LSTM+DCN+Inv.(652)、LSTMCI(1940) [pdf:p10 Table 2]。Fig. 7b–d 为对数图，正文未列各网络精确误差值 [pdf:p7–p9]。

| 场景 / 指标 | 对照（PSD-BPA 默认 / 厂商） | LSTMCI | 原文结论 | 位置 |
| :--- | :--- | :--- | :--- | :--- |
| 算例 1：400 MW 风电（4 场景） | 默认：MAE 5.97% / MSE 2.72% | MAE 2.63% / MSE 0.248% | MAE 降 56.1%，MSE 降 90.9% | [pdf:p3–p5 Fig. 3] |
| 算例 2：500 MW 光伏（4 场景） | 默认：MAE 4.53% / MSE 1.95% | MAE 1.34% / MSE 0.174% | MAE 降 70.4%，MSE 降 91.1% | [pdf:p4]、[pdf:p6 Fig. 4] |
| 算例 3：100 MW/200 MWh 储能 | 默认：MAE 8.04% / MSE 2.83% | MAE 2.11% / MSE 0.145% | MAE 降 73.8%，MSE 降 94.9% | [pdf:p4]、[pdf:p7 Fig. 5] |
| 风电连续 LVRT 外推（0.4→200 ms→0.75→400 ms→1.0 p.u.） | 默认（相对厂商）：$P$ 13.61%，$Q$ 2.62% | $P$ 2.04%，$Q$ 0.73% | 单扰动训练可外推 | [pdf:p6–p7]、[pdf:p9 Fig. 7a] |
| G1 故障 G2 功角 Prony 主导模态 | 厂商：0.799 Hz，幅 0.288 rad，相 −1.374 rad，阻尼 0.020，阻尼比 −0.395（失稳） | 0.794 Hz，幅 0.193 rad，相 −1.149 rad，阻尼 0.021，阻尼比 −0.411（失稳） | 默认 0.887 Hz、幅 0.068 rad、相 1.614 rad、阻尼 −0.005、阻尼比 0.024（误判稳定） | [pdf:p5]、[pdf:p8 Fig. 6 & Table 1] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 内容与视觉核对要点 | 回查时机 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | 题名、Abstract、Intro | 元信息（收稿 2025-04-23、录用 2025-11-11、发表 2025-11-28）与背景 | 核对元数据与引言 |
| [pdf:p2] | Intro、Results: Design & Test system | 物理/纯数据/PINN 局限、LSTMCI 定位与 59 节点系统构成 | 核对相关工作与 GFL/GFM |
| [pdf:p3] | Fig. 1、Test system、Example 1 | **Fig. 1** 架构与风/光/储映射（输入框印“Inpvut”）；仿真器与 5,075 节点概述 | 核对信号流与风电参数 |
| [pdf:p4] | Fig. 2、Eqs. (1)–(2)、Ex. 1–3 | **Fig. 2** 59 节点拓扑（G3 储、G4 光、G5 风、余火电）；误差公式与三算例汇总 | 核对拓扑与总 MAE/MSE |
| [pdf:p5] | Fig. 3、Time-domain simulation | **Fig. 3** 风电四场景（0.39/0.83/1.15/1.22 p.u.）波形与柱图（f 纵轴误印 MAE）；G1 故障说明 | 核对风电波形与故障设定 |
| [pdf:p6] | Fig. 4、Extrapolation | **Fig. 4** 光伏波形与柱图（f 纵轴印 MAE；a/b 跌落 ~0.8/~0.4 p.u.）；连续 LVRT 定义 | 核对光伏过冲与外推时序 |
| [pdf:p7] | Fig. 5、Comparison with NNs | **Fig. 5** 储能波形与柱图（f 纵轴印 MAE）；外推 MAE 与基线网络说明 | 核对储能无功与外推数值 |
| [pdf:p8] | Fig. 6、Table 1、Discussion | **Fig. 6** G2 功角 0–15 s 失稳曲线；**Table 1** Prony 表；消融与 5,075 节点/TVE 讨论 | 核对失稳判别与局限 |
| [pdf:p9] | Fig. 7、Discussion | **Fig. 7** 外推曲线（a）、多网络/消融对数图（b/c）、训练损失（d）；复杂度与参数敏感性 | 核对对数趋势与收敛 |
| [pdf:p10] | Table 2、Methods、Eqs. (3)–(5) | **Table 2** 13 模型参数量；频率省略、Cross 层 Eqs. (3)–(4)、初始化与 Eq. (5) | 核对基线配置与核心公式 |
| [pdf:p11] | Fig. 8、Eq. (6)、Data/Code | **Fig. 8** Cross 矩阵（a）与交替迭代耦合（b）；Eq. (6)、Adam、统一接口与 Code Ocean DOI | 核对耦合流程与开源链接 |
| [pdf:p12] | References 2–49 | WECC/IEC 标准、PSD-BPA 手册与 LSTM/PINN 文献 | 追溯标准与前作 |
| [pdf:p13] | References 50–59、后记 | Code Ocean(59)、IEEE C37.118.1-2011、基金（2022YFB2403000/52177120）与许可 | 核对引用与版权 |
