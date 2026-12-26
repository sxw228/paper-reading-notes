# De-Risking the First Multivendor HVdc Project Using Real-Time Hardware-in-the-Loop Simulation: Electromagnetic Transient and Real-Time Simulations Are Crucial

**作者**：Sèbastien Dennetière, Pierre Rault, Kamran Sharifabadi, Nemanja Krajisnik, Torsten Priebe, and Pehr Hjalmarsson
**出处**：IEEE Power & Energy Magazine, September/October 2024, pp. 73–86
**年份**：2024
**DOI**：10.1109/mpe.2024.3393945
**Zotero key**：4N3I7MTX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
挪威北海 Johan Sverdrup 二期首次将两厂商、不同拓扑的 VSC-HVdc（Hitachi Energy 两电平 HVdc1、Siemens Energy MMC HVdc2）并联供电并共同构网（一次 V/f 控制）[pdf:p1–p2 背景] [pdf:p14 结论]。需在保密、少改已商运 HVdc1 软件及 2 天窗口下，消除交互并完成并列调试 [pdf:p1 导语] [pdf:p8 变更] [pdf:p11 窗口]。

### 方法机制
1. **无站间直连通信的分层控制**：各海上站独立做 $P/f$、$Q/V_{\text{ac}}$ 一次下垂，无受限时按 1/3:2/3 分有功，无功因 110/33 kV 变压降无法同比例分担 [pdf:p3–p4 一次]。RTE international 设计、Kongsberg Maritime 实现的全局 PMS 执行二次控制（5–10 s），借过载互助补偿下垂复频分功、借无功反馈就地消纳以减 RP–P2 海缆无功流，并管并解列与切负荷 [pdf:p3–p6 二次] [pdf:p14 结论]。
2. **第三方主导的离线黑盒 EMT + 实时 HIL 互补**：第三方集成厂商黑盒（HVdc1 竣工版、HVdc2 初步版）与海上精细网，按 >3,000 工况矩阵 2 年迭代 10 轮 [pdf:p6–p7 离线]；再建约 180 m² 实时室，以 RTDS 连分室隔离的三方 C&P 实物副本（远程更新取数），弥补离线 10–30 s 时窗、慢速顺控与 SCADA/PMS 缺失，并做规程、耗时评估与 HMI 培训 [pdf:p7–p9 HIL] [pdf:p11–p12 培训]。
3. **三步现场调试**：先借 HVdc1 双套硬件（System A/B）冗余满产热切换测改造；次于 HVdc2 单机后测并列、PMS 与 SyncRelay 同期；终行首次互联与 6 类实测 [pdf:p12–p13 调试]。

### 精确边界条件
- **已验证范围**：5 主平台 + 4 卫星平台孤岛网；离线 >3,000 工况（约 500 故障，示 200 ms 海上单相与陆上 30% 残压三相接地）；HIL 三方副本闭环；现场通过 6 类并列/跳闸/并 40 MVA 应急机试验 [pdf:p2–p3 电网] [pdf:p7–p13 验证]。
- **显式前置条件**：陆上共接 Kårstø 300 kV、海上经 P2 110/33 kV 变互联；并列后 PMS 须数秒内切负荷分配防发散；HVdc1 在线改依赖 System A/B 冗余；多厂商协同依赖保密隔离并接受简洁改动折中 [pdf:p2–p5 前提] [pdf:p8 保密] [pdf:p12 冗余] [pdf:p14 折中]。
- **本文未涵盖或未报告**：黑盒下未做小信号特征值分析；未报离线软件名、离线/实时步长、RTDS 机型板卡、开关频率/子模块数、具体 $K_P$/$D_Q$ 与内部 C&P 参数；HVDCA/B 归属未披露；无 HIL 波形对比及长期统计 [pdf:p6 黑盒] [pdf:p7–p11 仿真]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与控制结构
原文无独立编号方程，核心控制律以框图给出 [pdf:p3–p5 框图]：
- **一次下垂（Fig. 4）**：$P/f$ 控制 1 将滤波 $P_{\text{ac}}$ 与 $P_{\text{ac}}^{\text{ref}}$ 差乘 $K_P$（Hz/MW）得 $\Delta F$，合 $\text{freq}^0$ 经 $2\pi/s$ 得相角；$P/f$ 控制 2 由 $(\text{freq}^0-\text{freq})/K_P$ 得 $P_{\text{ac}}^{\text{ref}}$，经 PI 叠加 $V_{\text{PCC}q}$ 驱动 PLL 相角 $\theta$；$Q/V$ 控制 1 综合无功下垂（$D_Q$，kV/Mvar）与电压偏差送 PI，叠加滤波 $I_q^{\text{meas}}$ 出 $V_d^{\text{ref}}$（注：4(c) 左上两路均误印 $Q_{\text{ac}}^{\text{ref}}$）[pdf:p3–p4 Fig. 4]。
- **二次有功分配（Fig. 7）**：`Pmeas_JS1/2` 滤波求和得 `Pmeas_tot`，乘 `K_JS1/2`（附表记 `KP_JS1/2`）经 `Pcap_JS1/2` 限幅；限幅差 `OverLoad_JS1/2` 交叉加至对端，二次限幅出 `Pref_JS1/2` [pdf:p5 Fig. 7]。

### 实验与系统配置
- **实际网与平台**：斯塔万格西约 155 km，陆上 Kårstø/Haugsneset，海上 110 kV 连 P2 及 Edvard Grieg、Ivar Aasen、Gina Krog、Sleipner Gudrun；离线含黑盒 + 聚合负荷/详细燃机/频变电缆；HIL 隔离部署 Hitachi（图 9(c) 见 ABB 标）、Siemens、Kongsberg 副本及实景 HMI [pdf:p2–p3 Fig. 1–3] [pdf:p6 离线] [pdf:p8–p9 Fig. 8–9] [pdf:p12 Fig. 12]。
- **通用算例（Fig. 5–6）**：JS1（100 MVA/33 kV/Vdc 160 kV）与 JS2（200 MVA/110 kV/Vdc 160 kV），60 Hz，$t=10\text{ s}$ 加 50 MW/Mvar 阶跃（注：6(b) 误印 `AC Voltage (kV)` 实为 0.92–1.02 pu，`Relative Power (pu)` 实指无功）[pdf:p4–p5 Fig. 5–6]。

### 核心量化表

| 项目 | 对象/条件 | 原文量化值或结果 | 口径注记 | 物理页 |
|---|---|---|---|---|
| HVdc1 | Hitachi（Light） | 100 MW 两电平，±80 kV/200 km，33 kV PCC，2019 Q3 | 含谐波滤波器 | [pdf:p2–p4 HVdc1] |
| HVdc2 | Siemens（Plus） | 200 MW MMC，±80 kV/200 km，110 kV PCC，2022 年底 | P2 110/33 kV 互联 | [pdf:p2–p4 HVdc2] |
| 海上负荷 | 实际海上网 | 110 kV 海缆 ≤64 km；电机 ≤7 MW，变频 ≤19 MW，应急机 40 MVA | 另并 1 台燃机 | [pdf:p2–p3 负荷] [pdf:p13 应急机] |
| 二次控制 | PMS 全局 | 时间常数 5–10 s；并列后数秒切入负荷分配 | 防下垂发散 | [pdf:p4 PMS] |
| 离线 EMT | 黑盒矩阵 | >3,000 工况（约 500 故障），2 年 10 轮；时窗 10–30 s | 软件/步长未报 | [pdf:p7 矩阵] [pdf:p9 故障] |
| 实时 HIL | 副本实验室 | 约 180 m²，RTDS + 三方隔离机房与远程访问 | 机型/步长未报 | [pdf:p8–p9 HIL] |
| 海上故障 | 离线 Fig. 10 | 110 kV 单相 $t=15.5\text{ s}$/200 ms；<300 ms 全恢复，100 ms 复压 | 无闭锁；A/B 匿名 | [pdf:p9–p10 Fig. 10] |
| 陆上故障 | 离线 Fig. 11 | Kårstø 三相 30% 残压 200 ms；清除后 <300 ms 复压 | 无闭锁；双链续送 | [pdf:p10–p11 Fig. 11] |
| 现场调试 | Fig. 13–14 | 2 天窗口；6 类试验全通；HMI 示 60.00 Hz、33/110 kV | 微差：p14 称 40 MW（1/3:2/3），Fig. 14 示 40.0/40.2 MW、10+31 MW | [pdf:p11 窗口] [pdf:p13–p14 Fig. 13–14] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名版权 | 原题、副标题、6 作者、DOI、2024 年 9/10 月刊 | 核题录与 `Sèbastien` |
| [pdf:p2 场址] | Fig. 1–2 | 北海区位、LQ/P1/DP/RP/P2 实景、容量与海缆 | 查平台与两期参数 |
| [pdf:p3 接线] | Fig. 3 | 300/110/33/11/13.8 kV 单线图、4 卫星平台与燃机 | 核接线与联络点 |
| [pdf:p4 控制] | Fig. 4–5 | 一次下垂框图（4(c) 误印 $Q_{\text{ac}}^{\text{ref}}$）与算例接线 | 查下垂与 $K_P$/$D_Q$ |
| [pdf:p5 响应] | Fig. 6–7 | 50 MW/Mvar 阶跃（6(b) 轴标笔误）与二次框图/表 | 查互助与 `K_JS`/`KP_JS` |
| [pdf:p6 机理] | 纯文字 | 交互三分类、小信号/大干扰定义与黑盒限制 | 查分类与建模边界 |
| [pdf:p7 方法] | 纯文字 | >3,000 矩阵、2 年 10 轮迭代与 HIL 四动因 | 查时窗与 HIL 互补 |
| [pdf:p8 布局] | Fig. 8 | 180 m² 三方隔离机房、RTDS、远程接入与变更追踪 | 核保密布局与 RTDS |
| [pdf:p9 实拍] | Fig. 9 | PMS/RTDS、HVdc2、HVdc1 屏柜；500 故障（误引 Fig. 2） | 看副本与故障设定 |
| [pdf:p10 海故] | Fig. 10 | 横排海上单相故障 HVDCA/B 曲线（纵轴 `pu` 倒置） | 核海上穿越与时序 |
| [pdf:p11 陆故] | Fig. 11 | 横排 Kårstø 30% 残压三相波形；2 天窗口与 HIL 准备 | 核陆上穿越与窗口 |
| [pdf:p12 实训] | Fig. 12 | 实景 HMI 与仿真器屏；HVdc1 System A/B 热切换 | 核冗余切换与实训 |
| [pdf:p13 现场] | Fig. 13–14 | 三同期点、6 类试验与 60.00 Hz/10+31 MW HMI | 核同期与 40 vs 41 MW |
| [pdf:p14 结论] | 纯文字 | 四条工程经验、7 篇延伸阅读与 6 作者单位 | 核作者单位与经验 |
