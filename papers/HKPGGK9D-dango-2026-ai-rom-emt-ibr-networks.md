# AI-Enhanced and Data-Driven Reduced-Order Modeling for the EMT Simulation of IBR-based Networks

**作者**：Aboubacar Abdou Dango, Innocent Kamwa, Alireza Masoom, Himanshu Grover
**出处**：2026 IEEE Canadian Conference on Electrical and Computer Engineering (CCECE), pp. 114–119
**年份**：2026
**DOI**：10.1109/CCECE68150.2026.11609996
**Zotero key**：HKPGGK9D

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：含逆变器型电源（IBR，如 PV 与 BESS）的配电网电磁暂态（EMT）仿真需采用精细时间步长与详细开关变流器模型，导致大规模网络计算负担沉重 [pdf:p1 Sec. I-A]。本文针对同一套高阶动态模态分解（HODMD）频谱前端，对比两种用于 IBR 网络 EMT 仿真的降阶建模（ROM）路径：物理机理驱动的 HODMD–FDNE 与数据驱动的 HODMD–ROM_AI [pdf:p1 Abstract, Sec. I-B]。

**方法机制与环节**：
1. **数据采集与 HODMD 频谱前端**：在公共耦合点（PCC）以步长 $\Delta t$ 采集电压 $v(t)$ 与电流 $i(t)$ 时域快照，利用 Takens 延迟嵌入构造堆叠 $d$ 个连续快照的矩阵 $\tilde{V}$，通过最小二乘法求解高阶 Koopman 算子 $R_1, \dots, R_d$ 及伴随矩阵 $R$，由其特征值 $\lambda_n$ 与特征向量 $\phi_n$ 提取阻尼/增长率 $\delta_n = \ln|\lambda_n|/\Delta t$、角频率 $\omega_n = \arg(\lambda_n)/\Delta t$ 与主导谐波分量 [pdf:p2–p3 Sec. III]。
2. **路径一（HODMD–FDNE）**：基于 HODMD 重构所得各频率 $\omega_n$ 处的电压电流复相量计算离散谐波阻抗 $Z(\omega_n)=V(\omega_n)/I(\omega_n)$ 与导纳 $Y(\omega_n)=1/Z(\omega_n)$；采用矢量拟合（Vector Fitting, VF）将离散导纳频谱逼近为有理传递函数矩阵 $H(s)$；通过 Hamiltonian 特征值平移与凸优化施加无源性约束（$\Re(H(s))\ge 0, \forall \omega$）；将实极点与共轭复极点支路综合为并联 RLC 网络并转换为诺顿等效电路（电流源 $I_N(s)=H(s)V(s)$ 并联阻抗 $Z(s)=1/H(s)$）[pdf:p2–p3 Sec. III, Fig. 2]。
3. **路径二（HODMD–ROM_AI）**：用 Altair ROM_AI 平台构建的人工神经网络（ANN）代理模型替代 FDNE 模块，采用带外源输入的非线性自回归（NARX）结构直接学习 PCC 电压与电流的非线性动态映射，无需显式辨识传递函数，并可导出至 PSIM 或 Simulink 联合仿真环境 [pdf:p2 Sec. II, Fig. 1]、[pdf:p3–p4 Sec. IV, Fig. 3]。

**验证范围与前提边界**：
- **实验验证对象**：仅在单相两级式 BESS（DC–DC 双向升降压变换器 + 电压源变流器 VSC，交流侧接纯阻性负载）的 PCC（BUS1）a 相 2 s 时域数据上验证 [pdf:p1 Abstract]、[pdf:p4 Sec. V, Fig. 4–5]。
- **仿真平台差异**：详细 EMT 参考模型与 HODMD–FDNE 运行于 MATLAB/Simulink，而 HODMD–ROM_AI 运行于 PSIM，两者的 CPU 耗时来自不同仿真软件环境 [pdf:p5 Sec. V, Table I]。
- **作者声称与实测区分**：摘要与结论称 HODMD–ROM_AI 对轻度非线性与运行点漂移具有更强适应性，且两类 ROM 对电能与电流质量指标影响可忽略，并提出“无源 FDNE 骨架 + 学习残差”的混合路线作为未来工作 [pdf:p1 Abstract]、[pdf:p6 Sec. VI]；但正文的定量验证仅给出单工况 1 s CPU 耗时与 2 s 单次仿真波形的电压电流 RMSE、NRMSE、$R^2$，未提供运行点漂移、故障暂态或电能质量指标（如 THD）的独立测试表 [pdf:p4–p5 Sec. V, Table I–II]。

**原文未报告的关键实现细节**：
- 测试系统电气参数（BESS 额定功率与电压、直流母线电压、开关频率、滤波器参数、控制器参数及阻性负载阻值）未报告 [pdf:p4 Sec. V, Fig. 4]。
- HODMD 延迟嵌入阶数 $d$、奇异值/模态截断阈值、保留模态数 $N$，以及 VF 拟合阶数（极点数）、拟合频段与无源性优化求解器细节未报告 [pdf:p2–p3 Sec. III]。
- ANN 训练细节（训练/验证/测试集划分、激励工况、NARX 具体滞后步数、优化器、学习率、训练轮次及最终选定 tanh 还是 ReLU）均未报告；Fig. 3 仅为通用 1–4–4–1 神经网络示意图，未标注各节点名称与激活函数；式 (17) 仅写出单输出 $V_a(k)$，而正文第 4 页首行写出输出层输出 $V_{\text{grid}}$ 与 $I_{\text{grid}}$ [pdf:p3–p4 Sec. IV, Fig. 3]。
- 计算硬件配置（CPU 型号、内存、求解器类型）、Table II 中 RMSE 的物理单位（未标明 V/A）及 ROM_AI 电流 $R^2$ 记为 `N/A` 的原因均未报告 [pdf:p5 Sec. V, Table I–II]。

## 2. 关键公式、实验配置与核心量化表

**核心公式与变量定义**：
- **标准 DMD 与 Koopman 假设**：$v_k = \sum_{j=1}^N \phi_j a_j e^{\lambda_j k}$，$V_{k+1} = R V_k$，近似解 $v_k \approx \sum_{j=1}^M \phi_j b_j \lambda_j^k$，其中 $\phi_j$ 为归一化空间模态，$a_j$ 为模态幅值，$R$ 为 Koopman 矩阵 [pdf:p2–p3 Eq. (1)–(5)]。
- **高阶 DMD（HODMD / DMD-$d$）**：$v(t) \approx \sum_{n=1}^N a_n u_n e^{(\delta_n + i\omega_n)(t-t_1)}$（$t_1 \le t \le t_1+T$）；高阶 Koopman 关系 $v_{k+d} \simeq R_1 v_k + R_2 v_{k+1} + \dots + R_d v_{k+d-1}$（$k=1,\dots,K-d$），$d=1$ 时退化为标准 DMD [pdf:p3 Eq. (6)–(9)]。
- **矢量拟合与导纳矩阵**：$h(s) = \sum_{n=1}^N \left(\frac{r_n}{s-a_n} + d + se\right)$，$H(s) = \sum_{n=1}^N \left(\frac{R_n}{s-a_n} + D + sE\right)$，其中 $r_n/R_n$ 为留数，$a_n$ 为稳定极点，$d/D$ 与 $e/E$ 为常数与比例项 [pdf:p3 Eq. (10)–(11)]。
- **RLC 综合参数**：实极点与常数/比例项对应 $C_0=e$，$R_0=1/d$，$R_1=-a/r$，$L_1=1/r$ [pdf:p3 Eq. (12)]；共轭复极点（$a=a'\pm ja'', r=r'\pm jr''$）对应 $L=\frac{1}{2r'}$，$R=(-2a'+2(r'a'+r''a'')L)L$，$\frac{1}{C}=(a'^2+a''^2+2(r'a'+r''a'')R)L$，$G=-2(r'a'+r''a'')CL$ [pdf:p3 Eq. (13)–(16)]。
- **NARX 网络映射与结构**：$V_a(k)=f_{\text{ANN}}(I_{\text{in}}(k), I_{\text{in}}(k-1),\dots,V_a(k-1),\dots)$ [pdf:p3 Eq. (17)]；正文指定两层各 40 神经元的隐层（`40–40 neurons each`）、双曲正切或 ReLU（$\text{ReLU}(x)=\max(0,x)$）激活函数及单层线性输出层（$V_{\text{grid}}, I_{\text{grid}}$）[pdf:p3–p4 Sec. IV]。
- **误差指标**：$\text{RMSE}=\sqrt{\frac{1}{N}\sum_{i=1}^N (y_{\text{ref},i}-y_{\text{model},i})^2}$，$\text{NRMSE}=\frac{\text{RMSE}}{y_{\text{ref,max}}-y_{\text{ref,min}}}\times 100\%$ [pdf:p4 Eq. (18)–(19)]。

**实验配置与基线**：
- **数据采集**：BUS1 处 a 相电压 $V(t)$ 与电流 $I(t)$，时长 `2 s`，采样步长 `10 μs`，每变量 `200000` 个采样点 [pdf:p4 Sec. V]。
- **HODMD 重构基准精度**：电压与电流重构 NRMSE 均 `< 0.5%`，相关系数 `> 0.99`；电压频谱图标注基频点 `X = 60 Hz`，`Y = 169.833` [pdf:p4–p5 Sec. V, Fig. 6–9]。
- **对比基线**：MATLAB/Simulink 详细开关 EMT 模型（步长 `10 μs`）[pdf:p5 Sec. V, Table I]。

**核心量化结果（合并自 Table I 与 Table II）**[pdf:p5 Table I–II]：

| 模型 | 仿真平台 | 1 s 仿真 CPU 耗时（步长 10 μs） | 加速比 | 电压 RMSE | 电压 NRMSE (%) | 电压 $R^2$ | 电流 RMSE | 电流 NRMSE (%) | 电流 $R^2$ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Detailed model | MATLAB/Simulink | 4080.953 s | 1× | — | — | — | — | — | — |
| HODMD–FDNE | MATLAB/Simulink | 25.525 s | 160× | 22.33 | 20.82 | 0.8552 | 1.033 | 10.95 | 0.8645 |
| HODMD–ROM_AI | PSIM（Altair ROM_AI） | 15 s | 272×* | 11.08 | 10.34 | 0.99 | 1.961 | 20.79 | N/A |

\*注：摘要、Sec. V 与 Table I 报告 HODMD–ROM_AI 加速比为 `272×` [pdf:p1 Abstract]、[pdf:p5 Sec. V, Table I]，而 Sec. VI 结论写作约 `270×` [pdf:p6 Sec. VI]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 主要内容摘要 | 何时值得回查 |
| :---: | :--- | :--- | :--- |
| [pdf:p1 Abstract, Sec. I] | 标题、作者、Abstract、Sec. I-A/B | 论文元数据、IBR 降阶建模文献综述（FDNE、HODMD、ANN/NARX）与贡献概述 | 核对作者单位、会议出处、DOI 及摘要中 160×/272× 声称 |
| [pdf:p2 Sec. II–III, Fig. 1] | Sec. II、Fig. 1、Sec. III-A/B、Eq. (1)–(4) | 方法总体流程图（Fig. 1）、HODMD–FDNE 五步流程、标准 DMD 与 Koopman 公式 | 核对 HODMD 到 FDNE 与 ROM_AI 的分支流程及 DMD 定义 |
| [pdf:p3 Sec. III–IV, Fig. 2] | Sec. III-C/D、Eq. (5)–(16)、Fig. 2、Sec. IV、Eq. (17) | HODMD 高阶表达式、VF 有理拟合、实/复极点 RLC 综合公式与等效电路拓扑（Fig. 2）、无源性约束、NARX 公式与 40–40 隐层文字说明 | 核对 RLC 支路公式符号、Fig. 2 拓扑结构与 40–40 隐层原文口径 |
| [pdf:p4 Sec. IV–V, Fig. 3–7] | Sec. IV（续）、Fig. 3、Sec. V、Eq. (18)–(19)、Fig. 4–7 | 通用 ANN 示意图（Fig. 3，无节点标签）、BESS 测试系统与边界母线连接图（Fig. 4–5）、RMSE/NRMSE 定义、电压重构与频谱图 | 核对测试系统拓扑、边界电流注入连接（Fig. 5）及电压频谱峰值 |
| [pdf:p5 Sec. V, Fig. 8–11] | Sec. V（续）、Fig. 8–11、Table I、Table II | 电流 HODMD 重构与频谱图（Fig. 8–9）、三模型电流/电压波形及局部放大对比（Fig. 10–11）、CPU 耗时表（Table I）与误差对比表（Table II） | 核对波形局部相位/幅值贴合度及全部定量加速比与误差数值 |
| [pdf:p6 Sec. VI, References] | Sec. VI、References [1]–[17] | 结论（含混合架构展望）与 17 篇参考文献列表 | 核对结论中 270× 写法及 HODMD [2][15]、VF [6][7]、ANN [9]–[11] 原始引文 |
