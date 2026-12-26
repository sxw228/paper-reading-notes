# Data-Light Physics-Informed Modeling for the Modulation Optimization of a Dual-Active-Bridge Converter

**作者**：Xinze Li, Fanfan Lin, Xin Zhang, Hao Ma, and Frede Blaabjerg
**出处**：IEEE Transactions on Power Electronics, Vol. 39, No. 7 (July 2024)
**年份**：2024
**DOI**：10.1109/tpel.2024.3378184
**Zotero key**：CS6KJKT3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：电力电子调制优化需高频时域评估。知识驱动法（分段/谐波）受高阶非线性与寄生噪声影响易失配；纯数据法耗数据且黑盒；物理损失型 PINN 存在高维难扩展、软约束致物理偏离及新工况须重训（无随调随测 on-call 能力）三项瓶颈 [pdf:p1–p2 Fig. 1]。
- **方法机制**：两阶段调制优化框架——
  1. **PA-RNN 时域建模** [pdf:p4 Fig. 5]：① 辅助知识模块编码开关函数（Buck s(t) 或 DAB s_pri/s_sec），输入调制参数与工况 (P_L,V_1,V_2) 输出激励 u(t)，DAB 用 `sympy.nsolve` 反解外移相 D_0 [pdf:p6–p8]；② 物理嵌入 RNN 核用前向欧拉法将状态空间方程展开为递归神经元，硬嵌入电路参数 θ 与初值 x(t_0)，Buck 加 ReLU 强制 DCM i_L≥0 [pdf:p4–p6 Fig. 6, Fig. 8]；③ 残差并联 LN-GRU 核补偿未建模过冲、偏斜与实测波动 [pdf:p4–p5 Fig. 7]；④ 支持零数据无监督（直配名义 θ）与少样本半监督（仅 MSE 联合调 θ 与 {w,b}，无物理/边界罚项），存储单周期波形直接算电流峰峰值 i_pp 与全管 ZVS [pdf:p3 Fig. 3]、[pdf:p5 Eq. (4)]、[pdf:p8 Fig. 11]。
  2. **PSO-SAVL 离线寻优** [pdf:p9 Fig. 12]：状态自适应速度限幅粒子群高频调用 PA-RNN 推理，以最小 i_pp 为目标、12 管全 ZVS 为罚函数约束，离线搜寻最优 (D_1*,D_2*) 及 5-DOF 占空比 (φ_1*,φ_2*) [pdf:p9–p10]。
- **精确边界条件**：
  - **已验证范围**：Buck（PLECS）：PWM、28 V→[2,12] V、50 W、20 kHz，CCM/DCM [pdf:p6]；多电平 NPC-H 桥 DAB（1 kW 样机+算法对照）：TPS、V_1=200 V、V_2∈[80,120] V、P_L∈[100,1000] W、20 kHz，含 1000 硬件序列 6 基线×3 档数据量对比、稳态/阶跃动态/SPS-DPS-TPS 实测及 600 W 邻域网格最优性；另含单点 5-DOF（80 V, 200 W）与单点反向功率/变 V_1（-500 W, 220 V→120 V）仿真 [pdf:p7]、[pdf:p10–p14]。
  - **显式前置条件**：已知电路状态方程与开关函数；DAB 须数值求解 D_0 [pdf:p7–p8]；步长 Δt≤ρ/(2f_s) [pdf:p8 Eq. (11)]；训练与 PSO 寻优均离线 [pdf:p9]；ZVS 按开关时刻电流极性判定 [pdf:p3 Fig. 3]。
  - **未涵盖或未报告**：无在线训练、FPGA/GPU 部署实测及磁热耦合（列为未来工作）[pdf:p8]、[pdf:p15]；5-DOF 与反向功率/变 V_1 无硬件实测 [pdf:p10]、[pdf:p12]；Table II 未单列副边 Q_1–Q_4 型号；未报告离线训练耗时、PSO 单工况总耗时及 400 ns 死区在物理方程中的显式建模 [pdf:p7–p9]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **公式**：状态空间与前向欧拉 dx/dt=g(u;θ)x+h(u;θ)、x(t+Δt)=x(t)+φΔt [pdf:p4 Eq. (1)–(3)]；半监督 MSE L(θ;w,b)=(1/(N_D N_t))Σ_jΣ_k||i*_{L,j}(t_k)-î_{L,j}(t_k)||² [pdf:p5 Eq. (4)]；Buck L di_L/dt=s(t)V_in-V_o (i_L>0) 或 0 (i_L≤0) [pdf:p6 Eq. (5)]；DAB s_pri(sec)∈{1,-1,0}、v_p(s)=s_pri(sec)V_1(2)、`sympy.nsolve` 解积分式 (9) 得 D_0、di_L/dt=-(R_L/L_k)i_L+(v_p-n v_s)/L_k、Δt≤ρ/(2f_s) [pdf:p8 Eq. (6)–(11)]；寻优 min i_pp s.t. n_ZVS=12，obj_j=i_pp+max(12-n_ZVS,0)·λ_ZVS [pdf:p9 Eq. (12)–(13)]。
- **配置**：Case 1 Buck（PLECS）[pdf:p6 Table I]：28 V→[2,12] V，50 W，20 kHz，L=50 μH，C=1 mF，1000 波形（10/90/900）。Case 2 DAB（1 kW）[pdf:p7 Table II, Fig. 10]：200 V→[80,120] V，20 kHz，n=2，L_k=157 μH，R_L=1.2 mΩ；原边 S_1,4,5,8=UF3C065030K4S，S_2,3,6,7=IKW40N65ES5，二极管 APT30DQ60BG，死区 400 ns（Q_1–Q_4 未单列）；dSPACE 1202、LeCroy 8058HD（8 ns/点）、WT3000。超参 [pdf:p8–p9 Table III–IV]：前向欧拉（ρ=0.01, Δt=250 ns），1 层 48 单元 LN-GRU，Adam（lr=1e-3, L2=1e-3）；PSO-SAVL 10 粒子、50 迭代、ω:0.9→0.4、λ_ZVS=1000、c_1=c_2=2.05；CPU 为 Ryzen 5 5600H/16 GB/Win11 [pdf:p12]。

### 核心量化表

**表 1：Case 2 验证集 i_L 建模 MAE（10 次重复，均值±标准差，A）** [pdf:p11 Table V–VI]

| 算法 | Size 1 (10,90,900) | Size 2 (50,90,860) | Size 3 (100,90,810) |
|---|---:|---:|---:|
| Piecewise | 0.311 ± 0 | 0.311 ± 0 | 0.311 ± 0 |
| SVR | 2.286 ± 0 | 2.052 ± 0 | 1.991 ± 2.43E-16 |
| LSTM | 1.560 ± 9.53E-2 | 1.340 ± 5.62E-2 | 1.193 ± 9.85E-2 |
| TCN | 1.371 ± 3.56E-1 | 0.726 ± 6.11E-2 | 0.511 ± 7.22E-2 |
| LN-GRU only | 1.257 ± 1.17E-1 | 0.991 ± 1.22E-1 | 0.527 ± 8.59E-2 |
| SOTA PINN | 0.310 ± 1.30E-2 | 0.259 ± 1.07E-2 | 0.234 ± 7.30E-3 |
| **PA-RNN** | **0.160 ± 4.05E-3** | **0.145 ± 3.58E-3** | **0.132 ± 3.26E-3** |

**表 2：新工况 CPU 耗时与两算例核心量化结果** [pdf:p6]、[pdf:p10]、[pdf:p12–p14]

| 评估项 | 条件 / 对照 | 核心量化结果 | 证据页 |
|---|---|---|---|
| CPU 单次耗时 | PINN vs. PA-RNN | PINN 14.16 s 重训+10.2 ms 推理(NO)；PA-RNN **5.69 ms** 仅推理(YES) | [pdf:p12 Table VII] |
| Buck 仿真 | CCM / DCM | CCM(D=0.351,9.8 V) R²=99.89%；DCM(D=0.215,6 V) R²=99.88% | [pdf:p6 Fig. 9] |
| 5-DOF 仿真 | 80 V, 200 W | (D_1*,D_2*)=(0.632,0.856),(φ_1*,φ_2*)=(35.6%,42.8%), R²=99.72%, i_pp=6.64 A(较 TPS 7.1 A 降 0.46 A), 12 管 ZVS | [pdf:p10 Fig. 16] |
| 硬件 80 V | 100–1000 W | 最优 TPS 全段 12 管 ZVS(SPS 8 管/DPS 8–10 管)；100 W 降 i_pp 1.76 A、η 升>4.5%；峰值 η=97.03% | [pdf:p13–p14 Fig. 24] |
| 硬件 100 V | 100–1000 W | 最优 TPS 等效 SPS，全段 12 管 ZVS；200 W 峰值 η=98.21% | [pdf:p13–p14 Fig. 25] |
| 硬件 120 V | 100–1000 W | 最优 TPS 全段 12 管 ZVS(SPS/DPS 100–800 W 仅 4 管)；100 W 降 i_pp 2.94 A、η 升 5.82%；300 W 峰值 η=97.51% | [pdf:p13–p14 Fig. 26] |

> **原稿微差注记**：① 1000 条硬件序列划分：[pdf:p7] 记 10(1%)/100(10%)/900(90%)（和 1010），[pdf:p11] Table VI 记 `(10,90,900)`（和 1000）；② 5-DOF 较 TPS 降 0.46 A，[pdf:p10] 记降 6.93%（按 0.46/6.64，按 0.46/7.1 为 6.48%）；③ 印制细节：Fig. 2 印作 `TSP modulator` [pdf:p3]，正文 N_T 与 Eq. (4) N_t [pdf:p5]，Fig. 11/12 求 D_0 标 `(4)&(5)`（实为 Eq. (8)–(9)）[pdf:p8–p9]，Eq. (9) 首项印作 Tri(T-D_0T_s) [pdf:p8]；④ Table I–VII 均为图片表（文本层无内容），数据均经高清页图目视提取。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容摘要 | 建议直看场景 |
|:---:|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | 题名、作者、出版信息、摘要与研究背景 | 核对元数据与引言 |
| [pdf:p2] | Fig. 1、Sec. I 贡献 | 三类建模范式挑战图；三项贡献 | 复核现有 PINN 缺陷 |
| [pdf:p3] | Fig. 2–4、Sec. II | NPC-H 桥电路/控图；TPS 时序与 ZVS 表；PLECS 波形 | 查主拓扑与 ZVS 判据 |
| [pdf:p4] | Fig. 5、Eq. (1)–(3) | PA-RNN 三模块架构；状态空间与前向欧拉 | 核对架构与残差接口 |
| [pdf:p5] | Fig. 6–7、Eq. (4) | 前向欧拉 RNN 核；LN-GRU 结构；MSE 损失 | 核对 RNN/LN-GRU 内部 |
| [pdf:p6] | Fig. 8–9、Table I、Eq. (5) | Buck 机理与 PA-RNN；Case 1 参数图；CCM/DCM 散点 | 查 Table I 与 DCM 处理 |
| [pdf:p7] | Table II、Fig. 10 | Case 2 工况/器件/参数图；1 kW 实验台照 | 核对器件型号与仪器 |
| [pdf:p8] | Fig. 11、Table III、Eq. (6)–(11) | DAB PA-RNN 与换流回路；超参图；方程与步长 | 查 Table III 与 Eq. (6)–(11) |
| [pdf:p9] | Fig. 12–13、Table IV、Eq. (12)–(13) | PSO-SAVL 流程/参数图；i_pp 曲面；目标与罚项 | 查 Table IV 与离线寻优 |
| [pdf:p10] | Fig. 14–17、Sec. V-E | ZVS 分布；最优 (D_1*,D_2*)；5-DOF 波形与扫描 | 查最优相移与 5-DOF |
| [pdf:p11] | Table V–VI、Fig. 18 | 6 基线×3 档 MAE 图；波形、ZVS 误判与 i_pp 柱图 | 必看高清：主 MAE 与消融 |
| [pdf:p12] | Fig. 19–21、Table VII | 反向功率/变 V_1 仿真；100/80 V 实拍；CPU 耗时图 | 查 Table VII 与稳态实拍 |
| [pdf:p13] | Fig. 22–26、Sec. VII-A | 120 V 实拍与动态阶跃；80/100/120 V 效率/ZVS 对比 | 核对效率、ZVS 与动态 |
| [pdf:p14] | Fig. 27、Sec. VII–VIII | 600 W 邻域实测 i_pp 3D 网格；实测总结与结论 | 查实验最优性与总结 |
| [pdf:p15] | Sec. VIII 末、Refs [1]–[28] | 在线数字孪生/磁热耦合/健康监测展望；28 篇文献 | 追踪前序工作与引用 |
| [pdf:p16] | Biographies | 五位作者学术履历与照片 | 查作者团队背景 |
