# An Impulse Equivalent VSC Model for Large Power Grids Containing Multiple Converters

**作者**：Jiaqi Ma, Qihang Wang, Shuqing Zhang
**出处**：2024 1st International Conference on Smart Grids and Power Systems (Journal of Physics: Conference Series 2774 (2024) 012037)
**年份**：2024
**DOI**：10.1088/1742-6596/2774/1/012037
**Zotero key**：MV8DDCNF
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含多电压源型换流器（VSC，开关频率多为 1–10 kHz）的大规模混合电力系统电磁暂态（EMT）仿真中，二值电阻理想开关模型需极小步长（数微秒）或步内插值迭代以保证开关谐波精度，器件增多时计算复杂度高 [pdf:p2 Sec. 1]。传统平均化模型虽可放大步长，但在拓扑突变触发的瞬时“电压阶跃重分布”阶段难以保证节点电压重分布的真实性 [pdf:p3–p4 Sec. 2.1]；能量等效平均模型（EE-AVM）在步长略增大时因用滞后参数算功率，破坏小纹波假设而失真 [pdf:p6–p7 Sec. 3.2]。针对仿真周期与开关时刻失配及大步长暂态精度问题，本文提出基于冲量等效的 VSC 平均化模型（IE-AVM）与跨周期校正方法 [pdf:p2–p3 Sec. 1] [pdf:p5–p8 Sec. 3]。

### 方法机制
1. **滑动平均与冲量等效基础**：将拓扑突变后暂态分为电感间电压瞬时重分布（voltage step change）与电感/电容充放电（rapid current change）两阶段 [pdf:p3–p4 Sec. 2.1]；利用滑动平均算子 $\langle \cdot \rangle$ 与微分的可交换性，将含 $n$ 种拓扑、$m$ 位开关向量（$2^m \ge n$）的切换方程平均化为占空比驱动状态方程 [pdf:p4–p5 Sec. 2.2]；基于等面积准则，当 $T_s$ 足够小且 $v_1 T_1 = v_2 T_2$（$T_i \le T_s$）时，脉冲经惯性环节响应等效 [pdf:p5 Sec. 3.1]。
2. **dq 状态方程与 Dommel 等值**：对三相对称两电平 VSC（交流中性点 $N$ 为参考），由开关函数 $s_k \in \{0,1\}$ 与调制函数 $m_k = s_k - \frac{1}{3}\sum_k s_k$ 建三相静止状态方程 [pdf:p5–p6 Sec. 3.1]；变换至同步旋转 $dq$ 坐标系消除部分时变系数，再以隐式梯形法离散并整理为含导纳矩阵 $Y_{ne}$ 与历史电流源 $I_{ne}(t-\Delta t)$ 的 Dommel 等值形式（IE-AVM）[pdf:p6 Sec. 3.1]。
3. **跨周期预测-校正（Cross-period Correction）**：因 $b=[m_d, m_q]^T$ 变化最频繁，假设调制波 $v_c(t)$ 在载波周期内线性变化，与三角载波联立解析求平均周期 $T=nT_s$ 内各开关交点 $t_{k,r}, t_{k,f}$ 及占空比 $m(t_0)$ [pdf:p7 Sec. 3.2]。闭环下先线性外推预测 $v_c'(t_0+T)=2v_c(t_0)-v_c(t_0-T)$，代入求占空比与 Dommel 方程得本次迭代值 $v_c(t_0+T)$；若 $\delta=|v_c'(t_0+T)-v_c(t_0+T)|>\varepsilon$，则用松弛系数 $a\in(0,1)$ 校正并迭代至收敛 [pdf:p7–p8 Sec. 3.2]。

### 精确边界条件
- **已验证范围**：Matlab/Simulink 2022b 离线仿真单台 DFIG 背靠背三相两电平 VSC（50 Hz、690 V AC、1150 V DC、3 MW、3000 Hz）；低电压穿越（LVRT）工况为 $t=0.03\text{ s}$ 交流电压跌落至 70%、$t=0.13\text{ s}$ 清除；固定步长隐式梯形法对比 IE-AVM（100 μs）、对比平均模型（50 μs）与 Simscape Electrical 详细模型（5 μs）[pdf:p8–p9 Sec. 4]。
- **显式前置条件**：忽略亚微秒开关暂态与高频开关谐波 [pdf:p2 Sec. 1]；三相对称平衡 [pdf:p5 Sec. 3.1]；$T_s$ 足够小且调制波载波周期内线性变化 [pdf:p5 Sec. 3.1] [pdf:p7 Sec. 3.2]；受限于校正复杂度，平均仿真周期不应超过 3 个载波周期（$T \le 3T_s$）[pdf:p8 Sec. 3.2]。
- **本文未涵盖或未报告**：未验证多换流器大规模电网（第 4 节仅测单套背靠背 VSC）[pdf:p2 Abstract] [pdf:p8–p9 Sec. 4]；未验证三相不平衡或 MMC 等复杂拓扑 [pdf:p3 Sec. 1]；未报告定量误差指标、运行耗时/加速比、CPU/内存配置、$\varepsilon$ 与 $a$ 取值及迭代次数 [pdf:p7–p9 Sec. 3.2–4]；未涉实时/HIL 测试。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
| 序号与定位 | 数学表达式（按源 PDF 页图核对） | 变量与物理含义 |
|---|---|---|
| 滑动平均 [pdf:p4 Eq. (9)–(10)] | $\langle f \rangle(t) = \frac{1}{T}\int_{t-T}^t f(\tau)d\tau$；$\frac{d}{dt}\langle f \rangle(t) = \langle \frac{d}{dt}f \rangle(t)$ | $T$ 为滑动窗口宽度；算子与微分可交换 |
| 一般平均化方程 [pdf:p5 Eq. (13)–(14)] | $\dot{x} = Ax + \sum_{i=1}^m (B_i x + c_i) k_i + d$；$\frac{d}{dt}\langle x \rangle = A\langle x \rangle + \sum_{i=1}^m (B_i \langle x \rangle + c_i)\alpha_i + d$ | $k=[k_1\cdots k_m]^T$ 为开关向量（$2^m \ge n$），$\alpha_i$ 为占空比 |
| 冲量等效 [pdf:p5 Eq. (15)] | $v_1 \cdot T_1 = v_2 \cdot T_2$（$T_i \le T_s$） | 等面积窄脉冲经惯性环节响应等效 |
| 三相 VSC 与 $dq$ 状态方程 [pdf:p6 Eq. (21)–(24)] | $L\frac{di_k}{dt}+Ri_k = E_{sk}-U_{dc}m_k$，$C\frac{dU_{dc}}{dt} = i_{dc} = \sum_{k=a,b,c} m_k i_k$；$dq$ 形式 $\dot{I}_{br} = A I_{br} - \frac{b}{L}U_{dc} + \frac{1}{L}U_{br}$，$i_{dc} = b^T I_{br}$ | $I_{br}=[i_d, i_q]^T$，$U_{br}=[E_{sd}, E_{sq}]^T$，$b=[m_d, m_q]^T$，$A=\begin{bmatrix}-RL^{-1} & \omega \\ -\omega & -RL^{-1}\end{bmatrix}$ |
| Dommel 等值离散 [pdf:p6 Eq. (26)–(28)] | $\begin{bmatrix}I_{br}(t)\\ i_{dc}(t)\end{bmatrix} = Y_{ne}\begin{bmatrix}U_{br}(t)\\ U_{dc}(t)\end{bmatrix} + \begin{bmatrix}I_{ne}(t-\Delta t)\\ b^T I_{ne}(t-\Delta t)\end{bmatrix}$ | $Y_{11}=(I_4-\frac{A\Delta t}{2})^{-1}\frac{\Delta t}{2L}$，$Y_{12}=Y_{11}^T b$，$Y_{22}=b^T Y_{11}^T b$（注：原稿印刷单位阵为 $I_4$ 且 $Y_{12}$ 无负号） |
| 开关交点与占空比 [pdf:p7 Eq. (30)–(31)] | $t_{k,r}=\frac{NT_s(4k-3-v_c(t_0))}{4N-v_c(t_0+T)+v_c(t_0)}$，$t_{k,f}=\frac{NT_s(4k-1+v_c(t_0))}{v_c(t_0)-v_c(t_0+T)+4N}$；$m(t_0)=\frac{1}{T}\sum_{k=1}^N |t_{k,f}-t_{k,r}|$ | $T=nT_s$（公式中记作 $N$），$v_c$ 为调制波，$t_{k,r}, t_{k,f}$ 为载波交点 |
| 闭环预测与松弛校正 [pdf:p7 Eq. (32)–(33)] | $v_c'(t_0+T) = 2v_c(t_0) - v_c(t_0-T)$；$v_c(t_0+T)\big\|_{\text{next iter}} = a\delta + v_c(t_0+T)\big\|_{\text{this iter}}$ | $\delta = |v_c'(t_0+T)-v_c(t_0+T)| > \varepsilon$，$0 < a < 1$ |

*原稿书写微差中性注记*：`p5` Eq. (19) 印刷为 $U_{NO} = \frac{1}{3}\sum_k U_{kN}$；`p6` Eq. (27)–(28) 矩阵维数记作 $I_4$ 而 Eq. (23) 中 $A$ 为 $2\times 2$ 矩阵；`p7` Eq. (29) 三角载波函数与调制波同用符号 $v_c(t)$，且第二分支多印因子 $f_c$；`p8` Fig. 5 图例将三模型标为 `Benchmark@5us`、`ECEAM@50us`、`ICEAM@100us`，而正文 `p6`、`p9` 对应称其为 detailed model（5 μs）、comparative averaged model（50 μs）与 IE-AVM（100 μs）。

### 实验平台与测试系统参数（Table 1）[pdf:p8–p9 Sec. 4]
- **软件与工况**：Matlab/Simulink 2022b（自建模块/函数实现 IE-AVM；Simscape Electrical 实现详细模型与对比平均模型），统一用固定步长隐式梯形法；DFIG 背靠背 VSC 低电压穿越（LVRT）：$t=0.03\text{ s}$ 电压跌至 70%，$t=0.13\text{ s}$ 清除，总时长 0–0.30 s（局部放大 0.025–0.035 s）[pdf:p8 Fig. 5] [pdf:p9 Sec. 4]。
- **Table 1 参数**：电路参数为额定交流频率 50 Hz、额定交流电压 690 V、开关频率 3000 Hz、滤波电感 0.012 H、交流电阻 0.05 Ω、直流电阻 0.01 Ω、滤波电容 0.01 F；网侧参数为滤波常数 1 ms、有功参考 3 MW、无功参考 0 Mvar、外环 PI（$K_{p1}=0.05, K_{i1}=10$）、内环 PI（$K_{p2}=1, K_{i2}=2$）；转子侧参数为滤波常数 1 ms、额定直流电压 1150 V、外环 PI（$K_{p1}=1, K_{i1}=50$）、内环 PI（$K_{p2}=1, K_{i2}=2$）[pdf:p8 Table 1]。

### 核心量化结果汇总
| 对比模型（正文 / Fig. 5 图例） | 步长 | 求解方法 | 误差指标 | 耗时 / 加速比 | 波形表现（原文定性结论） |
|---|---|---|---|---|---|
| 详细模型 / `Benchmark@5us` [pdf:p8–p9] | 5 μs | 固定步长隐式梯形法 | 基准 | 原文未报告 | 含开关纹波参考轨迹 |
| 对比平均模型 / `ECEAM@50us` [pdf:p8–p9] | 50 μs | 固定步长隐式梯形法 | 原文未报告 | 原文未报告 | Fig. 5 在 $w_r, V_{grid,a}, I_{grid,a}$ 上整体贴近基准 |
| IE-AVM / `ICEAM@100us` [pdf:p8–p9] | 100 μs | 固定步长隐式梯形法 | 原文未报告 | 原文未报告 | 原文称兼顾系统级精度、部分超暂态特征与效率提升 [pdf:p9 Sec. 4] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 印刷页 | 资产与章节 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 封面 | IOP 封面页 | 题名、*J. Phys.: Conf. Ser.* 2774 012037 引用与推荐列表 | 核对出处与版本 |
| [pdf:p2] | 1 | Title / Abstract / Sec. 1 | 作者与单位（清华大学电机系）、摘要、开关模型与平均模型背景 | 核对署名、单位与动机 |
| [pdf:p3] | 2 | Sec. 1–2.1 / Eq. (1)–(5) / Fig. 1 | 有功/无功解耦式、单机无穷大电路（Fig. 1）、$t=0^+$ 约束 | 核对 Fig. 1 拓扑与 $S_2$ |
| [pdf:p4] | 3 | Sec. 2.1–2.2 / Eq. (6)–(11) | 两阶段暂态电压重分布推导、滑动平均算子（文本层 $U(0^+), U_2(0^+)$ 乱码） | 核对推导与乱码还原 |
| [pdf:p5] | 4 | Sec. 2.2–3.1 / Fig. 2 / Eq. (12)–(19) | 三相两电平 VSC（Fig. 2）、一般平均方程、冲量等效与开关函数（文本层 $2^m \ge n$ 乱码） | 核对 Fig. 2 与 Eq. (13)–(19) |
| [pdf:p6] | 5 | Sec. 3.1–3.2 / Eq. (20)–(28) | $abc$/$dq$ 状态方程、梯形法离散与 Dommel 等值 $Y_{ne}, I_{ne}$ | 核对矩阵维数与符号细节 |
| [pdf:p7] | 6 | Sec. 3.2 / Fig. 3 / Eq. (29)–(33) | PWM 调制/载波交点（Fig. 3）、占空比解析式、闭环外推与松弛迭代 | 核对 Fig. 3 交点与迭代式 |
| [pdf:p8] | 7 | Sec. 3.2–4 / Fig. 4–5 / Table 1 | 步长上限（$\le 3$ 载波周期）、背靠背电路（Fig. 4）、LVRT 波形（Fig. 5）、Table 1 | 核对波形、图例差异与参数 |
| [pdf:p9] | 8 | Sec. 4–5 / Ack. / Ref. [1]–[9] | 步长 5/50/100 μs、LVRT 故障设置、结论、NSFC U22B6008 与文献 [1]–[9] | 核对工况设置与资助 |
| [pdf:p10] | 9 | References [9]–[10] | 参考文献 [9] 尾行与 [10] | 查核末条文献 |
