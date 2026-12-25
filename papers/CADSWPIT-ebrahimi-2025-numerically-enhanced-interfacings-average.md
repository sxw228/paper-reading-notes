# Numerically Enhanced Interfacings for Average-Value Models of Voltage-Source Converters in Nodal-Based EMT Simulators

**作者**：Seyyedmilad Ebrahimi, Juri Jatskevich
**出处**：Energies (MDPI), Vol. 18, No. 16, Article 4400
**年份**：2025
**DOI**：10.3390/en18164400
**Zotero key**：CADSWPIT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：20 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：非迭代节点法 EMT 仿真器（PSCAD、RTDS）中，传统间接接口（IDI-AVM）用受控源接外网，因求解前 v_dc、i_abc 未知而被迫引入一拍延迟，常需并接 R_snub 与补偿源 i_comp，大步长下易失真或发散 [pdf:p1–p2 Sec. 1]、[pdf:p5–p6 Sec. 2.1]。既有 SS-AVM 须内置直流电容限拓扑，既有 DI-AVM 鲁棒性不足，既有 CP-DI 仅用受控源，DIBM/DABM 折叠滤波与控制失即插即用性 [pdf:p2–p3 Sec. 1]。
- **三种接口**：基于无损耗基频/直流平均功率平衡（略纹波），均不内置直流电容（可接任意直流网），并入节点电导阵联立求解 [pdf:p3 Sec. 1]、[pdf:p5 Sec. 2]、[pdf:p17 Sec. 4]：
  1. **SS-AVM**：将串联 r、L 纳入模型接同步点 POS（e_abc），梯形法离散 KVL，得对称时变 4×4 阵 G^ss(t) 与 4 路无延迟历史源 i^{h,ss} [pdf:p6–p7 Sec. 2.2]。
  2. **DI-AVM**：仅纳入 r（L 留外电路），接中间节点 u_abc；化为纯对称时变 4×4 阵 G^DI(t)（无源注入），可等价为 7 变阻网络 [pdf:p7–p9 Sec. 2.3]。
  3. **CP-DI-AVM**：仅留对角常值阵 G^CP（三相定值电阻 r），免每步重算时变阵，耦合项转入 4 路历史源并以两拍线性外推估计端电压 [pdf:p9–p10 Sec. 2.4]。
- **前提与边界**：设 POS 三相对称正弦、VSC 无损耗、交流含串联 RL（SS）或 r（DI/CP-DI）[pdf:p4–p5 Sec. 2]、[pdf:p17 Sec. 4]。测试仅在离线 PSCAD V5.0.2 完成，为 n=1,5,10,20 台同参数 VSC 并联母线的阶跃、三相短路与 dq 闭环 [pdf:p10–p16 Sec. 3]。**未报告项**：定量误差（RMSE/最大误差，仅示波形图）；实时硬件（RTDS/FPGA）耗时与延迟；矩阵更新与历史源耗时拆分；不对称故障、弱电网与损耗；CP-DI 故障/闭环大步长波形及精确失稳步长（仅定性 ~150–200 µs）；Eq.(21) 中 m_k 过零处理 [pdf:p8 Eq. (21)]、[pdf:p11–p18 Sec. 3–5]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（i_abc 自 POS 经 L、r 流入，i_dc 自直流正极流入 [pdf:p3 Fig. 1]）
- **调制与平衡** [pdf:p4–p5 Eq. (1)–(10)]：v_abc^1=m_abc·v̄_dc，m_abc=w_v[cos(θ_s−δ),cos(θ_s−2π/3−δ),cos(θ_s+2π/3−δ)]^T，δ=∠e_abc−∠v_abc^1；w_v 取 (1/2)M（SPWM）、(2/π)M（Six-Step）或 (1/√3)M（SVPWM），0<M<1；i'_dc=−m_abc^T i_abc；i_comp=v_dc(t−Δt)/R_snub（下略上标 1 与上划线）。
- **SS-AVM** [pdf:p6–p7 Eq. (11)–(16)]：R_L=2L/Δt，R_eq=R_L+r，R'_eq=R_L−r，i^ss=G^ss(t)e^ss+i^{h,ss}（e^ss=[e_a,e_b,e_c,v_dc]^T）。对称阵 G^ss 对角元 [1,1,1,1.5w_v²]/R_eq，交直流互导 −m_k/R_eq，相间互导 0；i_abc^{h,ss}=[e_abc(t−Δt)+R'_eq i_abc(t−Δt)−m_abc(t−Δt)v_dc(t−Δt)]/R_eq，i_dc^{h,ss}=−m_abc^T(t)i_abc^{h,ss}。
- **DI-AVM** [pdf:p7–p8 Eq. (17)–(21)]：u_abc=m_abc v_dc+r i_abc ⇒ i^DI=G^DI(t)u^DI（u^DI=[u_a,u_b,u_c,v_dc]^T），G^DI 同 G^ss 但 R_eq 换 r。7 变阻：r_kk=(1/r−m_k/r)⁻¹，r_kd=r/m_k，r_dd=2r/(3w_v²)。
- **CP-DI-AVM** [pdf:p9 Eq. (22)–(27)]：端口同 Eq.(19)（p9 误引式(16)），i^CP=diag(1/r,1/r,1/r,0)u^CP+i^{h,CP}；i_abc^{h,CP}=−m_abc v̂_dc/r，i_dc^{h,CP}=−(m_abc^T û_abc−1.5w_v² v̂_dc)/r，x̂=2x(t−Δt)−x(t−2Δt)。

### 平台、参数与工况
- **基线**：PSCAD V5.0.2（Core i9-14900 @ 2.0 GHz，32 GB RAM）[pdf:p10 Sec. 3]、[pdf:p16 Sec. 3.4]；开关基准为 SPWM（f_sw=2340 Hz，载波比 39，Δt=2 µs），参考 AVM 为 10 µs DI-AVM，IDI 取 R_snub=100 Ω [pdf:p10 Sec. 3]。
- **Appendix A**：|e_abc|_phase^rms=120 V，f_e=60 Hz，r_{s,n}=0.4 Ω，L_{s,n}=1 mH，C_{f,n}=100 µF，r_{f,n}=2 Ω，L_{f,n}=30 mH，E_{dc,n}=600 V；PI：K_P=1，τ_I=25 ms [pdf:p18 Appendix A]。
- **工况**：① **Sec. 3.1 阶跃**：M=0.6，δ=−10°（输出 ~10.7 kW，i_{rec,1}=−17.8 A）于 100 ms 变 +20°（吸收 ~9 kW，+15.1 A），测 10/145/150/600 µs 并上探 ~1 ms [pdf:p11–p13]；② **Sec. 3.2 短路**：300 ms 于 VSC1 交流中点施 50 mΩ 三相接地故障，测 50/300 µs [pdf:p13–p14]；③ **Sec. 3.3 闭环**：初值 P_ref=10 kW、Q_ref=0，0.5 s 变 −5 kW，1.5 s 变 Q_ref=6 kVAR，测 50/300 µs [pdf:p14–p16]。

### 核心量化表（结构特征、Table 1 单步耗时与步长表现）

| 模型 | 导纳阵 / 元件与源 | n=1 | n=5 | n=10 | n=20 | 步长表现与上限 [pdf:p11–p17 Sec. 3–4] |
|---|---|---|---|---|---|---|
| IDI | 常值 / 受控源+R_snub+i_comp | 2.5 µs | 4.8 µs | 9.3 µs | 25.5 µs | 10 µs 准；50 µs 故障偏；145 µs 振荡；150 µs 发散（>~100 µs 失效） |
| SS | 时变 4×4 / 含 r,L+4 历史源 | 3.2 µs | 10.5 µs | 25.5 µs | 82.7 µs | 145/150/300/600 µs 准稳，可达 ~1000 µs |
| DI | 时变 4×4 / 含 r，无源注入 | 2.8 µs | 7.5 µs | 16.6 µs | 48.4 µs | 精度同 SS，可达 ~1000 µs；大网耗时远低于 SS |
| CP-DI | 常值对角 / 含 r+4 外推源 | 2.4 µs | 4.5 µs | 7.8 µs | 15.5 µs | 50 µs 准；145/150 µs 稳微偏；上限 ~150–200 µs，最快 |

注：耗时取自 Sec. 3.1 多 VSC（Fig. 8）Table 1 [pdf:p16 Table 1]。

## 3. 视觉与证据地图（逐页回查索引）

| 源页定位 | 核心资产与内容 | 直看原页场景 |
|---|---|---|
| [pdf:p1–p2 Sec. 1] | Title、Abstract、接口综述（IDI/MANA/SSN/DI/CP-DI/DIBM） | 核对 DOI 与 [27–37] 定位 |
| [pdf:p3–p4 Sec. 1–2] | 三项改进；Fig. 1 拓扑；Eq.(1)–(6) 调制；Fig. 2 相量图 | 核对电流方向、u_abc 与相角 |
| [pdf:p5 Sec. 2.1] | Eq.(7)–(10) 均值/纹波；Fig. 3 IDI 电路与 R_snub | 核对直流支路（文本缺上划线） |
| [pdf:p6–p7 Sec. 2.1–2.3] | Eq.(11)–(19) SS 矩阵与历史源；Fig. 4 电路；DI 导出 | 核对 Eq.(15) 与 Fig. 4 接法 |
| [pdf:p8–p9 Sec. 2.3–2.4] | Eq.(20)–(27)；Fig. 5–6 DI 与 7 变阻；CP-DI 外推 | 核对 Fig. 6 与 p9 式(16)/(19)笔误 |
| [pdf:p10 Sec. 2.4–3] | Fig. 7 CP-DI 图；Fig. 8 多 VSC 算例与基线 | 核对 Fig. 7 电阻与 Fig. 8 方向 |
| [pdf:p11–p12 Sec. 3.1] | 阶跃设定；Fig. 9(10)、Fig. 10(145)、Fig. 11(150 µs) | 看 Fig. 10a 微偏与 Fig. 11 发散 |
| [pdf:p13–p14 Sec. 3.1–3.3] | Fig. 12(600 µs)；Fig. 13–14 故障(50/300 µs)；闭环设定 | 查 600 µs 吻合度与 Fig. 13 失真 |
| [pdf:p15 Sec. 3.3] | Fig. 15 dq 解耦 PI 框图；Fig. 16 50 µs 响应 | 必看 Fig. 15 符号（文本散乱） |
| [pdf:p16 Sec. 3.3–3.4] | Fig. 17 300 µs 波形；Table 1 单步 CPU 耗时 | 核对 Table 1 与 Fig. 17 放大窗 |
| [pdf:p17–p18 Sec. 4–App. A] | 选型讨论、结论、缩略语、Appendix A 全参数、Refs[1–6] | 回查适用场景原话与参数 |
| [pdf:p19–p20 References] | Refs[7–41] 与出版商声明 | 追溯作者 [27–28,32–37] 系列 |
