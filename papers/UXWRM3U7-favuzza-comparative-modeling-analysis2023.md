# Comparative Modeling and Analysis of EMT and Phasor RMS Grid-Forming Converters Under Different Power System Dynamics

**作者**：Salvatore Favuzza, Rossano Musca, Gaetano Zizzo, Jaser A. Sa’ed
**出处**：IEEE Transactions on Industry Applications, Vol. 60, No. 2, pp. 3613–3624, Mar./Apr. 2024（2023-12-05 在线发表）
**年份**：2024
**DOI**：10.1109/tia.2023.3339108
**Zotero key**：UXWRM3U7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子并网模糊了 EMT 与相量 RMS 时间尺度边界；既有构网型（GFM）变流器双域对比多跨商业平台，缺乏在统一 MATLAB/Simulink（Simscape Electrical）平台上覆盖多类同步策略、单/多环结构、强/弱网及标准多机网的建模实现与适用性界定 [pdf:p1–p2]。

### 方法机制
1. **双源数学框架**：基于 R、L 串联互联的双源电路 [pdf:p2 Fig. 1]，EMT 域在 abc 轴保留微分项 L di/dt，经 a 相对齐 q 轴的 Park 变换得含 R+sL 的 dq 方程；RMS 域仅保留复相量代数方程与复平面顺时针旋转，忽略时间常数 L/R 对应的网络快速动态 [pdf:p2–p3 式(1)–(14)]。
2. **统一控制与三类同步环**：搭建单环（电压 PI + 同步环）与多环（外环 dq 电压 PI + 圆形限流与故障冻结 + 内环 dq 电流 PI + 同步环）[pdf:p3 Fig. 2–3]、[pdf:p4–p5 Fig. 9–13]。同步环抽象为通用功角环节 Gpθ，通过变体子系统切换功率同步控制（PSC，快积分动态）、虚拟同步机（VSM，高惯量 H 与下垂 R）及前馈角控制（FAC，VSM 并联前馈 Kd）[pdf:p3–p4 Fig. 4, 6–8]、[pdf:p6–p7]。多环中 |idq|>imax 或 |vdq|<vmin 触发 FFRT 标志，启用圆限幅并向同步环及电压环送 freeze 信号以清零误差、锁定同步角与故障前参考电流 [pdf:p3–p5 Fig. 3–4, 10, 12–13]。
3. **Simscape 双域实现与初始化**：RMS 域设 Solver Configuration 为 Frequency and time，受控源用 Sinusoidal magnitude and phase shift，同步角取常值 θRMS=Δθ，坐标变换用复旋转 [pdf:p5–p6 Fig. 14–16]。EMT 域设 Time 模式，受控源用 Instantaneous（等效理想直流源与平均逆变器），同步角取 2πfn 积分回绕于 [0, 2π] 的锯齿信号 θEMT=ωnt+Δθ，变换用正/逆 Park 模块；另给三相两电平 PWM 驱动的平均逆变器（含直流侧）与全开关桥臂扩展接口 [pdf:p6–p7 Fig. 17–21]。针对 MATLAB R2022 Time 模式不自动按潮流初始化的问题，先用孪生潮流模型求初始节点电压、脚本算初始电流，再写入电网短路电抗、联络电感及滤波器电感/电容的 Initial Targets 消除启动暂态 [pdf:p7]。
4. **双层级验证**：在 10 MVA/10 kV/50 Hz 单机接可控源参考网中按强/弱网（SCR=15/1.5）测四类扰动 [pdf:p7–p10]；再于改造 60 Hz 两区域四机网（每区增 2 台零初始功率多环 VSM 源）复验切机与短路 [pdf:p10–p11]。

### 精确边界条件
- **已验证范围**：MATLAB R2022 单机参考网（单/多环 × PSC/VSM/FAC × SCR=15/1.5 × 4 扰动）[pdf:p7–p10]；改造两区域四机网（仅多环 VSM、Area 1 切机 200 MW 与 100 ms 短路）[pdf:p10–p11]。
- **显式前置条件**：双域同用 Backward Euler（Simulink 与 Simscape 均相同），采样步长 RMS 1E-2 s、EMT 1E-4 s [pdf:p8 Table I]；主对比采用理想直流源与平均化受控源 [pdf:p6–p7]；EMT 需预先潮流并手工设定 Initial Targets [pdf:p7]；两区域新增源初值 P=0, Q=0 [pdf:p10]。
- **本文未涵盖或未报告**：未报告扩展模型（Fig. 18–19）的 PWM 载波频率、器件与直流侧参数，亦无开关级对比波形 [pdf:p6–p11]；未报告双域定量误差指标或计算耗时 [pdf:p8–p11]；未指明多环仿真用 id 还是 iq 优先（Fig. 12 仅示 id 优先）[pdf:p5]、[pdf:p8–p10]；未涵不对称故障、负序控制或 HIL/实测 [pdf:p8–p11]；两区域网未单列新增源容量、增益与步长，未测单环、PSC 或 FAC [pdf:p10–p11]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **EMT 域** [pdf:p2 式(1)–(8)]：$v_c=(V_c/\sqrt{2})\sin\theta_c$，$v_g=(V_g/\sqrt{2})\sin\theta_g$，$\theta=\omega_n t+\delta$，$v_c=Ri+L\dot{i}+v_g$；Park 变换（a 相对齐 q 轴）得 $V_c^{dq}(s)=[(R+sL)I_2+\omega L J]I^{dq}(s)+V_g^{dq}(s)$（$J=[0,-1;1,0]$）。
- **RMS 域** [pdf:p2–p3 式(9)–(14)]：$\overline{V}_c=V_c e^{j\delta_c}$，$\overline{V}_g=V_g e^{j\delta_g}$，$\overline{V}_c=(R+jX)\overline{I}+\overline{V}_g$；复旋转 $T_{\mathrm{RMS}}=[\cos\delta_c,\sin\delta_c;-\sin\delta_c,\cos\delta_c]$ 得 $V_c^{dq}(s)=(RI_2+XJ)I^{dq}(s)+V_g^{dq}(s)$。
- **同步环 $G_{p\theta}(s)=\Delta\theta/\Delta p$** [pdf:p4 Fig. 6–8]：PSC $K_i/s$；VSM $\omega_n/[s(2Hs+1/R)]$；FAC $(K_d s+\omega_n)/[s(2Hs+1/R)]$。

> **原稿记法注记**：(1) [pdf:p2 式(1)–(2)] 印作 $V_c/\sqrt{2}, V_g/\sqrt{2}$ 而正文称 $V_c, V_g$ 为 RMS 值（未写为 $\sqrt{2}V_c$），按原稿转述；(2) [pdf:p4] 称初角 $\theta_0$ 见 Fig. 4，但 [pdf:p3 Fig. 4] 未绘该端，实际常数 `d0Conv` 见 [pdf:p6 Fig. 15]、[pdf:p7 Fig. 20]；(3) [pdf:p8 Table I] 称 $K_i=15.708$ pu 为 Proportional gain，而在 [pdf:p4 Fig. 6] 为积分系数 $K_i/s$。

### 实验配置（Table I 全量参数，[pdf:p8] 原图转录）
| 系统与仿真参数 | 取值 | 变流器与控制参数 | 取值 |
|---|---|---|---|
| fn / ωn / Un（线 RMS） | 50 Hz / 2πfn rad/s / 10 kV | Sr / 滤波 lf, cf | 10 MVA / 0.08, 0.074 pu |
| 短路容量 Sk（强/弱） | 150 / 15 MVA（SCR=15/1.5） | 惯量 H / 下垂 R | 3 s / 0.05 pu |
| 电网 R/X / 联络 r, x | 0.5 / 0.31, 0.7 pu | Ki / 前馈 Kd | 15.708 pu / 25 pu |
| UmagGrid / 负荷 Pload | 1 pu / 5 MW | 电压 PI Kvp, Kvi | 1, 100 pu |
| 步长（RMS / EMT） | 1E-2 s / 1E-4 s | 电流 PI Kip, Kii | 1, 300 pu |
| Simulink / Simscape 求解器 | 均 Backward Euler | Imax / Umin / Pset, Uset / ωf | 1.3 / 0.8 pu / 5 MW, 1 pu / 100 rad/s |

### 核心量化与定性对比结果（Table II 与两区域验证）
| 扰动工况 | 强网 SCR=15 | 弱网 SCR=1.5 | 关键观察 [物理页] |
|---|---|---|---|
| 有功阶跃（+0.3 pu） | Match | Match | 三控制与单/多环均一致；慢同步配多环略增振荡 [pdf:p8 Fig. 23]、[pdf:p10 Table II] |
| 频率暂态（-200 mHz, 0.1%, 1 Hz） | Match | Match | 慢动态双域一致；强网 VSM 振荡强于弱网 [pdf:p9 Fig. 24]、[pdf:p10 Table II] |
| 相角跳变（-1°） | Fails for fast power-angle dynamics | Fails for fast power-angle dynamics | VSM/FAC 吻合好；快同步 PSC 的 EMT 过渡更缓，强网更显著 [pdf:p9 Fig. 25]、[pdf:p10 Table II] |
| 三相短路（100 ms, 跌 ≈0.2/0.5 pu） | Fails for multi-loop control | Might be acceptable | 单环近似；强网多环限流时 RMS 漏捕清除后振荡（PSC 最显）[pdf:p9–p10 Fig. 26, Table II] |
| 两区域网 · 200 MW 切机（60 Hz） | —（未入 Table II） | —（未入 Table II） | 多环 VSM 总体一致，RMS 仅漏初期电压快暂态 [pdf:p10–p11 Fig. 28] |
| 两区域网 · 100 ms 短路（60 Hz） | —（未入 Table II） | —（未入 Table II） | RMS 漏捕故障中及清除后四节点电压与频率振荡 [pdf:p11 Fig. 29] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产与章节 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Sec. I | 书目、MELECON 2022 扩刊注记、动机与贡献 | 核作者、刊期与立意 |
| [pdf:p2] | Fig. 1；Sec. II (1)–(11) | 双源 R,L 图；EMT 瞬时/Park 与 RMS 相量式 | 核 (1)–(2) 记法与 Park 阵 |
| [pdf:p3] | Fig. 2–4；(12)–(14)、III-A | 单/多环框图、通用 Gpθ、RMS 旋转阵 | 查端口信号与 L/R 忽略推导 |
| [pdf:p4] | Fig. 5–9；III-A/B | dq 相对角矢量图；PSC/VSM/FAC 及单环 PI | 核同步环传函与双域角定义 |
| [pdf:p5] | Fig. 10–13；III-C/D、IV-A | 多环 PI、id 优先圆限流与 FFRT 逻辑 | 查 freeze 与限流逻辑 |
| [pdf:p6] | Fig. 14–18；IV-A/B | Simscape RMS/EMT 源、同步环、平均逆变器 | 复现模块接线与 d0Conv |
| [pdf:p7] | Fig. 19–22；IV-B、Sec. V | EMT 开关桥臂、Park、测试网与初始化法 | 查 Initial Targets 与测试网 |
| [pdf:p8] | Table I、Fig. 23；V-A/B | 全量参数表（文本层丢失）；阶跃 6 子图 | 查参数原值与阶跃对比 |
| [pdf:p9] | Fig. 24–25；V-B/C/D | 频率暂态与相角跳变各 6 子图 | 查 PSC 跳变分离与 VSM 振荡 |
| [pdf:p10] | Fig. 26、Table II、Fig. 27–28 | 短路 6 子图、结论表（文本层丢失）、两区域切机 | 查 Table II 与强网短路振荡 |
| [pdf:p11] | Fig. 29；Sec. VI–VII、Ref [1]–[5] | 两区域短路四节点电压/频率波形与总结 | 查多机 RMS 漏捕振荡波形 |
| [pdf:p12] | References [6]–[31] | 参考文献（CIGRE TB 881 [11]、会议版 [14]、[27]、[30][31]） | 溯源控制与两区域基准网 |
