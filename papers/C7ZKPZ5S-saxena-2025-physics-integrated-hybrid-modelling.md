# Physics-Integrated Hybrid Modelling of GaN HEMTs Using PFNN and RLC-Based Circuit Co-Simulation for Accurate Switching Dynamics

**作者**：Vikram Kumar Saxena, Kundan Kumar, Benjamin A Shimray
**出处**：2025 IEEE 2nd International Conference on Green Industrial Electronics and Sustainable Technologies (GIEST)
**年份**：2025
**DOI**：10.1109/giest66547.2025.11387288
**Zotero key**：C7ZKPZ5S
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：针对高频 GaN HEMT 建模中纯数据驱动（如 ANN）可解释性差、需大样本与泛化受限，以及纯解析电路难捕亚阈值摆幅、陷阱、温漂与开关振荡的问题，提出 PFNN、空间映射（SM）与 RLC 寄生电路融合的联合仿真框架 [pdf:p1–p3 Sec. I–II, Table II]。
- **方法机制**：
  1. **PFNN（MATLAB）**：摘要称 physics-informed neural networks，关键词与正文称 Physical Feature Neural Network [pdf:p1 Abstract, Keywords, Sec. I]。以温修迁移率、阈值电压、电压梯度及栅压、温度、电容等 6 维特征预测动态 $R_{ON}, I_D, V_{GS}$（Sec. IV 另述评估瞬态 $I_G$、延时、上升下降时间及栅电荷）；样本由 LTspice 生成 [pdf:p3 Sec. III.B, Table IV] [pdf:p5 Sec. IV]。
  2. **RLC 寄生电路与解析方程**：Fig. 2 给出含 $V_{cc}, R_{ext}, V_g, R_g, L_g, L_d, L_s, C_{GD}, C_{DS}, C_{GS}$ 的整体、导通（$i_{ch}$ 串 $R_{ds(on)}$ 并 $C_{DS}$）与关断（$i_{ch}$ 并 $C_{DS}$）电路（正文简述寄生为 $R_G, L_G, C_{GS}, L_{DS}$）[pdf:p3 Sec. III.C, Fig. 2]，并建三模态开关、$I–V$、输运及热方程 [pdf:p4–p5 Eq. (1)–(16)]。
  3. **SM 闭环**：PFNN 为精细模型、解析电路为粗糙参考，经分解映射迭代对齐 [pdf:p3 Sec. III.B]。Fig. 3 闭环：输入→PFNN 预测→LTspice 仿真→结果校准回传 [pdf:p4 Fig. 3] [pdf:p5 Sec. III.D]。验证提及谐振栅极驱动仿真 [pdf:p3 Sec. II.B]。
- **验证边界与未报告项**：
  - **纯仿真验证**：全为 MATLAB/LTspice 仿真，无硬件实测；硬件测试、电-热联合仿真与变换器控制列为后续工作 [pdf:p5–p6 Sec. IV–V]。Table II 标 PFNN 为“FPGA-ready”，正文无 FPGA 或 HIL 实验 [pdf:p2 Table II]。
  - **原文内部差异**：Sec. III.A 称选 EPC2001，而 Table III 表题印 Nexperia GAN063-650WSA [pdf:p3 Sec. III.A, Table III]；p4 饱和区三式重用编号 `(2)`–`(4)` [pdf:p4 Sec. III.C]；Sec. II.A 引 Yao/Zhang 为 [7]/[8]，文献表实为 [7] Zhang、[8] Yao [pdf:p2 Sec. II.A] [pdf:p6 References]；Sec. IV 将抑尖与 `<3.5%` 误差分别指向 Fig. 4 与 Fig. 7，而实图 Fig. 4 为微秒瞬态、Fig. 6 为漏流对比、Fig. 7 为纳秒瞬态 [pdf:p4–p6 Fig. 4, Fig. 6–7]。
  - **未报告项**：PFNN 6 维输入全表、数据集划分、损失函数、轮次与耗时 [pdf:p3 Table IV]；SM 映射公式、迭代次数与收敛判据 [pdf:p3 Sec. III.B] [pdf:p5 Sec. III.D]；LTspice 网表、RLC 与吸收参数、步长及 Baseline 定义 [pdf:p5–p6 Sec. IV, Table V]；`<3.5%`/`<5%` 误差口径、Eq. (14)–(16) 参数及 Fig. 4/6/7/8 对应工作点 [pdf:p4–p6 Eq. (14)–(16), Fig. 4–8]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式（据原页图核对）

- **三模态 RLC 方程** [pdf:p4 Eq. (1)–(10)]：
  - **Mode I**：$i_g=0,\ V_{ds}=V_{dc}$ (1)；$V_g=V_{gs}+R_g i_g+(L_g+L_s)di_g/dt$ (2)；$i_g=(C_{gs}+C_{gd})dV_{gs}/dt$ (3)；$V_{gs}=V_{gd}+V_{ds}$ (4)。
  - **Mode II**：$V_{ds}=R_{ds(on)}i_{ch}+(L_d+L_s)di_{ch}/dt$ (5)；$i_{ch}=(C_{ds}+C_{gd})dV_{ds}/dt=g_m(V_{gs}-V_{th})$ (6)；$i_{ds}=i_{ch}$ (7)。
  - **Mode III**：$i_{ch}=i_{ds}$ (8)；$V_{ds}=i_{ch}R_{ds(on)}$ (9)；$V_{gs}=V_g$ (10)。
- **$I–V$、输运与温度模型** [pdf:p4–p5 Eq. (11)–(16)]：
  - 线性区 $I_D=\mu C_{ox}(W/L)(V_{gs}-V_{th})V_{ds}$ (11)；饱和区 $I_D=\mu C_{ox}(W/L)(V_{gs}-V_{th})^2$（$V_{ds}\ge V_{gs}-V_{th}$），速度饱和 $I_D=Wq\eta_{2DEG}v_s$（重用编号 (2)–(4)）[pdf:p4 Sec. III.C]。
  - 输运：$J_{drift}=q\eta_{2DEG}E$ (12)；$J_{diff}=qD(\partial\eta_{2DEG}/\partial x)$ (13)，$D=\mu k_B T/q$ [pdf:p4 Sec. III.C]。
  - 热效应：$\mu(T)=\mu_0(T_0/T)^\gamma$ (14)；$E_g(T)=E_{g0}-\alpha T^2/(T+\beta)$ (15)；$V_{th}(T)=V_{th0}-\Delta V_{th}(T)$ (16) [pdf:p5 Eq. (14)–(16)]。

### 2.2 参数与仿真配置

|类别|参数与配置|定位|
|---|---|---|
|GaN(@300K)|$E_g=3.39$ eV，$\mu_m=1000$、$\mu_p=35$ cm²/(V·s)，$v_{elec}=2\times10^7$（表印 cm/(V·s)），$E_f=5\times10^6$ V/cm，$\lambda=1.3$ W/(cm·K)，$\epsilon_r=8.9$|[pdf:p2 Table I]|
|器件(Table III)|$W=5$ µm，$L=1$ µm（表印 `L-`），$\mu=2000$ cm²/(V·s)，$E_g=3.39$ eV，$C_{ox}=8$ pF/m²，$v_s=10^7$ cm/s，$\alpha=0.7$ V/K，$\beta=300$ K|[pdf:p3 Table III]|
|PFNN|MATLAB 工具箱；3×64 隐层；ReLU；Adam；lr=0.001；5000 样本；6 输入；3 输出（动态 $R_{ON},I_D,V_{GS}$）|[pdf:p3 Table IV]|
|仿真工况|MATLAB+LTspice；$V_{GS}$ 0–6 V；$V_{DS}$ 20–100 V；负载电感 100 nH–1 µH；$R_g$ 1–10 Ω；$f_{sw}$ 1–5 MHz|[pdf:p5 Sec. IV]|

### 2.3 定量结果（Table V 与正文）

|指标|Baseline|Hybrid|变化与说明|定位|
|---|---|---|---|---|
|最大电压过冲|14.5 V|11.9 V|降约 18%|[pdf:p1 Abstract] [pdf:p5 Table V]|
|上升时间|17.2 ns|15.8 ns|缩短 8.1%|[pdf:p1 Abstract] [pdf:p5 Table V]|
|电流预测误差|未报告|<3.5%|未见工况对比 LTspice|[pdf:p5 Fig. 6, Table V] [pdf:p6 Sec. IV]|
|开关延时偏差|未报告|<5%|相对参考仿真|[pdf:p5 Table V] [pdf:p6 Fig. 9]|
|吸收电路优化|Manual|Guided by ML|定性对比|[pdf:p5 Table V]|

## 3. 视觉与证据地图（逐页回查索引）

|页|章节与资产|核心内容|建议直看原页图|
|---|---|---|---|
|[pdf:p1]|题名、Abstract、Sec. I、Fig. 1|身份/DOI/GIEST 2025 页边、动机与 GaN HEMT 3D 图（S/G/D、2-DEG）|核对题名、DOI 及 Fig. 1|
|[pdf:p2]|Sec. II、Table I–II|8 种半导体物性表（Table I）；PFNN/ANN/SM/RLC 对比（Table II）|核对 Table I 指数与单位|
|[pdf:p3]|Sec. III.A–C、Table III–IV、Fig. 2|器件/PFNN 参数表及整体、导通、关断寄生电路（Fig. 2）|核对 Fig. 2 连接与 Table III|
|[pdf:p4]|Sec. III.C、Eq. (1)–(13)、Fig. 3–4|三模态/输运方程；PFNN–RLC 流程图（Fig. 3）；微秒瞬态（Fig. 4）|核对公式（文本乱码）与 Fig. 3–4|
|[pdf:p5]|Eq. (14)–(16)、Sec. III.D–IV、Fig. 5–7、Table V|热方程、工况、$C_{GD}/V_{th}$（Fig. 5）、漏流（Fig. 6）、纳秒波形（Fig. 7）、Table V|核对热公式及 Fig. 5–7 刻度|
|[pdf:p6]|Sec. IV–V、Fig. 8–9、Ref. [1]–[17]|0–50 ns $V_{DS}$ 对比（Fig. 8，85–105 V）、柱图（Fig. 9）、结论与 17 篇文献|核对 Fig. 8 过冲、Fig. 9 及引文|
