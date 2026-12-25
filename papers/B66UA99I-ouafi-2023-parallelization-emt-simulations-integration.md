# Parallelization of EMT simulations for integration of inverter-based resources

**作者**：M. Ouafi, J. Mahseredjian, J. Peralta, H. Gras, S. Dennetière, B. Bruned
**出处**：Electric Power Systems Research, Vol. 223, 109641
**年份**：2023
**DOI**：10.1016/j.epsr.2023.109641
**Zotero key**：B66UA99I
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 问题定位与方法机制
高比例逆变器型电源（IBR，风/光）使电路级 EMT 仿真耗时剧增；补偿法或状态空间节点法须改内核，矩阵并行 `[4]` 仅并行网络而控制仍串行 [pdf:p1 Sec. I]。本文基于 FMI 与信号量（semaphores），利用输电线/电缆模型（TLM）传播时延将主网（Master）与各 IBR 子网（Slaves，含电路与控制）解耦至多实例并行；仅靠外部 DLL 不改源码，在 EMTP® 验证并声称软件无关 [pdf:p1–p2 Sec. I–II]。

- **TLM 解耦与 DLL 打包**：解耦 TLM 拆为左右延迟历史电流源诺顿等效，无自然线处自动插单步长 stubline [pdf:p2 Sec. II]。1 主 2 从例由模板自动生成 8 DLL（每子网 Master/Slave 的 Device 与 Link 各一）并自动 FMI 打包；支持 GUI 手选或按标签自动分配风光场站 [pdf:p2 Sec. II, Fig. 1]。
- **异步信号量与双缓冲**：仅用异步通信，主从各持 1 信号量以 `Wait`/`Release` 同步共享内存；每链路配 Buffer 1/2 存 TLM 历史量并按步交替读写，无需锁即可防写冲突 [pdf:p2–p3 Sec. II, Fig. 1–2]。
- **多速率与潮流初始化**：子网可设小于主网的整数倍步长，连续求解至追齐主网再同步，期间主网数据不变 [pdf:p3 Sec. II]。$t=0$ 先对全网做三相不平衡潮流求解，自动分发至主网与各 IBR 子网（含控制系统）完成初始化 [pdf:p2–p3 Sec. II–III]。
- **非线性迭代与主网并行**：兼容 EMTP 非线性迭代（IGBT、变压器励磁），免打断控制代数环或加虚拟稳定元件；高迭代局限于风场子网且减少主网迭代 [pdf:p2 Sec. I]、[pdf:p4 Sec. III.B]、[pdf:p7 Sec. III.E]。主网可叠加 `[4]` 稀疏矩阵并行 [pdf:p4 Sec. III.B]。

### 1.2 验证边界与原文未报告项
- **边界**：4 例均属 Windows 11 CPU 离线 EMTP® 仿真（非实时/HIL）[pdf:p2–p3 Sec. I, III]；仅 Net-3 用厂家 DLL 非聚合详细风机，余 3 例为通用聚合模型（Net-4 全均值）[pdf:p3–p6 Sec. III.A–D]。主网残留 IBR 成瓶颈；Net-2 主网超 2 核及 Net-4 主网矩阵并行无新增益 [pdf:p4 Sec. III.B]、[pdf:p6 Sec. III.D]。异步 FMI 不支持单核多速率 [pdf:p4 Sec. III.A]；数据无权公开 [pdf:p7 Data availability]。
- **未报告**：全文无数学公式（无 MANA、TLM 历史电流或误差方程）与定量误差指标（仅波形目视比对）[pdf:p4–p6 Fig. 4, 6, 8]；未报内存、FMI 版本、信号量 OS API、迭代容差/次数、Net-3 扰动、Net-4 故障细节及 Comp 1 16 核映射 [pdf:p2–p6 Sec. II–III]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 双缓冲同步时序与通信规模
全文无编号方程；`Fig. 2` 图像定义主从步进序列（B1/B2 为 Buffer 1/2）[pdf:p3 Fig. 2]：
- M $t=0$（S 未启动）：Steady-state→Start/Release S；
- M $t=\Delta t$ / S $t=0$：M Solve→Write B1→Wait/Release S；S Steady-state→Wait/Release M；
- M $t=2\Delta t$ / S $t=\Delta t$：M Solve→Write B2→Wait/Release S→Read B2；S Solve→Wait M→Read B1→Write B2→Release M；
- M $t=3\Delta t$ / S $t=2\Delta t$：M Solve→Write B1→Wait/Release S→Read B1；S Solve→Wait M→Read B2→Write B1→Release M。

每条三相 TLM 每步传 3 M + 3 S 共 6 路信号；Net-4（60 核）共 $6\times 60=360$ 路 [pdf:p6 Sec. III.D]。

### 2.2 平台、算例与实测性能（TABLE I–V）
Windows 11 + EMTP®，单核为加速基准（通用风场近 2000 元件）；**Comp 1**：i7-11800H @ 2.30 GHz（8 核/16 线程）；**Comp 2**：Threadripper PRO 5995WX @ 2.70 GHz（64 核/128 线程）[pdf:p3 Sec. III]。

| 算例 | 元件与规模（节点、MANA、控制块） | 解耦与工况 | 平台、核数与耗时 / Speed-up |
|---|---|---|---|
| **Net-1** CIGRE `[14]` [pdf:p3–p4 Sec. III.A] | 4×300 MVA 聚合风场（2 FC+2 DFIG，仅 `WP_DFIG1` 详细 IGBT，余均值）、58 线、25 同步机、37 变、105 负荷；791 / $1244^2$ / 8016 | 自然 TLM；a/b 接地，2.25 s 跳闸；5 s | Comp 1 [pdf:p4 Table I]：1 核($10\ \mu\text{s}$) 714 s (1×)；2 核(WP 10/Grid 50 $\mu\text{s}$) 150 s (4.76×)。纯电网 10 vs 50 $\mu\text{s}$：280 vs 49 s（省 231 s） |
| **Net-2** 写实网 `[4,14]` [pdf:p4–p5 Sec. III.B] | 10 聚合详细 IGBT DFIG 风场、58 线、72 同步机、202 变；3611 / $5093^2$ / 15136 | 10 stublines；1 s a 相接地，1.58 s 重合闸失败跳闸；3 s，$10\ \mu\text{s}$ | Comp 1 [pdf:p5 Table II]：1 核 2340 s (1×)；11 核(1+10) 219 s (10.7×)；12 核(2+10，主网叠加 `[4]`) 162 s (14.4×) |
| **Net-3** Saint-Nazaire `[15]` [pdf:p4–p5 Sec. III.C] | 单 240 MW 区：40×6 MW 厂家 DLL 风机、40 条 33 kV 海缆、41 变、2 升压变接 225 kV 戴维南网；12353 / $18261^2$ / 64491 | 40 现有海缆解耦；DLL 强制 $4\ \mu\text{s}$；6.5 s（扰动未报） | Comp 2 [pdf:p5 Table III]：1 核 49672 s (1×)；41 核(1+40) 2037 s (24.38×)。聚合版 1822 s [pdf:p4 Sec. III.C] |
| **Net-4** 智利 CEN NPG [pdf:p5–p6 Sec. III.D] | 27 风 + 32 光伏（59 通用均值）、297 分布线 + 307 PI、48 变、57 同步机；6785 / $10664^2$ / 57708 | 16 stublines；1 s 故障（细节未报）；5 s，$50\ \mu\text{s}$ | Comp 1 [pdf:p6 Table IV]：1 与 16 核分别 604.35 s (1×)、302.09 s (2.00×)。Comp 2 [pdf:p6 Table V]：1、10、20、30、40、50、56、60 核依次 620.55 (1×)、496.13 (1.25×)、392.73 (1.58×)、288.22 (2.15×)、195.87 (3.16×)、102.14 (6.07×)、74.4 (8.34×)、65 s (9.55×)；60 核主网均 17 s、风场最大 12 s，余为 360 路通信 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容 | 直看原页场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | 作者机构、DOI、引言综述 `[1–9]` 与定位 | 核元数据与文献界定 |
| [pdf:p2] | Sec. I–II、**Fig. 1** | 相对 `[11–13]` 改进；**Fig. 1** 8-DLL 双缓冲架构 | 查 DLL 分层与双总线 |
| [pdf:p3] | **Fig. 2–3**、Sec. II–III.A | **Fig. 2**（嵌入图表，文本缺失）双缓冲时序；双机参数；**Fig. 3** Net-1 拓扑 | **必看页**：查 Fig. 2 状态机与 Fig. 3 |
| [pdf:p4] | Sec. III.A–C、**TABLE I**、**Fig. 4** | Net-1 拆解与 **TABLE I**；**Fig. 4** 功率/电流对比；Net-2/3 参数 | 看 Fig. 4 评估多速率波形 |
| [pdf:p5] | **Fig. 5–7**、**TABLE II–III**、Sec. III.D | **Fig. 5** Net-2 拓扑；**TABLE II**；**Fig. 6** 波形；**Fig. 7** Net-3；**TABLE III** | 看 Fig. 6 核 10 stublines 精度 |
| [pdf:p6] | Sec. III.D–E、**TABLE IV–V**、**Fig. 8** | 智利网与 60 核拆解；**TABLE IV–V**；**Fig. 8** 功率/电流对比 | 看 Fig. 8 核 16 stublines 精度 |
| [pdf:p7] | **Fig. 9**、Sec. III.E–IV、Refs `[1–16]` | **Fig. 9** 加速比曲线；结论、无延迟切分 `[7]` 展望与数据声明 | 看 Fig. 9 加速拐点 |
| [pdf:p8] | Refs `[17–19]` | 智利 CEN 转型路线图、系统强度与建模规范 | 溯源智利公开报告 |
