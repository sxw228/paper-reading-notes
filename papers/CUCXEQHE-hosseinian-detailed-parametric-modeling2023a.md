# Detailed Parametric Modeling of AC–DC Converters for EMT Simulators

**作者**：Parastoo Sadat Hosseinian, Seyyedmilad Ebrahimi, Juri Jatskevich
**出处**：IEEE Open Journal of Power Electronics, Vol. 4, pp. 965–977
**年份**：2023
**DOI**：10.1109/ojpel.2023.3328112
**Zotero key**：CUCXEQHE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
EMT 仿真中的传统详细开关模型（DSM）逐器件处理离散开关事件；离线虽可用插值与过零检测放宽步长，但实时仿真难以承受插值开销，使 DSM 受限于极小步长（典型约 10 μs，高频 VSC 无插值时 < 0.01 μs），易致离线耗时冗长或实时步长溢出 [pdf:p1–p2] [pdf:p10]。既有 AVM/PAVM/GPAVM/HPAVM 均基于直流平均值与 qd 基波关系，且非迭代 EMTP 中受控源间接接口存在一步时延 [pdf:p2]。本文针对六脉波二极管/晶闸管 LCR 与两电平 VSC，提出基于**瞬时**参数函数的详细非开关模型（DNSM），在电路无拓扑切换、无需插值下以大步长重构含交流谐波与直流纹波的完整瞬时波形 [pdf:p1–p3]。

### 方法机制
1. **瞬时参数函数与查表（Algorithm 1）**：在交流戴维南源相角 θs 同步 qd 坐标系中，用直流与 qd 变量的**瞬时值**定义电流比 wi(.)、电压比 wv(.)、相角差 ϕ(.) 与动态阻抗 zd [pdf:p3–p4]。利用纹波周期 β（六脉波 LCR 为 2π/p = π/3；VSC 用奇数且为 3 的倍数的同步载波比 SPWM，交流谐波 6m±1、直流/qd 谐波 6m，周期亦为 π/3）定义重构角 θrec = mod(θs/β) [pdf:p4]。离线调用 DSM 遍历控制量（α 或 M、δ）与纯阻负载 Rl，在单周期 β 内采样 N 点存入 3-D 查找表 (zd, α, θrec)（LCR）或 4-D 表 (M, δ, zd, θrec)（VSC），在线查表线性插值；纯阻负载标定亦适用于含电感直流负载 [pdf:p4–p5]。
2. **间接接口（IDI-DNSM）**：用三相受控电压源与受控直流电流源 i'_dc 替代开关；直流侧含串联电感等不能直连电流源的支路时，并联缓冲电阻 Rx 并加一步滞后补偿电流源 icomp(t) = vdc(t−Δt)/Rx 消去稳态分流误差 [pdf:p5–p6]。非迭代求解中查表输入取上一拍值 vdc(t−Δt)、iabc(t−Δt)，一步时延仍限制最大步长 [pdf:p6]。
3. **直接接口（DI-DNSM）**：将非线性 qd-dc 电压方程表为电流函数并在 t−Δt 处线性化，经反 Park 变换构筑 abc-dc 下 4×4 电阻矩阵 R_CON 与历史电压 e_hCON，求逆转为诺顿电导矩阵 G_CON 与历史电流 I_hCON，并入全网节点方程 G V = I 同步求解，消除外部缓冲/补偿支路与一步时延 [pdf:p6–p8]。

### 精确边界条件
- **已验证范围**：单台三相两电平系统——六脉波二极管 LCR（CCM-1→CCM-2 负载阶跃）、六脉波晶闸管 LCR（负载与 α 阶跃）及 900 Hz 同步 SPWM VSC（HVDC 逆变侧等值源，M/δ 阶跃与 Edc 波动）[pdf:p8–p10]；离线 PSCAD（三模型波形与 30 s 计时）与实时 RTDS NovaCor/RSCAD（DSM 基准及二极管 LCR 的 IDI-DNSM 70 μs 实时稳态对比）[pdf:p8–p11]。
- **显式前置条件**：交流戴维南电源对称正弦 [pdf:p2]；VSC 周期 β = π/3 依赖同步调制且载波比为奇数且 3 的倍数 [pdf:p4]；须依托参考 DSM 离线建表，且仅复现参考 DSM 包含的细节 [pdf:p4–p5] [pdf:p11]；固定步长下无法确定步长内部确切开关瞬间 [pdf:p11]。
- **本文未涵盖或未报告**：未报告查找表离散点数（N、αstep、Rl,step、M/δ 网格）、建表耗时与内存占用 [pdf:p4–p5] [pdf:p11]；未报告 RMSE/THD 等量化误差（仅波形叠加对比）[pdf:p8–p10]；未报告 PSCAD 宿主硬件与软件版本 [pdf:p10–p11]；未报告 DI-DNSM 及晶闸管 LCR/VSC 的 DNSM 在 RSCAD 上的实时实现与单步耗时 [pdf:p8–p11]；未涉及三相不平衡、异步/SVPWM、多电平/MMC、DCM、故障与多变换器复杂电网 [pdf:p2] [pdf:p4] [pdf:p8–p11]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **源电压与相角**（式 (1)–(3) [pdf:p2–p3]）：`e_abc = √2 E_rms [cos(θs), cos(θs−2π/3), cos(θs+2π/3)]^T`，`θe = ∫(2π fe)dt`，`δ = θs−θe`。
- **瞬时参数函数与重构角**（式 (4)–(11) [pdf:p3–p4]）：`v_qd^s = K(θs)v_abc`，`i_qd^s = K(θs)i_abc`；`wi = idc/||i_qd^s||`，`wv = ||v_qd^s||/vdc`，`ϕ = tan^(-1)(i_d^s/i_q^s)−tan^(-1)(v_d^s/v_q^s)`；`zd = vdc/||i_qd^s||`，`β = 2π/p`（LCR）或 `π/3`（VSC `n = 6m±1`），`θrec = mod(θs/β)`。
- **输出重构与间接补偿**（式 (12)–(16) [pdf:p5–p6]）：`idc = wi ||i_qd^s||`，`v_q^s = wv vdc cos(tan^(-1)(i_d^s/i_q^s)−ϕ)`，`v_d^s = wv vdc sin(tan^(-1)(i_d^s/i_q^s)−ϕ)`，`v_abc = [K(θs)]^(-1)v_qd^s`，`icomp(t) = vdc(t−Δt)/Rx`。
- **DI-DNSM 节点方程与诺顿等值**（式 (17)–(29) [pdf:p6–p7]）：全网 `G V = I` 嵌入 `G_CON`、`V_CON = [va, vb, vc, vdc]^T`、`I_hCON = [iha, ihb, ihc, ihdc]^T`；在 `t−Δt` 处线性化 `[v_q^s, v_d^s, vdc]^T = R_qd-dc [i_q^s, i_d^s, idc]^T + [ehq, ehd, ehdc]^T`（偏导见式 (22)–(25) [pdf:p7]）；反 Park 变换得 4×4 `R_CON`（直流电流朝外，左下直流-交流块冠负号）与 `e_hCON`，进而 `G_CON = [R_CON]^(-1)`，`I_hCON = −[R_CON]^(-1)e_hCON`。

### 实验配置
- **平台**：PSCAD（DSM、基础库 IDI-DNSM、自定义矩阵 DI-DNSM）与 RTDS NovaCor/RSCAD（DSM 及二极管 LCR 的 IDI-DNSM）。LCR 在 PSCAD 关闭插值、DSM 加人工缓冲电路；VSC 无插值时即便 Δt < 0.01 μs 仍失效，故 PSCAD VSC DSM 开插值、RSCAD 用 substep 两电平 VSC [pdf:p8] [pdf:p10]。
- **二极管 LCR** [pdf:p8] [pdf:p11]：E_rms=90 V, fe=50 Hz, rs=1 Ω, Ls=1 mH, Cf=500 μF, Rx=100 Ω, R_on_switch=0.091 Ω, V_on_switch=0.637 V（Appendix 未单列 rf, Lf）。初态 CCM-1（Rl=5 Ω, Ll=2 mH），t=2 s 阶跃至 Rl=0.5 Ω（CCM-2）。
- **晶闸管 LCR** [pdf:p9] [pdf:p11]：主参数同上；初态 CCM-1（α=35°, Rl=3.5 Ω, Ll=10 mH），t=2 s 阶跃至 Rl=1 Ω, α=15°。
- **两电平 VSC** [pdf:p9–p11]：E_rms=70.7 kV, fe=60 Hz, fc=900 Hz, rs=1.5 Ω, Ls=37.14 mH, Cf=3000 μF, Rx=150 Ω（Appendix 未单列开关导通参数）；直流侧 Rl=5.99 Ω, Ll=84 mH, Edc=150 kV。零初值 M=0.6, δ=−15°（80 MW），t=1 s 阶跃至 M=0.8, δ=−10°（70 MW），t=2 s 起 Edc 按 Fig. 13(a) 波动。计时均为 30 s。

### 核心量化表
**表 1：各模型最大有效时间步长（据 Table 1 [pdf:p10]）**

| 模型 | 二极管 LCR (μs) | 晶闸管 LCR (μs) | VSC (μs) |
|---|---:|---:|---|
| Conventional DSM* | 10 | 10 | < 0.01（单开关无插值）；10（RSCAD substep / PSCAD 开插值） |
| Proposed IDI-DNSM | 70 | 50 | 25 |
| Proposed DI-DNSM | 200 | 150 | 50 |

> 注：`*` 表示 DSM 启用人工缓冲电路提供数值阻尼 [pdf:p10]。

**表 2：PSCAD 30 s 暂态离线 CPU 耗时（据 Table 2 [pdf:p10]）**

| 系统 | Δt (μs) | DSM (s) | IDI-DNSM (s) | DI-DNSM (s) |
|---|---:|---:|---:|---:|
| Diode LCR | 10 / 70 / 200 | 16.4 / NA / NA | 20.7 / 3.02 / NA | 28.6 / 4.2 / 1.9 |
| Thyristor LCR | 10 / 50 / 150 | 19.6 / NA / NA | 20.7 / 4.2 / NA | 28.6 / 5.8 / 2.1 |
| VSC | 10 / 25 / 50 | 43.1（开插值）/ NA / NA | 37.2 / 15.9 / NA | 42.3 / 18.6 / 10.1 |

- **原稿口径与排版微差**：Table 1 [pdf:p10] 示 IDI-DNSM 上限为 70 / 50 / 25 μs、DI-DNSM 为 200 / 150 / 50 μs；结论 [pdf:p11] 合并概括为 IDI-DNSM ~70 μs（LCRs）与 ~30 μs（VSC）、DI-DNSM ~200 μs（LCRs）与 ~50 μs（VSC）。第 7 页式 (23) R_dd 下标存在字符重叠，式 (24) R_dcq/R_dcd 系数印作 wv(.) [pdf:p7]；第 8 页一处将 DI-DNSM 误印为 DI-DSM [pdf:p8]；第 3 页矩阵 K 引文印为 [4]（教材条目为 [43]）[pdf:p3] [pdf:p12]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头/摘要/Sec. I | IEEE OJPEL 抬头、题名、作者、DOI、摘要与引言前半 | 核验题录、摘要声明与背景 |
| [pdf:p2] | Sec. I–II, Eq. (1)–(2) | PAVM/HPAVM 与直接接口综述、三点贡献、交流源公式 | 核对路线差异与源假设 |
| [pdf:p3] | Fig. 1–3, Eq. (3)–(4) | 通用 LCR/VSC 电路、双 qd 矢量图、LCR 端变量波形 | 核对一次接线与相角定义 |
| [pdf:p4] | Fig. 4, Eq. (5)–(11) | 瞬时 wi/wv/ϕ/zd/θrec 曲线、周期 β 采样点与 VSC 谐波 | 复核瞬时参数函数与周期条件 |
| [pdf:p5] | Alg. 1, Fig. 5–6, Eq. (12)–(13) | 建表伪代码、二极管 3-D 查找表曲面、IDI-DNSM 框图 | 查验查找表维度与因果流 |
| [pdf:p6] | Fig. 7, Eq. (14)–(21) | IDI-DNSM 受控源与 Rx/icomp 电路、节点方程与线性化 | 核对缓冲补偿与节点方程 |
| [pdf:p7] | Eq. (22)–(29) | DI-DNSM 全部雅可比偏导、eh、R_CON 与诺顿等值式 | 核对偏导式及式 (23)/(24) 排版 |
| [pdf:p8] | Fig. 8–9, Sec. IV-A | DI-DNSM 诺顿接口电路、EMTP 流程图、二极管 LCR 设置 | 查验步进流程与实验配置 |
| [pdf:p9] | Fig. 10–12, Sec. IV-B/C | 二极管/晶闸管暂态波形、RSCAD 70 μs 实时稳态对比 | 目视核验大步长波形保真度 |
| [pdf:p10] | Fig. 13, Table 1–2 | VSC 10 s 暂态波形、最大步长表、PSCAD 30 s 耗时表 | 核实量化数据（文本层缺两表） |
| [pdf:p11] | Sec. IV-D, V–VI, App. | VSC 耗时、固定步长开关时刻讨论、结论与电路参数附录 | 复核电路参数与方法边界 |
| [pdf:p12] | Ref. [9]–[49], Bio 1 | 参考文献（PAVM/DI 前作、RTDS 文档）与一作简介 | 追踪课题组前作与仿真器文献 |
| [pdf:p13] | Bio 2–3 | 第二作者 Ebrahimi 与通信作者 Jatskevich 履历 | 核实作者谱系与 IEEE 工作组背景 |
