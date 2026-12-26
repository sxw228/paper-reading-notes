# Modeling Method for DFIG-Based Wind Farm in High-Efficiency Real-Time Electromagnetic Transient (EMT) Simulations

**作者**：Yifan Liu, Jianzhong Xu, Yiyang Zhu, Zhaoxuan Tian, Chengyong Zhao, Gen Li
**出处**：IEEE Transactions on Power Electronics, vol. 40, no. 9, pp. 13632–13642
**年份**：2025
**DOI**：10.1109/TPEL.2025.3567136
**Zotero key**：5WB6J2JA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模 DFIG 风电场 EMT 实时仿真因节点多、开关频繁引发“维数灾”[pdf:p1–p2 Sec. I]。聚合等值丢失场站内部风机与馈线信息；TL 受线长限制、MATE 顺序求解低效、LIM 增设电感/电容改变动态并限步长；直接 NFSS 在内部节点多时仍受高阶求逆制约[pdf:p2 Sec. I]。

### 方法机制
1. **DFIG 延迟解耦**：dq0 隐式欧拉离散并将速度电动势取历史值 $e(t-Δt)$，Park 逆变换回 abc 系得 $I=GU+J$；令 $G_1=0,G_2=G$ 将电压滞后一拍，构造 7 节点纯受控电流源电路，解耦定转子与三相同时保留信号耦合[pdf:p2–p3 Sec. II-A]。
2. **整机四分区（24→3 外接节点）**：含绕组电阻 $R$ 的 T 型变压器隐式欧拉离散后留对角块、延迟非对角块以解耦原副边[pdf:p3–p4 Sec. II-B]；变流器用开关函数模型并借直流大电容与平波电抗器滞后 $V_{dc},I_i$ 解耦交直流；RC 滤波器离散电容[pdf:p2 Sec. II]。整机拆为机侧、直流侧、网侧三独立子网及变压器原边 3 相外接端[pdf:p4–p5 Sec. II-C]。
3. **耦合 π 线与 M-NFSS**：短线用耦合 $[R],[L]$ 梯形法离散，因延迟解耦无法拆首末端故不解耦[pdf:p4 Sec. III-A]。$m$ 台风机与 $m$ 条线的馈线串由 M-NFSS（“多次低阶”替“一次高阶”）分 $m$ 步对 7 节点块做 3 阶求逆，化为 4 节点诺顿等值 EMm，外网解出后回代还原全部内部电压[pdf:p4–p5 Sec. III-B]。

### 精确边界条件
- **已验证范围**：RTDS NovaCor Cbuilder 验证：①EM1 与网侧 RCP 硬件在环（HIL）在 6–16 m/s 变风速与 220 kV 0.1 s 单相接地故障对标 DM/AVM[pdf:p6–p8 Sec. IV-A]；②EM3 在 35 kV 三相短路与 1–100/1000–2000 Hz 扫频对标 DM[pdf:p7–p8 Sec. IV-A]；③单核 2.17–10 μs 无短线风机容量测试[pdf:p8–p9 Sec. IV-B]；④4 台 NovaCor 250 MW 场站（$n=4,m=5$，EM5）短路与振荡传播演示[pdf:p9 Sec. IV-C]。
- **显式前置条件**：依赖直流大电容、平波电抗器与一步延迟近似[pdf:p2–p4 Sec. II]；测试中风机与线路参数相同，采用 RTDS 传统矢量控制与 PWM[pdf:p6 Sec. IV]；开关函数与 AVM 忽略高频开关谐波，器件级仿真仍须用 DM[pdf:p7 Sec. IV-A2]；EMm 效率更高但降低拓扑修改灵活性[pdf:p10 Sec. IV-D]。
- **本文未涵盖或未报告**：精度/HIL 及 250 MW 测试步长、RCP 型号、单台 NovaCor 核数、250 MW 组数 $k$ 显式值、250 MW 与 DM 定量误差、开关函数方程及步长稳定判据原文未报告[pdf:p6–p9 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **DFIG**[pdf:p3 Eq. (8)–(12)]：$L(I(t)-I(t-Δt))=Δt(U(t)-RI(t)-e(t))$，取 $e(t-Δt)$ 经 $P_1(φ),P_2(φ-θ_r)$ 变换后令 $G_1=0,G_2=G$，得 $I_{abc}(t)=GU_{abc}(t-Δt)+I_{hist}(t-Δt)$。
- **变压器**[pdf:p4 Eq. (13)–(15)]：隐式欧拉离散得 $I=G_TU+J_T$，分裂 $G_1=\text{diag}(G_{11},G_{22})$、$G_2=[0,G_{12};G_{21},0]$，原副边经 $G_{T12}u_{T2}(t-Δt)$、$G_{T21}u_{T1}(t-Δt)$ 耦合。
- **π 线与 M-NFSS**[pdf:p4–p5 Eq. (16)–(22)]：$i(t)=G[u_{tr}(t)-u_{re}(t)]+J$，$G=([R]+\frac{2}{Δt}[L])^{-1}$；M-NFSS 每步 3 阶消元 $I_{EX}=G_{EQ}U_{EX}+J_{EQ}$（$G_{EQ}=A-BC^{-1}B^T$，$J_{EQ}=BC^{-1}J_{IN}-J_{EX}$），回代 $U_{IN}=Y_{22}^{-1}(J_{IN}-Y_{21}U_{EX})$。

### 实验配置
RTDS NovaCor + Cbuilder；HIL 由 RCP 发网侧触发脉冲，经 GTAI/GTAO 与光纤连 RTDS，网线接 Host PC #2/#1[pdf:p6 Fig. 9]。参数[pdf:p6 Table I]：DFIG 2.5 MVA/0.69 kV/50 Hz，$R_s=0.01$、$R_r=0.006$、$L_{ls}=0.102$、$L_{lr}=0.08596$、$L_m=4.348$ p.u.，$n=2.6377$，$J=1.5$；变流器 $f_s=2000$ Hz，$C=20000$ μF，$L_g=0.3$ mH，$L_m=0.12$ mH；滤波 $C_f=250$ μF，$R_f=0.35$ Ω；0.69/35 kV 变 2.5 MVA，$2R=0.001$、$L_1+L_2=0.1$ p.u.；线路 $R_p=0.07$、$R_z=0.19$、$C_p=0.07$、$C_z=0.02$ Ω，$L_p=L_z=0.00455$ MΩ。

### 核心量化表

**单核风机数（NovaCor，无短线，$n=k=1$）[pdf:p8 Table II]**

|步长|DM|AVM|EM1|相对 DM 占比/倍数|
|---|:-:|:-:|:-:|:-:|
|2.17 μs|1|1|2|50.0% / 2.0×|
|3.33 μs|2|2|3|66.7% / 1.5×|
|4.17 μs|2|3|3|66.7% / 1.5×|
|5.56 μs|3|3|5|60.0% / 1.67×|
|10 μs|3|3|9|33.3% / 3.0×|

**精度、扫频与规模验证指标[pdf:p6–p9 Sec. IV]**

|工况|配置|基准|量化结果|依据|
|---|---|---|---|---|
|变风速（12→6→16→12 m/s）|EM1/HIL|DM/AVM|EM1 平均误差 <1%；AVM 丢稳态 $U_{dc}/T_e$ 脉动|[pdf:p7 Fig. 11]|
|220 kV 单相接地（0.1 s）|EM1/HIL|DM/AVM|EM1/HIL <3% 优于 AVM；出口高频谐波未全留|[pdf:p8 Fig. 12]|
|35 kV 三相短路（Fault2）|EM3（$m=3$）|DM|场站 P/Q 平均相对误差 <3.6%（单核 DM 限 3 台）|[pdf:p8 Fig. 13]|
|扫频（1–100/1000–2000 Hz）|EM3（1/2 Hz）|DM|整体 <3%；25–27 Hz 幅值差 15%（26 Hz 3.047 vs −3.03 rad）|[pdf:p8 Fig. 14]|
|250 MW 故障与振荡|EM5（4 台，$n=4,m=5$）|无 DM|WT1 改 $K_p$ 0.1→100 于 1 s 起振、4 s 加剧并传播|[pdf:p9 Fig. 15–16]|

**六类方法定性对比（满分 5★）[pdf:p9 Table III]**

|指标|DM|AVM|NFSS|EM1|聚合|EMm|
|---|:-:|:-:|:-:|:-:|:-:|:-:|
|系统/站内/机内精度|5/5/5★|5/5/3★|5/5/4★|5/5/4★|4/1/0★|5/5/4★|
|效率/场景|0★ 器件|1★ 小站|2★ 大站精细|3★ 大站精细|5★ 超大/多站|4★ 大站精细|

- **原稿注记**：①Table I 线路栏 $L_p/L_z$ 配 capacitive reactance (MΩ)、$C_p/C_z$ 配 inductive reactance (Ω)，$L_m$ 复用励磁与机侧滤波[pdf:p6 Table I]；②EM1 在 Fig. 8 指含 Line1 四节点等值，在 IV 节指无短线单机等值[pdf:p5 Fig. 8]、[pdf:p6 Sec. IV]；③式 (4) 印作 $nI_{abcr}=I'_{abcr}$，式 (9)(11) 未显写 $-ΔtR$ 与 $Δt$[pdf:p3 Eq. (4)–(11)]；④Table III 标题仅列 AVM/EM1/EMm，表体实含 6 列[pdf:p9 Table III]；⑤IV-C 并列“hundreds of WTs”、250 MW/2.5 MW（100 台）与 $n=4,m=5$，未单列 $k$[pdf:p9 Sec. IV-C]。

## 3. 视觉与证据地图（逐页回查索引）

|页|定位|展示内容|直看场景|
|:-:|---|---|---|
|1|[pdf:p1 题录/摘要]|原题、作者、TPEL 2025 Vol. 40 No. 9、33.3% 摘要|核对元数据与宣称|
|2|[pdf:p2 Fig. 1/式(1)–(3)]|DFIG 拓扑、贡献、变流器解耦与 abc 方程|核对 24→3 节点口径|
|3|[pdf:p3 Fig. 2–3/式(4)–(12)]|DFIG 7 节点电路、变压器 T 电路与推导|核对 $G_1=0$ 与记号|
|4|[pdf:p4 Fig. 4/式(13)–(20)]|变压器解耦电路、耦合 π 线与 NFSS 消元|核对交叉项与 π 线|
|5|[pdf:p5 Fig. 5–8/式(21)–(22)]|整机四分区、π 线、馈线串、M-NFSS 流程|复现分区与 M-NFSS|
|6|[pdf:p6 Fig. 9–10/Table I]|RTDS+RCP 台照、拓扑 Fault1/2、图片表 Table I|必看原图核 Table I|
|7|[pdf:p7 Fig. 11/Sec. IV-A]|变风速 6 通道波形、故障与扫频正文|核对 AVM 纹波与 DM|
|8|[pdf:p8 Fig. 12–14/Table II]|单/三相故障、扫频曲线、图片表 Table II|必看原图核 Table II|
|9|[pdf:p9 Table III/Fig. 15–16]|图片表 Table III 星级、250 MW 短路/振荡|必看原图核 Table III|
|10|[pdf:p10 Sec. IV-D–V/Refs]|效率-灵活性权衡、结论与 33 条参考文献|核对结论与引文|
|11|[pdf:p11 作者简介]|Yifan Liu 等 6 位作者履历与方向|确认作者团队背景|
