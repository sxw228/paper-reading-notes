# Temporal Modeling for Power Converters With Physics-in-Architecture Recurrent Neural Network

**作者**：Xinze Li, Fanfan Lin, Huai Wang, Xin Zhang, Hao Ma, Changyun Wen, Frede Blaabjerg
**出处**：IEEE Transactions on Industrial Electronics, vol. 71, no. 11, pp. 14111–14123, Nov. 2024
**年份**：2024
**DOI**：10.1109/TIE.2024.3352119
**Zotero key**：43HISH3I
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与对象**：针对知识模型受参数失配/寄生/噪声制约、纯数据模型数据密集且外推差、以及物理损失网络（PL-PINN）串联架构易物理不一致、误差累积且新工况须重训的问题，提出物理嵌入架构循环神经网络（PA-RNN）[pdf:p1–p3 Sec. I, Fig. 1–2, Table I]。验证对象为三重移相（TPS）1 kW 非谐振多电平双有源桥（DAB）变换器（原边 NPC 全桥、副边全桥），建模目标为高频交流侧稳态电感电流 $i_L(t)$ [pdf:p3–p4 Sec. II, Fig. 3]、[pdf:p7 Sec. IV-A]。
- **并联双核**：输出 $o(z)=\varphi(z)+\sigma(z)$ [pdf:p4 Fig. 4]。① **物理核（RNN）**：将状态方程按显式 Runge-Kutta 展开为循环神经元，由 $x(t)$、$u(t)$、$\theta$ 递推 $x(t+\Delta t)$ 得 $\varphi(z)$，边值转为初值 $x(t_0)$；给出 Euler/Heun/RK3，案例用 Euler [pdf:p4–p5 Fig. 5]、[pdf:p7–p8 Sec. IV-C]。② **残差核（LN-GRU）**：并联多层带层归一化（权重乘法后）的 GRU 与全连接层，输出 $\sigma(z)$ 补偿尖峰与过冲等未建模动态 [pdf:p4–p5 Fig. 6]。
- **训练与部署**：划分训练/测试/验证集后顺序训练：先反传 $\theta$（测试损失最小时早停），再随机搜索 LN-GRU 超参数并反传 $\{w,b\}$，加载各自最优检查点；仅用均方回归损失，无需 PL-PINN 物理/边界损失及权重；支持前向预测（无数据时直接配置 $\theta$）与逆向参数辨识 [pdf:p5–p6 Sec. III-D–E, Fig. 7–9]。
- **边界与未报告项**：仅在 1 kW DAB 稳态单变量 $i_L(t)$ 上验证域内（1:9:90、70:20:10）与域外免重训（仅改电压配置）波形复现、10 次统计 MAE 与灵敏度，未含多状态耦合或瞬态 [pdf:p7–p11 Sec. IV–V]。未报告逆向辨识结果与收敛后 $\theta$、推理/训练耗时、序列长度 $N_T$ 及最大搜索次数；提及 Fig. 12 可借 HLS 部署 FPGA/GPU 作数字孪生，实测仅在笔记本 CPU（PyTorch）完成 [pdf:p6–p8 Sec. III-D, IV-B–C]。
- **原稿微差**：① Fig. 5 将 `Heun` 拼作 `Huen` [pdf:p5]；② Sec. IV-C 称 Eq. (9) 基于 KCL，实为交流回路电感电压方程 [pdf:p7]；③ Table II 变比标 `Duty ratio n:1 = 2:1`（正文称 turn ratio），未列 $R_L$ 及副边 $Q_1$–$Q_4$ 型号 [pdf:p7]；④ p8 正文初始化印作 `[-0.05, 005]`（Table IV 为 `[-0.05, 0.05]`）[pdf:p8]；⑤ p11 正文称 $L_k\in[117,199]$ μH，Fig. 16(a) 为 `117–197` μH [pdf:p11]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式
- **通用 DE/显式 RK** [pdf:p4 Eq. (1)–(6)]：$F(\varphi(z);\theta)=f_1(z;u)$，$B(\varphi(z);\theta)=f_2(z;u)$；$\dot{x}=g(u;\theta)x+h(u;\theta)$，$x(t+\Delta t)=x(t)+\phi\Delta t$，$\phi=\sum_{i=1}^n a_i k_i$。
- **均方损失** [pdf:p5–p6 Eq. (7)–(8)]：$L=\frac{1}{d}\sum_{i=1}^d L_i$，$L_i=\frac{1}{N_D N_T}\sum_{j,k}\|x_{i,j}^*(t_k)-o_{i,j}(t_k)\|^2$。
- **DAB 离散与步长** [pdf:p7–p8 Eq. (9)–(12)]：$i_L(t+\Delta t)=i_L(t)+(-R_L i_L+s_{\mathrm{pri}}V_1-n s_{\mathrm{sec}}V_2)\Delta t/L_k$（$s\in\{1,-1,0\}$）；$\Delta t\le\rho/(2f_s)$，$\rho=0.01, f_s=20$ kHz 时取 $\Delta t=2\times10^{-7}$ s。

### 2.2 硬件、数据集与超参数
- **样机与采集** [pdf:p7 Table II–III, Fig. 10]：域内 $V_1=200$ V、$V_2\in[80,120]$ V、1 kW、$f_s=20$ kHz、$n:1=2:1$、$L_k=157$ μH、死区 400 ns；原边 $S_2,S_3,S_6,S_7$ Si IGBT（IKW40N65ES5），$S_1,S_4,S_5,S_8$ SiC MOSFET（UF3C065030K4S），二极管 APT30DQ60BG；dSPACE 1202 控制，LeCroy 8058HD 8 ns/point 采 1000 条稳态 $i_L$。域外：$V_1=150$ V、$V_2\in[70,80]$ V、600 W、200 条。
- **软件与配置** [pdf:p7 Sec. IV-B]、[pdf:p8 Table IV]、[pdf:p9 Sec. V-A]：Win11/Linux、Ryzen 5 5600H、16 GB RAM、PyTorch。1:9:90 划分（训 10/测 90/验 900；域外 200 全验）。物理核：Euler、$\Delta t=2\times10^{-7}$ s、初始 $\theta=(n=2,L_k=157\ \mu\text{H},R_L=10\ \text{m}\Omega)$。LN-GRU：均匀初始化 $[-0.05,0.05]$、1 层、48 神经元、MSE、Adam、lr 0.001、L2 0.001（LSTM/GRU/LN-GRU 共用，Piecewise 用 Table II 参数）。

### 2.3 核心量化结果（10 次重复 $i_L$ MAE，单位：A [pdf:p10 Table VI]）
| 算法 | 类别 | 域内 1:9:90 | 域内 70:20:10 | 域外(200条) | 备注 |
|---|---|---|---|---|---|
| Piecewise | 知识 | 0.311±0 | 0.311±0 | 0.338±0 | 固定参数 |
| FFN | 数据 | 未单列 | 未单列 | 未单列 | 见 Fig. 15 |
| LSTM | 数据 | 1.532±0.059 | 1.312±0.052 | 0.943±0.275 | — |
| GRU | 数据 | 1.402±0.045 | 1.256±0.034 | 0.604±0.154 | — |
| LN-GRU | 数据 | 1.102±0.176 | 0.601±0.104 | 2.141±0.426 | — |
| PL-PINN | 物理 | 0.746±0.047 | 0.531±0.043 | 0.548±0.162 | 域外重训 |
| **PA-RNN** | **本文** | **0.160±0.004** | **0.133±0.005** | **0.139±0.056** | 域外免重训 |

- **降幅与灵敏度**：10 条训时较 PL-PINN 降 MAE 78.6%；700 条较 Piecewise/LN-GRU/PL-PINN 降 57.2%/77.9%/75.0%（Student’s $t$-test）；域外较 GRU/PL-PINN 降 77.0%/74.6% [pdf:p10–p11 Sec. V-D]。Table VI 未单列域外列训练划分，Fig. 15(a) 横轴 `10–100` 未标单位 [pdf:p10]。灵敏度：初始 $L_k\in[117,197]$ μH 域内/外波动 <0.03/<0.025 A；1–4 层 <0.025/<0.02 A；24–64 神经元 ≤0.03/<0.025 A [pdf:p11 Fig. 16]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位 | 核查内容 |
|---|---|---|
| [pdf:p1] | 元数据、Abstract、Sec. I | 题名、作者、DOI、基金与时间线 |
| [pdf:p2] | Fig. 1–2、Sec. I | 建模范式；PL-PINN 与 PA-RNN 对比图 |
| [pdf:p3] | Table I、Fig. 3、Sec. I–II.A | 定性对比；DAB 电路、器件标号与 TPS 波形 |
| [pdf:p4] | Fig. 4、Eq. (1)–(6) | 并联框图；通用 DE 与显式 RK 递推式 |
| [pdf:p5] | Fig. 5–6、Eq. (7) | Euler/Heun/RK3 展开、LN-GRU 与总损失 |
| [pdf:p6] | Fig. 7–9、Eq. (8) | 6 步流程、正/逆向图与 PL-PINN 损失图 |
| [pdf:p7] | Table II–III、Fig. 10、Eq. (9)–(10) | 1 kW 样机、域内/外规格、CPU 配置与 DAB 式 |
| [pdf:p8] | Table IV、Fig. 11–12、Eq. (11)–(12) | 划分、超参数、早停曲线、部署图与步长式 |
| [pdf:p9] | Table V、Fig. 13 | 基准清单与 5 组域内实测波形对比 |
| [pdf:p10] | Fig. 14–15、Table VI | 4 组域外波形、MAE 图与统计主表 |
| [pdf:p11] | Fig. 16、Sec. V.D–VI、Refs [1]–[10] | 灵敏度箱线图、结论与前半引文 |
| [pdf:p12] | Refs [11]–[21]、前 5 位作者 | 后半引文（含 HLS/FPGA [21]）与简历 |
| [pdf:p13] | 后 2 位作者 | Changyun Wen 与 Frede Blaabjerg 简历 |
