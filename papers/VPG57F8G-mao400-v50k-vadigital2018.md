# A 400-V/50-kVA Digital–Physical Hybrid Real-Time Simulation Platform for Power Systems

**作者**：Chengxiong Mao, Feng Leng, Junlin Li, Shuoting Zhang, Lidong Zhang, Ran Mo, Dan Wang, Jie Zeng, Xun Chen, Ranran An, Yanjun Zhao
**出处**：IEEE Transactions on Industrial Electronics, vol. 65, no. 5, pp. 3666–3676, May 2018
**年份**：2018
**DOI**：10.1109/tie.2017.2760844
**Zotero key**：VPG57F8G
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
纯物理动模受场地与成本制约难以模拟大电网，纯数字仿真受步长与建模精度限制难以准确刻画高频电力电子装置 [pdf:p1]。将实时数字仿真子系统（DSS）与物理动模子系统（PAS）互联构成系统级数模混合实时仿真（PHIL / system-in-the-loop）存在两类难点：(1) 信号与功率放大延时及阻抗失配在短路暂态下易诱发失稳和精度下降 [pdf:p1–p2]；(2) 物理侧接口须兼顾三相四线不对称跟踪、四象限双向潮流、高动态带宽及 10 倍短路容量 [pdf:p2] [pdf:p4]。

### 方法机制
1. **总体解耦架构**：基于替代定理划分为 DSS、PAS、接口系统（数字侧接口 + 信号交互 + 物理侧接口）与人机界面四部分 [pdf:p2 Fig. 1]。
2. **数字侧改进 ITM 与时延补偿**：在电压型 ITM 受控电流源两端并联阻抗 $Z$，将受控电流源指令修正为 $I_S=I_P-U_P/Z$ 以拓宽 Nyquist 稳定域；工程常取纯电阻 $R=|Z_D(j\omega)|/4$ [pdf:p3 Fig. 2 Eq. (1)-(5)]。在 RTDS 内以相位超前环节补偿采样、传输与滤波延时 $\Delta t$，使基频 $\omega_1$ 处幅值增益为 1、最大超前角匹配 $\omega_1\Delta t$ [pdf:p3–p4 Eq. (6)-(9)]。PAS 电流经 GTAI 比例、超前与巴特沃斯滤波送入 DSS；DSS 电压经比例、超前/滤波与限幅后由 GTAO 输出，并转为电流信号宽量程抗干扰传输 [pdf:p4 Fig. 4]。
3. **物理侧模块化背靠背接口**：三相独立分柜，输入经降压变压器接 380 V 电网，输出为带中性点 Y 接三相四线以跟踪不对称故障 [pdf:p4 Fig. 5] [pdf:p5 Fig. 6]。每相 3 个相同功率单元并联，单单元含 1 个三相整流单元 RPC（6 只 IGBT、3 组串联 450 V 电解电容）与 1 个逆变单元 IPC（8 只 IGBT 构成 2 个全 H 桥、4 组电容），配叠层母排与并联薄膜电容抑制关断尖峰；12 只环流抑制电感 $L_r$ 兼作输出滤波电感与 $C_o$ 组成 LC 滤波器 [pdf:p5 Fig. 6-7 Table I]。
4. **分级控制与调制**：分启动控制（仅初始化一次：二极管整流 → 串电阻 SPWM 至近 300 V → 旁路稳压至 520 V 后合 OCB）、主控与保护控制（含故障硬件中断），由 9 颗 DSP 协同实现 [pdf:p6 Fig. 9] [pdf:p7]。整流级用电压外环 + 电流内环双闭环 SPWM 实现双向流动；逆变级用三相独立瞬时值 PI + $u_{ref}$ 前馈 + $V_{dc}$ 反馈除，配单极性倍频 SPWM 与 $180^\circ/N$ 载波移相（CPS）大幅提高等效开关频率 [pdf:p4] [pdf:p6 Fig. 11-12] [pdf:p7]。

### 精确边界条件
- **已验证范围**：(1) 单相阻性电路（$60\sin(100\pi t)$、$Z_D=70\ \Omega$、$Z=50\ \Omega$、$Z_P=45\ \Omega$）失稳切稳测试 [pdf:p3 Fig. 3]；(2) 单组 RPC+IPC 低压 0°/180° 双向潮流及逆变级基波、基波+7 次谐波、阶跃与正弦幅值阶跃实测 [pdf:p6 Fig. 10-11] [pdf:p7 Fig. 13]；(3) 6 机架 RTDS 搭建某城市 110 kV 及以上核心网（含 500/220 kV 外网，故障点 $F_D$ 在 110 kV 侧）与 800 V 动模室的单相接地故障整机混合仿真：Case I 无源阻性 PAS，Case II 有源 PAS（含缩比发电机与阻感并联负载）[pdf:p7 Fig. 14-15] [pdf:p8 Fig. 16-17] [pdf:p9 Fig. 18]。
- **显式前置条件**：改进 ITM 推导假设接口单位增益、纯延时 $\Delta t$、忽略初始储能且线性等值，选定 $R$ 依赖先由 RTDS 获取 $Z_D(j\omega)$ [pdf:p3]；超前补偿针对基频 $\omega_1$ 整定 [pdf:p4]；10 倍短路容量假设故障多在线路并通过合理选解耦点（如 PCC）限制交互功率与待跟踪谐波次数 [pdf:p4] [pdf:p9]；逆变级选用简单 PI 受 20 kHz 开关周期（50 μs）内单步计算时间约束 [pdf:p6]。
- **本文未涵盖或未报告**：未定量报告整机对比误差（RMSE、THD、相对误差或相角差），仅作时域波形叠画对比 [pdf:p7–p9]；正文未展示两相、两相接地及三相短路波形 [pdf:p8]；未报告实测环路总延时 $\Delta t$ 数值、整机效率、720 A 短路热持续极限、Case I/II 实际 $R$ 与超前参数（$K,\alpha,T,G$）[pdf:p3–p5] [pdf:p8]；未披露 600 A IGBT 与 9 颗 DSP 具体型号及匹配变压器/负载阻抗参数 [pdf:p5] [pdf:p7–p8]；未开展真实电力电子变流器接入 PAS 的闭环混合仿真 [pdf:p8–p9]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **改进 ITM 方程**（$s$ 域）[pdf:p3 Eq. (1)-(2)]：$U_D=E_D-I_DZ_D$，$U_P=E_P+I_PZ_P$，$U_P=e^{-s\Delta t}U_D$，$I_D=(I_P-U_P/Z)+U_D/Z$。
- **传函与稳定判据**（传统电压型 ITM 为 $|Z_P|>|Z_D|$）[pdf:p3 Eq. (3)-(5)]：
  $$G_c=\frac{\frac{Z}{Z+Z_D}e^{-s\Delta t}}{1+\frac{Z_D(Z-Z_P)}{Z_P(Z+Z_D)}e^{-s\Delta t}},\quad G_o=\frac{Z_D(Z-Z_P)}{Z_P(Z+Z_D)}e^{-s\Delta t},\quad |Z_P|>\left|\frac{Z\cdot Z_D}{2Z_D+Z}\right|$$
- **基频超前补偿** [pdf:p3 Eq. (6)-(9)]：$G(s)=K\frac{1+\alpha Ts}{1+Ts}\ (\alpha>1,K>0)$，$A(\omega)=K\frac{\sqrt{1+(\alpha T\omega)^2}}{\sqrt{1+(T\omega)^2}}$，$\phi(\omega)=\tan^{-1}(\alpha T\omega)-\tan^{-1}(T\omega)$，$\omega_{\max}=\frac{1}{\sqrt{\alpha}T}$。

### 核心量化参数表
| 参数 / 配置项 | 原文报告值 | 证据页码 |
|---|---|---|
| 额定容量 / 短路容量 | 50 kVA / 500 kVA（10 倍） | [pdf:p1] [pdf:p5 Table I] |
| 额定输出电压 / 电流 / 短路电流 | 400 V（相 231 V，三相四线）/ 72 A / 720 A | [pdf:p4] [pdf:p5 Table I] |
| 每相整流器 $M$ / 全 H 桥 $N$ | $M=3$，$N=6$（每相 3 单元，每单元 1 RPC + 1 IPC） | [pdf:p5 Table I Fig. 6] |
| IGBT 电流 / 开关频率 / 等效频率 | 600 A / 20 kHz / 240 kHz（倍频 + $180^\circ/6$ CPS） | [pdf:p4] [pdf:p5 Table I] [pdf:p7] |
| 直流母线电压 / 总电容 | 520 V / 49.35 mF（两只 450 V 串联成组） | [pdf:p5 Table I] |
| 电感与滤波电容（$L_i$ / $L_r$ / $C_o$） | $3\text{ mH}$ / $0.15\text{ mH}$（等效 $L_e=0.05\text{ mH}$）/ $10\ \mu\text{F}$ | [pdf:p5 Table I] |
| 滤波截止频率 / 接口带宽 / 降压变比 | 约 7 kHz / 1 kHz（验证 7 次谐波）/ 400/250（Y-Δ） | [pdf:p5 Table I Fig. 6] [pdf:p7] |
| 数字侧平台与接口卡 | 6 机架 RTDS，常规步长 50 μs；GTAI/GTAO 均 16-bit | [pdf:p7 Fig. 14] |
| 物理侧控制器与步长 | 9 颗 DSP（SCI/CAN）；启动与主控 25 μs，保护 1.667 ms | [pdf:p6 Fig. 9] [pdf:p7] |
| 混仿折算与有源缩比机组 | 110 kV ↔ 800 V（110/0.8）；380 V / 15 kVA（对应 300 MVA） | [pdf:p7 Fig. 15] [pdf:p8] |
| 整机误差 / 总延时 $\Delta t$ / 效率 | 原文未定量报告（Fig. 16–18 量程 $\pm 100\text{ kV}$，$\pm 0.6$ 或 $\pm 1.2\text{ kA}$） | [pdf:p8 Fig. 16-17] [pdf:p9 Fig. 18] |

### 原稿口径微差注记
- **IPC 与 H 桥数量**：第 5 页及 Fig. 6/8 为每相 3 单元（3 RPC + 3 IPC，每 IPC 含 2 个全 H 桥，$N=6$）；第 6–7 页调制段写作 “six IPCs in parallel” [pdf:p5–p7]。
- **步长倍数**：第 6 页与 Fig. 9 标注物理侧启动/主控步长 25 μs 并称 “twice the step size of the digital side”，而第 7 页 RTDS 常规步长为 50 μs（数值为一半，频率两倍）[pdf:p6–p7]。
- **GTAO 超前框图**：Eq. (6) 与 Fig. 4(a) 为 $K\frac{1+\alpha Ts}{1+Ts}$，而 Fig. 4(b) 框图标注为 $\frac{GsT'}{1+sT'}$（$T'=0.026$）[pdf:p3] [pdf:p4 Fig. 4]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容与关键核验点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页题录; Sec. I | 原题、11 位作者（华科/广东电科院）、摘要、DOI 与动机 | 核对元数据与背景 |
| [pdf:p2] | Fig. 1; Sec. II | 四部分混合仿真总框图及与商业 PHIL 差异概述 | 查看总体解耦架构 |
| [pdf:p3] | Fig. 2–3; Eq. (1)–(9) | 改进 ITM 判据、超前公式及 $70/50/45\ \Omega$ 切稳示波器图 | 复核推导与切稳实测 |
| [pdf:p4] | Fig. 4–5; Sec. III-C, IV-A | GTAI/GTAO 信号调理滤波框图（$T'=0.026$）；三相多 H 桥拓扑 | 核对信号链路与拓扑 |
| [pdf:p5] | Fig. 6–8; Table I | 单相 3 单元主电路（Y-Δ、3 RPC+3 IPC）、实物照与 Table I | 查核接线与规格表 |
| [pdf:p6] | Fig. 9–12 | 启停/主控/保护流程图、低压回路、整流 0°/180° 波形、逆变框图 | 核查状态机与双级控制 |
| [pdf:p7] | Fig. 13–15; Sec. V-A | 逆变级 4 种动态波形（含 7 次谐波/阶跃）、实物与 110 kV 算例图 | 评估动态与算例拓扑 |
| [pdf:p8] | Fig. 16–17; Sec. V-B, V-C | Case I（无源 PAS）单相接地三相跟踪及 A 相混仿 vs 纯数字对比 | 核验无源跟踪形态 |
| [pdf:p9] | Fig. 18; Sec. VI; Ref [1]–[24] | Case II（有源 PAS）单相接地对比、误差归因与结论 | 核验有源差异与结论 |
| [pdf:p10] | Ref [25]–[36]; 作者简介 | 文献 [25]–[36] 及前 8 位作者履历 | 追查引文与团队背景 |
| [pdf:p11] | 作者简介 | 后 3 位作者（广东电科院）履历 | 核对合作单位背景 |
