# Power System Recovery from Momentary Cessation with Transient Stability Improvement

**作者**：Mikhail Savastianov, Keyue Smedley, and Junyi Cao
**出处**：IEEE Transactions on Power Systems, Vol. 39, No. 4, pp. 6014–6025
**年份**：2024
**DOI**：10.1109/TPWRS.2023.3341725
**Zotero key**：WZD5RAVE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
南加州四次扰动（Blue Cut Fire、Canyon 2 Fire、Angeles Forest 与 Palmdale Roost）暴露大电网（BPS）光伏等逆变器电源（IBR）因低电压进入瞬时闭锁（MC，保持电气连接但暂停有功与无功输出）；NERC 调查显示 13543 MW 光伏中约 71% 启用 MC、约 33% 无法消除 MC [pdf:p1 Sec. I]。NERC 建议（取消 MC 或所有 IBR 统一以至少 100% 每秒斜坡恢复）与既往研究未区分不同母线位置 IBR 对暂态功角稳定的相反作用 [pdf:p1–p2 Sec. I] [pdf:p3 Sec. II]。本文分析单机无穷大（OMIB）与多机系统中 MC 恢复机理，并提出区分关键与非关键母线的恢复策略 [pdf:p1 Abstract]。

### 方法机制
1. **OMIB 相量图分析**：将 IBR 建模为单位功率因数受控电流源（电流相角跟随并网点电压相角 $\gamma$），构造相量图推导 $\gamma(\delta)$、最大功角 $\delta_{\max}$ 及含与不含 IBR 功角曲线交叉角 $\delta_{\mathrm{cp}}$ [pdf:p3–p5 Sec. III]。证明 $\delta_{\mathrm{cp.min}} > 90^\circ$（修正文献 [11] 所称 $0^\circ$–$180^\circ$ 范围），故多数运行区间内含 IBR 功角曲线低于无 IBR 曲线；按等面积定则（EAC），OMIB（属关键群）中 IBR 注入有功电流始终恶化稳定，故障清除后不注入（No injection）稳定裕度最高 [pdf:p2 Sec. I] [pdf:p4–p5 Sec. III]。
2. **扩展 SIME 与关键母线识别**：将面向发电机功角的最大间隙准则推广至母线电压相角 [pdf:p2 Sec. I] [pdf:p6 Sec. IV-A]：每时间步将全部母线电压相角降序排列，找出相邻母线首个最大间隙，间隙以上为关键母线（C），以下为非关键母线（N） [pdf:p6 Sec. IV-A]。结合单机等值（SIME）将多机系统化简为关键等值机 C 与非关键等值机 N，证明关键群 IBR 注入有功电流会降低等值电磁功率 $P_{CN.e}$ 而恶化稳定，非关键群 IBR 注入则抬高 $P_{CN.e}$ 而改善稳定 [pdf:p6–p7 Sec. IV-B]。
3. **查表与在线评估恢复策略**：中央处理器（CPU）结合调度与开关状态，按故障类型与位置调用预计算关键与非关键母线查表（避免实时预测过慢） [pdf:p7 Sec. V]。将 IBR 按距故障电气距离由近及远排序并逐台控制：关键母线 IBR 停止有功注入，非关键母线 IBR 立即恢复（或保持）注入；每步后用紧急单机等值（E-SIME，约 350 ms 评估窗）判别 $\delta < \delta_{uep}$，直至稳定或遍历全部 IBR，稳定后再平缓恢复被闭锁 IBR 出力 [pdf:p7–p8 Sec. V]。

### 精确边界条件
- **已验证范围**：MATLAB Simulink 10.6 (R2022b) 相量仿真 [pdf:p8 Sec. VI]，涵盖 OMIB 算例（$I_{IBR}=0.2$ pu） [pdf:p5 Sec. III]、修改版 IEEE 9 节点系统（单台 32 MW IBR 占比 10%，两处三相接地故障并切线，遍历全部 9 条母线含进出 MC 情形） [pdf:p8–p10 Sec. VI-A–B] 及修改版 IEEE 39 节点系统（10 台同步机与 10 台 IBR 占比 20%，两处三相接地故障并切线） [pdf:p10–p11 Sec. VI-C]。
- **显式前置条件**：忽略 MPPT 与逆变器电流内环暂态，将 IBR 视作单位功率因数受控电流源（无功注入为 0）；OMIB 推导假设机械功率恒定、零阻尼、转子角等于电相角 [pdf:p3 Sec. III] [pdf:p8 Sec. VI]；工程实施面向具备 CPU 与测量单元（MU）集中通信及预计算查表的 BPS 级 IBR [pdf:p7 Sec. V] [pdf:p11 Sec. VII]；故障持续时间须短于所提策略对应的极限切除时间（CCT） [pdf:p10 Sec. VI-D]。
- **原文未涵盖或未报告**：未做电磁暂态（EMT）开关级仿真、实时数字仿真或硬件在环实测 [pdf:p8 Sec. VI]；未计及无功支撑、锁相环（PLL）失稳及不对称故障仿真曲线（仅正文提及 Table II 分布相同） [pdf:p7 Sec. V] [pdf:p8 Sec. VI]；未量化通信延时、量测噪声、采样率、查表离线生成开销及稳定后恢复阶段的斜坡速率与频率响应 [pdf:p7–p8 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **OMIB 电磁功率、并网点相角与交叉角** [pdf:p3–p5 Eq. (1)–(10)]：
  $P_e = P_{e0} - \frac{x_{L1}}{x_g+x_{L1}} E_g I_{IBR}\cos(\delta-\gamma)$，$P_{e0} = \frac{E_g V_0}{x_g+x_{L1}}\sin\delta$，$x_g = x'_d + x_{L2}$ [pdf:p3 Eq. (1)–(2)]。
  $\gamma = \tan^{-1}\!\left(\frac{\sin\delta}{V_0 x_g/(E_g x_{L1})+\cos\delta}\right) + \sin^{-1}\!\left(\frac{I_{IBR}}{\sqrt{(E_g/x_g)^2+(V_0/x_{L1})^2+2E_g V_0\cos\delta/(x_g x_{L1})}}\right)$ [pdf:p4 Eq. (3)]。
  交叉点存在条件为 $V_0 x_g/(E_g x_{L1}) > 1$ 且 $I_{IBR} < V_0/x_{L1} - E_g/x_g$，交叉角下界与表达式为 $\delta_{cp.min} = 90^\circ + \sin^{-1}(E_g x_{L1}/(V_0 x_g))$，$\delta_{cp} = 90^\circ + \sin^{-1}(E_g x_{L1}/(V_0 x_g) + x_{L1} I_{IBR}/V_0)$；当 $|E_g/x_g - V_0/x_{L1}| < I_{IBR} \le E_g/x_g + V_0/x_{L1}$ 时功角受限于 $\delta_m$（Eq. (6)）；暂态稳定裕度 $\eta = (A_d - A_a)/A_a$ [pdf:p4–p5 Eq. (4)–(10)]。
- **多机 SIME 等值动态与两群电磁功率** [pdf:p6–p7 Eq. (11)–(13)]：
  $M_{CN}\ddot{\delta}_{CN} = P_{CN.m} - P_{CN.e}$，$P_{CN.e} = (M_{CN}/M_C) P_{C.e} - (M_{CN}/M_N) P_{N.e}$，$M_{CN}=M_C M_N/(M_C+M_N)$ [pdf:p6 Eq. (11)]。
  $P_{C.e} = g_1 E_C^2 + \frac{E_C E_N\sin(\delta_C-\delta_N)}{x_{13}+x_{23}} - \frac{x_{23} E_C I_{IBR}\cos(\delta_C-\gamma)}{x_{13}+x_{23}}$ [pdf:p7 Eq. (12)]；
  $P_{N.e} = g_2 E_N^2 - \frac{E_C E_N\sin(\delta_C-\delta_N)}{x_{13}+x_{23}} - \frac{x_{13} E_N I_{IBR}\cos(\delta_N-\gamma)}{x_{13}+x_{23}}$ [pdf:p7 Eq. (13)]。

### 实验配置与基线
MATLAB Simulink 10.6 (R2022b) 相量仿真；同步机为标准高阶状态空间模型配 IEEE Type DC1A 励磁；9 节点参数取自 [12] [16]，39 节点取自 [17] [pdf:p8 Sec. VI]。IBR 的 MC 低压阈值 0.5 pu、无功注入 0；基线为 NERC 建议（进入 MC 者故障清除后延迟 3 个基波周期以 100% 每秒斜坡恢复，未进入 MC 者保持注入）；指标为 CCT（精度 0.1 ms）与 $\eta$ [pdf:p5 Sec. III] [pdf:p8–p9 Sec. VI]。

### 核心量化结果
1. **OMIB 验证** [pdf:p4–p6 Fig. 5–6]：Fig. 5 参数（$E_g=1.1$ pu, $V_0=1.0$ pu, $x_g=0.4$ pu, $x_{L1}=0.3$ pu）下，$I_{IBR}=0.8$ pu 时 $\delta_{\max}=169.6^\circ$；交叉角区间 $(145.6^\circ, 180^\circ]$，$I_{IBR}=0.4$ pu 时 $\delta_{cp}=160.9^\circ$。改自 [12] 例 2.3 的故障算例（$I_{IBR}=0.2$ pu, $A_a=0.29$）中，No、Ramp、Step 三策略的 $A_d$ 分别为 1.02、0.90、0.79，$\eta$ 为 2.52、2.10、1.72。
2. **IEEE 9 节点 CCT（ms；N 非关键，C 关键）** [pdf:p8–p9 Table III–VI]：

| 算例 | 场景 | 策略 | 母线与 CCT (ms) |
|---|---|---|---|
| Case 1（5-7 近 B7） | 进 MC（Table III） | No/Ramp/Step | B5(N): 123.3/127.1/137.8；B2(C): 129.8/121.4/80.5；B7(C): 125.6/117.7/83.6；B8(C): 123.5/117.5/94.0；B9(C): 124.6/120.7/106.0 |
| Case 1（5-7 近 B7） | 未 MC（Table IV） | Keep/Cease | B1(N): 147.1/133.0；B4(N): 146.6/131.7；B6(N): 142.0/128.1；B3(C): 98.4/121.0 |
| Case 2（8-9 近 B8） | 进 MC（Table V） | No/Ramp/Step | B3(N): 260.9/261.7/264.4；B9(N): 260.0/260.9/264.0；B7(C): 259.6/258.3/247.1；B8(C): 258.4/257.4/247.3 |
| Case 2（8-9 近 B8） | 未 MC（Table VI） | Keep/Cease | B1(N): 284.9/277.8；B4(N): 283.2/274.4；B5(N): 278.2/266.4；B6(N): 279.4/271.9；B2(C): 191.8/211.9 |

3. **IEEE 39 节点 CCT（ms，10 台 IBR 占 20%）** [pdf:p10 Table VII–VIII]：

| 算例与故障 | 进 MC 的 IBR | 策略组合 | CCT (ms) |
|---|---|---|---|
| Case 3 场景 1（21-22 近 B21，Table VII） | IBR6@B16(N), IBR8@B22(C) | B16 No × B22 (No/Ramp/Step) | 322.2 / 316.3 / 294.2 |
| 同上 | 同上 | B16 Ramp × B22 (No/Ramp/Step) | 324.3 / 318.4 / 296.4 |
| 同上 | 同上 | B16 Step × B22 (No/Ramp/Step) | 330.2 / 324.0 / 301.7 |
| Case 3 场景 2（11-6 近 B11，Table VIII） | IBR2–5@B4,B7,B10,B13(全 N) | No / Ramp / Step | 337.0 / 340.8 / 348.8 |

4. **总体提升与原稿注记**：相对 NERC 基线，全算例 CCT 平均提升 5.6%（最小 0.4%，最大 23%） [pdf:p10 Sec. VI-D] [pdf:p11 Sec. VII]。原稿两处微差：Sec. VI-C 首段误将 39 节点图引为 Fig. 13（实为 Fig. 14） [pdf:p10] [pdf:p11]；Fig. 12(b) 与 Fig. 13(b) 图注拼写为“IBR wih MC” [pdf:p9] [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 章节与资产 | 展示内容与关键证据 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Sec. I, Fig. 1 | 题录、南加州扰动与 NERC 统计；Fig. 1 为 Canyon 2 Fire 实测 MC 录波 | 核对实测录波与背景数据 |
| [pdf:p2] | Sec. I–II | 综述 SIME 与临界机群文献、列三项贡献，引出 MC | 核对贡献与文献综述 |
| [pdf:p3] | Sec. II–III, Fig. 2–3, Eq. (1)–(2) | Fig. 2 低压 MC 时序；IEEE 1547-2018 与 NERC 建议；Fig. 3 OMIB 接线 | 核对 MC 参数与 OMIB 假设 |
| [pdf:p4] | Sec. III, Table I, Fig. 4–5, Eq. (3)–(6) | Table I（图片表）相量物理量；Fig. 4 相量图；Fig. 5 参数与功角曲线 | 核对相量推导与 Fig. 5 |
| [pdf:p5] | Sec. III–IV, Eq. (7)–(10) | 推导 $\delta_{cp}$ 与 $\delta_{cp.min}$、位置影响、EAC 裕度 $\eta$ 及 OMIB 对比 | 核对交叉点证明与裕度 |
| [pdf:p6] | Sec. IV-A–B, Fig. 6–8, Eq. (11) | Fig. 6 OMIB 面积与 $\eta$；Fig. 7 39 节点最大间隙；Fig. 8 两机等值与 Eq. (11) | 核对关键母线算法与 SIME |
| [pdf:p7] | Sec. IV-B–V, Eq. (12)–(13), Table II, Fig. 9 | 两群电磁功率 Eq. (12)–(13)；Table II（图片表）9 节点查表；Fig. 9 流程图 | 核对双群推导、查表与流程 |
| [pdf:p8] | Sec. V–VI-A, Fig. 10–11, Table III | Fig. 10 9 节点通信图；Fig. 11 Case 1 电压相角；Table III（图片表）CCT | 核对仿真设定与 Table III |
| [pdf:p9] | Sec. VI-A–B, Fig. 12, Table IV–VI | Table IV（图片表）Case 1 未 MC；Fig. 12 功角轨迹；Table V–VI Case 2 CCT | 核对 Case 1–2 全表与轨迹 |
| [pdf:p10] | Sec. VI-B–D, Fig. 13, Table VII–VIII | Fig. 13 Case 2 轨迹；Table VII–VIII（图片表）Case 3 CCT；Sec. VI-D 统计 | 核对 Case 3 数值与笔误 |
| [pdf:p11] | Sec. VI-C, Sec. VII, Fig. 14–16 | Fig. 14 39 节点 10 IBR 图；Fig. 15 电压相角；Fig. 16 轨迹与结论 | 核对 39 节点拓扑与结论 |
| [pdf:p12] | References [1]–[17], Biographies | 17 篇文献（NERC、SIME、E-SIME 及算例来源 [12] [16] [17]）与作者简介 | 追溯算例与对标文献 |
