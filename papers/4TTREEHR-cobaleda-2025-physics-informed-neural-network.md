# Physics-Informed Neural Network Model Description for an SIMO Bidirectional Resonant Converter for Wide-Load Applications

**作者**：Diego Bernal Cobaleda, Fanghao Tian, Wilmar Martinez
**出处**：IEEE Journal of Emerging and Selected Topics in Power Electronics, Vol. 13, No. 3, pp. 3565–3576, Jun. 2025
**年份**：2025
**DOI**：10.1109/jestpe.2025.3557529
**Zotero key**：4TTREEHR
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
宽负载文献统计（182 篇）表明高 FoM 样本中 70% 为谐振变换器（均值 6.14）[pdf:p1–p2 Sec. I]。定频高自由度单输入多输出（SIMO）双向谐振变换器含 5 个调制自由度，传统方法存在瓶颈：① FHA 轻载误差大，漏掉局部功率极值与双向区 [pdf:p5 Table II] [pdf:p8 Sec. IV-B]；② E-GHA 高次谐波无闭合解，且忽略死区及 $R_{ds\text{ON}}/C_{oss}$ 引起的电流畸变 [pdf:p4–p5 Sec. II-C]；③ 万点级电路仿真扫描超 50 h [pdf:p7 Table V]。

### 方法机制
1. **SIMO 双向拓扑**：原边为五电平 T 型逆变器（6 开关、分压电容 $C_{p1}, C_{p2}$），经 LLC 腔（$C_r, L_r, L_m$）及变压器（$1:n, n=N_S/N_P$）连至副边两单元级联多电平逆变器 CMI（Cell A/B 各为 4 开关全桥、独立母线 $V_A, V_B$，串联输出五电平 $v_{CD}=v_{CD1}+v_{CD2}$ 以降低匝比）[pdf:p2–p4 Fig. 4]。5 个稳态自由度为占空比 $d_0, d_1, d_2 \in [0.1, 1]$ 与移相延迟 $\beta_1, \beta_2 \in [-1, 1]$ [pdf:p3–p5 Table I]。
2. **对称约束 PINN**：3 隐藏层全连接网络映射 $(d_0, d_1, d_2, \beta_1, \beta_2) \to (I_A, I_B, I_{dc})$ [pdf:p5–p6 Fig. 10]。利用双路对称性（$d_1=d_2, \beta_1=\beta_2 \Rightarrow I_A=I_B$），在 MSE 损失中加对称惩罚项，辅以 9,689 组对称特例样本与 Optuna 调参 [pdf:p6 Sec. III-A–C]。
3. **PSO 离线寻优**：在恒定端口电压下调用 PINN 算效率，结合功率容差、正向功率流与均流约束搜索轻载高效查表点 [pdf:p9 Sec. IV-C] [pdf:p11 Eq. (A.4)–(A.5)]。

### 精确边界条件
- **已验证范围**：① 在 5,520 组测试集上对比 RF/SVG/ANN/PINN，并在未训练的占空比及移相扫描平面（含双向区）对比 FHA 与三次谐波 [pdf:p6–p9 Table IV, Fig. 15]；② 在 350 W（300 V / 双 14 V）GaN 样机验证 $d_0 \in [10\%, 90\%]$ 功率趋势 [pdf:p8–p9 Fig. 16]，并在 50 W（文述 56 W）、80 W、100 W 轻载下与占空比及移相调制做示波器对比（结语称 1/6 额定轻载效率提升 10%）[pdf:p9–p10 Fig. 18]。
- **显式前置条件**：定频运行；直流电压 $V_H, V_A, V_B$ 恒定；训练数据取自 PSIM 稳态仿真（含开关 $R_{ds\text{ON}}, C_{oss}$ 与死区，未含全部磁性与滤波寄生损耗）[pdf:p5–p6 Sec. III] [pdf:p8 Sec. IV-B]；PSO 限定正向传输与近似均流 [pdf:p11 Eq. (A.5)]。
- **未涵盖或未报告**：① PINN 无时域波形重建能力，未以 $L_r, L_m, C_r$、死区、频率或 $C_{oss}$ 为输入，暂不能用于谐振腔设计、纹波/EMI 分析或闭环控制 [pdf:p5 Table II] [pdf:p10–p11 Sec. V-B]；② 尚不能准确预测硬件绝对功率（Fig. 16 有纵轴偏移），仅用于趋势拟合与相对寻优 [pdf:p8–p10 Sec. IV-B, V-A]；③ 实验仅至 100 W 单向轻载，未报告 350 W 满载、硬件双向反送电及实测效率汇总表 [pdf:p9–p10 Fig. 18]；④ 未显式报告开关/谐振频率标称值、PSO 种群/迭代/耗时及各实测点调制参数 [pdf:p4 Sec. II-B] [pdf:p8–p11 Sec. IV, Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **FoM 与谐振设计**：$\mathrm{FoM}=\eta_M\eta_m/P_{(m,M)}$ [pdf:p1 Eq. (1)]；$v_{AB}$ 与 $v'_{CD1}, v'_{CD2}$ 分段及傅里叶式见 Eq. (2)–(8) [pdf:p3–p4 Sec. II-A]；$R_{ac}=8.96\,\Omega\cdot 8(10.7)^2/\pi^2$，$C_r=1/(2\pi Q f_r R_{ac})$，$L_r=1/((2\pi f_r)^2 C_r)$，$10.76\cdot 28/(2L_m f_r)>C_{oss}\cdot 270/t_{dead}$ [pdf:p4 Eq. (9)–(12)]；E-GHA 电流 $i_m, i_r, i_o=i_r-i_m$ 见附录 [pdf:p11 Eq. (A.1)–(A.3)]。
- **PINN 损失与评估**：$\mathrm{TLoss}=\frac{1}{N}\sum_i[\sum_{j=1}^3(y_{pred,ij}-y_{real,ij})^2+\text{penalty}]$，对称样本（$I_{Areal,i}=I_{Breal,i}$）取 $\text{penalty}=\alpha(I_{Apred,i}-I_{Bpred,i})$，否则为 0；特征归一至 $[0,1]$，$\mathrm{lr}=\mathrm{lr}_0(0.5)^{\text{epoch}|100}$，指标为 3 输出平均 MSE/MAPE/$R^2$ [pdf:p6 Eq. (13)–(21)]。
- **PSO 优化**：最大化 $\eta=V_o(I_A+I_B)/(V_{in}I_{dc})$，约束 $|P_{req}-V_o(I_A+I_B)|<10$、$I_A,I_B,I_{dc}>0$、$|I_A-I_B|<0.1(I_A+I_B)/2$ [pdf:p11 Eq. (A.4)–(A.5)]。

### 实验与仿真配置
- **数据与训练**：PSIM+HYPERSTUDY 并行仿真，滤除 $|I_A|<1, |I_B|<1, |I_{dc}|<0.1$；留 10% 测试集（748 特例 + 4,772 常规 = 5,520 组），余下 80%/20% 划为训练/验证集（Small 22,512 组、Large 49,667 组）[pdf:p6 Sec. III-B]。16 核 Xeon w7-2495X + RTX A4000 训练 1,000 epoch [pdf:p6–p7 Sec. III-G]。复现：数据 DOI `10.48804/WSBNUU`，代码 `github.com/FanghaoT/PINN_modulation_SIMO_converter` [pdf:p11 Table VI]。
- **样机与基准**：设计 350 W（300 V / 双 14 V；Sec. II-B 用 270 V、增益 10.76、$Q=0.4$、$L_m/L_r=5$、$t_{dead}=470$ ns）；理论 $L_m=2.1$ mH、$L_r=424.6\ \mu$H、$C_r=3.8$ nF，LCR 实测（BK-Precision 891 @ 50 kHz）$2.24$ mH、$450.9\ \mu$H、$4.2$ nF [pdf:p4 Sec. II-B] [pdf:p7–p8 Sec. IV-A]。开关用 GaNPower 1.2 kV GPIHV30DFN 与 GaN Systems GS61008T，TI F28379D 光纤驱动 [pdf:p8 Sec. IV-A]。基准调制：占空比锁 $\beta_{1,2}=-0.3, d_0=0.4$；移相锁 $d_{1,2}=0.5, d_0=0.4$ [pdf:p9–p10 Sec. IV-C]。

### 核心量化表
**表 A：PINN 超参数与计算耗时** [pdf:p6 Table III] [pdf:p7 Table V]

| 配置/方法 | 3 隐藏层 | 初始 lr / Batch / $\alpha$ | 训练 | 单点 | 万点曲面 |
|---|---|---|---|---|---|
| PINN (Small) | 68,246,186 | 0.001029 / 32 / 0.000337 | 未单列 | — | — |
| PINN (Large) | 143,160,89 | 0.000949 / 64 / 0.000838 | 137 min | < 1 s | 1.8 s |
| PSIM 仿真 | — | — | — | 20 s | > 50 h |

**表 B：测试集精度（原表 10 位小数，下取 4 位）** [pdf:p7 Table IV]

| 模型 | Small MSE | Small MAPE | Small $R^2$ | Large MSE | Large MAPE | Large $R^2$ |
|---|---|---|---|---|---|---|
| RF | 0.6086 | 22.2735 | 0.9662 | 0.4759 | 20.2906 | 0.9655 |
| SVG | 3.6283 | 60.2137 | 0.7688 | 3.2025 | 56.5323 | 0.7734 |
| ANN | 0.3578 | 16.2609 | 0.9827 | 0.0548 | 8.0962 | 0.9965 |
| **PINN** | **0.1536** | **10.6986** | **0.9912** | **0.0483** | **6.4563** | **0.9972** |

**表 C：轻载示波器标注平均电流（$I_{V_H}/I_{V_A}/I_{V_B}$，A）** [pdf:p10 Fig. 18]

| 工况 | PSO | Duty Mod. | Phase Mod. |
|---|---|---|---|
| 50 W（文述 56 W） | (a) 0.28 / 2.9 / 1.4 | (b) 0.42 / 2.1 / 1.9 | (c) 0.32 / 2.2 / 2 |
| 80 W | (d) 0.3 / 4.2 / 1.7 | (e) 0.42 / 2.5 / 2.3 | (f) 0.32 / 2.5 / 2.3 |
| 100 W | (g) 0.41 / 4.3 / 4.5 | (h) 0.39 / 3.6 / 3.5 | 原文未提供 |

> **原稿口径注记**：① 原边电压 Sec. II-B 用 270 V（增益 10.76，Eq. (9) 写 10.7、Eq. (12) 混用 10.76·28 与 270），Sec. IV-A 与 Fig. 8 为 300 V [pdf:p4–p5 Eq. (9)–(12)] [pdf:p7 Sec. IV-A]；② Fig. 18 题注写 50/80/100 W，Sec. IV-C 正文称 (a)–(c) 为 56 W，且 p10 误引“Section IV-B”实指 IV-C [pdf:p9–p10 Sec. IV-C]；③ Eq. (15) 惩罚项原式为线性差，Table IV 之 MAPE 无 `%` 号（结语 MSE 约 0.048，万点耗时文称 < 2 s）[pdf:p6–p7 Table IV–V] [pdf:p10 Sec. V-A]；④ Table I–VI 在文本层均空白，数据均核自页图；p11 印刷 `requiblack` 对应 `required` [pdf:p3 Table I] [pdf:p11 Appendix]。

## 3. 视觉与证据地图（逐页回查索引）

注：Table I–VI 在文本层均为空白，表内数据须直看对应页图。

| 页 | 核心资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| p1 | [pdf:p1 Fig. 1, Eq. (1)] | 题名/作者/DOI；宽负载文献图；FoM 与 182 篇均值 | 核对身份与 FoM 定义 |
| p2 | [pdf:p2 Fig. 2–3] | 谐振 FoM 直方图；AI 文献饼图；综述与贡献 | 核查调研统计与背景 |
| p3 | [pdf:p3 Fig. 4–5, Table I] | SIMO 主电路；符号表；T 型逆变器时序与 Eq. (2)–(3) | 核对一次接线与符号表 |
| p4 | [pdf:p4 Fig. 6–7, Eq. (4)–(12)] | CMI 时序与等效电路；傅里叶式与 LLC 设计 | 核对移相与设计口径 |
| p5 | [pdf:p5 Table II, Fig. 8–10] | 建模对比表；E-GHA vs 实测畸变；PINN 架构 | 直看边界表与实测畸变 |
| p6 | [pdf:p6 Table III, Eq. (13)–(21)] | PINN 超参表；对称惩罚损失、清洗与评价式 | 核对惩罚原式与超参 |
| p7 | [pdf:p7 Fig. 11–12, Table IV–V] | PINN 流程图；精度表与耗时表；3D 功率曲面 | 核查 10 位精度与加速比 |
| p8 | [pdf:p8 Fig. 13–14, Sec. IV-A] | 传统 vs PINN+PSO 流程；GaN 样机照；实测参数 | 核对硬件实物与器件 |
| p9 | [pdf:p9 Fig. 15–17, Sec. IV-C] | 占空比/移相热图；$d_0$ 实测曲线；三种调制效率 | 核对极值/双向区与偏移 |
| p10 | [pdf:p10 Fig. 18(a)–(h), Sec. V] | 50/80/100 W 8 组示波器实拍及电流标注；结论 | 核对纹波与实测电流 |
| p11 | [pdf:p11 Table VI, Eq. (A.1)–(A.5)] | 数据/代码链接表；附录电流与 PSO 约束；Refs. 1–17 | 获取复现链接与附录式 |
| p12 | [pdf:p12 Refs. 18–36] | 参考文献 [18]–[36] 与三位作者简历照片 | 追溯文献与课题组背景 |
