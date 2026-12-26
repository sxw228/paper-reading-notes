# FPGA-Based Hardware-in-the-Loop (HIL) Emulation of Power Electronics Circuit Using Device-Level Behavioral Modeling

**作者**：Mohamed Baghdadi, Elmostafa Elwarraki, Imane Ait Ayad
**出处**：Designs (MDPI), Vol. 7, No. 5, Art. 115
**年份**：2023
**DOI**：10.3390/designs7050115
**Zotero key**：2ZKZGNBR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高频变换器（如 SiC 变换器）的非线性瞬态需小实时步长；理想开关与两节点并联阻流模型仅反映稳态，LUT 与线性拟合模型忽略非线性且固化波形于 ROM，难以随门极/电磁环境自适应；手工 HDL 编码周期长 [pdf:p1–p2 Sec. 1, Fig. 1]。本文提出 PIN 二极管与 IGBT 器件级非线性行为模型，并基于 MATLAB/Simulink（R2019b）Simscape HDL Workflow Advisor 与 HDL Coder 自动生成 VHDL 及执行 FIL 协同仿真 [pdf:p1 Abstract] [pdf:p2 Sec. 1]。

### 方法机制
1. **PIN 二极管**：由理想二极管、通/断电阻、门槛源 Vs（正文作 VTH）、电容 C_R 及反偏可变电容支路（L、R_L、受控源 G）组成，分线性抽取与指数衰减两阶段建模反向恢复，由手册解析定参 [pdf:p3–p4 Sec. 2.1, Fig. 2, Eq. (1)–(8)]。
2. **IGBT**：基于 [34,35] 级联 MOSFET（三区源 Jmos、V_TH、R_GE、R_DN、D_G、体二极管 D_DC）与 BJT（V_CE0、D_P、D_E、增益源 J_PNP/G_P）；动态部分由手册换算极间电容，以阻感—受控源刻画非线性电容与拖尾电流 G_t，解析初值经 MATLAB 随机优化微调 [pdf:p4–p7 Sec. 2.2, Fig. 3–4, Eq. (9)–(17)]。
3. **自动 HDL/FIL**：Simscape 建网后经 `sschdladvisor(gcs)` 检查非线性块并提取状态空间，采用**后向欧拉法**离散与模式识别生成实现模型；校验一致后由 `makehdl` 与 HDL Workflow Advisor 生成 VHDL 烧录 FPGA，经 JTAG-USB/以太网/PCIe 与 Simulink 实时交互，无需示波器或逻辑分析仪 [pdf:p7–p10 Sec. 3, Fig. 5–7]。

### 精确边界条件
- **已验证范围**：仅单 PIN 二极管与单 IGBT（IRGBC20U）两个阻性算例（f=2.5 kHz）的离线/FIL 波形目视对比及资源计数 [pdf:p10–p14 Sec. 4]。
- **显式前置条件**：依赖 R2019b Simscape、HDL Coder 与 EDA Simulator Link；仅用支持块并禁用不支持延迟/非线性块，固定采用后向欧拉法 [pdf:p1 Abstract] [pdf:p7–p9 Sec. 3, Fig. 6]。
- **本文未涵盖或未报告**：未报告步长 Δt、时钟 f_clk/F_max、延迟周期、VHDL 位宽、综合工具版本与实测加速比（Sec. 5 仅定性称快于离线）[pdf:p8–p15 Sec. 3–5]；未报告 RMSE 等定量误差、实物台架实测与电热耦合 [pdf:p10–p14 Sec. 4]；摘要提斩波器，正文未验证多开关/感性变换器 [pdf:p1 Abstract] [pdf:p10–p14 Sec. 4]；Table 3 未列 IGBT 动态支路参数，Table 2/4 未报 FPGA 资源占比 [pdf:p6 Eq. (12)–(17)] [pdf:p11–p12 Table 2–4]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **PIN 二极管** [pdf:p3–p4 Eq. (1)–(8)]：i_AK=−(dI_F/dt)(t−t_0)；i_Ak=−I_RRM·e^((t−t_1)/τ_L)（原文未印负号，τ_L=L/R_L）；I_RRM=√(2Q_RR(dI_F/dt)/(S+1))；τ_L=(1/ln 10)√(2s²Q_RR/((s+1)dI_F/dt))；G=(1/L)√(2Q_RR/((s+1)dI_F/dt))=R_ON·C_F/L；L≪R_ON²C_F。
- **IGBT** [pdf:p5–p6 Eq. (9)–(17)]：V_GE<V_TH 截止；线性区（V_GE+V_CE0−V_TH>V_CE）I_mos=K_p[(V_GE−V_TH)(V_CE−V_CE0)−(V_CE−V_CE0)²/2]/[1+θ(V_GE−V_TH)]；饱和区 I_mos=(K_p/2)(V_GE−V_TH)²/[1+θ(V_GE−V_TH)]；C_GE=C_IE−C_RE、C_CE=C_OE−C_RE、C_GC=C_RE；G_GC=R_onGC·C_GCmax/L_GC、G_CE=R_onGC·C_CEmax/L_GC、G_t=R_onDE·C_BE/L_BE（C_BE·R_onDE=t_off）；R_ONGC≫V_CES/(C_GCmax·dV_CGC/dt)、R_OFFGC≫V_CES/((C_GCmin−C_GC)·dV_CGC/dt)、L_GC≪R_ONGC²C_GCmax。

### 实验配置与原稿口径微差
- **基线与参数**（离线 Simulink vs. FIL [pdf:p10–p14 Sec. 4]）：
  - *二极管（表 1）*[pdf:p10 Table 1]：Vpulse=±1 V（2.5 kHz，200/400 μs），Rg=5 Ω；RON=6.57 mΩ，ROFF=10⁸ Ω，VS=1.18 V，G=1.317×10³ Ω⁻¹，RL=1.85 mΩ，L=10⁻¹⁰ H，CR=100 pF。
  - *IGBT IRGBC20U（表 3）*[pdf:p12 Table 3]：Vpulse=±15 V（2.5 kHz，200/400 μs），R=Rg=30 Ω，VDC=100 V；VCE0=1.6119 V，VTH=5.3 V，θ=0.081，KP=1.6166，βPNP=0.1349，RDN=2 mΩ，Gp=3.830，RONDE=80.4 mΩ，ROFFDC=4.69 MΩ，RONDC=0.3893 Ω，ROFFDP=936.1 kΩ，RONDP=8 mΩ。
- **原稿口径微差**：
  1. *板卡*：Abstract 写 Cyclone IV GX [pdf:p1 Abstract]，Sec. 4 写 DE1-SoC [pdf:p10 Sec. 4]，[38] 为 DE2i-150 [pdf:p16 Ref. 38]。
  2. *算例*：Abstract 称斩波器 [pdf:p1 Abstract]，Sec. 4 为单器件阻性电路；Sec. 4.2 误称表 3 为 diode parameters，Fig. 12 标 IGBT_IRGC20U1 [pdf:p12 Sec. 4.2, Fig. 12]。
  3. *表与波形*：二极管表 1 为 ±1 V、200 μs，Fig. 10–11 翻转在 2×10⁻⁵/4×10⁻⁵ s（20 μs），vD 含 −2 V 且两图左右关断电平（−2 V/0 V）互换，iD 负峰分跨 −0.2/−0.3 A [pdf:p10 Table 1] [pdf:p11 Fig. 10–11]；IGBT 表 3 为 VDC=100 V，Fig. 13–14 关断 vce 平台 300 V、ic 近 10 A、功耗峰 700–800 W [pdf:p12 Table 3] [pdf:p13–p14 Fig. 13–14]。
  4. *符号*：二极管电容表/图作 CR、Eq. (6)–(8) 作 CF；Eq. (13) 沿用 onGC/L_GC 下标；Sec. 3 印“non-nonlinear modules cannot be used”，对照 Fig. 6 意指禁非线性块 [pdf:p3–p4 Sec. 2.1] [pdf:p6 Eq. (13)] [pdf:p7–p8 Sec. 3, Fig. 6]。

### 核心量化表（硬件资源，Table 2 & 4）

| 资源项 | 单二极管 [pdf:p11 Table 2] | 单 IGBT [pdf:p12 Table 4] |
|---|---:|---:|
| Multipliers / Add-Sub | 17 / 274 | 134 / 2175 |
| Registers / 1-Bit Reg | 1545 / 14,373 | 20,459 / 371,253 |
| RAMs / Multiplexers | 0 / 2423 | 0 / 19,297 |
| I/O Bits / Shift (S, D) | 100 / 0, 34 | 260 / 0, 274 |

注：原表未报占比；步长、时钟与误差未报告 [pdf:p11–p12 Table 2, Table 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | Abstract、Sec. 1 | 题名/作者/DOI、摘要与引言；核对版本口径 |
| [pdf:p2] | Sec. 1、Fig. 1 | 开关模型综述与开发周期对比；核对占比 |
| [pdf:p3] | Sec. 2.1、Fig. 2、Eq. (1)–(4) | PIN 二极管电路与反向恢复式；核对 Eq. (2) |
| [pdf:p4] | Eq. (5)–(8)、Sec. 2.2 | 二极管约束与 MOSFET 静态清单 |
| [pdf:p5] | Eq. (9)–(11)、Fig. 3 | MOSFET 三区式、电容换算与电容曲线 |
| [pdf:p6] | Fig. 4、Eq. (12)–(17) | 完整 IGBT 行为电路与动态式；必看高清连线 |
| [pdf:p7] | Sec. 3、Fig. 5、3.1 | 参数微调、HIL 流程与后向欧拉离散 |
| [pdf:p8] | Fig. 6、Sec. 3.2 | 非线性检查/状态空间图、`makehdl` 与 FIL |
| [pdf:p9] | Sec. 3.2、Fig. 7 | FIL 闭环图与 Advisor 六步及通信接口 |
| [pdf:p10] | Sec. 4、Fig. 8–9、Table 1 | 开发板实拍、二极管电路与表 1 参数 |
| [pdf:p11] | Table 2、Fig. 10–11 | 二极管资源表与离线/FIL 波形；必看比对刻度 |
| [pdf:p12] | Sec. 4.2、Fig. 12、Table 3–4 | IGBT 电路、参数表 3 与资源表 4 |
| [pdf:p13] | Sec. 4.2、Fig. 13 | IGBT 离线波形（vce/ic、Zoom 1/2、P_IGBT） |
| [pdf:p14] | Sec. 4.2、Fig. 14 | IGBT FIL 波形（vce/ic、Zoom 1/2、P_IGBT） |
| [pdf:p15] | Sec. 5、Ref. [1–16] | 结论、声明与前 16 条引文；核对结论边界 |
| [pdf:p16] | Ref. [17–38] | 后半引文（含 [29,30,34–36]、[38]） |
