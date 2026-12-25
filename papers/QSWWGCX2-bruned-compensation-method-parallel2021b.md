# Compensation method for parallel real-time EMT studies

**作者**：B. Bruned, S. Dennetière, J. Michel, M. Schudel, J. Mahseredjian, N. Bracikowski
**出处**：Electric Power Systems Research, Vol. 198, Art. no. 107341 (IPST2021)
**年份**：2021
**DOI**：10.1016/j.epsr.2021.107341
**Zotero key**：QSWWGCX2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统 EMT 并行依赖传输线自然传播时延（大于步长）解耦子网，在无足够时延的配电网或紧凑换流站失效；Bordered Block Diagonal (BBD) 区域分解难以最优且面向线性网，遇非线性与开关拓扑需频繁重排矩阵导致退化 [pdf:p1 Sec. 1]。本文将补偿法（CM）落地于离线与实时多线程 EMT 求解，并在配电网及在运 HVDC 的 SIL/HIL 环境评估精度与提速 [pdf:p1 Abstract, Sec. 1]。
- **方法机制**：
  1. **四步撕裂**：基于 Thévenin 等效与叠加定理，人工切割 $n_C$ 条导线或支路拆分独立子网（以 $N_1,N_2$ 说明，可推广至任意子网数）；底层用节点分析与稀疏 LU（Hypersim），并行求开路电压与端口阻抗（Step 1–2），串行求支路电流（Step 3），以理想电流源回代并叠加最终电压（Step 4）；开关子网在 Thévenin 阻抗变化时更新重分解 $Z_C$ [pdf:p2 Sec. 2.1, Fig. 1–2]。
  2. **两级解耦与同步**：先按自然时延粗切，再在子网内施 CM 细切；每子网任务含节点求解与历史电流，单任务单线程单核映射；Barrier 1/2 汇聚 Thévenin 等效量并广播 $i_C$；补偿任务可并入子网（三任务缩为两任务，如 HVDC 并入 `Proc 1`/`3`），其上可叠加自动任务分配 [pdf:p2–p3 Sec. 2.2, Fig. 3] [pdf:p4 Sec. 3.2]。
- **精确边界**：
  - **已验证**：600 节点 20 kV 线性配电网（离线 + SIL）[pdf:p3 Sec. 3.1]；IFA2000 LCC-HVDC 开关网（30 μs SIL 与真实控保复刻装置 40 μs HIL）[pdf:p4–p5 Sec. 3.2–3.3]。
  - **前提与局限**：切口全由人工指定，未自动切割 [pdf:p2–p3]；不可任意细切——进一步切分 6 脉动桥因病态矩阵失稳，固定主元多次重分解累积开关网误差，主元与缩放留待后续 [pdf:p4 Sec. 3.2] [pdf:p5 Sec. 4]。
  - **未报告**：软件版本、Barrier 耗时、矩阵阶数/重分解频次及 HVDC 绝对耗时表；未测 VSC/MMC 或非线性支路切割 [pdf:p4–p5]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**（$n_C$ 切口，端口集 $n_{C1},n_{C2}$，导纳阵 $Y$，节点电压 $v_n$，源与历史电流 $i$）：
- Step 1（并行，$i_c=0$）：$Y_1 v_{n1}=i_1,\; Y_2 v_{n2}=i_2$，得开路电压 $v_{th1},v_{th2}$ [pdf:p2 Eq. (1)]。
- Step 2（并行，去独立源，单位电流 $i_1^{(k)},i_2^{(k)}$）：$Y_1 v_1=i_1^{(k)},\; Y_2 v_2=i_2^{(k)}$ [pdf:p2 Eq. (2)]，$Z_{th1}=[v_{1n_{C1}}^{(1)}\dots v_{1n_{C1}}^{(n_C)}],\; Z_{th2}=[v_{2n_{C2}}^{(1)}\dots v_{2n_{C2}}^{(n_C)}]$（拓扑不变时跨步不变）[pdf:p2 Eq. (3)]。
- Step 3（串行）：$Z_C i_C = v_{th2}-v_{th1}$，$Z_C=Z_{th1}+Z_{th2}+Z_B$（切导线 $Z_B=0$）[pdf:p2 Eq. (4)]。
- Step 4（并行叠加）：$v_{n1}^{final}=v_{n1}+v_{1C},\; v_{n2}^{final}=v_{n2}+v_{2C}$（$v_{1C},v_{2C}$ 为 $i_C$ 贡献）[pdf:p2 Eq. (5)]。
- 相对误差：$|e_{compensation}-e_{normal}|/\max(|e_{normal}|)$ [pdf:p3 Eq. (6)]。

**实验配置**：
- **平台**：Arch1（离线）Intel i7-6820HQ 2.70 GHz；Arch2/实时机 OP5031（双 Xeon E5 3.2 GHz，Sec. 3.1 为 64-bit Linux 32 核，Sec. 3.2–3.3 为 32-bit Linux）[pdf:p3 Sec. 3.1] [pdf:p4 Sec. 3.2–3.3]。
- **配电网**：600 节点 20 kV 馈线（R-L 线、受控源动态负荷）经 63/20 kV 变接 63 kV 网，手动切 2/4 任务；1 s、50 μs，$t=0.2\text{ s}$ 发生 100 ms、1 mΩ 单相接地故障（触发时重分解）[pdf:p3 Sec. 3.1, Fig. 4–5]。
- **IFA2000 LCC-HVDC**：法（Les Mandarins）英（Sellindge）2×1000 MW 双极、$\pm 272\text{ kV}$，每站 4 个 6 脉动桥（双值电阻晶闸管）、滤波器、400 kV 等效网与 73 km 频变直流电缆 [pdf:p3–p4 Sec. 3.2, Fig. 8]。SIL 用 Simulink 控保，电缆时延拆两端（`Proc 5`/`6`），CM 拆两站（`Proc 1`/`2`、`Proc 3`/`4`，补偿并入 `Proc 1`/`3`）[pdf:p4 Fig. 8]；HIL 用物理控保复刻机经 I/O 板（`Proc 2/3/4`）替 Simulink，空投算例细化 Les Mandarins/Argoeuves 400 kV 站（余网 FDNE），换流站拆 `Proc 7`/`8` 且 `Proc 4`/`6` 间设 CM 切口 [pdf:p4–p5 Sec. 3.3, Fig. 12, Fig. 16]。

**表 1：600 节点配电网性能（原稿 Table 1）[pdf:p3 Table 1]**

| Test case | Nb Cores | Exec Time Arch1 | Exec Time Arch2 | RT Time Step | Speed up RT |
|---|---:|---:|---:|---:|---:|
| Normal | 1 | 221 μs | 137 μs | 145 μs | – |
| Parallel 1 cuts (comp2) | 2 | 123 μs | 67 μs | 73 μs | 1.99 |
| Parallel 3 cuts (comp4) | 4 | 94 μs | 38 μs | 40 μs | 3.63 |

*注：原表 Speed up RT 印 `1,99`/`3,63`，Arch2 印 `67 us`；电流相对误差 $10^{-11}$ 级（纵轴上限 $1.5\times 10^{-11}$）[pdf:p3 Table 1, Fig. 6–7]。*

**表 2：IFA2000 实时算例汇总 [pdf:p4–p5 Sec. 3.2–3.3]**

| 算例与工况 | 步长 | 核数 (基准/CM) | 速度收益 / 超步 | 精度与稳定性 |
|---|---:|---:|---|---|
| 3.2 解锁 (SIL, 200 MW, 6.3 s 解锁) | 30 μs | 4 / 6 | 避免解锁后超步 [pdf:p4 Fig. 9] | 误差高于线性网（上限 0.01）；再切 6 脉动桥失稳 [pdf:p4 Fig. 10–11] |
| 3.3.1 40 ms 单相故障 (HIL, 1000 MW 法→英) | 40 μs | 3 / 4 | 最重核提速 **40%** [pdf:p4–p5 Fig. 15] | 直流电压与基准吻合 [pdf:p5 Fig. 14] |
| 3.3.2 变压器空投 (HIL, 1000 MW 英→法, $t_{A,B,C}=128/129/119\text{ ms}$) | 40 μs | 5 / 8 | 跳闸前提速 **30%** [pdf:p5 Fig. 19] | 暂态相似有偏移（未同步、复刻机状态差及重分解误差）[pdf:p5 Fig. 18] |

*注：表 2 各算例均未单列绝对微秒耗时或精确误差峰值 [pdf:p4–p5]。*

**原稿口径微差**：(1) Sec. 2.1/Fig. 3 示补偿任务执行 Step 3，Sec. 2.2 误印 `Step 4` [pdf:p2]；(2) Fig. 2 电流源反向，Fig. 3 两列均写 $Y_1 v_{1C}=i_c, Y_2 v_{2C}=i_c$ [pdf:p2]；(3) Sec. 3.3.1 印 OP5031 为 `32 cores (2 CPU ... - 8 cores)`，核数不自洽 [pdf:p4]；(4) Sec. 3.3.2 印 `Energization occurs in a t = 3 s`，而 Fig. 17–19 横轴为 0–3 s，扰动始于 0.1–0.2 s 且 1.5 s 前已跳闸 [pdf:p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. 1 | 题录、作者单位、DOI、IPST2021 脚注、时延与 BBD 综述 | 核对元数据与引言定位 |
| [pdf:p2] | Sec. 2、Eq. (1)–(5)、Fig. 1–3 | 切割示意、电流源等效、三任务双栅栏流程及四步方程 | 复现公式与核对符号微差 |
| [pdf:p3] | Sec. 3.1、Eq. (6)、Table 1、Fig. 4–7 | 600 节点 2/4 任务切分、故障电压、性能表、电流误差 | 核对 Table 1 与馈线切分 |
| [pdf:p4] | Sec. 3.2–3.3.1、Fig. 8–12 | IFA2000 SIL 6 核与 HIL 4 核映射、30 μs 超步与误差 | 核对混合解耦与失稳讨论 |
| [pdf:p5] | Sec. 3.3.2、Sec. 4、Fig. 13–19 | HIL 故障曲线、法国扩展网 8 核映射、空投跳闸与提速 | 核对多站切分与提速波形 |
| [pdf:p6] | Credit、References [1]–[21] | 作者全名分工、利益声明与 21 篇文献 | 追溯补偿法/MATE/BBD 及 RTE 前作 |
