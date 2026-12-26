# Low Cost and Optimized FPGA-HIL Real Time Simulation of a Boost Converter Powered by a Photovoltaic Panel

**作者**：Rodolfo Orosco Guerrero, Elías Rodríguez Segura, Juan Martínez Nolasco, Fany Rodríguez García
**出处**：IEEE Latin America Transactions, Vol. 22, No. 11, pp. 962–970（正文西班牙语，题名与摘要英文）
**年份**：2024
**DOI**：10.1109/tla.2024.10738270
**Zotero key**：8SJQSIC8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
面向光伏（PV）阵列供电的 Boost 变换器，建立低成本 FPGA（NI myRIO-1900）实时硬件在环（HIL）动态模型 [pdf:p1 Abstract] [pdf:p4 Sec. IV]。针对同类工作常脱耦仿真或依赖牛顿-拉夫逊/泰勒展开求解 PV 指数非线性的延迟与资源痛点 [pdf:p1–p2 Sec. I]，本文以状态变换和 1D 查找表（LUT）免除在线迭代，实现 100 ns 单步计算延迟 [pdf:p1 Abstract] [pdf:p5 Sec. IV-B]。

### 方法机制
1. **PV 与 Boost 耦合建模**：以含 $R_s, R_{sh}$ 的 $N_s$ 串联单二极管模型描述 PV，合并分流为 $I_{dsh}$ [pdf:p2 Fig. 1]。变换器侧保留线缆电阻 $R_t$、$C_1, L, C_2$ 与阻性负载 $R_o$ [pdf:p2 Fig. 2]，仅建 $Q$ 导通/$D$ 关断（$u=0$）与 $Q$ 关断/$D$ 导通（$u=1$）两子电路 [pdf:p3 Fig. 3–4]。
2. **归一化二极管电压变换**：定义 $x_1=\frac{N_s}{a}V_D, x_2=I_L, x_3=V_{C2}$ [pdf:p3 Sec. III]。忽略辐照度导数 $\dot{G}$ 后对 $V_{C1}$ 回路求导并代入电容方程，将 PV 非线性封装为 $f(x_1)$ 与 $I_{dsh}(x_1)$，得显式三阶状态方程 [pdf:p3 Eq. (7)–(18)]。
3. **离散重构与组合掩码**：前向欧拉离散后，针对 myRIO 级联加/乘法每级 1 周期的特点，合并步长 $T$ 与常系数（$f_T=Tf$），用无周期开销的组合 AND 掩码实现开关项 $x_{2u}, x_{3u}$ [pdf:p4 Eq. (20)–(21)]，单步压缩至 4 周期（40 MHz 下 100 ns）[pdf:p5 Tabla I]。
4. **1D LUT 满幅映射**：$f_T(x_1)$ 与 $I_{dsh}(x_1)$ 各存于 $2^{14}\times 32\text{-bit}$（64 KB）块存储 LUT（查表 1 周期）；$x_1$ 用 `IQ(14,9)` 编码并按 $V_{oc}$ 选定缩放常数 $a$，使 $[0,V_{oc}]$ 满幅对齐 $2^{14}$ 地址 [pdf:p4 Eq. (22)–(23)]。

### 精确边界条件
- **已验证范围**：10 块串联 250 W PV（ReneSola Virtus II）+ Boost；纯阻负载 $366\ \Omega$、恒定 $G=500\ \text{W/m}^2$、$25\ ^\circ\text{C}$；开环 50 kHz PWM（$u$ 占空比 100%/75%/50%，对应 $Q$ 占空比 0%/25%/50%）；myRIO HIL 与 MATLAB/Simulink 浮点离线仿真对标 $I_L, V_{C1}, V_{C2}$ [pdf:p5–p7 Sec. VI]。
- **显式前置条件**：温度视为常量（$K_t$ 恒定）[pdf:p2 Eq. (6)]；忽略 $Q, D$ 导通/动态电阻等寄生损耗 [pdf:p1 Abstract] [pdf:p2–p3 Sec. III]；忽略 $\dot{G}$ [pdf:p3 Eq. (8)]；需加饱和约束 $0\le x_1\le V_{oc}/a, x_2\ge 0, x_3\ge 0, 0\le G\le G_{nom}$ [pdf:p3–p4 Eq. (19)]。
- **本文未涵盖或未报告**：温度动态与器件寄生损耗（留待后续）[pdf:p1–p3 Sec. II–III]；DCM 模态 [pdf:p3 Fig. 3–4]；闭环控制、辐照度/负载阶跃与物理样机实测 [pdf:p5–p7 Sec. VI]；FPGA 综合后实际 LUT/FF/DSP/BRAM 资源占用 [pdf:p4–p5 Sec. IV]；离散步长 $T$ 具体取值、I/O 延时及 $x_2, x_3$ 与中间节点定点位宽 [pdf:p4–p5 Sec. IV]；结论所提流水线与 4 机同核并行的实现与实测 [pdf:p7 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **PV 电流** [pdf:p2 Eq. (5)–(6)]：$I_G=\frac{I_{Gn}}{G_{nom}}G+K_t$，$I_{dsh}(x_1)=I_o(e^{ax_1/V_t}-1)+\frac{ax_1}{R_{sh}}$，令 $I_{pvp}=I_G-I_{dsh}(x_1)$ [pdf:p3 Eq. (13)]。
- **连续状态方程** [pdf:p3 Eq. (12)] [pdf:p3 Eq. (18)]：
  $$\dot{x}_1=f(x_1)(I_{pvp}-x_2),\quad \dot{x}_2=\frac{ax_1-x_3u-(N_sR_s+R_t)I_{pvp}}{L},\quad \dot{x}_3=\frac{x_2u-x_3/R_o}{C_2}$$
  其中 $f(x_1)=\big[aC_1\big(1+(N_sR_s+R_t)(\frac{I_o}{V_t}e^{ax_1/V_t}+\frac{1}{R_{sh}})\big)\big]^{-1}$。
- **FPGA 重排离散模型与 LUT 缩放** [pdf:p4 Eq. (21)–(23)]：
  $$x_1(k+1)=(x_1-f_Tx_2)+f_TI_{pvp},\quad x_2(k+1)=x_2+\frac{aT}{L}x_1-\frac{T}{L}x_{3u}-\frac{T(N_sR_s+R_t)}{L}I_{pvp}$$
  $$x_3(k+1)=(1-\frac{T}{R_oC_2})x_3+\frac{T}{C_2}x_{2u},\quad 0\le x_1\le\frac{2^{14}-1}{2^5},\quad a=\frac{2^5V_{oc}}{2^{14}-1}$$
  式中 $f_T=Tf(x_1)$；$u=0$ 时 $x_{2u}=x_{3u}=0$，$u=1$ 时分别取 $x_2,x_3$ [pdf:p4 Eq. (21)]。

### 实验配置
- **软硬件平台**：MATLAB/Simulink（浮点，Win10，AMD A6-7310 @ 2 GHz；100 ms 仿真耗 10–13 s，$u=50\%$ 最慢）vs. NI myRIO-1900（LabVIEW FPGA，40 MHz，单步 4 周期 = 100 ns：$x_1, x_2$ 占 4 周期，$x_3$ 占 2 周期）[pdf:p5 Tabla I]。
- **对象参数** [pdf:p5 Tabla II–IV]：10 块串联 ReneSola Virtus II 250 W（单板 60 片，$P_{max}=250\ \text{W}, I_{mp}=8.45\ \text{A}, V_{mp}=30\ \text{V}, I_{sc}=9.04\ \text{A}, V_{oc}=37.5\ \text{V}$）；Simulink 单板参数 $R_{sh}=200.32\ \Omega, R_s=0.3832\ \Omega, V_t=1.42\ \text{V}, I_0=30.295\ \text{pA}, N_s=60, I_{Gn}=9.06\ \text{A}$；Boost 参数 $R_t=0.22\ \Omega, C_1=82\ \mu\text{F}, C_2=150\ \mu\text{F}, L=16\ \text{mH}$（原表印作 $I_L$），$R_o=366\ \Omega, G=500\ \text{W/m}^2, 25\ ^\circ\text{C}$，PWM 50 kHz [pdf:p5 Sec. VI]。

### 核心量化表（Simulink 浮点 vs. myRIO HIL；“未单列”指正文未报精确值）[pdf:p6–p7 Sec. VI]

| 状态 | $u$($Q$) | 稳态均值 | 稳态均绝误 | 稳态相对误 | 瞬态/脉动绝误（正文） | 证据 |
| --- | --- | --- | --- | --- | --- | --- |
| $I_L$ | 100%(0%) | 681.6 mA | -76.1 µA | -0.011% | 未单列（轴 -2~4 mA） | [pdf:p6 Fig. 5] |
| $I_L$ | 75%(25%) | 1.2 A | 204.62 µA | 0.017% | 未单列（见注 1） | [pdf:p6 Fig. 6] |
| $I_L$ | 50%(50%) | 2.58 A | 669.93 µA | 0.026% | 近 ±15 mA（见注 1） | [pdf:p6 Fig. 7] |
| $V_{C1}$ | 100%(0%) | 未单列（窗 249.4–249.7 V） | 32.9 mV | 0.013% | 未单列（轴 0~0.2 V） | [pdf:p6 Fig. 8] |
| $V_{C1}$ | 75%(25%) | 未单列（窗 246–246.5 V） | 46.5 mV | 0.018% | 未单列（轴 0~0.2 V） | [pdf:p6 Fig. 9] |
| $V_{C1}$ | 50%(50%) | 未单列（窗 236.2–236.4 V） | 98.8 mV | 0.042% | 近 +380 mV（峰值） | [pdf:p7 Fig. 10] |
| $V_{C2}$ | 100%(0%) | 未单列（窗 249.4–249.6 V） | -6.2 mV | 称几乎为零 | 未单列（轴 -0.02~0.04 V） | [pdf:p7 Fig. 11] |
| $V_{C2}$ | 75%(25%) | 未单列（窗 328.85–328.95 V） | -8.3 mV | 称几乎为零 | 未单列（轴 -0.2~0.2 V） | [pdf:p7 Fig. 12] |
| $V_{C2}$ | 50%(50%) | 472.7 V | 10.4 mV | 称几乎为零 | 瞬态 ±250 mV；稳态 ±100 mV（0.021%） | [pdf:p7 Fig. 13] |

> **原稿微差中性注记**：① 正文称 $u=50\%$ 时 $I_L$ 绝误近 `±15 mA` [pdf:p6 Sec. VI]，而 Fig. 7 下图纵轴 `-0.2~0.2 A` 显示稳态带超 `±0.1 A`（Fig. 6 纵轴 `-0.1~0.1 A` 稳态带超 `±0.05 A`）[pdf:p6 Fig. 6–7]；② $f, I_{dsh}$ 上下界含额外 $N_s$ 因子 [pdf:p4 Sec. III]，与 Eq. (12)–(13) 直接代入略有差异 [pdf:p3 Eq. (12)–(13)]；Tabla I 文本误引“(20)”实为 Eq. (21) [pdf:p4–p5 Tabla I]；节号缺 `V.`；Tabla IV 电感栏印作 `I_L` [pdf:p5 Tabla IV]；③ 正文称仿真 100 ms [pdf:p5 Sec. VI]，但 Figs. 5,6,8,9,11,12 横轴为 50 ms，Figs. 7,13 为 80 ms，仅 Fig. 10 为 100 ms [pdf:p6–p7 Fig. 5–13]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 资产与版面 | 展示内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1 首页] | 题名、英文摘要、第 I 节 | 刊头、基金与作者脚注、代码/视频链接、LabVIEW FPGA 优势与文献综述 [1]–[11] | 核对官方题录、代码链接与定位 |
| [pdf:p2 Fig. 1–2] | 第 I 节续、II–III 节；Eq. (1)–(6) | 文献综述 [11]–[15]；PV 单二极管等效电路（Fig. 1）与 PV+Boost 拓扑（Fig. 2） | 回查 PV 建模假设与一次接线 |
| [pdf:p3 Fig. 3–4] | 第 III 节续；Eq. (7)–(19) | 开关两模态子电路（Fig. 3–4）；$x_1$ 变换、忽略 $\dot{G}$ 推导与耦合状态方程 (18)–(19) | 复现状态空间推导与核对 $u$ 极性 |
| [pdf:p4 Eq. (20)–(23)] | 第 III 节末、IV 节（IV-A、IV-B 头） | 函数上下界；前向欧拉 (20) 与重排式 (21)、AND 掩码、64 KB LUT、`IQ(14,9)` 与 $a$ (22)–(23) | 复现离散重构、LUT 缩放与上界微差 |
| [pdf:p5 Tabla I–IV] | 第 IV-B 节续、VI 节 | 4 周期/100 ns 延迟表（Tabla I）；工况与耗时；PV（Tabla II–III）与 Boost（Tabla IV）参数 | 核查时钟排程、工况与全套参数 |
| [pdf:p6 Fig. 5–9] | 第 VI 节续 | $I_L$（Fig. 5–7）与 $V_{C1}$（Fig. 8–9）双仿真对比、放大窗及误差曲线 | 核验 $I_L$ 纹波错位与 `±15 mA` 微差 |
| [pdf:p7 Fig. 10–13] | 第 VI 节末、VII 节、文献 [1]–[5] | $V_{C1}$（Fig. 10）与 $V_{C2}$（Fig. 11–13）波形与误差；结论（流水线与 4 机并行展望） | 核验 $V_{C1}$ 直流偏置与 $V_{C2}$ 误差 |
| [pdf:p8 Refs/Bio] | 参考文献 [5]–[16]、前 3 位作者简介 | 完整引文 [5]–[16] 与前 3 位作者英文履历及照片 | 追溯引文 [14]–[16] 与作者背景 |
| [pdf:p9 Bio] | 第 4 位作者简介 | Fany Rodríguez García 英文履历与照片（半页排版） | 核对第 4 位作者履历 |
