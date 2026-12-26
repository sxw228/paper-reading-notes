# Efficient Modeling of Modular Multilevel HVDC Converters (MMC) on Electromagnetic Transient Simulation Programs

**作者**：Udana N. Gnanarathna, Aniruddha M. Gole, and Rohitha P. Jayasinghe
**出处**：IEEE Transactions on Power Delivery, Vol. 26, No. 1, pp. 316–324（2010-10-21 线上，2011-01 刊出）
**年份**：2011
**DOI**：10.1109/tpwrd.2010.2060737
**Zotero key**：NK7GZT2W
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
HVDC 用 MMC 开关数较两/三电平 VSC 高两数量级（每桥臂 100 子模块的单台 MMC 含 1200 IGBT 与 1200 二极管），传统 EMT 每次开关均须重三角化全网导纳矩阵，计算耗时极高 [pdf:p1 Sec. I]、[pdf:p3 Sec. III]；简化平均值模型不保留子模块独立状态，无法仿真单模块控制或开关故障 [pdf:p1 Sec. I]、[pdf:p5 Sec. IV-A]。

### 方法机制
1. **分块与解析等效**：借嵌套快速同步求解拆出外部电网与独立桥臂，利用子模块串联直接解析推导戴维南等效，省去对 $Y_{22}$ 的矩阵求逆 [pdf:p2 Sec. I]、[pdf:p3–p4 Sec. III-A]。
2. **精确伴随化简**：每对 IGBT/二极管按双态电阻（$R_{ON}/R_{OFF}$）建模，电容经梯形积分（亦对比 2S-DIRK）离散后求得单子模块戴维南支路，串联累加 NP 个子模块并转为二节点诺顿支路接入主网，数学上与全网 EMT 严格等价 [pdf:p1 Abstract]、[pdf:p4–p5 Sec. III-B–C]。
3. **状态保留与内环**：模块内部维护电容电压 $[V_C]_{NP\times 1}$ 并接收脉冲 $[FP]_{NP\times 2}$ [pdf:p5 Fig. 8]。内环等距量化 $V_{\text{ref}}$ 得关断数 $n(t)$ 与投入数 $n'=NP-n$，于 $n(t)$ 跳变时刻 $t_k$ 排序电容电压，按电流 $I_{MV}$ 方向优先投入最低（充电）或最高（放电）子模块均压，且开放覆写接口 [pdf:p2–p3 Sec. II-B]、[pdf:p5 Sec. III-C]。

### 精确边界条件
- **已验证范围**：离线 PSCAD/EMTDC 单相 MMC（NP=2–120，正常、均压启停、下管常通故障）与点对点三相 MMC–HVDC（NP=100 功率阶跃，NP=24 逆变侧 A 相 150 ms 接地故障，NP=12,24,96 计时），步长 20 μs [pdf:p5–p9 Sec. IV–V]。
- **显式前置条件**：半桥子模块（正常 T1/T2 互补导通）；IGBT/二极管对作双态电阻；同桥臂串联共流 $I_{MV}$；Dommel 伴随电路（梯形/2S-DIRK）[pdf:p2 Sec. II-A]、[pdf:p3–p5 Sec. III]。
- **未涵盖或未报告**：未报子模块电容 $C$、桥臂电感、$R_{ON}/R_{OFF}$、PI 参数及显式频率（9 周期=150 ms 隐含 60 Hz）；精度仅波形对比，未报 RMSE/最大误差；未涉闭锁态二极管整流与预充电、非半桥拓扑、开关插值及多端直流网 [pdf:p2–p8 Sec. II–V]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **分块消元** [pdf:p3 Eq. (1)–(4)]：$[Y_{11}\ Y_{12};Y_{21}\ Y_{22}][V_1;V_2]=[J_1;J_2]$，$V_2=-Y_{22}^{-1}Y_{21}V_1+Y_{22}^{-1}J_2$，$V_1=(Y_{11}-Y_{12}Y_{22}^{-1}Y_{21})^{-1}(J_1-Y_{12}Y_{22}^{-1}J_2)$（维数 $N_1,N_2$）。
- **单子模块等效** [pdf:p4 Eq. (5)–(6)]：$V_c(t)=R_C I_c(t)+V_{cEQ}(t-\Delta T)$，$R_C=\Delta T/(2C)$，$V_{cEQ}=R_C I_c(t-\Delta T)+V_c(t-\Delta T)$；$V_{SM}(t)=R_{SMEQ}I_{SM}(t)+V_{SMEQ}(t-\Delta T)$，$R_{SMEQ}=R_2[1-R_2/(R_1+R_2+R_C)]$，$V_{SMEQ}=[R_2/(R_1+R_2+R_C)]V_{cEQ}$，$R_1,R_2\in\{R_{ON},R_{OFF}\}$。
- **桥臂汇总与接口** [pdf:p4 Eq. (7)]、[pdf:p5 Fig. 9]：$V_{MV}(t)=\sum_{i=1}^{NP}V_{SM_i}(t)=R_{EQ}I_{MV}(t)+V_{EQ}$（$R_{EQ}=\sum R_{SMEQ_i}$，$V_{EQ}=\sum V_{SMEQ_i}$）；主网侧为二节点并联电导 $1/R_{EQ}$ 与电流源 $V_{EQ}/R_{EQ}$。

### 实验配置与系统参数
- **平台与单相算例**：PSCAD/EMTDC X4 (Beta)，Win XP Pro，Core 2 Duo E8400 (3.00 GHz)，3.37 GB RAM；全算例步长 20 μs、计时 5 s，基线为传统全元件模型 [pdf:p5–p6 Sec. IV]。单相含上下两桥臂（NP=2–120），正常、下管常通故障及均压启停（1.0 s 关、2.0 s 开）取 NP=12（Vc≈20 kV，输出 ±120 kV）；2S-DIRK 与梯形积分精度和速度无显著差异 [pdf:p5–p6 Sec. III-D, IV]。
- **MMC–HVDC（Table II）**：400 MW、±200 kV、无交流滤波器、CIGRÉ 直接控制（MMC1 控 Vdc 与 Bus 1，MMC2 控 P 与 Bus 2）[pdf:p7 Fig. 14–16]、[pdf:p8 Sec. V-B]。参数：AC1 230 kV、R1=6.903 Ω、L1=0.138 H、R1'=1190.95 Ω；AC2 115 kV、R2=1.726 Ω、L2=0.035 H、R2'=714.567 Ω；两端 SCR=2.5；TF1/TF2 各 600 MVA、XTF=15%、230/245 kV(Y-Δ) 与 230/115 kV(Δ-Y)；直流滤波 C=2.5 μF；电缆 Ldc=0.175 H、Rdc=1.5 Ω、Cdc=24.6 μF [pdf:p7 Table II]。功率阶跃（1→0.5 p.u.）取 NP=100（4.0 kV/模块）；Bus 2 A 相 150 ms 接地故障取 NP=24 [pdf:p7–p8 Sec. V]。

### 核心量化表

**表 1：单相 MMC 5 s 耗时（20 μs，Table I）** [pdf:p6 Table I]

| NP | 传统(s) | 梯形(s) | 2S-DIRK(s) | 加速比(%) |
|---:|---:|---:|---:|---:|
| 2 | 5 | 2 | 2 | 250 |
| 6 | 11 | 3 | 2 | 550 |
| 12 | 22 | 3 | 3 | 733 |
| 24 | 72 | 4 | 4 | 1800 |
| 48 | 335 | 7 | 7 | 4786 |
| 72 | 1337 | 12 | 11 | 12155 |
| 96 | 3447 | 20 | 19 | 18142 |
| 120 | 9021 | 30 | 29 | 31107 |

**表 2：MMC–HVDC 5 s 耗时与动态指标（20 μs，Table III 与 Sec. V-B）** [pdf:p8 Sec. V-B, V-D]、[pdf:p9 Table III]

| NP | 传统(s) | 本文(s) | 加速比(%) | 说明与动态指标 |
|---:|---:|---:|---:|---|
| 12 | 682 | 28 | 2436 | 5 s 实测 |
| 24 | 5892 | 37 | 15924 | 5 s 实测（L-G 故障对比） |
| 96 | 52668(估) | 110 | 47880 | 0.1 s×50 外推（>14 h） |
| 100 | 未报告 | 117 | 未报告 | 阶跃达 90% 用 47 ms，电压波动 <8% |

**原稿口径微差**：(1) Table I 中 NP=6,72,96,120 加速比按“传统/2S-DIRK”算（9021/29≈31107%），正文 NP=120 并列梯形 30 s（30070%）与 31107% [pdf:p6 Table I]；(2) Fig. 14 将 MMC2 亦印 `(Rectifier)`（正文为逆变器），Fig. 17 图注 (b)/(d) 对调 busbar1/2（图例实为 Eac2 115 kV 与 Eac1 230 kV）[pdf:p7 Fig. 14]、[pdf:p8 Fig. 17]；(3) NP=100 器件数 Sec. III 写单台 1200 IGBT+1200 二极管，Sec. V 写每台 2400 开关 [pdf:p3 Sec. III]、[pdf:p7 Sec. V]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 节次与资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 题录、DOI、2010-10/2011-01 刊期、动机 | 核对题录与边界 |
| [pdf:p2] | Sec. II, Fig. 1–4 | 三相 MMC、半桥、$n(t)$、量化均压框图 | 核对方向与 $n(t)/n'$ |
| [pdf:p3] | Sec. III-A, Fig. 5, Eq. (1)–(4) | 排序均压、两区网络分块、消元公式 | 核对缺漏公式 (1)–(4) |
| [pdf:p4] | Sec. III-B–C, Fig. 6–7, Eq. (5)–(7) | 子模块与桥臂等效电路、戴维南公式 | 复现解析式与公式 |
| [pdf:p5] | Sec. III-C–D, IV, Fig. 8–9 | 戴维南接口、诺顿等效、2S-DIRK 与平台 | 核对 $[FP]/[V_C]$ |
| [pdf:p6] | Sec. IV-B–C, Fig. 10–13, Table I | 正常/故障波形、Table I、均压响应 | 直读图像表 Table I |
| [pdf:p7] | Sec. V-A, Fig. 14–16, Table II | HVDC 接线、Table II 参数、PI 控制框图 | 直读 Table II/Fig. 14 |
| [pdf:p8] | Sec. V-B–D, VI, Fig. 17–19 | 功率阶跃、整流波形、故障对比、结论 | 核对 Fig. 17 与故障 |
| [pdf:p9] | Sec. VI, Table III, Refs [1]–[22] | HVDC 耗时表 Table III、参考文献与简介 | 直读 Table III/引文 |
