# Topology-Aware Matrix Partitioning Method for FPGA Real-Time Simulation of Power Electronics Systems

**作者**：Han Xu, Jialin Zheng, Yangbin Zeng, Weicheng Liu, Fuhai Zhao, Chunhui Qu, and Zhengming Zhao
**出处**：IEEE Transactions on Industrial Electronics, vol. 71, no. 7, pp. 7158–7168
**年份**：2024
**DOI**：10.1109/TIE.2023.3308137
**Zotero key**：AS5V4T4Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高频 PES 的 FPGA 实时仿真需步长为开关周期的 1/50–1/100 [pdf:p1 Sec. I]。ADC 模型易致虚假振荡且与步长耦合；显式（FE）及延迟解耦法稳定性不足；双态开关配隐式法精准稳定，但在线求逆延迟大，预存全拓扑逆矩阵存储随开关数指数增长 [pdf:p1–p2 Sec. I]。TA-MP 免存多拓扑逆矩阵，仅靠 MVM 实现小步长求解 [pdf:p2 Sec. I]。
- **核心机制**：
  1. **桥臂等效与分块**：将半桥等桥臂替换为受控源对（含 R_on），测得量作独立接口变量 [pdf:p2–p3 Sec. II-A, Fig. 1]。移除割点拆为 N 个子系统（DAB 经 2 割点分 3 子系统）；消去受控源后 DAE 对角块恒定，开关系数仅在非对角块 [pdf:p3–p4 Sec. II-B, Eq. (5), Fig. 2]。
  2. **恒定阵固定迭代**：用 A-稳定梯形法离散并行块雅可比迭代 [pdf:p3–p4 Sec. III-A–B]。因对角块恒定，离线求逆得 D_G^-1；删全零奇数列并将开关系数移入接口变量得恒定阵 B̃_G [pdf:p4–p5 Sec. III-B, Eq. (15), Fig. 3]。状态变量不入迭代；由接口子块谱半径 ρ 预估 i_max 消除耗时抖动 [pdf:p4–p5 Eq. (17)]。
  3. **FPGA 实现**：PC 离线生成常阵（B̃_G, D_G^-1, A_k, M_kj, B_j, D_j；C_k, N_kj 构完丢弃）入 RAM，开关系数存 LUT [pdf:p5–p6 Sec. III-C, IV-A, Figs. 4, 6]。在线查表改写接口变量并并行算 MVM；i_max=1 且初值取 z_n 时 f_n 两级合一 [pdf:p6 Sec. IV-A]。用 48 位定点（FPX 24.24），经 Vitis HLS 转 Verilog 后由 Vivado 集成 [pdf:p6–p7 Sec. IV-B]。
- **精确边界与未报告项**：兼容 BE 与 2 阶 Rosenbrock [pdf:p5 Sec. III-D1, Fig. 5]；收敛需 G_k 非奇异（A_k 特征值实部≤0）且 G 严格块对角占优，小步长更易满足 [pdf:p5–p6 Sec. III-D2]。作者明示三项局限：(1) 不直接支持二极管过零闭锁态（`00`），需联用直接映射法 [31]；(2) 仅解分段线性 PES，非线性元件需结合隐式–显式法；(3) 优势依赖桥臂拓扑，其他拓扑需额外更新矩阵 [pdf:p6 Sec. III-D3] [pdf:p9 Sec. V-D]。实测限于单 DAB（20–200 kHz）与三端口 MAB（20 kHz RT-HIL），多 DAB/NAB 仅给资源曲线 [pdf:p8–p9 Sec. V-C–D, Fig. 12]。原文未报告 FPGA 时钟、R_on、DAB 匝比与 R_s/R_m、MAB 完整参数及硬件定量误差。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：半桥 v_E=k_1 v_J, i_J=k_2 i_E（S1 通 1,1；S2 通 0,0）[pdf:p2 Eq. (1)] [pdf:p3 Fig. 1]。子系统 dx_k/dt=A_k x_k+B_k u_sk+E_k u_ck，y_k=C_k x_k+D_k u_sk+F_k u_ck，U_ck=∑ S_kj K_j y_j，M_kj=E_k S_kj，N_kj=F_k S_kj [pdf:p3 Eqs. (2)–(7)] [pdf:p4 Eq. (5)]。梯形法 G z_{n+1}=b_n，G_k=[I-(h/2)A_k, 0; -C_k, I]，G_kj=[0, -(h/2)M_kj K_j; 0, -N_kj K_j] [pdf:p3 Eqs. (10)–(12)] [pdf:p4 Eq. (13)]。迭代 Z_{n+1}^{(i+1)}=B̃_G ỹ_{n+1}^{(i)}+f_n，i_max=⌈log_ρ(0.01 max((hv)^{q+1}, tol_abs)/(hv))⌉（q=2）[pdf:p4 Eqs. (14)–(17)]。DAB 分 3 子系统（5 状态+8 接口），13 维 D_G^-1、8 列 B̃_G，tol_abs=1e-8 时 i_max=1 [pdf:p7 Sec. V-B]。
- **实验配置**：离线对比用 Simulink S-Function（FPX 24.24，25 ns），以 Simscape `ode23s` 为基准比 FE [pdf:p7 Sec. V-B]。DAB 参数 [pdf:p7 Table I]：直流 600/400 V，电容 1 mF/250 μF，20–200 kHz（离线 20 kHz，0.0125 s 移相 0→0.3），漏感 42 μH，励磁 2.49 mH，R_in=R_out=1 mΩ。硬件台：VC707（XC7VX485T）+ ADS4449（14 位/250 MSPS）+ DAC34H84（16 位/1.25 GSPS，截断 16 位）[pdf:p8 Sec. V-C1]。DAB 测 20/200 kHz（0°→90°）；三端口 MAB（400/400/500 V，20 kHz）连实物控制器做 RT-HIL [pdf:p8–p9 Sec. V-C2–C3, Figs. 9–11]。

**表 2.1 VC707 实测资源与延迟（25 ns）** [pdf:p8 Sec. V-C2–C3, Table II]

|方案/算例|延迟(ns)|总 LUT|核 LUT|Registers|DSP48|频率|
|---|---|---|---|---|---|---|
|TA-MP(DAB)|18.408|8774(2.89%)|2540(0.84%)|578(0.095%)|48(1.71%)|20–200 kHz|
|全逆矩阵(DAB)|30.364|46901(15.45%)|40877(13.46%)|437(0.072%)|104(3.71%)|同架构对照|
|TA-MP(3-MAB)|21.912|未单列|1.64%(LUTs)|0.11%|3.26%|20 kHz HIL|

- **结果与原稿微差**：(1) 离线 DAB 中 FE 电流最大误差约 3 A 且振荡（略减 R_in 发散），TA-MP 吻合基准；Fig. 7(c) 图标 `vs. EMTP`，而图注与正文为 Simulink `ode23s` [pdf:p7 Sec. V-B, Fig. 7]。(2) 摘要/正文称内存为对比法 1/15 [pdf:p1 Abstract] [pdf:p8 Sec. V-C2]，按 Table II 核 LUT 比 16.09，总 LUT 比 5.35。(3) VC707 上限：TA-MP 达 28 DAB（瓶颈 DSP48）或 16 端口 NAB；存全逆矩阵法（图标 `EMTP`）仅 8 DAB（瓶颈 LUT）或 4 端口 NAB [pdf:p9 Sec. V-D, Fig. 12]。

**表 2.2 Table III 文献横评（TA-MP 修约 0.8%/1.7%，对应 Table II；末行同标 [22]）** [pdf:p8 Table II] [pdf:p10 Table III]

|文献|Δt(ns)|求解器|电路|FPGA|LUT/BRAM|DSP48|
|---|---|---|---|---|---|---|
|TA-MP|25|Trap(IM2)|DAB|V7-485|2540(0.8%)|48(1.7%)|
|[22]|100|Trap(IM2)|SRC|K7-410T|64821(26%)|74(4.8%)|
|[23]|36|Trap(IM2)|AC-DC-AC|V7-485|116670(38%)|762(27%)|
|[9]|80|BE(IM1)|Inverter|V5-50|229(7%)/BRAM68(52%)|176(61%)|
|[26]|100|BE(IM1)|Charger|XC7Z05|6513(3.5%)/BRAM143.5(32%)|480(57.1%)|
|[20]|25|BE+FE(IMEX1)|DAB|V7-485|1483(0.4%)|72(2.6%)|
|[17]|50|BE+FE(IMEX1)|Inverter|V7-485|3943(1.3%)|170(6.1%)|
|[22]|100|P-C(EX2)|SRC|K7-410T|44993(17.7%)|40(2.6%)|

## 3. 视觉与证据地图（逐页回查索引）

|物理页|定位|视觉锚点与回查要点|
|---|---|---|
|[pdf:p1]|Abstract, Sec. I|元数据/基金；25 ns、200 kHz、1/15 摘要；ADC 与双态模型|
|[pdf:p2]|Sec. I–II-A|综述分类、TA-MP 三优势、半桥 Eq. (1)|
|[pdf:p3]|Fig. 1, Sec. II-B, III-A|半桥等效（Fig. 1）；子系统与离散阵 Eqs. (2)–(12)|
|[pdf:p4]|Fig. 2, Sec. III-B|DAB 割点分块与矩阵映射（Fig. 2）；Eq. (5),(13)–(17)|
|[pdf:p5]|Figs. 3–5, Sec. III-C–D2|B_G→B̃_G 图解、流程、稳定域与收敛|
|[pdf:p6]|Fig. 6, Sec. III-D3, IV|FPGA 引擎与 MVM（Fig. 6(b) 误印 `Row 1`）；闭锁/非线性|
|[pdf:p7]|Fig. 7, Table I, Sec. V-A–B|DAB 参数；20 kHz 振荡与 3 A 误差（Fig. 7(c) 标 EMTP）|
|[pdf:p8]|Figs. 8–9, Table II, Sec. V-C|VC707 实拍；DAB 20/200 kHz 波形；Table II 与 MAB|
|[pdf:p9]|Figs. 10–12, Sec. V-D|MAB 实验/HIL 与 20 kHz 波形；28 DAB/16 端口曲线|
|[pdf:p10]|Table III, Sec. VI, Refs|8 组文献横评（Table III）、结论与未来工作|
|[pdf:p11]|Refs [21]–[33], Bios|参考文献后半与 7 位作者简历|
