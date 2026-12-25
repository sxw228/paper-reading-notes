# FPGA model of a High-frequency Power Electronic Converter in an RTDS Power System Co-simulation

**作者**：R. Meka, M. Sloderbeck, Md. O. Faruque, J. Langston, M. Steurer, L. S. DeBrunner
**出处**：2013 IEEE Electric Ship Technologies Symposium (ESTS)（首页印 ©2013 IEEE 与 ISBN 978-1-4673-5245-1/13，印刷页 71–75）
**年份**：2013
**DOI**：10.1109/ests.2013.6523714
**Zotero key**：PDBMVXQ8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 问题背景与技术路线
论文面向舰船中压直流（MVDC，引 IEEE Std 1709-2010）含高频变换器的实时电磁暂态（EMT）仿真 [pdf:p1 Sec. I, Fig. 1]。定步长微秒级实时仿真无法回溯插值，单步内开关事件难以处理；此前纯 RTDS 小步长（1.5–2 µs）最高仅达 6 kHz，无法满足 50 kHz 需求 [pdf:p1 Sec. I]。鉴于纯 FPGA 整网仿真受限于逻辑资源与 HDL 复杂度，本文采用 RTDS–FPGA 联合仿真，将高频变换器卸载至纳秒级 FPGA，其余网络留在 RTDS [pdf:p1–p2 Sec. I]。

### 1.2 核心方法与联合仿真机制
1. **Dommel 算法与二值电阻开关**：采用梯形积分法离散 R、L、C（单储能元件仅 1 项历史电流）并建对偶 Norton 等效网络求解节点方程 [pdf:p2 Sec. II-A]、[pdf:p3 Sec. IV-A]。不同于小电感/小电容固定矩阵开关法，本文将 IGBT 与二极管建为二值电阻（关断 `R1`、导通 `R2`，Fig. 3 呈互补 `R1/R2` 与 `R2/R1`），预存各开关态电导矩阵及逆矩阵，运行时按门极信号切换 [pdf:p2 Sec. II-A, Fig. 3]、[pdf:p3–p4 Sec. IV-A]。
2. **双端口 Bergeron 行波接口**：基于 RTDS 原型小步长模型（1.5–2.5 µs），在 Buck 输入与输出两侧经 Bergeron 传输线实现双向电气功率交互，每 2 µs 经 2 Gbps 光纤交换 32-bit 浮点电流注入，行波延时为 1 个小步长（2 µs） [pdf:p1 Abstract]、[pdf:p3 Sec. III–IV, Fig. 5]。
3. **三层多速率调度与双 FPGA 硬件**：RTDS 大步长（~50 µs）跑比例电压环并下发 PWM 频率/占空比；RTDS 小步长（2 µs）仿真直流源、负载、电容与一半传输线（注：Sec. II-A 称 L、C 与传输线参数集中处理，与 Sec. IV 及 Fig. 2/Fig. 3/Fig. 7 元件划界细节存在差异，宜查原页图）；FPGA 极小步长（约 300 ns，100 MHz 时钟）解算 Buck 电路 [pdf:p2 Sec. II-A, Fig. 2–Fig. 3]、[pdf:p3–p4 Sec. IV, Fig. 7]。每 2 µs 起始，FPGA 回传结果并读取新电流注入，保持该注入不变连续运行 6 个 300 ns 子步（开关态变时更新历史电流），于 2 µs 末锁存交互 [pdf:p3 Sec. IV-A]。系统用两块 ML507（GTFPGA）板：一块解算 Buck，另一块运行计数器-比较器 `DPWM` 并经 `DIO` 引脚向主电路板送门极脉冲 [pdf:p3–p4 Sec. IV-A, Fig. 6]。

### 1.3 验证边界与原文未报告项
- **实证范围**：仅在单个连续导通模式（CCM）Buck 变换器（1 kV、50 kHz）给出 4 组 2 s 时域负载电压/电流联合仿真波形 [pdf:p2 Sec. II-B]、[pdf:p4–p5 Sec. V, Fig. 8–Fig. 11]。
- **未报告项**：无离线 EMT（如 PSCAD、Simulink）或解析参考对照、无 RMSE/最大误差及单开关周期放大波形；未报 Virtex-5 器件后缀、LUT/FF/DSP/BRAM 占用、300 ns 流水线周期拆解与光纤实测延迟；未报传输线特征阻抗 `Zc`、比例增益 `Kp` 及是否启用梯形法振荡阻尼；未涉及断续导通模式（DCM）二极管过零关断检测或多开关拓扑 [pdf:p2 Sec. II]、[pdf:p3–p5 Sec. III–VI]。
- **图文核对提示**：Fig. 9 图注标占空比 `30% → 40%`（负载 `1 Ω`），但 `t = 1 s` 阶跃后稳态纵轴落于 0.6–0.7 kV 与 0.6–0.7 kA 区间（纵轴印作 `Votage`），须直看原页核实 [pdf:p4 Fig. 9]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心数学公式（原文未编号）
$$[G]\,\mathbf{v}(t) = \mathbf{i}(t) + \mathbf{I}_{\mathrm{History}}$$
$[G]$ 为按开关态预存的电导矩阵（及其逆矩阵），$\mathbf{v}(t)$ 为节点电压向量，$\mathbf{i}(t)$ 为外部电流源向量（含行波注入），$\mathbf{I}_{\mathrm{History}}$ 为梯形法单步历史电流向量；节点维数、$[G]$ 元素、行波离散式与比例控制律原文未列出 [pdf:p2 Sec. II-A]、[pdf:p3–p4 Sec. IV–V]。

### 2.2 硬件平台与工具链配置

| 维度 | 原文披露规格 | 证据定位 |
|---|---|---|
| RTDS 主机 | CAPS（FSU）150 处理器系统（含 `ADSP21062`、`PPC750GX`、`MC7448`） | [pdf:p3 Sec. III] |
| 光纤接口 | 2 Gbps 同步低延迟光纤；RTDS `interface module` 网表支持 32-bit 浮点/整数；大步长双向最多 64 值，小步长最多 6 值 | [pdf:p3 Sec. III] |
| FPGA 硬件 | 2 块 Xilinx `ML507`（Virtex-5、`GTFPGA`，100 MHz 晶振，含嵌入式 RISC；后缀未报）：Buck 板与 `DPWM` 板经 `DIO` 互联 | [pdf:p3–p4 Sec. III–IV, Fig. 4, Fig. 6] |
| 开发与资源 | VHDL、32-bit 浮点并行矩阵乘与求解、`Xilinx ISE 12.1` 综合实现、`ChipScope` 调试；资源占用与实测延迟未报告 | [pdf:p3–p4 Sec. IV-A] |

### 2.3 仿真步长、电路参数与测试工况（Fig. 8–Fig. 11 均为 2 s 时窗、约 t = 1 s 阶跃）

| 类别 | 项 / 工况 | 原文数值与波形观察 | 证据定位 |
|---|---|---|---|
| 多速率步长 | 大/小/FPGA 步长与子步比 | `~50 µs` / `2 µs`（原型 `1.5–2.5 µs`）/ 约 `300 ns`；行波延时 `2 µs`；每 2 µs 含 `6` 个 FPGA 周期 | [pdf:p1 Abstract]、[pdf:p3 Sec. III–IV] |
| 电路与控制 | Buck 参数与参考值 | `Vi = 1 kV`、`Rs = 0.1 Ω`、`Ci = 1000 µF`、`L = 1 mH`、`Co = 100 mF`、`R1 = 1 MΩ`、`R2 = 1 mΩ`、`Load = 1/0.5 Ω`、`fsw = 50 kHz`、闭环参考 `0.7 kV`（`Zc`、`Kp` 未报） | [pdf:p4 Sec. V] |
| Fig. 8 | 满占空比，负载 `1 → 0.5 Ω` | 负载电流跃升，电压因 `Rs` 压降回落，波形平滑 | [pdf:p4 Sec. V, Fig. 8] |
| Fig. 9 | 负载 `1 Ω`，图注 `30% → 40%` | 阶跃后稳态升至 0.6–0.7 kV/kA 区间（与图注 40% 有出入） | [pdf:p4 Sec. V, Fig. 9] |
| Fig. 10 | 开环 `70%`，负载 `1 → 0.5 Ω` | 负载电流约翻倍，开环输出电压跌落并带纹波 | [pdf:p5 Fig. 10] |
| Fig. 11 | 比例闭环 `0.7 kV`，`1 → 0.5 Ω` | 电流约翻倍，电压均值未明显下跌但纹波加剧且存静差 | [pdf:p4 Sec. V]、[pdf:p5 Fig. 11] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 印刷页 | 原文资产 | 关键内容 | 建议直看原页图的场景 |
|---|---|---|---|---|
| [pdf:p1] | 71 | 题名/作者、Abstract、Sec. I、Fig. 1 | 核心步长（2 µs/300 ns）、6 kHz 局限与 50 kHz 目标；Fig. 1 为 IEEE Std 1709-2010 舰船 MVDC 概念图 | 核对作者单位、MVDC 拓扑背景与引言动机 |
| [pdf:p2] | 72 | Sec. II-A/B、节点方程、Fig. 2–Fig. 3 | Dommel 梯形离散法与二值电阻矩阵切换；Fig. 2 为双侧传输线 Buck 电路；Fig. 3 三色框绘 `Injection` 与 `R1/R2`、`R2/R1` Norton 等效 | 必看 Fig. 2/Fig. 3 核对行波解耦边界、元件划界与开关互补阻值（文本层无框图） |
| [pdf:p3] | 73 | Sec. III–IV-A、Fig. 4–Fig. 5 | RTDS 150 处理器与 2 Gbps 光纤、64/6 值带宽、6 子步调度；Fig. 4 为 ML507 实物照；Fig. 5 为双 Bergeron 架构图 | 核对 ML507 硬件实物与 Fig. 5 双接口及 PWM 触发流向 |
| [pdf:p4] | 74 | Sec. IV-A 续、Sec. V、Fig. 6–Fig. 9 | VHDL/32-bit 浮点/ISE 12.1 配置与电路参数；Fig. 6 示双 RTDS 处理器连 Buck/`DPWM` 双板（`DIO` 互联）；Fig. 7 示三层步长嵌套；Fig. 8–Fig. 9 波形 | 必看 Fig. 6/Fig. 7 核实双板接线与三层嵌套，必看 Fig. 9 核实图注与 0.6–0.7 kV 纵轴偏差 |
| [pdf:p5] | 75 | Fig. 10–Fig. 11、Sec. VI、Ref. [1]–[17] | Fig. 10 开环 70% 与 Fig. 11 比例闭环负载阶跃波形；结论、ONR 基金 `N00014-04-1-0664` 与 17 篇参考文献 | 直看 Fig. 10/Fig. 11 对比开环压降与闭环静差/纹波，或溯源 Ref. [3][4][9] |
