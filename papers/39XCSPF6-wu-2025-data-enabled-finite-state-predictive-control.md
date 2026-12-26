# Data-Enabled Finite State Predictive Control for Power Converters via Adaline Neural Network

**作者**：Wenjie Wu, Lin Qiu, Xing Liu, Jien Ma, Jose Rodriguez, and Youtong Fang
**出处**：IEEE Transactions on Industrial Electronics, vol. 72, no. 3, pp. 2244–2253, Mar. 2025
**年份**：2025
**DOI**：10.1109/tie.2024.3413837
**Zotero key**：39XCSPF6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统 FCS-MPC 依赖 $R_g,L_g,C_{dc}$ 与权重 $\theta_n$，参数漂移及未建模动态会恶化预测甚至失稳 [pdf:p1–p4 Sec.I–II]；既有无模型法受灵活性或先验增益限制，既有无电容 CVB 在小矢量少用时难限压 [pdf:p2 Sec.I] [pdf:p5 Sec.III-C]。本文针对三相 3L-NPC 提出在线数据驱动无参数预测控制 [pdf:p1–p2 Sec.I]。
- **方法机制**（总框图 [pdf:p5 Fig.5]）：
  1. **FFDL 模型**：$\alpha\beta$ 轴取 $n_y$ 步历史电流增量与 $n_u$ 步电压增量构向量 $\Delta H_{\alpha/\beta}(k)$，由有界伪梯度 $\Xi_{\alpha/\beta}(k)$ 线性预测下拍电流，取代物理模型 [pdf:p4 Eq.(9)–(11)] [pdf:p6 Eq.(19)]。
  2. **Adaline + 自适应 NLMS**：以 $\Delta H$ 为输入、$\Xi$ 为权重拟合实测电流增量 [pdf:p4 Fig.3]，以 NLMS 与指数步长 $\mu$ 在线更新 $\Xi(k)$ [pdf:p5 Eq.(13)–(16)]。
  3. **带可调上界 $\bar{v}_n$ 的无参数 CVB**（取消 $C_{dc},\theta_n$）：$|v_n|\le\bar{v}_n$ 时先在 19 独特矢量最小化 $J_i$，大/中矢量直出，小矢量在 2 冗余态最小化 $J_v$，零矢量在 3 冗余态最小化 $J_0$；$|v_n|>\bar{v}_n$ 时先在全 27 态最小化 $J_v$ 筛候选集，再最小化 $J_i$ [pdf:p5 Fig.4] [pdf:p6 Eq.(17)–(18)]。
- **精确边界条件**：
  - **已验证范围**：三相 3L-NPC 逆变器对称 RL 负载（$T_s=100\mu$s, 50Hz）；含理想稳态、电感负失配（仿真 50% 标称，实验 4.4mH）、二维摄动（$\Delta L_g\in[-60\%,0\%],\Delta R_g\in[-60\%,+40\%]$）、$(n_y,n_u)\in\{1..5\}$ 扫参、阶跃暂态与 CVB 限幅 [pdf:p5–p9 Sec.IV]。
  - **显式前置条件**：基线假设理想开关 [pdf:p3 Sec.II-A]；需实时采测三相电流与上下电容电压并缓存 I/O 增量 [pdf:p4–p5 Sec.III]；设 $\|\Xi(k)\|<b$ [pdf:p4 Sec.III-B]；需设 $(n_y,n_u)$、$\bar{v}_n$ 及 $k_1,k_2\in\mathbb{R}$ [pdf:p5–p7 Sec.III–IV]。
  - **本文未涵盖或未报告**：未报 $k_1,k_2$ 数值、$\Xi(0)$ 初值及 Eq.(15) 防除零项 [pdf:p5 Sec.III-B]；无稳定性/收敛性证明 [pdf:p4–p6 Sec.III]；未报 DSP 耗时、算力及开关频率 [pdf:p7–p9 Sec.IV]；实验未单列 THD 与 Fig.13 阶跃值，失配实验未纳 [21] 完整法 [pdf:p8–p9 Sec.IV]；未涉电机反电势、并网、不平衡、$\Delta L_g>0$、延时或死区 [pdf:p3 Fig.1] [pdf:p7–p9 Sec.IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 物理基线：$\Delta i_{\alpha\beta}(k+1)=-\frac{R_gT_s}{L_g}i_{\alpha\beta}(k)+\frac{T_s}{L_g}u_{\alpha\beta}(k)$，$v_n=\frac{u_l-u_p}{2}$，$\Delta v_n(k+1)=\frac{T_s}{2C_{dc}}i_n(k)$，传统代价 $\min\|i^*_{\alpha\beta}-i_{\alpha\beta}\|_2^2+\theta_n|v_n|$ [pdf:p3 Eq.(3)–(8c)]。
  - FFDL 与 NLMS：$i_{g\alpha/\beta}(k+1)=i_{g\alpha/\beta}(k)+\Xi_{\alpha/\beta}^\top\Delta H_{\alpha/\beta}|_{u_{j\alpha/\beta}}(k)$，$e_z=\Delta i_g-\Xi^\top\Delta H$，$\Xi(k)=\Xi(k-1)+\frac{\mu e_z\Delta H}{\Delta H^\top\Delta H}$，$\mu=k_1(1-e^{-k_2 e_z^2})$ [pdf:p4–p6 Eq.(9)–(19)]。
  - CVB 代价：$J_i=\|i^*_{\alpha\beta}-i_{\alpha\beta}\|_2^2$，$J_v=\mathrm{sign}(v_n)\mathrm{sign}(i_n)$，$J_0=\|\Delta S_{abc}\|_2^2$ [pdf:p5–p6 Fig.4]。
- **平台与参数**：Vincotech IGBT `10-FZ07NIA050SM-P925F58`，RTU-BOX 206（`TMS320C28377D` DSP）[pdf:p7 Fig.11] [pdf:p9 Sec.IV]。仿真/实验：$R_g=7.5/3\Omega$，$L_g=10/10$mH，$C_{dc}=2700\mu$F，$T_s=100\mu$s，$V_{dc}=300/120$V，$f=50$Hz [pdf:p5 Table I]。传统与 ESO[14] 取 $\theta_n=1$；本文取 $n_y=1,n_u=3$，$\bar{v}_n=0.2$V（仿真）/1V（实验）；对比 [21] 时移除观测器 [pdf:p6–p9 Sec.IV]。

| 工况 | 对比方案与量化指标 | 定位 |
|---|---|---|
| 仿真稳态（300V） | 传统 `11.94A/2.41%`；ESO[14] `11.99A/2.25%`；DD[21] `12.01A/2.44%`；**Proposed** `11.98A/2.24%`（基波/a相THD） | [pdf:p6 Fig.6] |
| 仿真失配（50%$L_g$） | 传统失配 `6.45%`；传统匹配(5mH) `5.02%`；ESO[14] `4.77%`；DD[21] `4.51%`；**Proposed** `4.09%`（THD） | [pdf:p7 Fig.7] |
| 摄动与$(n_y,n_u)$ | $\Delta L_g\in[-60\%,0\%],\Delta R_g\in[-60\%,+40\%]$（未单列值）：**Proposed** 最低；$(1,1)$ 误差最大，$>3$ 饱和，选 $(1,3)$ | [pdf:p7–p9 Fig.8–9] |
| 仿真CVB（12→20A） | 传统与 [21] 阶跃后 $v_n$ 纹波放大，**Proposed** 将 $v_n$ 限在阈值附近（未单列峰峰值） | [pdf:p7 Fig.10] |
| 实验稳态/失配（4.4mH） | 未单列 THD；示波器与 0–10kHz FFT 示失配下传统畸变明显，**Proposed** 优于传统与 ESO | [pdf:p8 Fig.12] |
| 实验暂态与CVB | 未单列调节时间与纹波数；频率/幅值阶跃快，比 [21] 电容电压纹波更小并受 $\bar{v}_n=1$V 约束 | [pdf:p8 Fig.13–14] |

> **原稿口径注记**：① Fig.12/13/14 图题标电流 `10A/div`、`4A/div`、`10A/div`，而示波器屏显与纵轴实为 `5.00A/`（$\pm20$A）、`2.00A/`（$\pm8$A）与 `5.00A/`（$\pm20$A），引用须核对原图刻度 [pdf:p8 Fig.12–14]；② 式(5) 写 $i_n=|S_a|i_a+|S_b|i_b+|S_c|i_c$，式(8a) 写 $\theta_n$ 而 p4 写 $\theta$，式(9)/(19) 写 $i_{g\alpha/\beta}$ 而式(10)/(18) 写 $i_{\alpha/\beta}$ [pdf:p3–p6 Sec.II–III]；③ 文本层丢上划线致 $\bar{v}_n$ 呈 `vn`，式(17) 正文未写最小化而 Fig.4 标 $\min_{S_{1\sim27}}J_v$ [pdf:p5–p6 Fig.4]；④ Fig.10 底端刻度印 `-0.15`（上方 1.5 至 -1），p9 写 `current voltage ripples`，结论称分裂电容为 `floating capacitor` [pdf:p7–p9 Sec.IV–V]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名/作者/摘要 | TIE 2025 卷期出版信息、资助、模型依赖背景 | 核对元数据与声明 |
| [pdf:p2 综述] | Sec.I 综述 | 参数辨识、ESO、LUT、超局部与 DL 综述 | 梳理相对 [14]、[21] 定位 |
| [pdf:p3 模型] | Fig.1–2, Eq.(1)–(8c) | 3L-NPC 电路、27 矢量、物理方程与代价 | 核查建模与式(5) |
| [pdf:p4 FFDL] | Fig.3, Eq.(9)–(12) | Adaline 结构、FFDL、$\Delta H$ 与 $\Xi$ | 核对回归向量与网络 |
| [pdf:p5 架构] | Fig.4–5, Table I, Eq.(13)–(16) | CVB 流程、总框图、参数表、NLMS 与 $\mu$ | 复现架构与参数 |
| [pdf:p6 稳态] | Fig.6, Eq.(17)–(19) | 4 方案仿真稳态波形与 FFT（含 THD） | 提取稳态基准值 |
| [pdf:p7 鲁棒] | Fig.7–11 | 50% 失配 THD、摄动面、扫参、CVB、台架 | 查核失配 THD 与台架 |
| [pdf:p8 实验] | Fig.12–14 | 示波器截屏（稳态、失配 FFT、阶跃、CVB） | 核查实测与刻度差异 |
| [pdf:p9 结论] | Sec.IV–V, Ref[1]–[14] | IGBT/DSP 型号、$\bar{v}_n=1$V、分析与结论 | 核实平台与结论 |
| [pdf:p10 文献] | Ref[15]–[24]、简历 | 后半参考文献（含前作 [21]）与作者简历 | 追踪前作与团队 |
