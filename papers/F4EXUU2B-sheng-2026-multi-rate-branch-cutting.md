# A Novel Multi-Rate Simulation Method of Power System Based on State-Space Branch Cutting and Variable Slope Interpolation Interface Algorithm

**作者**：Haoyun Sheng, Guangsen Wang, Guoyong Chen*, Zhiwei Wang, Qing Liu
**出处**：Electronics, Vol. 15, Issue 3, Article 624（MDPI）
**年份**：2026
**DOI**：10.3390/electronics15030624
**Zotero key**：F4EXUU2B
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：19 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：电力电子化电力系统规模扩大后，固定数十微秒串行实时仿真易超时溢出；既有多速率仿真（MSM）存在精度与开销矛盾——LIM/EPS 引入分网延时、MATE 节点导纳矩阵维数高、外推与线性插值精度受限、松弛法迭代开销大 [pdf:p1–p3 Sec. 1]。论文扩展状态空间支路切割法（SBC），提出变斜率支路切割多速率法（SVSBCM）[pdf:p3 Sec. 1]。

**方法机制**：
1. **无延时支路切割（SBC）**：切割含 RLC 支路将全网分为状态空间子网与切割支路（支路作电流源 Ib 注入子网，子网作端电压注入支路，无人工延时），经梯形离散与消元化为上三角块方程，单步长并行每步仅需一次核间通信即可先求 Ib 再求各子网状态 [pdf:p3–p6 Eq. (1)–(15), Fig. 1–3]。
2. **多速率时序与差异化离散**：慢子网 1（Δts）与快子网 2（Δtf，整数比 k=Δts/Δtf>1）仅在慢步完成（快子网完成 k 步）后核间通信 [pdf:p6–p7 Eq. (16), Fig. 4–6]。慢子网求解模型将两子网与支路均按 Δts 离散 [pdf:p7–p8 Eq. (17)–(20), Fig. 7]；快子网模型将子网 1 按 Δts 离散、子网 2 与支路按 Δtf 离散，使微步求解仅依赖历史区间 [T-Δts, T] 的慢子网状态，用插值替代外推 [pdf:p8–p9 Eq. (21)–(24), Fig. 8]。
3. **变斜率插值与平均化接口**：利用电感电流、电容电压在微秒级步长内趋势连续的特性，由前三慢步求斜率变化量 Schange，将 [T-Δts, T] 分 k 段并线性调节斜率 S(i) 递推插值 [pdf:p9–p10 Eq. (25)–(27), Fig. 9–10]；快到慢方向对 k 个快步状态取算术平均以计及开关拓扑变化 [pdf:p11 Eq. (29)]。

**验证边界、未报告项与原稿内部微差**：
- **验证边界**：在 Opal-RT HIL 平台（外接物理控制器给开关状态）上验证两个“两子网单切割支路”算例——并联有源滤波器（PAPFS）与背靠背 HVDC-MMC（BHMS）[pdf:p12–p16 Sec. 4]。
- **原文未报告项**：Opal-RT 机型/核数与控制器型号、S1 步长、误差定义与单位、PAPFS 电源 Vs 与开关二值阻值、BHMS 电路与 MMC 参数及定量误差/耗时；未测三子网及以上拓扑，无稳定性证明 [pdf:p12–p16 Sec. 4]。
- **原稿微差**：① Fig. 1(b) 注入矩阵记 C1/C2 而 Eq. (1) 记 G，p4 正文称离散“电感与电阻”而 Eq. (3)/Fig. 2 含 RLC [pdf:p4]；② p8 末将子网 2 模型 Eq. (21) 误写为“subsystem 1” [pdf:p8]；③ p10 将 Fig. 10 误引为“Figure 8”，Fig. 9 横轴印为 T+Δtf、T+2Δtf 而非 T-Δts+iΔtf [pdf:p10]；④ Fig. 11 框内公式号偏移：慢框写 (27)/(15)（正文 Eq. (29)、(18)–(20)），快框写 (25)/(19)（正文 Eq. (25)–(27)、(22)–(24)）[pdf:p11]；⑤ Table 1 首行大电网步长字面印为 `Large step (picosecond level, millisecond level)` [pdf:p12]；⑥ Fig. 16(a) 标值 `1.22×10⁻²`、`1.73×10⁻⁵`、`1.49×10⁻⁵` 直算降幅为 99.88%/13.87%，正文报告为 99.82%/14.27% [pdf:p14]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **SBC 消元**：Ẋ=AX+BU+GIb ⇒ X+MIb=H，M=-(E-Δt/2·A)⁻¹Δt/2·G；切割支路 Vb1-Vb2=IbR+(Ib+IhL)/YL+(Ib+IhC)/YC 联立端口式得 ZbIb=hb（Zb=N1M1+N2M2-Z，hb=N1H1+N2H2-Hb）[pdf:p4–p5 Eq. (1)–(15)]。
- **双速率求解**：k=Δts/Δtf [pdf:p6 Eq. (16)]；慢子网 Zbs=N1M1s+N2M2s-Zs、hbs=N1H1s+N2H2s-Hbs [pdf:p8 Eq. (17)–(20)]；快子网 Zbf=N1M1s+N2M2f-Zf、hbf=N1H1s+N2H2f-Hbf [pdf:p8–p9 Eq. (21)–(24)]。
- **接口公式**：Schange=[X1(T-Δts)-2X1(T-2Δts)+X1(T-3Δts)]/Δts；S(i)=[X1(T)-X1(T-Δts)]/Δts-Schange/2+i·Schange/(k-1)（i=0…k-1）；X1(T-Δts+(i+1)Δtf)=X1(T-Δts+iΔtf)+Δtf·S(i)（y=220√2sin(100πt) 验证）[pdf:p10 Eq. (25)–(28), Fig. 10]；平均化 X2(T)=(1/k)Σ_{j=1..k}X2(T-Δts+jΔtf) [pdf:p11 Eq. (29)]。

**实验配置**：
- **Table 1 参考步长**：大电网（字面写 picosecond/millisecond level）、电网详仿 ≤50 μs、新能源 ≤10 μs、换流器/直流 ≤50 μs [pdf:p12 Table 1]。
- **PAPFS**：快子网 2 含 Vd=800 V、三相全桥（二值电阻，10 kHz）、L2=3 mH、C1=5 μF；切割支路为三相 L1=1 mH；慢子网 1 含 Vs、L3=1.5 mH、R=1 Ω、C2=1 μF；HIL 测 100 次耗时 [pdf:p12–p13 Fig. 12–13, Table 2]。
- **BHMS**：快子网 2（10 μs）含交流源、变压器、B1（0.1 s 合）、旁路 B2（0.4 s 合）、MMC1–MMC2 及变压器；切割支路为串联电感；慢子网 1（50 μs）为无源电容及 RL/R 负载，B3（0.7 s 合）突加负载 [pdf:p15–p16 Fig. 19–20, Table 5]。

**核心量化结果表**：

| 算例 | 方案 | Δtf / Δts | 相对 S1 精度结果 | 执行耗时（100 次） | 证据 |
|---|---|---|---|---|---|
| PAPFS | S1：Opal-RT 整网 | 不分区（未报步长） | 基准 | 基准（纵轴 0–5 μs） | [pdf:p13–p14 Table 3, Fig. 16] |
| PAPFS | S2：理想源等效 [22] | 5 / 20 μs | VC1 均值误差 `1.22×10⁻²` | 较 S1 降 `>26.43%` | [pdf:p13–p14 Table 3, Fig. 15–16] |
| PAPFS | S3：节点分裂 [26] | 5 / 20 μs | VC1 均值误差 `1.73×10⁻⁵` | 较 S1 降 `>26.43%` | [pdf:p13–p14 Table 3, Fig. 15–16] |
| PAPFS | S4：SVSBCM | 5 / 20 μs | VC1 均值误差 `1.49×10⁻⁵`（正文报较 S2 降 `99.82%`、较 S3 降 `14.27%`） | 较 S1 降 `>26.43%`，近 S2/S3 | [pdf:p13–p14 Table 3, Fig. 14–16] |
| PAPFS | S4–S6：SVSBCM | 5 / 20、50、100 μs | IL3 误差分别在 `0.2%`、`0.4%`、`0.7%` 内 | 原文未报告 | [pdf:p14–p15 Table 4, Fig. 17–18] |
| BHMS | S1 整网 vs S2 SVSBCM | 不分区 vs 10 / 50 μs | Fig. 20 示 Vdc/Iload/Vsa 波形重合；定量误差未报 | 原文未报告 | [pdf:p15–p16 Table 5, Fig. 19–20] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心元素与回查用途 |
|---|---|
| [pdf:p1 Title–Sec. 1] | 首页元数据（海军工程大学，2026-02-02 刊出）、Abstract（>14.27% 声称） |
| [pdf:p2–p3 Sec. 1–2.1] | NPM/MSM 综述（MATE/LIM/EPS/插值/松弛法局限）、三项贡献与 SBC 无延时概念 |
| [pdf:p4–p5 Sec. 2.1–2.2] | Fig. 1–2（SBC/RLC 支路）、Eq. (1)–(15) 消元、单次核间通信及 C/G 微差 |
| [pdf:p6–p7 Sec. 2.2–3.2] | Fig. 3–6（SBC 流程、多速率分网与跨步长时序）、Eq. (16) 步长比 k |
| [pdf:p8–p9 Sec. 3.2–3.3] | Eq. (17)–(24)、Fig. 7–8（双速率离散、插值窗口及 Eq. (21) 文本误写） |
| [pdf:p10 Sec. 3.3] | Eq. (25)–(28)、Fig. 9–10（插值点、正弦放大拟合与 Fig. 9 横轴微差） |
| [pdf:p11 Sec. 3.3–3.5] | Eq. (29) 平均化、Fig. 11 流程图及图内公式号偏移 |
| [pdf:p12–p13 Sec. 3.5–4.1] | Table 1–3、Fig. 12–14（PAPFS 拓扑/参数、HIL 实拍与 S1–S4 波形） |
| [pdf:p14–p15 Sec. 4.1–4.2] | Fig. 15–18、Table 4（VC1/IL3 误差、100 次耗时、标值微差与 BHMS 时序） |
| [pdf:p16 Sec. 4.2] | Fig. 19（BHMS 拓扑与切割支路）、Table 5、Fig. 20 三组波形放大 |
| [pdf:p17–p19 Sec. 5–Ref.] | 结论、NSFC 61902422、数据不可用声明及 Ref. 1–37（含 [16]/[22]/[26]） |
