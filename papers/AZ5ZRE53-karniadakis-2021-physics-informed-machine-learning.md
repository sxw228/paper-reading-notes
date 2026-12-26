# Physics-informed machine learning

**作者**：George Em Karniadakis, Ioannis G. Kevrekidis, Lu Lu, Paris Perdikaris, Sifan Wang, Liu Yang
**出处**：Nature Reviews Physics
**年份**：2021
**DOI**：10.1038/s42254-021-00314-5
**Zotero key**：AZ5ZRE53
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：20 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题与三情景**：多物理场多尺度系统（如跨 17 量级地球系统）用网格法解 PDE 难融合含噪缺损观测与缺失边值，网格繁琐，高维与隐藏物理逆问题代价高，OpenFOAM、LAMMPS 等代码超 10 万行难维护；纯数据深网小样本外推易违物理律 [pdf:p2–p3]。Box 1 分三情景 [pdf:p3 Box 1]：① 小数据、完整物理（知全 PDE 与初边值）；② 部分数据、部分物理（最常见，知守恒律缺本构、参数或反应项，含随机与分数阶 PDE）；③ 大数据、无物理（靠算子回归发现规律）。

**三偏置与理论联系** [pdf:p4 Box 2]：
- **观测偏置**：多保真数据或增强弱注入物理，最简但过参数化深网需大数据 [pdf:p4]。
- **归纳偏置**：定制架构硬满足对称群、守恒律或初边值（CNN、GNN、等变网、小波散射、协变分子图网 [pdf:p5–p6 Fig. 1a]、伽利略不变张量基、SympNets、Koopman 自编码器、反对称 FermiNet 及精确表示凸哈密顿量 HJ-PDE 粘性解的 Lax–Oleinik 两层网 [pdf:p5–p6 Eq. (1)–(2), Fig. 1b]），但多限于已知简单对称群且难扩展 [pdf:p4–p5]。
- **学习偏置**：损失加整数、积分-微分、分数阶或随机 PDE 残差软罚（DGM、PINNs、统计约束 GAN、Lyapunov 自编码器），近似满足物理但最灵活，等价物理似然下贝叶斯 MAP 估计 [pdf:p4–p7]。
- **混合路径与经典对应**：结合无量纲化（Reynolds、Froude、Mach 数）、DeepONet 与 PINN（DeepM&Mnet 实时外推电对流与高超声速场）、多保真网，或将 DNN 嵌入有限元与 RK 格式 [pdf:p7]、[pdf:p13–p14]。宽极限 PINN 可借 NTK 视为核回归，深网可视为翘曲核 RKHS 求解 [pdf:p7]、[pdf:p16]；CNN 对应有限差分与多重网格，ResNet 对应前向欧拉，RNN 对应 RK 与 Krylov 法，ReLU 深网等价线性有限元，隐式 RK 启发离散时间 PINN 可达 500 隐阶段支持大步长 [pdf:p7–p8]。

**优势边界与局限**：
- **与传统法边界**：作者明确指出，**正向、适定且无需数据同化的问题，现有网格求解器目前优于 PINNs** [pdf:p8]。PINN 优势在不适定与逆问题、含噪缺损数据融合、无网格不规则与移动边界、小数据泛化与边值外推、区域分解分 GPU 低通信并行（cPINN、XPINN、hp-VPINN）及层次局域复合结构下的高维求解（BSDE、物理信息 GAN、DeepONet）[pdf:p8–p9]。
- **UQ 与选型**：UQ 分物理随机性（物理信息 GAN、任意多项式混沌、双正交模态）、数据噪声与缺口（高斯过程、B-PINN，先验设定仍开放）与模型误差（dropout、概率监督）[pdf:p9]。PINN 推断函数（MLP 通用、CNN 适 2D 网格、傅里叶网适高频或周期、RNN 适非马尔可夫，概率变体用于 UQ）；DeepONet 推断算子，样本复杂度无先验法则 [pdf:p13–p14]。
- **四大局限**：① 频谱偏置（F-principle）致全连接网难学高频陡梯度，逐点损失在非光滑电导率扩散可失效 [pdf:p14]；② 多项非凸损失竞争致收敛失衡与梯度消失，主流框架高阶 AD 低效（需 Taylor AD）[pdf:p14–p15]；③ 缺兼顾分岔、混沌与软硬件成本的基准（提 valid-time-prediction），误差与学习算子适定性理论仅覆线性二阶椭圆或抛物 PDE 及无边界双层网 [pdf:p15–p16]；④ 本文系综述，无自建消融基准，未报统一训练耗时、显存与超参数 [pdf:p2–p17]。

## 2. 关键公式、实验配置与核心量化表

**核心公式（经 p5–p6 页图核对）**：
1. **Lax–Oleinik 两层网与 HJ-PDE** [pdf:p5 Eq. (1)–(2)]、[pdf:p6 Fig. 1b]：`f(x,t):=min_{i=1..m}{t L((x-u_i)/t)+a_i}`（Eq. 1）为 `∂f/∂t+H(∇_x f)=0`（`x∈R^n, t>0`）、`f(x,0)=J(x)`（Eq. 2）粘性解；`L` 凸 Lipschitz，`a_i∈R, u_i∈R^n`，`m` 神经元，凸 `H` 与 `J`（不必凸）由参数与 `L` 显式决定，免高维离散 [pdf:p5–p6]。
2. **PINN 损失（Burgers 方程）** [pdf:p5 Box 3 Eq. (3), Alg. 1]：`∂u/∂t+u ∂u/∂x=ν ∂²u/∂x²`，`u(x,t;θ)` 经 AD 求导最小化 `L=w_data L_data+w_PDE L_PDE`（Eq. 3），`L_data=(1/N_data)Σ_i(u(x_i,t_i)-u_i)²`，`L_PDE=(1/N_PDE)Σ_j(∂u/∂t+u ∂u/∂x-ν ∂²u/∂x²)²|_{(x_j,t_j)}`；配初边值观测与残差配点，权重人工或自动调，用 Adam、L-BFGS 优化至 `L<ε` [pdf:p5 Box 3]。

**专用软件库（Table 1 全 9 项，TF=TensorFlow）** [pdf:p13–p14 Table 1]：

|软件库|定位、语言、后端|核心特性|
|---|---|---|
|DeepXDE|Solver，Python，TF|整数、积分-微分、分数阶 PDE 与 CSG；`dde.grad.hessian` 惰性求值并记忆化|
|SimNet|Solver，Python，TF|Nvidia 开发，针对 Nvidia GPU 大规模工程优化|
|PyDEns；NeuroDiffEq；NeuralPDE|Solver，Py(TF;PyTorch)；Julia|求解器库，未展开细节|
|SciANN|Wrapper，Python，TF|高层封装，用户自编求解流程|
|ADCME|Wrapper，Julia，TF|DNN 嵌入 RK、FD、FE、FV 解逆问题，支持隐式、非线性约束与 MPI 分区|
|GPyTorch；Neural Tangents|Wrapper，Py(PyTorch;JAX)|高斯过程与无限宽核视角分析 PINN 动力学|

**代表性应用与定量汇总（含页图补提色标）**：

|案例（定位）|观测与约束|配置、色标与定量指标|边界与未报项|
|---|---|---|---|
|咖啡杯流场 [pdf:p9–p10 Fig. 2]|6 相机 Tomo-BOS；无边值；Boussinesq|295–330 K；速度 0.02–0.34 m/s、压力 −0.002–0.006 Pa；PIV 验证|小密度假设；未报误差|
|主动脉 MRI [pdf:p10–p11 Fig. 3]|含噪 4D 流速；不可压 NS|色标：速度 4.9e-4–1.1 m/s，压力 −2.6–2.6 mmHg，切应力 2.0–6.3e3 Pa|层流稳健；高涡、窄道湍流、分叉与信噪比存隐患|
|边缘等离子体 [pdf:p10–p12 Fig. 4]|2D 合成 `n_e,T_e`；3D Braginskii|`n_e` 2–6×10^18 m^-3，`T_e` 20–60 eV；`E_r` 0–20,000 V/m；参考 `φ` 100–300 V，预测 −377,000 至 −376,700 V|合成局部观测；未报误差|
|144 维亚稳态 [pdf:p11]、[pdf:p13 Fig. 5]|144 维 Allen–Cahn；committor 变分+软罚|维度 144，`q(x)∈[0,1]`，自适应重要性采样降方差|推广与架构选型难|
|cvPINN；FermiNet [pdf:p11]|FV+TVD；反对称架构+变分蒙特卡洛|估金属状态方程恢复熵解；消量子化学基组外推误差|未报误差与算力|
|裂纹与压痕 [pdf:p11–p12]|5 MHz 超声+自适应激活；FE+实验双 ResNet|3D 打印钛、镍合金屈服应力误差由 >100% 降至 <5%|裂纹仅定性报抗噪|
|DeePMD；地球物理 [pdf:p12]|对称势能面；NN+全波形反演|Summit 每日 >1 ns、>10^8 原子模拟（原上限约 10^6），线性扩展|地球物理未报误差|

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产与章节|回查定位与直看场景|
|---|---|---|
|[pdf:p1–p2]|RG 封面、首页、Abstract|发表月（2021-05）、DOI、6 作者单位、跨 17 量级背景|
|[pdf:p3]|Key points、Box 1（图）|5 要点、数据-物理三情景图、超 10 万行传统代码|
|[pdf:p4]|Box 2（图）、观测与归纳偏置|三偏置机理与对称、守恒、动力学框架图|
|[pdf:p5]|Eq. (1)–(2)、Box 3（Eq. 3、Alg. 1、框图）|Lax–Oleinik、Burgers PINN 损失、算法与 AD 计算图|
|[pdf:p6]|Fig. 1a–b、Learning bias|分子图协变网（a）、Lax–Oleinik 最小池化网（b）权值标注|
|[pdf:p7–p9]|Hybrid、Kernel、数值类比、Merits、UQ|DeepM&M、NTK、RK 500 阶段、正向适定传统法更优口径、区域分解与三类 UQ|
|[pdf:p10]|Fig. 2a–c、4D-flow MRI|6 相机 Tomo-BOS 与 3D 温度、速度、压力色标；MRI 风险|
|[pdf:p11]|Fig. 3a–d、跃迁、cvPINN、FermiNet|猪主动脉渲染；直看文本层缺失的 Fig. 3 全套色标|
|[pdf:p12]|Fig. 4、材料、DeePMD、地球物理|等离子体 `n_e,T_e,E_r,φ` 与偏移色标；压痕降误与亿级原子|
|[pdf:p13]|Fig. 5、Software、选型起段|144 维 Allen–Cahn 跃迁图；DeepXDE、SimNet、ADCME 特性|
|[pdf:p14]|Table 1、选型、Limitations|9 专用库总表；PINN 与 DeepONet 选型；频谱偏置与梯度病理|
|[pdf:p15–p17]|AD、基准、新数学、Outlook、Refs. 1–32|Taylor AD、基准缺口、误差、NTK、数字孪生、模型变换与涌现时空|
|[pdf:p18–p20]|Refs. 32–206、致谢、链接|参考文献、基金、作者贡献及 11 框架官网链接|
