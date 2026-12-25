# Circuit topology aware GNN-based multi-variable model for DC-DC converters dynamics prediction in CCM and DCM

**作者**：Ahmed K. Khamis, Mohammed Agamy
**出处**：Neural Computing and Applications, Vol. 36, pp. 20807–20822
**年份**：2024
**DOI**：10.1007/s00521-024-10293-0
**Zotero key**：K7VW84V3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题与实际目标**：面向开关 DC-DC 变换器，构建拓扑感知 GNN 多变量回归模型，单模型适应拓扑、CCM/DCM、元件（R,L）及控制参数（F,D）变化 [pdf:p1–p2 Sec. 1–2]；[pdf:p8 Sec. 5]。虽以电路动态立题，实证目标为两项稳态标量：直流电压增益（$V_O/V_S$）与电感电流纹波自然对数 [pdf:p1 Abstract]；[pdf:p11 Sec. 5.4.2]；[pdf:p13 Fig. 8]。
- **键合图到电路图映射**：沿用键合图（BG）框架 [13,18–20,27]，将元件与连接结（并联 0-结、串联 1-结）统一作节点，以单一邻接矩阵 A 与边特征保因果不变性 [pdf:p3 Table 1, Sec. 3.1]。SPDT 开关拆为两 SPST，用 $0_s/1_s$ 开关结及连至 $1_s$ 的零值电流源（$S_f=0$，Fig. 2 记 $I_s$）表关断 [pdf:p3 Sec. 3.1]；[pdf:p5 Fig. 1a]。节点 9 维特征（7 位 one-hot + 2 数值位）；Fig. 5 顺序 `Se,Sf,I,C,R,1,0`，归一化值入数值位，频率 F 置 $S_f/I_s$ 末位 [pdf:p5 Sec. 3.2]；[pdf:p6 Fig. 2]；[pdf:p10 Fig. 5]。连续边特征为 1，$0_s/1_s$ 开关边为 D 与 $\bar{D}$ [pdf:p5 Table 2]；[pdf:p6 Fig. 2]。Buck/Boost 各 12 节点，Buck-Boost 为 10 节点 [pdf:p6 Fig. 2]；[pdf:p9 Fig. 4]。
- **GNN 回归与聚类**：输入 X,A,e 经 3 层带边权 GCN（Fig. 3 示 tanh 激活）和全局均值池化（GMR）得 φ；一路经两层 FC（首层 LeakyReLU，含 Dropout）输出预测，另一路经 2D 变换无监督分离 3 类变换器 CCM/DCM 共 6 种工况 [pdf:p7–p8 Sec. 4.1–4.2, Fig. 3]；[pdf:p10 Sec. 5.4.1]；[pdf:p12 Fig. 7]。
- **验证边界与未报告项**：仅验三种非隔离 DC-DC 仿真稳态集，未做未见拓扑泛化或瞬态波形预测 [pdf:p1 Abstract]；[pdf:p8–p15 Sec. 5–7]。未报告：仿真软件、输入电压 $V_s$ 与电容 C、寄生参数 [pdf:p9–p11 Table 4]；隐藏维 d、FC 宽度 $U_1$、LeakyReLU 斜率 α、Dropout 率 p、epoch、batch size、2D 降维法 [pdf:p7–p10 Sec. 4–5.2]；训练/推理耗时、算力平台、代码框架、外部基线对比及硬件实测（数据未公开）[pdf:p6 Sec. 4]；[pdf:p15 Data Availability]。

## 2. 关键公式、实验配置与核心量化表

- **风险、GCN 与回归**：$f_z=\min_{f\in H}\{\frac{1}{\ell}\sum(\Omega(f(x_i))-y_i)^2\}$，Dropout $\Omega=w_i\mathbb{I}(w_i\neq 0)$ [pdf:p7–p8 Eq. (4)–(6),(14)]。GCN 层 $X^{(k+1)}=\sigma(\hat{U}^{-1/2}\hat{A}\hat{U}^{-1/2}X^k\Theta^k)$，节点更新 $x'_i=\Theta^\top\sum_{j\in N(v)\cup\{i\}}\frac{e_{j,i}}{\sqrt{\hat{d}_j\hat{d}_i}}x_j$（$\hat{A}=A+I, \hat{d}_i=1+\sum e_{j,i}$）；GMR $\phi=\frac{1}{N_i}\sum x_n$；两层 FC（LeakyReLU $\max(\alpha x,x)$，线性输出 $Y\in\mathbb{R}^{1\times\ell}$）[pdf:p7–p8 Eq. (7)–(13),(15)–(20)]。
- **复杂度与指标**：3 层 GCN 时间 $O(3(e+Nd_{in}^2)+(N+dN)+2d^2+d\cdot OL)$、空间 $O(N+e+Nd_{in}+3d+OL)$；Fig. 4 在 $N\in\{10,12\}, d_{in}=9$ 标时间 34,431–35,034、空间 485–550.17 [pdf:p8 Sec. 4.3]；[pdf:p9 Fig. 4]。$R^2=1-\sum(y_i-\hat{y}_i)^2/\sum(y_i-\bar{y}_i)^2$ [pdf:p11 Eq. (21)]。
- **目标方程（Table 3）[pdf:p9 Table 3]**：Buck（CCM $D$，DCM $2D/(D+\sqrt{D^2+8L/(RT_s)})$，界 $\frac{1}{2}(1-D_{crit})=L/(RT_s)$）；Boost（CCM $1/(1-D)$，DCM 原文系数 2：$\frac{1}{2}(1+\sqrt{1+2D^2RT_s/L})$，界 $\frac{1}{2}D_{crit}(1-D_{crit})^2=L/(RT_s)$）；Buck/Boost（CCM $-D/(1-D)$，DCM 无负号 $D\sqrt{RT_s/(2L)}$，界 $\frac{1}{2}(1-D_{crit})^2=L/(RT_s)$）。
- **数据与训练**：仿真 18,000 图（70%/30% 训测）+ 2,200 独立验证图；Adam，lr=0.02，MSE 损失，无外部基线 [pdf:p9–p10 Sec. 5.2]。范围（Buck CCM/DCM 均衡）：R∈[1,20] Ω、L∈[1,10] μH、F∈[10 kHz,1 MHz]、D∈[0.01,0.85] [pdf:p11 Table 4]。

| 对象 | 增益 MSE | 增益 R² | 纹波(ln) MSE | 纹波(ln) R² | 图文差异与敏感性极值（Fig. 8–9） |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Buck | 0（图8a:0.0000） | 0.9997 | 0.0290 | 0.9863 | 增益误差最小（全扫 \|μ\|≤0.0001, σ≤0.0003）[pdf:p13–p15] |
| Boost | 0.0166 | 0.9977 | 表5:0.172；图8b:0.0172 | 0.9962 | 表5与图8b差10倍；F=10 kHz 增益 σ=0.3290，D=0.85 增益 σ=0.2768 [pdf:p13–p15] |
| Buck-Boost | 0.0091 | 0.9988 | 0.0688 | 0.9847 | p12 称纹波最低 R²=98.63%，表5/图8c实为 0.9847；R=1 Ω 纹波 σ=0.3968，D=0.85 纹波 σ=0.4349 [pdf:p12–p15] |
| **综合** | **MSE=0.0263** | **R²=0.9951** | — | — | Abstract/Table 5 报总 R²=99.51%；验证集 R²=99.49% [pdf:p1 Abstract]；[pdf:p11 Sec. 5.4.2]；[pdf:p15 Table 5] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 要点与回查场景 |
| :---: | :--- | :--- |
| [pdf:p1] | Abstract, Sec. 1 | 元数据、总指标（R²=99.51%, MSE=0.0263）与 EDA 电路 GNN 综述 |
| [pdf:p2] | Sec. 1–3 | 论文结构、ML 优势与 5 项贡献声明 |
| [pdf:p3] | Table 1, Sec. 3.1 | 图论/键合图/Y 矩阵对比；0/1 结与 $0_s/1_s$ 开关结原理 |
| [pdf:p4] | Table 2 | 10 篇电路图 GNN 文献（[4–10,23–26]）特征与任务对照 |
| [pdf:p5] | Table 2, Fig. 1, Sec. 3.2–3.3 | 本文定位；Fig. 1a SPDT 与 $S_f=0$，Fig. 1b LCC 示意 |
| [pdf:p6] | Fig. 2, Sec. 4–4.1, Eq. (1)–(3) | **必看**：三变换器及 9 维特征图（文本层缺向量与 D/D̄ 边标） |
| [pdf:p7] | Eq. (4)–(13), Fig. 3 | **必看**：GCN/FC 公式与 Fig. 3（tanh 与 2D 分支；文本公式错乱） |
| [pdf:p8] | Sec. 4.2–5.2, Eq. (14)–(20) | Dropout、3 层 GCN 时空复杂度与各层维度映射 |
| [pdf:p9] | Fig. 4, Table 3, Sec. 5.2 | **必看**：Fig. 4 复杂度热图（N=10,12,$d_{in}=9$）；Table 3；数据划分 |
| [pdf:p10] | Fig. 5, Sec. 5.3–5.4.1 | **必看**：Fig. 5 流程图（缺 7 类 one-hot+2 数值表与键合图）；lr=0.02 |
| [pdf:p11] | Table 4, Fig. 6, Sec. 5.4.2, Eq. (21) | 参数范围表；Fig. 6 理论增益曲线；验证集 R²=99.49% |
| [pdf:p12] | Fig. 7a–c, Sec. 6.1–6.1.1 | **必看**：6 类工况 2D 聚类及 R=10.5 Ω, L∈{1,5.5} μH 拟合曲线 |
| [pdf:p13] | Fig. 8a–c | **必看**：增益与纹波散点图；核实 Boost 纹波 MSE=0.0172 |
| [pdf:p14] | Fig. 9a–h | **必看**：R/L/F/D 共 22 档误差直方图（文本缺全部精确 μ/σ） |
| [pdf:p15] | Table 5, Sec. 6.1–7, Data | Table 5 汇总、敏感性、结论与数据声明；核对 Table 5 与 Fig. 8 差异 |
| [pdf:p16] | References (3–33) | 参考文献（含作者前期键合图-GNN 系列 [13,18–20]） |
