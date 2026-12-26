# An FPGA-Based IGBT Behavioral Model With High Transient Resolution for Real-Time Simulation of Power Electronic Circuits

**作者**：Hao Bai, Chen Liu, Akshay Kumar Rathore, Damien Paire, Fei Gao
**出处**：IEEE Transactions on Industrial Electronics, Vol. 66, No. 8, pp. 6581–6591
**年份**：2019
**DOI**：10.1109/tie.2018.2870354
**Zotero key**：N35N4HZE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子 HiL 实时仿真中，理想、双值电导、戴维南与 ADC 模型仅描述稳态，无法反映开关交叠损耗及结温耦合；器件级动态模型则面临非线性迭代耗时与亚 100 ns 暂态需纳秒分辨率的矛盾，既有实测缩放、物理模型、特定工况数据手册及 100 ns 栅电荷模型各有泛化性、算力、栅极缺失或分辨率局限 [pdf:p1–p2 Sec. I]。

### 方法机制
本文提出面向 FPGA 的静态/动态双层解耦 IGBT 行为模型，参数直接取自数据手册（输出/转移特性、极间电容、二极管反向恢复曲线），无需在线迭代或离线预存波形 [pdf:p2–p3 Sec. I–II.A]：
- **系统级（微秒步长，40 MHz）**：由静态模型、网络求解与暂态参数计算（TPC）组成 [pdf:p3 Fig. 2] [pdf:p6 Sec. III.A]。静态模型将饱和区输出特性分段线性化为诺顿等效（$G_S \parallel I_S$），按结温 $T_j$ 在 25/150 °C 线性插值 [pdf:p2–p3 Fig. 3] [pdf:p5 Sec. II.E]；网络求解用显式欧拉分区法并行算矩阵-向量乘 $y^{n+1}=Wx^{n+1}+S^{n+1}$ [pdf:p6 Fig. 7]；TPC 用转移特性、反向恢复及 $\ln(x)/e^x$ LUT 非迭代算出各阶段时长 $\Delta t_i$、斜率 $k_i$ 与时间常数 $\tau_i$ 传给器件级 [pdf:p6 Fig. 8]。
- **器件级（5 ns 分辨率，200 MHz）**：基于显式等效电路（常值 $C_{ge}$、分段线性 $C_{cg}(v_{ce})$，合 $C_{ce}$ 与 $i_{mos}$ 为端口等效），将感性开通分为 6 阶段（栅压至 $V_{th}$、电流升至 $I_L$、反向恢复至 $I_{rr}$、$v_{ce}$ 降至 $V_{tp}$ 且 $i_d$ 衰减、米勒平台 $V_{ge(pl)}$ 下 $v_{ce}$ 慢降至 $V_{ce(on)}$、栅压按 $\tau_2$ 充至 $V_{g+}$），感性关断分为 4 阶段（Stage 1–3 为开通 Stage 6–4 逆过程，Stage 4 瞬跌后指数拖尾）[pdf:p3–p5 Fig. 4–5]。各阶段统一为线性或一阶指数方程，经 II=1 流水线每 5 ns 输出 $v_{ce},i_{ce},v_{ge},P_D$ [pdf:p6–p7 Fig. 9, Table I]。
- **硬件实现**：NI LabVIEW FPGA + IP Builder（Vivado HLS）生成 IP 核，运行于 SCTL 与 40-bit 定点格式 [pdf:p5 Sec. III] [pdf:p7 Sec. III.B]。

### 精确边界条件
- **已验证范围**：以 Infineon IGW40T120 参数在 XC7K410T（NI PXIe-7975R）上实时仿真开环四相 FIBC（4 管，$1\,\mu\text{s}/5\text{ ns}$）与三相五电平 MMC（48 管、24 动态模块，$2\,\mu\text{s}/5\text{ ns}$），对照 Saber `igbt1_3` 离线模型 [pdf:p7–p9 Fig. 10–12]。
- **显式前置条件**：$C_{ge}$ 常值，$C_{cg}$ 仅在 $[V_{ce(\min)},V_{tp}]$ 线性变化；开通 Stage 2–5 与反向恢复衰减线性近似，取 $V_{ge(pl)}=V_{ge(dc)}$、衰减时长 $\Delta t_4^{on}$；关断 Stage 3 假定 $i_{ce}$ 不变，Stage 4 假定快跌瞬时完成且 $\alpha,\tau_{HL}$ 常值；温补仅用 25/150 °C 两点；MMC 假定同 SM 两管暂态非独立 [pdf:p3–p5 Sec. II.B–E] [pdf:p8 Sec. IV.B]。
- **本文未涵盖或未报告**：无硬件样机实测对比；未报告热网络方程、结温设定与闭环温升；未单列关断 Stage 1–3 解析式、40-bit 小数位宽、子模块独立资源、误差公式及软开关/故障工况 [pdf:p5–p9 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与参数配置
- **公式主干**：式 (1) $C_{cg}$ 在 $V_{ce(\min)}$、$(V_{ce(\min)},V_{tp}]$、$>V_{tp}$ 取 $C_{cg(l)}$、$k_C v_{ce}+b_C$、$C_{cg(s)}$；式 (2)–(5) 门极方程 $C_{ge}\dot{v}_{ge}=\frac{d[C_{cg}(v_{ce}-v_{ge})]}{dt}+\frac{V_g-v_{ge}}{R_g}$，过渡区式 (4) 原图为 $R_g(2k_C v_{ce}-k_C v_{ge}+b_C)\dot{v}_{ce}-R_g(k_C v_{ce}+b_C+C_{ge})\dot{v}_{ge}=v_{ge}-V_{g+}$（文本层误提 `v.ce`），$\dot{v}_{ge}=0$ 化为式 (5) [pdf:p3 Eq. (1)–(5)]。开通式 (6)–(16) 给 $\tau_1=R_g(C_{ge}+C_{cg(s)})$、$\tau_2=R_g(C_{ge}+C_{cg(l)})$、$\Delta t_1^{on}=-\tau_1\ln[(V_{g+}-V_{th})/(V_{g+}-V_{g-})]$、$\Delta t_2^{on}=-\tau_1\ln[(V_{g+}-V_{ge(dc)})/(V_{g+}-V_{th})]$、$k_{i1}^{on}=I_L/\Delta t_2^{on}$、$\Delta t_3^{on}=I_{rr}/k_{ir1}$（原稿注：正文斜率为 $k_{i1}^{on}$，式 (10) 印作 $k_{ir1}$）及 Stage 4–5 时长斜率；式 (17) 拖尾 $i_{ce}=\alpha I_{ce(on)}e^{-t/\tau_{HL}}$；式 (18) 温补 $X^{(T_j)}=0.008(X^{150}-X^{25})(T_j-25)+X^{25}$；式 (19)–(20) 硬件输出 $u(t)=kt+U_0$ 与 $(U_0-U_{in})e^{-t/\tau}+U_{in}$ [pdf:p4–p5 Eq. (6)–(18)] [pdf:p7 Eq. (19)–(20)]。
- **电路与器件**：FIBC（Table II）：72 V，$R_L=10\,\Omega$，$L_{1\sim4}=400\,\mu$H，$C_{1\sim2}=200\,\mu$F，10 kHz，占空比 0.7，$90^\circ$ 相移，$V_g=0/15$ V，$R_g=30\,\Omega$ [pdf:p7 Table II]。MMC（Table VI）：$V_{dcp},V_{dcm}=1000$ V，负载 $10\,\Omega/1$ mH，50 Hz，载波 1 kHz，$V_g=0/15$ V，$R_g=50\,\Omega$（原稿注：Table VI 印作桥臂电感 $L_m=5$ mF、SM 电容 5 mH，系单位互换笔误）[pdf:p8 Table VI]。IGW40T120（Table VIII）：$G_S=74.1$ S，$I_S=70.1$ A，$\alpha=0.5$，$\tau_{HL}=100$ ns，$C_{ge}=2.4$ nF，$C_{cg(s)}=0.04$ nF，$C_{cg(l)}=1.91$ nF，$V_{ce(\min)}=1$ V，$V_{tp}=10$ V，13 点转移表（6.30–12.16 V / 0–100 A）；`igbt1_3` 见 Table IX（末两列均印 $V_1(\text{V})$，值 1 与 10）[pdf:p9 Table VIII–IX]。

### 核心量化表

**表 A：XC7K410T 时序（Table I）与整机资源（Table III）** [pdf:p6–p7 Table I, III]

| 项 | 模块 / 资源 | 时钟 / 总量 | II / FIBC | 延迟 / MMC | 时间 / 占比 (FIBC ; MMC) |
|---|---|---:|---:|---:|---|
| 时序 | Static / Network (FIBC;MMC) | 40 MHz | 2 / 2;5 | 1 / 1;4 | 25 ns / 25 ns ; 100 ns |
| 时序 | TPC 40 MHz (FIBC;MMC) | 40 MHz | 1 | 15 (375 ns) | 450 ns (4管) ; 950 ns (24 SM) |
| 时序 | TPC 200 MHz (FIBC;MMC) | 200 MHz | 1 | 101 (505 ns) | 520 ns (4管) ; 620 ns (24 SM) |
| 时序 | Dynamic Model | 200 MHz | 1 | 24 | 120 ns (输出步长 5 ns) |
| 资源 | Slice Registers / LUTs | 508,400 / 254,200 | 56,539 / 62,737 | 92,600 / 104,574 | 11.1%;18.2% / 24.7%;41.1% |
| 资源 | Block RAMs / DSP48s | 795 / 1,540 | 92 / 162 | 92 / 388 | 11.6%;11.6% / 10.5%;25.2% |

**表 B：开关时间（Table IV）与相对 Saber 平均误差（Table V, VII）** [pdf:p8 Table IV–V, VII]

| 时间 | FIBC 所提/参考 | MMC 所提/参考 | 误差指标 (Table V/VII) | 平均误差 |
|---|---|---|---|---:|
| $t_{d(on)}$ | 41.5 / 41.9 ns | 68.1 / 64.2 ns | FIBC：$V_{C1}$ / $V_{out}$ / $I_L$ / $I_{in}$ | 0.22% / 0.23% / 1.01% / 1.01% |
| $t_r$ | 36.1 / 30.8 ns | 48.5 / 42.0 ns | FIBC：$E_{turn\text{-}on}$ / $E_{turn\text{-}off}$ | 4.09% / 10.8% |
| $t_{d(off)}$ | 157.4 / 142.0 ns | 308.2 / 311.2 ns | MMC：$V_{out}$ / $I_{load}$ | 0.87% / 0.79% |
| $t_f$ | 167.6 / 171.4 ns | 165.0 / 174.7 ns | MMC：$E_{on}$ / $E_{off}$ | 5.76% / 9.68% |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与核验要点（Table I–IX 均缺失于文本层，以原图为准） | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 Sec. I] | 题录、Sec. I | 元数据、IEEE TIE 66(8)、DOI 与 HiL 背景 | 核对出处与背景 |
| [pdf:p2 Fig. 1] | Fig. 1、Sec. I–II.A | 传统 IGBT 等效电路与四类既有模型局限 | 查证文献缺口 |
| [pdf:p3 Fig. 2–4] | Fig. 2–4、Eq. (1)–(5) | 双层框图、诺顿静态、显式电路与门极式（Eq. (4) 核正） | 复核架构与推导 |
| [pdf:p4 Fig. 5] | Fig. 5、Eq. (6)–(14) | 开通 6/关断 4 阶段图与开通 Stage 1–4（Eq. (10) 印 $k_{ir1}$） | 核对分段与斜率 |
| [pdf:p5 Fig. 6] | Fig. 6、Eq. (15)–(18) | Stage 5–6、拖尾、温补式与 40/200 MHz 时序图 | 查证双时钟同步 |
| [pdf:p6 Table I] | Fig. 7–8、Table I | 欧拉分区、TPC 硬件与 $\ln/e^x$ LUT 及模块时序 | 查证 II 与时钟 |
| [pdf:p7 Table II–III] | Fig. 9–10、Table II–III | 动态框图、FIBC/MMC 主电路、FIBC 参数与资源表 | 复核硬件与资源 |
| [pdf:p8 Table IV–VII] | Fig. 11、Table IV–VII | FIBC 波形/暂态、开关时间、误差与 MMC 参数（Table VI 单位互换） | 核验波形与误差 |
| [pdf:p9 Table VIII–IX] | Fig. 12、Table VIII–IX | MMC 波形/暂态及 IGW40T120/Saber 参数全表 | 复现器件与 MMC |
| [pdf:p10 Ref.] | Ref. [4]–[30]、简介 | 参考文献与前三作者履历 | 追踪引文脉络 |
| [pdf:p11 Bio] | 作者简介 | 后两作者履历与照片 | 查证作者背景 |
