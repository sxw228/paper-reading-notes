# Integrating Multi-Neural DAE Experts Into Power System Dynamic Component Modeling for EMTP-Type Simulation

**作者**：Xu Zhou, Shilin Gao, Qiliang Jiang, Yuhong Wang, Lai Yuan, Zongsheng Zheng, Chenyu Zhou, Fang Gao
**出处**：IEEE Transactions on Power Systems, Vol. 41, No. 5, pp. 3404–3418
**年份**：2026
**DOI**：10.1109/TPWRS.2026.3685924
**Zotero key**：Z2I58IU8

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：EMTP 仿真中，缺乏精确物理模型或受 IP 保护的元件/子系统仅靠有限端口量测难以实现高精度高阶动态等值；单核 Neural ODE 难以刻画多相不平衡异质动态，加深网络易梯度消失/爆炸，且缺乏面向商用 EMT 求解器的协同仿真接口 [pdf:p1–p3 Sec. I–II]。

**方法机制**：
1. **MMOE-DAE 多相架构**：输入端口量测 $\tau_t=[\tilde{v}_t,\tilde{i}_t,\tilde{u}_t]^T\in\Xi$，输出三相瞬时电流 $i_{a,t},i_{b,t},i_{c,t}$ [pdf:p3 Eq. (2)]、[pdf:p5 Fig. 3]。底层设 $m$ 个共享 ODE 专家 $\vartheta_j$，三相各自配备 Softmax 门控 $G_k$ 加权合成 $\dot{x}_{k,t}$，经 3 个独立 AE-Tower $A_k$ 映射端口电流 [pdf:p5 Eq. (9)–(11)]。
2. **多通道自动升阶模块**：在 AE-Tower 内嵌入 3 通道（1、2、3 阶，每相共 6 次后向欧拉积分步）多通道后向欧拉积分与状态存储单元，以 `argmax` 全门控层（One-hot Masking）自适应选择高阶 ODE 最优积分阶次 [pdf:p5–p6 Fig. 4]、[pdf:p8 Table I]、[pdf:p12 Sec. VI-J]。
3. **伴随灵敏度训练与局部微调**：构造 DAE 约束优化并经反向伴随积分求 $\nabla_\theta F,\nabla_\upsilon F$，作者称仅存状态初终值以降低内存与舍入误差 [pdf:p6–p7 Eq. (17)–(20)]、[pdf:p13 Appendix]；按门控权重与各相误差计算专家误差 $\kappa_{\text{expert},j}$ 动态调整学习率 $\eta_j$ [pdf:p7 Eq. (21)–(24)]。
4. **Norton 协同接口**：隐式后向欧拉或梯形法配前向欧拉预估-校正迭代（$\epsilon<10^{-6}$，近似 $\tau_{t+\Delta t}\approx\tau_t$）求 $x_{t+\Delta t}$，由 AE-Tower 输出 $i_{t+\Delta t}$ 并作为等值注入电流 $I_{t+\Delta t}^{\text{eql}}$ 与常规元件合并求解 $GV_{t+\Delta t}=I_{t+\Delta t}$ 及支路电流 [pdf:p7–p8 Eq. (25)–(31)]。

**验证范围与未报告项**：在 CloudPSS 完成 IEEE 39 局部区域（Case 1–5）、CSEE-VC-88 风场 `GenW1` 次同步振荡（Case 6）、CSEE-HF-90 `HVDC-3` 单极闭锁 25 s 频响（Case 7）闭环仿真及深圳 380 V 配网三相不平衡实测负荷建模 [pdf:p8–p13 Sec. VI]。Sec. VI-B 称“6 different cases”但实列 Case 1–7 加实测负荷 [pdf:p8–p9 Sec. VI-B]、[pdf:p12 Sec. VI-K]；Case 1 正文称采集 16–19 线路电流与 Bus 16 电压，而 Fig. 6 图例标注为 Bus-19 [pdf:p8–p9 Sec. VI-B, Fig. 6]。作者指出训练场景过集中易过拟合 [pdf:p9 Sec. VI-B]；复杂度基于常系数机理矩阵与理论运算次数 [pdf:p11–p12 Sec. VI-J]。**未报告项**：优化器名称、离线训练耗时、CloudPSS 挂钟时间与内存实测、预估-校正平均迭代次数与发散边界；Table II–IV 未标单位（Fig. 6 纵轴为 kV，Fig. 12 纵轴为 kA）；Sec. VI-A 原文写 “Python 2.9 and TensorFlow 2.8” [pdf:p8–p13 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

**公式**：$i_{k,t}=\mathcal{A}^k(x_{k,t},\tau_t)$、$\dot{x}_{k,t}=\sum_{j=1}^m \mathcal{G}_j^k(\tau_t)\vartheta_j(\tau_t)$、$\mathcal{G}^k=\text{softmax}(\mathcal{W}_{gk}\tau_t)$ [pdf:p5 Eq. (9)–(11)]；$\mathcal{G}^o(x)=\arg\max(\mathcal{W}_{go}\mathcal{H})$ [pdf:p6 Eq. (15)–(16)]；$\nabla_\theta F=\int_0^T\lambda\partial_\theta\xi_{\text{ode}}dt$、$\nabla_\upsilon F=\int_0^T\beta\partial_\upsilon\Phi_{\text{ae}}dt$ [pdf:p6 Eq. (18)]；$\eta_j=\eta_0(1+\kappa_{\text{expert},j}/\sum\kappa_{\text{expert}})$ [pdf:p7 Eq. (24)]；单步理论复杂度：机理 $l^{1.5}+o+\mathcal{F}[2n^2+2nz+4n+6z-6]$，MMOE-DAE（$k$ 专家）梯形法 $1088k+117$、后向欧拉 $544k+114$ [pdf:p11–p12 Eq. (32), Sec. VI-J]。

**配置** [pdf:p8–p9 Sec. VI-A–C, Table I]、[pdf:p12 Sec. VI-J]：A100 80 GB、128 GB RAM、Intel 13900 K；CloudPSS；Sampling rate $100000$、$\Delta t=10^{-5}\text{ s}$、Batch size 64、Activation `ReLu`、LR $5\times 10^{-4}$、Epochs 200、Training steps 5000；6/8 专家（层结构 `32, 8, 1`，输入维 `[8, 1]`）、3 门控、AE tower 层 `12, 1`、升阶模块 3 通道；IEEE 39 约 200 场景（各 5 s），基线 DAE [8]、MMOE [29]、ResNet [25] 参数量对齐。

| 场景（取暂态 Transient / 连锁 Cascading） | 指标 | MMOE-DAE (8) | MMOE-DAE (6) | DAE [8] | MMOE [29] | ResNet [25] | 来源 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Case 1: IEEE 39 ($10\,\mu\text{s}$, Bus 18) | MAE/ME | $8.59\times10^{-4}$/$2.83\times10^{-2}$ | $1.79\times10^{-3}$/$3.75\times10^{-2}$ | $9.14\times10^{-3}$/$7.82\times10^{-2}$ | $2.77\times10^{-2}$/$2.69\times10^{-1}$ | $6.49\times10^{-3}$/$1.30\times10^{-1}$ | [pdf:p9 Table II] |
| Case 2: IEEE 39 ($50\,\mu\text{s}$, Bus 17) | MAE/ME | $2.27\times10^{-3}$/$3.67\times10^{-2}$ | $2.54\times10^{-3}$/$4.17\times10^{-2}$ | $8.45\times10^{-3}$/$6.25\times10^{-2}$ | Incapable | Incapable | [pdf:p9 Table II] |
| Case 3: IEEE 39 ($20\text{ kHz}$ 超分) | MAE/ME | $1.08\times10^{-3}$/$3.66\times10^{-2}$ | $2.14\times10^{-3}$/$6.23\times10^{-2}$ | $6.70\times10^{-3}$/$7.28\times10^{-2}$ | Incapable | Incapable | [pdf:p9 Table II] |
| Case 4: IEEE 39 (10% 数据缺失) | MAE/ME | $7.82\times10^{-4}$/$3.41\times10^{-2}$ | $1.37\times10^{-3}$/$4.75\times10^{-2}$ | $2.31\times10^{-3}$/$5.38\times10^{-2}$ | $3.10\times10^{-2}$/$2.68\times10^{-1}$ | $1.43\times10^{-2}$/$5.79\times10^{-2}$ | [pdf:p9 Table II] |
| Case 5: IEEE 39 (连锁 + Gen 36 退运) | MAE/ME | $2.40\times10^{-3}$/$1.28\times10^{-2}$ | $3.20\times10^{-3}$/$2.06\times10^{-2}$ | $1.92\times10^{-2}$/$1.06\times10^{-1}$ | — | — | [pdf:p11 Table III] |
| Case 6: CSEE-VC-88 (`GenW1` SSO) | 频谱幅差 | 5.22% | 10.07% | 65.92% | — | — | [pdf:p11 Fig. 9] |
| Case 7: CSEE-HF-90 (`HVDC-3` 闭锁) | 时差/频差 | 0.0056 s / 0.00017 Hz | 0.0701 s / 0.0020 Hz | 0.0991 s / 0.01859 Hz | — | — | [pdf:p11 Fig. 10] |
| 深圳 380 V 实测不平衡负荷 | Avg MAE/最大 ME | $1.92\times10^{-3}$/$1.60\times10^{-2}$ | $4.05\times10^{-3}$/$3.42\times10^{-2}$ | $9.15\times10^{-3}$/$4.66\times10^{-2}$ | — | — | [pdf:p13 Table IV] |

Case 1 中 MMOE-DAE (8) 稳态/暂态/恢复三阶段最大瞬时电压偏差为 5.15/14.15/19.40 kV（四分位区间见 p10），恢复阶段 MAE/ME 为 $2.78\times10^{-3}/3.88\times10^{-2}$ [pdf:p9–p10 Table II, Fig. 6]；$n>10$ 时理论复杂度比常系数机理模型低 1–2 个数量级 [pdf:p12 Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 图表与公式定位 | 回查用途 |
| --- | --- | --- |
| [pdf:p1 Sec. I] | 题名、作者、DOI、Abstract、Sec. I | 核对元数据、NSFC 52307127 与背景 |
| [pdf:p2 Sec. I–II] | 三点贡献、Sec. II-A Eq. (1) | 核对与既有 Neural ODE/DAE 对比 |
| [pdf:p3 Fig. 1] | Eq. (2)–(3)、Fig. 1 整体框架 | 查看量测集 $\Xi$ 与协同仿真框图 |
| [pdf:p4 Fig. 2] | Eq. (4)–(8)、Fig. 2 ResNet/NODE | 核对连续时间映射与损失函数 |
| [pdf:p5 Fig. 3] | Eq. (9)–(12)、Fig. 3 MMOE-DAE | 核对专家底层、三门控与 AE-Tower |
| [pdf:p6 Fig. 4] | Eq. (13)–(19)、Fig. 4 三通道升阶模块 | 核对 1–3 阶后向欧拉选阶与哈密顿定义 |
| [pdf:p7 Sec. IV–V] | Eq. (20)–(28) | 核对伴随条件、动态学习率、预估-校正与电流注入接口 |
| [pdf:p8 Table I] | Eq. (29)–(31)、Table I、Fig. 5 | 核对超参数表、节点导纳方程与 CSEE 拓扑 |
| [pdf:p9 Table II] | Table II (Case 1–4)、Fig. 6 | 核对三阶段精确误差表与 Bus-19 波形/箱线图 |
| [pdf:p10 Fig. 7–8] | Sec. VI-D–G、Fig. 7–8 | 核对大步长/超分示意与误差降幅 |
| [pdf:p11 Table III] | Table III、Fig. 9–10、Eq. (32) | 核对连锁故障表、SSO 频谱与 HVDC 频响 |
| [pdf:p12 Fig. 11] | Sec. VI-J 算术拆解、Fig. 11 | 核对 1088k+117 推导与复杂度曲线 |
| [pdf:p13 Table IV] | Fig. 12 (kA)、Table IV、Appendix Eq. (33)–(38) | 核对深圳实测电流表与伴随梯度证明 |
| [pdf:p14 Refs] | References [1]–[41]、作者简介 | 追溯基线文献 [8]、[25]、[29]、[33]、[39] |
| [pdf:p15 Bio] | 作者简介（续） | 核对作者所属机构与研究方向 |
