# Convergence Enhancement for Neural Network Integrated Power System Time Domain Simulation

**作者**：Xin Wang, Ke Yang, Guangchao Geng, Quanyuan Jiang
**出处**：IEEE Transactions on Power Systems, Vol. 40, No. 2, pp. 1481–1491
**年份**：2025
**DOI**：10.1109/tpwrs.2024.3421902
**Zotero key**：E2XUA9FR

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：在机电暂态/准稳态相量时域仿真（TDS）中引入神经网络动力学元件（NNI-TDS）后，因 NN 积分步长受训练数据锁定且呈黑箱特性，难以通过变步长、隐式离散或解析雅可比 Newton-Raphson 保证收敛；采用不动点迭代（FPIM）时既易在无虚拟导纳（FA）重构下振荡发散，又因线性收敛速率导致迭代次数过多、仿真偏慢 [pdf:p1–p2 Sec. I]。

**方法机制**：
1. **收敛性数学刻画与 FA 重构**：将全网统一建模为节点网络方程 $YV - I = 0$ 与显式 DAE 注入器、NN 注入器的交替求解框架，导出 FPIM 迭代函数导数矩阵 $F'(V^*) = Y^{-1}\Phi'(V^*)$，以谱半径 $\rho(F'(V^*)) < 1$ 为收缩充分条件；引入各注入器虚拟导纳 $Y'$ 将网络方程重构为 $(Y-Y')V = I - Y'V$，使导数矩阵变为 $F'(V^*) = (Y-Y')^{-1}(\Phi'(V^*) - Y')$ [pdf:p2–p4 Sec. II]。
2. **诺顿定理引导的解码器（FA 提取）**：在前向 NN 动力学（如 LSTM/RNN）输出端增设两级 MLP 解码器：$\text{MLP}_{\text{de1}}$ 由状态 $\chi$ 预测虚拟注入电流 $I'_{\text{de1}}$，$\text{MLP}_{\text{de2}}$ 由 $Y'V = I_{\text{out}} - I'_{\text{de1}}$ 重构节点电压 $V_{\text{de}}$；联合训练损失结合动力学误差与电压重构误差（训练前期取较大 $\alpha_{\text{DAE}}:\alpha_{\text{de}}$ 比率、后期调小），最终对训练集各样本计算 $Y'V / V$ 取平均得到固定 FA 矩阵 $Y'$ [pdf:p4–p5 Sec. III, Fig. 2]。
3. **面向动力学的逐变量超松弛加速（DT-SOR）**：为每个母线的 $x,y$ 轴电压分量独立分配松弛因子 $\lambda_{ix},\lambda_{iy}$，令更新导数矩阵 $S'(V)$ 对角元为零以将高维谱半径最小化降维为逐节点一维线性方程；利用准对角结构 $F'_i(V_i) = z_{ii}(\Phi'_i(V_i)-y'_{ii})$，仅对接入注入器的母线通过 $(Y-Y')Z_i = E_i$ 局部求取 $Z$ 对角块（仅在网络参数/拓扑变化如故障时重算），NN 偏导 $\Phi'_i$ 通过批量差分扰动（$\Delta h = 10^{-3}$）并行近似且不敏感于导数误差 [pdf:p5–p6 Sec. IV, Fig. 3]。

**已验证边界、前提与未报告项**：
- **验证范围**：适用于准正弦（相量）近似下的暂态稳定 TDS（步长 0.01 s，总时长 10 s，0.2 s 三相接地短路、0.4 s 跳线）；在 IEEE 39 节点、Polish 2383 节点及华东电网 ECPG 5075 节点（496 台发电机）上验证，最多接入 100 个 LSTM 动力学模型，均实现超实时仿真（10 s 仿真耗时 <10 s）[pdf:p2 Sec. II-A]、[pdf:p7–p9 Sec. V]。
- **实测微调验证**：在 ECPG 1 台 742.8 MVA/20 kV 实际发电机上，以 PSAT 合成数据预训练两层 32 单元 LSTM，再用 10 组实测 PMU 数据微调、4 组测试，精度优于厂家参数及参数辨识后的 DAE 模型 [pdf:p7 Sec. V-C, Table I]、[pdf:p8 Fig. 4]。
- **已知前提与未报告项**：仅在 IEEE 39 节点验证了 LSTM 与 RNN 两种结构提取 FA 的有效性，后续大规模加速测试全部采用 LSTM；未验证电磁暂态（EMT）瞬时值步长场景，也未报告超过 100 个 NN 注入器或非发电机（如风光/负荷）大规模混合接入时的收敛边界；硬件环境配备 NVIDIA A100 80 GB GPU，但正文称 C++ 仿真器用 ONNX 推理与 OpenMP 并行，未明确推理在 GPU 还是 CPU 执行，亦未报告具体 $\alpha_{\text{DAE}},\alpha_{\text{de}}$ 数值、收敛阈值 $\xi$ 数值及 FA 解码器精确隐藏层宽度 [pdf:p4 Sec. III-A]、[pdf:p7–p8 Sec. V-B–D]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与变量**：
- **NN 注入器范式与系统模型**：$I,\chi,h_n = \varphi(V,\gamma,h_{n-1})$；网络 $YV-I=0$，显式 DAE $\dot{x}_i=f_i(x_i,V_i),\,0=g_i(x_i,V_i)$（$i\in\mathcal{P}$），NN 注入器 $j\in\mathcal{D}$；DAE 采用隐式梯形法+Newton-Raphson，全网迭代收敛判据 $\|V_{n+1}^{k+1}-V_{n+1}^k\|<\xi$ [pdf:p2–p3 Sec. II-A–B, Eq. (1)–(6)]。
- **FA 重构与解码器损失**：$I = I' + Y'V \Rightarrow (Y-Y')V = I - Y'V$；$\text{loss} = \alpha_{\text{DAE}}\ell(\Delta I\chi) + \alpha_{\text{de}}\ell(\Delta V)$；$I'_{\text{de1}} = \psi_{\text{de1}}(\chi)$，$V_{\text{de}} = \psi_{\text{de2}}(I_{\text{out}} \ominus I'_{\text{de1}})$ [pdf:p4–p5 Sec. II-C, Sec. III, Eq. (14)–(22)]。
- **DT-SOR 递推与因子求解**：$V_{ix}^{k+1} = (1-\lambda_{ix})V_{ix}^k + \lambda_{ix}F_{ix}(V^k)$（$y$ 轴同式）；令 $(1-\lambda_{ix}) + \lambda_{ix}F'_{ix}(V_{ix}) = 0$，其中 $F'_i(V_i) = z_{ii}(\Phi'_i(V_i)-y'_{ii})$，NN 偏导 $\Phi'_{ix}(V_{ix}) = [\varphi(V_{ix}+\Delta h,V_{iy})-\varphi(V_{ix},V_{iy})]/\Delta h$（$\Delta h=10^{-3}$），局部逆矩阵 $(Y-Y')Z_i = E_i$ [pdf:p5–p6 Sec. IV, Eq. (24)–(31)]。

**实验配置**：
- **训练与仿真栈**：PyTorch + Adam 训练（每模型由 PSAT 生成 40 稳态×50 故障共 2000 样本，1200 训练/800 测试，训练与测试 MSE 均 $<10^{-5}$ 停止）；C++ 仿真器 + KLU 稀疏求解 + ONNX 推理 + OpenMP 并行；硬件为双路 24 核 Intel Xeon Gold 5220R @ 2.20 GHz、96 GB RAM、NVIDIA A100 80 GB GPU（Linux）[pdf:p4 Sec. III-A]、[pdf:p7 Sec. V-B]。
- **对比基线**：Without FA、With FA、FA+N-SOR（全局统一最优松弛因子）、FA+DT-SOR（本文）[pdf:p8 Sec. V-D2]。

**核心量化结果汇总表**：

| 测试维度与对象 | 对比方案 / 工况 | 关键数值结果 | 证据定位 |
| --- | --- | --- | --- |
| 实测发电机精度（ECPG 742.8 MVA） | DAE-1（厂家）/ DAE-2（参数辨识）/ NN（10 组微调、4 组测试） | 训练集 $P_g/Q_g$ 相对误差：0.39%/6.90% vs 0.29%/2.10% vs **0.07%/0.14%**；测试集：0.56%/17.04% vs 0.42%/7.39% vs **0.11%/0.16%** | [pdf:p7 Sec. V-C, Table I] |
| IEEE 39 节点（1→10 NN） | Without FA / FA / FA+N-SOR / FA+DT-SOR | Without FA 均 Inf（不收敛）；10 NN 平均迭代：18.00 / 16.06 / **6.36**（$sp2_{\text{Ite}}$=2.83×）；10 s 仿真耗时：0.495 s / 0.42 s / **0.18 s**（加速 2.77×） | [pdf:p9 Fig. 6(a), Table II] |
| Polish 2383 节点（10→100 NN） | FA / FA+N-SOR / FA+DT-SOR | 100 NN 平均迭代：27.39 / 23.04 / **8.66**（$sp2_{\text{Ite}}$=3.16×）；10 s 仿真耗时：17.19 s / 14.73 s / **5.87 s**（加速 2.93×）；每减 1 次迭代省时 $T_{\text{saving/ite}}$：0.42→0.604 s | [pdf:p9 Fig. 6(b), Table II–III] |
| ECPG 5075 节点（10→100 NN） | FA / FA+N-SOR / FA+DT-SOR | 100 NN 平均迭代：27.88 / 18.13 / **7.47**（$sp2_{\text{Ite}}$=3.73×，较 N-SOR 快 2.5×）；10 s 耗时：26.20 s / 17.43 s / **7.83 s**（加速 3.34×，较 N-SOR 快 2.23×）；$T_{\text{saving/ite}}$：0.721→0.9 s | [pdf:p9 Sec. V-D2–3, Fig. 6(c), Table II–III] |
| 耗时分解（FA+DT-SOR，最大 NN 数） | $t_{\text{eq}}$ / $t_{\text{infer}}$ / $t_{\text{else}}$ / $t_{\text{SOR}}$ | IEEE 39（10 NN）：0.0076 / 0.136 / 0.028 / **0.0071 s**；Polish 2383（100 NN）：2.63 / 1.98 / 1.03 / **0.24 s**；ECPG 5075（100 NN）：4.13 / 1.93 / 1.45 / **0.31 s** | [pdf:p10 Table IV] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 图表 / 公式定位 | 页面核心内容与回查价值 |
| --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. I | 论文元信息、基金（NSFC 52177120）及 NNI-TDS 步长固定与黑箱收敛难题引入 |
| [pdf:p2] | Fig. 1, Sec. I (cont.), Sec. II-A, Eq. (1)–(2) | 物理 DAE 与数据驱动 NN 混合接入电网总框图、三大贡献与系统统一方程 |
| [pdf:p3] | Sec. II-B–C, Eq. (3)–(13) | FPIM 交替求解步骤、迭代导数矩阵 $\Phi'$ 与谱半径 $\rho(F'(V^*))<1$ 收缩条件 |
| [pdf:p4] | Fig. 2, Sec. II-C (cont.), Sec. III-A, Eq. (14)–(20) | FA 方程重构及诺顿定理引导解码器（LSTM+$\text{MLP}_{\text{de1}}$+$\text{MLP}_{\text{de2}}$）结构图与联合损失 |
| [pdf:p5] | Sec. III-B, Sec. IV-A, Eq. (21)–(26) | 两级 MLP 解码器显式表达式（含功角 $\sin/\cos$ 提示）与 DT-SOR 对角清零求解式 |
| [pdf:p6] | Fig. 3, Sec. IV-A–B, Eq. (27)–(31) | 准对角导数块、差分扰动近似、局部列求逆式及 NNI-TDS+FA+DT-SOR 完整算法流程图 |
| [pdf:p7] | Table I, Sec. V-A–D1 | 三套测试系统、PSAT、PyTorch、C++、KLU 与 ONNX 软硬件配置、ECPG 实测发电机精度表（Table I） |
| [pdf:p8] | Fig. 4, Fig. 5, Sec. V-D1–2 | 实测 $P_g/Q_g$ 对比波形（Fig. 4）、无/有 FA 收敛振荡对比（LSTM 与 RNN，Fig. 5）与四种对比方案定义 |
| [pdf:p9] | Fig. 6, Table II, Table III, Sec. V-D2–3 | 三大系统耗时与加速比柱线图（Fig. 6）、平均迭代次数表（Table II）及单次迭代省时表（Table III） |
| [pdf:p10] | Table IV, Sec. VI, References [6]–[31] | 仿真四项耗时分解表（Table IV：$t_{\text{eq}},t_{\text{infer}},t_{\text{else}},t_{\text{SOR}}$）、结论与主要参考文献 |
| [pdf:p11] | Biographies | 四位作者（浙江大学）简介 |
