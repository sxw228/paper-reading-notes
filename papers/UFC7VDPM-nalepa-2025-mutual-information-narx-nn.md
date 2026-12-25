# Mutual Information-Enhanced NARX-NN Digital Twins for Power Electronics in Smart Grid Applications

**作者**：Radosław Nalepa, Karol Najdek
**出处**：IEEE Transactions on Smart Grid, Vol. 16, No. 6 (Nov. 2025)
**年份**：2025
**DOI**：10.1109/tsg.2025.3601021
**Zotero key**：UFC7VDPM
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向智能电网电力电子变换器（PEC）构建轻量可解释 NARX-NN 数字孪生实例（DTI），免除在线求解微分方程，重构闭环电压控制 CCM Boost 开关周期内电感电流 iL 动态 [pdf:p1–p3 Sec. I–II]。
- **方法机制**：
  1. **控制与激励**：由实测三阶控制-输出传函经 D-分解法在最小功率点整定固定 PI（不加增益调度以保留振荡）；Simulink 施加宽载变化与拍频激励并加 ADC 量化噪声 [pdf:p3–p4 Sec. II, Table I–II, Fig. 1–3]。
  2. **嵌入与同步**：依 Takens 定理用延迟嵌入 α-向量重构隐式动态吸引子，引入 10 步 PWM 同步时钟 clk 解析周期内相位 [pdf:p4–p6 Sec. III, IV-B]。
  3. **输入预选**：基于黑盒外部信号（最内至电容电压 vCin），经领域初筛（>20→12）及 8 轮相关性、倾角 θ、VIF 迭代筛选，终轮严控 VIF<10，剔除派生电阻 rd_vin2iout、保留实测量 i_out，定型 4 外生输入与单输出 [pdf:p5–p7 Sec. IV, Table III, Fig. 4]。
  4. **互信息定参**：由 iL 的 sMAI 第一极大拐点定采样率 fds，再由 sMAI/cMAI 第一极小值分别定反馈与外生输入延迟 [pdf:p7–p8 Sec. V, Fig. 5–6, Table IV]。
  5. **FNN 定维与迁移**：按 FNN 与修正延迟 τ_md 选定 4D/5D 三隐藏层网络（purelin–tansig–tansig–purelin），MATLAB 先开环（OLp）训练再闭环（CLp）验证，并用实测数据离线迁移学习（TL）补偿仿实失配 [pdf:p8–p10 Sec. VI–VII]；[pdf:p13 Sec. VIII-B]。
- **精确边界与未报告项**：
  - **工况**：仅验单台 Boost、固定 Vout=100 V、Vin=50 V（±10%）CCM；热效应、老化、变电压设定值与多变换器互联未纳入（变电压仅引前作模糊插值）[pdf:p1–p4]；[pdf:p11]；[pdf:p15]。
  - **超训练域**：参数摄动与实验满载阶跃局部触发 DCM 及电感深饱和（近 19 A 时 L 降 >50%，仿真峰值 ~16.5 A），模型未针对该区训练 [pdf:p11–p14 Sec. VIII-A–B]。
  - **部署**：实时性仅依理论 FLOPs 估算（<1 GFLOPS），未做 FPGA/ARM/DSP 量化、综合、资源或实测延迟验证，仿真、离线 TL 与频域辨识均在 PC 端 MATLAB/Simulink 完成 [pdf:p10–p11]；[pdf:p13–p15]。
  - **未报告与差异**：探头型号、TL 冻结策略与随机种子未报告；Table I 标 Prtd=230 W，Fig. 13 注 250 W [pdf:p3]；[pdf:p15]；Sec. VIII-A 将 Fig. 10 毫秒窗（40–40.92/50–50.2 ms）误印为秒 [pdf:p12–p13]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：X_α^(mD,τ)=<x_{α+(a-1)τ}>，l_min=(m-1)τ+1 [pdf:p5 Eq. (1)–(4)]；θ=arctan(slp)·180/π，u=[i_out,v_out,err,t_on,clk]^T，y_hat=[iL_hat] [pdf:p5–p7 Eq. (5)–(6)]；sMAI=Σ P_gh log2(P_gh/P_g P_h)（N=l^(1/3)）[pdf:p7 Eq. (7)]；FNN rtol=10、atol=2，τ_md=(mD-1)τ [pdf:p9 Eq. (8)–(10)]；基线 Ph1=(vin,vout,D)、Ph2=(vCin,vout,D) [pdf:p10 Eq. (11)]；FLOPs≈Σ H_κ(2H_{κ-1}+2)+y(2H_ℓ+2)，三层 5 路输入 E(h,m)=10hm+4h²+6h+2，I=1/E [pdf:p10–p11 Eq. (12)–(19)]。
- **配置**：KIT-CRD-3DD12P（C3M0075120K，TMS320F28379D），Pout=100/230/400 W，L(0A)=670 μH、rL=58.5 mΩ（非线性 L(iL)），fsw=25 kHz，fds=250 kHz，KP=0.000277 1/V，KI=1.25 1/Vs（10 dB GM/90° PM），16-bit ADC（300 V/50 A，+2 LSB），含完整寄生参数 [pdf:p3 Table I]。Simulink（i7-7700K/32 GB/~28 h，ode23t 1e-3 + 局部 Backward Euler 8 ns，Rload=25–99.9 Ω 叠 10 Hz–1 kHz/1.5 Ω 拍频）产 9.24 s（2,309,999 点），去 12 ms 启动段后 2,307,000 点拆 770k/770k/767k [pdf:p3]；[pdf:p5]。Xeon 8268 扫 >1000 配置（3×7–3×21，LM，mapminmax，max_fail=6，上限 50000 ep），Ph1/Ph2 闭环 CLp 达 1e2 失效 [pdf:p9–p10 Fig. 9]。实验分窗 1（0.56–0.88 s, 80k 测试）与窗 2（1.2–1.9 s, 175k TL）；频域 i_out→iL 用 PRBS（110 Hz–3 kHz）+ Sinestream（至 50 kHz）[pdf:p13–p15]。

**表 2-1 终选特征与延迟** [pdf:p6 Table III]；[pdf:p8 Table IV]

|变量|相关/倾角|VIF|τ|τ_md(4D/5D)|
|---|---:|---:|---:|---:|
|i_out|0.89/24°|9.11|2(c)|6/8|
|v_out,err|0.29/59°|1.74|2(c)|6/8|
|t_on|0.08/2°|1.68|5(c)|15/20|
|clk|0.13/3°|1.76|2(c)|6/8|
|iL(反馈)|—|—|5(s)|15/20|

**表 2-2 NN1-4D(3×17) 与 NN2-5D(3×19) 算力、训练与时域结果** [pdf:p10–p14]

|指标/工况|NN1-4D(3×17)|NN2-5D(3×19)|
|---|---|---|
|FLOPs/GFLOPS(3.2μs)/I|1974/0.617/5.07e-4|2548/0.796/3.93e-4|
|仿真 Ep/时/OLp/CLp|7952/66.55h/1.24e-5/2.51e-5|3279/28.68h/9.91e-6/1.91e-5|
|标称 RMSE(瞬态)|0.00622A(+2.237%)|0.00519A(−2.667%)|
|2.5×KP RMSE(20–21.2ms)|0.0333A(+5.858%/−11.84%)|0.0188A(+5.528%/−4.157%)|
|−15%Cout RMSE(稳态)|0.0691A(0.709%±0.457%)|0.0723A(0.250%±0.760%)|
|−5%L RMSE(20–21.2ms)|0.0735A(+81.91%/−127.2%)|0.0535A(+4.964%/−6.382%)|
|无TL RMSE(窗1)|0.204A|0.239A|
|TL 时/Ep/OLp/CLp|705.9s/136/9.69e-5/3.16e-4|499.9s/89/9.79e-5/3.33e-4|
|TL后 RMSE/稳态/深饱和|0.0542A/0.877%±0.526%/−18.59%|0.0346A/1.004%±0.534%/−13.40%|

**表 2-3 频域 i_out→iL（110 Hz–50 kHz）误差（4D vs 5D）** [pdf:p14–p15]

|功率|幅频 RMSE/std/mean[dB]|相频 RMSE/std/mean[°]|
|---|---|---|
|100W|5.61/5.06/−2.44 vs 6.23/5.71/−2.49|35.07/33.71/9.72 vs 43.47/38.34/20.52|
|250W|5.50/5.11/−2.04 vs 4.57/4.41/−1.21|31.92/30.79/8.48 vs 42.64/35.78/23.22|
|400W|4.62/4.31/−1.67 vs 3.89/3.75/−1.07|34.33/31.27/14.21 vs 36.37/31.09/18.90|

## 3. 视觉与证据地图（逐页回查索引）

|页|资产与回查要点|
|---|---|
|[pdf:p1]|Abstract/I：元数据、动机与总述|
|[pdf:p2]|I：PEC 孪生对比与系统考量|
|[pdf:p3]|II, Fig.1–2, Table I：电路、器件表(缺文本)、训练波|
|[pdf:p4]|II–III, Table II, Fig.3：传函表(缺文本)、D-分解图|
|[pdf:p5]|III–IV-A, Eq.(1)–(5)：嵌入、窗长、拆集与倾角|
|[pdf:p6]|IV, Table III, Eq.(6)：8 轮 VIF 表(缺文本)、终选输入|
|[pdf:p7]|IV-B–V-B, Fig.4, Eq.(7)：散点倾角矩阵、sMAI/cMAI|
|[pdf:p8]|V, Fig.5–6, Table IV：sMAI 拐点、延迟表(缺文本)、cMAI|
|[pdf:p9]|VI–VII, Fig.7–8, Eq.(8)–(10)：FNN 曲线、NARX 架构|
|[pdf:p10]|VII-A–B, Fig.9, Eq.(11)–(12)：训练扫描(Ph1/2 失效)、FLOPs|
|[pdf:p11]|VII-C–VIII-A, Eq.(13)–(19)：差分对应、努力度与展望|
|[pdf:p12]|VIII-A, Fig.10：四工况仿真波、误差带、RMSE 与毫秒轴|
|[pdf:p13]|VIII-A–IX, Fig.11：实验窗、TL 原始值与频域激励|
|[pdf:p14]|VIII-B–X, Fig.12：实验 TL 前后波、误差带与深饱和|
|[pdf:p15]|IX–X, Fig.13, Ref.[1]–[5]：三功率 50 kHz 幅相误差全图|
|[pdf:p16]|Ref.[6]–[34], Biographies：参考文献与作者履历|
