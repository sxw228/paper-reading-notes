# Robust Data-Light Parameter Estimation for DAB Converters with Physics-Informed Neural Network

**作者**：Tanjing Xie, Yinxiao Zhu, Xiyun Wang, and Yongheng Yang
**出处**：2025 IEEE Energy Conversion Conference Congress and Exposition (ECCE)
**年份**：2025
**DOI**：10.1109/ecce58356.2025.11260291
**Zotero key**：5HJ735FV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **问题与输入输出**：针对双有源桥（DAB）关键参数辨识（控制优化、预测性维护与故障诊断），提出级联 PINN，回避模型法加传感器/扰动与纯数据法大样本依赖 [pdf:p1–p2 Abstract, Sec. I]。仅采控制量 $i_L,v_o$，由三段暂态稀疏样本同步辨识 8 参数：$L,R_{eq},C_o,R_{Co},R_{o1},R_{o2},R_{o3},V_{in}$（记为 $\lambda$）[pdf:p2–p3 Sec. I, Sec. II.B.1]、[pdf:p6 Table II]。
- **统一建模与隐式 RK 层**：建含 $R_s,R_L,R_{Co}$ 的折算等效电路，设 $n=1$、降压模式 $V_{in}>nV_o$ [pdf:p1 Fig. 1]、[pdf:p2–p3 Sec. II.A]。定义桥臂状态 $S$（$v_{ab}v_{cd}<0$ 为 1，$>0$ 为 0），在 $v_{ab}>0$ 下推导状态方程并改写为 $u_t+N[u;\lambda]=0$；作者称借对称性可覆盖全部 $v_{ab}$ 极性且对含上述两状态的调制通用 [pdf:p3 Sec. II.A–B.1, Eq. (1)–(5)]。在显式采样对 $(u(t_n),u(t_m))$（$t_m=t_n+\Delta t$）间引入 $q$ 个隐式态 $u(t_{n+c_i})$，以 $q$ 级隐式 Runge-Kutta（Butcher 表引自 [18]）建立正反向递归 [pdf:p3 Eq. (6)–(7)]。
- **16 点/周期采样与级联优化**：3 暂态各采 80 周期（240 周期）；每周期开关点附近取 4 态、$S=0$ 中部取 1 态成 3 起止对（$S=1$ 1 对 4 点，$S=0$ 2 对共享中间态 6 点，3 组 $S,\Delta t$ 6 点），共 **16 点/周期** [pdf:p2 Fig. 2]、[pdf:p3–p4 Sec. II.B.3]。全连接网络映射 $(u(t_n),S,\Delta t)\to u(t_{n+c_i})$，接 $\lambda$ 参数化 RK 层重构 $u^*(t_n),u^*(t_m)$，以平方误差和损失同步优化 $\{w,b\}$ 与 $\lambda$ [pdf:p4 Fig. 3, Eq. (8), Sec. II.C]、[pdf:p5 Fig. 5]。
- **边界与未报告项**：仅验 $n=1$ 降压；仿真测 SPS（清洁及 5 噪声）与清洁 DPS，未测 EPS/TPS 及升压；实验限单样机与 7 组随机采样（RS 1–7），桥臂条件放宽、多电平 DAB 与更多参数留待后续 [pdf:p2–p6 Sec. II.A, Table II, Fig. 4–10, Sec. IV]。原文未报告：① 算力/框架、耗时、Adam/L-BFGS 步数分配、学习率与 $\lambda$ 初值；② 既有方法（[11], [13]–[15]）定量基线；③ 暂态切换与闭环参数、采样时刻细则及 RS 抽样法；④ 器件/FPGA/示波器/传感器型号、采样率与离线标定仪器 [pdf:p4–p6 Sec. II.C–III, Fig. 4, Fig. 8–10]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式与变量
- **折算**（$n=1$）[pdf:p2 Sec. II.A]：$R_{eq}=R_L+2R_s+2n^2R_s,\;R_{Coeq}=n^2R_{Co},\;R_{oeq}=n^2R_o,\;C_{oeq}=C_o/n^2,\;v_{Coeq}=nv_{Co},\;v_{oeq}=nv_o$。
- **状态算子**（$v_{ab}>0$；Eq. (1)–(2) 矩阵分母 $R_{Coeq}+R_{oeq}$ 重复印出且首项印为 $-R_{eq}-R_{Coeq}R_{oeq}$，算法用 Eq. (4)–(5)）[pdf:p3 Eq. (1)–(5)]：
  $$N[i_L;\lambda]=\frac{-V_{in}-(2S-1)v_{oeq}+i_LR_{eq}}{L},\;N[v_{oeq};\lambda]=\frac{v_{oeq}-(1-2S)R_{oeq}(i_L+R_{Coeq}C_{oeq}N[i_L;\lambda])}{(R_{oeq}+R_{Coeq})C_{oeq}}$$
- **隐式 RK 递归与损失**（$i=1,\dots,q$，$\Lambda=\{w,b,\lambda\}$）[pdf:p3 Eq. (6)–(7)]、[pdf:p4 Eq. (8)]：
  $$u_i(t_n)=u(t_{n+c_i})+\Delta t\sum_{j=1}^q a_{ij}N[u(t_{n+c_j});\lambda],\;u_i(t_{n+1})=u(t_n)+\Delta t\sum_{j=1}^q(a_{ij}-b_j)N[u(t_{n+c_j});\lambda]$$
  $$L(\Lambda)=\sum_n[(i_L^*(t_n)-i_L(t_n))^2+(v_o^*(t_n)-v_o(t_n))^2]+\sum_m[(i_L^*(t_m)-i_L(t_m))^2+(v_o^*(t_m)-v_o(t_m))^2]$$

### 2.2 实验与网络配置
- **DAB 参数**：$V_{in}=100$ V，$V_o=80$ V，$f_{sw}=10$ kHz，$n=1$，$L=250\,\mu$H，$R_{eq}=1.23\,\Omega$，输入电容 $470\,\mu$F（Table I 误印为 $C_o$，Fig. 1(a) 为 $C_{in}$），$C_o=239\,\mu$F，$R_{Co}=205$ m$\Omega$，$R_{o1,2,3}=40,60,50\,\Omega$ [pdf:p1 Fig. 1]、[pdf:p4 Table I]。
- **网络与测试**：全连接 $n_l=4,n_n=50$（隐藏层 Leaky ReLU+Tanh，输出层线性），$q=10$，Adam+全批量 L-BFGS 迭代 40k 次 [pdf:p4 Fig. 3, Sec. II.C.3]。MATLAB 仿真加 ADC 量化误差（0.15 mA/1.5 mV）及高斯噪声（基准 $\sigma=0.15$ mA/1.5 mV，测 ×5、×10 倍）与清洁 DPS [pdf:p4–p6 Sec. III, Table II]。样机含 $H_1/H_2$ 桥、驱动、变压器、辅助电感、FPGA、直流源与示波器；波形标度 $i_L$: 5 A/div、$v_o$: 0.5 V/div（80 V 基准）、50 $\mu$s/div；7 组随机采样 RS 1–RS 7 [pdf:p5 Fig. 4]、[pdf:p6 Fig. 8–10]。

### 2.3 参数辨识误差（Table II，%；$<0.01\%$ 舍入为 0.01%，无外部基线）
|工况（Mean,%）|$L$|$R_{eq}$|$C_o$|$R_{Co}$|$R_{o1}$|$R_{o2}$|$R_{o3}$|$V_{in}$|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|Clean data (0.78)|0.01|0.50|0.52|0.18|1.70|0.70|1.72|0.02|
|Clean+DPS (0.81)|0.06|0.17|0.46|0.70|3.39|0.74|0.21|0.02|
|ADC error (0.54)|0.01|0.36|0.14|0.18|1.41|0.08|1.62|0.01|
|×5 noise (0.65)|0.01|0.26|1.49|0.15|1.67|0.03|0.67|0.01|
|×10 noise (0.78)|0.03|0.12|1.67|0.23|0.17|1.99|0.81|0.01|
|ADC+×5 noise (0.55)|0.01|0.10|0.74|0.21|0.62|0.84|1.07|0.01|
|ADC+×10 noise (1.29)|0.01|0.36|3.85|0.24|3.19|0.63|0.03|0.01|
|**Hardware (2.36)**|**1.47**|**2.36**|**1.41**|**4.99**|**2.99**|**1.60**|**3.32**|**0.74**|

仿真均误 $<1.3\%$、归一化偏差 $<4\%$；最高噪声下 $C_o,R_{o1}$ 超 3%，原文归因于输出电压纹波远小于电流纹波 [pdf:p5 Sec. III, Fig. 6–7]。硬件均误 2.36%、全参数 $<5\%$，RS 1–RS 7 中 $R_{Co}$ 偏低约 5% 且组间一致，原文归因于离线标定偏差与 PCB/导线寄生电阻 [pdf:p5–p6 Sec. III, Table II, Fig. 9–10]。

## 3. 视觉与证据地图（逐页回查索引）

|页|章节与资产|内容与直看原图场景|
|---|---|---|
|[pdf:p1]|摘要、Sec. I、Fig. 1(a)–(b)|ECCE 2025 题录、综述与 DAB 寄生/等效电路；核对 $R_s,R_L,R_{Co}$ 看 Fig. 1|
|[pdf:p2]|Sec. I、Fig. 2、Sec. II.A|PINN 综述、SPS 采样示意、折算式；核实 16 点与 3 区间看 Fig. 2|
|[pdf:p3]|Sec. II.A–B.3、Eq. (1)–(7)|状态矩阵、微分算子、隐式 RK 递归与 16 点构成；核对 Eq. (1)–(7) 印刷|
|[pdf:p4]|Sec. II.B–C、Fig. 3、Eq. (8)、Table I、Sec. III|级联 PINN 框图、损失/超参数、DAB 参数表与噪声；查 Fig. 3 与 Table I|
|[pdf:p5]|Sec. III、Fig. 4–7|样机照、40k 迭代收敛图、7 组仿真分布；文本缺 Fig. 5 坐标与 Fig. 7 图例|
|[pdf:p6]|Sec. III–IV、Table II、Fig. 8–10、Ref. [1]–[2]|8 工况误差表、硬件实测/预测波形、RS 1–7 分布与结论；看 Fig. 8 标度及 Fig. 10 图例|
|[pdf:p7]|References [3]–[18]|DAB 控制、PINN 参数辨识与 RK 文献；追溯 [13]–[15] 与 Butcher 表 [18]|
