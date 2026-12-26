# DMM-ESH Technique for Real-time Simulation of Three-level NPC Dual Active Bridge Converter

**作者**：Zheng Yan, Tarek Ould-Bachir, Karim Meddah, Téo Robert, Romain Monthéard, and Emmanuel Rutovic
**出处**：IECON 2024 - 50th Annual Conference of the IEEE Industrial Electronics Society
**年份**：2024
**DOI**：10.1109/iecon55916.2024.10905616
**Zotero key**：AU5F8PRZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
≥100 kHz 三电平 NPC 双有源桥（算例为双有源半桥）在低成本 FPGA 实时仿真中需兼顾 <100 ns 步长与二极管自然换流判别 [pdf:p1 Sec. I] [pdf:p2 Sec. II-A]。既有方案中，迭代法难以实时；通用多桥臂 DMM 步长 >100 ns，预测解耦 DMM 仅测于 LLC；传统 ESH 需人工分析，难适配 NPC DAB；前作 [15] 仅计受控开关 [pdf:p1 Sec. I] [pdf:p2 Sec. II-B]。

### 方法机制
1. **MANA 更新**：改进增广节点分析整理为按开关组合 $\sigma(t)$ 索引的类状态空间方程 [pdf:p2 Eq. (1)]。
2. **DMM 生成 ESH**：以上一拍变量与当前输入驱动单臂 DMM 例程（$g_1$–$g_4$、$d_1$–$d_6$、两 $E_{dc}$、$i_{ac}$），对 16 门极在 $(i_{ac},E_{dc})$ 平面用 24 条过原点半射线 $P_1$–$P_{24}$ 划区（区数=半射线数+1）映射二极管态 [pdf:p2–p3 Fig. 2–3 Table II–III]。
3. **过零强置**：针对 1 µs 死区下单步延迟与非相邻区域往复跳变所致的 $i_L$ 振荡，参考 [18] 引入 $i_L$ 过零强置；框图显示其输入 $i_L(t-\Delta t)$ 至 $i_L(t-3\Delta t)$ 与原副边门极/二极管态输出索引 $s(t)$ [pdf:p3–p4 Sec. III-A] [pdf:p4 Sec. III-C] [pdf:p5 Fig. 6a]。
4. **两级 MVM 与位宽压缩**：直译架构（Fig. 6a，全 LUT、0 BRAM）受矩阵表延时限为 50 ns；Fig. 6b 拆为先求 $i_L(t)$（`MVM1`）再更新余态（`MVM2`）至 40 ns；再将 $i_L$ 由 35b 缩至 25b 达 32 ns [pdf:p5 Sec. IV-A Fig. 6 Table VI]。

### 精确边界条件
- **已验证范围**：单台 1:1 隔离阻性负载算例；离线多步长/死区验证，主实现于 Xilinx Zynq-7020（Eclypse-Z7，32–50 ns）并评估 4 款高阶 FPGA（10–20 ns） [pdf:p2 Fig. 1] [pdf:p3–p6 Sec. III–IV]。
- **显式前置条件**：单臂 DMM 映射假设两 $E_{dc}$ 为正且等幅（不等或负时原理类似） [pdf:p2 Sec. II-C]；精度相对迭代基准按 2-范数误差衡量 [pdf:p3 Eq. (3)]；整流模式下对步长敏感 [pdf:p5 Sec. IV-A]。
- **未涵盖或未报告**：未报告精确开关频率、移相角、开关通断电阻、变压器寄生参数与离散积分法 [pdf:p2 Table I]；未给过零强置公式/伪代码 [pdf:p4 Sec. III-C]；未报告 $i_L$ 外变量位宽、Table VI–VII 属综合或实现后结果及 Table VII 位宽版本 [pdf:p5 Sec. IV-A]；未报告外接控制器闭环 HIL、I/O 延时或实物示波器实拍 [pdf:p5–p6 Fig. 7]；表内 `-` 项未报告 [pdf:p4 Table V] [pdf:p5 Table VIII]。

## 2. 关键公式、实验配置与核心量化表

### 公式与配置
- **Eq. (1)** [pdf:p2]：$[i^h(t+\Delta t);y(t)]^T=[H_{h,u}^{\sigma(t)},H_{h,h}^{\sigma(t)};H_{y,u}^{\sigma(t)},H_{y,h}^{\sigma(t)}][u(t);i^h(t)]^T$。
- **Eq. (2)** [pdf:p2]：$P_i:E_{dc}=\alpha_i i_{ac}\ (i=1,\dots,24)$，$\alpha_i$ 对称跨度 $\pm 2\times 10^{-10}$ 至 $\pm 3.33\times 10^{10}$；16 门极各含 2–5 半射线（3–6 区） [pdf:p3 Table II–III]。
- **Eq. (3)** [pdf:p3]：$e=\|f_s-f_r\|_2/\|f_r\|_2$（$f_s$ 所提方法，$f_r$ 迭代基准）。
- **参数与平台**：$E_1,E_2=400$ V，$R_1,R_2=10$ mΩ，$L_1=2.8$ µH，变比 1:1，$R_3,R_4=1$ mΩ，$C_1,C_2=1000$ µF，$R_{out}=16.36$ Ω；移相控制（死区 100 ns/1 µs）；Zynq-7020（Eclypse-Z7） [pdf:p2 Table I] [pdf:p3–p5 Sec. III–IV]。

### 核心量化表

**表 A：离线与 FPGA 2-范数误差** [pdf:p3 Table IV] [pdf:p4 Table V] [pdf:p5 Table VIII]

| 方案 | Δt | 100 ns ($i_L$/$v_{out}$) | 1 µs ($i_L$/$v_{out}$) |
|---|---|---|---|
| 离线无强置 | 1 ns | — | 0.16%/0.68×10⁻²% |
| 离线无强置 | 10 ns | — | 2.34%/0.16% |
| 离线无强置 | 25 ns | 0.85%/0.65×10⁻²% | 10.17%/0.15% |
| 离线有强置 | 10 ns | — | 1.89%/0.15% |
| 离线有强置 | 25 ns | — | 5.01%/0.40% |
| 离线有强置 | 50 ns | — | 10.54%/0.85% |
| FPGA 6b(25b) | 32 ns | 0.87%/0.57% | 6.05%/0.84% |
| FPGA 6b(35b) | 40 ns | — | 7.90%/0.60% |
| FPGA 6a | 50 ns | — | 10.99%/0.81% |

**表 B：FPGA 资源与步长**（除 [15] 占 62 BRAM/44.28% 外均 0；Z7=Zynq-7020，余为 Kintex-7/Virtex-7/KU/KU+） [pdf:p5 Table VI–VII]

| 器件/方案 | Δt | LUT | FF | DSP |
|---|---|---|---|---|
| Z7/6a | 50 ns | 6,478(12.18%) | 217(0.20%) | 64(29.09%) |
| Z7/6b(35b) | 40 ns | 4,242(7.97%) | 217(0.20%) | 58(26.36%) |
| Z7/6b(25b) | 32 ns | 1,952(3.67%) | 217(0.20%) | 33(15.00%) |
| Z7/[15] | 32 ns | 1,808(3.40%) | 2,057(1.93%) | 86(39.09%) |
| Z7/[16] | 25 ns | 8,807(16.60%) | 368(0.30%) | 64(29.10%) |
| K325T | 20 ns | 4,509(2.21%) | 220(0.054%) | 58(6.90%) |
| VC707 | 20 ns | 4,494(1.48%) | 229(0.038%) | 58(2.07%) |
| KCU105 | 16 ns | 4,390(1.81%) | 230(0.047%) | 58(3.02%) |
| KCU116 | 10 ns | 4,290(1.98%) | 228(0.053%) | 58(3.18%) |

- **原稿微差**：(1) Sec. III-A 首段写开环移相，末句述 Fig. 4 写作闭环电流，Sec. III-B 仍写开环 [pdf:p3–p4 Sec. III-A–B]；(2) Sec. IV-B 概称 Table VIII $i_L$ 误差为 6%–10%，实表 1 µs 为 6.05%–10.99%（100 ns/32 ns 为 0.87%） [pdf:p5 Table VIII] [pdf:p6 Sec. IV-B]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 页面核心事实 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Sec. I | IECON 2024 出处、NPC DAB 仿真痛点、DMM/ESH 对比与 32–50 ns 目标 | 核对元数据与动机 |
| [pdf:p2] | Sec. II-A–C、Fig. 1–2、Table I、Eq. (1)–(2) | 双有源半桥拓扑、参数、MANA 式、单臂 DMM 与半射线式 | 核查接线与 $E_{dc}$ 假设 |
| [pdf:p3] | Sec. II-C、III-A、Fig. 3、Table II–IV、Eq. (3) | 两组门极映射图、24 斜率表、16 门极表、2-范数与 25 ns 误差 | 核对斜率与死区误差 |
| [pdf:p4] | Sec. III-B–C、Fig. 4–5、Table V | 25 ns 振荡波形与开关跳变标注、多步长有无强置表与图 | 核查振荡与强置效果 |
| [pdf:p5] | Sec. IV-A–B、Fig. 6、Table VI–VIII | Fig. 6a/6b 框图（含三拍 $i_L$ 强置）、各 FPGA 资源与误差表 | 核查硬件连线与资源 |
| [pdf:p6] | Sec. IV-B、V、Fig. 7、Refs [1]–[18] | Fig. 6b 32 ns FPGA 波形对比（100 ns/1 µs 死区）、结论与文献 | 核查波形与前作题录 |
