# An admittance-reshaping control method for improving the stability of multi-parallel grid-connected converters

**作者**：Zhen Li, Xin Tang, Kaixuan Tang, Bei Qu, Wen Wang, and Josep M. Guerrero
**出处**：IEEE Transactions on Power Electronics（Early Access / Accepted Author's Version）
**年份**：2024
**DOI**：10.1109/tpel.2024.3519167
**Zotero key**：4HPA7DVH
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：17 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题
弱电网下多并联并网变流器（MPGCC）同时存在并联群与电网阻抗的串联交互及变流器间耦合交互，单机（SGCC）稳定不代表多机并联稳定 [pdf:p1 Sec.I] [pdf:p7 Sec.IV-B]。既有无源控制多基于对称 SISO 一维阻抗，或仅保主对角元素无源性，未在含 PLL 与功率外环的非对称 $dq$ 二维 MIMO 导纳模型中保证全频段无源性与并联交互稳定 [pdf:p2 Sec.I]。

### 1.2 方法机制
1. **双交互判据**：以诺顿等效与叠加原理推导第 $i$ 台并网电流，剥离串联交互闭环 $G_{dq1}$ 与机间交互闭环 $G_{dq2}$，要求开环回路 $k_{dq1},k_{dq2}$ 同时满足广义奈奎斯特判据 [pdf:p2–p4 Fig.1–Fig.3, (1)–(12)]。
2. **正实法（PRM）条件**：纯感性电网阻抗 $Z_{gdq}$ 及其逆矩阵正实；依据正实-严格正实闭环渐近稳定定理（附录 D 以 Lyapunov 函数证明），若各机 $Y_{dqi}$ 及其逆矩阵严格正实（$Y_{dqi}+Y_{dqi}^*$ 主子式 $L_{1i},L_{2i},L_{3i}>0$），则 $G_{dq1},G_{dq2}$ 渐近稳定 [pdf:p5 (16)–(18)] [pdf:p14 Appendix D]。
3. **内外环重塑矩阵**：未重塑时 $y_{qqi}$ 实部为负且受 PLL 耦合影响，使 $L_{2i},L_{3i}<0$ [pdf:p5 Fig.7]。在 PC 环引入 $M$ 使 $G_{mrei}$ 对称（$y_{qq1i}=y_{ddi}$），在 CC 环引入 $N$ 使 $G_{PLLrei}^i=0$ 以消去 PLL 耦合项 $y_{qq2i},y_{dq2i}$ [pdf:p6 (23)–(26)]。
4. **无扰动实现**：用 $f_c=20$ Hz 一阶低通滤波器 $G_{LPF}$ 提取稳态电流 $i_{d0i},i_{q0i}$ 与 PCC 电压小信号 $\Delta u_{di}^s,\Delta u_{qi}^s$，仅将 $\Delta u_{qi}^s$ 经重塑增益注入 PC 无功通道和 CC $d/q$ 轴，不改稳态工作点且几乎不降动态速度 [pdf:p6–p7 Fig.9] [pdf:p14–p15 Fig.E1]。

### 1.3 精确边界条件
- **已验证范围**：三相 L 滤波（5 mH）恒功率变流器；仿真含 $n=1,3,5$（等功率 $-2$ kW, $-0.5$ kvar）及异功率 $n=3$（$-2/-2.5/-3$ kW）、$L_g=0,1,1.3,1.5,5.5$ mH（最低 SCR=1.75）及 0–2500 Hz 扫频 [pdf:p7–p10 Sec.IV] [pdf:p12 Table A]；实验在 3 台 4 kVA 样机验证 $n=1,3$、$L_g=1.3,1.5,5.5$ mH（SCR=7.4 与 1.75）、2 号机有功阶跃（$-1.5\to -3$ kW）及与 [38] 对比 [pdf:p10–p12 Sec.V]。
- **显式前置条件**：单机与电网独立稳定 [pdf:p3 Sec.II]；$d$ 轴与电网电压重合 [pdf:p4 Sec.II]；无功低于有功（保 $L_{3i}>0$）[pdf:p6 Sec.III-B]；电网按纯感性 $Z_{gdq}$ 建模 [pdf:p4 (12)]；直流侧等效 400 V 恒压源，未计直流电压外环 [pdf:p2 Fig.1] [pdf:p12 Table A]。
- **本文未涵盖或未报告**：LCL 谐振、数字采样/PWM 延时、整流（$P^*>0$）、高无功比、故障穿越、不平衡与谐波电网未验证；仿真软件、控制器芯片、示波器及电网模拟器型号、电流 THD 量化值原文未报告。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式与判据
| 类别 | 公式表达 | 物理含义与出处 |
|---|---|---|
| 串联交互 | $G_{dq1}=(1+k_{dq1})^{-1},\; k_{dq1}=Z_{gdq}\sum_{i=1}^n Y_{dqi}$ | 电网阻抗与并联群串联交互 [pdf:p4 (10)] |
| 并联交互 | $G_{dq2}=(1+k_{dq2})^{-1},\; k_{dq2}=(Z_{gdq}Y_{dqi})^{-1}+Z_{dqi}\sum_{j\ne i}Y_{dqj}$ | 并联变流器间耦合交互；SGCC 无此项 [pdf:p4 (11)] [pdf:p7 Sec.IV-B] |
| 严格正实 | $L_{1i}=2\mathrm{Re}(y_{ddi})>0,\; L_{2i}=2\mathrm{Re}(y_{qqi})>0,\; L_{3i}=L_{1i}L_{2i}-\|y_{dqi}+y_{qdi}^*\|^2>0$ | $Y_{dqi}+Y_{dqi}^*>0$ 的充要条件 [pdf:p5 (17)–(18)] |
| 外环重塑 | $M=[0,0;\,0,3i_{d0i}],\; G_{mrei}=M+G_{mi}=\frac{3}{2}[i_{d0i},i_{q0i};\,i_{q0i},i_{d0i}]$ | 置于 PC，使 $y_{qq1i}=y_{ddi}$ [pdf:p6 (23)–(24)] |
| 内环重塑 | $N=[0,-i_{q0i}H_{PLL};\,0,i_{d0i}H_{PLL}],\; G_{PLLrei}^i=N+G_{PLLi}^i=0$ | 置于 CC，消去 PLL 交叉耦合项 [pdf:p6 (25)–(26)] |
| 重塑导纳 | $Y_{dqrei}=(-G_{idi}-G_{idi}G_{PICi}G_{PIPQi}G_{mrei}+G_{idi}G_{PICi}G_{PLLrei}^i)(I+G_{idi}(G_{PICi}G_{PIPQi}G_{PQi}^i+G_{PICi}))^{-1}$ | 重塑后的严格正实导纳矩阵 [pdf:p6 (27)] |
| 小信号提取 | $i_{d0}=G_{LPF}i_d,\; i_{q0}=G_{LPF}i_q,\; G_{LPF}=\omega_n/(s+\omega_n)\;(f_c=20\text{ Hz})$ | 提取稳态电流与 $\Delta u_{di}^s,\Delta u_{qi}^s$ [pdf:p14–p15 (E1)–(E2), Fig.E1] |

### 2.2 实验与仿真配置（Table A）
实验平台为三台并联 4 kVA 三相并网变流器系统，含控制器、三台变流器、直流电源、示波器及可编程交流电源（电网模拟器），串联电感模拟电网阻抗 [pdf:p10 Sec.V, Fig.17]。仿真与实验共用参数 [pdf:p7 Sec.IV-B] [pdf:p12 Table A]：
- **主电路**：相电压 $u_{gabc}=110$ V，$f=50$ Hz，$u_{dc1\text{--}3}=400$ V，$L_{1\text{--}3}=5$ mH，$C_{1\text{--}3}=1.36$ mF，$f_{sw}=10$ kHz [pdf:p12 Table A]。
- **功率参考**：异功率工况 $P_{1,2,3}^*=-2,-2.5,-3$ kW，$Q_{1,2,3}^*=-0.5$ kvar；变台数工况各机均为 $P^*=-2$ kW, $Q^*=-0.5$ kvar [pdf:p7 Sec.IV-B] [pdf:p12 Table A]。
- **控制器**：CC $k_{pC}=4, k_{iC}=1700$；PC $k_{pPQ}=0.01, k_{iPQ}=5$；PLL $k_{pPLL}=2.06, k_{iPLL}=578.6$；低通滤波 $f_c=20$ Hz [pdf:p12 Table A] [pdf:p15 Appendix E]。

### 2.3 核心量化结果对比表
| 测试场景 | 工况参数 | 对照方案结果 | 本文重塑方案结果 | 证据页 |
|---|---|---|---|---|
| 导纳扫频 | $n=3$，0–2500 Hz | 原文未单列未重塑扫频对比 | $\sum Y_{dqrei}$ 计算值与测量点吻合 | [pdf:p7 Fig.10] |
| 变台数（仿真） | $L_g=1.5$ mH，$P^*=-2$ kW | $n=1$ 稳定；$n=3$ 振荡失稳（$k_{dq2}$ 包围 $(-1,0)$） | $n=1,3,5$ 奈奎斯特均在右半平面；$n=3$ 稳定 | [pdf:p7–p8 Fig.11–Fig.12] |
| 变台数（实验） | $L_g:0\to 1.5$ mH | $n=1$ 稳定；$n=3$ 切入后失稳振荡 | $n=3$ 切入及稳态均正弦稳定 | [pdf:p10 Fig.18–Fig.19] |
| 弱电网（仿真） | $n=3$ 异功率，$L_g=1.3/5.5$ mH | $L_g=1.3$ mH（SCR=7.4）失稳振荡 | $L_g=1.3$ mH（SCR=7.4）与 $5.5$ mH（SCR=1.75）均稳定 | [pdf:p8–p9 Fig.13–Fig.14] |
| 弱电网（实验） | $n=3$，$L_g:0\to 1.3/5.5$ mH | $L_g=1.3$ mH（SCR=7.4）切入失稳 | $L_g=1.3$ mH 与 $5.5$ mH（SCR=1.75）切入及稳态均稳定 | [pdf:p11 Fig.20–Fig.21] |
| 动态阶跃 | 2 号机 $P_2^*:-1.5\to -3$ kW | 仿真曲线一致；实验 $\Delta t=11.78$ ms（正文）/ $11.7$ ms（图注） | 仿真曲线一致；实验 $\Delta t=11.9$ ms（$\pm 2\%$ 带） | [pdf:p9 Fig.15] [pdf:p11–p12 Fig.22] |
| 文献 [38] 对比 | $n=3$，SCR=1.75 | [38] 无外环稳定；加 PLL 与外环后仿真及实验均失稳 | 本文含 PLL 与外环在 SCR=1.75 下稳定 | [pdf:p9–p10 Fig.16] [pdf:p12 Fig.23] |

> **原稿口径微差注记**：(1) 无重塑阶跃响应正文记 `11.78ms`，Fig.22(a) 标 `Δt=11.7ms` [pdf:p11]；(2) Bode 横轴 Fig.7 标 `Hz`、Fig.8 标 `rad/s` [pdf:p5] [pdf:p6]；(3) p005 正文引 `Fig.10` 实对应本页 `Fig.7` [pdf:p5]；(4) 式(22) 写 $y_{dq2i}$ 含 $i_{d0i}$，附录(B12) 对应项为 $i_{q0i}$ [pdf:p6] [pdf:p13]；(5) App.C 末句写 `yqqi(s)>0`，与 p005 正文实部小于 0 相反 [pdf:p5] [pdf:p14]；(6) Sec.V-C 标题误作 simulation，实为实验 Fig.23 [pdf:p12]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产编号 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| p1 | 题名、摘要、Sec.I | 题名、作者单位、TPEL Early Access 声明、引言前半 | 核对题录与基金信息 [pdf:p1] |
| p2 | Sec.I–II、Fig.1–2 | 文献综述；MPGCC 主电路 Fig.1 与诺顿等效 Fig.2 | 核对 L 滤波一次拓扑 [pdf:p2] |
| p3 | Sec.II、Fig.3、(1)–(9) | 叠加原理分解 Fig.3；单机电流与 $k_1,k_2$ 推导 | 核查双交互回路推导 [pdf:p3] |
| p4 | Sec.II、Fig.4–5、(10)–(14) | $dq$ 域 $G_{dq1},G_{dq2}$；恒功率控制 Fig.4 与 PLL Fig.5 | 核对控制流向与双坐标系 [pdf:p4] |
| p5 | Sec.II–III、Fig.6–7、(15)–(18) | 小信号框图 Fig.6、正实判据、无重塑 Bode 图 Fig.7 | 直看 $y_{qqi}$ 相位越界 [pdf:p5] |
| p6 | Sec.III-B、Fig.8–9、(19)–(27) | 重塑矩阵 $M,N$、重塑后 Bode 图 Fig.8 与框图 Fig.9 | 核对重塑接入点与频响 [pdf:p6] |
| p7 | Sec.III–IV、Fig.10–11(a)、(28)–(29) | 重塑闭环式；0–2500 Hz 扫频 Fig.10；$k_{dq1}$ 轨迹 Fig.11(a) | 核查扫频拟合精度 [pdf:p7] |
| p8 | Sec.IV-B、Fig.11(b)–13 | 变台数与变 $L_g$ 无重塑/重塑奈奎斯特与波形仿真 | 对比 $n=1/3/5$ 与 $L_g=1.3$ mH 仿真 [pdf:p8] |
| p9 | Sec.IV-B–D、Fig.14–15、(30)–(32) | $L_g$ 至 5.5 mH 重塑仿真 Fig.14；阶跃 Fig.15；[38] 失稳分析 | 核对 SCR=1.75 与 [38] 推导 [pdf:p9] |
| p10 | Sec.IV-D–V-A、Fig.16–19 | [38] 对比仿真 Fig.16；实验台 Fig.17；$n=1,3$ 录波 Fig.18–19 | 查看实验平台与 $L_g=1.5$ mH 录波 [pdf:p10] |
| p11 | Sec.V-A–B、Fig.20–22(a) | $L_g=1.3/5.5$ mH 实验波形 Fig.20–21；无重塑阶跃 Fig.22(a) | 核对 SCR=1.75 录波与 11.7/11.78 ms 差异 [pdf:p11] |
| p12 | Sec.V–VI、App.A–B、Table A、Fig.22(b)–23 | 重塑阶跃 Fig.22(b)；[38] 实验 Fig.23；结论；参数表 Table A | 查阅完整参数 Table A [pdf:p12] |
| p13 | Appendix B、Fig.B1–B3、(B2)–(B13) | PLL、内环与外环小信号逐步化简及 $Y_{dqi}$ 显式展开 | 复现 $Y_{dqi}$ 推导回查 [pdf:p13] |
| p14 | Appendix C–E、Fig.D1、(C1)–(E1) | $y_{ddi}$ 实部正性证明；Lyapunov 稳定证明；LPF 定义 | 核查 Lyapunov 证明步骤 [pdf:p14] |
| p15 | Appendix E、Fig.E1、(E2)、Ref.[1]–[28] | 完整导纳重塑工程控制框图 Fig.E1；参考文献前半 | 复现工程控制接线必看 [pdf:p15] |
| p16 | Ref.[28]–[47]、作者简介（前 4 位） | 参考文献后半与前四位作者简介 | 追踪引文与作者背景 [pdf:p16] |
| p17 | 作者简介（后 2 位） | Wen Wang 与 Josep M. Guerrero 简介 | 查阅合作作者履历 [pdf:p17] |
