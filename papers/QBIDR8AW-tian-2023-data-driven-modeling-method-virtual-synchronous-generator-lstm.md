# A Data-Driven Modeling Method of Virtual Synchronous Generator Based on LSTM Neural Network

**作者**：Jiangbin Tian, Guohui Zeng, Jinbin Zhao, Xiangchen Zhu, and Zhenhua Zhang
**出处**：IEEE Transactions on Industrial Informatics, Vol. 20, No. 4
**年份**：2024
**DOI**：10.1109/tii.2023.3333673
**Zotero key**：QBIDR8AW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **研究问题**：VSG 小信号模型忽略滤波电容、线阻与开关谐波并作小角度线性化 [pdf:p3 Sec. II-B]；双机并联传函特征根超 29 个（引 [24]），且光伏/风电波动加大建模难度 [pdf:p3 Sec. II-C]。既有数据驱动法 [17] 仅用单步输入、未利用时序相关性且缺多场景流程，本文据此提出多步长 LSTM 等效建模法 [pdf:p2 Sec. I]。
- **方法机制**：① Simulink 定步长采时序电气量组二维数组（首列单输出，余为输入；三相仅取 A 相，输出不兼输入），同工况变参采多组并分训练/验证/测试集 [pdf:p4–p5 Sec. III-B–C, Fig. 4]；② Min-Max 缩至 [-1,1] [pdf:p6 Eq. (11)]，以短于开关周期步长构滑窗捕捉高频纹波与时序依赖 [pdf:p7–p8 Sec. IV-E, Fig. 8]；③ 单层 LSTM 接线性层，以 MAE 与 Adam 训练并按验证集 RMSE/R² 调参 [pdf:p6–p7 Sec. IV-C, Algorithm 1]；④ 含噪场景前置 RAE/DTDL 降噪 [pdf:p10–p11 Sec. V-E]。
- **验证边界与未报告项**：全部验证基于 Simulink 仿真与 Python 离线训测，覆盖 PV/风电 VSG（功阶跃、频跌、A-G/A-B 故障）、恒压源单机（对标小信号）、非对称双机并联及孤岛/并网无缝切换 [pdf:p8–p10 Sec. V-A–C]。故障工况不计继电保护动作 [pdf:p8 Sec. V-A3]，每工况仅预测单标量输出 [pdf:p4 Sec. III-B]。原文未报告：实物/HIL 硬件验证、仿真组数与参数扫描范围、数据集划分比、训练/推理耗时、SVR/GRU/N-BEATS 与 DTDL/RAE 超参、故障电阻、小信号标幺参数、Fig. 7 调参场景及双机并联是否分机独立输入。
- **原文内部差异**：① Table III 与 Sec. IV-E(1) 采样间隔 1 μs（5 ms=5000 点），Sec. IV-E(2) 误印为 1 ms [pdf:p5 Table III]、[pdf:p8 Sec. IV-E]；② RNN 并联 R² 在 Table V 为 0.6883 [pdf:p9 Table V]、Table VII 为 0.6683 [pdf:p11 Table VII]；③ Fig. 12(b1)/(b2) 图注与横轴工况（1.35–1.70 s 切换 vs. 1.0–2.2 s 并联）对调 [pdf:p10 Fig. 12]。

## 2. 关键公式、实验配置与核心量化表

- **公式与复杂度**：J(dω/dt)=T_m-T_e-D(ω-ω_0)，θ=∫(ω-ω_0)dt [pdf:p2 Eq. (1)]；U_abc=E_abc-I_abc(R_abc+jX_abc)，L(di_abc/dt)=e_abc-u_abc-Ri_abc [pdf:p3 Eq. (2)–(3)]；小信号 G(s)=P_e*(s)/P_ref*(s)=(ω_0 S_E/H)/[s²+(D_p/H)s+ω_0 S_E/H] [pdf:p3 Eq. (4)]。LSTM 含非共享权遗忘门 f_t=σ(W_fh h_{t-1}+W_fx x_t+b_f)、输入门 i_t、候选态 C̃_t、细胞态 C_t=f_t*C_{t-1}+i_t*C̃_t、输出门 o_t 与 h_t=o_t*tanh(C_t) [pdf:p5–p6 Eq. (6)–(10)]；复杂度 O(mp²)，稳压源 p=10、2 s（m=2×10⁶）得 O(2×10⁸)（工程可降至 1 ms）[pdf:p6 Sec. IV-B]。Min-Max 缩至 [-1,1] [pdf:p6 Eq. (11)]；MAE=(1/n)∑|y_i-ŷ_i| [pdf:p6 Eq. (12)]；RMSE=√[(1/n)∑(ŷ_i-y_i)²]，R²=∑(ŷ_i-ȳ)²/∑(y_i-ȳ)² [pdf:p5 Eq. (5)]。
- **平台、参数与特征**：Simulink R2022a、Python 3.9/TF.Keras 2.11.0、Xeon-W-2245/64 GB/2080 Ti [pdf:p8 Sec. V]。U_dc=800 V，U=380 V，f_0=50 Hz，C_f=100 μF，L_f=0.8 mH，L_g=1.2 mH，J=0.2 kg·m²，D=15，f_sw=20 kHz [pdf:p8 Table IV, Sec. IV-E]。工况：PV（Soltech 1STH-215-P，40×80，25 °C，1000 W/m²）1 s 100→150 kW；风电（8 m/s，0°）1 s 5→10 kW；频跌 1 s 降 0.55 Hz；1–1.5 s A-G/A-B 故障 [pdf:p8 Sec. V-A1–3]；并联（VSG1 附 0.05 Ω/5 mH，VSG2 附 0.1 Ω/1 mH）1 s 20→40 kW、2 s 5→10 kvar [pdf:p9 Sec. V-A4]；切换 1.2 s 指令、约 1.4 s 合 PCC [pdf:p9–p10 Sec. V-A5]；稳压源 1.5 s 100→150 kW [pdf:p10 Sec. V-B]。通用输入 9 项：V_abc、I_abc（A 相）、P、Q、E0、omega_VSG、omega_grid、P_ref、Q_ref；分布式电源增 P_DG/输 I_abc_a；并联输 omega；切换增 order、switch/输 omega [pdf:p4 Table I–II]。超参：1 层 10 节点、ReLU、Dropout 0.1、Adam（调优 RMSE 0.0059/R² 0.9984）、batch 32、lr 0.001、1 μs、5000 步（5 ms）[pdf:p5 Table III]、[pdf:p7 Fig. 7]。

**五算法跨场景误差（Table V/VII [pdf:p9 Table V]、[pdf:p11 Table VII]）**

|算法|PV (RMSE/R²)|Wind (RMSE/R²)|并联 (RMSE/R²)|切换 (RMSE/R²)|均 R²|
|---|---|---|---|---|---|
|SVR|8.8951/0.8954|10.1025/0.9033|0.431/0.7814|0.1921/0.7225|0.8256|
|RNN|5.9559/0.9713|7.0906/0.9491|0.6238/0.6683*|0.0505/0.9804|0.8922|
|GRU|1.0653/0.9998|1.1125/0.9985|0.042/0.9987|0.0302/0.9871|0.996|
|N-BEATS|1.4322/0.9989|1.3355/0.9983|0.0204/0.9995|0.0048/0.9978|0.9986|
|**LSTM**|**1.0703/0.9998**|**1.0976/0.9988**|**0.0296/0.9993**|**0.0105/0.9961**|**0.9985**|

*\*RNN 并联 R²：Table VII 为 0.6683，Table V 为 0.6883。Sec. V-B 对标小信号：LSTM 为 0.2672/0.9999，小信号为 4.1287/0.9728 [pdf:p10 Sec. V-B]。*

**步长对比（Table VI [pdf:p10 Table VI]）与噪声鲁棒性（Table VIII [pdf:p11 Table VIII]）**

|Table VI 场景|step=5000 (RMSE/R²)|step=1 (RMSE/R²)|
|---|---|---|
|无缝切换|0.0125/0.9446|0.0397/0.9945|
|双 VSG 并联|0.0251/0.9995|0.358/0.8991|
|单机 VSG|0.2407/0.9999|1.0071/0.9984|
|**综合**|**0.0928/0.9978**|**0.4683/0.9474**|

|Nosie/dB|LSTM (R²/RMSE)|LSTM+DTDL (R²/RMSE)|LSTM+RAE (R²/RMSE)|
|---|---|---|---|
|0|0.9994/0.0213|0.9995/0.0197|0.9996/0.0166|
|10|0.9541/0.92|0.9915/0.0582|0.9873/0.102|
|20|0.8857/2.4875|0.9822/0.1543|0.9701/0.4013|
|30|0.8419/3.2101|0.9788/0.2874|0.9433/1.1087|
|40|0.8125/3.842|0.9755/0.3415|0.934/1.4125|

## 3. 视觉与证据地图（逐页回查索引）

|物理页|核心资产|直看原页图场景|
|---|---|---|
|[pdf:p1]|题名/作者/摘要、Sec. I|核题录、NSFC 52177184 与综述。|
|[pdf:p2]|Sec. I 贡献、II-A、Eq. (1)|核 [17]–[22] 评述与转子方程。|
|[pdf:p3]|Fig. 1–2、Eq. (2)–(4)|查 VSG 拓扑与小信号框图。|
|[pdf:p4]|Fig. 3–4、Table I–II(图)|必看：无文本表；查流程 Fig. 4。|
|[pdf:p5]|Table III(图)、Eq. (5)–(7)、Fig. 5|必看：无文本表；查门控图。|
|[pdf:p6]|Fig. 6、Eq. (8)–(12)、IV-B|查网架、O(mp²) 与 Eq. (11)–(12)。|
|[pdf:p7]|Fig. 7(a)–(c)、Algorithm 1|查超参曲线与伪代码。|
|[pdf:p8]|Fig. 8、Table IV(图)、V-A1–3|必看：无文本表；查滑窗与工况。|
|[pdf:p9]|Fig. 9–11、Table V(图)|必看：无文本表；查峰谷波形。|
|[pdf:p10]|Fig. 12、Table VI(图)|必看：无文本表；查跳变与纹波放大。|
|[pdf:p11]|Table VII–VIII(图)、V-E、VI|必看：无文本表；核消融与噪声表。|
|[pdf:p12]|文献 [13]–[33]、作者简介|溯源 [17],[23],[24],[32],[33]。|
