# Fast Simulation Model of Voltage Source Converters With Arbitrary Topology Using Switch-State Prediction

**作者**：Shilin Gao, Yankan Song, Ying Chen, Zhitong Yu, and Rui Zhang
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 10, pp. 12167–12181, Oct. 2022
**年份**：2022
**DOI**：10.1109/TPEL.2022.3176687
**Zotero key**：ZJ8B7MGM
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
EMTP 型电磁暂态（EMT）仿真含大量电压源换流器（VSC）的系统效率低，作者归纳 4 类成因：详细开关模型需微秒级步长、开关多致导纳矩阵维数高、开关频繁动作触发高维 LU 分解、每步须全局迭代求解离散非线性代数方程以得可行开关状态 [pdf:p1–p3 Sec. I–II]。本文针对第 4 项瓶颈，提出基于开关状态预测的非迭代快速详细 EMT 模型，适用于半桥换流器（HBC）串并联构成的任意拓扑 VSC [pdf:p2 Sec. I] [pdf:p4 Sec. III-A]。

### 方法机制
1. **结构分解与局部解耦**：常见 VSC 均可划分为三类基本半桥的串并联：两电平半桥（HBC）、三电平 T 型半桥（THBC）与三电平中点钳位半桥（NPCHBC） [pdf:p2 Sec. I] [pdf:p4 Fig. 2]。单步长内各 HBC 开关状态仅取决于本单元电容电压（$v_c,v_{cp},v_{cn}$）、输出电流 $i_o$ 与门极信号 $G$，几乎不受外电路及其他 HBC 影响；电容电感使状态变量不突变，可用 $t-\Delta t$ 时刻量预测 $t$ 时刻状态 [pdf:p4 Sec. III-A]。
2. **两步开关状态预测**：
   - **初步预测**：将开关分为 IGBT/二极管开关组（3 态：State 0 全断、State 1 仅二极管通、State 2 仅 IGBT 通）与单二极管（2 态），由有限状态机依 $t-\Delta t$ 时刻 $v_{ce},i_{ce}$ 及 $G(t)$ 给出初步状态，再映射为二值开关 $x_i(t)\in\{0,1\}$（对应 $R_{\text{off}}/R_{\text{on}}$） [pdf:p4–p5 Sec. III-B]。
   - **同时换流预测**：针对 IGBT 动作引起二极管被动通断的耦合，将三类 HBC 在正/负 $i_o$ 下统一等效为主动支路（PA1、PA2 或 NA1、NA2）与被动续流支路（PP 或 NP） [pdf:p5 Fig. 5]，结合门极互补/互斥约束，以决策树修正初步状态 [pdf:p5–p6 Sec. III-C]。纯续流状态无需此步 [pdf:p6 Sec. III-C6] [pdf:p8 Sec. V-A1]。
3. **非迭代流程与实现**：多相/多模块 VSC 逐一预测各 HBC 即得全网开关向量 $X(t)$ [pdf:p6–p7 Sec. III-D]。每步依次解控制、预测 $X(t)$、建 VSC 等效电路与全网节点导纳矩阵并直解线性方程 $Y(t)v(t)=i_s(t)+i_h(t)$，消除传统 $X_k(t)=X_{k-1}(t)$ 全局迭代 [pdf:p3 Fig. 1] [pdf:p7 Fig. 8]。在 PSCAD/EMTDC 中面向对象封装为自定义类，可与需迭代单开关共存 [pdf:p7 Sec. IV-B–C]。

### 精确边界条件
- **已验证范围**：PSCAD/EMTDC 离线 CPU 固定步长（1/2/5/10 μs）仿真，涵盖三类单相 HBC（健康、节点接地短路、闭锁/纯续流及整流/逆变）、三相两电平 VSC（A/B 主动+C 被动整流）、Boost、Buck、MMC、DAB、10–80 模块 SST 及 6 换流器 380 V 直流微电网 [pdf:p8–p14 Sec. V, Appendix]。
- **显式前置条件**：① 开关为二值电阻（$R_{\text{on}}/R_{\text{off}}$），电感、电容与变压器为线性模型 [pdf:p3 Sec. II-A] [pdf:p8–p9 Sec. V-A]；② 决策树仅针对 IGBT 型 VSC，MOSFET 等须修改 [pdf:p5 Sec. III-C3]；③ 门极满足防直通/互补约束（两电平 $T_1,T_2$ 互斥；THBC $T_1/T_3$ 与 $T_2/T_4$ 互补且 $T_1,T_2$ 互斥；NPCHBC $T_1/T_3$ 与 $T_2/T_4$ 互补） [pdf:p5 Sec. III-C2]；④ 依赖小步长下状态变量不突变近似 [pdf:p4 Sec. III-A]。
- **本文未涵盖或未报告**：① 未实现 ADC 开关模型与实时硬件在环测试（未来工作） [pdf:p13 Sec. VI]；② 未实现变步长求解器（未来工作） [pdf:p13 Sec. VI]；③ 未单列 LU 分解耗时占比或结合戴维南消元对比；④ 未报告直流微电网 6 台换流器闭环控制参数（仅给主电路参数与 10 kHz 载波频率） [pdf:p11 Sec. V-A5] [pdf:p14 Table A4]；⑤ 未提供单开关与 HBC 共存的独立量化算例。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **核心公式与变量** [pdf:p2–p3 Eq. (1)–(6)]：$Y(t)v(t)=i_s(t)+i_h(t)$，$Y(t)=f_Y(X(t))$，$X(t)=[x_1(t),\dots,x_n(t)]$，$x_i(t)\in\{0,1\}$，$X(t)=f_X(v(t))$，$i_s(t)=f_I(Y(t))$；$x_i=0$ 关断（$10^8\ \Omega$），$x_i=1$ 导通（$0.005\ \Omega$） [pdf:p3 Sec. II-A] [pdf:p13 Table A1]。
- **开关组与单二极管初步转移** [pdf:p4–p5 Eq. (7)–(10)]：开关组 $s_i(t)\in\{0,1,2\}$ 依 $s_i(t-\Delta t), G(t), v_{ce}(t-\Delta t), i_{ce}(t-\Delta t), v_{\text{fvd}}$（常取 0）转移，映射 $x_i=1\ (s_i\in\{1,2\})$、$x_i=0\ (s_i=0)$；单二极管在 $s_i(t-\Delta t)=0\land v_{ce}(t-\Delta t)<-v_{\text{fvd}}$ 时置 1，$s_i(t-\Delta t)=1\land i_{ce}(t-\Delta t)>0$ 时置 0，映射 $x_i=s_i$。
  *原稿微差*：p4 Sec. III-B2 正文写单二极管“State 0: ON, State 1: OFF” [pdf:p4 Sec. III-B2]，但 p5 Fig. 4 与 Eq. (9)–(10) 为 State 0=$D_{\text{OFF}}$、State 1=$D_{\text{ON}}$ [pdf:p5 Fig. 4]；p4 将 finite-state machine 误印为“infinite state machine”；p7 Fig. 8 框图引“(11)”算 $Y'_{bb}$ 而 Eq. (11) 实为误差式 [pdf:p4 Sec. III-B1] [pdf:p7 Fig. 8]。
- **2-范数累积相对误差** [pdf:p9 Eq. (11)]：$\varepsilon(y)=\|y_{\text{ref}}-y\|_2/\|y_{\text{ref}}\|_2\times 100\%$，$y_{\text{ref}}$ 为 PSCAD/EMTDC 详细元件 $\Delta t=1\ \mu\text{s}$ 解 [pdf:p8–p9 Sec. V]。

### 实验配置
- **平台与基线**：PSCAD/EMTDC 自定义组件（单相两电平示例开源于 GitHub [38]），i7-7700K 4.2 GHz / 32 GB RAM [pdf:p7 Sec. IV-B] [pdf:p12 Sec. V-B]；基线为 PSCAD 内置详细 IGBT/二极管元件（迭代+线性插值） [pdf:p8 Sec. V] [pdf:p10 Sec. V-A3]。
- **算例参数**：单相 HBC（直流 1 kV，$R_{\text{dc}}=10\ \Omega$，$C=1000\ \mu\text{F}$ 或 $C_p=C_n=500\ \mu\text{F}$，$L_a=0.02\ \text{H}$，$R_a=2\ \Omega$，$L_s=0.08\ \text{H}$，$R_s=8\ \Omega$） [pdf:p13 Table A1]；三相 VSC（交流 1 kV，$L_s=0.1\ \text{H}$，$R_s=5\ \Omega$，$C=1000\ \mu\text{F}$，$R_d=10\ \Omega$，A/B 主动、C 被动） [pdf:p9 Sec. V-A2] [pdf:p13 Table A2]；10 模块 SST（直流 1 kV，单模块 0.1 kVA、0.1/0.1 kV、10 kHz、漏抗 0.65 pu、电容 1000 μF，$t=0.1\text{–}0.12\ \text{s}$ 交流短路） [pdf:p9 Sec. V-A3] [pdf:p13 Table A3]；0.38 kV 直流微电网（10 模块 SST、Buck、Boost、TPTLC、TPTLTC、TPTLNPCC，10 kHz，线阻 0.01 Ω，$t=0.5\ \text{s}$ Bus 3 负荷阶跃，时长 1 s） [pdf:p11 Sec. V-A5] [pdf:p14 Table A4]。

### 核心量化表

**表 1：三类单相 HBC 输出电流 $i_o$ 误差（$\Delta t=1\ \mu\text{s}$，%）** [pdf:p9 Table I]

| 工况 | 两电平逆变 | 两电平整流 | THBC 逆变 | THBC 整流 | NPCHBC 逆变 | NPCHBC 整流 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| 健康工况 | 0.0603 | 0.0107 | 0.0159 | 0.00568 | 0.0164 | 0.00494 |
| Node-1 接地短路 | 0.0478 | 0.0413 | 0.0108 | 0.0264 | 0.0763 | 0.0440 |
| Node-2 接地短路 | 0.0462 | 0.0131 | 0.0128 | 0.0390 | 0.0128 | 0.0191 |
| Node-3 接地短路 | 0.0723 | 0.0404 | 0.0131 | 0.0382 | 0.0527 | 0.0186 |
| 开关管闭锁 | 0.0596 | 0.0122 | 0.0163 | 0.0502 | 0.0162 | 0.0426 |

**表 2：9 类 VSC 误差（$\Delta t=1\ \mu\text{s}$，%）** [pdf:p11 Table II]

| 换流器类型 | 电容电压 $\varepsilon(x)$ | 桥臂电流 $\varepsilon(x)$ |
| --- | :---: | :---: |
| Boost / Buck | 0.00278 / 0.00378 | 0.0203 / 0.0345 |
| MMC / 10 模块 SST | 0.0123 / 0.0627 | 0.0130 / 0.286 |
| DAB DC–DC | 0.00154 | 0.451 |
| 单相 / 三相两电平 | 0.00497 / 0.00551 | 0.0315 / 0.0390 |
| 三相三电平 T 型 / NPC | 0.00439 / 0.00414 | 0.0175 / 0.0171 |

**表 3：大步长精度与效率对比** [pdf:p11 Sec. V-A3] [pdf:p12–p13 Sec. V-B, Fig. 24–25, Table III]

| 算例与步长 | 传统方法（PSCAD 内置） | 所提方法 | 加速比 / 对比 |
| --- | :---: | :---: | :---: |
| 10 模块 SST 短路（10 μs） | 误差 5.15%（现虚拟负电流） | 误差 3.84% | 所提方法略优 |
| 80 模块 SST（1 μs） | 每步迭代 1–3 次 | 非迭代 | 约 2× |
| 80 模块 SST（10 μs） | 原文未单列秒数 | 原文未单列秒数 | > 6× |
| 直流微电网（1 μs，1 s） | 143.47 s | 79.27 s | 1.81× |
| 直流微电网（2 μs，1 s） | 115.36 s | 53.16 s | 2.17× |
| 直流微电网（5 μs，1 s） | `fatal error`（Fig. 23 波形失真） | 32.98 s | `–` |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 内容摘要 | 直看场景 |
| :---: | --- | --- | --- |
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、DOI、摘要与 EMTP 低效四成因 | 核对元信息与背景 |
| [pdf:p2] | Sec. I–II-A, Eq. (1) | AVM/SFM/戴维南/ADC/预测综述；两大贡献；Eq. (1) | 查文献定位与贡献 |
| [pdf:p3] | Sec. II-A–B, Eq. (2)–(6), Fig. 1 | 开关耦合 Eq. (2)–(6)；传统迭代流程 Fig. 1 | 核对迭代判据 |
| [pdf:p4] | Sec. III-A–B, Eq. (7)–(8), Fig. 2–3 | 三类 HBC Fig. 2；开关组转移 Fig. 3 与 Eq. (7)–(8) | 核对拓扑与转移 |
| [pdf:p5] | Sec. III-B2–C4, Eq. (9)–(10), Fig. 4–5 | 单二极管 Fig. 4、Eq. (9)–(10)；等效拓扑 Fig. 5 | 核对 PA/NA 映射 |
| [pdf:p6] | Sec. III-C4–D, Fig. 6–7 | 同时换流决策树 Fig. 6；$N$ 相 VSC 划分 Fig. 7 | 复现决策树逻辑 |
| [pdf:p7] | Sec. IV-A–C, Fig. 8 | 非迭代 9 步流程 Fig. 8；面向对象封装 | 核对流程与编号 |
| [pdf:p8] | Sec. V-A1, Fig. 9–10 | HBC 测试电路 Fig. 9；三工况电流 Fig. 10 | 看闭锁纯续流 |
| [pdf:p9] | Sec. V-A1–A3, Eq. (11), Table I, Fig. 11–13 | 误差 Eq. (11)；Table I；三相 VSC；SST Fig. 13 | 查 Table I 原值 |
| [pdf:p10] | Sec. V-A3, Fig. 14–18 | SST 1 μs 正常/故障 Fig. 14–17；10 μs Fig. 18 | 看负电流尖峰 |
| [pdf:p11] | Sec. V-A3–A5, Table II, Fig. 19–21 | 10 μs 误差 Fig. 19；Table II；微电网 Fig. 20–21 | 查 Table II 原值 |
| [pdf:p12] | Sec. V-A5–B1, Fig. 22–24 | 微电网电压 Fig. 22、5 μs Fig. 23；SST 耗时 Fig. 24 | 看 5 μs 失真 |
| [pdf:p13] | Sec. V-B1–VI, Fig. 25, Table III, A1–A3 | 步长加速比 Fig. 25；Table III；结论；A1–A3 | 查 Table III/A1–A3 |
| [pdf:p14] | Appendix, Table A4, Refs [1]–[31] | 直流微电网参数 Table A4 与文献 [1]–[31] | 复现微电网参数 |
| [pdf:p15] | Refs [32]–[39], Biographies | 文献 [32]–[39]（含开源 [38]）与作者简历 | 查开源与团队 |
