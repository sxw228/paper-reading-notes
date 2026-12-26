# An ADC Switch Model Based on Root Matching Method in Electromagnetic Transient Simulation for Power Electronic System

**作者**：Jinpeng Du, Kang Wang, Guangsen Wang, Zhu Liu
**出处**：International Journal of Circuit Theory and Applications, 2025, 53(12): 6818–6831
**年份**：2025
**DOI**：10.1002/cta.4560
**Zotero key**：3GW25MFE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
ADC 模型具固定导纳矩阵，但切换时小电感/电容充放电及历史电流迭代会引入虚拟功率损耗（$P_{loss}$）与数值振荡，高频尤甚 [pdf:p1–p2] [pdf:p10–p11]。既有研究偏重改关断电容支路而忽略导通电感支路、多靠调参沿用欧拉/梯形积分、重初始化（RIT）仅改初值未去迭代，且缺四要素联动设计 [pdf:p2]。

### 方法机制
提出根匹配 ADC（ADC-RM）与常数初始化（CIT） [pdf:p2–p8]：
1. **极点选结构**：对比导通（$L_{on}$ 单/串/并）与关断（$C_{off}$ 单/串/并）6 种结构的梯形积分 Z 域极点；单元件与并联极点均在单位圆上（$\pm 1$），串联极点在圆内，故分别选 $L_{on}/R_{on}$、$C_{off}/R_{off}$ 串联 [pdf:p3–p4 Fig.1, Table 1]。
2. **根匹配离散**：视串联支路为电压源单回路，匹配拉氏/Z 域零极点及阶跃终值导出诺顿模型；泰勒展开示后向欧拉与梯形积分系数为其近似一阶展开 [pdf:p4 Fig.2] [pdf:p7 (25)–(30)]。
3. **协同定参**：稳态得 $R_{on}\Delta t/L_{on}\to 0$，保 $R_{on}\neq 0$ 取 $10^{-3}\ \Omega$，由 $Y_{on}=Y_{off}$ 定 $R_{off}$；对半桥列方程得对称转移矩阵 $A_1,A_2$，于 $(\beta,\alpha)$ 平面 $\rho(A)<1$ 黑框三角区选参反算 $L_{on},C_{off},R_{off}$，较传统 ADC（$\alpha=1$ 直线）拓为二维空间 [pdf:p5–p6 Fig.3–4]。
4. **CIT**：指出历史电流迭代收敛是虚拟损耗根源 [pdf:p7]；CIT 取消迭代，按开关态稳态实时算历史电流，消除过渡并适用于通用 ADC [pdf:p8 Fig.5] [pdf:p12–p13 Fig.12]。

### 精确边界条件
- **已验证范围**：三相两电平逆变器（摘要称 2L-VSC，正文/Fig.3 称全桥 VSI，Fig.3a 绘三相六开关），阻性/阻感负载；$\Delta t\in\{1,2,5\}\ \mu$s，$f_{sw}\in\{2,5,10\}$ kHz；对标 BR、ADC-T（Ref.[12]）、Ref.[22,25,27,28,30] 及 NI/RIT/CIT [pdf:p1] [pdf:p5] [pdf:p8–p13]。
- **显式前置条件**：$Y_{on}=Y_{off}=Y_{sw}$、$R_{on}\neq 0$、$\rho(A)<1$；线性定参；CIT 依赖半桥稳态与 $U_d(t),i_{load}(t-\Delta t)$；不计热损耗；复杂拓扑须预处理求参 [pdf:p5–p6] [pdf:p8] [pdf:p10] [pdf:p13]。
- **未涵盖/未报告**：FPGA 型号/主频/资源/延迟/位宽、PXIe 与控制器型号及 HIL 算法未报告 [pdf:p8–p9]；阻感电感值、BR 电阻及对标参数未报告 [pdf:p9–p12]；热损耗、非线性、多电平及在线求参未涵盖（第 6 节） [pdf:p13]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **串联极点** [pdf:p3–p4 Table 1]：$|z_2|=|\frac{2L_{on}-R_{on}\Delta t}{2L_{on}+R_{on}\Delta t}|<1$，$|z_5|=|\frac{2R_{off}C_{off}-\Delta t}{2R_{off}C_{off}+\Delta t}|<1$。
- **ADC-RM** [pdf:p4 (13)–(14)]：令 $\alpha=e^{-R_{on}\Delta t/L_{on}},\beta=e^{-\Delta t/(R_{off}C_{off})}$，导通 $i_{on}(t)=Y_{on}u_{on}(t)+\alpha i_{on}(t-\Delta t)$，$Y_{on}=(1-\alpha)/R_{on}$；关断 $i_{off}(t)=Y_{off}u_{off}(t)+\beta i_{off}(t-\Delta t)-Y_{off}u_{off}(t-\Delta t)$，$Y_{off}=C_{off}(1-\beta)/\Delta t$。
- **定参与矩阵** [pdf:p5–p6 (19),(21)–(23)]：$R_{off}=-\Delta t/\{C_{off}\ln[1-\Delta t(1-\alpha)/(R_{on}C_{off})]\}$；$A_1=\frac{1}{2}[\alpha,\alpha;\ \beta-1,\beta+1]$，$A_2=\frac{1}{2}[\beta+1,\beta-1;\ \alpha,\alpha]$。
- **迭代式与 CIT** [pdf:p7–p8 (32),(36)–(37)]：统一迭代式 $i_h(t)=\gamma_1 u(t-\Delta t)+\gamma_2 i(t-\Delta t)$；CIT 下 $S_1$ 保持 $Y_{sw}=Y_{on}=Y_{off}$，取 $i_{h\_on}(t)=i_{load}(t-\Delta t)$、$i_{h\_off}(t)=-Y_{sw}U_d(t)$。

### 实验配置与参数
- **平台与电路**：上位机（PXIe、位流下载）+ 多 FPGA 仿真器 + I/O + 外部控制器（HIL）+ 示波器（入 MATLAB 分析） [pdf:p8–p9 Fig.6]；默认电路（Table 3）：$U_d=20$ V，$C_1=C_2=4$ mF，$R_{load}=10\ \Omega$，载波 5 kHz，调制 50 Hz，调制比 0.8，$\Delta t=1\ \mu$s [pdf:p9]。
- **推荐参数（Table 2）**：$\Delta t=1/2/5\ \mu$s，$R_{on}=10^{-3}\ \Omega$，$R_{off}=7.23\times 10^{-5}\ \Omega$，$L_{on}=7.23\times 10^{-11}/1.44\times 10^{-10}/3.61\times 10^{-10}$ H，$C_{off}=1/2/5\times 10^{-3}$ F [pdf:p6]。

### 核心量化表

**表 A：不同步长 $S_1$ 峰值 $P_{loss}$ (W) / 时长 (ms)（Table 4–5）** [pdf:p11]

|$\Delta t$|BR|ADC-RM+CIT|ADC-RM+RIT|Ref.27+RIT|ADC-T+RIT|
|---|---:|---:|---:|---:|---:|
|1 $\mu$s|0/0|0/0|0.537/0.013|1.247/0.014|14.721/0.021|
|2 $\mu$s|0/0|0/0|0.537/0.025|1.247/0.028|14.721/0.040|
|5 $\mu$s|0/0|0/0|0.537/0.066|1.247/0.075|14.721/0.105|

**表 B：开关频率（2/5/10 kHz）与多模型对比（Table 6–8）** [pdf:p12]

|模型/组别|峰值 $P_{loss}$ (W)|时长 (ms)|
|---|---:|---:|
|BR / ADC-RM+CIT（Table 6–7）|0|0|
|ADC-RM+RIT / Ref.27+RIT / ADC-T+RIT（Table 6–7）|0.537/1.247/14.721|0.013/0.014/0.020|
|ADC-RM+CIT / ADC-RM（Table 8）|0/0.536|0/0.013|
|Ref.28 / Ref.25 / Ref.30 / Ref.22（Table 8）|1.631/1.999/2.499/2.999|0.014/0.015/0.018/0.019|

> **口径与勘误**：① RIT 下 ADC-RM 较 ADC-T 降峰值 $P_{loss}$ 96%、缩时长 38%，较 Ref.27 降 57%、缩 7%–12% [pdf:p1] [pdf:p10]。② 微差：Table 4/6 ADC-RM+RIT 为 0.537 W，Table 8 ADC-RM 为 0.536 W；Table 5 1 $\mu$s 下 ADC-T+RIT 为 0.021 ms，Table 7 为 0.020 ms [pdf:p11–p12]。③ 勘误：p5 误作 Subsection 2.1.2（实 2.2）与 Figure 4b（实 3b）；p7 (32) 为 $\gamma_1,\gamma_2$ 正文误印 ©1,©2，(25) 电压项原稿作 $\Delta t/L_{on}$；p6 (23) $\alpha,\beta$ 与 p7 (32) $\gamma_1,\gamma_2$ 文本层乱码，已据页图核正 [pdf:p5–p7]。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|内容|直看场景|
|---|---|---|---|
|[pdf:p1]|—|题名、作者、摘要、引言|元数据、DOI 与摘要口径|
|[pdf:p2]|—|三类 ADC 综述、不足与贡献|文献脉络 Ref.[12–32]|
|[pdf:p3]|Fig.1;(1)–(6)|6 种结构与极点推导|结构编号与极点判据|
|[pdf:p4]|Table 1;Fig.2;(7)–(14)|极点表、单回路图、根匹配|终值匹配与 (13)–(14)|
|[pdf:p5]|Fig.3;(15)–(20)|逆变器/半桥图、定参式|拓扑、$R_{off}$ 与笔误|
|[pdf:p6]|Fig.4;Table 2;(21)–(24)|$A_1,A_2$、谱半径图、参数|$\rho=1$ 三角区与 Table 2|
|[pdf:p7]|(25)–(32)|泰勒展开、统一迭代式|截断阶、(25) 与 (32)|
|[pdf:p8]|Fig.5–6;(33)–(37)|CIT 推导、示意、平台照|CIT 表达与实验台部件|
|[pdf:p9]|Table 3;Fig.7|默认参数、阻性 $S_1$ 波形|参数与阻性暂态毛刺|
|[pdf:p10]|Fig.8–9|阻感波形、步长 $P_{loss}$|阻感一致性与步长趋势|
|[pdf:p11]|Table 4–5;Fig.10|步长主表、频率扫参图|步长主表与高频频次|
|[pdf:p12]|Table 6–8;Fig.11–12|频率/多模型表、波形图|模型排行与 CIT 通用性|
|[pdf:p13]|—|5.4 节续、结论、局限、文献|作者自述局限边界|
|[pdf:p14]|—|参考文献 [16]–[34]|溯源 Ref.[22,25,27,28,30,34]|
