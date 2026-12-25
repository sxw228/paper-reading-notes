# A Low-Cost Real-Time Hardware-in-the-Loop Testing Approach of Power Electronics Controls

**作者**：Bin Lu, Xin Wu, Hernan Figueroa, Antonello Monti
**出处**：IEEE Transactions on Industrial Electronics, Vol. 54, No. 2, pp. 919–931
**年份**：2007
**DOI**：10.1109/TIE.2007.892253
**Zotero key**：DSATQRHR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：纯软件仿真难复现真实电力电子工况，而 RT-Lab、RTDS、HyperSim 等商业 HIL 平台依赖昂贵专有硬件，既有低成本方案多为软实时、非实时或单求解器 `[pdf:p1 Sec. I]`、`[pdf:p3 Sec. III-B]`。本文构建全开源软件加商用 PC 的多求解器硬实时平台 VTB-RT，并提出四步电力电子控制实时 HIL 测试法 `[pdf:p1 Abstract]`、`[pdf:p5 Sec. IV]`。
- **平台机制与流程**：
  - **软件栈与求解器**：由 Linux（Mandrake、Redhat、Caldera、Suse）、RTAI（硬实时内核补丁，接管硬件中断）、Comedi 与 Comedilib（开源 DAQ 驱动）及移植重编译的 C++ VTB 求解器构成 `[pdf:p3 Sec. III-B]`、`[pdf:p11 Appendix]`。已移植块图型 SAC 与主求解器 SRC；SRC 基于自然守恒阻性伴随建模（RCM）及多背板混合信号机制，支持自然耦合与虚拟功率交换 `[pdf:p2 Sec. II]`、`[pdf:p3 Sec. III-B]`。
  - **硬实时实现**：内核模块 RT Task（`init_module()` 经 RTAI 控 8254 时钟按步长写消息）经单向 RT FIFO 触发用户态 Linux Process 轮询，依次执行 `DAQ_Input`、`Solve_State`、`DAQ_Output` `[pdf:p3–p4 Sec. III-D, Figs. 1–3]`；Windows VTB 生成的 XML 记法 `.vts` 原理图免编译直接导入 Linux VTB-RT `[pdf:p4–p5 Sec. III-E, Fig. 4]`。
  - **四步 HIL 法**：Step 1 VTB 或 Simulink 理想仿真；Step 2（可选）VTB–Simulink 非实时联仿；Step 3 控制器与对象拆分分布式仿真（非实时或双机硬实时）；Step 4 VTB-RT 跑控制器接真实功率硬件做硬实时 HIL `[pdf:p5–p6 Sec. IV, Fig. 5]`。
- **精确边界**：
  - **已验证范围**：案例一（100 W Boost 状态空间反馈）经 4 步于 PIII 800 MHz 与真实样机间实现 300 µs 硬实时 HIL `[pdf:p5–p8 Sec. V]`；案例二（H 桥逆变器电流 PI 控制）跳过 Step 2，在两台 NI VXI-872Bpc 间经 DAQ 模拟直连完成 250 µs 硬实时分布式仿真 `[pdf:p8–p11 Sec. VI]`；升级至 P4 2.66 GHz 两案分别达 50 µs（引 [10]）与 100 µs（减日志）`[pdf:p8 Sec. V]`、`[pdf:p10–p11 Sec. VI-C, Sec. VII]`。
  - **前提与限制**：硬件算力与 DAQ 速度决定最小步长并制约系统带宽，须权衡成本与带宽 `[pdf:p6 Sec. IV]`、`[pdf:p11 Sec. VII]`；DAQ 须受 Comedi 支持否则需自研驱动 `[pdf:p3 Table I]`；A/D、D/A 与积分引入一步延时，案例二步长超 2.1 ms 失稳 `[pdf:p8 Fig. 12]`、`[pdf:p9 Sec. VI-B]`。
  - **未涵盖与未报告**：案例一省略 Step 2、Step 3（见 [2]）及 50 µs 波形 `[pdf:p7–p8 Sec. V]`；案例二未展示接真实 H 桥硬件的 Step 4 实验 `[pdf:p9 Sec. VI-C]`，未报交流源幅频、电容 $C$、输入电感 $L$、开关频率与 100 µs 耗时分解；全文未给量化误差指标（RMSE、超调量、调节时间）及成本金额；文末 PHIL [13]、三相与电机驱动 [14] 及 FPGA 信号调理接口 [15] 仅综述，无细节参数或实测数据 `[pdf:p11 Sec. VII]`。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与拓扑配置
- **RCM 方程**（$I$ 流变量向量，$V$ 跨变量向量，$G$ 电导矩阵，$B$ 状态源向量，$t$ 时间，$h$ 步长）`[pdf:p2 Eq. (1)]`：$I(t)=G(t-h)*V(t-h)-B(t-h)$。
- **案例二 PI 与离散稳定性**：选 $\omega_{BW}=2\pi\times 100=628\text{ rad/s}$，$\varphi_{PM}=50^\circ$，延时补偿 $\varphi^*_{PM}=50^\circ+\omega_{BW}T_s/2=54.5^\circ$（$T_s=250\ \mu\text{s}$），得 $K_p=0.0169, K_i=7.8213$ `[pdf:p8–p9 Sec. VI-A]`；连续开环 Eq. (2)、梯形离散 Eq. (3) 及一步延时特征方程 Eq. (4) 为 `[pdf:p9 Eqs. (2)–(4)]`：
  $$G_O(s)=\frac{0.506s+234.4}{0.001s^2+0.01s},\; G_O(z)=\frac{0.506\frac{2}{T_s}\frac{z-1}{z+1}+234.4}{0.001(\frac{2}{T_s}\frac{z-1}{z+1})^2+0.01\frac{2}{T_s}\frac{z-1}{z+1}},\; 1+\frac{G_o(z)}{z}=0$$
- **实验配置**：案例一在 VTB 用平均开关 `Av_Switch (CCM-DCM)`，极点配置 $-2000,-5000$ 得 $k_1=-0.0161, k_2=-0.0206$；Step 2、3 经 `Simulink Signal` 与 dSpace 非实时联仿，Step 4 导出至 VTB-RT（1 个 `RT clock`、3 个 `RTVTB ADV PCI-1710 I/O Card`）接实物样机，TDS 1012 采 12→20 V 阶跃 `[pdf:p6–p8 Sec. V, Figs. 6–10]`。案例二为交流源、输入电感、单相四管整流桥、电容 $C$、双臂平均模块 `Av. PEBB` 逆变器带 $R$-$L$ 负载（$1\text{ mH}, 0.01\ \Omega$），PI 输出占空比 `2D-1`；Step 1 加反馈延时，Step 3 拆分为带 `RT clock` 与 `Comedi Board` 的两子系统跑于两台 NI VXI-872Bpc 经 NI PCI-6070E 模拟直连 `[pdf:p8–p10 Sec. VI, Figs. 11, 13, 15–16]`。

### 核心量化表

**表 1：VTB-RT 平台配置与实测步长**（`—` 表示原表未单列；整合 `[pdf:p3 Table I]`、`[pdf:p5 Table II]`、`[pdf:p8 Tables IV–V]`、`[pdf:p10–p11 Sec. VI–VII]`）

| 项 | Min (Tab. I) | Sug (Tab. I) | Boost (Tab. II) | H-bridge (Tab. V) | Adv (Tab. IV) |
|---|---|---|---|---|---|
| 宿主；CPU | —；P200MHz | —；P800MHz | PC；PIII 800MHz | NI VXI-872Bpc×2；PIII 1.26GHz | —；P4 2.66GHz |
| HDD；RAM | 2GB；64M | 10GB；128M | 10GB；128M SDRAM | 15GB；128M SDRAM | 60GB；512M SDRAM |
| PCI；Net | 1 PCI；— | ≥1 PCI；— | 10 Mbps ether net | 100 Mbps ether net | 10 Mbps ether net |
| DAQ | Yes (†) | Yes (†) | PCI1710, PCI1720 | NI PCI-6070E | PCI1710, PCI1720 |
| Linux；Kernel | — | — | Mandrake 9.0；2.4.20 | Mandrake 9.0；2.4.19 | RedHat 8.0；2.4.20 |
| RTAI；Comedi；Lib；gcc | — | — | 24.1.10；0.7.66；0.7.19；3.2 | 24.1.10；0.7.66；0.7.19；3.2 | 24.1.11；0.7.69；0.7.20；3.2 |
| 实测最小步长 | — | — | 300 µs | 250 µs | 50 µs [10]；100 µs (H-bridge) |

**表 2：Boost 样机参数与两案例关键值**（`[pdf:p5 Table III]`、`[pdf:p7–p9 Sec. V–VI]`、`[pdf:p8 Fig. 10]`）

| 项 | 原文数值与现象 |
|---|---|
| Boost (Tab. III) | 额定输入 12 V；输出 40 V；最大功率 100 W；负载 35 Ω；电感 46 µH；电容 1.360 mF；IRF540N；开关频率 50 kHz |
| Boost HIL | 12→20 V 阶跃：理想 12→20 V，实物 HIL 稳态 11.6→19.2 V（硬件损耗致偏低，300 µs 呈阶梯状） |
| H-bridge | 负载 1 mH, 0.01 Ω；$K_p=0.0169, K_i=7.8213$；失稳步长 2.1 ms；10 Hz 方波 1.5 A、正弦 2.5 A 波形吻合 |

**表 3：H 桥算例单步耗时分解**（`[pdf:p11 Table VI]`，NI VXI-872Bpc）

| 项 | Time Consumption | 对应模型 `[pdf:p10 Sec. VI-C]` |
|---|---|---|
| Solving — RCM | 71 µs | 电压源、二极管、开关、电阻、电感 |
| Solving — SRC | 116 µs | 传感器、数学函数、DAQ 接口（主要瓶颈） |
| Output and logging | 33 µs | 随每步记录变量数变化 |
| Additional overhead | 30 µs | 平台固有额外开销（正文称至少 30 µs） |
| **Minimum time step** | **250 µs** | 以上合计 |

- **原稿口径微差**：(1) Sec. IV 称低配硬件达 250 µs `[pdf:p6 Sec. IV]`，实测低配 PIII 800 MHz（Table II）为 300 µs `[pdf:p8 Sec. V]`，250 µs 实为较高配 VXI（Table V）所得 `[pdf:p9 Sec. VI-B]`；(2) 案例二主频 Table V 印 `1.26 GHz` `[pdf:p8 Table V]`，Sec. VII 印 `1.266 GHz` `[pdf:p11 Sec. VII]`；(3) Table II 列 `PCI1710` 与 `PCI1720` `[pdf:p5 Table II]`，而 Fig. 9 仅示 3 个 `RTVTB ADV PCI-1710 I/O Card`（正文写作 `VTB-RT ADV PCI-1710`）`[pdf:p7 Fig. 9]`；(4) 整流桥编号 Fig. 13 上 `D0, D1`、下 `D2, D3` `[pdf:p9 Fig. 13]`，Fig. 15 变为上 `D0, D3`、下 `D2, D1` `[pdf:p10 Fig. 15]`；Eq. (2)(3) 为 $G_O$，Eq. (4) 印为 $G_o$ `[pdf:p9 Eqs. (2)–(4)]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| `[pdf:p1]` | Abstract, Sec. I | 题录、作者单位、DOI、研究背景及文献综述 [1]–[10] | 核对元数据与背景引文 |
| `[pdf:p2]` | Sec. II, Eq. (1), Sec. III-A | VTB 五特性、SAC/SRC 求解器、RCM 方程 Eq. (1) | 核对 RCM 方程与符号 |
| `[pdf:p3]` | Sec. III-B–D, Table I | 开源四件套、Table I 最低与推荐硬件、RT Task 说明 | 查硬件门槛与 Comedi 限制 |
| `[pdf:p4]` | Sec. III-D–E, Figs. 1–4 | RT Task 与求解器伪代码、RT FIFO 机制与架构图 | 查轮询流程与 `.vts` 移植 |
| `[pdf:p5]` | Sec. III-E, IV, Fig. 5, Tabs. II–III | 四步 HIL 流程图、Boost 平台配置与样机参数表 | 核对四步法与样机参数 |
| `[pdf:p6]` | Sec. IV–V, Figs. 6–7 | 步长带宽权衡、Boost 原理图（`Av_Switch`）、理想波形 | 核对平均模型与理想响应 |
| `[pdf:p7]` | Sec. V-A, Figs. 8–9 | Boost 四步细则、Simulink 联仿图、VTB-RT 控制器图 | 核对 $k_1, k_2$ 与 PCI-1710 |
| `[pdf:p8]` | Sec. V–VI-A, Fig. 10, Tabs. IV–V, Figs. 11–12 | Boost HIL 波形、高配与 H 桥平台表、H 桥框图与根轨迹 | 查 300 µs 阶梯与 2.1 ms 界 |
| `[pdf:p9]` | Sec. VI-A–C, Fig. 13, Eqs. (2)–(4) | H 桥全原理图（`Av. PEBB`）、相角补偿与离散传函 | 核对梯形离散与延时公式 |
| `[pdf:p10]` | Sec. VI-C, VII, Figs. 14–16 | VTB 非实时电流波形、子系统拆分与双 VXI 架构 | 比对跟踪波形与双机互联 |
| `[pdf:p11]` | Sec. VII, App., Fig. 17, Tab. VI | 分布式示波器波形、250 µs 耗时表、PHIL/FPGA 进展 | 核对耗时瓶颈与实测波形 |
| `[pdf:p12]` | Appendix, Fig. 18, Refs [1]–[15] | 安装校验流程图、15 篇参考文献、Bin Lu 简介 | 查安装闭环与引文出处 |
| `[pdf:p13]` | Biographies | Xin Wu、Hernan Figueroa、Antonello Monti 简历 | 核对作者履历 |
