# Fault Detection and Isolation in Low-Voltage DC-Bus Microgrid System

**作者**：Jae-Do Park, Jared Candelaria
**出处**：IEEE Transactions on Power Delivery, vol. 28, no. 2, pp. 779–787, Apr. 2013
**年份**：2013
**DOI**：10.1109/TPWRD.2013.2243478
**Zotero key**：KTMEQFWG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：LVDC 微电网级数少、同峰值电压电缆可输 $\sqrt{2}$ 倍功率且无集肤效应，但无自然过零、电弧难灭且缺标准 [pdf:p1–p2 Sec. I–II]。多端 VSC 直流故障时 IGBT 失控、反并联二极管成整流桥馈流，耐流仅约 2 倍满载 [pdf:p2 Sec. II]。交流跳闸与握手法致全网失电，熔断器/MCCB 不可自主重合且熔断器可致单极带电 [pdf:p2–p3 Sec. III-C]。本文提出快速检测并仅隔离故障段以保健全网络运行 [pdf:p1 Abstract]。

**方法机制**：
- **环形分段母线**：按设备将直流母线分段（Segment A/B/C），各设分段控制器，隔离故障段后由健全段供电 [pdf:p3 Fig. 3]。
- **主从差分检测**：每段 1 主 2 从控制器采样两端电流作差，越限即分断，与故障幅值及电源容量无关且免疫区外暂态与共模噪声 [pdf:p3 Sec. IV-A–B]、[pdf:p6–p7 Fig. 11]。
- **双向开关与续流**：正负极串双向开关 $S_{11}$–$S_{14}$（IGBT/IGCT），各极经 $D_{21}$–$D_{24}$ 与电阻（$R_2$–$R_5$）设对地续流；故障后 $S_{1x}$ 关断、$D_{2x}$ 导通，故障电流经电阻熄灭 [pdf:p3–p4 Fig. 4–5]。
- **充放电型 RCD 缓冲**：环形母线断路器两侧皆有线感，针对高 $di/dt$ 过压、非高频动作与双向电流需求，选用无振荡的充放电型 RCD [pdf:p4–p5 Fig. 6]。
- **接地**：对比 IEC 60364（TN/TT/IT）与四类直流接地，推荐近源单点平衡中点经电阻接地以抑环流、降电位并限流 [pdf:p5–p6 Sec. IV-D]。

**精确边界**：
- **已验证**：OrCAD/PSpice 仿真三节点 240 V 双极环形母线 Segment A 正极接地隔离与段 C 抗误动 [pdf:p5–p7 Sec. V]；约 6:1 缩比 20 V 单极台架实测正极接地隔离、灭弧与抑压 [pdf:p7–p8 Sec. VI]。
- **前置假设**：仿真为无压降刚性源、250 μs 动作且仅段 A 装保护 [pdf:p5–p6 Sec. V]；实验无线阻、未缩减 RCD、DSP 直采模拟量未建数字通信 [pdf:p7–p8 Sec. VI]；开关贴近接入点缩死区 [pdf:p3 Sec. IV-B]。
- **未涵盖/未报告**：无极间短路波形（仅示意）[pdf:p4 Fig. 5]；无 VSC 模型、自动重合闸、多段并发故障与分布式通信 [pdf:p4 Sec. IV-B]、[pdf:p8 Sec. VI]；仿真未报 $R_{LD}$、步长与阈值 [pdf:p5–p6 Table I]；导通损耗、故障穿越与测距为待解挑战 [pdf:p9 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- 分流与故障电流：$i_{line}=i_{load}+i_{fault}$ [pdf:p2 Eq. (1)]；$i_{fault}(t)=\frac{V_s}{R_{eq}}(1-e^{-\frac{R_{eq}}{L_{eq}}t})+\frac{V_s}{R_c}e^{-\frac{t}{R_c C_{eq}}}$（$V_s$ 线压，$R_{eq}$/$L_{eq}$ 等效阻感，$R_c$/$C_{eq}$ 电容 ESR/容值）[pdf:p2 Eq. (2)]。
- 差分与续流：$i_{diff}=i_{in}-i_{out}$ [pdf:p3 Eq. (3)]；$i_{fault}(t)=\frac{V_s}{R_{eq}}e^{-\frac{R_{fw}}{L_{fw}}t}$（$R_{fw}$/$L_{fw}$ 续流阻感）[pdf:p4 Eq. (4)]。
- RCD 设计：$W_l=\frac{1}{2}L_l I_o^2$ [pdf:p5 Eq. (5)]，$W_c=\frac{1}{2}C_s V_{\max}^2$ [pdf:p5 Eq. (6)]，$C_s=\frac{L_l I_o^2}{2V_{\max}^2}$ [pdf:p5 Eq. (7)]（$V_{\max}$ 允许超 $V_{DC}$ 过压），$R_s<\frac{2}{C_s}\cdot\frac{100}{N}\cdot\Delta T$ [pdf:p5 Eq. (8)]（$\Delta T$ 内放能 $N\%$）。

**实验与仿真配置（页图核对）**：
- **仿真**：PSpice 三节点 240 V（±120 V）环形母线，源 1 中点经 $R_G$ 接地、源 2 直接地，各段两节集中 RLC；仅段 A 设 4 开关（U9–U11, U13）、4 组 RCD 与 4 条续流；1 ms 闭合 U3 触发段 A 正极 100 m 接地故障 [pdf:p5–p6 Fig. 7]。
- **实验**：20 V 单极台架，双通道 30 V/3 A Instek GPC-3030D 作电源与储能，12.5 Ω 负荷；正极串 3×15 μH、6×220 pF；2 个 IXYS 600 V IGBT（IXGN60N60C2D1）作双向开关（同型作故障开关）；源 #1 侧单条 IR T40HF60 + 2 Ω 续流；RCD 10 μF/12 Ω/T40HF60；TI TMS320F28335 DSP 采 Tektronix（原文 Tektronics）A622 经 LPF 信号、HCPL-3120 驱动 [pdf:p7 Fig. 12–13]。

**表 1：仿真参数**（[pdf:p6 Table I]、[pdf:p5 Sec. V]）

| DC Bus 参数 | 数值 | DC Bus/RCD/补充 | 数值 |
|---|---|---|---|
| Bus voltage | 240 V | Fault location $d$ | 100 m |
| Cable cross-section area | 241.9 mm² | Ground resistance $R_G$ | 0.5 Ω |
| Unit resistance $R_u$ | 121 mΩ/km | Freewheeling resistance $R_{fw}$ | 1 Ω |
| Unit inductance $L_u$ | 0.97 mH/km | RCD Resistance $R_s$ | 10 Ω |
| Unit capacitance $C_u$ | 12.1 nF/km | RCD Capacitor $C_s$ | 10 μF |
| Segment length $l$ | 200 m | 故障/动作/$R_{LD}$ | 1 ms/250 μs/未单列 |

**表 2：仿真与实验结果**（原文实印值）

| 指标 | PSpice 仿真 [pdf:p5–p7 Sec. V] | 硬件实验（约 6:1）[pdf:p7–p8 Sec. VI] |
|---|---|---|
| 控制/规模 | 250 μs 动作假设；正极 120 V | 100 μs ISR、20% 阈值；20 V/20 W |
| 无保护电流 | 0.5 ms 后源侧达 180 A | 峰值约 40 A（数百 μs），后限流 3 A×2（共 6 A） |
| 隔离与恢复 | 电流归零、负荷压复；段 C $i_{in}=i_{out}$ | 约 100 μs 灭弧归零，负荷压复 |
| RCD 抑压 | 关断过压显著抑低（未报峰值） | $V_{CE}$ 过冲振荡显著抑制（未报峰值） |

**原稿口径注记**：(1) [pdf:p6 Sec. V] 称 Fig. 10 为 $S_{13}$，[pdf:p7 Fig. 10] 实印 $S_{11}$；(2) [pdf:p5 Eq. (5)–(6)] 后 Eq. (7) 实印分母多系数 2（$C_s=\frac{L_l I_o^2}{2V_{\max}^2}$）；[pdf:p3 Fig. 4] 与 [pdf:p4 Fig. 5] 续流电阻标 $R_2$–$R_5$、电源拼 `Soruce`；(3) [pdf:p7 Sec. VI] 写 12.5 Ω 下两源各供约 1 A，[pdf:p8 Sec. VI] 写源供 20 W (20 V, 1 A) 且储能监测电压，Fig. 14 标 `1A normal load current`；正文记瞬态峰值约 40 A，Fig. 14 单侧 $i_1$/$i_2$ 纵轴量程 -20 至 30 A [pdf:p8 Fig. 14]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I–II, Fig. 1 | 题录、DOI、背景与微电网图 | 核对元数据与边界 |
| [pdf:p2] | Sec. II–III, Fig. 2, Eq. (1)–(2) | LVDC 优势、VSC 馈流、故障与电流式 | 核对故障模型与综述 |
| [pdf:p3] | Sec. III-C, IV-A–B, Fig. 3–4, Eq. (3) | 器件对比、环形框图、段 A、差分式 | 核对主从与 $S_{1x}$/$D_{2x}$ |
| [pdf:p4] | Sec. IV-B–C, Fig. 5, Eq. (4) | 极地/极间四图、续流式、缓冲对比 | 核对路径与 Eq. (4) |
| [pdf:p5] | Sec. IV-C–D, V, Fig. 6, Eq. (5)–(8) | 两类 RCD、设计式、接地、仿真开篇 | 核对 RCD 与 Eq. (5)–(8) |
| [pdf:p6] | Sec. V, Fig. 7–8, Table I | PSpice 电路、Table I、源/负荷电流 | 核查接地、RLC、Fig. 8 |
| [pdf:p7] | Sec. V–VI, Fig. 9–12 | 负荷压/续流、过压($S_{11}$)、段 C、实验图 | 核对不误动、过压、接线 |
| [pdf:p8] | Sec. VI–VII, Fig. 13–16 | 实物照、实验电流/压/续流、$V_{CE}$ | 核查实物与 Fig. 16 `× 10^-3 msec` |
| [pdf:p9] | Sec. VII, Refs [1]–[31], Bios | 结论（三挑战）、31 篇文献、简介 | 追溯 [8]–[12]、[25]–[31] |
