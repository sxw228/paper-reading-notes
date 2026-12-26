# Real-Time Simulation of an Asymmetrical Phase-Domain Synchronous Machine on FPGA

**作者**：Luc-André Grégoire, Jeremy Vian, Sébastien Cense, Jean Bélanger
**出处**：IEEE PEDS 2017 (Honolulu, USA, 12–15 December 2017), pp. 659–664
**年份**：2017
**DOI**：10.1109/peds.2017.8289228
**Zotero key**：CKBM45QD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统 FPGA 同步电机模型多假设三相对称并略去零序，在 dq 域常参数求解；有限元 dq0 模型受限于查表存储；微处理器相域仿真受限于步长与精度 [pdf:p1]。面对航空不对称负载或绕组内部故障，三相参数不对称使经典 dq 模型失效且难以反映相间互感与中性线电流 [pdf:p1] [pdf:p4]。本文提出亚微秒步长 FPGA 不对称相域模型及免求逆离散化方法 [pdf:p1–p2]。

### 方法机制
1. **相域建模**：沿用 [4] 电路法建立定子 Y 接三相（中性点 $n$）与转子励磁 $(L_f,R_f)$、d/q 阻尼 $(L_D,R_D,L_Q,R_Q)$ 全互感方程 [pdf:p1–p2]；经正交功率不变 Park 矩阵 $T$ 化为磁链状态方程，分离 $Z_1$、$\omega Z_2$ 与随 $\theta$ 变化的 $L_{eq}$（不对称时三者均可随 $\theta$ 更新） [pdf:p2]。
2. **免求逆 FE2 离散化**：为在 < 200 ns 内离散化时变 $A,B$，用二阶前向欧拉（FE2）并将 $A_d$ 代入 $B_d$ 消去 $A^{-1}$，仅含乘加以便 FPGA 并行计算（后向欧拉 BE 需逆 $A$ 不适用），且局部截断误差（LTE）阶次优于 FE1 与 BE1 [pdf:p2]。
3. **多速率与 DP6 流水线**：CPU 以 20 μs 更新 $R_1,R_2,L_{eq}^{-1}$ [pdf:p2–p3]；FPGA 按专用处理器（ASP）架构以乘加树构建点积流水线（DP4 演示，求解器含 4 组 DP6，延迟 200 ns），并行求解 FE2、$\lambda_{(n+1)}$ 与 $i_{(n+1)}$ [pdf:p2–p3]。最小步长与延迟 200 ns，仿真取 500 ns 抑累积误差 [pdf:p3]。

### 精确边界条件
- **已验证范围**：1300 MVA / 25 kV / 60 Hz 同步发电机，对比 500 ns FPGA + 20 μs CPU 与 SimPowerSystems 变步长基线，含平衡/不平衡负载、开相及 25% 绕组内部短路（短路仅有所提模型） [pdf:p3–p6]。
- **显式前置条件**：发电机模式，励磁电压与转速恒定；多速率稳定性按 [9] 验证 [pdf:p3]；25% 短路将故障相自感、关联互感及电阻乘 0.75 [pdf:p5]。
- **未涵盖或未报告**：未报 FPGA 型号、主频、定点/浮点格式、LUT/FF/DSP/BRAM 资源、功耗、CPU 型号与通信延迟 [pdf:p2–p3]；无实物电机或 HIL 实测（列为未来工作） [pdf:p6]；未含磁饱和与机械方程，且未报励磁电压/转速值、不平衡负载改变量、缓冲器参数及 200 ns/500 ns、FE2/FE1/BE1 对比数据 [pdf:p2–p5]。
- **原稿微差**：（1）参数阵在 [pdf:p2 Eq. (3)] 记作 $Z_1,Z_2$，在 [pdf:p2 Eq. (4)] 后及 [pdf:p3 Fig. 3] 记作 $R_1,R_2$；（2）[pdf:p1] 引言偶现 neutral of the rotor，下段与 [pdf:p2 Fig. 1] 实为定子中性点 $n$；（3）[pdf:p1 Eq. (2)] 正文误将 $L_{rr}$ 印作 Lss，[pdf:p3 Table I] 下标重复 bf, bD, bQ（缺 cf, cD, cQ）；（4）[pdf:p3 Fig. 3] 误复用 Fig. 1 图注，[pdf:p5 Fig. 12] 误复用 Fig. 10 图注（实为开相稳态电流）。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **相域方程** [pdf:p1 Eq. (1)–(2)]：$[V_{abc};V_{fDQ}]-[v_n;0]=-\mathrm{diag}(R_{abc},R_{fDQ})[i_{abc};i_{fDQ}]-\frac{d}{dt}[\lambda_{abc};\lambda_{fDQ}]$，$[\lambda_{abc};\lambda_{fDQ}]=[L_{ss},L_{sr};L_{rs},L_{rr}][i_{abc};i_{fDQ}]$ [pdf:p1]。
- **状态空间与 Park 阵** [pdf:p2 Eq. (3)–(4)]：$\dot{\lambda}=A\lambda+BV_{abcfDQ}$，$A=-(Z_1+\omega Z_2)L_{eq}^{-1}$，$B=-T$，$T=\mathrm{diag}(P,I)=T'$（原稿记法）；$P$ 为 $\sqrt{2/3}$ 正交阵，三行对应 $\cos(\theta-k\frac{2\pi}{3})$、$\sin(\theta-k\frac{2\pi}{3})$、$\sqrt{2}/2$（$k=0,1,2$） [pdf:p2]。
- **FE2 与 LTE** [pdf:p2 Eq. (5)–(10)]：$A_d=I+AT+(AT)^2/2$，$B_d=A^{-1}(I-A_d)B\Rightarrow(IT+AT^2/2)B$（原稿 Eq. (6) 印作 $I-A_d$、Eq. (7) 取正号，并列照录；$T$ 复用为步长）；$LTE_{FE1}=\frac{1}{2}T^2\ddot{x}_{FE}+O(T^3)$，$LTE_{FE2}=\frac{1}{6}T^3\dddot{x}_{FE}+O(T^4)$，$LTE_{BE1}=-\frac{1}{2}T^2\ddot{x}_{BE}+O(T^3)$ [pdf:p2]。

### 实验配置与基线
- **Proposed vs. Ref**：Proposed 为 FPGA 500 ns（DP6 与最小步长/延迟 200 ns）+ CPU 20 μs；Ref 为 Simulink 变步长 + SimPowerSystems 四线制电机（控压源加定子阻抗，无相间互感；开相串开关与缓冲器并分测 $V_{motor},V_{breaker}$） [pdf:p3] [pdf:p5]。
- **Table I（括号为 pu）** [pdf:p3]：1300 MVA/25 kV/60 Hz(1)；Ra,b,c=2 mΩ(0.0042)，La,b,c=2 mH(1.5683)，Rf=58 mΩ(0.1206)，Lf=35.5 mH(27.837)，RD=6.2 mΩ(0.0130)，LD=2.1 mH(1.6488)，RQ=7.4 mΩ(0.0153)，LQ=1.2 mH(0.9542)；定子互感 666.7 μH(0.5228)，LfD,Df=7.87 mH(6.1712)，定转子互感 8.7 mH(6.7834)，RLoad=600 mΩ(0.8)；余互感为 0。

### 核心量化表

| 维度 / 工况 | 设定与基线 | 原文报告的核心结果与现象 | 定位 |
|---|---|---|---|
| 时序与多速率 | DP6 + CPU | 离散化 <200 ns；DP6 与最小步长/延迟 200 ns；实测 500 ns / 20 μs | [pdf:p2–p3] |
| 硬件与资源 | FPGA 器件 | 原文未报告（型号、主频、资源与位宽均未单列） | [pdf:p2–p3] |
| 平衡负载 | 0.8 pu（vs. Ref） | 相电流电压重合，相对误差远低于 0.5%（误差图纵轴上限 0.3%） | [pdf:p3–p4] |
| 不平衡负载 | 突变及 2 s 稳态 | Ref 仅单相变、稳态电压未变；Proposed 三相耦合、中性线电流骤增，2 s 稳态降至 0.8 pu | [pdf:p4–p5] |
| 单相开相 | 一相断路（vs. Ref） | 正文报电流误差达 10%（Fig. 11 b 20 ms 尖峰近 20%、后续约 10%）；稳态余两相增 15%–20% | [pdf:p5] |
| 匝间短路 | 单相 25%（×0.75） | Ref 无法仿真；Proposed 示短路相电流电压降低、余两相不变、现中性线环流与谐波变化 | [pdf:p5–p6] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 原文定位与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 元数据、Abstract、Intro、Sec. A、Eq. (1)–(2) | 题名、OPAL-RT 作者与 PEDS 2017 出处；背景；相域电压与磁链方程 | 核实出处与 Eq. (1)–(2) 原版符号（文本层乱码） |
| [pdf:p2] | Fig. 1、Eq. (3)–(10)、Sec. A | 相域电路（中性点 $n$ 与 $f/D/Q$）；状态方程、Park 阵、FE2 与 LTE；ASP/DP4 | 核查 Eq. (3)–(10)、$Z_1/Z_2$ 与 $R_1/R_2$ 切换及 Eq. (6)–(7) 微差 |
| [pdf:p3] | Fig. 2–4、Table I、Sim. Results | DP4 时序；DP6 框图；1300 MVA 参数表；平衡负载电流与误差 | 核对 Fig. 3 求解流（图注错印）、Table I $\Omega$ 单位与下标笔误 |
| [pdf:p4] | Fig. 5–8 | 平衡负载相电压与误差；不平衡负载三相/中性线电流、暂态与 2 s 稳态电压 | 直看不平衡负载相间互感引起的电压再平衡与中性线电流 |
| [pdf:p5] | Sec. B、Fig. 9–12、Sec. C 起始 | 开相接线及 $V_{motor}/V_{breaker}$；开相电流/误差与稳态电流；25% 短路设定 | 核实 Fig. 11 b 尖峰与正文 10% 口径差及 Fig. 12 错印图注 |
| [pdf:p6] | Sec. C 续、Fig. 13、Conclusion、Refs [1]–[9] | 25% 短路电流与电压波形；总结与实物实验未来工作；参考文献 | 直看内部短路谐波与中性线环流，核实无实物实验边界 |
