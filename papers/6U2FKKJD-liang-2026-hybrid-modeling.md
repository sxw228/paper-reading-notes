# Hybrid Modeling Approach Combining Analytical and Neural Ordinary Differential Equations for Accelerated Simulation of Grid-tied Inverter

**作者**：Yaofeng Liang, Zhicong Huang, and Yu Chen
**出处**：IEEE Transactions on Power Electronics（Early Access）
**年份**：2026
**DOI**：10.1109/tpel.2026.3659885
**Zotero key**：6U2FKKJD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：新能源并网系统级仿真主要由慢外环主导，开关与平均化模型受高频开关/快内环采样制约致步长失配 [pdf:p1]、[pdf:p4]、[pdf:p7]；整机黑箱 NN（CNN/LSTM/NARX/Transformer）拟合外环切换、故障与斩波易过参数化 [pdf:p1–p2]。
- **三部分解耦框架**（三相 LCL 逆变器，按带宽与代数约束分区 [pdf:p2]、[pdf:p4–p5 Fig. 1, Fig. 3]）：
  1. **NODE 替代快动态**：2 隐藏层全连接 f_NN 参数化导数场，替代 Q1–Q6、SPWM、LCL 与内环（(3a)–(3f),(4),(5)），输出 dI_2d/dt、dI_2q/dt，经积分与 dq→abc 驱动受控电流源；代数边界限训练于内环，免遍历外环工况 [pdf:p2]、[pdf:p4–p6 Fig. 3–5]。
  2. **直流等效源**：滞环平均源 I_dc 替代 PWM 斩波，电容输出侧增 I_o 维持交直流功率平衡 [pdf:p4–p5 Eq.(15)–(16)]。
  3. **慢动态解析保留**：直流电容、双电压外环 PI、PLL 与 LVRT 冻结限幅保留解析式 [pdf:p2–p5 Fig. 2–3]。
- **边界、未报告项与印刷差异**：
  - 单台 4 MW 理想器件（忽略热与寄生）及理想平衡三相电网（仅取 V_gd 省 V_gq，不含非理想电网）[pdf:p2–p3]、[pdf:p6]。数据全为 Simulink 仿真并假定噪声已滤除；训练集无 V_gd>900 V（+5% 抬升测域外泛化）[pdf:p6–p7]、[pdf:p10]。仅对比开关与平均化模型，未比整机黑箱 NN；实时测试仅在 OPAL-RT OP5707XG CPU 运行，未涉 FPGA、真实控制器 HIL 或物理样机 [pdf:p7–p11 Fig. 9]。
  - **未报告**：宿主 PC、训练硬件与耗时、电阻 R1/R2（Table I 未列）、k1–k10 分布、时间编码在 Fig. 5 ③ 6 输入网络中的实现、Table V 仿真时长、Table VI 工况与超步 [pdf:p3–p7]、[pdf:p10–p11]。
  - **印刷差异**：Eq.(3g) 无 3/2 系数而 Eq.(16) 有；Eq.(9b) m=0 印作 sqrt(I_max^2-I_2q,ref^2)；p10 测试 7 误引 Fig. 6(i)/7(i)（实为 (h)）；Fig. 8 相位标 Phase(rad) 而刻度 -200..200/0..200；p11 称大步长占原 CPU 2–3%，Table VI 为 0.49% 对 10.74% [pdf:p3–p5]、[pdf:p8–p11]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：dq 主电路 (3a)–(3g)、调制 E_d,q=m_d,q·V_dc/2 (4)、内环 PI+解耦 (5)、外环电压 PI (6)–(7)、PLL (8)、LVRT（|V_ac-V_ac,ref|≥0.05 置 m=1 冻结积分且无功优先，限 I_max）(9)–(11) [pdf:p3–p4]。NODE：dx/dt=f_NN(x,z,u,θ,t) 替代 dI_2/dt=F(I_2,I_2ref,V_g,V_dc,t) (13)–(14)，u=[V_gd,V_dc]、z=[I_2d,ref,I_2q,ref]、x=[I_2d,I_2q] (17)；I_dc=P_in/V_dc-k_chop·V_dc/R_c（滞环 1.05/1.025 V_dc,rated）(15)，I_o=1.5(V_gd·I_2d+V_gq·I_2q)/V_dc (16)；rRMSE=sqrt(mean((y-ŷ)^2))/ȳ（大步长线性插值对齐）(21) [pdf:p5–p6]、[pdf:p10]。
- **参数与训练（Table I–II）**：f_s=5 kHz，L1/L2=1.8e-4/3.5e-4 H，Cf=9.099e-5 F，Rf=5e-4 Ω，Cdc=0.03 F；内环 Kp/Ki=1.2/40（Ts=5e-5 s）；外环 Kp/Ki=5/50（Ts=2e-4 s，I_max=4000 A）；斩波 Rc=2 Ω，V_dc,ref=V_dc,rated=2000 V；PLL Kp/Ki=20/200 [pdf:p4]。数据：Simulink 2024b SPS Euler 1e-6 s，P_in=4 MW，式(18)–(20) 每 0.15 s 更新 k1–k10，180×3 s 以 1e5 Hz 采样得 540×1e5×6（MAT 7.3，1.88 GB）[pdf:p6]。训练：改版 Torchdiffeq，6-48-24-2（LeakyReLU），RK4 前向、Adam、lr=2e-3（每 100 步×0.99）、Batch 128、MSE、序列长 5、间隔 5、100,000 迭代 [pdf:p7]。Fig. 5 ③ 示部署归一化：V_gd×0.001、V_dc×0.0005、四电流×0.00025，积分后×4000 反归一化 [pdf:p6 Fig. 5]。
- **测试口径**：Table III 为 MATLAB RK4 2 s（加减乘 1、除 2、三角 10 FLOPs，不含调用/访存/求解器，5 次平均）[pdf:p7]；Table IV–V 为 Simulink Euler，初值 V_dc=2000 V、50 Hz 峰值 900 V，1–4 MW 均取 48 点测 rRMSE，耗时 5 次平均；Fig. 8 在 0.8 MW 加 5% V_dc,ref 与 V_gd 扰动 [pdf:p9–p10]。

**表 1：MATLAB 2 s 开销（Table III）与 OPAL-RT 5707XG CPU（Table VI）** [pdf:p7]、[pdf:p11]

|指标|开关数值|平均化|混合(小步)|混合(大步)|
|---|---|---|---|---|
|MATLAB 步长/单步 FLOPs|1e-6 s / 454|5e-5 s / 356|—|2e-4 s / 3328|
|MATLAB 总 FLOPs/CPU|3.62e9 / 45.5770 s|5.70e7 / 0.1272 s|—|1.33e8 / 0.0704 s|
|OPAL-RT 步长/CPU 占用|1e-5 s / 10.74%|未报告|1e-5 s / 8.75%|2e-4 s / 0.49%|

> 混合模型总 FLOPs 高于平均化但耗时更短，归因于 BLAS/LAPACK 矩阵优化与大步长 [pdf:p7]。

**表 2：8 工况 rRMSE（Table IV）与 Simulink CPU（Table V）** [pdf:p9–p10]

|工况(窗,s)|P|Q|V_dc|I_2d|I_2q|CPU(数,均,混;s)|
|---|---|---|---|---|---|---|
|三相短路(0.8–2.0)|0.0654|0.3900|0.0054|0.0858|0.0713|52.123,1.530,0.753|
|单相短路(0.95–1.8)|0.0139|0.0991|0.0012|0.0192|0.0922|52.102,1.507,0.749|
|功率波动(0.8–2.75)|0.0090|1.4452\*|0.0005|0.0090|1.4453\*|52.413,1.554,0.763|
|跌落-5%(0.7–2.3)|0.0070|0.0890|0.0003|0.0070|0.0872|51.820,1.584,0.777|
|抬升+5%(0.9–1.6)|0.0069|0.1297|0.0003|0.0069|0.1325|52.591,1.553,0.789|
|直流96%(1.3–2.2)|0.0081|1.5004\*|0.0006|0.0081|1.5004\*|53.018,1.642,0.765|
|低直流85%(1.3–2.2)|0.0208|1.3615\*|0.0025|0.0114|1.4184\*|53.995,1.608,0.776|
|85%波动(0.8–2.75)|0.0266|1.4371\*|0.0019|0.0266|1.4371\*|53.063,1.559,0.792|

> 短路 t=1 s 持续 0.15 s；波动 3.8→1.4→3.8 MW；跌落/抬升 1/0.3 s（抬升域外）；96%/85% 在 t=1.5 s 降 4%(0.5 s)/15%；`\*` 因 Q、I_2q 均值近零致 rRMSE>1 [pdf:p9–p10]。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容与直看场景|
|---|---|---|
|[pdf:p1]|题名、Abstract、Sec. I|作者、DOI 页脚、步长失配综述；核题名年份|
|[pdf:p2]|Sec. I–II、Fig. 1|整机 NN 与 NODE 混合分区对比；核架构边界|
|[pdf:p3]|Fig. 2, Eq.(1)–(5)|LCL 拓扑、双闭环、斩波、LVRT；必看核符号(K_pc)与连线|
|[pdf:p4]|Eq.(6)–(12), Table I|外环/PLL/LVRT 与 Table I；核原表与 Eq.(9b) 印式|
|[pdf:p5]|Fig. 3–4, Eq.(13)–(16)|混合接口、NODE 映射、I_dc/I_o；必看核耦合|
|[pdf:p6]|Fig. 5, Eq.(17)–(20)|采样、训练与部署；必看 ③ 核正文未写归一化增益|
|[pdf:p7]|Table II–III, Sec. IV-A|超参数、MATLAB FLOPs/耗时；核计费口径|
|[pdf:p8]|Fig. 6(a)–(h)|8 工况 P,Q,V_dc 波形误差；必看补轴标、短路放大与二倍频|
|[pdf:p9]|Fig. 7(a)–(h), Table IV|8 工况 I_2d,I_2q 波形与 rRMSE；核电流尖峰误差|
|[pdf:p10]|Eq.(21), Fig. 8, Table V|工况详述、Fig. 8 幅相与耗时；必看 Fig. 8 传函与高频偏差|
|[pdf:p11]|Fig. 9, Table VI, Sec. V|OPAL-RT 5707XG 实拍、CPU 占用与结论；核平台与占比|
|[pdf:p12]|Refs [21]–[34]|参考文献（含前期 NODE [29]、LVRT [30]、Torchdiffeq [32]）|
