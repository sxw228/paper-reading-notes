# Dynamic State Estimation in Power Electronics-Dominated Grids Using a Digital Twin Approach

**作者**：Ildar Idrisov, Ilya Veretennikov, and Federico M. Ibanez
**出处**：IEEE Access（IEEE Power & Energy Society Section，Vol. 13，pp. 53938–53948）
**年份**：2025
**DOI**：10.1109/access.2025.3554258
**Zotero key**：MKQTET6P
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高比例 IBR 使电力电子主导电网（PEDG）呈低惯量、毫秒级动态及多机并联阻抗耦合，SCR 与 R/X 比影响显著 [pdf:p1–p2 Sec. I-A]。传统面向同步发电机且基于低采样率或相量简化的 DSE 难捕亚周波暂态与全线波形 [pdf:p1–p3 Sec. I]。本文提出数字孪生（DT）聚合模型与混合量测框架，实时估计全馈线三相波形 [pdf:p3 Sec. I-C]。

### 方法机制
1. **平均化建模**：因 IBR 主导动态在毫秒级，DT 用平均化模型代开关模型（引文 [33] 称部分场景可潜在降算时 80%） [pdf:p4 Sec. II-A]；四象限 GFL 逆变器在 $dq$ 轴含滤波、PLL 与解耦 PI 电流环，产消者作负功率电流源，其余负荷用电压指数模型 [pdf:p4–p5 Sec. II-A–B]。
2. **混合驱动**：仅在 PCC 采高速模拟电压 $V_{abc}$ 驱动 DT 虚拟电压源供虚拟 IBR 同步，避免全网波形直传过载；各 POC 的 RTU 经 IEC 60870-5-104 与 OPC 上报 $P,Q$ 作虚拟源/荷参考，重构沿线三相波形 [pdf:p5 Sec. II-C–D]。
3. **敏感度与扩展性**：注入控制/滤波参数偏差与延时量化电压、相角与功率失配 [pdf:p7–p8 Sec. III-B]；测单核耗时扩展规律并给出 EMS 嵌入式 DT 架构 [pdf:p9 Sec. III-C]。

### 精确边界条件
- **已验证范围**：3 台 GFL 逆变器 + 3 组负荷微网；RTDS Novacor（详细 EMT）与 OPAL-RT OP5600（聚合 DT）双仿真器 HIL 平台验证功率波动（10–70 s）、外网频率扰动、单参数偏差（±20%/±40%）与延时响应 [pdf:p6–p8 Sec. III]；单核 CPU 测 1–20 组耗时 [pdf:p9 Table 2]。
- **显式前置条件**：一次侧风光储本体建模不在本文范围 [pdf:p4 Sec. II]；假设电流环、PLL 与滤波名义参数已知且微网拓扑固定 [pdf:p5 Sec. II-E]；逆变器均为 GFL、初态平衡额定 [pdf:p4 Sec. II-A]、[pdf:p6 Sec. III-A]；延时须压至 10 ms 内 [pdf:p8 Sec. III-B]。
- **本文未涵盖或未报告**：未接实体功率级硬件或现场微网；未验构网型（GFM）、不平衡/短路故障、孤岛切换与开关谐波；未实现卡尔曼滤波参数辨识或机器学习异常/重构/攻击检测 [pdf:p5 Sec. II-E]、[pdf:p9 Sec. IV]；未报告 OP5600 步长耗时、资源占用与 ADC/DAC 延时；未给 Sec. III-A 误差表（如 RMSE）及传统 DSE 基线对比。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **GFL $dq$ 动态** [pdf:p4 Eq. (1)]：$L\,di_d/dt=V_{td}-V_{sd}+L\omega(t)i_q-Ri_d$，$L\,di_q/dt=V_{tq}-V_{sq}-L\omega(t)i_d-Ri_q$；$L=L_1+L_2$、$R=R_1+R_2$（Fig. 3 为 LCL，式 (1) 略去 $C_1,R_d$），$i,V_s,V_t$ 为输出电流、电压与控制量。
- **PLL 与 POC 功率** [pdf:p4 Eq. (2)–(3)]：$d\rho/dt=\hat{V}_s H(p)(\omega_0 t+\theta_0-\rho)$（式印 $H(p)$，正文与 Fig. 4 印 $H(s)$）；原式 $P=i_d v_{poc}\cos\rho+i_q v_{poc}\sin\rho$，$Q=i_d v_{poc}\sin\rho-i_q v_{poc}\cos\rho$。
- **负荷与失配** [pdf:p4–p5 Eq. (4)]、[pdf:p8 Eq. (5)–(6)]：$P_l=P_0(V/V_0)^\alpha$，$Q_l=Q_0(V/V_0)^\beta$（$\alpha,\beta\in[0,2]$）；$\xi(V_{poc}^{inv})=Y_{DT}(P)-Y_{MG}$（$P=P_n+\delta P$ 含 $K_p^{pll},K_i^{pll},K_p^{cc},K_i^{cc},L_f,\delta\tau$）；$P_G=(V_1 V_2/X_L)\xi(\delta)$。

### 实验配置与模型参数（Table 1 图像转录）
- **平台** [pdf:p6 Fig. 6]、[pdf:p9 Sec. III-C]：RTDS Novacor（EMT，$T_s=50$ μs，6/0.4 kV 变入 0.4 kV/50 Hz，3×100 kVA NPC 逆变器 $F_{sw}=20$ kHz，3×100 kVA 负荷）经 DAC/ADC 传 PCC 模拟电压、经 RTU/IEC 60870-5-104（$t_\delta=10$ ms）传 6 处 POC 功率至 OP5600（20 μs 离散 Simulink DT）；扩展测于单核 Intel i5-1135G7 @ 2.4 GHz、32 GB RAM。
- **RTDS 参数** [pdf:p6 Table 1]：$TL_R=0.01644$、$TL_L=0.003048$ Ω/km；$L_1=6.2$ mH、$L_2=4.58$ μH、$R_1=19.6$ mΩ、$R_2=0.14$ μΩ、$C_f=82.89$ μF；$K_p^{cc}=9.36$、$K_i^{cc}=29.4$；$K_p^{pll}=5$、$K_i^{pll}=0.1$。

### 核心量化结果

|维度|工况与扰动|原文量化结果|证据页|
|---|---|---|---|
|名义跟踪|10–70 s 功率（-50 至 >100 kW）、频率 49.8–50.1 Hz|贡献称电压不准确度 <1%；POC 1/3 电压（260–340 V）与负荷 1 频率曲线高度重合，未单列数值表|[pdf:p3 Sec. I-C]、[pdf:p7 Fig. 7–9]|
|弱敏感项|$K_i^{cc},K_p^{pll},K_i^{pll},L_f$ 偏 +40%（延时 10 ms）|负荷阶跃后电压误差 ≤200 mV（图 10 纵轴 ±0.2 V）|[pdf:p7 Fig. 10]、[pdf:p8 Sec. III-B]|
|强敏感项|$K_p^{cc}$ 偏 -40%、-20%、+20%、+40%|电压误差峰值近 1 V|[pdf:p8 Fig. 11]|
|通信延时|延时增大（图例 25–100 ms；正文 50–200 ms）|电压误差 ±7 V、调节时间 0.1 s；结论称 >50 ms 致约 3% 额定电压偏差|[pdf:p8 Fig. 12]、[pdf:p9 Sec. IV]|
|相角失配|100 ms 延时及参数偏 40%；式 (6) 320 V、25 m、0.0762 H/km|相角差约 0.3°（主因延时与 PLL），单机失配约 1 kW（首端 1%）|[pdf:p8 Fig. 13]、[pdf:p8 Eq. (6)]|
|规模外推|单核 CPU、20 μs 离散 Simulink 模型|耗时随状态数约按 1.6 次幂增长；外推 100 台设备约 220 ms|[pdf:p9 Sec. III-C]|

**离散 DT 耗时（Table 2 图像转录，原列 `Execution Time, ms`，未明示单步/总时长）** [pdf:p9 Table 2]：

|Case|Loads|IBRs|States|Inputs|Outputs|Time (ms)|
|---|---|---|---|---|---|---|
|1|1|1|19|22|46|0.14|
|2|2|2|37|38|83|0.28|
|3|3|3|55|54|120|0.45|
|4|5|5|91|86|194|1.1|
|5|10|10|181|166|379|3.4|
|6|20|20|361|326|749|10|

> **原稿口径注记**：① Table 1/2 文本层缺失，已核页图；Table 1 频率符号重印 $V_g$、$K_i^{pll}$ 印 `0,1` [pdf:p6 Table 1]、[pdf:p9 Table 2]。② Table 1 感抗 0.003048 Ω/km，Sec. III-B 算 1 kW 失配代入电感 0.0762 H/km [pdf:p6 Table 1]、[pdf:p8 Sec. III-B]。③ Fig. 10/13 记 `L1 diff, 40%`，Eq. (5) 记 $L_f$ 且定义为 POC 误差，正文述 Fig. 10 称 PCC 误差 [pdf:p7 Fig. 10]、[pdf:p8 Eq. (5)]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|章节与图表|展示内容与关键事实|建议直看场景|
|---|---|---|---|
|[pdf:p1]|题头、摘要、I-A|IEEE Access Vol. 13 元数据、资助与 PEDG 动机|核对元数据与摘要|
|[pdf:p2]|Sec. I-A–B|SCR/R-X 稳定性与 DT-DSE/NN-DT 综述（[11]、[16]–[18]）|回查既有方法局限|
|[pdf:p3]|Fig. 1、I-B–D、II|Fig. 1 物理-DT 闭环图；四项贡献与结构|核对 Fig. 1 与 <1% 原话|
|[pdf:p4]|Fig. 2–4、Eq. (1)–(4)|微网、LCL-GFL、PLL 框图与 Eq. (1)–(4)|核对电路与公式原式|
|[pdf:p5]|Fig. 5、II-B–E|PCC 模拟 + 6 路 RTU IEC 104；辨识与重构|核查数据流与参数假设|
|[pdf:p6]|Table 1、Fig. 6、III|Table 1（图像）RTDS 参数；Fig. 6 HIL 框图|必看：文本缺 Table 1|
|[pdf:p7]|Fig. 7–10、III-A–B|PCC 功率、电压/频率跟踪、弱敏感误差|核对重合度与 ±0.2 V|
|[pdf:p8]|Fig. 11–13、Eq. (5)–(6)|$K_p^{cc}$、延时、相角误差与 Eq. (5)–(6)|必看：延时口径与相角差|
|[pdf:p9]|Table 2、Fig. 14、III-C、IV|Table 2（图像）规模耗时；EMS-DT 架构；结论|必看：文本缺 Table 2|
|[pdf:p10]|Ref. [2]–[40]|PEDG 稳定性、同步波形、微网 DT 文献|追引 [8]、[9]、[16]、[18]、[33]–[36]|
|[pdf:p11]|Ref. [41]–[44]、简介|剩余文献及三位作者（Skoltech）简介|核查作者背景与 [41]–[44]|
