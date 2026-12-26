# A Generalized Associated Discrete Circuit Model of Power Converters in Real-Time Simulation

**作者**：Keyou Wang, Jin Xu, Guojie Li, Nengling Tai, Anping Tong, and Junxian Hou
**出处**：IEEE Transactions on Power Electronics, Vol. 34, No. 3, pp. 2220–2233
**年份**：2019
**DOI**：10.1109/tpel.2018.2845658
**Zotero key**：WV2NL3DR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
小步长（≤2 μs）实时仿真中，二值电阻模型每次切换须重构导纳矩阵，难以满足实时算力约束 [pdf:p1]。固定导纳的传统 L/C-ADC 面临两类瓶颈：（1）虚拟 L/C/R 整定复杂且依赖外部电路与工况；（2）虚拟 LC 充放电瞬态引起过高虚拟功率损耗，高频下尤为严重 [pdf:p1–p2]。

### 方法机制
1. **高维 G-ADC**：将通/断态统一表征为固定导纳 Y_sw 并联线性历史电流源，直接整定 5 个离散参数；BE/TP L/C-ADC 仅为一维直线特例 [pdf:p2–p3]、[pdf:p6–p7]。
2. **稳态约束与解耦稳定域**：由理想开关稳态条件导出拓扑无关约束 [pdf:p3–p4]。二电平分解为互补半桥（Fig. 3）、三电平 NPC 等效为三开关替代电路（Fig. 5），在外部电感/电容近似为独立源下，于 z 域求特征式并用 Jury 判据划定稳定域 [pdf:p3–p6]。
3. **MMoP 与最优阻尼点**：以最大极点模 MMoP=max_k|p_k| 度量衰减速率 [pdf:p4]。二电平二阶系统有两个 MMoP=0 解析最优点（Type I/II）[pdf:p4–p5]；三电平三阶系统最小 MMoP>0，数值最小化三极点平均模得近似最优点 [pdf:p5–p6]。最优点均在 BE/TP 直线外（Fig. 7）[pdf:p6–p7]。
4. **HCRI 与 FPGA 架构**：切换首步以历史电流重初始化（HCRI）沿用上次同状态末步历史电流压低初始误差 [pdf:p8–p9]。NI-PXIe 平台由实时 CPU 算控制、FPGA 在 1 μs 内顺序完成 PWM 与五步 EMTP 求解 [pdf:p7–p8]。

### 精确边界条件
- **已验证范围**：三相两电平 VSC（Case 1）与三相三电平 NPC（Case 2，PD-PWM）离线、全数字实时及初步 HIL 测试 [pdf:p9–p12]；步长 1 μs（损耗比扫频另含 0.5 μs）、载波 5–100 kHz、工况 20/40/60 kW、L_ex/C_sm 0.1×–10× 扫参，及两电平 FPGA 耗时与资源实测 [pdf:p9–p13]。
- **显式前置条件**：（1）拓扑须分解为互补半桥（含多数时间互补的 Buck/Boost 广义半桥）或 Fig. 5(b)/Table I 三模式替代电路，参数不跨拓扑通用（Table III 标 No）[pdf:p3]、[pdf:p5–p7]、[pdf:p13]；（2）须满足 Δt/L_eq ≪ Y_sw ≪ C_sm/Δt，无外部电感拓扑不适用 [pdf:p3]、[pdf:p13]。
- **本文未涵盖或未报告**：仅验证二电平 Type I，未对照 Type II [pdf:p9]；未分析死区、全关断续流、DCM 及故障 [pdf:p3]、[pdf:p6]；未报告 FPGA 型号、主频、字长及三电平资源与分拓扑耗时（Table V 仅列两电平）[pdf:p7–p8]、[pdf:p13]；HIL 为初步测试，未报告外部控制器型号、I/O 延时及示波器通道换算比例 [pdf:p11–p12]；实际开关损耗、器件非线性与更复杂多电平拓扑留待后续研究 [pdf:p13]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **G-ADC 与稳态约束**（式 (3)–(5),(8) [pdf:p3–p4]）：`I_h_on/off(t)=α_on/off U(t-Δt)+β_on/off I(t-Δt)`，`I_u(t)=Y_sw U_u(t)-I_h(t)`；`α_off=Y_sw, β_on=-1`。
- **特征式**（式 (13),(19) [pdf:p4–p5]）：二电平 `P(z)=Y_sw(z-1)^2+(z+β_off)(Y_sw z-α_on)`；三电平 `Δ=(Y_sw β_off z+3Y_sw z^2-4Y_sw z-α_on β_off-α_on z+2Y_sw)(β_off+z)`（`p_3=-β_off`）。
- **Jury 稳定域**（式 (14),(20) [pdf:p4–p5]）：共有 `(α_on/Y_sw)β_off>-1`、`α_on/Y_sw<1`；二电平另须 `(α_on/Y_sw+1)(β_off-1)<4, β_off>-1`，三电平另须 `<8, 1>β_off>-1`。
- **解耦与导纳**（Table II [pdf:p7]、式 (A1)–(A2) [pdf:p13]）：`Δt/L_eq ≪ Y_sw ≪ C_sm/Δt`；最优点 `Y_sw=√(C_sm/L_ex)`。

### 实验配置
NI-PXIe 机箱含实时 CPU、FPGA（总资源 508,400 FFs / 254,200 LUTs / 795 BRAM / 1,540 DSP48，型号主频未报）、Host-PC、外接控制器及示波器 [pdf:p7–p8]、[pdf:p13]。三相并网 VSC（Fig. 11）：直流 750 V、C_sm=4000 μF（扫参 400/4000/40000 μF）、网侧 220 V RMS、LC 滤波 1.5 mH/50 μF、变/线电感 2.3 mH（总基准 L_ex=3.8 mH，扫参 0.38/3.8/38 mH）、基准载波 10 kHz、P/Q 基准 40 kW/0 var；对照 RTDS 法 [21] 优化 L/C-ADC 与 PSCAD 二值电阻 [pdf:p9–p11]。

### 核心量化表

**表 A：ADC 参数（Table II–III [pdf:p7]；均有 α_off=Y_sw, β_on=-1；G-ADC 独于工况/参数且适高频、依赖拓扑；L/C-ADC 四项均否）**

| 模型类别 | Y_sw | β_off | α_on |
|---|---|---|---|
| G-ADC 二电平 I | √(C_sm/L_ex) | 1-√2 | (-1-√2)Y_sw |
| G-ADC 二电平 II | √(C_sm/L_ex) | 1+√2 | (-1+√2)Y_sw |
| G-ADC 三电平近似 | √(C_sm/L_ex) | -0.39 | -5.04Y_sw |
| L/C-ADC (BE) | Δt/L_sw=C_sw/(Δt+C_sw R_sw) | -R_sw Y_sw | 0 |
| L/C-ADC (TP) | Δt/(2L_sw)=2C_sw/(Δt+2C_sw R_sw) | 1-2R_sw Y_sw | -Y_sw |

**表 B：耗时（Δt=1 μs）、两电平 FPGA 资源与动态（Table IV–V [pdf:p13]；动态 [pdf:p9–p11]）**

| 指标 | 总可用/来源 | 优化 L/C-ADC | G-ADC (Type I) | PSCAD 二值电阻 |
|---|---|---|---|---|
| PC 离线耗时 | Table IV | 178 μs | 181 μs | 940 μs |
| FPGA 实时耗时 | Table IV | 0.463 μs | 0.475 μs (+0.012) | /（未报） |
| Flip-Flops | 508,400 | 10.2% (51,874) | 10.5% (53,350) | / |
| LUTs | 254,200 | 19.0% (48,374) | 20.0% (50,734) | / |
| Block RAM | 795 | 11.4% (91) | 11.4% (91) | / |
| DSP48 Slices | 1,540 | 10.2% (157) | 13.7% (211) | / |
| 电压收敛耗时 | Fig. 12(a) | >10 μs | ≈2 μs（2 步） | 瞬时切换 |
| 损耗比(5–100 kHz) | Fig. 14 未列值 | 随频陡升；1>0.5 μs | 1/0.5 μs 均近零 | 恒低，无关频/步长 |

> **原稿微差**：（1）Table II 可行域 Y_sw 印 `Δt/L_ex=Y_sw=C_sm/Δt` [pdf:p7]，式 (A2) 为 `Δt/L_eq≪Y_sw≪C_sm/Δt` [pdf:p13]；（2）Fig. 12 实排 (a) 电压、(b) 功率损耗、(c) 电流、(d) 能量损耗 [pdf:p10]，正文将电流引为 (b)、功率损耗引为 (c) [pdf:p9]、[pdf:p11]；（3）Fig. 19 图注括号印 switch voltage/current [pdf:p12]，正文与图内为三电平 U_o/I_1 [pdf:p11–p12]；（4）Fig. 5(c) 中点与下支路均标 I_2 [pdf:p6]，HCRI 末行写作 `Update t = t_last_action;` [pdf:p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产编号 | 展示内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 题录、摘要、Sec. I | 元数据、L/C-ADC 瓶颈及 G-ADC 特征 | 题录与动机 |
| [pdf:p2] | Fig. 1–2、式 (1)–(2) | L/C-ADC 与 G-ADC 电路及 BE 公式 | 结构与符号 |
| [pdf:p3] | Fig. 3、式 (3)–(6) | 半桥等效单元与历史电流通式 | 方向与假设 |
| [pdf:p4] | 式 (7)–(16)、Sec. III | 稳态解、z 域响应、特征式与稳定域 | 推导与 MMoP |
| [pdf:p5] | Fig. 4、式 (17)–(21) | 二电平 MMoP 曲面、Type I/II 与三电平式 | 最优点/极点 |
| [pdf:p6] | Fig. 5–6、Table I | 三电平 NPC 等效电路、模式表与曲面 | NPC 与表 I |
| [pdf:p7] | Table II–III、Fig. 7 | 参数总表、通用性表、参数平面 | Y_sw 与维度 |
| [pdf:p8] | Fig. 8–10、Sec. VI | NI-PXIe 框图、实物照、EMTP 流程 | 硬件与流水 |
| [pdf:p9] | Fig. 11、HCRI、Sec. VII | VSC 框图、HCRI 伪代码与参数 | 参数与 HCRI |
| [pdf:p10] | Fig. 12–16 | 二电平波形/损耗、40/100 kHz 与扫参 | 过冲与扫参 |
| [pdf:p11] | Fig. 17、Sec. VII-C–F | 三电平 U_o/I_1 波形、工况与 HIL | 三电平/HIL |
| [pdf:p12] | Fig. 18–19 | 两电平 (U_u,I_u) 与三电平 (U_o,I_1) 屏显 | 噪点与挡位 |
| [pdf:p13] | Table IV–V、Appendix | 耗时与两电平资源表、局限、式 (A1)–(A2) | 耗时与边界 |
| [pdf:p14] | Ref [10]–[28]、简历 | 引文（含 RTDS/FPGA/专利 [28]）与简历 | 文献与背景 |
