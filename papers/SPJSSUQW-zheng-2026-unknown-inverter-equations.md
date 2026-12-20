# Discovering Unknown Inverter Governing Equations via Physics-Informed Sparse Machine Learning

**作者**：Jialin Zheng, Ruhaan Batta, Zhong Liu, Xiaonan Lu
**出处**：IEEE TPEL（源 PDF 为 arXiv:2602.16166v1 稿，对应期刊 IEEE TPEL，未印卷期与 DOI）
**年份**：2026
**DOI**：10.1109/tpel.2026.3708624
**Zotero key**：SPJSSUQW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题** `[pdf:p1–p3 Sec. I–II]`：并网逆变器（GFL/GFM）控制黑箱化，制约特征值与大信号稳定分析。阻抗辨识限局部 LTI；符号回归依赖基库完备且畏噪；纯 NN/Neural ODE 不可解释且易失真极点。
- **方法机制（PISML）** `[pdf:p3–p6 Sec. III, Fig. 2–6]`：① **稀疏主干**：建含线性状态、积分状态与双线性功率的物理库 $\Theta$，稀疏回归提骨架；② **神经残差 ODE**：MLP 参数化连续残差，叠加主干经自适应 ODE 积分并由伴随法训练；③ **多尺度训练（PISML-Phy）**：联优轨迹误差、自动微分雅可比扰动一致性与稀疏惩罚，校正极点并防神经分支吞并主干；④ **符号蒸馏**：用神经残差生无噪数据，在扩展库 $\Theta_{ext}$ 二次稀疏回归合为白箱 ODE。
- **精确边界** `[pdf:p3–p13]`：
  - **已验证**：单机 13 阶下垂 LCL-GFM（[38]，标准/饱和）、9–30 轨迹效率（NODE 64 条）、无滤波加噪（至 20 dB）、$u=0.8$ 与 $[0.2,1.2]$ p.u. 谱评估、蒸馏压缩，及 1 目标+2 解析 GFM 的 3 节点微网阶跃与根轨迹 `[pdf:p6–p12]`。
  - **前置条件**：须测 13 维全状态 $x$、输入 $u$ 与扰动对 $(\Delta x,\Delta\dot{x})$；预设 $\Theta,\Theta_{ext}$ 并在 PCC 施暂降与相角跳 `[pdf:p3–p7]`。
  - **未涵盖/未报告**：未测 GFL/PLL、VSM 或非结构化故障；未逐项定义 13 状态/非线性基，未印蒸馏方程与系数；未报 HIL 步长、建模层级（开关/平均）、ODE 求解器/步长、$\lambda_{pert}/\lambda_{sparse}$、蒸馏算法/阈值、耗时、重复次数/方差、饱和阈值、3 节点误差与 DSP 实测；Tab. VII 未标单位，未区分 Fig. 17/18 改参量与阶跃值 `[pdf:p5–p13]`。

## 2. 关键公式、实验配置与核心量化表

- **核心公式** `[pdf:p2–p6]`：$\dot{x}=[f_{phy};f_{ctrl}]^T$ `[pdf:p2 Eq. (1)]`；$\Theta=[1,x_{1..n},\xi_{1..m},v_di_d+v_qi_q,v_qi_d-v_di_q]$（$\xi=\int(x_{ref}-x)dt$），$\min_\Xi 0.5\|\dot{X}-\Theta\Xi\|_F^2+\lambda\|\Xi\|_1$ `[pdf:p4 Eq. (7)–(9)]`；$\hat{x}=x_0+\int(\Theta\Xi+N)d\tau$，$L_{traj}=\frac{1}{K}\sum\|\hat{x}-x_{meas}\|_2^2$ `[pdf:p5 Eq. (13)–(14)]`；$L_{total}=L_{traj}+\lambda_{pert}L_{pert}+\lambda_{sparse}\|\Xi\|_1$，$J=\Xi^T\partial\Theta/\partial x+\partial N/\partial x$，$L_{pert}=\|\Delta\dot{x}-J\Delta x\|_F^2$；$y_j=N(x_j;\theta^*)$，$\hat{f}_{final}=\Theta\Xi^*+\Theta_{ext}\Xi_{resid}^*$ `[pdf:p6 Eq. (15)–(19)]`。
- **实验与拓扑**：Typhoon HIL404×3 & HIL604 + 3 控制器，示波器 10 kHz 采集，A100 训练 `[pdf:p7 Fig. 7]`。单机 500 kVA/480 V/60 Hz，$V_{dc}$→GFM→LCL→PCC→$R_g$→电网：$L_f/R_f/C_f/R_d/L_g/R_g=0.10/0.02/0.05/0.05/0.05/0.01$ p.u.，$m_p=m_q=0.05$，$\omega_c=10\pi$ rad/s，$K_{pV}/K_{iV}=0.8/3.0$，$K_{pC}/K_{iC}=0.2/4.0$；12 轨迹训练（相角跳 5°–10°），OOD 0.02 s 跌至 0.4 p.u. `[pdf:p7–p8 Tab. I]`。四法：Std SINDy（2 阶~120 项，STLSQ 0.005，MinMax）；Mod-SINDy（物理库，Ridge $10^{-6}$，MinMax）；NODE 与 PISML 残差均用 MLP 14→128→128→13、LayerNorm、AdamW、OneCycle 0.005、50 ep（前者 Tanh/MSE/StdScaler；后者 Dropout 0.05/WD $10^{-3}$、激活未单列，主干物理库+Ridge 0.1）`[pdf:p7 Tab. II]`。3 节点（Fig. 16, Tab. VII）：VSC1（PISML）与 VSC2/3（解析）经 LCL 接 3 母线经 $Z_{12/23/31}$ 成三角形，母线 1 接 RL 载；GFM1/2/3 $m_p=0.03/0.06/0.05$，$K_{pV}=1.6/2.0/1.4$，$K_{iV}=3/4/2$，$K_{pC}=0.5/0.3/0.4$，$K_{iC}=4$；线 0.01/0.001，载 0.9/0.4358，0.02 s 阶跃 `[pdf:p11–p12]`。

**表 A：相对 L2 误差（Tab. III，IOD 0–0.02s/OOD 0.02–0.04s）与 $u=0.8$ 谱 WD（Tab. IV）** `[pdf:p8–p9]`

|方法|Std IOD|Std OOD|Sat IOD|Sat OOD|WD(轨迹)|倍数|
|---|---|---|---|---|---|---|
|Std SINDy|29.65%|150.36%|207.63%|934.63%|120.5296(9)|544.1×|
|Mod-SINDy|7.10%|90.83%|68.47%|483.03%|83.8019(9)|378.3×|
|Pure NODE|6.48%|104.82%|6.26%|120.29%|168.4744(64)|760.6×|
|PISML(IV无约束)|0.59%|1.94%|0.92%|2.95%|75.6735(12)|341.6×|
|PISML-Phy|未单列|未单列|未单列|未单列|0.2215(12)|1.0×|

**表 B：扫压误差（%，Tab. V）** `[pdf:p11]`

|$u$|0.2|0.4|0.6|0.8|1.0|1.2|Avg|
|---|---|---|---|---|---|---|---|
|Hyb $P/v_d$|0.6371/0.4884|0.3653/0.2174|0.1430/0.8854|0.3493/1.0561|0.8709/0.1849|0.1823/0.3840|**0.4246/0.5360**|
|Dis $P/v_d$|0.1457/1.0081|0.2086/1.5530|0.4157/1.3209|0.4206/0.0521|0.4034/0.7935|1.8943/0.6020|**0.5814/0.8883**|

Tab. VI：NODE（黑箱，不稳定，~5,000+）、PISML-Phy（灰箱，低误差，~5,000+，均不可解析）、Distilled（白箱，低误差，<50 系数，可解析；精确参数/时延未单列）`[pdf:p11 Tab. VI]`。

- **原稿微差**：① 题名 Sparse vs Fig. 2 Symbolic；Eq. (9)/(15) 写 $\ell_1$、Tab. II 主干 L2 Ridge(0.1)；Fig. 3 漏印 $\dot{X}$ 点 `[pdf:p3–p7]`。② 训练压 IV-A 0.8–1.0、IV-B [0.8,1.2]；扫压 IV-E/Fig. 14 写 0.2–1.0、Tab. V 含 1.2，正文记 0.8883% 为 0.88% `[pdf:p7]` `[pdf:p10–p11]`。③ Tab. IV 表注误称 trajectory distribution，实为谱 WD（“降>340×”源于此）；正文称压缩 >250×，Tab. VI 标 ~5,000+ 对 <50 `[pdf:p9–p13]`。④ Fig. 13 称柱图实为散点；Fig. 17/18 图注同文，(a) 0.01s/div 常规图、(b) 0.005s/div(100/150 A/div) 示波器风，与图注 a=HIL/b=仿真相异；IV-F 称扫 $K_{pV}/K_{iV}$，Fig. 19 实扫 GFM2 $K_{pV}$ 与 GFM3 $K_{pC}$ `[pdf:p10]` `[pdf:p12]`。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容|回查重点|
|---|---|---|---|
|[pdf:p1]|首页/Sec.I|题名、作者、arXiv、摘要引言|版本/口径|
|[pdf:p2]|Fig.1/Eq.(1)|黑箱示意、贡献与方程|状态划分|
|[pdf:p3]|Fig.2/Eq.(2)–(6)|PISML 框图、公式与库|流向/命名|
|[pdf:p4]|Fig.3/Eq.(7)–(10)|SINDy 示意、领域库与残差|基项/笔误|
|[pdf:p5]|Fig.4–5/Eq.(11)–(14)|残差 ODE、联合训练与损失|并联/伴随|
|[pdf:p6]|Fig.6/Eq.(15)–(19)|蒸馏框图、雅可比与算例|雅可比/蒸馏|
|[pdf:p7]|Fig.7/Tab.I–II|单机电路、HIL 实物与超参|必查：接线/Ridge|
|[pdf:p8]|Fig.8–9/Tab.III|标准/饱和轨迹与误差表|OOD/原数|
|[pdf:p9]|Fig.10–11/Tab.IV|效率/SNR 与 WD 表|噪声/表注|
|[pdf:p10]|Fig.12–13|5 法 $v_d$、极点与 WD|必查：极点/散点|
|[pdf:p11]|Fig.14–16/Tab.V–VI|热图、蒸馏、Pareto、3 节点|必查：矩阵/拓扑|
|[pdf:p12]|Fig.17–19/Tab.VII|3 节点参数、阶跃与根轨迹|必查：标度/扫参|
|[pdf:p13]|Sec.V/Ref[1]–[38]|结论、展望与 38 文献|边界/文献[38]|
