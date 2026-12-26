# Real-Time Device-Level Simulation of MMC-Based MVDC Traction Power System on MPSoC

**作者**：Tian Liang, Venkata Dinavahi
**出处**：IEEE Transactions on Transportation Electrification, Vol. 4, No. 2, pp. 626–641
**年份**：2018
**DOI**：10.1109/tte.2018.2823059
**Zotero key**：KNJRSBSA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
牵引供电 HIL 仿真常将变流器简化为系统级模型，难测器件应力；解析/数值模型又因非线性迭代难以实时化 [pdf:p1 Sec. I]。本文针对三相-单相 MMC 型 MVDC 牵引系统，提出 Wiener–Hammerstein 配置的器件级电热行为模型，并在单颗 Xilinx Zynq UltraScale+ MPSoC（XCZU9EG）上实现 25 μs 系统级与 100 ns 器件级实时仿真 [pdf:p1 Abstract] [pdf:p9–p10 Sec. IV–V]。

### 方法机制
1. **拓扑与层级诺顿等效**：220 kV 电网经 Y-Δ 饱和变压器接三相半桥（HB）MMC（降本），经 45 kV 直流母线接单相全桥（FB）MMC（具直流故障阻断能力，供 25 kV 牵引 R–L 负载），每桥臂 16 SM（17 电平）[pdf:p2 Fig. 1] [pdf:p10 Sec. V-B]。器件化为电导并联压控电流源（VCCS），逐层归并为单口诺顿支路 [pdf:p3 Fig. 2]。
2. **饱和变压器与 TLM 拆阵**：变压器用互感导纳矩阵梯形法离散与牛顿迭代计及饱和 [pdf:p4 Sec. II-B]；全网 12×12 矩阵经传输线建模（TLM）拆为双 6×6 子阵加速求解 [pdf:p10 Sec. V-B] [pdf:p12 Sec. V-B]。
3. **Wiener–Hammerstein 电热模型**（基于 ABB 5SNA 1500E330305 手册，Table I）[pdf:p4 Table I]：前置 LTV 块将开通（$t_0$–$t_5$）/关断（$t_6$–$t_{10}$）栅极充放电等效为一阶 RC 延迟（关断含恒定段 $t_{stage2}$），由 $t_d$–$R_G$ 线性拟合验证 [pdf:p4–p6 Sec. III-B]；中间准线性静态块以 60% 额定电流分界，在 25/125 °C 间线性温补 [pdf:p6–p7 Sec. III-C]；后置 LTV 块忽略二极管正向恢复，拟合反向恢复（至 $0.25I_{rr}$ 为 $1.386\tau$）与 IGBT 拖尾（90%→10% 为 $2.197\tau$）[pdf:p7 Fig. 8]；分段积分重构功耗并送入 6 阶热网络（4 级结-壳 + 1 级硅脂 + 共享 1 级 10 K/kW 水冷散热器）按梯形法更新结温 [pdf:p8–p9 Sec. III-E–F]。
4. **MPSoC 软硬协同**：PL（Vivado HLS，100 MHz）算 25 μs 系统矩阵与慢速热网络；PS 中 1 核 Cortex-R5（0.6 GHz）做 PD-PWM 与 45 kV 闭环控制（单相开环），4 核 Cortex-A53（1.2 GHz，NEON O3）各仿真三相每相及单相选定 1 个 SM（共 4 个）100 ns 瞬态，每系统步长与 PL 交换历史项 [pdf:p2 Fig. 1] [pdf:p9–p10 Sec. IV-B]。

### 精确边界条件
- **已验证范围**：XCZU9EG 经 FMC-DAC 接示波器，对标 PSCAD/EMTDC（稳态/FFT/桥臂电流/电容电压/启停与故障）及 SaberRD（S2 开关、D1 反向恢复、0–10 s 结温与损耗）[pdf:p9–p15 Sec. IV–V]。
- **显式前置条件**：器件曲线源自 ABB 5SNA 1500E330305 手册 [pdf:p4 Sec. III]；仅 4 个选定 SM 运行 100 ns 模型 [pdf:p9–p10 Sec. IV-B]；资源约束下用 PD-PWM 替代 PSC-PWM [pdf:p10 Sec. V-A]；配 10 K/kW 水冷散热器与 TLM 拆阵 [pdf:p9 Sec. III-F] [pdf:p12 Sec. V-B]。
- **本文未涵盖或未报告**：未给完整电路/控制/热参数表（变压器容量/变比/漏感/磁化曲线、$L_m$、$C_1/C_2/C_{DC}$、R–L 负载、PI 参数、$L_{stray}$、$\Delta t_{thm}$ 与 6 级热阻热容值）；未实现 128 SM 全器件级 100 ns 仿真；未报告对比 SaberRD 的量化误差；无外接物理控制器 CHIL 或实物变流器实测 [pdf:p1–p16 全文核查]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **子模块诺顿等效** [pdf:p3 Eq. (1)–(11)]：$g_{HBSM}=\frac{g_1 g_{c1}}{g_1+g_{c1}}+g_2$，$i_{HBSM}=\frac{i_1 g_{c1}-i_3 g_1}{g_1+g_{c1}}+i_2$（原稿 Fig. 2(a) 标 $i_{c1}$，式 (2) 印作 $i_3$）；全桥式 (5)–(9) 含 $M_1..M_3$（Fig. 2(b) 标 $g_{C2},i_{C2}$，式 (7)–(8) 印作 $i_7/g_7$）。
- **变压器与饱和迭代**（按页图补 $\Delta t$）[pdf:p4 Eq. (12)–(18)]：$i_T(t)=Gv_T(t)+hist_T(t-\Delta t)$，$G_T=[I_T+\frac{\Delta t}{2}L_T^{-1}R_T]^{-1}\frac{\Delta t}{2}L_T^{-1}$；$J_T(i_{j+1}-i_j)=-F_T(i_j)$。
- **器件静/动态与热方程**（按页图还原 $\int,\sum,\Delta$）[pdf:p5–p9 Eq. (19)–(36)]：
  - $t_{d(ON)}=K_{ON}C_{GE}(R_{G(int)}+R_G)$（式 (22)）；式 (23) 关断原稿印作 $t_{d(on)}=K_{OFF}C_{GE}(R_{G(int)}+R_G)+t_{stage2}$（左端下标与说明 $K_{ON}$ 为原稿笔误）。
  - 静态温补（式 (24)–(29)）：$g_{low}(T_{vj})=\frac{T_{vj}-T_{25}}{T_{25}-T_{125}}(g_{low}^{T25}-g_{low}^{T125})+g_{low}^{T25}$，$i_{low}=v_{low}g_{low}$（高电流同型）。
  - $t_{rr}=2Q_{rr}/I_{rr}$（式 (30)）；式 (31) 原稿印作 $dI_c/dt=L_{stray}/V_L$；式 (32)–(34) 分段积分求损耗（未印 $dx$，式 (34) 积分限 $t_{IGBT4..6}$ 与正文 $t_{IGBT5..7}$ 微差）。
  - 6 阶结温（式 (36)）：$T_{vj}(t)=\sum_{i=1}^6\Delta T_{th}^i(t)+T_{amb}$，前 5 级代入 $P_{loss}$，第 6 级代入 $P_{total}$（原稿第 6 项分母末尾多印下标 `6`）。

### 实验配置
XCZU9EG（PL：274k LUT、548k FF、912 BRAM、2520 DSP，HLS 100 MHz；PS：4×A53 @ 1.2 GHz、2×R5 @ 0.6 GHz），经 FMC-DAC/TI DAC 接示波器 [pdf:p9–p10 Sec. IV–V]。系统 220 kV/60 Hz、45 kV MVDC、25 kV 馈线、每臂 16 SM、3000 Hz 载波谐波，步长 25 μs / 100 ns（定时分辨率 10 ns），对标 PSCAD/EMTDC 与 SaberRD [pdf:p1–p2 Sec. I–II] [pdf:p10–p14 Sec. V]。

### 核心量化表

| 类别 | 指标 | 量化结果 | 口径与原稿注记 |
|---|---|---|---|
| PL 资源 [pdf:p10 Table II] | XCZU9EG | BRAM 56 (3%)、DSP 908 (36%)、FF 180,895 (33%)、LUT 200,167 (73%) | p9 述总 BRAM 912，表 II 实录 56 (3%) |
| PS 时延 [pdf:p10 Table III] | A53×4 / R5 (O3) | A53 均 90 ns（< 100 ns）；R5 为 7290 ns（7.290 μs） | 定时分辨率 10 ns |
| PL/通信 [pdf:p10 Table IV] | PL / R5-A53 / R5-PL / 最大 / 平均 | 22.24 μs / 120 ns / 1840 ns / 24.6 μs / 24.2 μs | 均 < 25 μs；原表拼写 `Maximun` |
| TLM 误差 [pdf:p12 Sec. V-B] | 双 6×6 拆阵 | 平均误差 `< 2%` | 未单列分项误差 |
| FFT 对标 [pdf:p11 Fig. 13] | 60 Hz 幅值 / THD（实时 vs PSCAD） | $V_{ta}$: 20.1155 vs 19.9884 kV（7.0924% vs 7.1129%）；$V_{sa}$: 20.1022 vs 19.9739 kV（6.1398% vs 6.1753%）；$V_{td}$: 22.3743 vs 22.3895 kV（7.4121% vs 7.3125%） | 页图标注真值，高次谐波峰 3000 Hz |
| 电容波动 [pdf:p12 Fig. 14] | 三相 / 单相 $V_{cap,a}$ | 三相 2780–2849 V（2.4%）；单相 2758–2860 V（3.5%） | 3.0–3.05 s 各 4 SM |
| 峰值损耗 [pdf:p13–p14 Fig. 15] | S1 / S2 / D1 / D2 | S1 ~32、S2 ~90、D1 ~2.45、D2 ~3.4 kW（IGBT ≥ 8× 二极管） | 下管导通 > 50% 温升最高；S6 0–400 W |
| 暂态故障 [pdf:p14–p15 Fig. 16] | 启动 / DC / 负载故障 | 0–2 s 稳压 45 kV；11 s DC 故障 12.5 s 恢复；13 s 负载故障，正文称 13.5 s 恢复 | 16(d) 轴印 `[kw]`（0–8）；16(e) 仅至 13.3 s 已标恢复 |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 资产与内容摘要 | 建议直看场景 |
|---|---|---|
| [pdf:p1 首页] | 题名、Abstract、Sec. I：书目、HIL 建模背景与 W–H 动机 | 核对题录与定位 |
| [pdf:p2 拓扑] | Fig. 1、Sec. II：三相 HB/单相 FB MMC（SM1–SM16）与控制框图 | 核查主电路与控制 |
| [pdf:p3 诺顿] | Fig. 2、Eq. (1)–(11)：半桥/全桥层级诺顿等效推导 | 复核公式与符号微差 |
| [pdf:p4 表I] | Table I、Fig. 3、Eq. (12)–(18)：饱和变压器、W–H 框图、手册表（文本缺表） | 必看 Table I 与 $\Delta t$ |
| [pdf:p5 电容] | Fig. 4、Eq. (19)–(22)：寄生电容、$V_{GE}$–$Q_g$、$C$–$V_{CE}$、$t_d$–$R_G$ | 核查延迟线性拟合 |
| [pdf:p6 静态] | Fig. 5–6、Eq. (23)：载流子时序与等效电路；25/125 °C 静态分段 | 核对电路与式 (23) 笔误 |
| [pdf:p7 动态] | Fig. 7–8、Eq. (24)–(31)：动态曲线；反向恢复（$1.386\tau$）与拖尾（$2.197\tau$） | 核验近似与式 (31) |
| [pdf:p8 热网] | Fig. 9–10、Eq. (32)–(35)：归一化功耗分段图；6 阶（4+1+1）热网 | 直看热网与积分号 |
| [pdf:p9 平台] | Fig. 11–12、Eq. (36)：结温梯形法式；XCZU9EG+DAC 台架与架构 | 核实台架与式 (36) |
| [pdf:p10 表II–IV] | Table II–IV、Sec. V-A：PL 资源、PS/PL/通信延迟（文本全缺表值） | 必看原图核对真值 |
| [pdf:p11 系统波] | Fig. 13(a)–(i)：实时 vs PSCAD 电压、FFT 标值与桥臂电流 | 核对波形与 THD 标值 |
| [pdf:p12 器件波] | Fig. 14(a)–(f)、Sec. V-B：电容电压；S2 开关与 D1 反向恢复（vs SaberRD） | 核查瞬态与 14(f) 横轴 |
| [pdf:p13 结温] | Fig. 15(a)–(i)：S1–S6/D1–D6 结温（0–10 s/放大）与平均损耗 | 核查上下管温差损耗 |
| [pdf:p14 故障] | Fig. 16(a)–(f)、Sec. V-B：启动、DC/负载故障与功率波形 | 核查故障与 16(d) 单位 |
| [pdf:p15 结论] | Sec. V-B、Sec. VI、Ref. [1]–[31]：恢复说明、结论与前半文献 | 复核结论与早期引文 |
| [pdf:p16 文献] | Ref. [32]–[53]、作者简介：ABB 手册 [52]、Zynq TRM [51]、前作 [50] | 追溯手册与前作 |
