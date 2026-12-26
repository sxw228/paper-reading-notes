# A Pulse-Source-Pair-Based AC/DC Interactive Simulation Approach for Multiple-VSC Grids

**作者**：Siqi Yu, Shuqing Zhang, Yingduo Han, Yingdong Wei, Sheng Zou
**出处**：IEEE Transactions on Power Delivery, Vol. 36, No. 2, pp. 508–521（线上发表 2020-04-02，现行版本 2021-03-24，2021 年 4 月刊）
**年份**：2021
**DOI**：10.1109/tpwrd.2020.2984275
**Zotero key**：5U6PBZ3T
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含多台紧耦合 VSC 的中低压交直流电网开展电磁暂态（EMT）仿真时，传统 EMTP 将每台三相两电平 VSC 建模为 6 条二值电阻开关支路（$n$ 台对应 $6n$ 条开关支路），每次开关动作均需修改电导矩阵并重做 LU 分解，导致单步耗时激增 [pdf:p1 Sec. I]。既有方案各有局限：伴随离散电路（ADC）需数微秒以下极小步长、参数受限且引入高频振荡与人工损耗 [pdf:p1 Sec. I-A]；平均值模型（AVM）及修正变体难以复现开关纹波、直流偏置与故障暂态 [pdf:p1–p2 Sec. I-B]；长线延迟分网在短线路配网中需小于 1 μs 步长，人工分网则易失稳 [pdf:p2 Sec. I-C]。

### 方法机制
1. **脉冲电压—电流源对模型**：将桥臂 IGBT 与反并联二极管合并为理想受控开关 $S_j\in\{0,1\}$（$\overline{S_j}=1-S_j$），忽略开关损耗，交流侧以受控脉冲电压源 $v_j$、直流侧以受控脉冲电流源 $I_{dc1},I_{dc2}$ 表示，在开关端解耦交直流网络，使交直流电导矩阵恒定且可离线预求逆 [pdf:p2–p3 Sec. II-A]、[pdf:p5–p6 Fig. 6]。附录 A 给出无中性点三相与单相 VSC 同构模型 [pdf:p11 Appendix A]。
2. **控网一拍延迟接口**：沿用 EMTP/TACS 控网分离机制，门极信号 $S_j(t-\Delta t)$ 延迟一步送入网络（文献依据 $\Delta t<50$ μs 可忽略） [pdf:p3 Sec. II-B]。
3. **单向松耦合两步求解**：基于隐式梯形法，先用上步直流电压 $u_{C1}(t-\Delta t),u_{C2}(t-\Delta t)$ 与 $S_j(t-\Delta t)$ 定出 $v_j^0(t)$，经预求逆 $G_{AAac}^{-1}$ 求交流节点电压 $v_{Aac}^0$ 与支路电流 $i_{b\_ac}^0$；再算直流注入电流 $I_{pdc1}^0,I_{pdc2}^0$，经 $G_{AAdc}^{-1}$ 求当前步直流电压 $v_{Adc}^0$ 与电流 [pdf:p3 Sec. II-C]、[pdf:p5–p6 Sec. III-B]。
4. **可选增量迭代校正**：大步长或高精度需求下，用最新直流电压 $u_{pC1}^{i-1}(t),u_{pC2}^{i-1}(t)$ 增量修正交流电压（仅对 $v_{Bac}$ 中对应 $k$ 台 VSC 的 $3k$ 项作差乘 $G_{AAac}^{-1}G_{ABac}$），再更新直流电流与电压 [pdf:p6–p7 Sec. III-C, Eq. (25)–(32)]。

### 精确边界条件
- **已验证范围**：MATLAB/Simulink 自定义函数/模块离线仿真 [pdf:p7 Sec. IV]。含 3 种双 VSC 拓扑 5 个算例（Case 1–5，负荷突增、交流三相/单相短路、直流双极短路及 1° 载波不同步，10 μs 无迭代） [pdf:p7–p9 Table III]；IEEE 123 节点 5 台 CERTS Droop VSC 三相短路（Case 6，10 μs 无迭代） [pdf:p8–p9 Sec. IV-B]；123 节点 5/10 台 VSC、2/5 kHz 开关频率 1 s 耗时对比 [pdf:p9–p10 Table IV]；Case 1 在 50 μs 下无迭代与 1 轮迭代对比 [pdf:p10 Fig. 16]。
- **显式前置条件**：忽略微秒级器件暂态与开关损耗 [pdf:p1–p2]；依赖直流电容稳压，单环路解析评估建议误差 $<10^{-3}$ 时取 $\Delta t<20$ μs [pdf:p4 Fig. 5]；一拍延迟要求 $\Delta t<50$ μs [pdf:p3 Sec. II-B]；其余交直流网络电导矩阵须时不变。
- **本文未涵盖或未报告**：无步内插值（大步长丢失步内开关动作，迭代无法消除） [pdf:p10 Sec. V-B]；未做实时仿真器 HIL 实测、并行求解或多速率仿真（仅展望） [pdf:p10 Sec. VI]；未报告主机硬件/MATLAB 版本、Case 1–6 定量波形误差值，未说明 Table IV 中 10 台 VSC 其余 5 台接入节点与容量 [pdf:p7–p10]；未讨论 VSC 闭锁后二极管不可控整流建模。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **脉冲源对模型（带直流中性点三相 VSC）**：$v_j(t)=S_j(t-\Delta t)u_{C1}(t-\Delta t)-\overline{S_j}(t-\Delta t)u_{C2}(t-\Delta t)$，$I_{dc1}(t)=\sum_{j=a,b,c}S_j(t-\Delta t)i_j(t)$，$I_{dc2}(t)=\sum_{j=a,b,c}\overline{S_j}(t-\Delta t)i_j(t)$ [pdf:p2–p4 Eq. (1)–(5),(15)]；无中性点三相为 $v_{ab}=(S_a-S_b)u_C,v_{bc}=(S_b-S_c)u_C,I_{dc}=\sum S_j i_j$，单相对 $j=a,b$ 同构 [pdf:p11 Eq. (33)–(36)]。
- **单向松耦合两步式与误差**：$i_L=(u_{C0}+\frac{2L}{\Delta t}i_{L\_hist})/(R+\frac{2L}{\Delta t})$，$(1/r+2C/\Delta t)u_C=u_{dc}/r-i_{C\_hist}-i_L$，$ERR_U=(u_C-u_C^*)/u_C^*$，$ERR_I=(i_L-i_L^*)/i_L^*$ [pdf:p3–p4 Eq. (11)–(14)]。原稿微差：Eq. (12) 代入 Eq. (11) 得 Eq. (13) 时，分子将 $-i_L$ 项印为 `+` [pdf:p3]。
- **多 VSC 矩阵求解与迭代修正**：$v_{Aac}^0=G_{AAac}^{-1}(i_{Eac}-i_{histac})-G_{AAac}^{-1}G_{ABac}v_{Bac}^0$，$i_{b\_ac}^0=Y_{b\_ac}A_{ac}^T v_{Aac}^0+i_{b\_histac}$；直流侧同形 [pdf:p5–p6 Eq. (18)–(24)]。第 $i$ 轮（$i\ge 1$）增量修正：$v_{Aac}^i=v_{Aac}^{i-1}-G_{AAac}^{-1}G_{ABac}(v_{Bac}^i-v_{Bac}^{i-1})$（仅前 $3k$ 项非零） [pdf:p6 Eq. (27)]。原稿微差：Table II 中 $v_B^i$ 维数印为 `(n)`、$A^T$ 为 `[b×(n+r)]`，而正文 p4–p5 定义 $v_B$ 为 $r$ 维、$A^T$ 为 $b\times n$ 维 [pdf:p4–p5]。

### 实验与参数配置
- **误差评估单环路（Table I）**：$\Delta t=10$ μs，$r=0.1$ Ω，$C=1$ mF，$u_{dc}=500$ V，$u_{ac}=277$ V，$R\in[0.01,100]$ Ω，$L\in[0.1,10]$ mH，$u_C(t-\Delta t)=450$ V，$i_L(t-\Delta t)=u_{ac}/(R+\omega L)$ [pdf:p4 Table I]。
- **仿真基线与基准参数（Table V）**：MATLAB/Simulink；基线为不分网 EMTP 详细开关模型与 AVM；默认 $\Delta t=10$ μs [pdf:p7 Sec. IV]。$V_{base}=4160$ V，$S_{base}=0.5$ MVA，$f_{base}=60$ Hz，$f_{SW}=2000$ Hz；变压器 480 V/4160 V、$X_T=0.02$ pu；滤波 $L_1=0.3$ mH、$C_1=0.1$ mF；直流 $u_{dc}=500$ V、$r=0.01$ Ω、$C=1$ mF；Droop（$T_f=0.01$ s, $P_{set}=200$ kW, $M_P=0.01, M_Q=0.05, k_p=0.01, k_i=60$）、PQ（$T_f=0.001$ s, $P_{ref}=200$ kW, $k_{p1}=0.1, k_{i1}=20, k_{p2}=1, k_{i2}=2$）、$V_{dc}$（$T_f=0.001$ s, $V_{ref}=1000$ V, $k_{p1}=1, k_{i1}=50, k_{p2}=1, k_{i2}=2$） [pdf:p13 Table V]。
- **Case 6 大系统（Table VI）**：IEEE 123 节点不对称馈线（正文负荷 3490 kW + 1920 kVar，Fig. 13 图标 `3490kW+1920kVA`），节点 47/105/86/57/23 接 5 台 Droop VSC（容量/有功：500 kVA/200 kW、500 kVA/300 kW、1000 kVA/500 kW、500 kVA/100 kW、1000 kVA/600 kW）；0–0.1 s 节点 150 发生 0.01 Ω 三相短路 [pdf:p8–p9 Fig. 13]、[pdf:p13 Table VI]。

### 核心量化结果表

| 验证工况 | 关键条件 | 论文报告结果 | 源页 |
|---|---|---|---|
| 单环路最大相对误差 | 10 μs, R=0.01 Ω, L=0.1 mH | $\|ERR_U\|_{\max}=2.50\times 10^{-5}$，$\|ERR_I\|_{\max}=2.38\times 10^{-4}$ | [pdf:p4 Fig. 4] |
| 步长误差标度律 | $\Delta t\in[1,100]$ μs | 最大电压/电流误差约 $\propto \Delta t^3/\Delta t^2$；$<10^{-3}$ 建议 $<20$ μs | [pdf:p4 Fig. 5] |
| 双 VSC Case 1–3 | 孤网 AC 耦合；负荷 200→400 kW；0.01 Ω 三相/单相故障 | 波形目视与 EMTP 高度重合（含直流纹波）；定量误差未报告 | [pdf:p7–p8 Table III] |
| 双 VSC Case 4 | AC/DC 耦合，Droop，载波差 1°（原文误印 VSC 2 领先 VSC 2） | 准确复现交流电流直流偏置与次同步振荡；AVM 失效 | [pdf:p7–p8 Fig. 11] |
| 双 VSC Case 5 | 背靠背 DC 耦合，$V_{dc}$/PQ，400 kW，0.01 Ω 直流双极短路 | 交直流暂态与 EMTP 吻合；AVM 误差显著 | [pdf:p7–p9 Fig. 12] |
| 123 节点 1 s 耗时 | 10 μs，2 kHz，5 VSC | EMTP 483 s，本文 231 s，加速比 2.09 | [pdf:p9 Table IV] |
| 123 节点 1 s 耗时 | 10 μs，5 kHz，5 VSC | EMTP 761 s（较 2 kHz 增 57.6%），本文 234 s，加速比 3.25 | [pdf:p9–p10 Table IV] |
| 123 节点 1 s 耗时 | 10 μs，5 kHz，10 VSC | EMTP 1603 s，本文 327 s，加速比 4.90 | [pdf:p9 Table IV] |
| 大步长迭代（Case 1） | 50 μs，无迭代 vs 1 轮迭代 | 1 轮迭代显著修正交流电流基波，但均丢失 0.32082/0.32098 s 直流凹坑 | [pdf:p10 Fig. 16] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节 / 图表 / 公式 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Sec. I-A/B | 论文元信息、多 VSC 矩阵重构瓶颈、ADC 与 AVM 评述 | 核对题名、作者、DOI、基金与背景 |
| [pdf:p2] | Sec. I-C、Sec. II-A、Fig. 1–2、Eq. (1)–(3) | 分网局限、两电平 VSC 主电路与带中性点脉冲源对等效图 | 核对拓扑接口、理想开关假设与 $\overline{S_j}$ 符号 |
| [pdf:p3] | Sec. II-B/C、Fig. 3、Eq. (4)–(13) | TACS 一拍延迟、单环路两步隐式梯形法等效图（图注误写 `(3)`）与推导 | 核对两步推导及 Eq. (13) 分子正负号笔误 |
| [pdf:p4] | Table I、Fig. 4–5、Sec. II-D/E、Eq. (14)–(16) | 误差参数表（图片表）、$R/L$ 三维误差面、步长误差曲线、EMTP 节点方程 | 核对 Table I 原值与 $\Delta t^3/\Delta t^2$ 趋势 |
| [pdf:p5] | Table II、Sec. III-A/B、Eq. (17)–(22) | 符号总表（图片表）、多 VSC 交流求解与直流电流源公式 | 核对 Table II 符号及与正文维度记法微差 |
| [pdf:p6] | Fig. 6、Sec. III-B/C、Eq. (23)–(32) | 交直流脉冲源对交互总框图、直流网络求解、增量迭代校正 4 步流程 | 核对 Fig. 6 解耦架构与 Eq. (27) 修正矩阵 |
| [pdf:p7] | Fig. 7、Table III、Sec. IV-A、Fig. 8 | 三种双 VSC 拓扑、Case 1–5 工况表（图片表，误引 Fig. 8）、Case 1 波形 | 核对 Table III 配置、Fig. 7 拓扑与 Fig. 8 |
| [pdf:p8] | Fig. 9–11、Sec. IV-A/B | Case 2–4 波形（Fig. 11 载波不同步对比）、123 节点系统概述 | 核对载波不同步下与 AVM 的波形差异 |
| [pdf:p9] | Fig. 12–15、Table IV、Sec. IV-B/V-A | Case 5 波形、123 节点 5-VSC 单线图、Case 6 波形、效率表（图片表） | 核对 Table IV 加速比、Fig. 13 拓扑与 Fig. 14 纵轴 |
| [pdf:p10] | Fig. 16、Sec. V-A/B、Sec. VI | $50\,\mu\text{s}$ 大步长无迭代/1 轮迭代波形（图注多写 `(d)`）、结论展望 | 核对步内开关丢失与迭代校正边界 |
| [pdf:p11] | Appendix A、Fig. 17–18、Eq. (33)–(36) | 无直流中性点三相 VSC 与单相 VSC 脉冲源对等效电路及公式 | 核对另两种两电平拓扑等效公式 |
| [pdf:p12] | Appendix B-A、Fig. 19 | Droop、PQ、$V_{dc}$ 三类 VSC 控制器完整框图 | 复现控制器环路结构与滤波位置 |
| [pdf:p13] | Appendix B-B、Table V–VI | 电路与控制参数表（Table V，图片表）、Case 6 五台 VSC 设定表（Table VI，图片表） | 核对 Table V–VI 全部基准与控制参数 |
| [pdf:p14] | References [1]–[33] | 全部 33 篇参考文献 | 追溯基线方法与 IEEE 123 节点出处 |
