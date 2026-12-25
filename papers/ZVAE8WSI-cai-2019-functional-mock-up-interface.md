# Functional Mock-Up Interface Based Parallel Multistep Approach With Signal Correction for Electromagnetic Transients Simulations

**作者**：Ming Cai, Jean Mahseredjian, Ulas Karaagac, Ali El-Akoum, Xiaopeng Fu
**出处**：IEEE Transactions on Power Systems, Vol. 34, No. 3, pp. 2482–2484（Letter，PESL-00287-2018）
**年份**：2019
**DOI**：10.1109/tpwrs.2019.2902740
**Zotero key**：ZVAE8WSI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：3 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

面向含高压直流与风电控制的电磁暂态（EMT）离线仿真加速，本文改进作者 FMI 2.0 并行多步长协同方法 [5] [pdf:p1 Abstract, Sec. I]：原并行异步仅限等步长，多步长从节点空闲引入滞后误差 [pdf:p1 Sec. I–II-A]。

**两项改进**（`FMI2_Link_Master` 与 `FMI2_Link_Slave` 经 `Co-simulation bus` 及 `SemMaster`/`SemSlave` 内存解耦，术语见 [5] [pdf:p1 Sec. I–II-A]）：
1. **并行多步长异步同步**：按主从步长 `Δt_m`、`Δt_s`（原文 `Δt_master`、`Δt_slave`）分三类 [pdf:p1 Sec. II-A]：① `Δt_m = Δt_s` 沿用 [5]，主从交替等/放信号量并行推进 [pdf:p1 Fig. 1]；② `Δt_m < Δt_s` 时，主节点在 `fmi2DoStep` 等 `SemMaster` 后若 `t_m < t_s` 则自放 `SemMaster`（跳过 `Release SemSlave`）追赶，追平再放 `SemSlave` 并行 [pdf:p2 Fig. 2]；③ `Δt_m > Δt_s` 时，若 `t_m > t_s` 则循环放 `SemSlave` 并等 `SemMaster` 令从节点追赶，追平再放一次 `SemSlave` 并行 [pdf:p2 Fig. 3]。
2. **线性外推信号校正（SC）**：在 `getFMUOutputs` 内面向浮点输出实现；大步长从节点空闲致读出值与前步相等时触发线性外推，否则更新两步缓存 [pdf:p2 Sec. II-B, Eqs. (1)–(3)]。

**验证边界与未报告项**：
- **已验证**：多核 CPU 离线仿真；主网留主节点（5 μs），仅风机控制作从节点；验证等步长异步及 `Δt_m < Δt_s`（整数比 10、20）[pdf:p2 Table I, Sec. III-A] [pdf:p3 Sec. III-B]。
- **未验证/未报告**：① `Δt_m > Δt_s`（Fig. 3）无数值验证 [pdf:p2 Fig. 3, Table I]；② 线性外推显式公式未给出，SC 限浮点信号，未论离散信号及稳态恒值触发边界 [pdf:p2 Sec. II-B]；③ 无 RMSE 等定量误差、绝对耗时与加速比数值表，未说明 Fig. 7 是否启 SC 及开销 [pdf:p3 Figs. 5–7]；④ 宿主 EMT 软件版本、OS、绑核、电网拆分、非整数步长比及异构从步长未报告 [pdf:p2–p3 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

**信号校正公式**（`getFMUOutputs` 中，`y_slave` 为 t = T 时刻 n 维浮点输出，`y_extrapol` 为 2n 维缓存）[pdf:p2 Sec. II-B]：
- Eq. (1)：`y_extrapol = [y_slave(T - Δt_s), y_slave(T - 2Δt_s)]` [pdf:p2 Eq. (1)]。
- 触发与更新：从节点空闲且 `y_slave = y_extrapol[1:n]` 时外推（公式未单列）；否则按 Eq. (2) `y_extrapol[n+1:2n] = y_extrapol[1:n]` 与 Eq. (3) `y_extrapol[1:n] = y_slave` 更新 [pdf:p2 Eqs. (2)–(3)]。

**基准系统与测试工况**：
- **网络（Fig. 4）**：3 条风电馈线（`F1`–`F3`）经集电网与 `120/34.5 kV` 升压变（`WF_substation`）接 `BUS1`（`Vccp`），经双回线及 `BUS0`/`BUS2`/`BUS4`（带 `TR2`、`Load`）连 `120 kV RMSLL` 戴维南等值系统；风机采用 [4] 详细模型（单机控制 **2,235** 模块）；经多相不平衡潮流初始化，电网步长 **5 μs** [pdf:p2 Fig. 4, Sec. III–III-A]。
- **平台与实验**：24 核 PC（Intel Xeon E5-2650 v4）[pdf:p3 Sec. III-B]。精度组（Sec. III-A）：4 台风机（`F1` 2、`F2`/`F3` 各 1），时长 **10 s**，t = 5 s 施 **0.15 s** 三相故障（`ACfault0`），测有功（Fig. 5）与 `34.5 kV` a 相电压（Fig. 6）[pdf:p2–p3 Sec. III-A]。测速组（Sec. III-B）：时长 **2 s**，从节点 **10–45**，对单核 `Original Case` 绘加速比（纵轴 **2–14**，Fig. 7）[pdf:p3 Sec. III-B, Fig. 7]。

**场景配置与结果**（还原自嵌入图片 Table I [pdf:p2 Table I] 及 Sec. III [pdf:p3 Figs. 5–7]）：

| 场景 | 模式 | 控制 Δt (μs) | 来源 | 验证事实（电网 Δt = 5 μs，10–45 从节点） |
|---|---|---|---|---|
| Original Case | N/A（单核） | 5 | 基线 | 精度参考波形与加速比基准（1×） |
| Scenario 1 | Asynchronous | 5 | 原方法 [5] | 加速比高于同步（4–5），低于多步长异步 |
| Scenario 2 | Asynchronous | 50 | 本文新增 | 加速比次高，优于原方法全场景（1、4、5） |
| Scenario 3 | Asynchronous | 100 | 本文新增 | 精度同 5，启 SC 贴近参考（Figs. 5–6）；加速比最高（未列表） |
| Scenario 4 | Synchronous | 50 | 原方法 [5] | 5 种协同场景中加速比最低 |
| Scenario 5 | Synchronous | 100 | 原方法 [5] | 精度同 3，启 SC 显著改善（Figs. 5–6）；加速比低于异步 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 核心内容 | 建议直看原页图 |
|---|---|---|---|
| [pdf:p1] | 元信息、Abstract、Sec. I–II-A、Fig. 1 | 印刷页 2482；作者/DOI 与动机；`Fig. 1` 等步长异步框图 | 核对单位与基础信号量交互 |
| [pdf:p2] | Sec. II-A–B、Eqs. (1)–(3)、Sec. III–III-A、Figs. 2–4、Table I | 印刷页 2483；`Figs. 2–3` 同步流程图；`Eqs. (1)–(3)`；**`Table I`（嵌图）**；`Fig. 4` 网络图 | 必看：`Table I` 文本层缺失；核查 `Figs. 2–3` 分支流向与 `Fig. 4` 接线及故障点 |
| [pdf:p3] | Sec. III-A–B、Sec. IV、Figs. 5–7、Refs [1]–[6] | 印刷页 2484；`Fig. 5` 有功与 `Fig. 6` 34.5 kV 电压（含放大）；`Fig. 7` 加速比曲线；结论 | 必看：核查 SC 开关波形差异（`Figs. 5–6`）与加速比曲线（`Fig. 7`） |
