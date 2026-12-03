# Compensation Method, Diakoptics, and MATE

**作者**：Jean Mahseredjian, Boris Bruned, Anas Abusalah
**出处**：IEEE Access, Vol. 13, pp. 129534–129538
**年份**：2025
**DOI**：10.1109/ACCESS.2025.3589280
**Zotero key**：ZT4PN5ZQ

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 研究问题
本文从电磁暂态（EMT）网络方程出发，系统论证补偿法（Compensation Method）、带边分块对角（bordered-block-diagonal, BBD）并行求解、克朗分网法（Diakoptics）与多区域戴维南等值（MATE）之间的代数等价关系，并剖析实际并行实现中的重构开销与低效点，旨在消除文献中的概念混淆 [pdf:p1 Abstract] [pdf:p1 Sec. I]。

### 方法机制
1. **补偿法一般框架** [pdf:p1–p2 Sec. II, Fig. 1]：将线性子网 N1 与线性或非线性子网 N2 在 $\hat{n}$ 条切口导线上解耦，基于叠加定理分别求解开路电压 $v_{\hat{N}}$ 与切口注入电流贡献 $v_{\hat{N}\phi} = Z_\phi i_\phi$，经 N2 节点关联矩阵 $\hat{A}_{n\phi}^T$ 形成端口戴维南方程 $v_\phi = \hat{v}_{th} + \hat{Z}_{th} i_\phi$，并与端口约束 $\Phi(v_\phi, i_\phi)=0$ 联立求解（非线性时用牛顿迭代）。
2. **基于 MANA 的补偿法推导 MATE 等价性** [pdf:p2–p3 Sec. III, Fig. 2–3]：在改进增广节点分析（MANA）框架下，对经理想导线/零导纳支路（N3）互联的子网 N1 与 N2 写出 BBD 方程，先切开导线并行求开路解 $x'_1, x'_2$ 得戴维南电压 $\hat{v}_{th1}, \hat{v}_{th2}$，再经电流注入并行求戴维南阻抗 $\hat{Z}_{th1}, \hat{Z}_{th2}$，求解导线电流方程 $[\hat{Z}_{th1}+\hat{Z}_{th2}]i_3 = \hat{v}_{th1}-\hat{v}_{th2}$，最后并行计算回注贡献 $x_{1\phi}, x_{2\phi}$ 并叠加。作者将原 BBD 方程代数化为符号消元形式（Eq. 15–25），证明 $S_3 = \hat{Z}_{th1}+\hat{Z}_{th2}$、$\hat{b}_3 = \hat{v}_{th1}-\hat{v}_{th2}$ 且最终解与 MATE 完全一致，同时指出 Diakoptics 使用边界支路解耦，而补偿法将其推广至零导纳切口导线 [pdf:p3 Sec. III]。
3. **稀疏 LU 并行实现（BBD-LU / Diakoptics）** [pdf:p3–p4 Sec. IV]：避免软件中显式求逆 $A_1^{-1}, A_2^{-1}$，对 BBD 系统施以块稀疏 LU 分解（Eq. 29–34）：前代阶段并行求 $y_1, y_2$ 后串行求 $y_3$；回代阶段先求边界变量 $x_3$，再并行求 $x_1, x_2$。

### 边界条件、验证范围与未报告项
- **已核实局限与前提**：(a) 拓扑可实现性限制：补偿法不满足拓扑正常树（proper-tree）条件，戴维南等值可能不可实现，混合分析法更具一般性 [pdf:p1 Sec. I]；(b) 时变/开关与非线性开销：子网内发生拓扑变化或高频电力电子开关动作时，须重复计算 $\hat{Z}_{th}$（或 $S_3$）及耗时的稀疏 LU 分解，成为性能瓶颈，而若干既有文献 [11][16][17] 未计入此开销 [pdf:p3–p4 Sec. III–IV] [pdf:p4 Sec. VI]；(c) 边界规模与自动分网：BBD 效率受边界块规模制约，目前多靠手动插入开关，自动生成 BBD 划分（如借助 METIS）仍需深入研究 [pdf:p4 Sec. IV, Sec. VI]。
- **验证范围**：仅测试一个纯线性 20 kV 配电网算例（无自然传输线延时、无电力电子开关或非线性元件，除 3 个理想开关与三相接地故障外）在离线多核 CPU 协同仿真框架 [19] 下的 2 核与 4 核加速及精度，并与 1 mH 桩线（stub-line）解耦对比 [pdf:p4 Sec. V]。
- **未报告项**：未报告实时硬件（如 FPGA 或商用实时器）实测数据、未报告含非线性元件或高频开关变换器的本文实测算例（仅引用外部文献 [15][19]）、未报告切口导线数与内存开销、未报告 4 核以上扩展性数据 [pdf:p4 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **补偿法端口方程** [pdf:p1–p2 Eq. (1)–(7)]：
  $$v_{\hat{N}}^{\text{final}} = v_{\hat{N}} + Z_\phi i_\phi,\quad v_\phi = \hat{v}_{th} + \hat{Z}_{th} i_\phi,\quad \hat{Z}_{th} = \hat{A}_{n\phi}^T Z_\phi,\quad \Phi(v_\phi, i_\phi) = 0$$
- **理想导线互联 MANA-BBD 方程与符号消元（MATE 等价）** [pdf:p2–p3 Eq. (9), (12), (15)–(25)]：
  $$\begin{bmatrix} A_1 & 0 & S_k \\ 0 & A_2 & S_m \\ S_k^T & S_m^T & 0 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \\ 0 \end{bmatrix} \Longleftrightarrow \begin{bmatrix} 1 & 0 & S_1 \\ 0 & 1 & S_2 \\ 0 & 0 & S_3 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \\ i_3 \end{bmatrix} = \begin{bmatrix} \hat{b}_1 \\ \hat{b}_2 \\ \hat{b}_3 \end{bmatrix}$$
  其中 $S_1 = A_1^{-1}S_k$、$S_2 = A_2^{-1}S_m$、$S_3 = -S_k^T S_1 - S_m^T S_2 = \hat{Z}_{th1}+\hat{Z}_{th2}$、$\hat{b}_3 = \hat{v}_{th1}-\hat{v}_{th2}$，最终 $x_1 = -A_1^{-1}S_k i_3 + A_1^{-1}b_1 = x_{1\phi}+x'_1$，$x_2$ 同理 [pdf:p3 Eq. (16)–(25)]。
- **BBD 稀疏 LU 并行分解与回代** [pdf:p3 Eq. (29)–(34)]：
  $$L_{33}y_3 = b_3 - L_{31}y_1 - L_{32}y_2,\quad U_{33}x_3 = y_3,\quad U_1 x_1 = y_1 - U_{13}x_3,\quad U_2 x_2 = y_2 - U_{23}x_3$$
- **相对 L2 误差定义** [pdf:p4 Eq. (35)]：$e\% = 100 \times (\|\tilde{f}-f\|_2 / \|f\|_2)$（以串行解 SEQ 为参考 $f$）。

### 实验配置与核心量化结果
测试网络：63 kV 电网接入的 20 kV 线性配电网（共 643 个电气节点，600 节点配网模型，数据公开于 GitHub [21]），含 1 台带阻抗三相交流电压源、1,712 条三相 RLC 支路、3 个三相理想开关（线路为 RL 阻抗，负荷为静态阻抗） [pdf:p4 Sec. V]。工况：总时长 $3\text{ s}$，步长 $\Delta t = 50\ \mu\text{s}$，$t = 1\text{ s}$ 时在 20 kV 馈线接入点发生持续 $100\text{ ms}$ 的 $1\text{ m}\Omega$ 三相接地故障 [pdf:p4 Sec. V]。平台：基于文献 [19] 协同仿真实现，运行于 AMD Ryzen Threadripper PRO 5995WX @ 2.70 GHz（64 核 / 128 逻辑处理器） [pdf:p4 Sec. V]。对照桩线法 SL2：将 CM2 切口替换为 $1\text{ mH}$、$10^{-5}\ \Omega$ 串联电阻并按一步长延时配置电容的桩线 [pdf:p4 Sec. V]。

| 解耦方案（$\Delta t = 50\ \mu\text{s}$，3 s 仿真） | 运行时间 (s) | 加速比 (Speed-up) | 故障 A 相电流相对误差 $e\%$ | 源页 |
| :--- | :---: | :---: | :---: | :--- |
| SEQ（1 核串行参考） | 1.74 | 1 | 0 | [pdf:p4 Table 1] |
| CM2（2 核补偿法） | 1.27 | 1.37 | 8.9e-9 | [pdf:p4 Table 1] |
| CM4（4 核补偿法） | 1.16 | 1.51 | 5.5e-9 | [pdf:p4 Table 1] |
| SL2（2 核桩线法） | 未报告 | 未报告 | 故障起始即出现显著数值振荡 | [pdf:p4 Sec. V, Fig. 5] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心图表/公式 | 何时回查 |
| :---: | :--- | :--- |
| [pdf:p1 Title/Abstract] | 题名、作者单位、Abstract、Sec. I 引言、Sec. II 补偿法开头、Fig. 1、Eq. (1) | 核对元数据（IEEE Access Vol. 13, 2025, pp. 129534–129538）与补偿法拓扑局限引述 |
| [pdf:p2 Eq. (2)–(14)] | Sec. II 续 Eq. (2)–(7)；Sec. III MANA 方程 Eq. (8)–(14)、Fig. 2（N1–N3–N2）、Fig. 3（戴维南等值） | 核对 MANA 增广 BBD 矩阵、切口开路求解及电流注入求 $\hat{Z}_{th}$ 步骤 |
| [pdf:p3 Eq. (15)–(34)] | Sec. III 符号消元证明 MATE=补偿法 Eq. (15)–(25)；Sec. IV 实用并行与 BBD 稀疏 LU Eq. (26)–(34) | 复现 $S_3=\hat{Z}_{th1}+\hat{Z}_{th2}$ 代数证明与块 LU 前代/回代并行公式 |
| [pdf:p4 Table 1/Fig. 4–5] | Sec. IV 结尾；Sec. V 643 节点配网算例、Fig. 4（CM2/CM4 分区）、Eq. (35)、Table 1、Fig. 5（SL2 振荡）；Sec. VI 结论 | 查取 643 节点配置、Table 1 实测时间/加速比/误差及 Fig. 5 波形对比 |
| [pdf:p5 Refs/Bios] | Sec. VI 结尾、References [1]–[21]（含 GitHub 基准仓库 [21] 与 Tomim 2009 [12]）及作者简介 | 追溯补偿法原始文献 [1]–[4]、MANA [14]、实时/离线扩展 [15][19] 及基准数据链接 |
