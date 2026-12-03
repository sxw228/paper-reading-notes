# Multirate EMT Simulation of Power Electronic Transformers With High-Precision Firing Signals

**作者**：Huize Wang, Jianzhong Xu, Moke Feng
**出处**：IEEE Transactions on Power Delivery, Vol. 41, No. 3, pp. 1057–1069
**年份**：2026
**DOI**：10.1109/TPWRD.2026.3656907
**Zotero key**：6YXDFJS8

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：级联 H 桥型双有源桥（CHB-DAB）电力电子变压器（PET）内部存在固有频率差异——CHB 实际开关频率为数百赫兹，DAB 高频隔离变压器级达数千赫兹；传统单速率（TSR）电磁暂态（EMT）仿真被迫对全系统采用统一微秒级小步长，且既有基于 MATE/LIM 等多速率方法仅在系统级粗粒度分区，未在电力电子装备内部实现器件级多速率仿真 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  1. **设备内快慢子系统分区与电容归属**：在 CHB 与 DAB 互联节点处将 PET 划分为慢子系统（CHB，步长 $h_s$）与快子系统（DAB，步长 $h$，整数倍率 $n=h_s/h$），并将互联节点电容 $C_1$ 归属至 CHB 侧以提供主动电压支撑，防止 DAB 电流源等效引发电压振荡与 PI 控制饱和 [pdf:p3–p5 Sec. II-A, II-C, Fig. 2]。
  2. **非对称数据交互与无延时交错算法**：CHB 侧经矩阵消元化为多端口诺顿等效 $(G_{\text{CHB}}, J_{\text{CHB}})$ 传给 DAB，其中 $J_{\text{CHB}}$ 在 $[t-h_s, t]$ 内线性插值为 $n$ 个小步向量，$G_{\text{CHB}}$ 在大步内保持恒定；DAB 先行推进 $n$ 步后，按面积等效对 $n$ 步流出电流取均值 $i_{f\_\text{avg}}(t)$ 作为等效电流源注入 CHB，再求解 CHB 在 $t$ 时刻状态，避免电流源接口引入单步延时 [pdf:p4–p6 Sec. II-C–D, Fig. 6–7, Eq. (8)–(11)]。
  3. **高精度浮点触发信号与 MNA 降阶 DAB 模型**：用调制波与载波在单步内至多两个交点插值计算占空比 $d=t_{\text{on}}/h$ 替代二值 0/1 触发信号 [pdf:p6–p7 Sec. III-A, Fig. 8, Eq. (12)–(13)]；DAB 开关改用电流源模型，通过引入变压器原副边电流 $i_{T1}, i_{T2}$ 为修正节点分析（MNA）额外状态变量，建立 10 阶方程并消去变压器端口节点 $(v_{n1}\text{–}v_{n4})$ 与电流变量，得到仅含直流端 $(v_{n5}\text{–}v_{n8})$ 的 4 阶降阶方程 [pdf:p7–p8 Sec. III-B–C, Fig. 9, Eq. (14)–(23)]；闭锁时通过开关并联小电导切换为二值电阻二极管模型并消去额外行列 [pdf:p7–p8 Sec. III-B]。
- **验证边界与未报告项**：
  - 精度验证以 PSCAD/EMTDC 的 $2\,\mu\text{s}$ TSR 为基准，测试对象为 30 模块（每相 10 PU）三相 CHB-DAB PET，覆盖部分闭锁建压、全解锁稳态、LVDC 短路闭锁与故障恢复 [pdf:p9–p11 Sec. IV-A–B, Table I, Fig. 14–15]。
  - 效率测试为离线 C++ 实现（Intel Core Ultra 7 255HX @ 2.40 GHz，时长 $0.2\text{ s}$，PU 数量 $9, 30, 45, 60, 90$），未涉及 FPGA/RTDS 实时仿真 [pdf:p8 Sec. IV] [pdf:p10–p11 Sec. IV-C, Fig. 16]。
  - **边界与未实现项**：单 PU 含 10 节点、ISOP 总节点为 $7N+3$，由于本文未消去内部互联与级联节点且求解复杂度为 $O(\text{dim}^3)$，大 PU 数下实际 CPU 耗时高于完整节点消元法 Ref. [8]；将本文多速率法与 Ref. [8] 结合仅做了理论浮点运算量估算与曲线预测，未实际编码验证 [pdf:p4 Sec. II-B] [pdf:p11–p12 Sec. IV-C, Table II, Fig. 16]；未提供严格的数值稳定性数学证明，未报告多核并行通信开销与二值开关导通/关断电阻具体值 [pdf:p9 Fig. 11]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式与变量**：
  - **CHB 多端口诺顿与 DAB 均流交互** [pdf:p4–p5 Eq. (10)–(11)]：$G_{\text{CHB}}=G_{2N,2N}-G_{2N,a}G_{a,a}^{-1}G_{a,2N}$，$J_{\text{CHB}}=J_{2N}-G_{2N,a}G_{a,a}^{-1}J_a$；$i_{f\_\text{avg}}(t)=\frac{1}{n}\sum_{i=1}^{n} i_f(t-h_s+ih)$。
  - **高精度信号带宽与 DAB 降阶方程** [pdf:p7–p8 Eq. (12)–(13), (22)–(23)]：$d=t_{\text{on}}/h$，$f_{\text{cutoff}}=\frac{1}{2.2576\cdot dt}$（$dt=25\,\mu\text{s}$ 对应约 $17\text{ kHz}$ 带宽）[pdf:p9 Sec. IV-A]；$G_{\text{DAB}}[v_{n5}, v_{n6}, v_{n7}, v_{n8}]^T=[(1-2m_1)I_{T1\_\text{HIS}}+i_5,\; (2m_1-1)I_{T1\_\text{HIS}}+i_6,\; (1-2m_2)I_{T2\_\text{HIS}}+i_7,\; (2m_2-1)I_{T2\_\text{HIS}}+i_8]^T$，其中 $G_{\text{DAB}}^{11}=G_{T11}(2m_1-1)^2$，$G_{\text{DAB}}^{13}=G_{T12}(2m_1-1)(2m_2-1)$，$G_{\text{DAB}}^{33}=G_{T22}(2m_2-1)^2$。
  - **波形相对误差指标** [pdf:p9 Eq. (24)]：$E(\%)=\frac{\|x-y\|_2}{\|y\|_2}\times 100\%$（按各步长最小公倍数等间隔采样对齐）。
- **测试系统参数（Table I）[pdf:p9 Table I]**：$f_{\text{AC}}=50\text{ Hz}$，$f_{\text{CHB}}=200\text{ Hz}$，$f_{\text{DAB}}=5000\text{ Hz}$，$V_{\text{L-L}}=10\text{ kV}$，$C_1=4700\,\mu\text{F}$，$C_2=150\,\mu\text{F}$，$N=30$，$S_T=0.25\text{ MVA}$，$X_{\text{Tpu}}=0.376\text{ p.u.}$，$I_{\text{Tm}}=0.4\%$，$R_{\text{load}}=4\,\Omega$；CHB 采用 dq 解耦双闭环 + 多载波移相排序均压，DAB 采用单移相控制（HVDC 额定 $0.9\text{ kV}$/PU，LVDC 额定 $3\text{ kV}$）[pdf:p9–p10 Fig. 12–13]。
- **核心量化对比**：

| 验证项 | 对比方案与条件 | 核心量化结果 | 证据页 |
| :--- | :--- | :--- | :--- |
| 故障前精度（$0\text{–}3.0\text{ s}$） | 基准 $2\,\mu\text{s}$ TSR；本文 $50/25\,\mu\text{s}$（$n=2$） vs. $10\,\mu\text{s}$ TSR | 本文 HVDC/LVDC 误差 $0.64\%/0.62\%$；$10\,\mu\text{s}$ TSR 为 $1.32\%/1.19\%$ | [pdf:p10 Sec. IV-B1, Fig. 14] |
| 故障与恢复精度（$3.0\text{–}3.7\text{ s}$） | $3.0\text{ s}$ LVDC 短路、$2\text{ ms}$ 后 DAB 闭锁、$3.1\text{ s}$ 清除重投 | 本文 HVDC/LVDC 误差 $0.51\%/0.52\%$；$10\,\mu\text{s}$ TSR 为 $1.53\%/0.88\%$ | [pdf:p10–p11 Sec. IV-B2, Fig. 15] |
| C++ 离线加速比（$0.2\text{ s}$） | $N\in\{9,30,45,60,90\}$；$50/2\,\mu\text{s}$（无高精度）与 $50/25\,\mu\text{s}$（完整） | 仅多速率较 $2\,\mu\text{s}$ TSR 加速约 $8\text{–}23\times$、较 Ref. [8] 仅用于 DAB 快 $2\text{–}3\times$；叠加高精度信号再加速约 $7\text{–}11\times$ | [pdf:p11 Sec. IV-C, Fig. 16] |
| 理论浮点计算量（估算） | $0.2\text{ s}$；Ref. [8]（9 节点，$2\,\mu\text{s}$） vs. 本文结合 Ref. [8]（快 2 节点/$25\,\mu\text{s}$，慢 7 节点/$50\,\mu\text{s}$） | Ref. [8] $7.3\times 10^7$ 次 vs. 结合方案 $1.4\times 10^6$ 次（仅理论估算，未实测） | [pdf:p11–p12 Table II] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表/公式 | 内容与回查用途 |
| :---: | :--- | :--- |
| [pdf:p1] | Title, Abstract, Sec. I, Fig. 1 | 元数据、研究背景与三相 CHB-DAB PET 结构图（Fig. 1）；核对端口与 PU 结构时回查 |
| [pdf:p2] | Sec. I | 既有单速率等效与系统级多速率（MATE/LIM）文献综述及三点贡献；定位创新点边界时回查 |
| [pdf:p3] | Sec. II-A–B, Fig. 2–3, Eq. (1)–(5) | CHB/DAB 分区示意（Fig. 2）与两绕组变压器含阻感 TR 伴随电路推导（Fig. 3, Eq. (1)–(5)）；复现变压器模型时必查 |
| [pdf:p4] | Sec. II-B–C, Fig. 4–5, Eq. (6)–(10) | 电容与整 PU 伴随电路（Fig. 4–5, Eq. (6)–(7)）、$7N+3$ 节点关系及 CHB 多端口诺顿消元（Eq. (8)–(10)）；核对接口方程时必查 |
| [pdf:p5] | Sec. II-C–D, Fig. 6, Eq. (11) | 互联电容 $C_1$ 归属论证、五步多速率交错交互框图（Fig. 6）与 DAB 均流公式（Eq. (11)）；复现同步时序时必查 |
| [pdf:p6] | Sec. II-D, Sec. III-A, Fig. 7–8 | 均流面积等效图（Fig. 7）及单/双交点高精度触发信号插值原理图（Fig. 8）；实现 PWM 步内插值时必查 |
| [pdf:p7] | Sec. III-A–B, Fig. 9, Eq. (12)–(16) | 截止频率式（Eq. (13)）、高精度信号与变压器电流耦合电路（Fig. 9）、MNA 补充电压方程（Eq. (14)–(16)）与闭锁并联电导说明；复现 MNA 建模时必查 |
| [pdf:p8] | Sec. III-B–C, Sec. IV, Eq. (17)–(23) | DAB 10 阶完整 MNA 矩阵（Eq. (17)）、4 阶降阶推导与元素式（Eq. (18)–(23)）及 C++ 实验平台说明；核对 $G_{\text{DAB}}$ 矩阵元素时必查 |
| [pdf:p9] | Sec. IV-A–B, Fig. 10–12, Table I, Eq. (24) | C++ 类图（Fig. 10）、双核/双子系统执行流（Fig. 11）、测试系统参数表（Table I）、CHB 控制框图（Fig. 12）与 2-范数误差式（Eq. (24)）；复现算例时必查 |
| [pdf:p10] | Sec. IV-B–C, Fig. 13–14 | DAB 单移相控制框图（Fig. 13）、四阶段工况设定及故障前建压/稳态对比波形（Fig. 14）与误差数据；核对精度对比时回查 |
| [pdf:p11] | Sec. IV-B–C, Fig. 15–16, Table II | 故障及恢复 5 组波形（Fig. 15）、变 PU 数对数耗时曲线（Fig. 16）与结合 Ref. [8] 的理论浮点计算量对比表（Table II）；核对速度瓶颈与估算假设时必查 |
| [pdf:p12] | Sec. IV-C, Sec. V, References [1]–[33] | 结论与前 33 篇参考文献（含 Ref. [8] Xu 2021、Ref. [9]–[11] Feng 等）；追溯同课题组前置工作时回查 |
| [pdf:p13] | References [34]–[37], Biographies | 其余 4 篇参考文献（含 RTDS UCM 与 FPGA 半隐式蛙跳法）及三位作者简介；核对作者背景时回查 |
