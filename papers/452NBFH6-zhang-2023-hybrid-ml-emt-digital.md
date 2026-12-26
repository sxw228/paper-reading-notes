# Hybrid ML-EMT-Based Digital Twin for Device-Level HIL Real-Time Emulation of Ship-Board Microgrid on FPGA

**作者**：Songyang Zhang, Tian Liang, Venkata Dinavahi
**出处**：IEEE Journal of Emerging and Selected Topics in Industrial Electronics, Vol. 4, No. 4, pp. 1265–1277
**年份**：2023
**DOI**：10.1109/jestie.2023.3282776
**Zotero key**：452NBFH6
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
全电船舶（AES）采用 6 kV MVDC 船载微电网（SBM），含多路并联发电、储能、推进及交直流负荷子系统 [pdf:p1–p3 Sec. I–II]。传统全节点 EMT 实时仿真在大规模并联与 SiC IGBT 器件级开关暂态（10–50 ns）下受矩阵求逆、迭代与资源限制；纯 ML 黑盒模型在简单线性环节又浪费训练与硬件开销 [pdf:p1–p2 Sec. I]、[pdf:p6 Sec. III-C]。本文在单块 Xilinx Virtex UltraScale+ FPGA 上构建系统、子系统、设备与器件四级混合 ML-EMT 实时数字孪生 [pdf:p2 Sec. I]、[pdf:p6 Sec. IV]、[pdf:p12 Sec. VII]。

### 方法机制
1. **SBM 拓扑与解耦**：6 kV 母线互联发电（250 kVA SG+ATRU+滤波）、储能（电池+双向 IDCDC）、推进（TLC+60 kVA PMSM）及负荷区（单向 IDCDC 供 <1 kV DC；TLC 供 110 V/50 Hz AC）[pdf:p2–p4 Sec. II]、[pdf:p3 Fig. 1]。各子系统及 IDCDC 变压器两侧经 TLM 解耦并行，线性网络用节点电压法求解 [pdf:p2 Sec. II-A]、[pdf:p3 Fig. 2]。
2. **ML 选型与混合**：因亚微秒近未来预测需求，排除长序列 Transformer/Informer，对比 FNN、TSFNN、IRNN、DRNN 与 GRU [pdf:p4–p5 Sec. III-A]、[pdf:p5 Fig. 3]。DRNN 跨步共享隐状态 $H$，每步单次计算，结构等价于含历史项的离散 EMT [pdf:p5 Sec. III-A]。按功能拆解得 Multi-NN，再与 EMT 并联或串联构成混合模型 [pdf:p5–p6 Sec. III-B–C]。
3. **四层级构造** [pdf:p6–p8 Sec. IV]、[pdf:p6 Fig. 4]：
   - **系统级**：多路直流负荷区保留 1–2 个 EMT 子系统获取内部信号，其余换为仅映射母线电流与负荷电压的 DRNN/GRU 子系统 [pdf:p6–p7 Sec. IV-A]、[pdf:p6 Fig. 5]。
   - **子系统级**：推进子系统在 TLC 与 PMSM 间组合 EMT/ML [pdf:p7 Sec. IV-B]、[pdf:p7 Fig. 6]。
   - **设备级**：SG 磁链前向欧拉更新由并行 EMT 完成，电流更新以 FNN 替代阻抗矩阵求逆 [pdf:p7 Sec. IV-C]、[pdf:p7 Fig. 7]。
   - **器件级**：SiC IGBT 的 1 μs 稳态由电阻型 EMT 计算，开关暂态由 FNN 单次推理输出多点微步长（10/20/50 ns）波形 [pdf:p7–p8 Sec. IV-D]、[pdf:p7 Fig. 8]、[pdf:p10 Sec. V-C]。
4. **离线训练**：全部 ML 离线训练（70% 训练/30% 验证测试），覆盖稳态与动态工况并在未见工况测试 [pdf:p8 Sec. V-A]。按分布选标准化或归一化，乱序采样后用 Adam 训练 100 epoch（每 epoch 优化 50,000 次），以 MAE 评估 [pdf:p8–p9 Sec. V-A]、[pdf:p8 Fig. 9]。

### 精确边界条件
- **已验证范围**：VCU128 FPGA 经 TI DAC 与 Tektronix DPO 7054 示波器硬件验证 [pdf:p9 Fig. 10]、[pdf:p12 Sec. VII]。系统/子系统/设备级对标 PSCAD/EMTDC（直流负荷区序列 5–30、推进 4 组合阶跃、SG 稳态）[pdf:p10–p11 Sec. VI]；器件级 IGBT 暂态对标 SaberRD，验证 50 ns×30 点与 20 ns×75 点实时输出（10 ns×150 点延迟 3.88 μs 标为离线）[pdf:p10–p12 Sec. V–VI]。
- **显式前置条件**：SG 假设绕组与 $dq$ 对称、气隙磁势正弦、磁路线性（忽略饱和/磁滞/涡流/集肤效应）[pdf:p2–p3 Sec. II-B]；超参数按算例/步长试错调优 [pdf:p9 Sec. V-A]；IGBT 稳态依赖电阻开关 EMT [pdf:p7–p8 Sec. IV-D]。
- **未涵盖或未报告**：未报告全船同步运行总资源、时钟主频、数据位宽、综合工具版本、训练耗时/GPU/样本总量、推进与直流负荷区步长、外接实机控制器闭环 HIL、故障/短路工况及并联子系统台数 [pdf:p9–p12 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与实验配置
- **IDCDC 7 节点等效方程** [pdf:p2 Eq. (1)]：$I_e^{t-\Delta t}=R_e I^{t-\Delta t},\; V^t=G^{-1}I_e^{t-\Delta t},\; I^t=R V^t$（$G$ 导纳矩阵，$I_e/R_e$ 历史等效电流/电阻）。
- **SG $dq$ 轴方程与离散求解** [pdf:p3–p4 Eq. (2)–(15)]：$v_d=R_s i_d-\omega_r\lambda_q+d\lambda_d/dt$，$v_q=R_s i_q+\omega_r\lambda_d+d\lambda_q/dt$，励磁与阻尼绕组经前向欧拉更新磁链 $\lambda^t$（Eq. (9)–(14)），再求 $I^t=Z^{-1}A_\lambda^t$（Eq. (15)，混合 SG 以 FNN 替代）。*原稿笔误*：Eq. (9) 末项印作 $+\lambda_q^{t-\Delta t}$，Eq. (10) 印作 $+\omega_r^{t-\Delta t}\lambda_d^{t-\Delta t}$ 及 $+\lambda_d^{t-\Delta t}$，Eq. (8) 下方将 $\lambda_{kq2}$ 误印为 `vkq2` [pdf:p3 Eq. (8)–(10)]。
- **PMSM 机电方程** [pdf:p4 Eq. (16)–(17)]：$T_e=\frac{3p}{4}[\lambda_{pm}i_q+(L_d-L_q)i_d i_q]$，$J d\omega_r/dt=T_e-T_m-B\omega_r$，$d\theta_m/dt=\omega_r$。
- **时序 NN、预处理与误差** [pdf:p4–p5 Eq. (18)–(20)]、[pdf:p9 Eq. (21)–(23)]：FNN $Y^t=f(X^{t-\Delta t})$；TSFNN $Y^t=f(X^{t-\Delta t},\dots,X^{t-n\Delta t})$（参数 $\propto n^3$）；RNN $\{Y^t,H^t\}=f(X^{t-\Delta t},H^{t-\Delta t})$；标准化 $(x-\text{mean})/\text{std}$、归一化 $(x-\min)/(\max-\min)$、$\text{MAE}=\frac{1}{n}\sum|y_i^{\text{pre}}-y_i|$。
- **实验平台与超参数**：Virtex UltraScale+ VCU128 FPGA（BRAM 4332、DSP 9024、FF 2607k、LUT 1304k）+ JTAG 宿主机 + TI DAC + Tektronix DPO 7054；系统/子系统/设备级对标 PSCAD/EMTDC，器件级对标 SaberRD [pdf:p9 Fig. 10]、[pdf:p10 Table I]。设备级 NN 为 1–2 隐层、10–30 神经元、序列 3–5；子系统级序列 $\ge 20$（直流负荷区 5–30，20–40 神经元，1–3 层）；IGBT 暂态 FNN 在 10/20/30/40/50 ns 下隐层规模原稿列为 25/30/40/50/60，单次推理输出 10 ns×150 / 20 ns×75 / 50 ns×30 点（1.5 μs 窗）[pdf:p9 Sec. V-B]、[pdf:p10 Sec. V-C]。

### 核心量化表

**表 A：FPGA 资源占用与延迟（补录自 p010 Table I）**

| 模型/设备 | BRAM | DSP | FF | LUT | Latency |
|---|---|---|---|---|---|
| EMT dc load zone | 2% | 13% | 3% | 15% | 7.63 μs |
| DRNN dc load zone | 5% | 4% | 1% | 3% | 0.39 μs |
| GRU dc load zone | 11% | 7% | 3% | 5% | 0.83 μs |
| EMT converter | 0% | 1% | ≈0% | 1% | 0.12 μs |
| IRNN converter | 4% | 6% | ≈0% | 3% | 0.64 μs |
| EMT PMSM | ≈0% | 4% | 2% | 1% | 0.41 μs |
| Multi-FNN PMSM | 0% | 3% | 1% | 2% | 0.84 μs |
| EMT SG | 1% | 7% | 2% | 9% | 4.84 μs |
| Multi-FNN SG | 2% | 17% | 2% | 11% | 0.96 μs |
| Hybrid SG | 1% | 8% | 1% | 5% | 0.96 μs |
| EMT Resistive IGBT | ≈0% | ≈0% | ≈0% | ≈0% | 0.1 μs |
| FNN IGBT(10ns×150) | 0% | 2% | ≈0% | 33% | 3.88 μs |
| FNN IGBT(20ns×75) | 0% | 6% | ≈0% | 40% | 0.6 μs |
| FNN IGBT(50ns×30) | 0% | ≈0% | ≈0% | 9% | 0.82 μs |
| Available(VCU128) | 4332 | 9024 | 2607k | 1304k | — |

*口径微差*：p009 正文称 Hybrid/EMT SG 延迟为 `1 μs`/`5 μs`（Table I 为 `0.96 μs`/`4.84 μs`）；`10ns×150` 延迟 3.88 μs > 1.5 μs，p012 Fig. 14 标为 `off-line`，仅 20/50 ns 标为 `real-time` [pdf:p9–p10 Sec. V-C]、[pdf:p12 Fig. 14]。

**表 B：精度 MAE 汇总（补录自 p010 Table II、Sec. VI 与 p011 Table III）**

| 对象 | 基准 | MAE 结果 |
|---|---|---|
| DRNN / GRU dc load zone (seq>30) | EMT | DRNN 1.6%；GRU 1.2% [pdf:p10 Sec. VI] |
| EMT-TLC-ML-PMSM | 全 EMT | $I_{dc}$ 1.41%, $T_e$ 0.91%, $\omega_r$ 0.14% [pdf:p10 Table II] |
| ML-TLC-EMT-PMSM | 全 EMT | $I_{dc}$ 0.21%, $T_e$ 0.09%, $\omega_r$ ≈0% [pdf:p10 Table II] |
| ML-TLC-ML-PMSM | 全 EMT | $I_{dc}$ 1.49%, $T_e$ 0.93%, $\omega_r$ 0.14% [pdf:p10 Table II] |
| Hybrid SG（稳态） | EMT SG | $V_{ac}$ 0.41%, $I_{ac}$ 0.41% [pdf:p11 Table III] |
| EMT resistive IGBT (ON/OFF) | SaberRD | ON: $V$ 14.14%, $I$ 11.26%；OFF: $V$ 10.13%, $I$ 15.68% [pdf:p11 Table III] |
| FNN IGBT 10ns×150 (ON/OFF) | SaberRD | ON: $V$ 0.09%, $I$ 0.27%；OFF: $V$ 0.19%, $I$ 0.30% [pdf:p11 Table III] |
| FNN IGBT 20ns×75 (ON/OFF) | SaberRD | ON: $V$ 0.07%, $I$ 0.24%；OFF: $V$ 0.28%, $I$ 0.23% [pdf:p11 Table III] |
| FNN IGBT 50ns×30 (ON/OFF) | SaberRD | ON: $V$ 1.20%, $I$ 0.99%；OFF: $V$ 2.83%, $I$ 1.86% [pdf:p11 Table III] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产定位 | 核心内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | Abstract、Abbr.、Sec. I | 题名、作者、DOI、缩略语表与 AES/MVDC 背景 | 核对出处与术语缩写 |
| [pdf:p2 综述] | Sec. I–II-B、Eq. (1) | 综述、目录（漏列 Sec. IV）、ESS 7 节点 Eq. (1) | 核对立论与 ESS 方程 |
| [pdf:p3 拓扑] | Fig. 1–2、Eq. (2)–(14) | SBM 总拓扑与子系统、IDCDC TLM、SG 方程 | 必看一次接线及 Eq. (9)–(10) 笔误 |
| [pdf:p4 方程] | Eq. (15)–(19)、Sec. II-C–III-A | SG 求逆、PMSM 方程、负荷区、FNN/TSFNN | 查证 PMSM 方程与 NN 选型 |
| [pdf:p5 框图] | Fig. 3、Eq. (20)、Sec. III-A–B | 各 NN 与 EMT/混合时序框图、Multi-NN | 必看 Fig. 3 历史项对应关系 |
| [pdf:p6 架构] | Sec. III-C–IV-A、Fig. 4–5 | 混合动机、四层级图（Fig. 4）、直流负荷接口（Fig. 5） | 查证架构定义与接口变量 |
| [pdf:p7 混合] | Sec. IV-B–D、Fig. 6–8 | 推进组合（Fig. 6）、SG 框图（Fig. 7，正文 a/b 互换）、IGBT 图（Fig. 8） | 必看 Fig. 7–8 混合拼接机制 |
| [pdf:p8 训练] | Sec. IV-E–V-A、Fig. 9 | 选用原则、70%/30% 划分、工况与预处理图 | 核对选型准则与泛化工况 |
| [pdf:p9 硬件] | Eq. (21)–(23)、Sec. V-B–C、Fig. 10 | 预处理/MAE 公式、超参数、VCU128 实验台照 | 必看 Fig. 10 硬件器材连线 |
| [pdf:p10 表格] | Fig. 11、Table I–II、Sec. VI | 直流负荷曲线（纵轴误印 AC）、Table I/II | 必看原图（嵌入表含真值） |
| [pdf:p11 波形] | Fig. 12–13、Table III | 推进 16 子图、SG 稳态、SG/IGBT MAE Table III | 必看原图（嵌入表及波形） |
| [pdf:p12 器件] | Fig. 14、Sec. VI–VII、Refs [1]–[13] | SiC IGBT 暂态放大图（10 ns 标 off-line）与结论 | 必看 Fig. 14 拟合与实时标注 |
| [pdf:p13 文献] | Refs [14]–[30]、作者简介 | 参考文献（含 [24]–[25]）与作者履历 | 追溯前期基线文献 [24]–[25] |
