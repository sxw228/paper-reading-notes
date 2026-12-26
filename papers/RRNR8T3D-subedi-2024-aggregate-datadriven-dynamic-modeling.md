# Aggregate data-driven dynamic modeling of active distribution networks with DERs for voltage stability studies

**作者**：Sunil Subedi, Jesus D. Vasquez-Plaza, Fabio Andrade, Hossein Moradi Rekabdarkolaee, Robert Fourney, Reinaldo Tonkoski, Timothy M. Hansen
**出处**：IET Renewable Power Generation, Vol. 18, No. 14, pp. 2261–2276
**年份**：2024
**DOI**：10.1049/rpg2.13063
**Zotero key**：RRNR8T3D
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含电力电子变换器（PEC）型 DER 与动态负荷的低压主动配电网（ADN）影响主网电压稳定，但逐设备 EMT 建模计算量庞大且受参数不可见与保密限制 [pdf:p1–p2 S1]；WECC DER_A（48 参数、10 状态）+ CMLD 聚合模型又依赖底层参数整定 [pdf:p2–p3 S1–S2.2]。本文扩展前期单机逆变器方法，提出单/三相 LVDN 黑盒数据驱动聚合动态分区模型（DPM），并构建 36 户开源基准 [pdf:p2 S1]、[pdf:p8 S4.2]。

### 方法机制
1. **主动探测**：在中压变电站施加对数方波扫频电压，步进覆盖 IEEE 1547-2018 正常电压范围，在负荷母线 PCC 采电压输入与总电流输出 [pdf:p6 S3.2]、[pdf:p9 S4.2]。
2. **分段辨识**：针对 Volt-VAr 非线性划 5 区域 R1–R5 及子区间 r，以工具变量法（IVM）/最小二乘（LS）辨识降阶传递函数 [pdf:p5–p7 S3.1–S3.3]。
3. **二分搜索优选**：Python 经 MATLAB Engine 驱动 Simulink 执行二分搜索（Alg. 1）求达标 fit_req 的最少分区数 N；各区间按 fitpercent、Adj. R² 与 AICc/BIC 择优（冲突取低阶），以凸组合表征整网动态 [pdf:p6–p8 S3.3]、[pdf:p10 S5]。

### 精确边界条件
- **已验证范围**：36 户（3 个 12 户子社区）中低压基准，含单相（14.4 kV/240 V 实际配变，PI-2+SOGI-QSG）与三相（14.4 kV/120 V 理想配变，LQI），均配 IEEE 1547-2018 Volt-VAr 与 CMLD（IM+恒阻抗 ZIP）[pdf:p3 F1–F2]、[pdf:p8–p9 S4.2]；正常电压 0.88–1.1 p.u. 扫频、2%–5% 方波/阶跃、半数户 PLL 扰动（62 Hz/180°）及 4–36 户 100 s 耗时对比 [pdf:p9–p13 S4.2–S5.2]。
- **显式前置条件**：光伏恒定出力（>50% 额定）且各户负荷相等；需变电站主动探测与 PCC 同步采集；基准 DER_A 仅启无功-电压环（Pflag=0），人工调 Kqv（5→25）与死区（±0.05→±0.02）[pdf:p6 S3.2]、[pdf:p9 S4.2]、[pdf:p11–p12 S5.1.2]。
- **本文未涵盖或未报告**：未测 Volt-Watt、Frequency-Watt、穿越/分数脱网（Vtrfl=0）与短路大扰动 [pdf:p4 S2.2]、[pdf:p16 TA4]；无 HIL/实物实验与噪声量化评估 [pdf:p8–p9 S4]；未报离线训练耗时、集群硬件规格及 fit_req/N_max 阈值 [pdf:p7–p8 S3.3–S4.1]；未探讨风光波动/拓扑变化在线更新及超 36 户拟合精度 [pdf:p9 S4.2]、[pdf:p13 S5.2]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **ZIP 负荷** [pdf:p5 Eq1–3]：$Z_p+I_p+P_p=1, Z_q+I_q+P_q=1$；$P=P_0[Z_p(V/V_0)^2+I_p(V/V_0)+P_p]$（$Q$ 同形）。
- **黑盒模型与目标** [pdf:p5–p6 Eq4–5]：$G(s)=\frac{b_n s^n+\cdots+b_0}{s^m+a_{m-1}s^{m-1}+\cdots+a_0}$，$J=\min_\theta\frac{1}{N}\sum_{t=1}^N\|y(t)-\hat{y}(t|\theta)\|_2^2$。
- **拟合度** [pdf:p6 Eq6]：$\text{NRMSE}=\sqrt{\frac{1}{n}\sum(y_i-\hat{y}_i)^2}/(\max(y)-\min(y))$，$fitpercent=(1-\text{NRMSE})\times100\%$。
- **二分更新** [pdf:p7 Alg1]：$\mathcal{N}_{\max}-\mathcal{N}_{\min}>1$ 时取中点，达标 $fit_{\text{req}}$ 缩上界否则抬下界。

### 实验配置
- **求解平台**：MATLAB/Simulink（100 μs、RK4）+ Python/MATLAB Engine/CasADi-IPOPT，跑于 Roaring Thunder 集群 [pdf:p8 S4.1]。
- **基准参数**：5 km、14.4 kV 三相 336 kcmil 中压线（Table A1）；单相配 3 台 75 kVA（1.02 p.u.）配变与 120 m NS90 线（主干 100 m + 下户 20 m，Table A2），PI-2 净功 4.375 kW（Ca=8.8 μF, KP=4.5, KI=60），CMLD 含 IM（Pmp=0.5, Tj=2.0 p.u.）与纯恒阻抗 ZIP（Zp=Zq=1，Table A3）；三相配 36 台 4.375 kW LQI [pdf:p8–p9 S4.2]、[pdf:p16 TA1–A3]。
- **探测与设定**：扫频 0.8884–1.0884 p.u.（5 s 步进 0.02 p.u.），1–5 Hz，T=5 s，λ=1%；Volt-VAr 拐点 0.88/0.92/0.98/1.02/1.08/1.1 p.u.；DER_A 默认参数见 Table A4 [pdf:p9 T1]、[pdf:p16 TA4]。

### 核心量化表

**表 1：最优 DPM 极零点分布（原表 Table 2）** [pdf:p10 T2]

| 原表 (Pole, Zero) | (2,2) | (1,3) | (1,2) | (1,1) | (0,1) | 合计 |
|---|---:|---:|---:|---:|---:|---:|
| 单相 DPM | 3 | 5 | 未单列 | 2 | 7 | 17 |
| 三相 DPM | 5 | 1 | 5 | 未单列 | 8 | 19 |

**表 2：拟合度（fitpercent）与 36 户 100 s 仿真计算加速比** [pdf:p1 Abs]、[pdf:p10–p14 S5–S6]

| 场景与激励 | DPM 拟合度 | DER_A+CMLD | 加速比与耗时趋势 | 依据 |
|---|---|---|---|---|
| 单相（PI-2）：扫频 | >90%（结论 >93%） | 未报告 | 较详细 ×46（线性增 vs 恒定） | [pdf:p10 S5.1]、[pdf:p12 S5.2] |
| 单相：方波/阶跃（2%–5%） | 95% / 93% | 未报告 | 同上 | [pdf:p10–p11 F13] |
| 单相：PLL 扰动 | 98%（R3–R4） | 未报告 | 未单列 | [pdf:p10 S5.1]、[pdf:p12 F14] |
| 三相（LQI）：扫频 | >90% | 70% | 较详细 ×68（二次增）；较 DER_A ×3.5 | [pdf:p9 S4.2]、[pdf:p12–p14 S5–S6] |
| 三相：方波/阶跃（2%–5%） | 91% / 89% | 70% / 65% | 同上 | [pdf:p12–p13 F16] |

- **原稿微差注记**：① 单相容量/负荷 p8 写峰值 8.4/净功 4.375/负荷 4.375 kW，Table 1 写 Rated 6.25 kW，p9 又写负荷 4.735 kW [pdf:p8–p9 S4.2]；② Table 1 阻感序倒置（0.1 Ω, 0.0018 H）、拼 `settling`、Q1–Q4 单位印 `kW` [pdf:p9 T1]；③ Table 2 含 Pole < Zero 项 [pdf:p10 T2]；④ p3 误引单相 PEC 为 Fig. 2，Fig. 17 图注印 `3-phase`（图例/正文为单相 PI）[pdf:p3 S2.1]、[pdf:p12–p13 F17]；⑤ Table A1 零序感容符号印 L1, C1，Table A4 引 [13] 而 p9 引 [2] [pdf:p9 S4.2]、[pdf:p16 TA1–A4]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与内容 | 直看场景 |
|---|---|---|
| [pdf:p1 首页] | 题名、元数据、资助、摘要（>90%、×68、×3.5） | 核对题录与口径 |
| [pdf:p2 引言] | Sec. 1–2：EMT 与 DER_A 局限、两项贡献 | 核对背景与贡献 |
| [pdf:p3 原理] | Fig. 1（单相 PI-2）、Fig. 2（三相 LQI） | 回查电路与控制 |
| [pdf:p4 框图] | Fig. 3（DER_A 五分区框图）、Sec. 2.2–2.3 | 核对 DER_A 结构 |
| [pdf:p5 公式] | Fig. 4–5（IM+ZIP、CMLD）、Eq. (1)–(5) | 核对负荷与公式 |
| [pdf:p6 激励] | Fig. 6（扫频）、Eq. (6) NRMSE、Sec. 3.1–3.3 | 核对激励与误差 |
| [pdf:p7 算法] | Fig. 7（流程）、Fig. 8（Volt-VAr）、Alg. 1 | 复现分区与算法 |
| [pdf:p8 拓扑] | Fig. 9（36 户接线）、Sec. 4.1–4.2 配置 | 核对拓扑与配置 |
| [pdf:p9 参数] | Table 1（逆变器/扫频）、Fig. 10（电压） | 核对参数与微差 |
| [pdf:p10 拟合] | Fig. 11（17 分区柱图）、Table 2（极零点） | 核对拟合与阶数 |
| [pdf:p11 单相] | Fig. 12（扫频）、Fig. 13a–h（方波/阶跃） | 查验单相波形 |
| [pdf:p12 扰动] | Fig. 14（PLL）、Fig. 15（DER_A 对比）、S5.2 | 核对瞬态与加速 |
| [pdf:p13 三相] | Fig. 16a–h（三模型）、Fig. 17–18（耗时） | 查验偏差与曲线 |
| [pdf:p14 结论] | Sec. 6、缩略语、Mendeley 数据集 DOI | 查数据集与术语 |
| [pdf:p15 文献] | References [5]–[45]、How to cite | 追查前作与基准 |
| [pdf:p16 附录] | Tables A1–A4（线路、IM/ZIP、DER_A 参数） | 复现全部参数 |
