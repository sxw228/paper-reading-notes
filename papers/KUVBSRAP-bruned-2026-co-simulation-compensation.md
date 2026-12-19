# Co-simulation and compensation method for parallel simulation of electromagnetic transients

**作者**：Boris Bruned, Mehdi Ouafi, Jean Mahseredjian, Sébastien Dennetière
**出处**：Electric Power Systems Research, Vol. 252, Art. 112312 (IPST2025)
**年份**：2026
**DOI**：10.1016/j.epsr.2025.112312
**Zotero key**：KUVBSRAP
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例 IBR 电网离线 EMT 耗时大；短线路配电网与风场短电缆无传输线（TLM）自然延迟，人工短桩线（SL）易致振荡且需逐案调参 [pdf:p1] [pdf:p5]。本文在 EMTP® 中经 FMI 实现无延迟离线并行补偿法（CM），支持任意切分与非线性迭代 [pdf:p1]。
- **MANA 非线性迭代 CM**：将实时 CM 的 BDD 框架推广至 MANA 与牛顿线性化迭代 [pdf:p1–p2]。切口引入零阻抗理想导线、补偿电流 $i_m$ 与 $\pm 1$ 关联阵 $S_i$，由 BDD 化为 SBBD 形式 [pdf:p2 Fig. 1, Eq. (7)–(8)]。单步 7 步：开路并行求各子网戴维南电压 $\hat{b}_i$ 与阻抗边框 $C_i$、串行解 $C_m i_m=\hat{b}_m$、并行叠加 $x_i=\hat{b}_i-C_i i_m$、重构非线性 Norton 等值、判敛或继续迭代、推进下步 [pdf:p2–p3 Eq. (9)–(12)]。
- **FMI 同步与屏障**：$n$ 子网分 1 Master（子网 $n$，串行解 $i_m$）与 $n-1$ Slaves，线性子网可暂挂等待非线性子网收敛 [pdf:p3 Fig. 2]。每链路用 4 个 DLL（双方 Device/Link）与 1 个共享内存单缓冲；戴维南等值与 $i_m$ 内置于引擎经 DLL 请求交换 [pdf:p4 Fig. 3]。每迭代 3 处同步（戴维南、$i_m$、Iterflag），以原子计数器屏障（BARR）替代信号量（SEM） [pdf:p3–p4]。
- **潮流初始化与 TR+BE**：Master 先对全网求潮流（LF）存盘，Slaves 读取并在切口注入理想复电流源 $\pm I_c$ 各自求稳态 [pdf:p4 Fig. 4]。默认梯形法（TR，$\Delta t$）；求解后在不连续检测处增设第 4 同步点，任一子网触发时全体切至 2 步 $\Delta t/2$ 后向欧拉（BE）抑振，再恢复 TR [pdf:p4 Eq. (13)–(15)]。
- **边界与未报告项**：仅测离线多核 CPU（EMTP®，至 8 核） [pdf:p5–p7]；人工按 IBR 选切口，无自动划分 [pdf:p4]；变流器用平均值模型 [pdf:p5–p6]；$e\%$ 仅相对 SEQ 测选定有功 2-范数误差 [pdf:p5–p6]；因步数多于 TLM 加速低于 [5]，作者建议混用 TLM 与 CM [pdf:p7 Sec. 4.3]。未报告：CM5+SEM 耗时、SL2 耗时与 $e\%$、牛顿容差、屏障开销占比、TR+BE 额外耗时 [pdf:p5–p7]。
- **原稿微差**：① 正文与 Fig. 1–2 为 $n$ 子网，Fig. 3 图注印作 `n-1 subnetworks` [pdf:p3–p4]；② Eq. (9) 同号，Fig. 2 Master 写 `(S_n C_n, S_n \hat{b}_n)`、Slaves 写 `(S_i C_i, -S_i \hat{b}_i)` [pdf:p2–p3]；③ Sec. 4 印作 `test case 0given below` 用 TR+BE，对应 4.1 节与 Fig. 9 [pdf:p5–p6]；④ Eq. (15) 步长 $\Delta t/2$ 下标仍写 $x_{t-\Delta t}$ [pdf:p4]；⑤ Fig. 9 图注仅称 `for SEQ`，图例含 `SEQ (TR)`、`SEQ (TR+BE)`、`CM5 (TR+BE)` [pdf:p6]；⑥ 4.2 节全功率风机引 [21]，Ref. 21 题名为 DFIG 模型 [pdf:p6] [pdf:p8]。

## 2. 关键公式、实验配置与核心量化表

| 公式 | 表达式与变量 | 页码 |
|---|---|---|
| Eq. (1)–(6) | $\tilde{F}(t,x,\dot{x})=0\to Ax=b$；$\hat{A}^{(k)}x^{(k+1)}=B^{(k)}$，$\hat{A}^{(k)}=J^{(k)}$，$B^{(k)}=J^{(k)}x^{(k)}-F(x^{(k)})$ | [pdf:p2] |
| Eq. (7)–(12) | BDD$\to$SBBD；$A_i\hat{b}_i=b_i$，$A_i C_i=S_i^T$，$C_m i_m=\hat{b}_m$，$x_i=\hat{b}_i-C_i i_m$（$S_i$ 含 $\pm 1$） | [pdf:p2–p3] |
| Eq. (13)–(16) | TR：$x_t=x_{t-\Delta t}+\frac{\Delta t}{2}(f_t+f_{t-\Delta t})$；BE：$x_t=x_{t-\Delta t}+\frac{\Delta t}{2}f_t$；$e\%=100\|\tilde{f}-f\|_2/\|f\|_2$ | [pdf:p4–p5] |

- **平台与基线**：64 核/128 线程 AMD Threadripper PRO 5995WX @ 2.70 GHz，EMTP®；对比 SEQ、CMX（默认 BARR）、CMX+SEM 及单处 SL2（$L=1\ \text{mH}, R=10^{-5}\ \Omega$，电容配 1 步延迟） [pdf:p1] [pdf:p5]。
- **算例一（Modified IEEE-34）**：24.9 kV、473 节点，4 聚合 FSC 风场（各 5×1.5 MW、平均值模型、$Q=0$）、2 异步机、4 PMSG、304 RLC、49 PI/RL、172 开关、15 分段线性非线性元件、4141 控制块；25 s，$\Delta t=50\ \mu\text{s}$，$t=12\ \text{s}$ WP1 100 ms 三相接地故障，3.03 iter/step，TR+BE；5 核为 Master + Slave 1(WP1)/2(WP2)/3(WP4)/4(WP3) [pdf:p5–p6 Fig. 5]。
- **算例二（详细风场）**：45 台 1.5 MW 全功率风机（平均值模型）分属 F1–F3 馈线，经 120/34.5 kV 主变入 120 kV 网；3619 节点、46 源、330 受控源、45 PMSG、2778 RLC、5 CP 缆、1602 开关、195 非线性元件（含分段指数避雷器）、55,387 控制块；4 s，$\Delta t=50\ \mu\text{s}$，$t=2\ \text{s}$ 场内 100 ms 三相接地故障，2.09 iter/step，TR；8 核为 1 Master + 7 Slaves [pdf:p6–p7 Fig. 10–11]。

| 算例 | 方案（核数） | 耗时 (s) | 加速比 | $e\%$ | 备注与源页 |
|---|---|---|---|---|---|
| 一（WP1 有功） | SEQ (1) | 324.31 | 1 | 0 | 参考解 [pdf:p5 Table 1] |
| 一 | CM2 (2) / CM3 (3) | 267.53 / 200.44 | 1.21 / 1.62 | 7.5e-3 / 7.3e-3 | [pdf:p5 Table 1] |
| 一 | CM4 (4) / CM5 (5) | 132.22 / 98.34 | 2.45 / 3.30 | 7.7e-3 / 7.2e-3 | BARR 较 SEM 快 2.7×；SL2 未报告，Fig. 6–8 振荡 [pdf:p5–p6] |
| 二（风场有功） | SEQ (1) | 1091.11 | 1 | 0 | 参考解 [pdf:p7 Table 2] |
| 二 | CM2 (2) / CM3 (3) | 970.21 / 732.92 | 1.13 / 1.49 | 0.006 / 0.008 | [pdf:p7 Table 2] |
| 二 | CM4 (4) / CM5 (5) | 591.63 / 491.94 | 1.84 / 2.22 | 0.018 / 0.007 | [pdf:p7 Table 2] |
| 二 | CM6 (6) / CM7 (7) | 333.97 / 228.97 | 3.28 / 4.77 | 0.017 / 0.020 | [pdf:p7 Table 2] |
| 二 | CM8 (8) | 181.30 | 6.02 | 0.040 | 均 $<0.05\%$；SL2 未报告，见 Fig. 12–13 [pdf:p6–p7] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 核心内容与回查时机 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. 1 | EPSR 252 (2026) 112312 与 IPST2025；离线 EMT、TLM 局限与 FMI-CM 动机 |
| [pdf:p2] | Sec. 1–2、Eq. (1)–(9)、Fig. 1 | 相对 [9,10] 四贡献；MANA 牛顿法、BDD/SBBD 矩阵与 Fig. 1 切割图 |
| [pdf:p3] | Sec. 2–3.1、Eq. (10)–(12)、Fig. 2 | Eq. (10)–(12)；Fig. 2 Master/Slaves 3 处 Barrier 流与负号微差 |
| [pdf:p4] | Sec. 3.2–3.4、Fig. 3–4、Eq. (13)–(15) | Fig. 3 四 DLL 单缓冲与图注微差；Fig. 4 LF 初始化；TR/BE 第 4 同步点 |
| [pdf:p5] | Sec. 4–4.1、Eq. (16)、Table 1、Fig. 5 | 术语、64 核平台、SL 参数；IEEE-34 清单、Table 1 与 Fig. 5 分区 |
| [pdf:p6] | Sec. 4.1–4.2、Fig. 6–10 | Fig. 6–8（SL2 vs CM5）；Fig. 9 TR+BE 与图注微差；BARR 2.7×；Fig. 10 |
| [pdf:p7] | Fig. 11–13、Table 2、Sec. 4.3–5 | Fig. 11 8 核三馈线切分；Table 2（6.02×）；Fig. 12–13；TLM+CM 讨论 |
| [pdf:p8] | Sec. 5、CRediT、Ref. 1–22 | 结论、作者分工、数据声明与 22 篇参考文献（含 Ref. 21 题名核对） |
