# Comparison and Selection of Grid-Tied Inverter Models for Accurate and Efficient EMT Simulations

**作者**：Kenichiro Sano, Shuntaro Horiuchi, Taku Noda
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 3, pp. 3462–3472
**年份**：2022
**DOI**：10.1109/tpel.2021.3117633
**Zotero key**：2DMZSU5N
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
在基于节点分析与定步长积分的常规 EMT 程序（EMTP、EMTDC、XTAP）中，开关模型（SW）耗时巨大，而已有简化模型（VI、AV、CCI、SCI）缺乏同条件横向对比 [pdf:p1–p2 Sec.I]。本文在同一光伏并网系统下对比五模型动态能力与耗时，给出按目的选型依据 [pdf:p2 Sec.I] [pdf:p9–p10 Sec.V–VI]。

### 方法机制
对象为含 C_dc、L_f/R_fl 与 C_f/R_fc 的三相两电平桥式逆变器，控制分三层：(i) 功率控制（直流电压环、无功环、PLL）、(ii) dq 解耦电流环、(iii) 同步采样三角载波 PWM [pdf:p2–p3 Fig.1–2]。五模型逐级简化 [pdf:p2 Tab.I] [pdf:p3–p5 Sec.III]：
- **SW**：含全套控制与开关器件（理想开关或通断可变电阻），步长受开关时刻分辨率限制 [pdf:p3 Sec.III-A]。
- **VI**：全套控制配 1 直流受控电流源、6 受控电压源与 6 理想二极管；解析求开关时刻并在邻步插值面积等效电压 $\bar{s}$，大步长消除开关离散误差并支持死区与闭锁 [pdf:p3–p4 Fig.3–6]。
- **AV**：去 PWM，受控电压源输出占空比平均电压，配整流桥与开关 S_SW 仿真闭锁 [pdf:p4–p5 Fig.7]。
- **CCI**：仅留功率环与 PLL，去电流环与滤波器，以 i_sa, i_sc 注入理想电流并配 i_dc 与并联二极管桥，扩大步长 [pdf:p5 Fig.9]。
- **SCI**：无控制与直流端，仅按潮流预计算固定相角的正弦电流源注入电流 [pdf:p5 Fig.8]。

### 精确边界条件
- **已验证范围**：单台 500 kVA/500 kW 光伏两电平逆变器经 Δ-Δ 变压器与 6.6 kV/50 Hz 配电线接无穷大母线的离线定步长仿真，覆 7 类工况 [pdf:p6–p9 Sec.IV]。
- **显式前置条件**：面向节点法与定步长 EMT 求解器；式 (1) 由同步采样三角载波与梯形法面积等效导出 [pdf:p3–p4 Eq.(1)]；CCI 常态须直流电压高于交流线电压峰值使二极管桥反偏截止 [pdf:p5 Sec.III-E]。
- **本文未涵盖或未报告**：未实测多电平变流器等拓扑（Sec.VI-E 指须用 SW）[pdf:p10 Sec.VI-E]；未做多机大电网或硬件/实时实验；原文未报告计时硬件配置、控制环 PI/PLL 参数、SW 通断参数及光伏阵列数学模型 [pdf:p6 Sec.IV] [pdf:p9 Sec.V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **VI** [pdf:p4 Eq.(1)–(2)]：$\bar{s}=\frac{1}{2}+\frac{v^*-v_{\mathrm{carrier}}}{hT_s}$；$v_{sxp}=\bar{s}_{xn}v_{dc},\;v_{sxn}=\bar{s}_{xp}v_{dc}\;(x\in\{a,b,c\})$；$i_{dc}=\bar{s}_{an}i_{sap}+\bar{s}_{bn}i_{sbp}+\bar{s}_{cn}i_{scp}+\bar{s}_{ap}i_{san}+\bar{s}_{bp}i_{bn}+\bar{s}_{cp}i_{scn}$。
- **AV**（$d_x\in[0,1]$，开关态 S_SW 闭、闭锁态开）[pdf:p5 Eq.(3)]：$v_{sx}=d_xv_{dc}\;(x\in\{a,b,c\})$，$i_{dc}=d_ai_{sa}+d_bi_{sb}+d_ci_{sc}$。
- **CCI**（开关态 S_SW=1、闭锁态 0，三相和为零定 i_sb）[pdf:p5 Eq.(4)]：$i_{sa}=S_{SW}i_a^*,\;i_{sc}=S_{SW}i_c^*,\;i_{dc}=(v_{ab}i_{sa}+v_{cb}i_{sc})/v_{dc}$。

### 实验配置
- **求解器与参数** [pdf:p6 Sec.IV] [pdf:p6 Tab.II]：CRIEPI XTAP（稀疏表格法 + 2S-DIRK 定步长）。Table II（% 按额定基值）：电网 6.6 kV/50 Hz；线路 L_line=9.7 mH、R_line=2.3 Ω、C_line=204 nF；Δ-Δ 变压器 500 kVA、6.6 kV/420 V、高压侧 Δ 绕组漏感 50 mH (6.0%)；滤波器 L_f=0.11 mH (10%)、R_fl=3.5 mΩ (1.0%)、C_f=0.21 mF、R_fc=80 mΩ；逆变器载波 4.5 kHz、500 kVA、DC 700 V / AC 420 V、C_dc=41 mF；PV 500 kW。
- **7 组工况** [pdf:p6–p9 Sec.IV]：IV-A 出力 0→1 p.u.；IV-B 电流增益 1→2/3/5 p.u.；IV-C 接 C_line 呈 4.5 kHz 谐振；IV-D SW/VI 死区 T_d=25 µs（默认 5 倍）且增益降 1/10；IV-E V_S 叠 10% 5 次谐波且 SW/VI/AV 增益降 1/10；IV-F 20–90 ms 对称 100% 暂降配 30–130 ms 闭锁，及 A 相 100% 暂降不闭锁；IV-G 20 ms 直流短路、30 ms 闭锁、130 ms 跳闸。

### 核心量化表

**表 A：五模型构成（Table I）、动态结果（Sec.IV）与推荐场景（Sec.VI）** [pdf:p2 Tab.I] [pdf:p6–p10 Sec.IV]

| 模型 | 控制(功/流/调)与电路 | 出力、暂降与直流短路 (IV-A,F,G) | 稳定、谐振与谐波 (IV-B–E) | 推荐场景 (Sec.VI) |
|---|---|---|---|---|
| **SW** | ✓/✓/✓；开关 | 出力、暂降闭锁/尖峰/谐振、直流短路全准 | 2 p.u. 振荡；4.5 kHz 谐振/死区/电网谐波全准 | 多电平/特殊拓扑及专用控制验证 |
| **VI** | ✓/✓/✓；电压源+二极管 | 同 SW 全准 | 同 SW 全准 | 逆变器谐波分析；高精度控制稳定性 |
| **AV** | ✓/✓/×；电压源+整流桥 | 同 SW 全准 | 3 p.u. 振荡(极限微偏)；电网谐波准；无谐振/死区 | 故障/FRT/直流短路；电网谐波；速度优先稳定性 |
| **CCI** | ✓/×/×；电流源+整流桥 | 出力与闭锁/脉动准，无尖峰；直流短路缺 L_f 误差大 | 均不能 | 电网级暂态稳定、电压/频率支撑与构网分析 |
| **SCI** | ×/×/×；电流源 | V_ab,Q 偏；不闭锁恒流；无直流端未测 | 均不能 | 仅基准对照（未推荐） |

**表 B：步长与计算时间（Table III 原值）** [pdf:p9 Tab.III]

| 模型 | 步长 | T_sim | T_mes | T_mes/T_sim | 相对 SW |
|---|---|---|---|---|---|
| **SW** | 2 µs | 1 s | 45 s | 45.0 | 100 % |
| **VI** | 10 µs | 5 s | 42 s | 8.4 | 19 % |
| **AV** | 100 µs | 70 s | 48 s | 0.69 | 1.5 % |
| **CCI** | 600 µs | 500 s | 46 s | 0.092 | 0.20 % |
| **SCI** | 600 µs | 800 s | 45 s | 0.056 | 0.13 % |

**原稿口径微差**：页眉卷期 2022-03，脚注在线出版 2021-10-06（DOI 2021）[pdf:p1 Header]；Fig.3(c) 图例印作 `VA model`（图注/正文作 `AV model`）[pdf:p3 Fig.3]；Eq.(2) b 相下臂电流印作 i_bn（余臂与 Fig.5 为 i_s..），p4 正文亦简印 v_ap, v_an [pdf:p4 Eq.(2)]；Eq.(1) 据梯形法而 XTAP 用 2S-DIRK [pdf:p4 Eq.(1)] [pdf:p6 Sec.IV]；Table III 中 CCI/SW 精确比 45.0/0.092≈489（0.20%，Sec.VI-D 述 500 倍），CCI/SCI 精确比 0.092/0.056≈1.64（Sec.V 述长 60%）[pdf:p9 Tab.III] [pdf:p10 Sec.VI-D]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页证据 | 资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题录、Sec.I | 原题、作者、2022 卷期/2021 脚注、EMT 背景 | 核对题录、出版年份 |
| [pdf:p2 总表] | Fig.1, Tab.I | 逆变器电路；五模型总表（文本层缺表主体） | 查电路与 Table I |
| [pdf:p3 控制] | Fig.2–3 | 三层控制框图；波形示意与 Fig.3(c) `VA` 微差 | 查控制流与 VI 原理 |
| [pdf:p4 VI/AV] | Fig.4–7, Eq.(1)–(2) | 载波时序；VI 电路与三开关态电流路径；AV 电路 | 复现 VI/AV 与续流 |
| [pdf:p5 CCI/SCI] | Fig.8–9, Eq.(3)–(4) | SCI/CCI 电路；AV/CCI 闭锁方程；Sec.IV 引出 | 查 CCI/SCI 与切换式 |
| [pdf:p6 参数] | Fig.10–11, Tab.II | PV 系统图与参数表（文本层缺表主体）；XTAP；出力波形 | 复现全参数与 SCI 偏差 |
| [pdf:p7 谐波] | Fig.12–14 | 增益 2/3/5 p.u.；4.5 kHz 谐振全/放大图；25 µs 死区 | 查稳定偏移与高低次谐波 |
| [pdf:p8 暂降] | Fig.15–17 | 10% 5 次电网谐波；对称/单相 100% 暂降与闭锁波形 | 对比暂降尖峰与谐波 |
| [pdf:p9 耗时] | Tab.III, Fig.18 | 直流短路馈流（CCI 误差）；耗时表（文本层缺表主体） | 核对 Table III 与短路 |
| [pdf:p10 选型] | Sec.VI–VII, Refs | 故障/电网暂态(500×)/多电平选型结论与文献 [1]–[21] | 查各场景选型判据 |
| [pdf:p11 文献] | Refs [22]–[52] | 文献 [22]–[52]（VI/AV/CCI/XTAP 原文）及作者履历 | 追溯模型与 XTAP 出处 |
