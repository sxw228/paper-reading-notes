# A Hybrid Method of Delay-Free Decoupling for Electromagnetic Transient Simulation of Wind Farms with DC-DC Collection System

**作者**：Bofeng Wang, Jin Xu, Keyou Wang, Pan Wu, Chen Qi, Shiyao Qin
**出处**：2025 4th Asian Conference on Frontiers of Power and Energy (ACFPE)
**年份**：2025
**DOI**：10.1109/acfpe67232.2025.11450960
**Zotero key**：22EUBEF5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含直流串并联汇集与 MMC 并网的新型海上风电场，在电磁暂态（EMT）仿真中面临电力电子宽频动态、机组多且级联显著及聚合降阶损失高频精度与机间交互等难题 [pdf:p1 §I]。有延迟解耦易引入延时并影响动态精度与稳定性；单一无延迟解耦（纯支路或纯节点撕裂）在串并联混合拓扑下会产生过多连接变量、降低并行效率，甚至导致子区导纳矩阵奇异或因开关动作触发重解耦 [pdf:p1–p2 §I]。

### 方法机制
1. **混合无延迟解耦**：MATE、CM、BBDM 均源自 Kron 撕裂法，数学本质为舒尔补消元 [pdf:p3 §III-A]。针对串并联拓扑，将串联支路电流（$i_{u1}, i_{u2}$）与并联端口电压（$v_p$）统一为连接变量，构造带边分块对角（BBD）方程，按“等值收缩—求连接变量—子区并行反解”无延迟推进；仅关注外特性时可省去反解，经节点消去构造低阶子模块导纳列 [pdf:p3–p4 §III-B, Fig. 3–4]。
2. **直流串并联风场多层解耦**：直流汇集侧分两层——第二层对簇内串联 WTGS（交流源 + PWM 整流 + Boost）的串联联络线做支路撕裂，第一层对各并联簇共接的直流母线做节点撕裂 [pdf:p4–p5 §IV-A, Fig. 5–7]；MMC 并网侧主电路不撕裂，仅对每桥臂 $N$ 个串联子模块用 MATE 支路撕裂并归算为戴维南等值（$e_{au1}$ 串等效电阻）代入主电路，不依赖半桥/全桥拓扑推导 [pdf:p5 §IV-B, Fig. 8]。
3. **步进流程**：每步先不计连接变量并行算初值 $V^{(0)}$，自底向上求第二层连接变量并补偿得 $V^{(1)}$，再修正第一层方程、求第一层连接变量并输出当前层结果，保存历史值供下一时步 [pdf:p5 §IV-C, Fig. 9]。

### 精确边界条件
- **已验证范围**：8 台 WTGS 直流串并联风场（$m=2, n=4$）+ 7 电平 MMC（$N=6$）算例；网侧 PQ 控制在 $0.8\text{ s}$、$2\ \mu\text{s}$ 步长下经有功/无功阶跃，在 MATLAB 2024b M 语言串行脚本中与详细模型对比波形与耗时 [pdf:p6 §V]。
- **显式前置条件**：动态元件须先经数值积分化为伴随电路以形成线性 BBD 方程 [pdf:p2 §II-A]；节点撕裂关联阵 $D_k$ 须采用过渡电压比 $\mu$（等值电路为内部电势与压控电压源组合）[pdf:p3 §II-B]；须按串并联结构预划层级边界 [pdf:p4–p5 §IV]。
- **本文未涵盖或未报告**：未报告定量误差指标（仅波形定性对比）[pdf:p6 §V-A]；未披露 $R, L, C$ 参数、开关频率、PWM 策略、开关建模细节与数值积分格式 [pdf:p4–p6 §IV–§V]；未报告 CPU 型号/核数及实测并行加速，并行耗时“约 60 秒”为估算值，未涉足实时硬件部署 [pdf:p6 §V-B]；未测试更大阵列规模或短路、过压、切机等故障工况 [pdf:p6 §V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **MATE 支路撕裂（两区单联络线）** [pdf:p2 §II-A, Eq. (1)–(3)]：
   $$\begin{bmatrix}A_1 & & D_1 \\ & A_2 & D_2 \\ D_1^T & D_2^T & Q\end{bmatrix}\begin{bmatrix}x_1 \\ x_2 \\ i_{u1}\end{bmatrix}=\begin{bmatrix}b_1 \\ b_2 \\ 0\end{bmatrix}$$
   $$i_{u1}=(D^T A^{-1} D - Q)^{-1}(D^T A^{-1} b),\quad x_k=A_k^{-1}b_k-A_k^{-1}D_k i_{u1}\;(k=1,2)$$
   $x_k, b_k, A_k$ 为子区电压、注入电流与导纳阵，$i_{u1}$ 为联络线电流，$D_k$ 含 $+1,-1,0$；原稿称 $Q$ 为联络线导纳 [pdf:p2 §II-A]。
2. **节点撕裂（三区共接 $Y_c$）** [pdf:p3 §II-B, Eq. (4)]：
   $$\begin{bmatrix}A_1 & & & D_1 \\ & A_2 & & D_2 \\ & & A_3 & D_3 \\ D_1^T & D_2^T & D_3^T & 1\end{bmatrix}\begin{bmatrix}x_1 \\ x_2 \\ x_3 \\ v_c\end{bmatrix}=\begin{bmatrix}b_1 \\ b_2 \\ b_3 \\ i_c\end{bmatrix}$$
   $v_c, i_c$ 为联络节点电压与历史电流，$D_k$ 由过渡电压比 $\mu$ 构成，求解形式同 Eq. (2)–(3) [pdf:p3 §II-B]。混合解耦将连接变量合为 $[i_{u1}, i_{u2}, v_p]^T$、右端对应 $[0, 0, i_h]^T$ [pdf:p4 Fig. 4]。

### 实验配置
- **系统与软件**：Fig. 5 拓扑，$m=2, n=4$（8 台 WTGS）+ $N=6$（7 电平 MMC）；MATLAB 2024b M 语言串行实现混合解耦、单一撕裂及详细对照模型 [pdf:p6 §V, §V-B]。
- **时步与工况**：时长 $0.8\text{ s}$、步长 $2\ \mu\text{s}$；直流输入 $2500\text{ V}$，网侧交流幅值 $1000\text{ V}$；PQ 控制初值 $P_{\text{ref}}=6\times10^4\text{ W}, Q_{\text{ref}}=0\text{ Var}$，$t=0.4\text{ s}$ 阶跃至 $P_{\text{ref}}=4.5\times10^4\text{ W}$，$t=0.6\text{ s}$ 阶跃至 $Q_{\text{ref}}=1\times10^4\text{ Var}$ [pdf:p6 §V]。

### 核心量化表

**表 A：四风机拓扑（Fig. 3）连接变量数** [pdf:p4 Table I]

| 方法 | Pure Branch Tearing | Pure Node Tearing | Hybrid Tearing |
| :--- | :---: | :---: | :---: |
| Connected Variables | 4 | 4 | 3 |

**表 B：8 风机 + 7 电平 MMC（$0.8\text{ s}, 2\ \mu\text{s}$）MATLAB 串行耗时（s）** [pdf:p6 Table II, §V-B]

| 方法 | DC transmission | MMC grid connection | Total | 加速比 |
| :--- | :---: | :---: | :---: | :---: |
| Detailed Model | `\` | `\` | 273.78 | 基准 |
| Branch tearing | 40.71 | 175.73 | 216.44 | 原文未报告 |
| Node tearing | 50.63 | 143.24 | 193.87 | 原文未报告 |
| Decoupling Model (hybrid) | 32.84 | 98.95 | 150.13 | 1.82（原文报告） |
| 混合法 CPU 并行估算 | 原文未单列 | 原文未单列 | 约 60（估算） | 原文未报告 |

### 原稿口径微差注记
1. **$m, n$ 定义互换**：正文称 $n$ 并联簇、每簇 $m$ 级串联 [pdf:p4 §IV-A]，但 Fig. 5 与 Fig. 7 将 `WTGS1..WTGS.n` 串联于单簇内、并联 `Cluster1..Cluster.m` [pdf:p4 Fig. 5]、[pdf:p5 Fig. 7]。
2. **Table I 缺项**：正文称 Table I 含连接变量数与单模块节点数，实际仅列连接变量数 [pdf:p4 §III-B, Table I]。
3. **Table II 加和差额**：纯支路/纯节点两分项和等于 Total，混合法分项和为 $131.79\text{ s}$、Total 为 $150.13\text{ s}$（差 $18.34\text{ s}$，原文未说明）[pdf:p6 Table II]。
4. **Fig. 10–13 排版差异**：正文称各图上半为详细模型、下半为混合解耦，实图均为单轴蓝红双线叠画 [pdf:p6 §V-A, Fig. 10–13]。
5. **排印细节**：Fig. 9 蓝框内两连续框同印 `Calculate the first layer of contact variables` [pdf:p5 Fig. 9]；Fig. 7 第二层右端末项印 `b12` [pdf:p5 Fig. 7]；文献 [24] 与 [23] 重复（正文 p2 引 [24] 指 Dinavahi 的 LDE），[8] 与 [26] 同篇 [pdf:p2 §I]、[pdf:p7 References]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产编号 | 展示内容摘要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 元数据、Abstract、§I | 题名、6 作者与单位、2025 ACFPE 边栏/DOI、海上风电数据及 EMT 挑战 | 核对题名、作者、出处与背景 |
| [pdf:p2] | §I（续）、§II-A、Fig. 1、Eq. (1)–(3) | 无延迟解耦综述、两区联络线（Fig. 1）、MATE 方程与反解 Eq. (1)–(3) | 核对 Eq. (1)–(3) 排版与符号 |
| [pdf:p3] | §II-B、Fig. 2、Eq. (4)、§III、Fig. 3 | 三区共接 $Y_c$（Fig. 2）、节点撕裂 Eq. (4) 与 $\mu$、舒尔补、四风机图（Fig. 3） | 核对 Eq. (4) 右下角 `1` 与 Fig. 3 |
| [pdf:p4] | §III-B、Fig. 4、Table I、§IV-A、Fig. 5 | 混合 BBD（Fig. 4）、连接变量表（Table I）、直流串并联 + MMC 拓扑（Fig. 5） | 核对混合 BBD 与 Fig. 5 的 $m, n$ |
| [pdf:p5] | Fig. 6–9、§IV-A（续）、§IV-B–C | 单级 WTGS（Fig. 6）、双层 BBD（Fig. 7）、MMC 桥臂等值（Fig. 8）、流程图（Fig. 9） | 核对 WTGS 电路、分层与 Fig. 9 |
| [pdf:p6] | §V、Fig. 10–13、Table II | 8 风机 + 7 电平 MMC 工况、电压/电流局部波形（$0.38\text{–}0.42\text{ s}$）、功率波形与耗时表 | 核查 Fig. 11 尖峰微差、叠画与 Table II |
| [pdf:p7] | §VI、Acknowledgement、References [1]–[26] | 结论、国网项目号（52060025001J-012-ZN）及 26 条参考文献 | 查证引用谱系与条目重复 |
