# Detailed Device-Level Electrothermal Modeling of the Proactive Hybrid HVDC Breaker for Real-Time Hardware-in-the-Loop Simulation of DC Grids

**作者**：Ning Lin, Venkata Dinavahi
**出处**：IEEE Transactions on Power Electronics, Vol. 33, No. 2, pp. 1118–1134
**年份**：2018
**DOI**：10.1109/TPEL.2017.2685423
**Zotero key**：75JVEBMG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：单向主动式混合高压直流断路器（HHB）主断路支路（MB）含数百只 IGBT、RC/RCD 缓冲及避雷器（MOV），传统全尺度 EMT 模型矩阵庞大、难以 FPGA 实时 HIL；缩比模型（1–2 只两态开关且省缓冲）则丢失缓冲振荡及器件损耗与结温 [pdf:p1–p2]、[pdf:p4]。

**方法与机制**：1）**系统与保护**：单极三端 17 电平 MMC-MTDC（STN1 控功率，STN2/3 控直流电压），MMC 用 AVM 折算交流阻抗；LPR 含 VDP/OCP，顺序为撤 LCS 门极→经 Δt1≈2 ms 断 UFD→关断 MB→电流归零断 RCB [pdf:p2–p4]。2）**解耦与复用**：以 Vp–Js 耦合将 100 个 HHB 单元与走廊分离并均分 UFD/LCS/MOV；电容/电感用 TLM、线路用 Bergeron，直流场仅剩 2×2 网孔方程 [pdf:p4–p5]；假设串并联器件全同且同步，FPGA 仅实例化 1 单元内 1 只 IGBT 与 1 套热网代表整体，资源至少降两数量级 [pdf:p6]、[pdf:p9]、[pdf:p16]。3）**三级 IGBT 与 MOV**：Type-1（TSSM）为两态电阻，并内节点成 1 维标量式 [pdf:p6]；Type-2（CFM）通态用温漂分段线性电阻、关断用 LUT 电流源 IMB(t)，式 (16) 迁入热网后延迟由 >50 降至 38 Tclk [pdf:p7]、[pdf:p10]；Type-3（二阶 NBM）由 SaberRD 四阶模型经参数提取、雅可比消元（略 Gtailvd/Gtailvcge/GCce/Itaileq）及尾流/Rtail–Ctail 并行解耦，导纳阵由 ≥4×4 降至 3×3 [pdf:p7–p9]；MOV 幂律 10 段线性化缩减 N–R 迭代（原 >20 次）[pdf:p5]。4）**电热与硬件**：4 阶 RC 热阻按 TLM 支节离散，由 Ploss 求 Tj 并线性更新静态参数；算子由 Vivado HLS 生成 IP，N–R 判敛与 11 态机（S0–S10）用 VHDL 协调 [pdf:p9–p11]。

**边界、未报告项与源稿微差**：
- **边界**：仅单向 HHB 且假设串并联器件同步、均压均流与热全同；MMC 用 AVM，交流源与载波存 ROM [pdf:p2]、[pdf:p4]、[pdf:p11]。Type-1/2 在 100 MHz（≤2 迭代）实时运行；**Type-3 在 125 MHz（定 125 Tclk，≤3 迭代）慢于实时 3 倍** [pdf:p10–p12]、[pdf:p15]。CFM 查表波形不随缓冲自适应 [pdf:p7]、[pdf:p12]。
- **未报告项**：未报整系统总资源/BRAM、数据格式（仅 Fig. 8 标 32 bits）及各模型精确 Δt（仅称数百 ns 级，Type-1/2 实延 ~80 Tclk + ~100 ns 等待）；未列热网 Ri/τi、MOV 系数 kv/αv 与 Eq. (18) 常数 C；无样机实测 [pdf:p5–p12]、[pdf:p16]。
- **源稿微差**：① Sec. III-F 称 Table I 列热网系数 [pdf:p10]，实为 IGBT 温漂系数 k, p [pdf:p9]；② Eq. (2) 将 dUdc/dt 写为 Udc(t)−Udc(t−δt) 未除 δt [pdf:p3]；③ 限流电感 Fig. 1 为 L12/L13，Fig. 3(a) 为 L11/L12 [pdf:p3]、[pdf:p5]；④ 各图故障时刻不同（50/100 ms, 2/3 s）[pdf:p12–p15]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：直流场 2×2 阵与 MOV 式 iv=(vv/(kvVref))^αv·Iref、Vref=If,maxL/Δt2+Udc [pdf:p5–p6 Eq. (3)–(9)]；RCD Req=RsD+Δt/Cs，m 并联乘 m，两节点解、CFM 通态 Rss,i=1/ki(Tj)+bi(Tj)/(ki(Tj)IC) 及关断源替 GMB [pdf:p6–p7 Eq. (10)–(17)]；NBM 3×3 阵 G^I/J^I、iC=imos+iCcg+itail 与 4 阶 TLM 热网/温漂 y(Tj)=kTj+p [pdf:p7–p10 Eq. (18)–(34)]。

**实验配置**：Virtex-7 VC707（xc7vx485t：303,600 LUT、607,200 FF、2,800 DSP）经 DAC34H84 EVM 接 DPO 7054 [pdf:p9–p10]。参数：Prec=400 MW，Udc=200 kV，I1=2 kA，I2(3)1=1 kA，Zac=0.1+j11.3 Ω，Ce=500 μF；线 200 km（0.012 Ω/km, 0.106 mH/km, 0.296 μF/km）；HHB 100 单元（3×3 ABB 5SNA 2000K450300，4500 V/2000 A），Rs=10 Ω，Cs=30 μF，MOV 总 Vref=340 kV（单元 3.4 kV），Iref=2 kA，Te=25 °C [pdf:p4]、[pdf:p12]、[pdf:p16]。基线：SaberRD（igbt1_3x）与 PSCAD，Line 1 中点故障 [pdf:p12]。

**表 1：主要 FPGA 模块延迟与资源（xc7vx485t）** [pdf:p10 Table II]

|模块|延迟(Tclk)|LUT(%)|FF(%)|DSP(%)|
|---|---|---|---|---|
|HHB-1(100MHz,实时)|40(实~80)|5431(1.79)|2233(0.37)|23(0.82)|
|HHB-2(100MHz,实时)|38(实~80)|5032(1.66)|2662(0.44)|26(0.93)|
|HHB-3(125MHz,1/3实时)|67–125(定125)|14471(4.77)|6502(1.07)|106(3.79)|
|THERM/ITAIL|31/26|2893/1291|1779/737|15/5|
|ABCDQ/DQABC|77–78/75–76|4723/4628|3044/3041|34/34|
|MMC/DCYARD|38/43|6362/3235|4323/1984|35/18|

注：余模块（LPR/REC-INV/DCYARD-1/TL/MMC-AC-DC）延迟 4–35 Tclk、LUT 486–3588、DSP 2–17 [pdf:p10]。

**表 2：保护期 HHB 部件能耗（RC/RCD）** [pdf:p14 Table III]

|模型/基线|MOV(RC/RCD)|缓冲(RC/RCD)|MB(RC/RCD)|
|---|---|---|---|
|Type-1(TSSM)|3.075/3.114 MJ|24.0 kJ/7866.9 J|288.0/288.0 J|
|Type-2(CFM)|3.071/3.111 MJ|24.0 kJ/7866.0 J|622.9/428.8 J|
|Type-3(NBM)|3.231/3.254 MJ|23.9 kJ/8072.0 J|627.7/444.5 J|
|SaberRD|3.193/3.233 MJ|23.1 kJ/8258.3 J|633.8/442.1 J|

**瞬态与系统量化**：RCD 下 NBM/SaberRD 关断 tf≈1.6 μs、tr^v≈23 μs、峰损 ~37 kW、ΔTj≈0.08 °C（峰 26.14/26.16 °C），TSSM 则 tf≈0、Tj≈25 °C；RC 下 tr^v≈3.6 μs，NBM/CFM/SaberRD 峰损 496.4/459.5/526.8 kW、Tj 峰 26.70/26.64/26.80 °C（ΔTj≈0.7 °C），CFM 均 tf≈2.5 μs [pdf:p12–p13]。隔离 ~6 ms（Δt1≈2 ms, Δt2≈4 ms），整流站送地 ~1 GW，100 ms 内健康线稳接 2 kA；4 kA 下 1×1 MB 结温 ~55 °C（免冷），单管 LCS 3 s 超 100 °C 需 2×2 或外冷；缩比或 Rs=200 Ω 引振荡 [pdf:p14–p16]。

## 3. 视觉与证据地图（逐页回查索引）

|页|核心对象与回查内容|
|---|---|
|[pdf:p1]|元数据/Abstract/Sec. I：题名、DOI、缩写、背景。|
|[pdf:p2]|Sec. I–II-A：三级 IGBT 综述、三端系统与 AVM。|
|[pdf:p3]|Fig. 1, Eq. (1)–(2)：三端控保、HHB 6 态机、VDP/OCP。|
|[pdf:p4]|Fig. 2, Sec. III-A：缩比/全尺度/3×3/Vp–Js 与 5SNA。|
|[pdf:p5]|Fig. 3, Eq. (3)–(8)：TLM+Bergeron、2×2 阵、MOV。|
|[pdf:p6]|Fig. 4, Eq. (9)–(15)：Vref、RCD 离散、TSSM/CFM。|
|[pdf:p7]|Fig. 5, Eq. (16)–(21)：CFM、四/二阶 NBM 拓扑与式。|
|[pdf:p8]|Eq. (22)–(29)：诺顿化、参数提取、消元与 3×3 阵。|
|[pdf:p9]|Fig. 6–7, Table I, Eq. (30)–(33)：电热网/VC707/温漂。|
|[pdf:p10]|Table II, Eq. (34), Sec. IV：15 模块资源与定 125 Tclk。|
|[pdf:p11]|Fig. 8–9, Sec. IV：FPGA 流水双时钟图与 11 态机。|
|[pdf:p12]|Sec. IV–V-A：100/125 MHz、慢 3 倍、RCD/RC 正文。|
|[pdf:p13]|Fig. 10–11：RCD/RC 关断波形（HIL vs SaberRD/PSCAD）。|
|[pdf:p14]|Fig. 12–14, Table III：结温/MOV/振荡与能耗表。|
|[pdf:p15]|Fig. 15, Sec. V-B：三端电压/电流/功率 HIL vs PSCAD。|
|[pdf:p16]|Sec. VI, Appendix：结论与系统/HHB/IGBT 参数。|
|[pdf:p17]|References [8]–[47] 与作者简介。|
