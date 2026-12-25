# Transfer Learnable Physics-Informed Neural Network Surrogating Grid-Tied Inverters for Renewable Power System Simulation

**作者**：Canjun Yuan, Changyue Zou, and Zhicong Huang
**出处**：IEEE Transactions on Industrial Electronics
**年份**：2025
**DOI**：10.1109/TIE.2025.3613652
**Zotero key**：MTD6NVL4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：商用并网逆变器因保密呈黑盒形态，难以机理建模；纯数据驱动模型（NARX/RNN/CNN/LSTM/Transformer）在大扰动暂态、任意初值超长预测与域外泛化上受限，多逆变器逐台建模成本高 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  1. **嵌入式 DAE 隐状态网络（DANN）**：针对 NODE 缺乏代数约束及内部状态不可测，用 F_NN、G_NN 分别参数化隐状态微分方程与端口代数映射，H_NN 凭端口初值推断隐状态初值；每步以二阶龙格–库塔（RK2）两次调用 F_NN/G_NN 逐步推进 [pdf:p3–p4 Sec. II-B, Eq. (3)–(5), Fig. 4]。
  2. **预处理与短段采样**：端口量测经小波软阈值去噪和 [-1, 1] 归一化；每轮从长曲线随机截取任意起点的短片段 l 缓解刚性问题，支持任意初值启动 [pdf:p4 Eq. (6)–(10)]、[pdf:p5 Sec. III-B]。
  3. **物理一致性损失**：在数据 MSE 外加入三相三线端口电流守恒约束 i_a+i_b+i_c=0，无需内部电压或电路参数 [pdf:p4 Eq. (11)–(13)]。
  4. **仿真封装与迁移外推**：PyTorch 模型经 ONNX 封装为 Simulink (.slx) 组件即插即用 [pdf:p6–p7 Fig. 8]；对数据稀缺目标机，微调源机权重实现跨设备外推 [pdf:p4–p5 Fig. 5]、[pdf:p9 Sec. IV-D]。
- **精确边界与未报告项**：
  - **对象与数据**：训练/测试数据全源自三相两电平电流控制型（含 PLL、PI 环及饱和非线性）详细仿真模型（单机与三机并联），未用实测硬件数据训练，未验证构网型或含零序通路的不平衡故障（物理损失隐含无零序假设）[pdf:p2 Fig. 2]、[pdf:p4 Eq. (13)]、[pdf:p5 Sec. III-A]、[pdf:p9 Fig. 12]。
  - **迁移与平台**：目标机 B/C 参数相同，仅改滤波器与控制器 PI，拓扑、电压与开关频率同源机 A [pdf:p5 Table I]、[pdf:p9 Table VII]。Fig. 8 示意四类平台，定量评测仅在 Simulink 完成；OPAL-RT 仅展稳态与功率阶跃定性示波器波形，无定量误差表 [pdf:p7 Fig. 8]、[pdf:p11 Sec. IV-F, Fig. 18–20]。
  - **未报告项**：激活函数、基线 RNN/LSTM/NODE 架构与参数量、小波基与阈值 γ、电网阻抗 L_g、仿真步长/求解器与 Table XI 计算后端（CPU/GPU）、迁移层冻结策略、OPAL-RT 型号与实时步长均未报告 [pdf:p2 Fig. 2]、[pdf:p6 Table II]、[pdf:p11 Sec. IV-E–F]。Table III 与 Fig. 6/13 的 10^-3 量级 MAE 与 Table IV–VI、IX–X 安培级 MAE 存在尺度差异；Table XII 的 0–30 dB 噪声未说明参考基准与目标特征 [pdf:p6 Table III]、[pdf:p8–p11 Table IV–VI, IX–XII]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：黑盒 DAE 为 dx/dt=F_sys(x,u;λ,t)、y=G_sys(x,u;λ,t) [pdf:p2 Eq. (1)]；DANN 为 dx/dt=F_NN(x,u,y;θ,t)、y=G_NN(x,u;ζ,t)，u=[v_dc,v_abc,P_ref,Q_ref]，y=[i_abc]，4 维隐状态 x [pdf:p3 Eq. (3)]、[pdf:p5 Sec. III-A]。RK2 步进（展开式未显式含 t）：d_1=F_NN[x̂_k,u_k,ŷ_k;θ]，x̂'_{k+1}=x̂_k+d_1Δt，ŷ'_{k+1}=G_NN[x̂'_{k+1},u_{k+1};ζ]；d_2=F_NN[x̂'_{k+1},u_{k+1},ŷ'_{k+1};θ]，x̂_{k+1}=x̂_k+0.5(d_1+d_2)Δt，ŷ_{k+1}=G_NN[x̂_{k+1},u_{k+1};ζ] [pdf:p3–p4 Eq. (4a)–(4b)]。初值 x(t_1)=H_NN(u_1,y_1;ξ) [pdf:p4 Eq. (5)]；损失 L=w_data L_data+w_physics L_physics，L_physics=(1/BN_s)Σ_jΣ_k(î_{a,j}+î_{b,j}+î_{c,j})² [pdf:p4 Eq. (11)–(13)]；指标用 MAE、R² [pdf:p7 Eq. (16)–(17)]。
- **配置与参数**：i9-12900K、64 GB RAM、RTX 3090 Ti；10 kHz 采样，P_ref=5–15 kW、Q_ref=-3–3 kvar 共 500 组（20% 训练即 100 组、40% 验证、40% 测试）[pdf:p5 Sec. III-A]。源机 A：v_dc=800 V、v_grid=400 V、50 Hz、f_sw=10 kHz、L=8 mH、R_L=0.08 Ω、K_p_i=5、K_i_i=10、K_p_PLL=10、K_i_PLL=5000 [pdf:p5 Table I]；目标机 B/C：L=6 mH、R_L=0.10 Ω、K_p_i=6.5、K_i_i=20、K_p_PLL=8、K_i_PLL=5000 [pdf:p9 Table VII]。网络：H_NN 16、F_NN (64,64)、G_NN 16，隐状态 4；l=110（超长评估 2000），w_data=1.0、w_physics=0.5，Adam（初值 0.05，每 100 epoch×0.95），批 128，10,000 epochs 耗时 55 min，终值损失 <2×10^-6 [pdf:p6 Fig. 6–7, Table II]。

| 场景 | PIML 结果（原文值） | 设定与基线对照（RNN/LSTM/NODE） | 证据 |
|---|---|---|---|
| 验证集 | MSE 1.636×10^-6、RMSE 1.279×10^-3、MAE 0.992×10^-3、MAPE 4.41% | MAPE：10.33%/4.48%/7.23%；MSE(10^-6)：11.263/2.330/2.740 | [pdf:p6 Table III] |
| A-1 稳态 | i_a/b/c MAE 0.130/0.081/0.110 A（R²=0.9999）；P/Q 72.6 W/29.9 var | 13 kW, 2 kvar；P MAE：472.9/108.4/105.5 W | [pdf:p8 Table IV] |
| A-2 直流扰动 | i MAE 0.125/0.140/0.178 A；P/Q 77.8 W/70.2 var | v_dc 叠 20 V/100 Hz；P MAE：562.6/246.2/155.1 W | [pdf:p8 Table IV] |
| B-1 功率阶跃 | i MAE 0.170/0.109/0.175 A；P/Q 85.9 W/62.6 var | 1 s P_ref 14→8 kW；RNN 失稳；P MAE：742.6/141.8/129.9 W | [pdf:p8 Table V] |
| B-2 短路故障 | i MAE 0.310/0.259/0.156 A；P 97.3 W；Q 106.3 var | 跌至 80% 持续 0.1 s；Q MAE 最低为 NODE 83.6（LSTM 92.7）var | [pdf:p8 Table V] |
| C-1 初值外推 | i MAE 0.196/0.163/0.140 A；P/Q 105.7 W/52.1 var | 空载启动（10 kW,-1.5 kvar）；P MAE：818.6/337.5/192.5 W | [pdf:p9 Table VI] |
| C-2 工况外推 | i MAE 0.267/0.163/0.154 A；P/Q 118.2 W/78.0 var | 超界 17 kW, 1 kvar；P MAE：1511.9/134.6/208.6 W | [pdf:p9 Table VI] |
| 迁移与三机 | 迁移 26 min 22 s；D-1 i 0.246–0.434 A（P/Q 216.0/90.9）；D-2 0.497–0.615 A（304.5/170.2） | 从零 37 min 4 s；B/C 用 50 组微调；D-1/D-2 三相 R²=0.9999 | [pdf:p9 Table VIII]、[pdf:p10 Table IX–X] |
| 加速与抗噪 | 10 s 耗时：单机 3.2 s、三机 8.5 s；0/10/20/30 dB 噪声 MAE 0.107/0.108/0.121/0.512 | 详细模型：单机 238.9 s、三机 684.5 s；30 dB 时 R²=0.9972 | [pdf:p11 Table XI–XII] |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 关键资产 | 核心内容与回查场景 |
|---|---|---|
| [pdf:p1] | 标题、摘要、DOI、Sec. I | 论文身份、黑盒背景与纯数据驱动局限；核对题名与录用信息 |
| [pdf:p2] | Fig. 1–2、Eq. (1) | 代理概念图、三相逆变器单线图（含 L_g）与 DAE；核实黑盒边界 |
| [pdf:p3] | Fig. 3–4、Eq. (2)–(4a) | 逐步预测、DANN 展开与 RK2 数据流（含 z^-1）；查 F_NN/G_NN 接线 |
| [pdf:p4] | Eq. (4b)–(13) | RK2 校正步、H_NN、小波去噪、归一化与物理损失；核对公式定义 |
| [pdf:p5] | Alg. 1、Fig. 5、Table I | 训练伪代码、离线+迁移框图与源机 A 参数表；查训练与迁移架构 |
| [pdf:p6] | Fig. 6–7、Table II–III | 段长/权重敏感性、超参数、收敛曲线与验证表；查 w_physics=0 消融 |
| [pdf:p7] | Fig. 8–9、Eq. (16)–(17) | ONNX/Simulink 封装图、MAE/R² 与 Exp A 波形；查封装链与小扰动 |
| [pdf:p8] | Table IV–V、Fig. 10–11 | Exp A/B 表与 B/C 波形；核对 B-2 Q MAE 及大扰动/启动误差峰 |
| [pdf:p9] | Table VI–VIII、Fig. 12–13 | Exp C 表、三机并联拓扑、目标机参数与迁移曲线/耗时 |
| [pdf:p10] | Fig. 14–17、Table IX–X | 三机 Exp D-1/D-2 电流/有功波形、散点图与精度表；查暂态偏离 |
| [pdf:p11] | Table XI–XII、Fig. 18–20 | 10 s 耗时与抗噪表、OPAL-RT 实拍与示波器波形；核实 0.01/0.1 标度 |
| [pdf:p12] | References [1]–[28]、简介 | 28 篇文献（含同组 NODE [21]、DAE-PINN [27]）与作者履历 |
