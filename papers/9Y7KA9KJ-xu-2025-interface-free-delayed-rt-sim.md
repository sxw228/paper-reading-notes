# A General Interface-Free Delayed Real-Time Simulation Method with A-Stability for Power Electronic Converters

**作者**：Mingwang Xu, Wei Gu, Xiaodong Yuan, Huachun Han, Yang Cao, Shuaixian Chen, Fei Zhang, and Wei Liu
**出处**：IEEE Transactions on Industrial Electronics (Letters, Early Access)
**年份**：2025
**DOI**：10.1109/TIE.2025.3563675
**Zotero key**：9Y7KA9KJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：电力电子变换器拓扑复杂、开关非线性强且具高频动态，实时 EMT 仿真难以兼顾精度、恒定导纳、无接口时延与 A-stability [pdf:p1 Abstract, Sec. I]。四类既有路线局限：精确等值法（MATE、传输线解耦 [2]、节点撕裂 [3]、SSN [4]）随子网划分接口复杂度呈 O(n³)；LIM [5], [7], [8] 因虚拟元件迫使步长极小 [6] 且含时延、无 A-stability；无时延法 [9] 导纳非恒定；预测-校正法 [10], [11] 无 A-stability [pdf:p1 Sec. I]。

**方法机制**：
1. **半步显式解析校正**：对 ẋ=Ax+Bu 的 Ax 用中点积分、Bu 用梯形积分离散；在半步 Δt/2 解析解中对 u(τ) 取显式近似 u(t) 预测中点 x̂(t+Δt/2) 并回代 [pdf:p2 Sec. II-A–II-B, Eq. (1)–(5)]。
2. **恒定导纳与无时延解耦**：整理为 x(t+Δt)=I_his(t)+Yu(t+Δt)，Y=(Δt/2)B 恒定、免求逆 [pdf:p2 Eq. (6)–(7)]。拆分两子系统 x₁,x₂ 后仅经 u_i(t+Δt) 与恒定导纳耦合，无接口时延且可并行嵌入外网 [pdf:p3 Sec. II-D, Eq. (10)]。
3. **矩阵指数截断与二值电阻建模**：对 e^((Δt/2)A) 作 Taylor 展开降算量；开关以二值电阻（R_u,R_d）表征，推导半桥（L,C₁,C₂）与全桥（L,C）矩阵及等效电路（直流侧 R_C∥i_his，交流侧 R_L 串 u_his）[pdf:p2 Sec. II-C, Fig. 1, Eq. (8)–(9)]。
4. **A-Stability 与闭锁模式**：稳定性条件 |1+λh e^(λh/2)|<1 对应稳定域覆盖 hλ 左半平面 [pdf:p3 Sec. II-E, Fig. 2, Eq. (11)]。闭锁时门极清零，按上步二极管状态与当前电流/电压符号更新 S_diode(t) 及矩阵 A 开关系数（如 k_u1,k₁），无需额外二极管或改电路结构 [pdf:p3 Sec. II-F, Eq. (12)]。

**验证边界、前提与未报告项**：
- **验证范围**：VSC 样机闭环 V/F 阶跃与开环丢脉冲实测、OP4610 上 DAB `1 μs` 步长直流短路 HIL、PC 离线 ISOP 多模块 DAB 效率与规模对比 [pdf:p3–p4 Sec. III]。
- **形式前提**：全桥 Eq. (9) 设定对称约束 R_sum=R_u1+R_d1=R_u2+R_d2、R_mul=R_u1R_d1=R_u2R_d2 [pdf:p2 Sec. II-C]；闭锁式 Eq. (12) 仅写导通（=1）条件，未显式列关断（=0）分支 [pdf:p3 Eq. (12)]。
- **原文未报告**：① 电路参数（L,C、变比、负载、R_on/R_off、开关频率、额定功率）；② Taylor 实际截断阶数及误差测试参数/步长；③ VSC 离线与 PC 效率/规模测试步长、软件与线程数；④ OP4610 硬件载体（CPU/FPGA）、资源占用与单步耗时；⑤ VSC 闭环与 DAB HIL 定量误差 [pdf:p2–p4 Sec. II-C, III]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 解析解 [pdf:p2 Eq. (2)]：x(t+Δt)=e^(ΔtA)x(t)+∫_t^(t+Δt) e^((t+Δt-τ)A)Bu(τ)dτ。
- 半步预测与恒定导纳 [pdf:p2 Eq. (4),(6)–(7)]：x̂(t+Δt/2)=e^((Δt/2)A)x(t)+A⁻¹(e^((Δt/2)A)-E)Bu(t)；x(t+Δt)=I_his(t)+Yu(t+Δt)，Y=(Δt/2)B；I_his(t)=(E+ΔtAe^((Δt/2)A))x(t)+(Δt/2+Δt(e^((Δt/2)A)-E))Bu(t)（Eq. (7) 中 Δt/2 未显式印出单位阵 E）。
- Taylor 展开 [pdf:p2–p3 Eq. (8)]：e^((Δt/2)A)=E+(Δt/2)A+((Δt/2)A)²/2!+((Δt/2)A)³/3!+…；较 MATLAB 精确函数，二次项 MRE≈1e-3，三次项≈1e-6。
- 半桥/全桥矩阵 [pdf:p2 Eq. (9)]：A₁ = diag(L,C₁,C₂)⁻¹[[-R_eq,-k_u1,k_u2],[k_i1,-G_eq,-k_ic2],[-k_i2,-k_ic1,-G_eq]]，B₁ = diag(-1/L,1/C₁,1/C₂)；A₂ = diag(L,C)⁻¹[[-2R_eq,k₁],[-k₁,0]]，B₂ = diag(-1/L,1/C)；系数 G_eq=k_ic1=k_ic2=1/R_sum，k_u2=k_i2=R_u/R_sum，k_u1=k_i1=R_d/R_sum，R_eq=R_mul/R_sum，k₁=(R_u1-R_d1)/R_sum。
- 稳定性与闭锁 [pdf:p3 Eq. (11)–(12)]：|1+λh e^(λh/2)|<1；S_diode(t)=1 当 (S_diode(t-Δt)=1 & I_diode>0) 或 (S_diode(t-Δt)=0 & U_diode>0)。

**代表性方法对比（Table I）** [pdf:p3 Table I]：

| 方法 | 无虚拟损耗 | 闭锁模式 | A-Stability | 效率 |
|---|---|---|---|---|
| L/C switch model | × | √ | √ | √√ |
| Switching function | √ | Extra diodes | × | √√√ |
| Zhang [10] / Liu [11] | √ | √ | × | √√ |
| Leapfrog method | √ | Extra diodes | × | √√ |
| RTDS-UCM [12] | √ | Extra diodes | √ | √√ |
| Fu et al. [13] | √ | Extra diodes | — | √√ |
| Sun et al. [14] | √ | × | × | √√ |
| **Proposed method** | **√** | **√** | **√** | **√√** |

**实验配置与核心定量结果**：

| 验证项 | 平台配置 | 工况与步长 | 基准 | 定量结果 | 证据 |
|---|---|---|---|---|---|
| 样机闭环 | VSC + Imperix B-Box | V/F 参考 40 V→20 V（步长未报告） | 实测 vs PM | 波形一致（20 ms/div, 20 V/div）；误差未报告 | [pdf:p3–p4 Sec. III-A, Fig. 4] |
| RT-LAB HIL | OP4610 + RT-LAB + Imperix | DAB 移相+直流短路；步长 `1 μs` | Simulink DM | 负载电压/原副边电压 500 V/div、原边电流 500 A/div 吻合；误差未报告 | [pdf:p3–p4 Sec. III-B, Fig. 5] |
| 开环缺脉冲 | VSC 样机 + 离线仿真 | 调制比 0.8，直流 50 V，A 相上管丢脉冲 | 实测与 DM | 峰值：实测 22.0417 V，DM 21.655 V，PM 21.65 V；相对实测 MRE 1.78%，相对 DM 0.023% | [pdf:p4 Sec. III-C, Fig. 6] |
| 离线效率 | i5-12600K (3.7 GHz, 16 GB) | ISOP 100 模块 DAB，开环 0.5 s（步长未报告） | DM、开关函数 | 耗时：DM ≈ 1138 s，开关函数 ≈ 126 s，PM ≈ 139 s | [pdf:p4 Sec. III-D] |
| 离线规模 | 同上 PC | 固定求解时间 100 s（步长未报告） | 同上 | 最大模块数：DM 22，开关函数 79，PM 65 | [pdf:p4 Sec. III-D] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与元素 | 页内关键内容 | 何时回查原页 |
|---|---|---|---|
| [pdf:p1 Abstract, Sec. I] | 标题、作者/单位、DOI、Abstract、Sec. I | 界定精确等值法 O(n³)、LIM 与预测-校正法局限，列三项创新与基金 | 核实署名/单位、DOI、收稿日期及文献 [1]–[11] 定位 |
| [pdf:p2 Sec. II-A–II-C, Fig. 1, Eq. (1)–(9)] | 恒定导纳推导、Fig. 1 等效电路、Taylor 展开、Eq. (9) | 推导 Eq. (1)–(7)；Fig. 1 示半桥/全桥等值映射；Eq. (9) 给 A₁,A₂,B₁,B₂ | 复现离散式、核对 Fig. 1 端口极性及 Eq. (9) 对称前提 |
| [pdf:p3 Sec. II-D–III-A, Fig. 2–4, Table I, Eq. (10)–(12)] | 无时延解耦、Fig. 2、Eq. (11)–(12)、Table I、Fig. 3–4 | 对比三法稳定域；Table I 列 9 法勾选；Fig. 3–4 示样机/HIL 与阶跃 | 核验 Eq. (11) 与稳定域、Table I 原符号及硬件实拍 |
| [pdf:p4 Sec. III-B–IV, Fig. 5–6] | DAB HIL Fig. 5、VSC 开环 Fig. 6、Sec. III-D 定量 | `1 μs` HIL 步长；DAB 短路波形；Fig. 6 屏显 22.0417V 与放大；耗时与规模 | 核查 HIL 波形、Fig. 6 示波器读数及效率/规模口径 |
| [pdf:p5 Sec. IV, References] | Sec. IV 结语与文献 [1]–[14] | 总结精度/效率/稳定性折中；列 14 篇文献（含 [10], [12]–[14]） | 追溯 Table I 基线与前置方法的完整出处与 DOI |
