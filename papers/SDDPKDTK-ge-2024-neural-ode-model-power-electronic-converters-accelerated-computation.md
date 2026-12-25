# Neural ODE Model of Power Electronic Converters With Accelerated Computation and High Fidelity

**作者**：Hanchen Ge, Yaofeng Liang, Jinpeng Lei, Canjun Yuan, Zhicong Huang
**出处**：IEEE Transactions on Circuits and Systems—I: Regular Papers, Vol. 71, No. 12, pp. 6363–6374
**年份**：2024
**DOI**：10.1109/TCSI.2024.3460803
**Zotero key**：SDDPKDTK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：SPICE/SABER 每步迭代隐式非线性方程且受开关步长制约；理想/开关函数/平均化模型在强非线性下难保纹波；纯数据网络(FCNN/LSTM/CNN/Attention)缺物理先验且难闭环集成 [pdf:p1–p2 Fig.1]。本文融 ODE 求解器先验，以显式 Neural ODE 替代迭代，兼顾加速与大信号/纹波精度 [pdf:p2–p3 Fig.2]。
- **方法机制**：① 半显式 DAE 映射为显式网络 f_NN([x,u,t*],θ)，以 PWM 作类位置编码的周期有界时间编码 t* [pdf:p3 Eq.(1)–(10)]；② Remez 等纹波高通 FIR（Parks-McClellan 定阶）构 FMSE 损失分离大信号与高频纹波 [pdf:p4 Eq.(14)–(16),Fig.3]；前向数值积分、反向伴随灵敏度+自动微分，改版 `torchdiffeq` 支持变输入、时间编码与小批量训练 [pdf:p4–p5 Eq.(17)–(20),Fig.4,Alg.2]；③ 导出为 Simulink MATLAB Function 接积分器与连续 PI 闭环（每步记忆输出→FCNN→状态更新），训练定步长 RK4、部署切变步长 `dopri45` [pdf:p6 Fig.6,Table I]。
- **验证边界与差异**：贡献 3 提 buck/boost/buck-boost [pdf:p2]，但正文仅训练验证 Buck/Boost，无 Buck-Boost 数据 [pdf:p5–p6] [pdf:p9–p11]；Table IV 仅列 Buck（正文称含 Boost）[pdf:p8]；SEPIC/全桥仅做 FLOPs 估算 [pdf:p7–p8]。参考为 Simscape 默认 SPICE IGBT/Diode，状态仅 i_L,v_C，不含损耗/热/ns 尖峰；误差线性插值至 1e-5s 计算；闭环无定量误差；未比对平均化/理想模型或其他 NN [pdf:p5–p9]。记述差异：正文 `[4,32,32,2]`（前两层 Leaky-ReLU）vs Fig.6 5 路输入(`0.01iL,0.01vC,d,0.01vi,t*`)与 Table III 1248 FLOPs；Fig.2 标 x+αx*k vs Eq.(14) α 在原信号项；Table III 详细 DP 在 N=1e6 仍列 9.6e6，Table IV 拼作 `dorpri45`；正文称 Buck MAPE<0.1%，Table V 400Hz 为 0.110%（均值 0.077%）[pdf:p2] [pdf:p4–p10]。
- **未报告项**：CPU 型号、MATLAB/Simulink 版本、训练耗时、Boost 实测速度、FIR 阶数 N、Leaky-ReLU 负斜率及无 FMSE 消融 [pdf:p4–p8]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - DAE/NODE：dx/dt=g_2(K[x,u]^T,t), h(K[x,u]^T,t)=0 消去 [v,i,v_n]^T=K[x,u]^T；替代 dx/dt=f_NN([x,u,t*],θ)（u=[d,v_i]^T, x=[i_L,v_C]^T, t*=1(t mod T>d) 或 0）；x(t_2)=x(t_1)+∫f_NN dt（Eq.(12) RK4），变步长 |x^(h/2)-x^(h)|/15≤ε [pdf:p3–p4 Eq.(1)–(13),Alg.1] [pdf:p5 Eq.(22)]。
  - FMSE/伴随：L_f=αL_mse(x,x̂)+L_mse(x*k,x̂*k)，k=remez(N,f,a,f_s)（Buck 频带[0,0.5fs]、幅带[0,0.5]、α=0.1）；a_θ(t_1)=a_θ(t_0)-∫a^T(∂f_NN/∂θ)dτ [pdf:p4–p5 Eq.(14)–(20)] [pdf:p6 Table I]。
  - FLOPs/指标（n 节点, b/n_l/n_n 支路, a=2b+n-1, 步数 N, 迭代 m, 维数 o/l）：SVD a(a-n_n)^2, 牛顿 2Nmn_n((n_l+n-1+b)a^3+an_n), DP 12(o^2+ol), NODE ∑_{1}^3 n_i n_{i-1}+12(o^2+ol) [pdf:p7–p8 Eq.(28)–(34),Table II]；指标 MSE/FMSE/MAE/MAPE 及与 f_perturb 相关性 ρ [pdf:p4] [pdf:p9–p10 Eq.(38)–(40)]。
- **实验与训练配置（Fig.5–6, Table I）**：
  - 电路/SPICE（Buck/Boost 共用）：L=5mH(并阻1e-9Ω), C=4mF(串阻1e-6Ω), R=1Ω, f_pwm=10kHz；IGBT I_ces=2mA(@600V), V_ge(th)=6V, V_ces=2.6V(@400A,10V), 输入/反传电容 26.4/2.7nF；Diode I_s=1e-12A, N=1, T=25°C, BV=200V；PI k_i=0.5, k_p=0.0005 [pdf:p5–p6]。
  - 数据/训测：`daessc`(Tsmax=1e-6s) 120×0.5s 下采样至 1e-6s(120×5e5×4)；v_dc=80V, v_ac=20V, f_perturb~U(0,2000)Hz, d 每 0.01s 阶跃 U(0,1), 初值 0V/0A。RTX 3090Ti(PyTorch), RK4(1e-5s,间隔10), Adam(lr=0.01), Batch 64/长100/α=0.1；每 20 epochs 测 Batch 128/长1000, 多轮 FMSE<1e-3 停(约20,000 epochs)；开环 `dopri45`(Tsmax=1e-5s), 10频点×48×0.04s [pdf:p5–p6 Table I] [pdf:p9]。

**表 1：FLOPs（Table II–III，m=10,o=2,l=2，`[4,32,32,2]`；总计同主导项）** [pdf:p7–p8]

|拓扑(n;b,n_l,n_n;a;N)|详SVD|详Newton/总|详DP|NODE NN|NODE DP/总|
|---|---|---|---|---|---|
|(a)Buck(3;6,4,2;14;1e5)|2016|1.3e11|9.6e6|1248|1.5e9|
|(b)SEPIC(4;8,6,2;19;1e5)|5491|4.7e11|9.6e6|1248|1.5e9|
|(c)全桥(8;16,8,8;39;1e6)|37479|3.0e14|9.6e6|1248|1.5e10|

**表 2：Simulink 速度（Table IV，Buck 10kHz，100 次均值，10s，Tsmax=1e-5s）** [pdf:p8]

|模型|求解器|均CPU|总步数|单步均时|备注|
|---|---|---|---|---|---|
|详细(Simscape)|`daessc`(imp.rk45)|1833.60s|74,999,905|2.44e-5s|—|
|NODE(MATLAB Fn)|`dorpri45`|9.37s|1,000,002|9.36e-6s|195.7×(正文>200×);未列Boost|

**表 3：开环误差（Table V，200–2000Hz 10 频点×48×0.04s；Vi;VC0;IL0：Buck [60,100];[0,120];[0,120]，Boost [10,70];[20,50];[60,80]）** [pdf:p9–p10]

|拓扑|指标|最小(Hz)|最大(Hz)|均值|ρ|
|---|---|---|---|---|---|
|Buck|MSE/FMSE|4.58E-4/8.23E-4(1800)|1.49E-3/2.67E-3(400)|9.15E-4/1.64E-3|-0.57|
|Buck|MAE/MAPE|1.41E-2/0.051%(1800)|2.97E-2/0.110%(400)|2.04E-2/0.077%|—|
|Boost|MSE/FMSE|1.63E-3/2.92E-3(1800)|1.85E-3/3.31E-3(1000)|1.73E-3/3.11E-3|-0.50|
|Boost|MAE/MAPE|3.99E-2(1800)/0.123%(1400)|4.26E-2/0.142%(1000)|4.12E-2/0.131%|—|

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|概览|直看场景|
|---|---|---|---|
|[pdf:p1]|Abs,Sec.I|题录、资助、摘要与建模综述|题录与立论|
|[pdf:p2]|Fig.1–2,Sec.I|四级谱、NODE 对照、3 贡献|Fig.2 与 FIR 差异|
|[pdf:p3]|Sec.II.A–B,Eq.(1)–(11)|半显式 DAE、NODE、PWM 编码|DAE 与 Eq.(10)|
|[pdf:p4]|Alg.1,Eq.(12)–(19),Fig.3|DP、FMSE 时频分离、伴随|Fig.3 10kHz 谱|
|[pdf:p5]|Fig.4–5,Alg.2,Eq.(20)–(22)|伴随、训练、Buck 电路|Fig.5 支路器件|
|[pdf:p6]|Table I,Fig.6,Sec.II.E–F|全参数表(图)、Simulink 闭环|Table I 与 5 输入|
|[pdf:p7]|Table II,Alg.3,Eq.(23)–(28)|FLOPs 拓扑表(图)、SVD 仿真|Table II 与 SVD|
|[pdf:p8]|Table III–IV,Eq.(29)–(34)|FLOPs/速度表(图)与牛顿估算|Table III–IV 原值|
|[pdf:p9]|Table V,Fig.7,Eq.(35)–(39)|10 频点误差(图)、开闭环 IO|全 10 频点误差|
|[pdf:p10]|Fig.8–9,Eq.(40),Sec.IV|开环 300/2500Hz 波形误差|2500Hz 与 dx/dt|
|[pdf:p11]|Fig.10,Sec.V,Refs[1]–[12]|闭环 Buck/Boost 阶跃波形|闭环误差幅值|
|[pdf:p12]|Refs[13]–[34],Bio|参考文献与 5 作者简历|引文与作者|
