# Data-Driven Warm-Start for Real-Time Deep Learning Model Predictive Control in Rotary Kilns

**作者**：Xiaoming Wang, Chaobo Zhang, Yiqi Liu, Xiaojun Liang, Chunhua Yang, Weihua Gui
**出处**：2025 IEEE 26th China Conference on System Simulation Technology and its Applications (CCSSTA)
**年份**：2025
**DOI**：10.1109/ieeeconf65522.2025.11137328
**Zotero key**：IHR4UK2P
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
氧化锌回转窑强非线性、大惯性、多变量耦合，需调燃料流量、窑转速与一次风将窑尾温度（KTT）控在 580–650°C 以保反应区 1100–1300°C [pdf:p2 Sec. II]。DL-MPC 建模强但高维非凸滚动优化慢；纯代理策略缺闭环精调易累积稳态误差 [pdf:p1–p3 Sec. I–II]。本文提数据驱动热启动 MPC（DDWS-MPC）平衡精度与在线迭代效率 [pdf:p1 Abstract] [pdf:p2 Sec. I]。

### 方法机制
框架含离线训练与在线推理两阶段 [pdf:p3 Fig. 2, Sec. III.A]：
1. **离线双模型训练**：由历史状态 $y_{k-H_y+1:k}$、历史控制 $u_{k-H_u+1:k}$ 与未来参考 $y_{\mathrm{ref}\,k+1:k+H_p}$ 训练预测模型 $f_{\mathrm{NARX}}$（LSTM）与策略模型 $f_\theta$（单层 LSTM），后者以 MSE 加控制梯度平滑正则损失输出初值 $u_{\mathrm{init}}$ [pdf:p3 Fig. 2, Eqs. (2)–(5)] [pdf:p4 Sec. IV.A]。
2. **在线残差优化**：由 $f_\theta$ 生成 $u_{\mathrm{init}}$，以 $u^*=u_{\mathrm{init}}+\Delta u^*$ 在信赖域 $\|\Delta u\|_2\le\delta$ 与可行域 $\mathcal{U}$ 内梯度精调，借预测模型雅可比 $C=\partial y/\partial u$ 反传梯度 [pdf:p3 Eq. (6)] [pdf:p4 Eqs. (7)–(9)]。
3. **硬约束与自适应信赖域**：用投影 $\mathrm{Proj}_{\mathcal{U}}[\cdot]$ 与限幅 $\mathrm{clip}(u,u_{\min},u_{\max})$ 保障执行器边界，并按梯度范数指数衰减更新 $\delta$ [pdf:p4 Eqs. (8), (10)–(11)]。

### 精确边界条件
- **已验证范围**：$4.8\times 75\text{ m}$ 回转窑 30 天数据（1 min 采样、43,200 样本，筛窑转速 $20\pm10\%$ Hz、一次风 $175\pm5$ Kpa 变料段）；含 $H_p\in\{5\text{–}30\}$ 阶跃敏感性、$H_p\in\{5,10\},H_c=1$ 周期跟踪波形及两组停止条件下三模型对比 [pdf:p4–p5 Sec. IV, Tables I–II, Figs. 3–4]。
- **显式前置条件**：离线需足量历史最优控制序列 $u^*$ 训练 $f_\theta$；在线需预测模型可微雅可比 $C$；主实验固定 $H_c=1$ 且 $u_2,u_3$ 位于窄幅工况 [pdf:p3–p5]。
- **本文未涵盖或未报告**：未报计算硬件、软件框架及真实挂钟耗时（ms/s），效率仅以迭代数衡量；未报 $Q,R,\lambda,\delta_0,\beta$ 取值与消融；未报预测 LSTM 层数、离线精度/训练耗时及标签 $u^*$ 来源；未明示现场或仿真闭环，未测模型失配与扰动，无稳定性/递归可行性证明；未定义 `Avg Err` 公式，曲线仅绘 KTT 与 $u_1$ [pdf:p3–p5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **动态、热启动策略与损失** [pdf:p3 Eqs. (1)–(5)]：$y(k)=f(y(k-1),\dots,y(k-H_y),u(k-1),\dots,u(k-H_u))$；$\hat{u}_{k+1:k+H_c}=f_\theta(y_{k-H_y+1:k},u_{k-H_u+1:k},y_{\mathrm{ref}\,k+1:k+H_p})$；$\mathcal{L}=\mathcal{L}_{\mathrm{MSE}}+\lambda\frac{1}{N}\sum_{i=1}^N\|\nabla u^{(i)}\|_F^2$。
- **残差优化、梯度与信赖域** [pdf:p3 Eq. (6)] [pdf:p4 Eqs. (7)–(11)]：$u^*=u_{\mathrm{init}}+\Delta u^*$，$\min_{u^*}\sum_{i=1}^{H_p}\|y_{k+i|k}-y_{\mathrm{ref}}\|_Q^2+\sum_{j=1}^{H_c}\|u_{k+j}\|_R^2$，s.t. $y_{k+i|k}=f_{\mathrm{NARX}}(y_{k-H_y+1:k},u_{k-H_u+1:k-1},u_{\mathrm{init}})$、$\|\Delta u\|_2\le\delta$、$u\in[u_{\min},u_{\max}]$；$u^{(i+1)}=\mathrm{Proj}_{\mathcal{U}}[u^{(i)}-\eta\nabla_u J^{(i)}|_{u^{(i)}}]$，$\nabla_u J=2\sum_{i=1}^{H_p}C^\top Q(y_{k+i|k}-y_{\mathrm{ref}})+2\sum_{j=1}^{H_c}Ru_{k+j}$；$u_{\mathrm{final}}=\mathrm{clip}(u,u_{\min},u_{\max})$，$\delta=\delta_0\exp(-\beta\|\nabla_u J(y,u)\|_2)$。

### 实验配置
- **数据与变量**：30 天 / 1 min / 43,200 样本，80%-10%-10% 划分；$y\in 580\text{–}650^\circ\mathrm{C}$，$u_1\in[0,20]$ Hz，$u_2\in[0,30]$ Hz（$20\pm10\%$ Hz），$u_3\in[0,190]$ Kpa（$175\pm5$ Kpa）[pdf:p4 Table I, Sec. IV.A]。
- **训练与控制**：预测 LSTM（层数未报）与策略单层 LSTM 均 64 隐单元；离线 Adam（初学率 0.01，每 100 迭代减半，共 500 迭代）；在线 $H_u=H_y=3$、$H_p=10$、$H_c=1$，Adam lr=0.1；基线 `DL-MPC1`（无热启动）、`DL-MPC2`（上一拍初值）[pdf:p4–p5 Sec. IV.A–C]。

### 核心量化表（Table II 复核 [pdf:p5]；Cond. 1: Max Iter.=100, $\Delta J_k<10^{-4}$；Cond. 2: Max Iter.=500, $\Delta J_k<10^{-6}$）
| 终止条件 | 模型 | ISE | IAE | RMSE | Avg Iter. | Avg Err |
|---|---|---|---|---|---|---|
| Cond. 1 | `DL-MPC1` | 372.088 | 272.666 | 1.112 | 79.854 | 0.224 |
| Cond. 1 | `DL-MPC2` | 305.524 | 241.826 | 1.007 | 41.422 | 0.099 |
| Cond. 1 | `DDWS-MPC` | 294.303 | 239.370 | 0.989 | 49.515 | 0.088 |
| Cond. 2 | `DL-MPC1` | 294.145 | 239.387 | 0.989 | 170.080 | 0.089 |
| Cond. 2 | `DL-MPC2` | 294.182 | 239.415 | 0.989 | 175.163 | 0.089 |
| Cond. 2 | `DDWS-MPC` | 294.060 | 239.335 | 0.988 | 152.053 | 0.090 |

> **原稿口径微差并列注记**：(1) p5 导语称 `under three conditions`，Table II 实列 2 组条件×3 模型 [pdf:p5 Sec. IV.C]；(2) Cond. 1 内 `DDWS-MPC` 较 `DL-MPC1` 少 38% 迭代（49.515 vs. 79.854），多于同条件 `DL-MPC2`（41.422，ISE 较高）；“71% 迭代缩减”系跨条件对比——Cond. 1 `DDWS-MPC`（49.515，ISE=294.303）对比 Cond. 2 近同精度 `DL-MPC1`/`DL-MPC2`（170.080/175.163），同在 Cond. 2 下三者为 152.053 vs. 170.080/175.163 [pdf:p1 Abstract] [pdf:p2 Sec. I] [pdf:p5 Table II]；(3) 式 (8) 为固定步长投影梯度下降，Sec. IV.A 在线用 Adam（lr=0.1）；式 (7) 预测输入写 $u_{\mathrm{init}}$ 且记 $f_{\mathrm{NARX}}$，实验用 LSTM [pdf:p4]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产编号 | 主要展示内容 | 建议直看场景 |
|---|---|---|---|
| `[pdf:p1]` | 题名、作者、Abstract、Sec. I | CCSSTA 2025 出处、资助、38%/71% 指标及背景 | 核对作者/通讯作者、出处与摘要口径 |
| `[pdf:p2]` | Fig. 1；Sec. I–II | 回转窑工艺示意图、三大贡献与 KTT 温度区间 | 查回转窑物理结构与 580–650°C 边界 |
| `[pdf:p3]` | Fig. 2；Eqs. (1)–(6)；Sec. III.A–C | 离线/在线双阶段总框图及式 (1)–(6) | **必看原图**：Fig. 2 内嵌公式文本层错乱，须核信号流 |
| `[pdf:p4]` | Table I；Fig. 3；Eqs. (7)–(11)；Sec. IV.A–B | 式 (7)–(11)、Table I、超参及 $H_p\in\{5\text{–}30\}$ 阶跃曲线 | 核对约束、超参与不同 $H_p$ 动态权衡 |
| `[pdf:p5]` | Table II；Fig. 4；Sec. IV.B–C、V、Refs [1]–[10] | Table II 量化总表；Fig. 4（$H_p=10/5, H_c=1$）波形；结论 | **核心证据页**：复核 Table II、38%/71% 口径与抑振曲线 |
| `[pdf:p6]` | References [10]（续）–[16] | 其余参考文献（含同团队 TII / EAAI 前序工作 [5], [16]） | 追踪同团队前序预测与 DL-MPC 论文 |
