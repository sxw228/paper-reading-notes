# Real-Time Surrogate Modeling for Fast Transient Prediction in Inverter-Based Microgrids Using CNN and LightGBM

**作者**：Osasumwen Cedric Ogiesoba-Eguakun, Kaveh Ashenayi, Suman Rath
**出处**：arXiv preprint arXiv:2603.29255v1 [eess.SY]
**年份**：2026
**DOI**：10.48550/arXiv.2603.29255
**Zotero key**：IZFCMVP8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题
逆变器主导微电网因电力电子控制环路引入高速暂态响应，需微秒级电磁暂态（EMT）仿真捕捉高频动态与控制交互，但 EMT 计算开销大、难以满足实时监测与紧急响应需求 [pdf:p1 Sec. I]。现有电力系统数据驱动代理研究多用低分辨率或稳态数据、扰动场景有限、缺乏噪声与通信延迟等分布外（OOD）测试及相对 EMT 的耗时基准 [pdf:p2 Sec. II] [pdf:p3 Table I]。本文面向 10 台分布式电源（DG）并网逆变器微电网，构建并评估 CNN 与 LightGBM 实时代理框架，考察不同物理属性目标变量的模型适配差异、OOD 鲁棒性与加速比 [pdf:p1 Abstract] [pdf:p2 Sec. I]。

### 1.2 方法机制
1. **EMT 数字孪生与数据集**：采用 MATLAB 与 Simulink 搭建的 10 台 DG 并网微电网 EMT 模型 [pdf:p2 Sec. III.A]。每台 DG 含分布式能源、直流母线电容、PWM 开关 VSI、LCL 滤波器、耦合变压器及局部控制器，10 台结构相同 [pdf:p2 Sec. III.A] [pdf:p4 Fig. 1]。采集 38 通道同步量测（三相电压电流、有功无功、频率），覆盖 11 种场景：正常运行、负荷阶跃、电压暂降、斜坡扰动、频率斜坡、发电机跳闸、联络线断开、无功扰动、单相接地故障、测量噪声注入及通信延迟 [pdf:p3 Sec. III.B] [pdf:p4 Fig. 2]。
2. **特征工程与滑窗**：计算合成电压幅值 $V_{\text{mag}}$ 及总有功 $P_{\text{total}}$、总无功 $Q_{\text{total}}$；全部输入经标准化缩放后，按窗长 $W$、步幅 $S$ 切分为多变量滑窗 $X_t \in \mathbb{R}^{W \times d}$ [pdf:p3–p4 Sec. III.C] [pdf:p5 Sec. IV.B] [pdf:p7 Algorithm 1]。
3. **双分支与混合代理**：对 $V_{\text{mag}}$、$f_{\text{DG1}}$、$P_{\text{total}}$、$V_{\text{dip}}$ 分别训练单输出回归器 [pdf:p5 Sec. III.D] [pdf:p6 Sec. IV.E]。CNN 直接输入原始滑窗 $X_t$，经 1D 卷积、池化与全连接提取时序波形模式 [pdf:p5 Fig. 3] [pdf:p6 Sec. IV.D]；LightGBM 从滑窗提取均值、标准差、最小、最大及末值构成 $\phi(X_t)$，以 GBDT 拟合回归树集成 [pdf:p4 Sec. III.C] [pdf:p5–p6 Sec. IV.C]；Hybrid（CNN+LightGBM）结合两者输出以兼顾时序变量与派生变量 [pdf:p1 Abstract] [pdf:p7 Sec. V.D]。
4. **OOD 与实时性基准**：以噪声与通信延迟为 OOD 测试集，用 RMSE、MAE、$R^2$ 评估精度，并与 Simulink 1.00 s EMT 仿真墙钟时间对比加速比与实时比（RT Ratio）[pdf:p3 Sec. III.B] [pdf:p5 Sec. III.E] [pdf:p7 Sec. V.D]。

### 1.3 精确边界条件
- **已验证范围**：单一 10-DG 并网微电网（60 Hz、10 kVA、10 kHz、1000 V 直流母线）11 种仿真场景 [pdf:p3 Table II] [pdf:p3 Sec. III.B]；4 个目标单步回归 [pdf:p5 Sec. III.D] [pdf:p9 Sec. VI]；噪声与通信延迟 OOD 测试 [pdf:p8 Fig. 4]；Python 下 Xeon CPU 与 Tesla T4 GPU 的 1.00 s 耗时基准 [pdf:p6 Sec. IV.G] [pdf:p7 Table IV]。
- **显式前置条件**：输入为定长 $W$ 同步多通道滑窗 [pdf:p4 Sec. III.C]；单步预测、逐目标独立建模 [pdf:p6 Sec. IV.E] [pdf:p9 Sec. VI]；显式省略相角测量（认为相角信息已隐含）[pdf:p3 Sec. III.B]。
- **本文未涵盖或未报告**：未验证跨微电网泛化、多步滚动预测或物理约束融合 [pdf:p8–p9 Sec. VI]；未给出 EMT 微秒步长具体数值、正文未显式写明 $W$ 与 $S$ 数值（仅 Table III 输出维 `(100, 32)` 隐含 $W=100$）、总样本数及数据划分比例 [pdf:p3 Sec. III.A–III.B] [pdf:p6 Table III]；未给出 $V_{\text{dip}}$ 计算公式、Hybrid 融合权重或路由规则，及 Hybrid（1.80 s）快于单 CNN（5.09 s）的调度机制 [pdf:p7 Table IV] [pdf:p7 Sec. V.D]；未报告 RMSE 与 MAE 数值（仅定量给出 $R^2$）[pdf:p10 Fig. 7]；未具名 CNN 深度学习框架、噪声幅值与延迟时长，未做硬件在环或边缘实测 [pdf:p6 Sec. IV.G] [pdf:p8 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式
- **派生特征**（Algorithm 1 中三相电压记为 $V_1, V_2, V_3$）[pdf:p3 Sec. III.C] [pdf:p5 Sec. IV.B] [pdf:p7 Algorithm 1]：$P_{\text{total}} = \sum_{k=1}^{10} P_{\text{DG}_k}$，$Q_{\text{total}} = \sum_{k=1}^{10} Q_{\text{DG}_k}$，$V_{\text{mag}} = \sqrt{V_a^2 + V_b^2 + V_c^2}$。
- **滑窗映射与 MSE 损失** [pdf:p4–p5 Sec. III.C–III.D]：$X_t = \{x_{t-W+1},\dots,x_t\} \in \mathbb{R}^{W \times d}$，$y_t = f_\theta(X_t) \in \mathbb{R}^m$，$\mathcal{L}(\theta) = \frac{1}{N}\sum_{t=1}^{N}\|y_t - \hat{y}_t\|_2^2$。
- **LightGBM 集成与正则目标** [pdf:p5–p6 Sec. IV.C] [pdf:p7 Algorithm 1]：$F_M(x) = \sum_{m=1}^{M}\gamma_m h_m(x)$，$\mathcal{L} = \sum_{i=1}^{N}\ell(y_i,\hat{y}_i) + \sum_{m=1}^{M}\Omega(h_m)$；输入 $\phi(X_t)=\{\mu,\sigma,\min,\max,x_t^{\text{last}}\}$。
- **1D CNN 与全连接输出** [pdf:p6 Sec. IV.D]：$z_i^{(l)} = \sigma\left(\sum_{k=0}^{K-1} w_k^{(l)} x_{i+k}^{(l-1)} + b^{(l)}\right)$，$\hat{y} = W_f z + b_f$。
- **加速比与实时比** [pdf:p7 Algorithm 1] [pdf:p7 Sec. V.D]：$\Gamma = T_{\text{EMT}}/T_{\text{surrogate}}$，$\text{RT Ratio} = T_{\text{sim}}/T_{\text{wall}}$。

### 2.2 实验与仿真配置
- **微电网参数（Table II）** [pdf:p3 Table II]：10 台 DG，$S=10\text{ kVA}$，$f_{\text{sw}}=10\text{ kHz}$，$V_{\text{dc}}=1000\text{ V}$，$f_n=60\text{ Hz}$（$\omega_n=2\pi\times 60\text{ rad/s}$）；$R_f=0.1\ \Omega$，$L_f=4\text{ mH}$，$C_f=200\ \mu\text{F}$，$R_c=0.1\ \Omega$；线路 (2,4,6,8) 为 $1.5\text{ mH}+0.1\ \Omega$，线路 (1,3,5,7,9) 为 $0.5\text{ mH}+0.07\ \Omega$；$m_P=n_Q=1\times 10^{-4}$。
- **模型配置（Table III）与硬件** [pdf:p6 Table III] [pdf:p6 Sec. IV.G]：CNN 为 `Conv1D(32):(100,32)` → `Conv1D(64):(100,64)` → `MaxPool:(50,64)` → `Conv1D(64):(50,64)` → `GlobalAvgPool:(64)` → `Dense(64)` → `Output(1)`，总参数 85,541、可训练 28,513（未解释差值）；LightGBM 为 `gbdt`、lr 0.05、300 树、深 6、31 叶、min_child 20、subsample 0.8、colsample 0.8、seed 42。硬件为 Python、Intel Xeon（8 核 2.0 GHz）、50 GB RAM、Tesla T4（16 GB）。

### 2.3 核心量化表

**表 A：四目标 $R^2$ 精度对比（Fig. 7 热力图）** [pdf:p10 Fig. 7] [pdf:p7 Sec. V.D]

| 模型 | $V_{\text{mag}}$ | $f_{\text{DG1}}$ | $P_{\text{total}}$ | $V_{\text{dip}}$ | RMSE 与 MAE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| LightGBM-only | 0.671 | 0.999 | 0.993 | 0.753 | 原文未报告 |
| CNN-only | 0.837 | 0.997 | 0.995 | 0.267 | 原文未报告 |
| Hybrid CNN+LGBM | 0.820 | 0.999 | 0.993 | 0.753 | 原文未报告 |

**表 B：1.00 s 仿真墙钟耗时与实时性对比（Table IV 与 Fig. 7 并列）** [pdf:p7 Table IV] [pdf:p10 Fig. 7]

| 方法 | Sim (s) | Time (s) [Table IV] | Fig. 7 标注 | Speedup | RT Ratio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Simulink | 1.00 | 941.16 | 1000 s | 1.00 | 0.001 |
| LightGBM | 1.00 | 0.89 | 0.9 s | 1053.58 | 1.12 |
| CNN | 1.00 | 5.09 | 5 s | 185.04 | 0.20 |
| Hybrid | 1.00 | 1.80 | 1.8 s | 522.65 | 0.56 |

- **原稿微差注记**：Table IV 为两位小数，Fig. 7 柱图使用取整标注且对数横轴刻度重复排印为 `0, 1, 10, 100, 100, 1000` [pdf:p7 Table IV] [pdf:p10 Fig. 7]；摘要将 $V_{\text{mag}}$（0.837）与 $V_{\text{dip}}$（0.753）四舍五入为 0.84 与 0.75 [pdf:p1 Abstract] [pdf:p10 Fig. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名、Abstract、Sec. I | 论文原题、University of Tulsa 作者、arXiv:2603.29255v1（2026-03-31）印记与核心结论 | 核对版本身份与摘要口径 |
| [pdf:p2] | Sec. I 尾、Sec. II、Sec. III.A | 四项贡献、相关工作综述与 10-DG 模型概述（注：预告 Sec. VI 为结论，正文实为 Sec. VII） | 核对文献定位与结构 |
| [pdf:p3] | Table I、Table II、Sec. III.B–C | 9 篇文献对比（Table I）；13 项电路控制参数（Table II）；38 通道、11 场景、省略相角与功率求和式 | 复核电路参数与场景清单 |
| [pdf:p4] | Fig. 1、Fig. 2、Sec. III.C–D | 单台 DG 结构框图（Fig. 1）；数据集生成流程（Fig. 2，场景框标题误印重复）；滑窗映射定义 | 查验 DG 拓扑与采样滑窗链路 |
| [pdf:p5] | Fig. 3、Sec. III.D–E、Sec. IV.A–C | MSE 损失、评估准则、$V_{\text{mag}}$ 与 LightGBM 集成公式；双分支代理工作流框图（Fig. 3） | 核对双分支特征流架构 |
| [pdf:p6] | Table III、Sec. IV.C–G、Sec. V.A | LightGBM 正则项、1D CNN 公式；CNN（85,541 总参、28,513 可训）与 LightGBM 超参表（Table III）；硬件平台 | 复核网络维数、参数量与硬件 |
| [pdf:p7] | Algorithm 1、Table IV、Sec. V.A–D | 端到端伪代码（Algorithm 1）；1.00 s 耗时、加速比与 RT Ratio（Table IV）；四变量精度讨论 | 核对算法流程与耗时真值 |
| [pdf:p8] | Fig. 4、Sec. VI | LightGBM（300 轮）与 CNN（8 Epoch）MSE 曲线、噪声与延迟 OOD 示意（Fig. 4）；变量适配讨论 | 查看收敛形态与 OOD 信号 |
| [pdf:p9] | Fig. 5、Fig. 6、Sec. VI 尾、Sec. VII | 四变量预测轨迹对比（Fig. 5）；残差直方图与预测-真值散点（Fig. 6）；局限性与结论 | 核验 $V_{\text{dip}}$ 波动偏差与残差 |
| [pdf:p10] | Fig. 7、References [3]–[32] | 3 模型×4 目标完整 $R^2$ 热力图与对数耗时柱图（Fig. 7）；参考文献（含数据集原论文 [13]） | 唯一完整列出 12 组 $R^2$ 精确值的源页 |
