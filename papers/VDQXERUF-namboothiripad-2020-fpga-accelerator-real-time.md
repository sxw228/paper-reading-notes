# FPGA Accelerator for Real-Time Emulation of Power Electronic Systems Using Multiport Decomposition

**作者**：Mini K. Namboothiripad, Mandar J. Datar, Mukul C. Chandorkar, and Sachin B. Patkar
**出处**：IEEE Transactions on Industry Applications, Vol. 56, No. 6, pp. 6674–6686, Nov./Dec. 2020（扩展自 2019 National Power Electronics Conference [pdf:p1 首页脚注]，[pdf:p12 Ref. 1]）
**年份**：2020
**DOI**：10.1109/tia.2020.3024347
**Zotero key**：VDQXERUF
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
开关频率约 10 kHz 的多电平变换器实时仿真需每周期至少 10 点（步长 $<10\ \mu\text{s}$）[pdf:p1 Sec. I]。用 ON/OFF 电阻建模开关与二极管时，系统矩阵随开关组合呈指数增长（18 节点三相三电平二极管钳位变换器 TPTL 为 $17\times 17$ 矩阵、$2^{12}$ 组合；39 节点三相五电平飞跨电容变换器 FLFC 为 $38\times 38$ 矩阵、$2^{12}$ 组合），实时求解与片上存储开销过高[pdf:p2 Sec. II]，[pdf:p7 Sec. II-G]。已有节点撕裂 FPGA 方案 [13] 虽低于 $1\ \mu\text{s}$，但依赖特定电路拓扑，缺乏通用自动分解流程[pdf:p2 Sec. I]，[pdf:p12 Sec. V]。

### 方法机制
1. **伴随电路与二极管迭代**：固定步长 $h$ 下用后向欧拉法将电容等效为电压源 $V_{c\text{prev}}$ 串 $h/C$，电感等效为电流源 $I_{L\text{prev}}$ 并 $L/h$[pdf:p3 Sec. II-A]。可控开关与二极管按 ON/OFF 电阻建模；每步初将续流二极管（FWD）置 OFF、其余二极管按同相开关初始化，依内部节点电压正负判别导通并更新，文中固定 2 次迭代收敛[pdf:p3 Sec. II-A]，[pdf:p6 Sec. II-F]。
2. **多级多端口分解与两图法**：基于图论生成树的 Algorithm 1 每次将电路二分为两个子多端口，可递归 $n$ 级形成均衡（$2^n$ 叶）或非均衡（$<2^n$ 叶）划分[pdf:p3 Sec. II-B]，[pdf:p6–p7 Sec. II-G]。端口层按诺顿等效建立紧凑端口方程并以 $LDL^T$ 求解端口电压 $V_{pn}$；叶多端口并行用两图法（Two-Graph Method）求内部节点电压[pdf:p4 Sec. II-C–D]。
3. **PySpice 离线预计算**：C/C++ 工具按所有开关组合生成伴随网表（Net_Mod），PySpice 离线预计算缩减关联矩阵、端口系数 $M_1,M_2$、归一化源向量 $I_{sn1},I_{sn2}$ 及两图法矩阵 $LH,RH_m$ 与其 $LU$ 分解，并生成 $A_pI_{sp}, RH_1, RH_2$ 和前/回代展开式存入片上 BRAM（放不下时存 DDR DRAM）[pdf:p5 Sec. II-E]，[pdf:p6 Sec. II-G]。
4. **Zynq HLS 协同实现**：在 ZedBoard（XC7Z020，双核 A9 666 MHz，4.9 Mb BRAM，220 DSP）与 ZCU104（XCZU7EV，四核 A53 1.2 GHz，11 Mb BRAM，27 Mb UltraRAM，1728 DSP）上用 Vivado HLS 将 C/C++ 求解器综合为 VHDL IP（AXI4-Lite 从接口），借循环展开、流水线、矩阵对称性及对角逆 $D_{\text{inv}}$ 消除法；ARM 生成门极信号并运行外围负载/控制/电机模型[pdf:p7–p8 Sec. III, Fig. 10–11]。

### 精确边界条件
- **已验证范围**：100 MHz PL、单精度浮点；涵盖三相两电平（`TwoL_IP`）、TPTL（`TPTL_IP1/2`）与 FLFC（5 种分解变体）开环 R–L 负载（含 FWD 尖峰抑制及 MATLAB-Simulink 误差对比），以及 `FLFC_2D_LB_2` 驱动 3 台不同功率感应电机的 $V/f$ 闭环调速[pdf:p9–p11 Sec. IV]。
- **显式前置条件**：需预先给定固定步长 $h$、开关通断电阻与合法划分 $E_1,E_2$；为避免片外 DDR 通信瓶颈（如 `FLFC_1D_LU` 通信耗时约 $24.94\ \mu\text{s}$），预计算矩阵须装入 BRAM，否则增加分解层级并优先选端口数少的非均衡划分；二极管固定 2 次迭代，闭环 PID 手动整定[pdf:p3 Sec. II-A]，[pdf:p6–p7 Sec. II-G]，[pdf:p10–p11 Sec. IV]。
- **未涵盖或未报告**：未报告 ON/OFF 电阻具体阻值、PySpice 离线预计算耗时及精确 BRAM 字节数；未做外接真实控制器或 DAC/示波器的物理 HIL 测试（数据存 DDR 后导出）；未报告双精度对照误差，亦未说明中/大型电机闭环时直流母线电压是否随电机额定电压（400 V / 10 kV）调整[pdf:p3 Sec. II-A]，[pdf:p8–p11 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **诺顿端口方程与总端口方程**[pdf:p4 Eq. (1)–(5)]：
  $I_{p1}=G_{p1}V_{p1}+I_{s1}$，$I_{p2}=G_{p2}V_{p2}+I_{s2}$；联立端口 KCL $[A_{p1}\ A_{p2}][I_{p1}\ I_{p2}]^T=0$ 得：
  $$(A_{p1}G_{p1}A_{p1}^T + A_{p2}G_{p2}A_{p2}^T)V_{pn} = -(A_{p1}I_{s1} + A_{p2}I_{s2})$$
  其中 $V_{pn}$ 为端口节点电压（p7 Sec. III 写作 $AV_{np}=b$，属原稿下标笔误[pdf:p7 Sec. III]）。
- **两图法内部节点方程**[pdf:p4 Eq. (6)–(8)]：
  $$A_{g1c}G_c A_{g1c}^T V_{ng1} = -A_{g1c}G_c A_{g2c}^T V_{pn} - A_{g1c}J_c$$
  注：p4 Sec. II-D 称式 (8) 可用 $LDL^T$ 求解，而 p5–p6 实际预存 $LH=A_{g1c}G_cA_{g1c}^T$ 的 $LU$ 分解与展开式（Fig. 7–8 标为 "LU Inv"）[pdf:p4–p7 Sec. II-D–G]。
- **归一化历史源加权求和**[pdf:p6 Eq. (9)]：$A_{p2}I_{s2} = \sum_{n=1}^{3}(I_{sn2(n)} \times I_{L\text{prev}(n)})$。

### 实验电路与闭环配置
- **TPTL（Fig. 1 内嵌表）**[pdf:p2 Fig. 1]：$V_{dc}=100\text{ V}$，$C=100\ \mu\text{F}$，$R_{dc}=0.01\ \Omega$，$R_{a,b,c}=20\ \Omega$，$L_{a,b,c}=50\text{ mH}$，步长 $6.666\ \mu\text{s}$，$f_{sw}=9\text{ kHz}$，$f_{mod}=50\text{ Hz}$；二分后每多端口 4 端口、$2^7$ 组合、$4\times 4$ 端口矩阵[pdf:p2 Sec. II]。
- **FLFC（Fig. 9 内嵌表）**[pdf:p8 Fig. 9]：24 开关、22 电容（初值 $V_{dc}/4$）、39 节点；$V_{dc}=200\text{ V}$，$C=5\text{ mF}$，$R_{dc}=0.01\ \Omega$，$R=10\ \Omega$，$L=50\text{ mH}$，步长 $6.666\ \mu\text{s}$，$f_{sw}=3\text{ kHz}$，$f_{mod}=50\text{ Hz}$[pdf:p7–p10 Sec. II-G–IV]。`FLFC_2D_Bal` 为 4 叶（内节点 9/10/8/11，各 $2^4$ 组合，一/二级端口数 5 及 1,3）；`FLFC_2D_LB` 为 3 叶（内节点 10/13/10，各 $2^4$ 组合，一/二级端口数 3 及 1）[pdf:p10 Sec. IV]。
- **感应电机闭环（Table IV，均 50 Hz，PID $K_p=0.008, K_i=0.8, K_d=0.000015$）**[pdf:p10 Table IV]，[pdf:p11 Sec. IV]：
  - 小型（3 HP, 200 V, 4 极）：$R_s=0.435, R_r=0.816\ \Omega$；$L_s=4, L_r=2, L_m=69.31\text{ mH}$；$J=0.089\text{ kg}\cdot\text{m}^2$；0.8 s 转矩 $2\to 10\text{ N}\cdot\text{m}$，1.2 s 转速 $1400\to 1200\text{ rpm}$。
  - 中型（250 kW, 400 V, 2 极）：$R_s=R_r=0.01815\ \Omega$；$L_s=L_r=84.23\ \mu\text{H}, L_m=6.33\text{ mH}$；$J=0.3226\text{ kg}\cdot\text{m}^2$；转矩 $20\to 500\text{ N}\cdot\text{m}$，转速 $2800\to 2400\text{ rpm}$。
  - 大型（1.8 MW, 10 kV, 2 极）：$R_s=1.424, R_r=2.224\ \Omega$；$L_s=L_r=0.01757, L_m=0.5792\text{ H}$；$J=0.29\text{ kg}\cdot\text{m}^2$；转矩 $200\to 1000\text{ N}\cdot\text{m}$，转速 $2800\to 2400\text{ rpm}$。

### 核心量化表（100 MHz PL 资源利用率与延迟，合并自 Table I–III）
> 注：原表头未标 `%`，据 p9 正文为百分比利用率；Table I/III 未单列 URAM[pdf:p9–p10 Table I–III]。

| 方案 | 平台 | 分解与部署 | DSP | BRAM | URAM | LUT | FF | 仅计算 | 计算+通信 | 出处 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `TwoL_IP` | ZedBoard | 两电平 PL，R–L 在 ARM | 30 | 1 | — | 25 | 9 | 2.44 µs | 3.51 µs | [pdf:p9 Table I] |
| `TPTL_IP1` | ZedBoard | TPTL + R–L 均在 PL | 53 | 49 | — | 47 | 18 | 5.92 µs | 6.93 µs | [pdf:p9 Table I] |
| `TPTL_IP2` | ZedBoard | TPTL 在 PL，R–L 在 ARM | 98 | 32 | — | 72 | 24 | 4.3 µs | 5.33 µs | [pdf:p9 Table I] |
| `FLFC_1D_Gc` | ZCU104 | 一级，存 $G_c$ 于 BRAM 实时 $LU$ | 15 | 85 | 29 | 31 | 11 | 53.34 µs | 54.79 µs | [pdf:p9 Table II] |
| `FLFC_1D_LU` | ZCU104 | 一级，预存 $LU$ 于 DDR | 37 | 89 | 0 | 45 | 23 | 6.9 µs | 31.84 µs | [pdf:p9 Table II] |
| `FLFC_2D_Bal` | ZCU104 | 均衡二级（4 叶），$LU$ 在 BRAM | 53 | 65 | 0 | 95 | 38 | 15.3 µs | 16.95 µs | [pdf:p9 Table II] |
| `FLFC_2D_LB_1` | ZCU104 | 非均衡二级（3 叶），含 R–L | 10 | 68 | — | 19 | 5 | 5.39 µs | 7.51 µs | [pdf:p10 Table III] |
| `FLFC_2D_LB_2` | ZCU104 | 非均衡二级（3 叶），R–L 在 ARM | 38 | 55 | — | 35 | 24 | 3.85 µs | 5.5 µs | [pdf:p10 Table III] |

- **精度与闭环总耗时**：`FLFC_2D_LB_1` 相对 MATLAB-Simulink 的 $I_a$ 绝对误差远低于 $0.1\text{ A}$[pdf:p11 Fig. 14(e)]；闭环单步总延迟 $5.76\ \mu\text{s}$（含 `FLFC_2D_LB_2` 的 $5.5\ \mu\text{s}$ 及 ARM 侧电机/PID/PWM），覆盖 1–15 kHz 开关频率[pdf:p11–p12 Sec. IV]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与核心资产 | 内容概要 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名/摘要/Sec. I | 书目、会议扩展说明、RT 仿真分类与开关建模综述 | 核对出处与 10 µs 步长背景 |
| [pdf:p2] | Sec. I–II, Fig. 1 | TPTL 拓扑、二分切线与内嵌参数表；矩阵 17×17→4×4 | 查 TPTL 节点编号与电路参数 |
| [pdf:p3] | Alg. 1, Sec. II-A–B, Fig. 2–4 | 后向欧拉、FWD 迭代、Algorithm 1 与生成树端口推导图 | 核对 Algorithm 1 与端口边构造 |
| [pdf:p4] | Sec. II-C–D, Fig. 5, Eq. (1)–(8) | 端口连接图；诺顿方程 (1)–(5) 与两图法方程 (6)–(8) | 复核矩阵推导与变量定义 |
| [pdf:p5] | Sec. II-E–F, Fig. 6 | PySpice 预计算矩阵与 5 类表达式；FPGA 实时流程图 | 核对离线/在线分工与迭代环 |
| [pdf:p6] | Sec. II-F–G, Eq. (9), Fig. 7 | 归一化源式 (9)；大规模权衡与均衡二级分解流程图 | 核对存储-延迟权衡与并行流 |
| [pdf:p7] | Sec. II-G, Sec. III, Fig. 8 | 非均衡二级流程图；ZedBoard/ZCU104 规格与 HLS 优化 | 核对非均衡调度与 $D_{\text{inv}}$ 细节 |
| [pdf:p8] | Sec. III–IV, Fig. 9–11 | FLFC 拓扑（双切线+参数表）、Vivado 框图与 $V/f$ 框图 | 查 FLFC 39 节点拓扑与 PS-PL 互连 |
| [pdf:p9] | Sec. IV, Table I–II, Fig. 12–13 | Table I–II（图片表）；FWD 尖峰抑制与 TPTL 误差波形 | 核对 Table I–II 原值与 TPTL 波形 |
| [pdf:p10] | Sec. IV, Table III–IV | Table III–IV（图片表）；均衡 vs. 非均衡端口数分析 | 核对 Table III–IV 与端口数结论 |
| [pdf:p11] | Sec. IV, Fig. 14–15 | FLFC 电压/电流/电容电压/误差波形；三电机阶跃与 5.76 µs | 查 FLFC 电容电压与闭环动态 |
| [pdf:p12] | Sec. V, Refs [1]–[27] | 全文结论（与 [13] 对比）、参考文献与第一作者简介 | 追溯文献 [1], [13], [15], [24] |
| [pdf:p13] | 作者简介 | 其余三位作者简历 | 无技术证据，通常无需回查 |
