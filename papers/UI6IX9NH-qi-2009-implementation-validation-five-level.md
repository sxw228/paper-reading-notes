# Implementation and Validation of a Five-Level STATCOM Model in the RTDS Small Time-Step Environment

**作者**：L. Qi, J. Langston, M. Steurer, A. Sundaram
**出处**：2009 IEEE Power & Energy Society General Meeting（由 DOI 与首页版权行 `978-1-4244-4241-6/09/$25.00 ©2009 IEEE` 识别，PDF 首页未印会议全称）
**年份**：2009
**DOI**：10.1109/pes.2009.5275691
**Zotero key**：UI6IX9NH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
为支持 50 MW 风电场动态电压支撑用 10 MVA 五电平静止同步补偿器（STATCOM）的控制器硬件在环（CHIL）测试，需在 RTDS 小步长环境（典型 1.4–2.5 μs）构建高可信度五电平 VSC 实时模型 [pdf:p1 Sec. I] [pdf:p2 Sec. II]。核心挑战有三：（1）单 RTDS 小步长 VSC 模块受节点/开关容量与模拟输出（D/A、GTAO）通道限制，无法单卡输出全部开关电压与电流；（2）跨 GPC 卡拆分易引入电压/电流畸变与开关尖峰；（3）小步长定电导开关模型存在固有人工损耗，需量化不同步长下的损耗与谐波误差 [pdf:p1 Sec. I] [pdf:p2 Sec. II-A, Sec. II-B] [pdf:p5 Sec. IV]。

### 方法机制
1. **双 GPC 卡拆分**：五电平 STATCOM 含 6 个级联 H 桥（每相 2 个）、共 24 个开关，底部 3 个 H 桥中性点互连不接地 [pdf:p2 Fig. 1, Sec. II-A]。因单 VSC 模块上限为 30 节点、约 32 开关且单 GTAO 卡仅输出 16 个变量，利用上下 H 桥间短连接线（$C_A, C_B, C_C$ 点）解耦，将上下各 3 个 H 桥分置于两张 GPC 卡的两个小步长 VSC 模块，上部 3 桥经接口变压器于 A、B、C 端接入 RTDS 大步长主网 [pdf:p2 Sec. II-A, Sec. II-B]。
2. **跨卡 Bergeron 传输线整定**：两张 GPC 卡硬件以光纤互联，软件以三相跨卡 Bergeron 线衔接 [pdf:p2 Sec. II-B]。选取极小正/零序串联电阻与电抗（$R_+, X_+, R_0, X_0$）及极大并联容抗（$X_{S+}, X_{S0}$），使送受端电压电流近乎一致、对模型近似“不可见” [pdf:p2 Sec. II-B] [pdf:p6 Table A.1]。若将 $R_+, X_+$ 增大 10 倍，受端电压出现跌落及他相开关交叉耦合引发的尖峰，增加损耗与谐波 [pdf:p2–p3 Sec. II-B, Fig. 3]。
3. **SPWM 与 $dq$ 解耦控制**：实际 CHIL 采用 NCSU 最优组合 PWM 控制器，因当前 RTDS 仅内置标准 PWM 且不支持用户编写小步长自定义 PWM 代码，本文验证改用通用 $dq$ 解耦控制加标准正弦 PWM [pdf:p3 Sec. II-C, Fig. 4]。载波与调制波在大步长生成，小步长“firing pulse generator”依据传入的参考相位与频率做步间外推，输出高分辨率脉冲 [pdf:p3 Sec. II-C]。
4. **波形对标与变步长灵敏度分析**：在“刚性电源—无饱和接口变压器—电抗器—五电平 STATCOM”测试系统上，对比 Matlab SimPowerSystems（理想开关）与 RTDS（定电导开关：导通为电感、关断为串联 RC）的稳态及阶跃瞬态波形 [pdf:p3–p4 Sec. III-A, Sec. III-B, Fig. 5–Fig. 8]。在 RTDS 非实时模式扫描主步长 1.5–100 μs，于小步长内直接统计 STATCOM 与电抗器总损耗（避开大步长欠采样），并对比 60 Hz 电压基波幅值与 5 kHz 以下 THD [pdf:p5 Sec. IV, Fig. 9–Fig. 11]。

### 精确边界条件
- **已验证范围**：五电平级联 H 桥 STATCOM（6 H 桥、24 开关）在满额容性（$I_{q\text{ref}} = -1.0\text{ pu}$）、满额感性（$+1.0\text{ pu}$）及阶跃切换工况下的稳态与瞬态响应；非实时主步长 1.5–100 μs（小步长 0.030612–2.040816 μs）的损耗与谐波趋势 [pdf:p4 Sec. III-B] [pdf:p5 Sec. IV]。
- **显式前置条件**：跨卡 Bergeron 线参数须随建模系统重新整定 [pdf:p2 Sec. II-B]；测试系统采用刚性电源、无饱和且串联电阻为零的接口变压器 [pdf:p3–p4 Sec. III-A, Table 1]；RTDS 开关参数按约 75 μs 实时目标步长预设 [pdf:p4 Sec. III-A] [pdf:p5 Sec. IV]；大步长计算变压器损耗时须严格对齐电压与电流相位 [pdf:p5 Sec. IV]。
- **本文未涵盖或未报告**：未报告接入真实 NCSU 最优 PWM 控制器的闭环 CHIL 实测结果（引至 [8]） [pdf:p1 Sec. I] [pdf:p3 Sec. II-C]；未含 50 MW 风场完整电网故障联调；未报告 GPC 卡计算耗时、处理器占用率及光纤传输延时；未计入接口变压器损耗，也未将总损耗拆分为电抗器物理损耗与开关人工损耗两项独立数值 [pdf:p5 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与数学关系
全文未列出带编号的数学方程，核心建模与控制关系以参数与框图给出：
- **测试系统组合阻抗**：变压器与电抗器总阻抗为 $Z_{\text{tot}} = 0.015 + j0.15\text{ pu}$（基准容量 $S_{\text{base}} = 10\text{ MVA}$，基准电压 $V_{\text{base}} = 4.14\text{ kV}$） [pdf:p4 Sec. III-A]。
- **大小步长耦合比例**：非实时步长扫描中，主步长 $T_{\text{large}} \in [1.5, 100]\text{ }\mu\text{s}$ 对应的 RTDS 小步长边界为 $T_{\text{small}} \in [0.030612, 2.040816]\text{ }\mu\text{s}$（即 $T_{\text{large}} / T_{\text{small}} = 49$） [pdf:p5 Sec. IV]。
- **$dq$ 解耦控制结构**：外环直流电压 $V_{\text{DC}}$ 与参考值 $V_{\text{DCref}}$ 经 $\text{PI}_1$ 生成 $d$ 轴电流指令，内环 $I_d, I_q$ 经 PI 调节器并结合交叉解耦项 $X_L$ 及电网电压前馈 $V_d, V_q$ 生成调制指令 $D, Q$，$I_{q\text{ref}} \in [-1, +1]\text{ pu}$ 控制感性/容性无功输出 [pdf:p3 Sec. II-C, Fig. 4] [pdf:p4 Table 2]。
- **RTDS 小步长定电导开关机理**：导通态以电感等效、关断态以串联电阻-电容等效，以保持导纳矩阵恒定 [pdf:p4 Sec. III-B]。

### 实验与仿真配置
- **对比平台**：RTDS（两张 GPC 卡、双小步长 VSC 模块 + 光纤与跨卡 Bergeron 线）对比 Matlab Simulink SimPowerSystems（理想开关模型） [pdf:p2 Sec. II-A, Sec. II-B] [pdf:p4 Sec. III-B]。
- **跨卡线测试步长**（Fig. 2–Fig. 3）：RTDS 小步长约 2 μs，大步长记录波形步长 80 μs [pdf:p2 Sec. II-B]。
- **RTDS 与 Matlab 对标步长**（Fig. 6–Fig. 8）：RTDS 大步长与 Matlab 步长均设为 5 μs，对应 RTDS 小步长约 0.12 μs [pdf:p4 Sec. III-B]。
- **RTDS 开关参数**：开关额定电压 $V_{\text{STAT}} = 2.17\text{ kV}$，开关额定电流 $I_{\text{STAT}} = 5\text{ kA}$，阻尼因子 $D = 0.9$ [pdf:p4 Sec. III-A]。

### 核心参数与量化结果表

| 类别 | 参数 / 指标 | 原文报告数值 / 范围 | 定位 |
|---|---|---|---|
| **主电路参数** | 电源线电压 $V_{LL}$ / 变压器容量 $S_T$ / 变比 $V_P / V_S$ | $69\text{ kV}$ / $50\text{ MVA}$ / $69/4.14\text{ kV}$ | [pdf:p4 Table 1] |
| **主电路参数** | 变压器阻抗 $R_T, X_T$ | $R_T = 0$，$X_T = 0.05\text{ pu}$ | [pdf:p4 Table 1] |
| **主电路参数** | 电抗器参数 $R_R, L_R$ | $R_R = 0.026\text{ }\Omega$，$L_R = 0.69\text{ mH}$ | [pdf:p4 Table 1] |
| **STATCOM 参数** | 直流电容 $C_{\text{STAT}}$ / 损耗等效电阻 $R_{\text{STAT}}$ / 开关频率 $f_{\text{STAT}}$ | $12000\text{ }\mu\text{F}$ / $0.0023\text{ }\Omega$ / $300\text{ Hz}$ | [pdf:p4 Table 1] |
| **控制器参数** | $k_P, k_I, k_{P1}, K_{I1}, X_L, V_{\text{DCref}}, I_{q\text{ref}}$ | $0.04,\ 4,\ 3,\ 0,\ 0.15\text{ pu},\ 0.52\text{ pu},\ -1\sim 1\text{ pu}$ | [pdf:p4 Table 2] |
| **跨卡 Bergeron 线** | 正序 $R_+, X_+, X_{S+}$ | $2.65\times 10^{-8}\text{ }\Omega$，$7.87\times 10^{-8}\text{ }\Omega$，$4.54\times 10^5\text{ M}\Omega$ | [pdf:p6 Table A.1] |
| **跨卡 Bergeron 线** | 零序 $R_0, X_0, X_{S0}$ | $5.30\times 10^{-8}\text{ }\Omega$，$1.57\times 10^{-8}\text{ }\Omega$，$2.17\times 10^5\text{ M}\Omega$ | [pdf:p6 Table A.1] |
| **总损耗（小步长极小段）** | 主步长 $1.5\text{–}5\text{ }\mu\text{s}$ 时 STATCOM + 电抗器损耗（以 10 MVA 计） | $1.75\%\text{–}1.9\%$（不含接口变压器损耗） | [pdf:p5 Sec. IV, Fig. 9] |
| **总损耗（常规实时段）** | 主步长 $50\text{–}100\text{ }\mu\text{s}$ 时 STATCOM + 电抗器损耗（以 10 MVA 计） | $3.5\%\text{–}5\%$（不含接口变压器损耗） | [pdf:p5 Sec. IV, Fig. 9] |
| **谐波与基波统计** | 60 Hz 基波电压与 5 kHz 以下 THD 随主步长（$1.5\text{–}100\text{ }\mu\text{s}$）变化 | 正文称 RTDS 与 Matlab 非常接近，基波几乎不随步长变化；精确数字未列表 | [pdf:p5 Sec. IV, Fig. 10, Fig. 11] |

> **原稿口径微差中性注记**：
> 1. **额定电压微差**：Sec. II 正文称五电平 STATCOM 额定电压为 `4.16 kV` [pdf:p2 Sec. II]，而 Sec. III-A 基准电压及 Table 1 变压器副边电压为 `4.14 kV` [pdf:p4 Sec. III-A, Table 1]。
> 2. **Fig. 11 图例与正文表述反转**：Sec. IV 正文明确指出容性模式（$I_{q\text{ref}} = -1.0\text{ pu}$）因基波电压更高，其 THD 低于感性模式（与 Fig. 10 基波电压高低一致），但 Fig. 11 图例将上方较高 THD 曲线标为 `Iqref=-1.0pu`、下方较低 THD 曲线标为 `Iqref=1.0pu` [pdf:p5 Sec. IV, Fig. 10, Fig. 11]。
> 3. **参考文献编号与章节号笔误**：Sec. I 将作者前期 RTDS 小步长损耗研究引为 `[5]` [pdf:p1 Sec. I]，而 Sec. III-A 与 Sec. IV 均写作 `[3]` [pdf:p4 Sec. III-A] [pdf:p5 Sec. IV]；Sec. I 末段将结论章节写作 `section IV` [pdf:p2 Sec. I]，实际编号为 `V. CONCLUSION` [pdf:p6 Sec. V]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心资产（Fig. / Table） | 展示内容与关键事实 | 建议直看源 PDF 页的场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. I | 原题、FSU CAPS 与 EPRI 作者单位、2009 IEEE 版权行、RTDS 小步长（1.4–2.5 μs）与 CHIL 背景 | 核验题录、出处年份与立项背景 |
| [pdf:p2] | Sec. II、**Fig. 1**、Sec. II-A、Sec. II-B | 五电平 STATCOM 六 H 桥主接线与 $C_A, C_B, C_C$ 解耦点（Fig. 1）；单 VSC 30 节点/32 开关及 GTAO 16 通道约束；跨卡 Bergeron 线原则 | 核查级联拓扑接地、双 GPC 拆分边界与跨卡线思路 |
| [pdf:p3] | **Fig. 2–3**、Sec. II-C、**Fig. 4**、Sec. III-A | 附录参数下跨卡线两端电流/电压重合（Fig. 2）；$R_+, X_+$ 放大 10 倍后受端跌落与尖峰（Fig. 3）；$dq$ 解耦控制框图（Fig. 4）与 RTDS PWM 限制 | 评估参数失配尖峰，核对 $dq$ 解耦控制回路 |
| [pdf:p4] | **Fig. 5**、**Table 1–2**、Sec. III-B、**Fig. 6–8** | 测试系统单线图（Fig. 5）；系统与控制器参数（Table 1–2）；5 μs/0.12 μs 下 RTDS 与 Matlab 容性稳态电流（Fig. 6）、五电平电压及开关尖峰（Fig. 7）与阶跃瞬态电流（Fig. 8） | 复现参数，核查定电导开关电压尖峰与瞬态贴合度 |
| [pdf:p5] | Sec. IV、**Fig. 9–11** | 主步长 1.5–100 μs 扫描总损耗曲线（Fig. 9，含 3.5%–5% 与 1.75%–1.9%）；RTDS 与 Matlab 60 Hz 基波（Fig. 10）与 5 kHz 以内 THD（Fig. 11） | 评估人工损耗随步长增长及核实 Fig. 11 图例与正文微差 |
| [pdf:p6] | Sec. V–IX、**Table A.1** | 结论；跨卡 Bergeron 线完整正/零序参数（Table A.1）；致谢（NCSU Peter Liu）；参考文献 [1]–[10] 与传记 | 抄录跨卡线精确参数或追查 [1]、[5]、[8]、[9] 文献 |
