# Deep Learning-Based Modeling for Power Converters via Physics-Enhanced Hierarchical Neural Network

**作者**：Qianyi Shang, Fei Xiao, Yaxiang Fan, Ruitian Wang, and Tiewei Song
**出处**：IEEE Transactions on Power Electronics, Vol. 41, No. 4, Apr. 2026
**年份**：2026
**DOI**：10.1109/tpel.2025.3629881
**Zotero key**：BDZJXT4T
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与对象**：面向电力电子变换器时域前向建模，以三移相（TPS）隔离双有源桥（DAB）为对象，预测下步 iL(tn+1) 与 vo(tn+1) [pdf:p1–p3 Sec. I–III-A]。针对物理模型刚性步长开销大且难兼顾通用性与精度、纯数据模型外推差、损失软约束 PINN 耦合弱且跨工况重训及 PA-RNN 迭代开销重，提出 TL-PEODE（`https://github.com/SQY2021/PGRL`）[pdf:p1–p2 Sec. I, Fig. 1, Footnote 1]、[pdf:p8–p9 Sec. IV-C/E]。
- **核心机制**：
  1. **PEODE 硬物理主干**：将 DAB 开关方程 Eq. (4)–(5) 嵌入网络 [pdf:p3–p5 Sec. III-B–C, Fig. 5]。MLP 由当前状态预测 ν 级隐式潜状态，经 ν 级 Gauss–Legendre 隐式 Runge–Kutta（GLIRK，移位 Legendre 多项式定 Butcher 表 A,b,c）求下步状态 [pdf:p4–p5 Eq. (10)–(13), Alg. 1]。预训练最小化 L_PEODE：参数已知仅训 {w,b}，未知联合辨识 θ={Ls,C2,RT,Rload}；推理按马尔可夫递归 [pdf:p5–p6 Eq. (14), Sec. III-C/E]。
  2. **TL + ResNet-LSTM 残差**：冻结（p5 称 partially frozen，Fig. 7 称 Lock）PEODE 参数，残差分支输入同信号及 L 步历史，经双层 1-D CNN（Identity 残差、ReLU & BN）+ Pooling + Flatten + LSTM + Dropout + FC 补偿纹波与寄生动态，与 PEODE 加性融合（Sec. IV-F 称 FNN-based fusion），微调残差最小化 L_Total [pdf:p4–p6 Fig. 4, Fig. 6–7, Sec. III-D–E]、[pdf:p10 Sec. IV-F]。
- **验证边界与未报告项**：
  - 仅单台 0.8 kW TPS-DAB 实测，无他拓扑；仅两工况：Case 1（域内 Mode 1，500 组按 7:2:1 划分）与 Case 2（域外 Mode 2），Fig. 13 仅示稳态纹波，未单列暂态误差 [pdf:p1 Abstract]、[pdf:p7 Sec. IV-A]、[pdf:p9 Fig. 13]。
  - 引言称无重训跨域，Sec. III-B/E 为冻结主干微调残差；Case 2 是否用目标域微调样本、数量与耗时未报 [pdf:p2 Sec. I]、[pdf:p4–p6 Sec. III-B/E]。Table IV 仅比迁移前 PEODE 与 `ode15s` 的 GPU 耗时，未报完整 TL-PEODE、CPU 或嵌入式开销（Fig. 8 的 DSP+FPGA 仅控样机）[pdf:p7 Fig. 8, Table IV]。
  - Table V 未标指标与单位：Sec. IV-E 先称 MAE（最高精度 99.87%，结论称最小 MAE 0.13），下文称 Case 2 的 23.32/25.97/22.58 为 RMSE，PA-RNN 的 vo 列为 `-` [pdf:p9 Table V, Sec. IV-E]、[pdf:p11 Sec. VI]。未报 Accuracy(%) 公式、GLIRK 级数 ν（Fig. 9(a) 标 `IRK4`）、采样率、Nt 与开关型号；Fig. 5 标 θ={Ls,n,RT,C2} 而表 I 为 {Ls,C2,RT,Rload} [pdf:p5 Fig. 5]、[pdf:p6 Table I]、[pdf:p8 Fig. 9]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：DAB 方程（vab=s_pri·Vi, vcd=n·s_sec·Vo，s_pri,s_sec∈{-1,0,1} 由 D1,D2,Dφ,Ths 分段）[pdf:p3 Eq. (1)–(5)]：C2·dvo/dt = n·s_sec·iL - vo/Rload；Ls·diL/dt = s_pri·Vi - n·s_sec·vo - RT·iL。GLIRK/PEODE：h_j=x_j(tn)+ΔtΣa_ji f(tn+c_iΔt,h_i)；x_j(tn+1)=h_j+ΔtΣ(b_j-a_ji)f(tn+c_iΔt,h_j)；MLP x̂(tk)=σ[W2(W1x+b1)+b2]；L_PEODE=(1/ν)Σ(||x(tn)-x̂_k(tn)||₂+||x(tn+1)-x̂_k(tn+1)||₂) [pdf:p4–p5 Eq. (10)–(14)]。融合/Conv1D：F_TL-PEODE=F_Add(N(·),concat[R_ResNet,G_LSTM])；L_Total=(1/MrNt)Σ||x̂_ij(tk)-x_ij(tk)||₂ [pdf:p4 Eq. (7)–(8)]；Conv1D 后接标准化与仿射（Eq. (17) 记 LayerNorm(xi)=γb·x̂i+β）[pdf:p6 Eq. (15)–(17)]。
- **配置（RTX 3080Ti / 12 GB RAM）** [pdf:p6 Table I]、[pdf:p7 Table II–III]：
  - DAB（Table II）：vi=100 V, vo=60 V, fs=20 kHz, n=1:1, Ls=35 μH, RT=0.34 Ω, C1=4400 μF, C2=500 μF（Rload 未列）。[D1,D2,Dφ]：Case 1=[0.115,0.116,0.32](60 V/800 W)；Case 2=[0.395,0.405,0.275](60 V/300 W) [pdf:p7 Sec. IV-A]、[pdf:p9 Fig. 13]。
  - I/O（Table I）：输入 iL(tn),vo(tn)、L 步历史、vab,vcd、Δt、θ={Ls,C2,RT,Rload}；输出 iL(tn+1),vo(tn+1)。
  - 超参（Table III，结果[区间]）：GLIRK[IEuler/IHeun/GLIRK/IBogacki-Shampine]；隐层 1[1,6]；单元 256[16,512]；lr 5e-3[e-5,e-2]；Conv1D 核 3[2,9]；通道 128[16,256]；窗 L=7[6,11]；Adam[Adam/SGD/RMSProp]。
- **耗时（Table IV，0.1 s，Max step 1e-7，GPU）** [pdf:p7 Table IV]：`ode15s(IRK1~5)` 100,001 步/3.43 s；PEODE(`GLIRK`) 1,428 步/0.0175 s。

**Table V：硬件 30 组均值（口径见第 1 节）** [pdf:p9 Table V]

| 模型 | iL C1 | iL C2 | vo C1 | vo C2 |
|---|---:|---:|---:|---:|
| Runge-Kutta [29] | 6.31 | 7.02 | 10.97 | 11.11 |
| LSTM [6] | 4.35 | 23.32 | 9.21 | 49.89 |
| ResNet [30] | 4.20 | 25.97 | 9.02 | 53.94 |
| ResNet-LSTM [27] | 2.61 | 22.58 | 7.89 | 46.61 |
| PINN [16] | 1.63 | 2.12 | 2.33 | 7.94 |
| PA-RNN [8] | 0.15 | 0.34 | `-` | `-` |
| **TL-PEODE** | **0.13** | **0.31** | **0.74** | **3.75** |

- **其他量化**：125 epochs 中 TL-PEODE 40–50 epochs 收敛，500 样本误差 <3% [pdf:p1 Abstract]、[pdf:p8 Fig. 10]；Fig. 15 R²=0.994(iL)/0.989(vo) [pdf:p10 Fig. 15]；Fig. 16 反演(5–6×10³ epochs)收敛至 Ls=34.9 μH, C2=512 μF(5.12×10²), RT=0.33 Ω, Rload=4.51 Ω；Fig. 17 0%–20% 偏差中 Ls, RT 影响最大 [pdf:p10 Sec. V, Fig. 16–17]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 关键资产 | 回查重点 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I | 题录、DOI、0.8 kW 与 <3% 声明 | 元数据与基金 |
| [pdf:p2] | Fig. 1–2, Sec. I–II-A | 痛点图；DAB 拓扑；GitHub | 符号与痛点 |
| [pdf:p3] | Fig. 3, Eq. (1)–(6) | TPS 波形；开关函数与方程 | TPS 区间 |
| [pdf:p4] | Fig. 4, Eq. (7)–(12) | TL-PEODE 架构；L_Total；GLIRK | 融合流/公式 |
| [pdf:p5] | Fig. 5, Alg. 1, Eq. (13)–(14) | PEODE 框图；伪代码；L_PEODE | θ 标注差异 |
| [pdf:p6] | Fig. 6–7, Table I, Eq. (15)–(17) | ResNet-LSTM；四步流；图嵌表 I | 必看表 I |
| [pdf:p7] | Fig. 8, Table II–IV | 样机(DSP+FPGA)；图嵌表 II–IV | 必看三表 |
| [pdf:p8] | Fig. 9–11, Sec. IV-C–D | 超参箱线；125 epochs；误差分布 | 箱线与表 III |
| [pdf:p9] | Fig. 12–13, Table V | 权重热图；图嵌表 V；实测波形 | 必看表 V/功率 |
| [pdf:p10] | Fig. 14–17, Sec. IV-F–VI | 3D 分布；R² 散点；反演；偏差柱图 | 标定值 |
| [pdf:p11–p12] | Sec. VI, Ref. [1]–[30], Bios | 结论(MAE 0.13)；文献与简介 | 追引基线 |
