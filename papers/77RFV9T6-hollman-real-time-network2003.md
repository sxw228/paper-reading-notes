# Real Time Network Simulation With PC-Cluster

**作者**：Jorge Ariel Hollman, José Ramón Martí
**出处**：IEEE Transactions on Power Systems, Vol. 18, No. 2, May 2003
**年份**：2003
**DOI**：10.1109/TPWRS.2002.804917
**Zotero key**：77RFV9T6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：单机实时仿真在给定步长下节点受限，通用 Myrinet 集群随规模扩大成本高且复杂 [pdf:p1 Sec. I]。本文基于 UBC EMTP 仿真器 OVNI，提出按电网拓扑映射的商用 PC 集群架构及低成本自研 I/O 接口卡 [pdf:p1 Sec. I–II]。
- **分网解耦**：OVNI 结合预计算多拓扑 $[G^{-1}]$ 与 MATE（Multi Area Thevenin Equivalent）分网思想，借变电站间输电线行波延时时间解耦，各从机独立求解子网并仅交换线路历史项 [pdf:p1–p2 Sec. II, Fig. 1]。
- **主从调度与同步**：主机（Windows 95/98/NT）预处理、经并/串口或 TCP/IP 分发子网并配同步卡；从机运行 RTOS [pdf:p2 Sec. II-B, Fig. 2]。同步卡经 HUB 每步触发从机顺序执行：① 输出变量至模拟卡（原文误作 analog-to-digital card，据 Sec. II-B/Fig. 2 实为 D/A）；② 写历史项至接口卡；③ 读邻机历史项；④ 求解子网 [pdf:p2 Sec. II-A–B, Fig. 2]。1 步不同步即可致数值振荡与累积漂移误差 [pdf:p7 Sec. VI]。
- **IDE 双口 RAM 互联**：并口带宽不足，高速通用接口小块往返延迟高 [pdf:p3 Sec. III-A, Table I]。自研卡经主板 16-bit IDE 口接 2 颗主从 IDT7132/7142 双口 RAM（2 K × 16-bit），单次握手无延时读写 16 bit；双机分页读写并靠外部同步消除冲突 [pdf:p3 Sec. III-B–C, Fig. 4]、[pdf:p7 Fig. 12(b)]。
- **边界与未报告项**：
  - **线长与连接度**：跨机线行波延时须大于步长（50 μs 对应约 10 km）[pdf:p1 Sec. I]、[pdf:p6 Sec. IV]；不扩硬件时每从机至多连 2 邻机（单/双回三相线），实测均为链式拓扑 [pdf:p2 Sec. II-B, Fig. 2]、[pdf:p4 Fig. 6]、[pdf:p5 Fig. 8]、[pdf:p7 Sec. VI]。
  - **实测与外推**：受设备限制实测止于 5 PC（Case II）；6–20 PC 及 PIII 800 MHz 均系基于通信饱和的外推 [pdf:p4 Fig. 5]、[pdf:p6 Sec. V, Fig. 10–11]、[pdf:p7 Sec. VI]。
  - **未报告项**：分网为人工划分，自动分组在研 [pdf:p6 Sec. IV]；未报告同步与接口卡原理图、BOM 成本、同步抖动、Table II–III 内 $t_{\text{calc}}$、$t_{\text{com}}$ 与 D/A 拆分耗时、波形定量误差、算例参数/故障及继电器闭环实测 [pdf:p2–p5 Sec. II–IV]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式

- **采样奈奎斯特** [pdf:p4 Eq. (1)]：$f_{NY}=f_{\text{Sample}}/2=1/(2\Delta t)$；50 μs 步长使梯形法在 2 kHz 以下畸变 < 3% [pdf:p2–p3 Sec. III-A, III-C]。
- **恒定通信时间** [pdf:p4 Eq. (2)]：$t_C=n_L * T_L$（$n_L$ 单机最大邻机数，$T_L$ 单链路固有耗时），与总 PC 数无关 [pdf:p4 Sec. III-D]。
- **通信开销与加速比** [pdf:p6 Eq. (3)–(5)]：
  $$f_c \propto \frac{t_{\text{com}}}{t_{\text{calc}}}\ (3),\quad S_{\text{Cluster}}=f(t_{\text{SPC}},N,t_{\text{com}})\ (4),\quad S_{\text{Cluster}}=\frac{t_{\text{SPC}}}{t_{\text{PCC}}}\ (5)$$
  $t_{\text{com}},t_{\text{calc}}$ 为单机通信与计算时间（Eq. (3) 原图正比号印作 $\alpha$），$N$ 为从机数，$t_{\text{PCC}}$ 为集群最差步长，$t_{\text{SPC}}$ 为单 PC 步长（Eq. (4) 后正文误作集群步长）[pdf:p6 Sec. V]。

### 2.2 实验与硬件配置

- **硬件与算例**：Case I（78 节点/132 支路，3 PC）与 Case II（234 节点/349 支路，5 PC）测于 PII 400 MHz、Asus P3B 主板、64 MB RAM、Phar Lap TNT ETS 8.5 RTOS 与集群版 OVNI，含电源、单/耦合双回三相线、带 MOV 串补与戴维南等值（单机精度引述既有 Microtran 校核）；Table I 测于 Dell Pentium MMX 233 MHz [pdf:p3 Table I]、[pdf:p4–p5 Sec. IV, Fig. 6, Fig. 8]。
- **带宽与延迟**：50 μs 步长、3 路输出且未优化时要求 < 0.45 μs/byte [pdf:p2–p3 Sec. III-A, III-C]；DPM 存取 35 ns，IDE PIO mode 2 传 48 B 往返延迟约 3 μs，PCI 上 IDE 事务占 25 PCI 时钟（启动/周期/关闭延迟）[pdf:p4 Sec. III-E]。

### 2.3 核心量化表

**表 1：PC I/O 接口实测速率（Dell Pentium MMX 233 MHz）** [pdf:p3 Table I]

| I/O 接口 | 实测速率 | 位宽 [bits] | 三相输电线所需时间 |
|---|---|---|---|
| EPP/ECP (parallel) | 2.4 μs/byte [0.4 MB/s] | 8 | 57.6 μs |
| PCI-EPP/ECP (parallel) | 1.0 μs/byte [1.0 MB/s] | 8 | 24 μs |
| IDE | 0.3 μs/byte [3.3 MB/s] | 16 | 7 μs |
| SCSI | 0.3 μs/byte [3.3 MB/s] | 32 | 4 μs |

**表 2：Case I（3 PC）与 Case II（5 PC）单步耗时（PII 400 MHz）** [pdf:p5 Table II–III]

| 算例 | 架构/节点 | 每机节点数 | 单步总时间（含通信） | 模拟输出路数 |
|---|---|---|---|---|
| Case I | Single PC | 78 | 60.0 μs | 6 |
| Case I | Node I / II / III | 30 / 18 / 30 | 33.42 / 37.77 / 33.42 μs | 3 / 0 / 3 |
| Case II | Single PC | 234 | 162.0 μs | 6 |
| Case II | Node I / V | 54 / 54 | 45.34 / 45.34 μs | 3 / 3 |
| Case II | Node II / III / IV | 42 / 42 / 42 | 45.90 / 45.81 / 45.85 μs | 0 / 0 / 0 |

- **波形与外推**：Case I 同步长下单 PC 与集群三相电压重合无差异 [pdf:p5 Fig. 7]；Case II 2000 步中端节点（I, V）约 41–43.5 μs、中间节点（II–IV）约 43.5–45.5 μs（首页概称 45 μs，Table III 为 45.34–45.90 μs）[pdf:p1 Sec. I]、[pdf:p5 Table III]、[pdf:p6 Fig. 9]。外推 PIII 800 在 50 μs 内每机带 60 节点、3 路输出与 2 条三相双回链；无输出时 3 机以上饱和稳于 ~35 μs，20 机外推至 ~1000 节点（PII 400）与近 2000 节点（PIII 800，图注未明示步长）[pdf:p3–p4 Sec. III-C, Fig. 5]、[pdf:p6 Sec. V, Fig. 11]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 内容摘要 | 建议回查场景 |
|---|---|---|---|
| [pdf:p1] | Sec. I–II；Fig. 1 | 题录、DOI、OVNI/MATE 概述；Fig. 1 为 5-PC 与 MATE Links 图 | 核对题录、$[G^{-1}]$ 描述及 MATE 概念 |
| [pdf:p2] | Sec. II, III-A；Fig. 2–3 | 四步节拍与主从架构；Fig. 2 系统框图；Fig. 3 示波器实拍（10 kS/s, 5 ms/div, 61.16 Hz） | 核对同步触发、D/A 与 A/D 接线及波形 |
| [pdf:p3] | Sec. III-A–C；Table I；Fig. 4 | I/O 选型与 IDE/DPM；Table I 接口实测；Fig. 4 双口 RAM 框图 | **必看**：Table I 文本层缺失，核对原数 |
| [pdf:p4] | Sec. III-D–E, IV；Eq. (1)–(2)；Fig. 5–6 | 扩展性与延迟；Fig. 5 PIII 800 耗时柱图；Fig. 6 Case I 分网图 | **必看**：Eq. (1)–(2) 文本层缺失；查饱和 |
| [pdf:p5] | Sec. IV；Table II–III；Fig. 7–8 | 实测平台与定时表；Fig. 7 电压叠加（0–0.35 s, ±500 kV）；Fig. 8 Case II 分网 | **必看**：Table II–III 文本层缺失；核波形 |
| [pdf:p6] | Sec. IV–VI；Eq. (3)–(5)；Fig. 9–11 | 10 km 约束与加速比；Fig. 9 耗时波动；Fig. 10 加速比面；Fig. 11 1–20 机外推 | **必看**：Eq. (3)–(5) 文本层缺失；查抖动 |
| [pdf:p7] | Sec. VI, Ref., Bio；Fig. 12(a)–(b) | 结论（1 步不同步警示）、10 篇文献与简介；Fig. 12 机架与接口卡实拍 | 查看实验室机架与自研卡 PCB 实物 |
