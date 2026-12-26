# Adaptive Neuron Adjustment for Transient Accuracy Enhancement in FPGA-Based Power Electronics Simulation

**作者**：Haowen Weng, Zixiang Liao, Can Wang
**出处**：The 27th International Conference on Electrical Machines and Systems (ICEMS2024-Fukuoka), pp. 694–700 (OS2K-5)
**年份**：2024
**DOI**：10.23919/icems60997.2024.10921361
**Zotero key**：RMHNNZAK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用实时仿真器通常采用二值电阻或恒导纳等系统级开关模型，难以刻画 IGBT 开关瞬态过程中的电压/电流尖峰、高 $di/dt$ 与 $dv/dt$ 诱发的电磁干扰（EMI）以及开关损耗与热特性 [pdf:p1 Sec. I]。现有数据驱动器件级建模方法（如按 5 ns 离散时间节点部署独立前馈神经网络的方案）在所有时间节点上均匀分配相同数量的隐藏层神经元；然而不同时间节点处开关暂态数据的非线性复杂度差异显著，均匀分配导致简单节点算力冗余而复杂节点拟合精度不足，整体增加神经元数又会显著推高 FPGA 硬件资源开销 [pdf:p1 Sec. I] [pdf:p3–p4 Sec. III-A]。

### 方法机制
1. **自动化离线数据集构建**：针对带反并联二极管的 IGBT 器件 FGY160T65SPD-F085，基于 Onsemi 物理模型搭建 Python–LTspice 联合仿真脚本 [pdf:p2 Sec. II-A]。以稳态集射极电压 $V_{\text{ce}}$、稳态集电极电流 $I_{\text{c}}$ 与结温 $T$ 为扫描变量，在 200 MHz FPGA 时钟对应的 5 ns 步长下，截取开通信号后 750 ns（150 个时间节点）与关断信号后 2500 ns（500 个时间节点）的 $v_{\text{ce}}$、$i_{\text{c}}$ 响应，共生成 9225 组工况数据并按时间节点转置存储 [pdf:p2 Sec. II-A, Fig. 1]。
2. **时分复用神经网络阵列与硬件友好化算子**：每个时间节点由单隐层前馈神经网络（隐藏层 $\tanh$、输出层线性 `purelin`）拟合；FPGA 部署时仅实例化单个神经网络计算单元，随时间节点动态切换权重与偏置 [pdf:p3 Sec. II-B, Fig. 2–3]。为降低硬件开销与延迟，训练与部署阶段均采用查找表（LUT）替代 $\tanh$，并将输入归一化与输出反归一化改写为无除法的乘加形式 [pdf:p3 Sec. II-B, Eq. (2)]。
3. **离线自适应神经元动态调整策略**：设定 FPGA 硬件可用神经元数 $N_h$ 后，先在所有时间节点以 $N_h$ 训练基线模型并计算均方误差（MSE）；随后逐轮测试增加/减少神经元后的性能变化量 $\Delta\text{MSE}_1$ 与 $\Delta\text{MSE}_2$ 并排序，当靠后时间节点增加神经元带来的误差下降幅度大于靠前时间节点减少神经元带来的误差上升幅度时，将前方简单节点的富余神经元名额重分配给后方复杂节点，迭代直至最少保留 2 个神经元且无法继续提升精度 [pdf:p4 Sec. III-B, Eq. (4)–(5), Fig. 5]。
4. **FPGA 流水线与神经元分配引擎**：利用稳态输入参数在短时间窗口内不变的特性，在流水线执行靠前简单时间节点时，由神经元分配引擎（文中称 neuron allocation engine，图 6 标注为 Neuron Distribution Engine）调度空闲的冗余神经元提前计算后续复杂节点的部分隐藏层输出，暂存于片上 BRAM 与少量寄存器中，待到达对应时间节点时释放并合并输出，从而在不增加计算神经元硬件数量的前提下提升复杂节点容量 [pdf:p5 Sec. III-B, Fig. 6]。
5. **双步长并行实时仿真架构**：将实时仿真划分为 400 ns 大步长系统级网络求解（无虚拟损耗理想二值电阻开关模型、后向欧拉离散化与节点电压分析）与 5 ns 小步长器件级神经网络暂态求解两部分并行运行；系统级向器件级提供开关稳态电压、电流与温度参数，器件级据此生成高分辨率开关暂态波形 [pdf:p5–p6 Sec. IV]。

### 精确边界条件
- **已验证范围**：离线拟合评估覆盖 FGY160T65SPD-F085 的 9225 组工况（$V_{\text{ce}} \in [400, 600]$、$I_{\text{c}} \in [5, 125]$、$T \in [20, 100]$，单位与步长见下表）与 5 神经元基线对比 [pdf:p2 Fig. 1] [pdf:p5 Fig. 7–8]；FPGA 实时仿真验证覆盖 1 台 20 kHz 双向 Buck-Boost 变换器（600 V 高压侧），以开关 $S_2$ 的开通/关断电压与电流暂态波形对比 LTspice 离线仿真 [pdf:p6–p7 Sec. IV, Fig. 10–12]。
- **显式前置条件**：假设稳态输入参数（$V_{\text{ce}}, I_{\text{c}}, T$）在单次开关暂态的短时间窗内保持不变，使靠前时间节点的冗余神经元可提前计算后续节点 [pdf:p5 Sec. III-B]；时间节点重分配受因果时序约束 $index_1 > index_2$，只能由靠前节点向靠后节点让渡算力 [pdf:p4 Eq. (5)]；栅极电阻 $R_g$ 与栅极电压 $V_g$ 假定在系统设计阶段已固定（图 1 中取 $R_{g1}=R_{g2}=20\,\Omega$、$V_g=15\,\text{V}$），未作为模型输入变量 [pdf:p2 Sec. II-A, Fig. 1]。
- **本文未涵盖或未报告**：未报告 XC7K325T 实测 LUT、寄存器、DSP48 与 BRAM 占用（仅列芯片总资源）[pdf:p6 Sec. IV]；未报告 $\tanh$ 查找表深度/位宽、数制格式及流水线延迟周期 [pdf:p3 Sec. II-B] [pdf:p5 Sec. III-B]；未报告双向 Buck-Boost 实时案例的 $N_h$ 及各节点分配表；未报告图 12 实时与离线波形的定量误差指标（如 RMSE、峰值偏差或开关损耗误差），也未与物理实验台实测波形对比 [pdf:p6–p7 Sec. IV]；未验证其他开关器件（如 SiC/GaN）或多开关复杂拓扑。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
- **数据集矩阵转置结构** [pdf:p2 Eq. (1)]：
  $$\boldsymbol{X} = [X_1 \ \cdots \ X_i \ \cdots \ X_{OP}]_{3 \times OP}^{T}, \quad \boldsymbol{Y}_j = [Y_{j,1} \ \cdots \ Y_{j,i} \ \cdots \ Y_{j,OP}]_{2 \times OP}^{T} \quad (j=1,\dots,TN)$$
  其中 $X_i = [V_{\text{ce}}\ I_{\text{c}}\ T]$ 为第 $i$ 个稳态工况，$OP=9225$ 为工况总数，$Y_{j,i} = [v_{\text{ce}}\ i_{\text{c}}]$ 为第 $j$ 个时间节点在第 $i$ 个工况下的暂态输出，$TN$ 为时间节点总数（开通 150、关断 500）[pdf:p2 Sec. II-A]。
- **无除法归一化与反归一化** [pdf:p3 Eq. (2)]：
  $$v_{\text{norm}} = \frac{2\cdot(v-\min(v))}{\max(v)-\min(v)} - 1 = s_{\text{in}} \cdot v + r_{\text{in}}, \quad v = \frac{v_{\text{norm}}}{s} - \frac{r}{s} = s_{\text{out}} \cdot v_{\text{norm}} + r_{\text{out}}$$
  （原稿在反归一化第一式记作 $s, r$，随后改写为乘加系数 $s_{\text{out}}, r_{\text{out}}$ 以避免 FPGA 除法运算）[pdf:p3 Eq. (2)]。
- **单隐层前馈网络计算式** [pdf:p3 Eq. (3)]：
  $$y_{\text{norm}} = \text{purelin}(w_o \cdot \tanh(w_h \cdot x_{\text{norm}} + b_h) + b_o)$$
  其中 $x = [V_{\text{ce}}\ I_{\text{c}}\ T]$、$y = [v_{\text{ce}}\ i_{\text{c}}]$，$w_h, b_h$ 与 $w_o, b_o$ 分别为隐藏层与输出层的权重和偏置 [pdf:p3 Sec. II-B]。
- **时间节点均方误差与神经元调整判据** [pdf:p4 Eq. (4)–(5)]：
  $$\text{MSE} = \frac{1}{N}\sum_{i=1}^{N}(y_{\text{pro},i} - y_{\text{ref},i})^2, \quad \begin{cases} \text{MSE}_1(i) < \text{MSE}_2(j) \\ index_1 > index_2 \end{cases}$$
  - **原稿符号口径注记**：第 4 页正文与图 5 将增/减神经元引起的性能变化量记为 $\Delta\text{MSE}_1$ 与 $\Delta\text{MSE}_2$，而 Eq. (5) 印刷为 $\text{MSE}_1(i) < \text{MSE}_2(j)$；正文文字将其含义解释为“某时间节点增加神经元带来的性能改善超过另一时间节点减少神经元带来的性能退化，且前者时间序号大于后者”[pdf:p4 Sec. III-B, Eq. (5), Fig. 5]。

### 实验与仿真配置
| 配置维度 | 原文参数与规格 | 证据位置 |
|---|---|---|
| 被测器件与离线参考 | IGBT 带反并联二极管 FGY160T65SPD-F085（Onsemi 物理模型，LTspice 离线仿真） | [pdf:p2 Sec. II-A] |
| 数据集扫描工况 | $V_{\text{ce}}$：400–600（步长 5）；$I_{\text{c}}$：5–125（步长 5）；$T$：20–100（步长 10）；共 9225 组；$R_{g1}=R_{g2}=20\,\Omega$，$V_g=15\,\text{V}$ | [pdf:p2 Sec. II-A, Fig. 1] |
| 仿真步长与时间节点 | FPGA 主频 200 MHz；器件级步长 5 ns（开通 750 ns / 150 节点，关断 2500 ns / 500 节点）；系统级步长 400 ns | [pdf:p2 Sec. II-A] [pdf:p5 Sec. IV] |
| 硬件平台与工具链 | Xilinx XC7K325T（总资源：407,600 寄存器、203,800 LUT、840 DSP48、445 RAM 块）；NI LabVIEW FPGA；TI DAC3174（14-bit 双通道，500 MSPS，输出缩放 $-5\,\text{V}$ 至 $5\,\text{V}$）；JTAG 下载器、示波器、上位机 | [pdf:p6–p7 Sec. IV, Fig. 9] |
| 验证拓扑电路参数 | 双向 Buck-Boost 变换器：$C_1=200\,\text{nF}$，$C_2=100\,\mu\text{F}$，$L=9.1\,\text{mH}$，$U_{\text{high}}=600\,\text{V}$，$R_{\text{load}}=2.64\,\Omega$，$f_{\text{sw}}=20\,\text{kHz}$，$S_2$ 占空比 $D=44\%$ | [pdf:p6 Sec. IV, Fig. 10, Table I] |

### 核心量化结果（5 神经元基线 vs. 动态神经元调整策略）
以下数据摘自 9225 组工况离线误差分布直方图 [pdf:p5 Fig. 8]；**原稿口径注记**：(1) 图 8 四个子图 (a)–(d) 在图注与正文中均未标明各自对应的电压/电流或开通/关断分支；(2) 正文第 5 页文字表述为“mean squared error of less than 1%”，而图 8 四个子图横轴标签均印为 `Relative rms error(%)` [pdf:p5 Sec. III-B, Fig. 8]。

| 图 8 子图 | 未优化模型（误差 < 1% 工况占比） | 优化后模型（误差 < 1% 工况占比） | 绝对提升（百分点） | 证据位置 |
|---|---|---|---|---|
| Fig. 8(a) | 72.17% | 96.77% | +24.60 | [pdf:p5 Fig. 8(a)] |
| Fig. 8(b) | 31.53% | 70.28% | +38.75 | [pdf:p5 Fig. 8(b)] |
| Fig. 8(c) | 76.92% | 82.96% | +6.04 | [pdf:p5 Fig. 8(c)] |
| Fig. 8(d) | 5.62% | 13.09% | +7.47 | [pdf:p5 Fig. 8(d)] |
| FPGA 实测资源占用 | 原文未报告 | 原文未报告 | — | [pdf:p6 Sec. IV] |
| 实时 vs. LTspice 定量误差 | 原文未报告 | 原文未报告（仅图 12 波形叠加对比） | — | [pdf:p6–p7 Fig. 12] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心视觉/文本资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. I | 论文完整元数据（ICEMS2024-Fukuoka，OS2K-5，印刷页 694）、器件级实时仿真背景与均匀神经元分配痛点综述 | 核对作者单位、会议出处、资助基金号与相关文献定位 [1]–[14] |
| [pdf:p2] | Sec. II-A、Fig. 1、Eq. (1) | Python–LTspice 自动采数架构与测试电路（含 $V_{\text{ce}}/I_{\text{c}}/T$ 扫描范围步长与 $R_g=20\,\Omega, V_g=15\,\text{V}$）、9225 工况转置矩阵定义 | 核查数据集扫描网格、测试电路接线与 Eq. (1) 矩阵维度 |
| [pdf:p3] | Sec. II-B、Eq. (2)–(3)、Fig. 2–3、Sec. III-A | 无除法归一化/反归一化公式、单隐层 FNN 与时分复用神经网络阵列框图、时间节点复杂度差异分析 | 核对 Eq. (2) 归一化系数写法、LUT 替代 $\tanh$ 说明与单单元复用机制 |
| [pdf:p4] | Fig. 4、Sec. III-B、Eq. (4)–(5)、Fig. 5 | 第 167 与第 255 时间节点前 4000 工况电压/电流散点对比、MSE 与调整判据公式、神经元动态调整离线训练流程图（最小神经元数=2） | 核验复杂节点非线性特征及 Eq. (5) 与 Fig. 5 间的 $\Delta\text{MSE}$ 符号差异 |
| [pdf:p5] | Sec. III-B、Fig. 6–8、Sec. IV | FPGA 动态神经元分配引擎与 BRAM 流水线框图、650 节点 MSE 对比曲线、9225 工况误差直方图（含精确百分比）、双步长分工 | **核心必看页**：直读 Fig. 6 调度机制、Fig. 7 误差曲线及 Fig. 8 数值与口径差异 |
| [pdf:p6] | Sec. IV、Fig. 9–12、Table I | 硬件平台实拍、双向 Buck-Boost 拓扑与 Table I 参数、示波器实拍 $S_2$ 波形、FPGA 与 LTspice 暂态对比图 | **核心必看页**：核验平台配置、拓扑参数及 Fig. 11–12 暂态贴合度 |
| [pdf:p7] | Sec. IV 尾段、Sec. V、Acknowledgment、References | Fig. 12 结论说明、全文总结、基金致谢与 17 篇参考文献 | 核查结论措辞与引用文献 [14]–[17]（含作者团队前作 [17]） |
