# FPGA-Based Real-Time EMTP

**作者**：Yuan Chen, Venkata Dinavahi
**出处**：IEEE Transactions on Power Delivery, Vol. 24, No. 2, pp. 892–902, Apr. 2009（在线首刊 2008-05-12）
**年份**：2009
**DOI**：10.1109/tpwrd.2008.923392
**Zotero key**：HZWN86RV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大型输电网电磁暂态实时仿真中，多 GPP/DSP 或 PC 集群受核间通信延迟制约，FDNE 调参耗时且内部不可观测 [pdf:p1]。本文在单 FPGA 上实现含频变输电线（FDLM）与 ATP 输入的浮点实时 EMTP [pdf:p1–p2]。

### 方法机制
1. **混合数值**：存储及加减乘用 46 位浮点（1+11+34 位）；卷积与矩阵乘累加转 140 位定点 `40.100`，累加后再转回浮点 [pdf:p3]。
2. **两级并行**：8 个独立单元（FDLM/PElement/Source/Switch/FormInode/Matrix/MainControl/Interface）[pdf:p3 Fig. 5]；FDLM 内部并行算首末端与三相模态，单模态递推卷积采 32 拍流水（clock 0–31）配双端口 RAM [pdf:p5 Fig. 7]。
3. **建模与求解**：Marti 频变线经实 Clarke 解耦为 $\alpha/\beta/0$ 模，有理拟合 $Z_c$、$A_1$ 后递推卷积 [pdf:p4–p5]；梯形法离散 $R/L/C$ 及组合支路 $RL/RC/LC/RLC$ 以减节点 [pdf:p5]；工频电源用 1 μs 步距单周期（16.66 ms）余弦 LUT [pdf:p6]；时间控制理想开关（0/∞），全组合 $Y_{AA}^{-1}$ 离线预存，Matrix 直接矩阵乘求解并作 Clarke 反变换 [pdf:p6]。
4. **流程与输入**：每步依次走 Stage 1（并行算电源、FDLM 卷积、取历史电流、查开关并聚 $I_A$；Fig. 9 另标 Matrix 算 $Y_{AB}V_B$）、Stage 2（求 $V_A$）、Stage 3（更新历史项；Fig. 9 另标 Matrix 算输出与 Clarke 变换），步末判超时 [pdf:p6–p7 Fig. 9]。ATPDraw 产 ATP 文件，MATLAB `iniFPGA`（`readATP` 读 `branch`/`source`/`switch`/`output` 卡并化简串联节点）输出 ASCII，经 RS232/HyperTerminal 写入启动 [pdf:p7–p8]。

### 精确边界条件
- **已验证**：单 EP1S80（80 MHz）跑 16 节点 15 线网，步长 12 μs（实耗 11.213 μs），16-bit DAC 示波器对照 12 μs ATP 验证投切电容与三相接地 [pdf:p7–p10]。
- **前置条件**：对称完全换位三相线 [pdf:p4–p5]；时间控制理想开关且全组合 $Y_{AA}^{-1}$ 预存 [pdf:p6]；电源 LUT 固定 60 Hz [pdf:p6]；首步超时须按 1 μs 增步长并重生成数据 [pdf:p8]。
- **未涵盖/未报告**：无非线性元件、详细电机动态（机变仅戴维南等效）、电力电子或电气量触发开关 [pdf:p4–p6] [pdf:p8]；未报告定量误差（仅波形目视对照，未给 4096 点 RAM 残差）[pdf:p7–p10]；未报告最高主频、功耗、最大开关组合数、Table V 基准电压及大地电阻率 [pdf:p6–p10]；50 μs 跑 60 线/16 机/32 负载为裕度推算，未实测 [pdf:p8]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **46 位浮点** [pdf:p3 Eq. (2)]：$v=(-1)^s 2^{e-1023}(1.m)$，约 $10^{-308}$–$10^{308}$。
- **FDLM 递推卷积** [pdf:p4 Eq. (3a)–(12)]：$Z_c=\sqrt{(R+j\omega L)/(G+j\omega C)}$，$A_1=e^{-\gamma\ell}$，$B_s=A_1 F_r$；$N_p$ 阶拟合得 $b_s(t)=\sum_{i=1}^{N_p}[M_i b_{si}(t-\Delta t)+P_i f_r(t-\tau)+Q_i f_r(t-\tau-\Delta t)]$（$b_r$ 对称），$f_{s,r}=2v_{s,r}-b_{s,r}$。
- **Clarke 与无源递推** [pdf:p5 Eq. (13)–(15)]：$T=\frac{1}{\sqrt{3}}[1,\sqrt{2},0;1,-1/\sqrt{2},\sqrt{3}/\sqrt{2};1,-1/\sqrt{2},-\sqrt{3}/\sqrt{2}]$；$R/L/C/RL/RC$ 为 $I_h(t-\Delta t)=P_1 I_h(t-2\Delta t)+P_2 v(t-\Delta t)$，$LC/RLC$ 为 $I_h=(V_{h,L}+V_{h,C})/R_{eq}$。
- **分块节点解** [pdf:p6 Eq. (16)–(20)]：$I_A=I_{AT}+I_{AP}+I_{AS}$，$V_A=Y_{AA}^{-1}(I_A-Y_{AB}V_B)$。

### 实验配置
Stratix S80 板（EP1S80：79,040 LEs、7,427,520 RAM bits、176 个 9×9 DSP、80 MHz/12.5 ns）；40-pin 外接 16 通道 AD5545 16-bit DAC，转 `40.100` 定点后按键选 16 位滑动窗口缩放，另可存开关后 4096 点浮点至 RAM 供 MATLAB 绘图 [pdf:p6–p7]。算例含 15 频变线（10–400 km，$Z_c$ 阶 11–12、$A_1$ 阶 12–30，复用单 FDLM；Drake 导线高 15/24 m、间距 6 m，双 3/8" 避雷线高 30 m）、4 机 4 变、8 负载、$C_1=5$ μF、$C_2=20$ μF；基线 12 μs ATP [pdf:p8] [pdf:p10]。

### 核心量化表

**EP1S80 资源（Table I）** [pdf:p7 Table I]

|单元|LEs|DSP|RAM bits|
|---|---|---|---|
|FDLM|37,245 (47.1%)|96 (54.5%)|733,632 (9.8%)|
|PElement|10,909 (13.8%)|40 (22.7%)|64,896 (0.87%)|
|Source|2,231 (2.8%)|16 (9.0%)|162,278 (2.18%)|
|Switch|366 (0.4%)|0|768 (0.01%)|
|FormInode|6,725 (8.5%)|0|8,767 (0.12%)|
|Matrix|11,863 (15.1%)|16 (9.0%)|40,256 (0.54%)|
|MainControl|163 (0.2%)|0|0|
|Interface|2,100 (2.6%)|0|1,130,496 (15.2%)|
|**Total**|**71,602 (90.5%)**|**168 (95.2%)**|**2,141,093 (28.8%)**|

**时序与暂态实测** [pdf:p8–p10]

|项|原文数值与口径|定位|
|---|---|---|
|单步耗时|Stage 1/2/3/Total：5.500/3.375/2.338/11.213 μs|[pdf:p8 Table II]|
|步长/外推|实测 12 μs（960 周期）；外推 50 μs 跑 60 线/16 机/32 负载（未实测）|[pdf:p8]|
|投 $C_1$（0.05 s）|Bus 12 $v_a$ 110→~0 kV；$i_b=-1.5$ kA@0.05 s、$i_a=+1.3$ kA@0.053 s，约 1 周期；10 ms、58 kV、0.44 kA/div|[pdf:p8–p9]|
|Bus 2 接地（2 Ω）|Bus 12 峰值 180→60 kV，高频电流约 2 周期；10 ms、58 kV、0.22 kA/div|[pdf:p8–p10]|
|定量误差|原文未报告（仅波形目视对照）|[pdf:p8–p10]|

- **口径微差**：① 页眉 2009，脚注首刊 2008-05-12 且版权 `© 2008` [pdf:p1]；② Table I 汇总 DSP 95.2% 为分项截断和（168/176=95.45%）；正文称 Matrix 次席仅指 LE，DSP 次席 PElement（40）、RAM 首席 Interface（15.2%）[pdf:p7]；③ Sec. III-H 正文未在 Stage 1/3 提 Matrix，Fig. 9 绘出其 $Y_{AB}V_B$ 与输出/Clarke 变换 [pdf:p6–p7]。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|摘要|直看场景|
|---|---|---|---|
|[pdf:p1]|Title, Sec. I|原题、2009 卷期/2008 首刊、DOI；多核/FDNE 局限及 12 μs 摘要|查元数据与动机|
|[pdf:p2]|Sec. I–II, Fig. 1–2|FPGA 架构、4-LUT（1）与 4 路 18×18 DSP（2）|查硬件基元|
|[pdf:p3]|Sec. III-A–B, Eq. (1)–(2), Fig. 3–5|4 级卷积（3）；46 位浮点（4）、`40.100` 累加；8 单元框图（5）|查位宽与架构|
|[pdf:p4]|Sec. III-C, Eq. (3a)–(12), Fig. 6|Marti 频变线、戴维南等效（6）及递推卷积 Eq. (11)–(12)|查 FDLM 式（空白）|
|[pdf:p5]|Sec. III-C–D, Eq. (13)–(15), Fig. 7–8|Clarke 矩阵；32 拍卷积流水（7）；诺顿等效（8）与 Eq. (14)–(15)|查时序与无源式|
|[pdf:p6]|Sec. III-E–I, Eq. (16)–(20)|余弦 LUT、时间开关与预存 $Y_{AA}^{-1}$；分块解；AD5545|查求解与预存前提|
|[pdf:p7]|Sec. IV-A–B, Fig. 9–10, Table I|三阶段流程图（9）；S80 照（10）；资源表（I）；`iniFPGA`|查资源表（空白）|
|[pdf:p8]|Sec. IV-C–VI, Fig. 11, Table II|16 节点 15 线单线图（11）；耗时表（II）；工况值与外推|查拓扑与耗时（空白）|
|[pdf:p9]|Sec. VI, Fig. 12–17|工况一电压/电流（12–15）与工况二电压（16–17）波形对比|查示波器波形刻度|
|[pdf:p10]|App., Fig. 18–20, Table III–V|工况二电流（18–19）；线（III）、负载（IV）、机变（V）、杆塔（20）|查全网参数（空白）|
|[pdf:p11]|Refs [5]–[16], Bio.|参考文献 [5]–[16] 与作者简介照片|追查 Marti/集群引文|
