# A System-Level FPGA-Based Hardware-in-the-Loop Test of High-Speed Train

**作者**：Chen Liu, Xizheng Guo, Rui Ma, Zhongliang Li, Franck Gechter, and Fei Gao
**出处**：IEEE Transactions on Transportation Electrification, vol. 4, no. 4, pp. 912–921
**年份**：2018
**DOI**：10.1109/TTE.2018.2866696
**Zotero key**：5LPF9783
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：为高速列车电气系统（牵引+辅助）建 FPGA 实时 HIL 平台，脱离高压现场闭环测实体 TCU/ACU 策略与硬件 [pdf:p1–p2 Sec. I]。难点：① N 开关含 2^N 拓扑；② 电机慢机械响应与辅助高频谐振呈多时间尺度刚性（stiff）；③ CPU 步长难低于 1 μs，固定导纳 ADC 易生人工振荡，全状态逆矩阵内存开销大 [pdf:p1–p2 Sec. I]。
- **方法机制**：① **双 dSPACE 多核多速率解耦**：以电容 Cd 解耦牵引与辅助分置两台光纤互联 dSPACE；慢动态跑 dS1006 多核 CPU（80 μs），快主电路与电机电气跑 dS5203 FPGA（10 ns，40-bit 定点，Xilinx System Generator 生成 HDL，state-flow 结构），板内 PHS、核间 Gigalink 互联 [pdf:p5–p6 Sec. IV–V, Figs. 6, 10–11]；② **无矩阵求逆建模**：牵引双 4QC、计死区逆变器与电机用理想开关函数建变系数状态方程，免导纳求逆与逆矩阵预存 [pdf:p2–p3 Sec. II]、[pdf:p8 Sec. VI]；③ **辅助谐振分阶段解析**：半周期分 Stage 1–5，谐振期（Stage 2–3）按恒流电感假设化二阶 LC 方程为三角函数闭式解，免前态递推，由 FPGA FSM 执行 [pdf:p4–p5 Sec. III-B]、[pdf:p7–p8 Sec. V-C]。
- **精确边界**：**已验证**：实机 TCU 验证 4QC 互补电流、直流三级建压、15 Hz 同步调制双向能流、200 Hz 方波及 15.7 Hz 实测波形对照 [pdf:p7 Figs. 13–17]；实机 ACU 经示波器验证高频变压器与谐振电容波形及 ZCS 关断 [pdf:p8 Figs. 19–21]。**显式假设**：单步 Cd 压恒 [pdf:p2 Sec. II]；理想开关 [pdf:p2 Sec. II-A]；谐振设 diLf/dt=0、icd1(0)=0 [pdf:p4 Sec. III-B]；TCU/ACU 需前置断路器/继电器/温度信号及 24 V、110 V 供电 [pdf:p5–p6 Sec. IV-C]。**未报告/未涵盖**：全文无 Table；未报元件参数、额定功率、FPGA 型号、时钟、LUT/FF/DSP/BRAM 占用与定量误差；未含故障工况及辅助主电路实测对照 [pdf:p6–p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与硬件配置
- **双 4QC**（α1=SA−SB, α2=SC−SD）[pdf:p3 Eq. (1)]：dis1/dt=−(Rs1/Ls1)is1−(α1/Ls2)udc+us1/Ls1；dis2/dt=−(Rs2/Ls2)is2−(α2/Ls2)udc+us2/Ls2；dudc/dt=(α1is1+α2is2−idc)/Cd。
- **逆变器、死区与感应电机** [pdf:p3 Eq. (2)–(5)]：UAB=(S1−S3)Udc 等三线电压，idc=S1ia+S3ib+S5ic；死区下 S1=1 当 Vg1>0 或 (Vg1+Vg2=0 && Ic<0)。电机 αβ 系 dx/dt=Ax+Bu（x=[φrα,φrβ,isα,isβ]^T, σ=1−Lm²/(LsLr), Tr=Lr/Rr）；dω/dt=(np²Lm/JLr)(isβφrα−isαφrβ)−(np/J)TL。
- **辅助降压与谐振五阶段** [pdf:p4–p5 Eq. (6)–(19)]：Eq. (6) 写 L1、C1–C4 方程及副边 us1=(Sa1uc1−Sa2uc2)/m、us2=(Sa3uc3−Sa4uc4)/m。谐振 Stage 1 硬开关；Stage 2–3 由 Lk1Cd1 d²ucd1/dt²+ucd1=us1（ω0=1/√(Lk1Cd1)）得 ucd1=us1+(ucd1(0)−us1)cos(ω0t)、icd1=(us1−ucd1(0))ω0sin(ω0t)、iLk1=iLf−icd1；Stage 4 放电 ucd1=us1−(ILf/Cd1)t, icd1=−ILf, iLk1=0；Stage 5 全零续流。
- **拓扑与平台**：牵引含双二次绕组双 4QC（T1–T8）、共 Cd 与两套逆变器（S1–S12）驱 2 台电机 [pdf:p1–p2 Figs. 1–2]；辅助经 L1、C1–C4、降压（Sa1–Sa4, Lk1, Lk2）、谐振（Da1–Da8, Cd1, Cd2, Sa±, Lf, 600 V Cf）、逆变器（Sai1–Sai6）与 LC 滤波带负载 [pdf:p3 Fig. 4]。硬件含 2 台 dSPACE、双 PC、信号调理板、实机 TCU/ACU 与示波器：牵引 dS1006 双核（Master 算 Eq. (5)，Slave 算接触网/逻辑经 GL0 发 udc）+ dS5203、dS2401、dS4004、dS2103；辅助 dS1006 双核（slave_D 交互 udc/idc3 与负载，slave_E 算逻辑）+ dS5203（DAC 接示波器）、dS4004、dS2401 [pdf:p5–p7 Figs. 6–12, 18]。

### 核心量化指标（原文无 Table，按正文/图注实印整理）

| 指标项 | 原文实印值 | 证据定位 |
|---|---|---|
| 步长与延迟 | CPU: 80 μs；FPGA: 10 ns、40-bit 定点；牵引 20 latencies（200 ns）；辅助 30 latencies | [pdf:p5–p6 Sec. IV–V] |
| 通信与电源 | 光纤 1.25 GB/s；辅助 DAC 100 ns；供电 24 V、110 V；辅助母线 600 V | [pdf:p3–p5 Sec. III–IV]、[pdf:p8 Sec. V-C] |
| 牵引通道 | dS2401: 4；dS4004: 96；dS2103: 16；dS5203: 32 PWM + 2 DAC | [pdf:p5 Fig. 7] |
| 辅助通道 | PWM: 16（Fig. 18 分 4+2+6）；传感: 14；dS4004: 32；dS2401: 18 | [pdf:p5 Fig. 8]、[pdf:p7 Fig. 18] |
| 牵引观测 | 建压约 2800/3200/3600 V；同步 15 Hz；方波约 200 Hz；实测对比 15.7 Hz | [pdf:p7 Figs. 14–17] |
| 资源与误差 | FPGA 资源（LUT/FF/DSP/BRAM）与定量误差均未报告 | [pdf:p6–p8 Sec. V] |

### 原稿口径与排印注记
- Sec. V 先写 forward Euler，次句写 backward Euler 误差可接受 [pdf:p6 Sec. V]；Eq. (1) 首式分母印 Ls2，Eq. (4) 矩阵 A、B 有符号/行排印微差 [pdf:p3 Eq. (1), (4)]；Eq. (6) 第五式左印 duc2/dt（对应 C4），Eq. (8) 印 β1Lk1，Eq. (10) 前误引“(4)”，Eq. (12)–(13) 漏 Cd1 [pdf:p4 Sec. III]；Fig. 12 逆变器标 Eq.(4) [pdf:p6 Fig. 12]；Fig. 18 输出滤波标 Eq.(20) 而全文止于 Eq. (19) [pdf:p7 Fig. 18]。
- Sec. IV-A 混用 dS2403/dS2103（Fig. 7 为 DS2103），Fig. 7–8 图注同文 [pdf:p5 Figs. 7–8]；Sec. V-A 称 slave_E 仿 traction breaker 而 Fig. 10 属辅助逻辑 [pdf:p6 Fig. 10]；Sec. V-C 称谐振 4 状态而 Sec. III-B 分 5 阶段 [pdf:p4–p5 Sec. III-B]、[pdf:p7 Sec. V-C]；Fig. 19 图注 original side 实示副边 |ur1|/Lsk1，Fig. 20 图注 secondary side 实示原边 up1/m·isk1 [pdf:p8 Figs. 19–20]；Fig. 14–17 符号/频率微差（ucd/udc、is1/ia1、uan1/Van1、15.7 vs 约 15 Hz）[pdf:p7 Figs. 14–17]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | 元数据、Sec. I、Fig. 1 | 题名、作者、DOI、整车架构图 | 核对元数据与整车框图 |
| [pdf:p2] | Sec. I–II-A、Fig. 2 | 综述、双 4QC+双逆变器+双电机图 | 核对牵引器件与 Cd 解耦 |
| [pdf:p3] | Sec. II–III、Fig. 3–4、Eq. (1)–(5) | 4QC/逆变器/电机方程、辅助电路 | 核对 Eq. (1)–(5) 与 Fig. 4 |
| [pdf:p4] | Sec. III、Fig. 5、Eq. (6)–(16) | 降压方程、谐振波形与 5 阶段电路 | 核对 Fig. 5 与 Eq. (6)–(16) |
| [pdf:p5] | Sec. III–IV、Fig. 6–8、Eq. (17)–(19) | Stage 5、双 dSPACE 与板卡框图 | 核对板卡通道与总线 |
| [pdf:p6] | Sec. IV–V、Fig. 9–12 | 实验台、dS1006 核拓扑、牵引 FPGA | 查机柜、核分区与信号流 |
| [pdf:p7] | Sec. V-B–C、Fig. 13–18 | 牵引波形、15.7 Hz 对比、辅助 FPGA | 比对 Fig. 17 与 Fig. 18 |
| [pdf:p8] | Sec. V-C、VI、Fig. 19–21、Ref. [1]–[5] | 变压器/谐振电容示波器图、结论 | 核对 Fig. 19–21 与 ZCS |
| [pdf:p9] | Ref. [6]–[26]、前 4 作者简介 | 参考文献与前 4 作者简介 | 追溯引文 [5]、[16]–[21] |
| [pdf:p10] | 后 2 作者简介 | Franck Gechter 与 Fei Gao | 确认团队所属实验室 |
