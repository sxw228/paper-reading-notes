# Research and Application of Small Time-step Simulation for MMC VSC-HVDC in RTDS

**作者**：Kaijian Ou, Trevor Maguire, Bruce Warkentin, Yuan Chen, Yi Zhang, Rick Kuffel, Zexiang Cai, and Lin Guan
**出处**：2014 International Conference on Power System Technology (POWERCON 2014)（Chengdu, 20–22 Oct. 2014, Paper No CP2891, pp. 877–882）
**年份**：2014
**DOI**：10.1109/powercon.2014.6993901
**Zotero key**：8XZHBRJ7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
RTDS 中传统大/小电导开关建模在每次状态切换时都会改变节点电导矩阵 G 并触发求逆，难以支撑 2 μs 级 MMC 小步长实时 EMT 仿真 [pdf:p1 Sec. 1]。本文提出恒定电导 L/RC 开关等效模型及其基于 Xilinx ML-605 FPGA 的 RTDS MMC 阀实现方案 [pdf:p1–p4]。

### 方法机制
1. **恒定电导开关与参数整定**：导通（短路）近似为电感 L、关断（开路）近似为串联 RC，经梯形积分化为诺顿等效电导与历史电流源（g_sc、I_Hsc 与 g_oc、I_Hoc）[pdf:p1–p2 Fig. 1]。联立三项约束——通断电导相等（避免重求 G 逆矩阵，切换仅改历史电流注入）、一通一断串联 RLC 支路具指定阻尼因子 δ、单周期人工损耗 E_total 最小——闭式求得 R、L、C [pdf:p2–p3 Sec. 4]。
2. **FPGA 硬件与光纤互联**：单块 ML-605（MMC-GTFPGA）含通信接口、3 阀模块（每阀多条 PPath 支路）与 Dommel 求解器；单站由 MMC-GTFPGA、CTRL-FPGA 与 PB5 协同，PB5 跑上层控制，FPGA 负责电容排序与底层触发；MMC-GTFPGA 经 1 根光纤连 PB5，经 Aurora 光纤（每阀 2 根 / 单卡 3 对双向光纤）连 CTRL-FPGA 或物理控保屏柜 [pdf:p3–p4 Fig. 3–Fig. 5]。
3. **统一约 2.5 μs 小步长**：（1）梯形法频域表达充分；（2）MMC 单 SM 仅切约 1/200 交流电压且主流控制器触发间隔约 10 μs，无需 0.5 μs；（3）阀、电抗器、变压器及二次谐波滤波器宜同小步长联解，避免 0.5 μs 阀与 30 μs 网络交互失真；（4）PB5 与 FPGA 同跑约 2.5 μs，经半小步长行波 t-line（可吸收部分桥臂电抗器电感）耦合以提升近端故障稳定性；（5）标准支持每阀 512 SM 与多种内部故障 [pdf:p4–p5 Sec. 7]。

### 精确边界条件
- **已验证范围**：两端 MMC-HVDC（6144 SM，换流站跑小步长、交流与变压器外侧跑常规步长，配简化 DQ 原型控制）与同电路同控制 PSCAD 对比，仅图示直流电压阶跃与功率反转波形 [pdf:p5–p6 Fig. 6–Fig. 10]；照片展示 4 端物理控保闭环系统 [pdf:p4 Fig. 5]。
- **显式前置条件**：整定依赖编译所得 Δt 及用户指定的 δ∈[0.7, 1.33]、v_block、i_conduct，阻抗界基于 δ≈1、Δt≈2 μs 与 f≤10 kHz [pdf:p3 Sec. 4]；PB5 与 FPGA 同跑约 2.5 μs 并经半步长 t-line 耦合 [pdf:p4–p5 Sec. 7]；DQ 原型控制非工程控保 [pdf:p5 Sec. 8]。
- **本文未涵盖或未报告**：未报告 SM 拓扑（半桥/全桥）、两端算例电气/控制参数及常规步长值；未报告 FPGA 资源占用、主频与流水线周期；稳态、解锁启动及交/直流故障 4 工况波形、全部定量误差、4 端实测与内部故障结果均未报告 [pdf:p3–p6]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按页图逐像素核验）
- **恒定电导与阻尼约束**[pdf:p2 Eq. (1)–(5)]：
  $$\frac{2L}{\Delta t}=R+\frac{\Delta t}{2C},\quad \frac{I(s)}{U(s)}=\frac{s}{L\left(s^2+s\frac{R}{L}+\frac{1}{LC}\right)},\quad 2\delta\omega_n=\frac{R}{L},\quad \omega_n=\frac{1}{\sqrt{LC}}\Rightarrow 2\delta\frac{1}{\sqrt{LC}}=\frac{R}{L}$$
- **人工损耗与极小值**（原稿电容项印作 $Cv_{block}^2$）[pdf:p3 Eq. (6)–(7)]：
  $$E_{total}=E_{sc}+E_{oc}=\frac{1}{2}Li_{conduct}^2+Cv_{block}^2,\quad Cv_{block}^2=\frac{1}{2}Li_{conduct}^2$$
- **L、C、R 与频域电抗**（$k=\delta+\sqrt{\delta^2+1}$、$Z_b=v_{block}/i_{conduct}$，原稿展开写出）[pdf:p3 Eq. (8)–(14)]：
  $$L=\sqrt{2}k\frac{\Delta t}{2}Z_b,\quad C=\left(k\frac{\Delta t}{2}\right)^2\frac{1}{L},\quad R=\frac{2L}{\Delta t}-\frac{\Delta t}{2C}$$
  $$X_L=\sqrt{2}\cdot 2\pi fk\frac{\Delta t}{2}Z_b \approx 1\times 10^{-5}fZ_b,\quad X_C=\frac{\sqrt{2}}{2\pi fk\frac{\Delta t}{2}}Z_b \approx \frac{1\times 10^{-5}}{f}Z_b\ (\delta\approx 1,\Delta t\approx 2\ \mu\text{s})$$
  *口径注记*：Eq. (14) 印刷分子为 $1\times 10^{-5}$，而正文称 f≤10 kHz 时 $X_L\le 0.1Z_b$、$X_C\ge 10Z_b$（指数存量级差）[pdf:p3]。

### 实验配置与核心量化表

| 维度 | 指标/配置项 | 原文报告规格或结果 | 定位 |
|---|---|---|---|
| 传统基线 | 66 节点 G 求逆 | 约 50 μs（2 μs 步长需约 25× 算力） | [pdf:p1 Sec. 1] |
| 开关参数界 | 阻尼 / 评估步长 | δ∈[0.7, 1.33]；Δt≈2 μs，至约 10 kHz | [pdf:p3 Sec. 4] |
| FPGA 平台 | ML-605（Virtex-6） | 240K Logic Cells、14Kb Block RAM（原文）、768 DSP48、24 GTX（≤6.6 Gbps） | [pdf:p3 Sec. 6] |
| 建模规模 | 卡 / 站 / 演示系统 | 单卡 3 阀×512 SM；单站 2 卡（>3000 SM）+ 3 CTRL-FPGA（2 臂/卡）；两端 6144 SM | [pdf:p3–p5] |
| 光纤通信 | Aurora，2 Gbps（原 `2 Gpbs`） | 512 SM 电容电压上行 4 步（约 10 μs）；512×8-bit 触发字下行 1 步（约 2.5 μs） | [pdf:p3 Sec. 6] |
| 协同仿真 | PB5+FPGA / 接口 | 统一约 2.5 μs；半步长行波 t-line（约 300 m 架空母线） | [pdf:p4 Sec. 7] |
| 对比波形 | RTDS vs. PSCAD | 直流电压 1→1.3 pu（横轴 0–4 vs. 1–5 s）；PMMC1/PMMC2 反转（−50–100 vs. −60–60 MW）；无定量误差 | [pdf:p5–p6 Fig. 7–Fig. 10] |

*原稿排版微差*：节标题 [1]–[9] 与文献 [10]–[19] 共用顺序编号（第 1 页正文引 [1-2]–[9-10]）；第 2 页将 Eq. (1) 误引为 Eq. 8.1；第 4 页双卡架构误引为 Fig.3 below（实为 Fig. 4）[pdf:p1–p4]、[pdf:p6]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Sec. [1]–[3] | 会议元信息、基金与单位；66 节点求逆 50 μs 瓶颈；L/RC 等效开关引出 | 核对会议版本、单位与建模动机 |
| [pdf:p2] | Fig. 1、Sec. [4]、Eq. (1)–(5) | 短路（A）/开路（B）诺顿等效图；恒定电导 Eq. (1) 与阻尼 Eq. (2)–(5) | 核对等效电路符号与阻尼原始式 |
| [pdf:p3] | Eq. (6)–(14)、Sec. [5]–[6]、Fig. 2–3 | 损耗最小化与 R/L/C/X_L/X_C 闭式解；ML-605 机箱（Fig. 2）与阀内框图（Fig. 3） | 核对 Eq. (6)–(14) 印刷式（文本层乱码）及阀框图 |
| [pdf:p4] | Sec. [6] 续、Fig. 4–5、Sec. [7] | 单站双 MMC-FPGA + 三 CTRL-FPGA + 双 PB5 互联（Fig. 4）；4 端屏柜照（Fig. 5）；2.5 μs 论证 | 核对多板互联与 2.5 μs / 半步长 t-line 依据 |
| [pdf:p5] | Sec. [7] 续、Sec. [8]、Fig. 6–9 | 两端 6144 SM 子网图（Fig. 6）；电压阶跃对比（Fig. 7–8）与 RTDS 功率反转（Fig. 9） | 核对子网划分与波形坐标形态 |
| [pdf:p6] | Fig. 10、Sec. [9]、Ref. [10]–[19]、简介 | PSCAD 功率反转（Fig. 10，配色与 Fig. 9 对调）；结论；顺延文献 [10]–[19] 与简介（Yuan Chen 重复） | 核对 PSCAD 波形刻度与原始文献号 |
