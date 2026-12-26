# A Multiport Power Electronic Transformer With MVDC Integration Interface for Multiple DC Units

**作者**：Xiaoquan Zhu, Jintao Hou, and Bo Zhang
**出处**：IEEE Transactions on Industrial Electronics, vol. 71, no. 9, pp. 10704–10715, Sep. 2024
**年份**：2024
**DOI**：10.1109/tie.2023.3331147
**Zotero key**：QE8CSJG9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统直流配电网采用输入串联输出并联（ISOP）直流电力电子变压器（DCPET）互联中压（MVDC）与低压（LVDC）母线，光伏（PV）、储能与直流负荷仍需额外低压 DC–DC 变换器接入 LVDC，增加开关数、损耗与成本 [pdf:p1–p2 Sec. I]。现有输入独立输出串联（IIOS）方案多仅面向分布式 PV 汇集，输入功率差异易致子模块（SM）输出电压不均；离网时 PV 与储能还需切换控制策略以稳压 [pdf:p2 Sec. I]。

### 方法机制
1. **IIOS 多端口拓扑**：各 SM 由一、二次侧电压型半桥（$S_{1,k}, S_{2,k}$ 配 $C_{1,k}, C_{2,k}$；$S_{3,k}, S_{4,k}$ 配 $C_{3,k}, C_{4,k}$）及高频隔离变压器（变比 $1:n_k$，漏感 $L_{\text{SM},k}$）组成，实现多直流单元至 MVDC 的单级隔离接入 [pdf:p2–p3 Sec. II-A]。
2. **多绕组耦合电感（MWCI）均压**：复用各 SM 二次侧半桥，在开关中点与电容中点间接入 $N$ 绕组共磁芯耦合电感（匝比 $1:1:\cdots:1$），除 SM#1 外各绕组串接 $L_{r,k}, C_{r,k}$ 构成隔离串联谐振双有源半桥（ISR-DAHB）[pdf:p2–p3 Sec. II-A]。端口压差驱动谐振支路在共磁芯内直传不平衡功率，无需新增开关管 [pdf:p2–p3 Sec. II-B] [pdf:p5 Sec. II-C]。
3. **移相调制与全开关 ZVS**：各开关 50% 占空比互补导通，调 $S_{1,k}$ 与 $S_{3,k}$ 移相比 $d_{\text{SM},k}\in[-0.5,0.5]$ 控双向功率 [pdf:p3 Sec. II-B] [pdf:p5 Sec. II-C]。单周期分 6 模态，换流时 $i_{r,k}\approx 0$ 且 $i_{L\text{SM},k}$ 续流体二极管，实现全开关 ZVS-ON [pdf:p3–p5 Sec. II-B]。
4. **分端口控制与六态切换**：SM#1 接 LVDC 采恒输出电压（COV，参考 $V_{\text{bus}}/N$），SM#2（PV）采 MPPT，SM#3（储能）采恒输入电流（CIC），SM#4（负荷）采恒负荷电压（CLV）[pdf:p6 Sec. II-D–II-E]。支持仅 LVDC、仅 MVDC 及双母线共存，含 State A–F 六态；离网时由 SM#1 经 LVDC 平衡功率，其余 SM 控制不变 [pdf:p2 Sec. I] [pdf:p6–p7 Sec. II-E]。

### 精确边界条件
- **已验证范围**：① 8-SM 理论效率对比（单 SM 额定 $P_r=24\text{ kW}$，$P_{1\text{–}4}:P_{5\text{–}8}$ 为 $P_r:0.2P_r$ 至 $P_r:0.9P_r$）[pdf:p8 Sec. II-F]；② 4-SM MATLAB/Simulink 仿真（步长 100 ns，输入 375 V，单 SM 输出 750 V，MVDC 3000 V），验 B→A→A、E→D→A、C→F→A 三组动态切换 [pdf:p8–p10 Sec. III-A]；③ 4-SM 缩比样机（输入 48 V，单 SM 96 V，MVDC 384 V，TMS320F28335 控制），验稳态谐振/漏感波形与上述三组切换 [pdf:p10–p11 Sec. III-B]。
- **显式前置条件**：① 推导假设稳态、理想开关、$V_{o,k}=V_{\text{in},k}/n_k$ 及基波近似 [pdf:p3 Sec. II-B] [pdf:p5 Sec. II-C]；② 均压紧耦合依赖极小谐振等效电阻 $R_r$ [pdf:p5–p6 Sec. II-C]；③ 离网需保留 SM#1 接 LVDC 担功率平衡 [pdf:p2 Sec. I]；④ 缩比实验以 48 V 直流源替 PV（MPPT 简化为恒流）、384 V 恒压源替 MVDC、电子负荷与电阻 $R_g$ 替实际负荷与网侧吸收 [pdf:p10 Sec. III-B]。
- **本文未涵盖或未报告**：未报样机实测效率曲线与损耗分解；未报 MWCI 磁芯型号、寄生漏感及高频绝缘耐压设计；未作直流短路故障穿越实验、热设计及高压全功率样机验证 [pdf:p8–p11 Sec. III]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **稳态电容均压与 SM 功率**：$V_{c1,k}=V_{c2,k}=V_{\text{in},k}/2$，$V_{c3,k}=V_{c4,k}=V_{o,k}/2$ [pdf:p3 Eq. (1)]；$P_{\text{SM},k}=\frac{V_{\text{in},k}^2 d_{\text{SM},k}}{4n_k f_s L_{\text{SM},k}}(1-|d_{\text{SM},k}|)$（原式按 $d_{\text{SM},k}\ge 0$ 与 $<0$ 分段给出）[pdf:p5 Eq. (17)]。
- **MWCI 谐振均压关系**（$R_r$ 为折算至首端口等效电阻，$\omega_s=2\pi f_s$）[pdf:p5 Eq. (20)–(23)]：
  $$i_{r,k}(t)=\frac{2(V_{o,k}-V_{o,1})}{\pi R_r}\sin(\omega_s t),\quad P_{\text{SR},k}\approx\frac{2V_{o,k}}{\pi^2 R_r}(V_{o,1}-V_{o,k}),\quad V_{o,k}=\frac{V_{o,1}+\sqrt{V_{o,1}^2+2\pi^2 R_r P_{\text{SR},k}}}{2}$$
- **损耗与效率模型**：$P_{\text{SW}}=\frac{1}{2}I_{\text{DS}}V_{\text{DS}}t_{\text{OFF}}f_s+\frac{1}{2}C_{\text{oss}}V_{\text{DS}}^2 f_s$，$P_{\text{CON}}=V_{\text{RMS}}^2 R_{\text{ON}}$（原稿笔误，按上下文指电流有效值 $I_{\text{RMS}}$）[pdf:p7 Eq. (24)]；Eq. (33) 汇总开关、电感、电容与变压器损耗求 $\eta$（原式分子误将 $1-$ 置于分子内）[pdf:p8 Eq. (33)]。
- **平台配置**：8-SM 理论对比选用 STY145N65M5（一次侧）与 C2M0045170D（网侧），基线为 [17] 与 [18] [pdf:p8 Sec. II-F]。4-SM 缩比样机含 Chroma 62180H-1800S / 62150H-600S 直流源、电池、电子负荷 Chroma 63202、DSP TMS320F28335、接触器 $T_1$、电阻 $R_g$ 及 $39\times 39\text{ mm}$ 高频变压器 [pdf:p9 Fig. 11] [pdf:p10 Sec. III-B]。

### 核心量化表

**表 A：4-SM 仿真与实验参数（核自 Table II 原图）** [pdf:p8 Table II]

| 类别 | 参数项 | 仿真 | 实验 |
|---|---|---|---|
| PV / 源 | 单组件 $P_{\max}$ / $V_{\text{oc}}$ / $V_{\text{mpp}}$ / $I_{\text{mpp}}$ | 213.15 W / 36.3 V / 29 V / 7.35 A | — |
| PV / 源 | 串×并 / 额定电压 / 额定功率 | 13×8 / 375 V / 24.4 kW | — / 48 V / 336 W |
| 电池 | 截止 / 满充电压 / 容量 / 响应时间 | 261 V / 406 V / 40 Ah / 30 s | — / 50 V / 16 Ah / — |
| 负荷 | 电阻 / 额定电压 / 额定功率 | 10 Ω / 375 V / 18.75 kW | 12 Ω, 8 Ω / 48 V / 288 W |
| SM / MWCI | $f_s$ / $L_{\text{SM}}$ / 变压器变比；MWCI 匝比 / $L_r$ / $C_r$ | 50 kHz / 2.7 μH / 1:2；1:1:1:1 / 2 μH / 5 μF | 20 kHz / 3 μH / 1:2；1:1:1:1 / 6.5 μH / 10 μF |

**表 B：8-SM 额定效率对比（核自 Fig. 9，$P_r=24\text{ kW}$）** [pdf:p8 Fig. 9]

| $P_{1\text{–}4}:P_{5\text{–}8}$ | 1:0.2 | 1:0.3 | 1:0.4 | 1:0.5 | 1:0.6 | 1:0.7 | 1:0.8 | 1:0.9 |
|---|---|---|---|---|---|---|---|---|
| 文献 [17] | 91% | 91.34% | 92.2% | 92.9% | 93.4% | 93.9% | 94.2% | 94.5% |
| 文献 [18] | 91.9% | 92.7% | 93.3% | 93.8% | 93.9% | 94.3% | 94.7% | 95% |
| 本文 MDCPET | 92% | 92.72% | 93% | 93.6% | 93.8% | 94% | 94.1% | 94% |

**表 C：应力对比与仿真/实验关键观测** [pdf:p7 Table I] [pdf:p9–p11 Sec. III]

| 维度 | 核心量化事实 | 定位 |
|---|---|---|
| 开关应力 | 一次侧 $V_S=V_{\text{in},k}$，$I_{\text{peak}}=\frac{4NP_{\text{in},k}}{(1-d_{\text{SM},k})V_g}$、$I_{\text{RMS}}=\frac{2\sqrt{2}NP_{\text{in},k}}{(1-d_{\text{SM},k})V_g}$（约为 [17] [18] 两倍但开关减半）；二次侧 $V_S=V_g/N$，$I_{\text{peak}}\approx\frac{2NP_{\text{in},k}}{V_g}$ 且无平衡电感 $L_{B,k}$ | [pdf:p6–p7 Table I] |
| 仿真动态 | 稳态 $v_{\text{in}}=375\text{ V}$、$v_{o}=750\text{ V}$、$v_{\text{bus}}=3000\text{ V}$；B→A→A 单 SM 波动 7.2–8.3 V（$i_{\text{bus}}$: 0.2→6.6→5 A）；E→D→A 单 SM 10 V、$v_{\text{bus}}$ 40 V（$i_{\text{bus}}$: 0→5.4 A）；C→F→A 单 SM 4.8–6.6 V（$i_{\text{bus}}$: -0.2→2.35→5.33 A） | [pdf:p9–p10 Fig. 10] |
| 实验动态 | 稳态 $v_{\text{in}}=48\text{ V}$、$v_{o}=96\text{ V}$、$v_{\text{bus}}=384\text{ V}$；B→A→A $i_{\text{bus}}$ 实测 0.4→0.6→0.25 A（B 态无损估算 0.6 A）；E→D→A $i_{\text{in1}}$ 2.7→1.8→4.8 A、$i_{\text{bus}}$ 0→0.5 A；C→F→A $i_{\text{bus}}$ 实测 0.05→0.1→0.75 A（C 态无损估算 0.28 A） | [pdf:p10–p11 Fig. 13] |

*原稿微差注记*：① p9 正文称 Fig. 10(a) 负荷突增在 $t=0.3\text{ s}$，图横轴标在 $t=0.2\text{ s}$ [pdf:p9 Fig. 10]；② p6 State B 误写 `CIV`，实为 `CIC` [pdf:p6 Sec. II-E]；③ p8 效率正文误引 Fig. 4，实指 Fig. 9 [pdf:p8 Sec. II-F]；④ p4 Fig. 4(f) 误标 Mode 5，正文 p5 为 Mode 6 [pdf:p4–p5]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产与章节 | 页面核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I, Fig. 1 | 题名、作者、摘要及传统 DCPET 配电网结构图 Fig. 1 | 核刊期、DOI 与传统 ISOP 痛点 |
| [pdf:p2] | Sec. I–II-A, Fig. 2 | MDCPET 配电网架构 Fig. 2(a) 与 IIOS+MWCI 主拓扑 Fig. 2(b) | 核主电路与 MWCI 绕组接法 |
| [pdf:p3] | Sec. II-A–B, Fig. 3, Eq. (1)–(5) | 开关/漏感/谐振关键波形 Fig. 3(a)、正负半周等效电路 Fig. 3(b)–(c) | 查 ZVS 时序与 Mode 1 方程 |
| [pdf:p4] | Sec. II-B, Fig. 4, Eq. (6)–(13) | 六模态等效电路 Fig. 4(a)–(f) 及 Mode 2–5 推导 | 核电流回路（含 Fig. 4(f) 笔误） |
| [pdf:p5] | Sec. II-B–C, Fig. 5–6, Eq. (14)–(23) | $P_{\text{SM}}$–$d_{\text{SM}}$ 曲线 Fig. 5、$V_{o,1}/V_{o,k}$–$P_{\text{out}}$–$R_r$ 曲线 Fig. 6 | 核 $d_{\text{SM}}$ 范围与 $R_r$ 均压特性 |
| [pdf:p6] | Sec. II-D–F, Fig. 7 | 四端口控制框图 Fig. 7(a)–(d) 及 State A–F 功率流文字定义 | 核闭环结构与六态功率平衡 |
| [pdf:p7] | Sec. II-F, Fig. 8, Table I, Eq. (24)–(28) | 六态切换图 Fig. 8、三拓扑应力对比表 Table I（图片表）与损耗式 | 核 Table I 原图与开关电流推导 |
| [pdf:p8] | Sec. II-F–III-A, Fig. 9, Table II, Eq. (29)–(33) | 8-SM 效率对比 Fig. 9、仿真/实验参数 Table II（图片表）与 Eq. (33) | 核 Table II 原图与 Fig. 9 数值 |
| [pdf:p9] | Sec. III-A–B, Fig. 10–12 | 仿真波形 Fig. 10(a)–(c)、样机/变压器实物 Fig. 11、稳态实测 Fig. 12 | 查仿真波动、高频实拍与时刻标值 |
| [pdf:p10] | Sec. III-A–B, Fig. 13 | 三组动态工况示波器实拍 Fig. 13(a)–(c) 及实验替代条件说明 | 核实测波形标值与硬件平台清单 |
| [pdf:p11] | Sec. III-B, Sec. IV, Ref. [1]–[14] | Fig. 13 逐工况功率核算、结论与前 14 条参考文献 | 核实验理论与实测电流功率差值 |
| [pdf:p12] | Ref. [15]–[18], Biographies | 后 4 条参考文献（含对比基线 [17] [18]）及作者简介 | 核基线文献出处与作者背景 |
