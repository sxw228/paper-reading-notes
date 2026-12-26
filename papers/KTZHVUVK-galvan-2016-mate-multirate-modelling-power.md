# MATE Multirate Modelling of Power Electronic Converters with Mixed Integration Rules

**作者**：V. A. Galván, José R. Martí, Hermann W. Dommel, J. A. Gutiérrez-Robles, José L. Naredo
**出处**：2016 Power Systems Computation Conference (PSCC)（据 DOI 标识，源 PDF 首页与页眉未印会议名称）
**年份**：2016
**DOI**：10.1109/pscc.2016.7540945
**Zotero key**：KTZHVUVK
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大型电力系统含多时间尺度动态（如快开关变流器与慢交流输电网），传统 EMTP 全网采用单一最小步长与单一积分规则，效率低且难兼顾精度与无振荡 [pdf:p1 Abstract, Sec. I]。全网用梯形法（TRA）在频繁开关下诱发数值振荡，临界阻尼调整（CDA）不再实用；全网用后向欧拉（BE）则须大幅缩小步长 [pdf:p5 Sec. V.A]。本文首次在多区域戴维南等值多速率框架（MATE-MR）中评估混合积分规则（慢交流侧 TRA、快变流器侧 BE）的精度、相移、收敛性与稳定性 [pdf:p1 Abstract, Sec. I]。

### 方法机制
1. **MATE 分区与单速率流程**：基于 Kron 分块与改进节点分析（MNA），按导纳矩阵稀疏性（可用参与矩阵校验）将网络经链接支路（本文取短路支路）分为独立子系统 [pdf:p1 Sec. I]、[pdf:p2 Sec. II, Sec. II.B, Fig. 1]。单速率（$M=1$）五步循环：① 用上步戴维南电压 $e_{\mathrm{Th}}$ 求链接电流 $i_{\mathrm{link}}$；② 注入 $i_{\mathrm{link}}$ 更新内部节点电压（与未分块 EMTP 等价）；③ 在当前步 $t$ 计算 $t+\Delta t$ 的历史源与外部源；④ 独立求各子系统 $t+\Delta t$ 的 $e_{\mathrm{Th}}$；⑤ 推进时间 $t \leftarrow t+\Delta t$ [pdf:p2 Sec. II]。
2. **多速率插值与抽取（MATE-MR）**：快步长 $\Delta t$、慢步长 $M\Delta t$ [pdf:p2 Sec. II]。先更新慢子系统可预先得到下一慢步 $e_{\mathrm{Th,slow}}$，快侧中间步仅需在两已知慢值间线性插值而无需外推，提升数值稳定性；慢侧每 $M$ 步从快侧抽取 $e_{\mathrm{Th,fast}}$（视 $M$ 与快侧暂态频率可能需防混叠滤波），插值/抽取仅作用于接口戴维南电压 [pdf:p2 Sec. II.A, Fig. 2]。
3. **二阶 RLC 积分规则评估与混合配置**：通过串联 RLC 振荡电路的 $s \to z$ 映射对比 BE、TRA、Gear 二阶（GE）的阻尼衰减与频率畸变 [pdf:p3–p4 Sec. IV]。据此在 HVDC 算例中令无连续开关的交流慢侧用 TRA、频繁换相的整流器快侧用 BE（更高细节可选 GE），免除 CDA [pdf:p5 Sec. V.A–V.B]。针对跨子系统串联电感，指出 BE-BE 与 TRA-BE 因 BE 引入相移易在链接节点诱发振荡，建议避免将串联电感跨置于不同步长子系统中 [pdf:p7 Sec. V.C]。

### 精确边界条件
- **已验证范围**：① 二阶串联 RLC 三组 $(\zeta, \Delta t)$ 频响与冲激响应 [pdf:p3–p4 Sec. IV]；② 315 kV/5000 MVA 交流网经 320 MVAR 滤波器、315/210 kV Yg-D 变压器与 6 脉波二极管整流器供阻性负载的简化 HVDC 系统，仿真 10 个 60 Hz 周波，含单速率（10/50 µs）及快侧固定 10 µs、慢侧 $M \in [1, 50]$ 多速率对比 [pdf:p4–p7 Sec. V, Table II, Fig. 5–Fig. 11]。
- **显式前置条件**：① 链接支路限定为短路支路 [pdf:p2 Sec. II]；② 阀用双值电阻（0.1 mΩ / 2 MΩ）与预计算电导矩阵查表法 [pdf:p4 Sec. V]；③ 步长依特征值分析或先验动态选定，避免串联电感跨步长分区 [pdf:p2 Sec. II.D]、[pdf:p7 Sec. V.C]。
- **本文未涵盖或未报告**：① 未测受控晶闸管/IGBT 触发控制（仅由二极管换相延迟预警 $M=50$ 可能导致误触发）[pdf:p6 Sec. V.C]；② 未开展并行或硬件实时仿真 [pdf:p7 Sec. V.C]；③ 未报告硬件平台、源码与绝对耗时（仅 Ref. [18] 列 Matlab 2015b，Fig. 11 仅给标幺相对耗时）[pdf:p7 Fig. 11, Ref. 18]；④ 未设计防混叠滤波器，未测非短路链接支路多速率情形 [pdf:p2 Sec. II, Sec. II.A]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与离散映射（含原稿印刷注记）
- **A-稳定积分规则（Table I）**[pdf:p3 Table I]：BE 为 $x_{k+1}=x_k+\Delta t\dot{x}_{k+1}$、$\dot{x}_{k+1}=(x_{k+1}-x_k)/\Delta t$；TRA 为 $x_{k+1}=x_k+\frac{\Delta t}{2}(\dot{x}_{k+1}+\dot{x}_k)$、$\dot{x}_{k+1}=2\frac{x_{k+1}-x_k}{\Delta t}-\dot{x}_k$；GE 为 $x_{k+1}=\frac{4}{3}x_k-\frac{1}{3}x_{k-1}+\frac{2}{3}\Delta t\dot{x}_{k+1}$，右列原稿印为 $\dot{x}_{k+1}=\frac{3}{2}x_{k+1}-\frac{2}{\Delta t}x_k+\frac{1}{2\Delta t}x_{k-1}$（原稿首项分母缺 $\Delta t$）。
- **RLC 传递函数与 $s \to z$ 映射**（$L=C=1, \omega_0=1\ \mathrm{rad/s}$）[pdf:p3 Eq. (1)–(5)]：
  $\zeta=\frac{R}{2}\sqrt{\frac{C}{L}}$，$H(s)=\frac{I(s)}{V_S(s)}=\frac{1}{s^2+Rs+1}$，$h(t)=c_1 e^{\lambda_1 t}+c_2 e^{\lambda_2 t}$（Eq. (3) 下文误引为 poles of (1)）；$s_{\mathrm{BE}}=\frac{1}{\Delta t}\frac{z-1}{z}$，$s_{\mathrm{TRA}}=\frac{2}{\Delta t}\frac{z-1}{z+1}$，$s_{\mathrm{GE}}=\frac{1}{\Delta t}\frac{3z^2-4z+z}{2z^2}$（原稿分子末项印作 $+z$ 而非 $+1$）。离散冲激响应 $h_{\mathrm{BE}}(k), h_{\mathrm{TRA}}(k)$ 含 2 阶极点、$h_{\mathrm{GE}}(k)$ 含 4 阶极点，与连续解对比时除以 $\Delta t$ [pdf:p3 Eq. (5)]。

### 实验配置与测试系统参数
- **HVDC 算例参数**（60 Hz，10 周波；慢侧含交流网+滤波器经 3 条短路链接接快侧变压器+整流器+直流负载）[pdf:p4–p5 Sec. V, Table II, Fig. 5]：交流 LLR 等值网（315 kV, 5000 MVA, 60 Hz, 串联 46.671 mH, 并联 12.41 Ω // 23.264 mH）；交流滤波器（共 320 MVAR：5 次 2.48 Ω/131.5 mH/2.14 µF/80 Mvar/$Q=100$，7 次 1.77 Ω/67.1 mH/2.14 µF/80 Mvar/$Q=100$，高通 225.6 Ω/27.2 mH/2.14 µF/80 Mvar/$Q=3$，电容组 2.14 µF）；变压器（600 MVA, 315/210 kV, Yg-D, $R=0.0030$ pu, $L=0.12$ pu）；6 脉波二极管（0.1 mΩ / 2 MΩ）；直流平波电感 0.5 H、电阻负载 1000 Ω。
- **基准与指标**：精度基准为单速率 TRA+CDA（10 µs），以直流电流归一化互相关最大值分暂态（0–20 ms）与稳态（140–160 ms）评价；耗时基准 1.0 pu 为单速率 TRA-BE [pdf:p5–p7 Sec. V.B–V.C, Fig. 8, Fig. 11]。

### 核心量化结果汇总表

| 测试场景 / 配置 | 慢/快步长（$M$） | 精度与波形表现 | 耗时 / 换相限制 | 证据位置 |
|---|---|---|---|---|
| RLC（$\zeta=0.01, \Delta t=0.1T_0$） | 单速率 | TRA 谐振幅值准但相位畸变、无数值阻尼；GE/BE 严重阻尼与相移 | — | [pdf:p3–p4 Sec. IV.C, Fig. 3a, 4a] |
| RLC（$\zeta=0.01, \Delta t=0.01T_0$） | 单速率（100 点/$T_0$） | TRA 与 GE 与连续解吻合良好；BE 仍显著衰减 | — | [pdf:p4 Sec. IV.C, Fig. 3b, 4b] |
| RLC（$\zeta=0.9, \Delta t=0.1T_0$） | 单速率 | TRA/GE 优于 BE；TRA 在 $\le 0.10$ pu（$f_{\mathrm{Ny}}/5$）与连续解重合 | — | [pdf:p4 Sec. IV.C, Fig. 3c, 4c] |
| HVDC 单速率（TRA+CDA / BE-BE / TRA-BE） | 10 / 10 µs（$M=1$） | 暂态与稳态直流电流无明显差异；TRA-BE 免 CDA | TRA-BE 记 1.0 pu 基准 | [pdf:p5 Sec. V.B, Fig. 6] |
| HVDC 单速率放大步长（TRA-BE vs. BE-BE） | 50 / 50 µs（$M=1$） | TRA-BE 无明显精度损失；BE-BE 暂态明显偏离 | 原文未报告绝对耗时 | [pdf:p5 Sec. V.B, Fig. 6] |
| HVDC 多速率 BE-BE | 40–300 / 10 µs（$M=4..30$） | $M=4$ 暂态即显著衰减，$M=30$ 几乎完全衰减；稳态接近基准；暂态互相关降至约 0.96 pu（见 Fig. 8） | 原文未单列 BE-BE 耗时 | [pdf:p6 Sec. V.C, Fig. 7–8] |
| HVDC 多速率 TRA-BE | 40–300 / 10 µs（$M=4..30$） | $M=4$ 无精度损失；$M=30$（0.3 ms）可复现暂态但有波形平移；全部 $M \in [1,30]$ 暂态与稳态互相关均 $>99\%$ | 相对耗时随 $M$ 增大显著下降（Fig. 11 曲线，未给表值） | [pdf:p6–p7 Sec. V.C, Fig. 7–8, 11] |
| HVDC 多速率 TRA-BE 极限相移 | 200, 500 / 10 µs（$M=20, 50$） | $M<20$ 换相差异可忽略；$M=50$（0.5 ms）交流源电流幅值准但相移明显，致二极管暂态换相延迟 | 可能导致受控阀误触发 | [pdf:p6 Sec. V.C, Fig. 9–10] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 章节与核心图表/公式资产 | 页面展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. I、Sec. II 开头 | 署名机构、MATE-MR 动机、Kron+MNA 思路与全文结构 | 核对署名与混合积分规则立论口径 |
| [pdf:p2] | Sec. II（步骤 1–5）、Sec. II.A–D、Fig. 1、Fig. 2 | MATE 五步流程、三链接双子系统图（Fig. 1）、$M=5$ 慢侧线性插值图（Fig. 2）、分区与步长原则 | 核查无外推插值机理与防混叠说明 |
| [pdf:p3] | Sec. III、Table I、Sec. IV、Eq. (1)–(5) | BE/TRA/GE 递推表（Table I）、RLC 模型与 $s \to z$ 映射公式（Eq. (1)–(5)） | 核验 Table I 与 Eq. (4) 原稿公式及印刷笔误 |
| [pdf:p4] | Sec. IV.C、Fig. 3、Fig. 4、Sec. V、Table II | RLC 频响/冲激响应三工况对比（Fig. 3–4）；HVDC 描述与完整参数表（Table II） | 直查频率畸变曲线与 HVDC 参数复现 |
| [pdf:p5] | Fig. 5、Sec. V.A–C、Fig. 6 | HVDC 一次接线与分区及滤波器细图（Fig. 5）；TRA-BE 选型与单速率对比（Fig. 6） | 核对链接切分位置、Yg-D 接线与单速率波形 |
| [pdf:p6] | Sec. V.C、Fig. 7、Fig. 8、Fig. 9、Fig. 10 | $M=4, 30$ 直流电流（Fig. 7）、互相关曲线（Fig. 8）、二极管换相延迟（Fig. 9）与 A 相电流相移（Fig. 10） | 核验波形衰减、互相关趋势与 $M=20/50$ 换相延迟 |
| [pdf:p7] | Sec. V.C、Fig. 11、Sec. VI、References [1]–[18] | 跨子系统串联电感振荡分析、TRA-BE 相对耗时曲线（Fig. 11）、结论与 18 篇文献 | 核查串联电感分区建议、加速曲线与引文编号 |
