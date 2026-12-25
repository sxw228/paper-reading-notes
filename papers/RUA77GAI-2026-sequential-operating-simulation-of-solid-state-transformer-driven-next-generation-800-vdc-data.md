# Sequential Operating Simulation of Solid State Transformer-Driven Next-Generation 800 VDC Data Center

**作者**：Jian Xu, Xinxiong Jiang, Yi Bao, Yuchen Zheng, Xuhui Chen, Qiang Xu, Siyang Liao, Deping Ke, Xiaoqi Gao
**出处**：arXiv 预印本（arXiv:2601.16502v2 [eess.SY]）
**年份**：2026
**DOI**：10.48550/arxiv.2601.16502
**Zotero key**：RUA77GAI
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：AI 负荷高密度快变下，传统双变换 UPS 经工频变与多级 AC–DC–AC，损耗高、轻载低效、动态慢；既有 SST/800 VDC 资料缺可落地控制参数与长时序验证 [pdf:p1–p2 Abstract, Sec. I]。
- **方法机制**：提出 10 kV MVAC→800 V LVDC 模块化级联 SST 架构（双路 10 kV 经 VCB 接 CHB 三相 H 桥 AC/DC + 并联 DAB DC/DC，经 SSCB 接 800 V 母线及计算/冷却、PV、ESS）[pdf:p3–p4 Fig. 1–3]。单线在 RTDS 建模（高频 DC-DC 入 Substep small-dt）[pdf:p4 Sec. III] 与 [pdf:p6 Sec. IV-A]：AC/DC 用 rtds_ss_UCM_LEV2（Modulation Waveform），标幺高层含 50 Hz PLL、ABC->DQ0（G=1,T=0.01 s）、外环 PI（IqRef=0，限幅 0–IdMax）与 dq 解耦内环，底层各全桥独立 PI 均压 [pdf:p4 Sec. III-A, Fig. 4–5]；DAB 用两电平 SPS 方波与 rtds_ss_UCM_DAB_SC（Internal 脉冲替 rtds_ss_phsftpwm_fpword 抑偏置），单环 PI 输出 PhShift [pdf:p4–p5 Sec. III-B, Fig. 7]。用江苏太仓 30 天负荷对比 SST 与 UPS（日/月 AIDC 与等电量 IDC），扫频 DAB 电容 30–60 µF [pdf:p2 Sec. I] 与 [pdf:p6–p11 Sec. IV-C–D]。
- **精确边界**：已验证为 RTDS 纯数字单线仿真（额定 2.25 MW，实测约 0.34–0.43 MW）[pdf:p6–p8 Table I, Fig. 9, Fig. 12]。前置条件：IqRef=0、两电平 SPS、电感全由变漏感提供、k1=k2=1 [pdf:p4–p5 Sec. III-A–B]；**PV 与 ESS 未纳入仿真**（稳态顺序运行不考暂态）[pdf:p5–p6 Sec. III-C]。未报告步长/small-dt、板卡、CHB 模块数、PI 增益、Δt、IDC 缩放因子、负荷拆分系数及交流电压 THD 值（虽有定义）[pdf:p2–p7 Sec. I–IV]；无实物/CHIL，暂态保护与非 2N 冗余留作未来工作 [pdf:p11 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：负荷与冷却 P_IT=P_base+αU(t)（P_base≈40–50% 额定）、τdQ_cool/dt+Q_cool=k1P_IT [pdf:p3 Eq. (1)–(2)]；DAB P_DAB=[VinVout ntr/(2πfsw LDAB)]φ(1-|φ|/π)（LDAB=LAux+Llk，ntr=Vtr1/Vtr2），结合 P_DAB<Str、LDAB=Llk、Vin=k1Vtr1、Vout=k2Vtr2、Xlk=2πfsw Llk=Xtr Vtr1^2/Str 得 Xlk>k1k2φ(1-|φ|/π)，k1=k2=1 写 Xtr>φ(1-|φ|/π) [pdf:p5 Eq. (3)–(8), Fig. 6]；ESS dSOC/dt=-(εchPch-Pdis/εdis)/Erated [pdf:p5 Eq. (9)]；电压统计 σU=sqrt(Σ(ui-Uavg)^2/N)、δU%=(Uavg-Uref)/Uref×100%（Uref=0.8 kV）、within1/2（±1%/±2%）、Krpp=(Umax-Umin)/Uavg、Krrms=u_ac,rms/Uavg [pdf:p6–p7 Eq. (10)–(18)]。
- **配置与对照**：RTDS（Substep small-dt），AI 负荷以动态阻抗等效接 800 VDC；对照 UPS（Fig. 8：Grid->Step-down->AC/DC->DC/AC->AC Load）；典型日标 Down-ramp 23.2%、Up-ramp 24.4% [pdf:p2 Sec. I] 与 [pdf:p6–p7 Sec. IV-A–C, Fig. 8–9]。

**表 2-1：系统参数（Table I，未按级分组）** [pdf:p6 Table I]
|No.参数|值|No.参数|值|No.参数|值|No.参数|值|
|---|---|---|---|---|---|---|---|
|1.基频|50Hz|5.网侧Vll|10.0kV|9.DAB Str|0.75MW|13.输入C|2000µF|
|2.全桥fsw|200Hz|6.电容V|1.5kV|10.原边V|1.5kV|14.输出DC|0.8kV|
|3.全桥Cout|2700µF|7.输出P|2.25MW|11.副边V|1.5kV|15.输出C|50µF|
|4.滤波L|0.015H|8.fsw|1000Hz|12.漏感|0.376pu|16.负载R|1Ω|

**表 2-2：SST 800 VDC 电压统计（T-II/IV/V；电压与 σU 原表未标单位，对应 kV）** [pdf:p7 Table II] 与 [pdf:p9 Table IV–V]
|指标|日 AIDC(T-II)|月 AIDC(T-IV/V)|月 IDC(T-V)|
|---|---:|---:|---:|
|Uavg/Umin/Umax|0.80040/0.79285/0.81479|0.80042/0.79264/0.81480|0.79997/0.79160/0.81166|
|σU / δU%|0.00726 / 0.05010%|0.00738 / 0.04525%|0.00650 / -0.00422%|
|Krpp / Krrms|0.02741 / 0.00907|0.05337 / 0.02766|0.0251 / 0.00810|
|within1/within2|80% / 100%|80% / 100%|79.99% / 100.0%|

**表 2-3：月尺度 SST vs UPS 能效损耗与电容扫频** [pdf:p8–p11 Table III, Sec. IV-C–D, Fig. 20]
|项目|SST|UPS|差值/结论|
|---|---|---|---|
|月均损耗率(AIDC,T-III)|1.924%|9.553%|差 7.629%；少取能约 8.5%|
|月总用电(AIDC/IDC)|原表未单列|原表未单列|AIDC 省 26.36 MWh(9.0%)；IDC 省 20.90 MWh(7.27%)|
|瞬时损耗率(IV-D-1)|约 2%|约 7%–13%|SST 损耗低且对波动不敏感|
|DAB 电容(30–60µF)|7点(5µF步)|—|30→55 µF 纹波急降饱和，50–60 µF 宽谷；选 55 µF|

- **原稿口径微差**：① I–II、IV-C-1 提 PV/ESS 及储能缓冲 [pdf:p2 Sec. I] 与 [pdf:p7 Sec. IV-C-1]，III-C 明示稳态仿真未含 PV/ESS [pdf:p5–p6 Sec. III-C]；② Fig. 8 仅电网→降压→整流→逆变，正文含前置逆变与升压变 [pdf:p6 Sec. IV-B, Fig. 8]；③ Eq.(6) 分有名 Xlk 与标幺 Xtr，Eq.(7) 写 Xlk、Eq.(8) 换 Xtr，Eq.(9) 右端负号 [pdf:p5 Eq. (6)–(9)]；④ AIDC 节能率分写 8.5% 与 9.0%(26.36 MWh)，Fig. 16 题写总用电而纵轴印 Monthly Average Power Loss(%) [pdf:p8–p9 Sec. IV-C–D, Fig. 16]；⑤ 正文称月较日纹波增 <10%，表 II→IV 中 Krpp 为 0.02741→0.05337、Krrms 为 0.00907→0.02766 [pdf:p7–p9 Table II, IV]；⑥ Fig. 13/17 同名，Fig. 18/19 题写 Power Error 而横轴印 Power Loss Ratio(%) [pdf:p8 Fig. 13] 与 [pdf:p10 Fig. 17–19]；IV-D-2 称 30–60 µF 损耗恒定、0.1–3 Hz，而 Fig. 20(b) 30–45 µF 下降、Fig. 20(c) 印 0-3.0 Hz [pdf:p10–p11 Fig. 20]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|内容|直看场景|
|---|---|---|---|
|[pdf:p1]|Title,Abs,Sec.I|题名、作者脚注、arXiv 印、摘要、UPS 局限|署名与版本|
|[pdf:p2]|Sec.I(续)|HVDC/Panama/SST 对比、缺口、贡献|太仓数据与边界|
|[pdf:p3]|Sec.II,Fig.1–2,Eq.1–2|800 VDC 架构、CHB+DAB 电路、负荷式|进线与主拓扑|
|[pdf:p4]|Fig.3–5,Sec.III-A–B|PV/ESS 示意、PLL/dq、AC/DC 双环图|RTDS 控制流|
|[pdf:p5]|Sec.III-B–C,Fig.6–7,Eq.3–9|DAB 等效电路、漏感式、DAB 控制、SOC|脉冲与公式|
|[pdf:p6]|Sec.IV-A–C,T-I,Fig.8,Eq.10–14|PV/ESS 说明、16 项参数、UPS 图、统计式|T-I 与 Fig.8|
|[pdf:p7]|Eq.15–18,Fig.9–11,T-II|纹波式、日负荷/电压/损耗曲线、日表|爬坡与电压带|
|[pdf:p8]|Sec.IV-C-2,Fig.12–14,T-III|月负荷、AIDC 功率/损耗、损耗表、频谱|月曲线与谱峰|
|[pdf:p9]|Sec.IV-D-1,T-IV–V,Fig.15–16|月表、IDC 负荷、四工况柱图、对比表|T-IV/V、Fig.16|
|[pdf:p10]|Sec.IV-D-1–2,Fig.17–19|IDC 功率/损耗曲线、双轴损耗直方图|双轴密度与横轴|
|[pdf:p11]|Fig.20,Sec.V,Ref.1–23|30–60 µF 三联图、结论、文献 1–23|拐点与 55 µF|
|[pdf:p12]|Ref.24–32|参考文献 24–32|冷却与 DAB 文献|
