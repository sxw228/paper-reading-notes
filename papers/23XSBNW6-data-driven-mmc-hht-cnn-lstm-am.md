# Data-Driven Modeling of Modular Multilevel Converters Based on HHT and CNN-LSTM-AM Neural Network

**作者**：Jiangbin Tian, Jinbin Zhao, Guohui Zeng, Xiangchen Zhu, Bo Huang, and Lei Wang
**出处**：IEEE Transactions on Industrial Electronics, Vol. 72, No. 9, pp. 8725–8735, Sep. 2025（在线：2024-08-09）
**年份**：2025
**DOI**：10.1109/TIE.2024.3433509
**Zotero key**：23XSBNW6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
MMC 机理模型维数高，需在精度与效率间折中；现有电力电子数据驱动建模多面向 VSG，单 LSTM 难以胜任 MMC 复杂非线性映射，且常规电气量无法直接拟合电网频率 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **单步时序回归**：以前 50 步（默认 0.1 ms，窗 5 ms）输入矩阵 B_t∈R^(p×s) 预测下一时刻单输出 D_(t+1)；输出特征不作输入，各目标独立建模 [pdf:p2 Fig. 1] [pdf:p4–p6 Sec. V]。
2. **CNN-LSTM-AM**：Max-Min 归一化至 [-1, 1]，经单层卷积、池化、展平、全连接、Dropout、单层 LSTM、Dropout 与注意力聚合（AM）输出；Glorot 初始化、MAE 损失、Adam 训练，依验证集 RMSE/R² 调参 [pdf:p3–p4 Fig. 2–3] [pdf:p6 Alg. 1]。
3. **泛化与 HHT 频率增强**：多指令联合训练，测试并入训练集极值维持缩放一致 [pdf:p6–p7 Sec. V-D]；对电压/电流作 HHT 提取 IMF 瞬时幅频，增补电压 IMF1 瞬时频率及电流 IMF1/2 瞬时幅值作频率输入 [pdf:p4–p5 Sec. IV] [pdf:p9 Sec. VI-E]。
4. **复杂度与约束**：复杂度 O(kmp²)，单步预测耗时与采样率无关；闭环控制采样周期须大于单步预测耗时（0.339 ms）[pdf:p4 Sec. III]。

### 精确边界条件
- **已验证范围**：① 逆变有功阶跃（2 s P_ref 700→1000 kW，0.1 ms，9 特征）[pdf:p7–p8 Table V]；② 整流减载（0.8 s 并 100 Ω、1 s 100→50 Ω，0.1 ms，8 特征）[pdf:p7–p8 Table VI]；③ 逆变 1 μs 对比小信号模型（0.6 s P_ref 70→100 kW）[pdf:p8–p9 Sec. VI-D]；④ 不平衡电网频率建模（A 相电压 1–1.1 s 跌落至 60%，Simulink 数据）[pdf:p5 Fig. 5] [pdf:p9 Sec. VI-E]。
- **显式前置条件**：依赖多工况离线训练集，测试须引入训练集极值；平衡电网仅取单相电压/电流；闭环控制采样周期须 >0.339 ms [pdf:p4–p6 Sec. III–V]。
- **本文未涵盖或未报告**：闭环 MPC 与数字孪生仅展望未实测 [pdf:p9 Sec. VII]；频率模型未报 RMSE/R² 与 HHT 耗时 [pdf:p9 Sec. VI-E]；未报样本数、划分比、epochs、阈值 e 及 Table II 中 m, p [pdf:p4 Table II] [pdf:p6 Alg. 1]；摘要/VI-A 称仿真，Fig. 8 示 Rtunit 平台，VI-E 注 Simulink，未逐算例区分来源 [pdf:p1 Abstract] [pdf:p7 Fig. 8]；Table V 缺 f_12，Table VI 缺 V_AC_f_4/P_9/Q_10 [pdf:p5 Table III] [pdf:p8 Table V–VI]；黑箱模型不揭示机理 [pdf:p9 Sec. VI-D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与配置
- **LSTM 与评估**：f_t,i_t,o_t=σ(W[h_(t-1),x_t]+b)，C_t=f_t*C_(t-1)+i_t*tanh(W_c[h_(t-1),x_t]+b_C)，h_t=o_t*tanh(C_t) [pdf:p3 Eq. 1–3]；MAE=(1/n)∑|y_i−ŷ_i|，E_RMSE=√[(1/n)∑(ŷ_i−y_i)²]，R²=∑(ŷ_i−ȳ)²/∑(y_i−ȳ)²，w_j~U[±√(6/(n_i+n_(i+1)))] [pdf:p3 Eq. 4] [pdf:p6 Eq. 9–10]。
- **HHT**：h(t)=(1/π)∫_{-∞}^{∞}[x(t)/(t−τ)]dτ（原稿分子印 x(t)），A[x(t)]=x(t)+jh(t)=a(t)e^{jθ(t)}，θ=arctan(x(t)/h(t))（原稿印式），f=(1/2π)dθ/dt，a=√(x²+h²) [pdf:p4–p5 Eq. 5–8]。
- **平台与参数**：Python 3.9/tensorflow.keras，Xeon W-2245/64 GB/双 2080 Ti，36 子模块 Rtunit 平台 [pdf:p7 Sec. VI-A]。超参数：卷积 64 核/尺寸 1/ReLU，池化 1/ReLU，LSTM 20，Dropout 0.1，Adam，batch 32，lr 0.001，窗 50 步(5 ms)，MAE [pdf:p4 Table I]。电路：n=36，f_0=50 Hz，表印桥臂电容 1 mF（Bridge arm capacitance）、R_arm=1 μΩ、子模块 7 mF、V_ac=400 V、V_dc=200 V、R_load=100 Ω [pdf:p7 Table IV]。
- **复杂度与耗时（V-B-V_APC）**：CNN-LSTM/LSTM/本文模型复杂度 O(kmp²)(2.3232×10⁸)/O(mp²)(3.63×10⁶)/O(kmp²)(2.3232×10⁸)；训练 0.707/0.678/0.773 ms；预测 0.304/0.309/0.339 ms；E_RMSE 1.1202/1.3275/1.0289 [pdf:p4 Table II]。

### 核心量化表（逆变、整流与 1 μs 对比）[pdf:p8 Table V–VI, Sec. VI-D]

| 工况与特征 | 本文模型 (RMSE/R²) | 基线 (RMSE/R²) |
|---|---|---|
| 逆变 APC_1/ALC_2 | 0.6206/0.9970；1.0289/0.9998 | 1.2391/0.9881；2.1431/0.9805 |
| 逆变 ILA_3–ILC_5 | 0.4976–0.6994 / 0.9930–0.9964 | 0.6924–0.9239 / 0.9893–0.9932 |
| 逆变 VA_7/IA_8 | 43.6648/0.9995；2.5535/0.9998 | 131.1123/0.9842；5.8673/0.9786 |
| 逆变 P_9/Q_10/综合 | 3438.3980/0.9993；913.5273/0.9957；**0.9967** | 8810.269/0.9956；1808.8294/0.9772；**0.9863** |
| 整流 V_AC_A_2/B_3/I_AC_A_5 | 0.6325–0.8108 / 0.9997–0.9999 | 0.7045–0.999 / 0.9998–0.9999 |
| 整流 ILA_6–ILC_8 | 0.8718–1.1206 / 0.9456–0.9773 | 1.0703–1.261 / 0.9043–0.9605 |
| 整流 U_load_11/Theta_12/综合 | 1.8722/0.8645；0.2438/0.9743；**0.9662** | 2.4387/0.802；0.351/0.8971；**0.9365** |
| 逆变 1 μs 有功 P（小信号） | 3501.2582 / **0.9995** | 12410.4559 / **0.9503** |

> **原稿口径微差**：① III-B 称 1 μs 用于 VI-E，实用于 VI-D [pdf:p4 Sec. III-B] [pdf:p8 Sec. VI-D]；② Table II 标 V-B-V_APC（正文称下桥臂电容/V-A 平台），LSTM 1.3275 异于 Table V ALC_2(2.1431)/APC_1(1.2391)，仅本文模型 1.0289 同 ALC_2 [pdf:p4 Table II] [pdf:p8 Table V]；③ Table III 逆变缺 11 号（Pref_6 在 VI-B 作 Pref_11），整流 U_load_11 单位印 /A（Fig. 9b6 为 V）[pdf:p5 Table III]；④ Table IV 为 400 V/200 V，算例含 700–1000 kW、直流 340–400 V、70–100 kW、±5000 V [pdf:p5 Fig. 5] [pdf:p7–p9 Fig. 9–10]；⑤ Fig. 5 正文称电流 IMF1/2 幅值，图注与红字印电压 [pdf:p5 Fig. 5]；⑥ Alg. 1 第 21 行重号且误引 Eq. 5–6（实为 Eq. 9–10）[pdf:p6 Alg. 1]；⑦ Fig. 10 总注写 frequency model，实含 (a) 有功对比 [pdf:p9 Fig. 10]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 关键资产 | 直看要点 |
|---|---|---|
| [pdf:p1 首页] | 题名、摘要、脚注、I-A | 元数据、TIE 2025 卷期、DOI 与综述 |
| [pdf:p2 贡献] | Fig. 1、I-B/C、Sec. II | 单步预测图、贡献与 [12] 演进 |
| [pdf:p3 网络] | Fig. 2–3、Eq. 1–4 | 网络结构、训练预测框图、LSTM/MAE |
| [pdf:p4 耗时] | Table I–II、Fig. 4、Eq. 5–6 | 超参数、张量图、0.339 ms 耗时与约束 |
| [pdf:p5 HHT] | Fig. 5、Table III、Eq. 7–8 | 跌落 HHT 波形、特征表与图注微差 |
| [pdf:p6 流程] | Fig. 6、Alg. 1、Eq. 9–10 | 建模框图、伪代码、RMSE/R² 与缩放 |
| [pdf:p7 平台] | Fig. 7–8、Table IV、VI-A–C | 泛化图、36 子模块平台与电路参数 |
| [pdf:p8 结果] | Fig. 9(a1)–(b6)、Table V–VI | 12 波形与误差表；直看 Q_10/U_load_11 |
| [pdf:p9 对比] | Fig. 10–11、VI-D–VIII | 1 μs 纹波放大、频率对比与 MPC 展望 |
| [pdf:p10 文献] | Sec. VIII、Refs 1–21、简介 | 结论、21 篇引文与前三位作者简介 |
| [pdf:p11 简介] | 作者简介(4–6) | Xiangchen Zhu、Bo Huang、Lei Wang |
