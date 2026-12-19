# A Generic Modeling Approach for Dual-Active-Bridge Converter Family via Topology Transferrable Networks

**作者**：Xinze Li, Fanfan Lin, Changjiang Sun, Xin Zhang, Hao Ma, Changyun Wen, Frede Blaabjerg, Homer Alan Mantooth
**出处**：IEEE Transactions on Industrial Electronics, Vol. 72, No. 2, pp. 1524–1536, Feb. 2025
**年份**：2025
**DOI**：10.1109/TIE.2024.3406858
**Zotero key**：RI6H4AE3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题与方法机制
白盒模型受参数漂移与噪声失配影响；黑盒模型依赖大量样本且缺可解释性与域外泛化；现有 physics-in-loss 灰盒法将物理定律松散写入损失，难保物理一致性、跨拓扑须重采重训且未量化偶然不确定性 [pdf:p1–p2 Sec. I, Fig. 1]。本文面向双有源桥（DAB）族提出 T²PA-MDN，由三模块协同 [pdf:p3–p4 Sec. III, Fig. 4]：
1. **前置专家系统**：编码 TPS/HPS-DC/PPS 开关规律，输出门极驱动与交流电压 vp、vs（三端口含 vt）作输入 u(t)，并据开通电流极性判别 ZVS-on 与电流应力 [pdf:p3–p4 Sec. III-A]、[pdf:p7 Fig. 9]。
2. **可变形 T²PA**：以显式前向或隐式后向欧拉离散大信号状态方程并嵌入循环神经元，由可配置/可训练参数 θ 保物理一致性并消除主要认知不确定性 [pdf:p4–p5 Fig. 5]；增删分支/状态/输入即可变形，支持“两栖”参数迁移（有数据反传辨识 θ，无数据先验赋值 θ）[pdf:p5–p7 Fig. 6, Fig. 8]。
3. **概率 MDN 与顺序训练**：MDN 并联于 T²PA（线性+层归一化+ReLU），输出 N 个高斯分量的均值 μ_i、协方差 Σ_i（指数保非负）与权重 λ_i（SoftMax），以 99% 置信区间量化残差偶然不确定性 [pdf:p5–p6 Fig. 7]、[pdf:p8 Fig. 12]。先以 MSE L1(θ) 训 T²PA，再对残差 res*=x*-x 以负对数似然 L2(w,b) 训 MDN [pdf:p6 Table I]、[pdf:p8 Fig. 11]。跨拓扑三步：推导状态方程→离散化→更新专家系统并改 T²PA 连接/状态/输入 [pdf:p6 Sec. III-D]。

### 验证边界与未报告项
- **建模与验证**：聚焦 DAB 高频交流侧单周期稳态波形（iL、vC 等），暂态与寄生细化属未来工作 [pdf:p3 Sec. II-A]、[pdf:p12 Sec. VI]。源域（单 L，5 工况）与域 1（串联 LC，3 工况）完成 2 kW 样机实测；域 2（NPC-DAB）与域 3（三端口）仅以仿真波形对比（图例标 Simulation waveforms），无硬件实测 [pdf:p9–p11 Fig. 13–15, 18–19]。
- **前提与未报告项**：三目标域均 0 训/测样本，靠先验赋值 θ 迁移 [pdf:p8 Table III]、[pdf:p11 Fig. 17]。未报告训练/推理耗时、参数量及计算硬件；Table III 未单列域 3 含 vt 时的 MDN 输入及跨拓扑 MDN 权重复用方式；Sec. III-F 协同优化仅给框图与 ZVS-on 判据，无算例 [pdf:p7–p8 Sec. III-F, Table III]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式索引
- **状态与后向欧拉** [pdf:p4–p5 Eq. (1)–(6)]：dx/dt=g(u;θ)x+h(u;θ)，y=g_o(u;θ)x+h_o(u;θ)；后向欧拉 x(k+1)=[x(k)+h(u(k+1);θ)Δt]/[1-g(u(k+1);θ)Δt]。
- **MDN 与损失** [pdf:p5–p6 Eq. (7)–(10b)]：p_MDN=Σλ_i p_i(x|μ_i,Σ_i)；L1(θ)=(1/N_D N_T)Σ||x*-x||²；L2(w,b)=(1/N_D N_T)Σ-log(Σλ_i p_i(res*|μ_i,Σ_i))。
- **四拓扑离散式**：单 L/NPC 为 iL(k+1)=[Lk·iL(k)+Δt(vp-n·vs)(k+1)]/(Lk+RL·Δt) [pdf:p8 Eq. (11)–(13)]；串联 LC 增 -vC 项及 Cs·vC(k+1)=Cs·vC(k)+iL(k+1)Δt [pdf:p9 Eq. (14)–(16)]；三端口满足 vw1/N1=vw2/N2=vw3/N3、N1·iL1=N2·iL2+N3·iL3，各绕组 (Lkm+RLm·Δt)iLm(k+1)=Lkm·iLm(k)+Δvm(k+1)Δt [pdf:p10 Eq. (17)–(19)]。

### 实验与模型配置（Table II & III）

| 类别 | 关键参数 [pdf:p7 Fig. 10]、[pdf:p8 Table II–III] |
|---|---|
| 平台与工况 | V1=200 V，V2=80–120 V，f_s=20 kHz，100–2000 W，UF3C065030K4S，n=2；LeCroy 8058HD（8 ns/pt），dSPACE 1202 |
| 源域（单 L） | Lk=160 μH，RL=1.2 mΩ，TPS（D0,D1,D2）；200 序列：训 5（2.5%）、测 10（5%）、验 185/180（92.5%） |
| 目标域 1–3 | 域 1：串联 LC（Cs=760 nF，TPS）；域 2：NPC-DAB（HPS-DC：D0–D2,φ1,φ2）；域 3：三端口（Lk1–3=53.3 μH，RL1–3=0.4 mΩ，1:1:1，PPS）；均 0/0/200 |
| 网络与训练 | T²PA：后向欧拉，Δt_k=200 ns，N_T=250 步，PyTorch Adam，lr=1e-7，50 epoch；MDN：vp,vs 输入，2 层×8 单元，2 高斯 |

### 源域基准 MAE（10 次重复统计）[pdf:p10 Table IV]

| 模型 | Train (A) | Test (A) | Val (A) | P-Value |
|---|---:|---:|---:|---:|
| SVR | 2.049 | 1.780 | 1.991 | 1.12E-13 |
| LSTM | 1.246 | 1.129 | 1.193 | 1.55E-6 |
| TCN | 0.472 | 0.744 | 0.726 | 2.61E-6 |
| TST | 0.585 | 0.567 | 0.569 | 1.59E-4 |
| Physics-in-loss | 0.264 | 0.240 | 0.264 | 3.63E-4 |
| **T²PA-MDN** | **0.215** | **0.182** | **0.161** | — |

- **精度与 MAPE**：Val MAE 较 TST 降 71.7%、较 Physics-in-loss 降 39% [pdf:p11 Sec. VI]；源域 T²PA 单体 R²=99.82% [pdf:p8 Fig. 12]、[pdf:p9 Sec. IV-C]。Fig. 17 MAPE：源域单 L（训练辨识 θ）iL=2.27%；目标域（先验赋值 θ）域 1 iL=3.52%、vC=4.67%，域 2 iL=3.13%，域 3 iL1=4.08%、iL2=5.3%、iL3=3.19% [pdf:p11 Fig. 17]。

### 原稿微差
1. **样本与步长**：验证集 Sec. IV-B 写 185（92.5%）[pdf:p7]，Table III 写 180（92.5%）[pdf:p8]；Sec. IV-B 写 "200 and 250 ns" [pdf:p7–p8]，Fig. 11 标 N_T=250 步、Δt_k=200 ns [pdf:p8]。
2. **符号与图式**：Table I 写 L2(θ)，Eq. (10b)/Fig. 11 为 L2(w,b) [pdf:p6]、[pdf:p8]；Eq. (17) 第 2–3 行写 vw2-vs、vw3-vt，Eq. (19)/Fig. 15 为 vs-vw2、vt-vw3，Table III Case 3 索引 Eq. (17) 非 Eq. (19) [pdf:p8]、[pdf:p10]；Eq. (16) 为联立隐式式，Fig. 13 按 vC(k)→iL(k+1)→vC(k+1) 连接；Fig. 14 标 NPC 开关 s1–s12、q1–q12，Fig. 2 为 s1–s8、q1–q8 [pdf:p3]、[pdf:p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 锚点 | 核心内容与回查点 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、Sec. I | 元信息、基金、DOI 与背景引言 |
| [pdf:p2] | Sec. I、Fig. 1 | 白/黑/灰盒对比与 physics-in-loss 局限 |
| [pdf:p3] | Sec. I–II、Fig. 2 | 贡献；DAB 族电路与 TPS/HPS-DC/PPS |
| [pdf:p4] | Sec. II-B–III-B、Fig. 3–4、Eq. (1)–(2) | 拓扑迁移、总框图与状态方程 |
| [pdf:p5] | Sec. III-B/C、Fig. 5–7、Eq. (3)–(8) | 显/隐式欧拉、变形图与 MDN |
| [pdf:p6] | Sec. III-C–E、Table I、Eq. (9)–(10b) | 顺序训练伪代码、损失与三步迁移 |
| [pdf:p7] | Sec. III-E–IV-B、Fig. 8–10 | 两栖迁移、协同优化、2 kW 样机 |
| [pdf:p8] | Sec. IV-B、Table II–III、Fig. 11–12、Eq. (11)–(13) | 配置总表、训练曲线、R²=99.82% |
| [pdf:p9] | Sec. IV-C/D、Fig. 13–14、Eq. (14)–(16) | 串联 LC 与 NPC-DAB 仿真对比 |
| [pdf:p10] | Sec. IV-D–V-A、Fig. 15–16、Table IV、Eq. (17)–(19) | 三端口仿真、雷达图与 MAE 表 |
| [pdf:p11] | Sec. V–VI、Fig. 17–19 | 四域 MAPE、源域/域 1 实测与结论 |
| [pdf:p12] | Sec. VI、Refs [1]–[30]、简介 | 未来工作、30 篇引文与前两位简介 |
| [pdf:p13] | 作者简介（续） | 其余六位作者履历，无技术数据 |
