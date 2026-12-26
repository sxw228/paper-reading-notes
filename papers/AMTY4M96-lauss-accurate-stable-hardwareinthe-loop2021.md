# Accurate and Stable Hardware-in-the-Loop (HIL) Real-Time Simulation of Integrated Power Electronics and Power Systems

**作者**：Georg Lauss, Kai Strunz
**出处**：IEEE Transactions on Power Electronics, Vol. 36, No. 9, Sep. 2021
**年份**：2021
**DOI**：10.1109/tpel.2020.3040071
**Zotero key**：AMTY4M96
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
功率硬件在环（PHIL）实时仿真须同时满足单步不超 $\tau_S$ 的实时约束与闭环稳定性约束 [pdf:p2]。数字配网经功率接口（PI）互联物理逆变器时，离散延迟、功放/传感动态及软硬件阻抗比易致失稳或压缩带宽，劣化快暂态精度 [pdf:p1–p2]。本文建立电压型变换器模型 PI 的统一拉普拉斯传函分析框架，提出局部移位阻抗法（PSI），并在统一奈奎斯特稳定裕度下对比 HIA、FCF、PSI 与多速率分区法（MRP）的频域及实验室暂态精度 [pdf:p1–p2] [pdf:p5] [pdf:p8]。

### 方法机制
1. **统一传函与理想基准**：将软硬件阻抗（$Z_1,Z_2$）、离散延迟（$\tau_{do},\tau_{di}$）、信号处理（$T_{SH,FW},T_{HS,FB}$）、功放（$T_{VA}$）与电流测量（$T_C$）建模为连续时间 SISO 闭环；由开环传函 $F_O$ 按奈奎斯特判据定裕度，以零延迟、单位增益、无限带宽的假想理想 PI 为基准，用相对误差 $\varepsilon_{SYS,A}(j\omega)$ 与相角评精度 [pdf:p2–p3]。
2. **四类电压型 PI 稳定法（可独立或联用 FCF）** [pdf:p3–p5]：
   - **HIA**：硬件侧串联电感 $L_2$ 降开环增益，并引入分压 $Z_2/(sL_2+Z_2)$ [pdf:p3] [pdf:p11]。
   - **FCF**：反馈路径串入数字滤波器 $T_{F,FB}$ 限带宽稳环，亦可置于前向或叠加他法 [pdf:p3] [pdf:p5]。
   - **PSI（新提出）**：硬件侧串联 $Z_{sh}$ 得 $Z_{2,eq}=Z_2+Z_{sh}$，软件侧减补偿得 $Z_{1,eq}=Z_1-Z_{sh}$，变换阻抗比稳环并可求最小 $Z_{sh,MIN}$ [pdf:p3–p4]。
   - **MRP**：将 $Z_1$ 拆为 $N$ 个多步长子系统（本文 $N=2$：慢 $S_{11}$ 与近 PI 快 $S_{12}$），经虚拟接口 VI 耦合；本文在开环建模 [17] 上补推闭环传函以量化精度 [pdf:p4–p5]。
3. **实验安全迭代调参**：首次接硬件前先由解析模型估算 $F_O$ 并强制将 PSI/MRP 联用 FCF；从保守滤波起步逐步放宽截止频率至实测振荡吻合解析模型，在同一稳定极限下与纯硬件参考台架比对波形 [pdf:p8]。

### 精确边界条件
- **已验证范围**：解析对比覆盖单相配网逆变器模型、0–1400 Hz 扫频、奈奎斯特距 $(-1,0)$ 最小距离 0.08 下 5 组接口配置 [pdf:p6–p7]；实物实验覆盖三相 400 V/50 Hz 配网、4.0 kW 物理逆变器 Inv1 与整流桥非线性负载，对比 SR PSI(+FCF)、MRP(+FCF) 与纯硬件台架 [pdf:p8–p10] [pdf:p12]。
- **显式前置条件**：$\varepsilon_{SYS,A}(s)\to\varepsilon_{SYS,A}(j\omega)$ 须收敛域含 $\sigma=0$ [pdf:p3]；短路致 $Z_2\approx 0$ 时宜改用绝对误差 [pdf:p7]；解析对比设 $T_{SH,FW}=T_{VI,FW,i}=T_{VI,FB,1}=1$ 并靠反馈 Butterworth 滤波对齐裕度 0.08 [pdf:p5–p6]；实验语境中 PSI/MRP 均隐含联用 FCF [pdf:p8]；MRP 需网络具备可分区性 [pdf:p4]。
- **本文未涵盖或未报告**：仅限电压型 PI，未定量对比电流型 PI 或其他接口算法 [pdf:p2–p3]；未报告仿真器型号、数值积分法与算力占用，未报告功放、探头、Inv1/2、PVAS1/2 型号及逆变器开关频率/控制参数 [pdf:p9] [pdf:p12]；未报告 $R_4$ 阻值、电缆 1–4 逐项 RLC 参数及实验收敛后的滤波器阶数与截止频率 [pdf:p9] [pdf:p12]；实验未测 HIA/纯 FCF、短路工况及 $N>2$ 分区 [pdf:p4] [pdf:p7–p8] [pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **基础 SR、理想基准与误差**（式 (2),(6)–(12)）[pdf:p2–p3]：$T_{SYS,A}=\frac{T_{SH,FW}T_{VA}e^{-s\tau_{do}}}{1+F_O}$，$F_O=\frac{T_{SH,FW}T_{VA}T_C T_{HS,FB}Z_1 e^{-s\tau_d}}{Z_2}$（$\tau_d=2\tau_S$）；$T_{SYS,A,id}=\frac{Z_2}{Z_1+Z_2}$，$\varepsilon_{SYS,A}=\frac{|T_{SYS,A}-T_{SYS,A,id}|}{|T_{SYS,A,id}|}$。
2. **HIA / FCF / PSI**（式 (13)–(22),(41)–(43)）[pdf:p3–p4] [pdf:p7]：HIA 以 $sL_2+Z_2$ 代 $Z_2$ 且 $T_{SYS,A}$ 乘 $\frac{Z_2}{sL_2+Z_2}$；FCF 于 $F_O$ 分子乘 $T_{F,FB}$；PSI 以 $Z_1-Z_{sh},Z_2+Z_{sh}$ 代 $Z_1,Z_2$ 且 $T_{SYS,A}$ 乘 $\frac{Z_2}{Z_{sh}+Z_2}$。
3. **MRP（$N=2,Z_1=Z_{11}+Z_{12}$）与功放/探头**（式 (25),(33)–(37),(39)–(40),(47)–(52)）[pdf:p5–p6] [pdf:p12]：$F_{O,MRP}=\frac{T_{VI,FW,1}T_{SH,FW}T_{VA}T_C T_{HS,FB}T_{VI,FB,1}Z_{11}e^{-s(\tau_{d1}+\tau_{d2})}}{Z_2+T_{SH,FW}T_{VA}T_C T_{HS,FB}Z_{12}e^{-s\tau_{d2}}}$，$T_{SYS,A,MRP}=\frac{T_{SYS,FW}}{1+F_{O,MRP}}$（$T_{SYS,FW}$ 分子为 $T_{VI,FW,1}T_{SH,FW}T_{VA}Z_2 e^{-s(\tau_{do,1}+\tau_{do,2})}$、分母同 $F_{O,MRP}$）；$T_{VA}=\frac{e^{-s4.2\mu\text{s}}}{s^2 2.9\cdot 10^{-7}\mu\text{s}^2+s0.8\mu\text{s}+1}$，$T_C=\frac{1}{s0.8\mu\text{s}+1}$。

### 实验配置
- **解析算例** [pdf:p6]：单相 1.2 km 电缆 $Z_1=0.7392\Omega+s0.002246\Omega\text{s}$（MRP 拆 1.0/0.2 km）；硬件为电流源 $I_{A2}$ 逆变器加滤波（$R_1=0.1\Omega,R_2=2.54\Omega,L_1=12\text{mH},C_1=1\mu\text{F},C_2=2.2\mu\text{F}$）；稳定裕度 0.08。
- **实验室台架** [pdf:p8–p9] [pdf:p12]：三单相源组成 $U_{LL}=400\text{V},50\text{Hz},Z_S=0.3\Omega+j0.25\Omega$；电缆 1–3 各 1.2 km、电缆 4 为 0.5 km；负载 $R_1=18\Omega,L_1=85\text{mH}$，$SX_1$ 切 $R_4$（未报）或整流桥 $Z_4$（$\pm 200\text{V}$ 拐点）；两台 4.0 kW 逆变器 Inv1（硬件，PVAS 1 供）与 Inv2（PHIL 软件/纯硬件对照为硬件，PVAS 2 供）；线性功放与探头同式 (39)–(40)；SR PSI 取 $Z_{sh}=0.12\Omega+j0.003\Omega$。

### 核心量化表

**表 1：解析参数与频域精度（Table I 与 Sec. IV-C）** [pdf:p6–p7]

| 配置 | 步长;延迟($\mu$s) | Butterworth 阶数;$f_C$(kHz) | $L_2$(mH)/$Z_{sh}$($\Omega$) | -20dB 带宽 | 200–850Hz 相角 |
| --- | --- | --- | --- | --- | --- |
| HIA | 12.5;25 | 1 阶; 3.05 | 1.0 / - | <650 Hz | 200–900Hz 偏差大 |
| FCF(slow) | 12.5;25 | 3 阶; 5.7 | - / - | 790 Hz | 优于 HIA |
| FCF(fast) | 1;2 | 3 阶; 7.8 | - / - | 840 Hz | 极低(最优之一) |
| PSI | 12.5;25 | 3 阶; 3.9 | - / 0.037+s0.000107s | 775 Hz | 低(近 MRP) |
| MRP | $S_{11}$:12.5;25/$S_{12}$:1;2 | 3 阶; 6.45 | - / - | 800 Hz | 极低(并列最优) |

**表 2：实验室非线性负载暂态衰减（Table II、Sec. V-C 与 App. D）** [pdf:p10] [pdf:p12]

| 实验配置 | 步长($\mu$s) | 最大带宽 | 200V 起止(ms) | $\tau_1$(ms) | 过零起止(ms) | $\tau_2$(ms) |
| --- | --- | --- | --- | --- | --- | --- |
| hardware-only | — | — | 2.2→2.95 | 0.75 | 4.4→4.945 | 0.545 |
| SR PHIL+PSI(+FCF) | 50 | 0.8 kHz | 2.2→3.27 | 1.07 | 4.4→5.176 | 0.776 |
| PHIL+MRP(+FCF) | 50 / 25 | 2.5 kHz | 2.2→2.955 | 0.755 | 4.4→4.95 | 0.55 |

**原稿口径与文本层注记**：Table I [pdf:p6] 与 Table II [pdf:p10] 为嵌入图片表，文本提取缺失表体，均经原页图核录。12.5 $\mu$s 下 FCF(slow) 幅值带宽（790 Hz）高于 PSI（775 Hz），PSI 相角更近 MRP [pdf:p7]；结论段概括称 PSI 在 SR 中最佳 [pdf:p11]。Fig. 9 [pdf:p8] MRP 电路图仍在 Inv1 侧绘有 $Z_{sh}$，而 App. D [pdf:p12] 仅对 SR PSI 说明施加 $Z_{sh}=0.12\Omega+j0.003\Omega$ 且误将 $S_{11},Z_{11}$ 指为 Fig. 8（实标于 Fig. 9）。式 (39) 分母二次项印为 $s^2 2.9\cdot 10^{-7}\mu\text{s}^2$ [pdf:p6]；Fig. 12–16 电流纵轴按 1/25 A 缩放 [pdf:p9–p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 关键资产 | 展示内容 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | 题录、摘要、Nomenclature | 题录、CC BY 4.0、符号下标总表 | 核查元数据与变量定义 |
| [pdf:p2] | Sec. I–II、Fig. 1、式(1)–(9) | SR 电压型 PI 电路与 SISO 框图 | 核对 SR 信号流与延迟 |
| [pdf:p3] | Sec. II–III-C、Fig. 2、式(10)–(14) | 理想 PI/误差；HIA/FCF/PSI 框图 | 核查 PSI 串联 $Z_{sh}$ 结构 |
| [pdf:p4] | Sec. III-C–D、Fig. 3、式(15)–(24) | PSI 传函；$N=2$ MRP 双闭环框图 | 核查 MRP 虚拟接口拓扑 |
| [pdf:p5] | Sec. III-D–IV-A、式(25)–(37) | 跨栏式(25) MRP 开环与闭环推导 | 复核 MRP 解析推导 |
| [pdf:p6] | Sec. IV-A–B、Fig. 4–5、Table I | SR/MRP 解析电路；Table I(图片表) | 必看原图：核录 Table I |
| [pdf:p7] | Sec. IV-B–C、Fig. 6–7、式(41)–(44) | 四法系统传函；幅值误差与相角曲线 | 核查谐振峰与 -20dB 带宽 |
| [pdf:p8] | Sec. IV-C–V-A、Fig. 8–9 | 实验迭代流程；SR/MRP 实验电路图 | 核查分区虚线及 Fig. 9 的 $Z_{sh}$ |
| [pdf:p9] | Sec. V-B–C、Fig. 10–13 | 纯硬件电路；$Z_4$ 特性；全周波波形 | 核查 $\pm 200$V 拐点与 1/25A 尺 |
| [pdf:p10] | Sec. V-C–VI、Fig. 14–16、Table II | 三方案局部波形与 Table II(图片表) | 必看原图：比对衰减与 Table II |
| [pdf:p11] | Sec. VI、Fig. 17、App. A–B | 三项贡献；SR HIA 框图与推导 | 核查 HIA 分压框图与结论 |
| [pdf:p12] | App. C–D、Fig. 18–19、Ref.[1] | SR FCF 框图；实验参数与实物照 | 核查实验物理配置与台架 |
| [pdf:p13] | Ref.[2]–[23]、作者简介 | 参考文献（含 [17]、[21]）与履历 | 追溯前作 [17] 与基准来源 |
