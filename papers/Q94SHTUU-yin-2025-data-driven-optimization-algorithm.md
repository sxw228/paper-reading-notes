# Data-Driven Optimization Algorithm for Unsaturated Soil Strength Models with Real-Time Sensor Communication in Slope Stability Assessment

**作者**：Chenghu Yin, Chuanyi Sui*
**出处**：Proceedings of the 7th International Conference on Innovative Data Communication Technologies and Application (ICIDCA-2025)
**年份**：2025
**DOI**：10.1109/icidca66325.2025.11280322
**Zotero key**：Q94SHTUU
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统非饱和土边坡稳定模型依赖室内静态参数，难刻画降雨入渗与地下水位波动等时变过程；实时物联网监测的含水率、基质吸力、孔隙水压与位移又受通信噪声、丢包和时延干扰 [pdf:p1–p3 Sec. I/III]。本文提出传感器通信增强自适应优化算法（SCDA），耦合动态强度模型、通信可靠性修正与多目标优化，动态估计与预测边坡安全系数（FS / FOS）[pdf:p1 Abstract] [pdf:p3–p4 Sec. III]。

### 方法机制
1. **SE-USSM 与有界归一化**：在有效应力理论引入时变强度参数与吸力效应函数 $\Psi(t)$，用 Cauchy 不等式对观测向量 $X=[\theta,\Delta h,u_w,d]$ 与权重 $Y$ 归一化为有界 $\Psi^*(t)$，抑制噪声放大 [pdf:p2–p3 Sec. III-A]。
2. **通信可靠性修正**：依时延、丢包率与噪信方差构造 $R_c(t)$，按 $X_{eff}=R_c\hat{X}$ 修正原始传感值 [pdf:p3 Sec. III-B]。
3. **信息熵加权优化（SCDA）**：以含水率、安全系数与位移误差加权平方和为目标 $J$，按通道信息熵动态赋权 $\alpha,\beta,\gamma$，结合多层演化策略迭代更新参数与 FS [pdf:p1 Abstract] [pdf:p3 Sec. III-C]。
4. **动态安全系数耦合**：融合动态 $c',\varphi'$、误差修正剪应力 $\tau_i$ 与基于 $R_c$ 的修正因子计算 $FOS(t)$ [pdf:p3–p4 Sec. III-D]。

### 精确边界条件
- **已验证范围**：自定义标准化采集模型生成的 30 天（720 h、1 h 间隔）单边坡仿真数据，覆盖第 168 h、456 h 两次强降雨脉冲下的全时段 FS 估计、失稳延迟、24 h 预测 MAE 及 $p_{loss}\in[0,0.2]$ 敏感性 [pdf:p4–p5 Sec. IV]。
- **显式前置条件**：已知 $\theta_r,\theta_s,h_c$，且可持续获取四维监测值、时延、丢包率、噪信方差及信息熵 [pdf:p2–p3 Sec. III]。
- **本文未涵盖或未报告**：无真实边坡实测及跨地质条件验证（列为后续工作 [pdf:p6 Sec. V]）；未报告边坡几何与岩土参数、雨强与历时、非含水率传感器数、默认通信噪声/时延/丢包值及仿真平台 [pdf:p4 Sec. IV-C]；未披露演化算子、种群规模、迭代数与耗时 [pdf:p3–p4 Sec. III-C/IV]；未定义 $K_\theta,K_{FS},s,m$、$v_{eff}$、$H_x$ 及式 (17)–(21) 中 $w_i,\eta,c_0,\alpha_c,\beta_c,\varphi_0,\alpha_\varphi,\delta$ 的定义与取值 [pdf:p3–p4 Sec. III-C–D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按页图像素还原，文本层公式存在错序）
- **SE-USSM 与 Cauchy 归一化** [pdf:p2–p3 Eqs. (1)–(7)]：
  $$\tau=c'+(\sigma-u_a\tan\varphi')+\Psi(u_a-u_w)\tan\varphi_b \tag{1}$$
  式 (2),(7)：$\Psi=\lambda_1\frac{\theta-\theta_r}{\theta_s-\theta_r}+\lambda_2\frac{\Delta h}{h_c}$，$\Psi^*=\frac{\sum_{i=1}^4\lambda_i x_i}{\sqrt{\sum x_i^2}\sqrt{\sum \lambda_i^2}}$。
- **通信可靠性模型**（Table I：$d(t)$ 时延、$p_{loss}$ 丢包率、$\sigma_n^2$ 噪声方差、$\sigma_x^2$ 信号方差、$\mu$ 衰减因子）[pdf:p3 Eqs. (8)–(9) / Table I]：
  $$X_{eff}=R_c\hat{X},\quad R_c=\exp(-\mu d)(1-p_{loss})\left(1-\frac{\sigma_n^2}{\sigma_n^2+\sigma_x^2}\right) \tag{8,9}$$
- **SCDA 目标与熵权**（$H_\Sigma=H_\theta+H_{FS}+H_v$）[pdf:p3 Eqs. (10)–(15)]：
  $$\min J=\sum_{t=1}^T[\alpha(\theta_{pred}-\theta_{eff})^2+\beta(FS_{pred}-FS_{eff})^2+\gamma(v_{pred}-v_{eff})^2] \tag{10}$$
  式 (11)–(15)：$\theta_{eff}=\theta_s+K_\theta(\theta_m-\theta_s)$，$FS_{eff}=FS_s+K_{FS}(FS_m-FS_s)$，$(\alpha,\beta,\gamma)=(H_\theta,H_{FS},H_v)/H_\Sigma$。
- **动态安全系数与修正** [pdf:p3–p4 Eqs. (16)–(22)]：
  $$FOS=\frac{c'A+\sum_{i=1}^N[\sigma_i-u_i\tan\varphi']}{\sum_{i=1}^N\tau_i}\Psi,\quad \Psi=\frac{\sum_i w_i}{[1+\exp(-\eta R_c)]N} \tag{16,17}$$
  式 (18)–(22)：$c'=c_0+\alpha_c\theta_{eff}+\beta_c u$，$\varphi'=\varphi_0+\alpha_\varphi\theta_{eff}$，$\tau_i=\tau_i^{meas}(1+\delta|\sigma_i^{pred}-\sigma_i^{eff}|)$，$RMSE=\sqrt{(FS_{pred}-FS_{true})^2/T}$（式 (22) 漏印求和号）。

### 实验配置
720 h（30 天、1 次/h）仿真时序，第 168 h、456 h 施加两次强降雨脉冲；IV-C 部署 4 个不同深度体积含水率传感器 [pdf:p4 Sec. IV-C]。对比 `Static`、`Raw`（丢包用前向填充与多传感均值融合）、`GA_Update`（图 3–4 简标 `GA`）、`SCDA_no_comm`（消融版）与 `SCDA`，24 h 预测增设 `Persistence` [pdf:p4–p5 Sec. IV-B/F/G]。

### 核心量化表

**表 2-1 全时段 FS 估计、失稳检测与 24 h 预测结果（Fig. 2–4 标值）** [pdf:p4–p5 Figs. 2–4]

| 方法 | RMSE (Fig. 2) | MAE (Fig. 2) | Event1/2 延迟(h) | 漏检 (Fig. 3) | 24 h MAE (Fig. 4) |
| --- | --- | --- | --- | --- | --- |
| `Static` | 0.2544 | 0.137 | missed / missed | 2 | Fig. 4 未单列 |
| `Persistence` | Fig. 2 未单列 | Fig. 2 未单列 | Fig. 3 未单列 | Fig. 3 未单列 | 0.124 |
| `Raw` | 0.020 | 0.016 | 0 / 0 | 0 | 0.148 |
| `GA_Update` (`GA`) | 0.025 | 0.020 | 0 / 0 | 0 | 0.156 |
| `SCDA_no_comm` | 0.020 | 0.016 | 0 / 0 | 0 | 0.147 |
| `SCDA` | 0.016 | 0.013 | 1 / 2 | 0 | 0.138 |

*注：Fig. 2 低值区蓝红标值轻度重叠；Fig. 3 中 `SCDA` Event2 柱高 2 h（顶部“2”贴图题下沿，与正文“1~2 hours”一致）[pdf:p4–p5 Figs. 2–3]。*

**表 2-2 通信丢包率敏感性 RMSE(FS)（Fig. 5 标值）** [pdf:p5–p6 Fig. 5]

| $p_{loss}$ | 0 | 0.05 | 0.10 | 0.15 | 0.20 |
| --- | --- | --- | --- | --- | --- |
| `Raw` | 0.02026 | 0.02029 | 0.02017 | 0.02032 | 0.02030 |
| `SCDA` | 0.01595 | 0.01585 | 0.01614 | 0.01705 | 0.01817 |

### 原稿口径微差与排印注记
- **24 h 预测降幅**：摘要称相对 GA 的 MAE 降约 17.8% [pdf:p1 Abstract]；按 Fig. 4（0.156 vs 0.138）实为 11.54%，且 `Persistence`（0.124）低于 SCDA [pdf:p5 Fig. 4]。
- **全时段相对降幅**：摘要称较前法降约 21.4%（近于 Fig. 5 零丢包 0.02026→0.01595 的 21.27%），并称“较静态低 40% 以上” [pdf:p1 Abstract]；按 Fig. 2（0.2544 vs 0.016）实降 93.7% [pdf:p4 Fig. 2]。
- **传感器数**：Fig. 1 绘地表 N1–N10、地下 N11–N16 共 16 节点 [pdf:p1 Fig. 1]；IV-C 仅述 4 个含水率传感器，未说明对应关系 [pdf:p4 Sec. IV-C]。
- **符号与排印**：$d(t)$ 兼指位移与时延 [pdf:p3 Sec. III-A–B]；$\Psi(t)$ 兼指吸力函数与通信修正因子 [pdf:p2–p4 Eqs. (1)–(17)]；式 (1)/(16) 括号印作 $(\sigma-u_a\tan\varphi')$ [pdf:p2–p3 Eqs. (1)/(16)]；IV-B 误印“MAE(FS) and MAE(FS)” [pdf:p4 Sec. IV-B]；Fig. 2–4 横轴印作 `SCDA\_no\_comm`、`GA\_Update` [pdf:p4–p5 Figs. 2–4]；Ref. [20] 留未渲染 LaTeX [pdf:p6 Ref. 20]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页（印刷页） | 核心资产 | 主要展示内容 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1 Fig. 1] (374) | Abstract、Sec. I、Fig. 1 | 题录、四项摘要指标、传感器拓扑图（N1–N16） | 核验题录、摘要口径与拓扑节点 |
| [pdf:p2 Eqs. (1)–(3)] (375) | Sec. II–III-A、式 (1)–(3) | 传感通信综述 [6]–[13]、SE-USSM 与 Cauchy 不等式 | 核对式 (1)–(3)（文本层错序） |
| [pdf:p3 Table I] (376) | Sec. III-A–D、式 (4)–(16)、Table I | Cauchy 归一化、$R_c$ 与 Table I、SCDA 目标与熵权、FOS | 核对核心公式、Table I 与符号复用 |
| [pdf:p4 Fig. 2] (377) | Sec. III-D/IV-A–E、式 (17)–(22)、Fig. 2 | 参数/剪应力修正、实验配置、RMSE 式、全时段 Fig. 2 | 核对实验参数、式 (17)–(22) 与 Fig. 2 |
| [pdf:p5 Figs. 3–5] (378) | Sec. IV-E–G、Fig. 3–5 | 失稳延迟 Fig. 3、24 h 预测 Fig. 4、丢包 Fig. 5 | 核验 Fig. 3–5 精确值与 17.8% 差异 |
| [pdf:p6 Sec. V–VI] (379) | Sec. IV-G 尾、Sec. V–VI、Ref. [1]–[26] | 丢包收尾、结论与未来工作、基金号、Ref. [1]–[26] | 核对边界声明、资助信息与引文 |
| [pdf:p7 Ref. 27] (380) | Ref. [27] | 最后一条参考文献 [27] 及会议页眉页脚 | 确认全文物理页数闭环 |
