# Data-Driven State-Space Modeling for Small-Signal Stability Analysis of Black-Box Power Converters

**作者**：Luis A. Garcia-Reyes, Eduardo Prieto-Araujo, Vinicius A. Lacerda, Josep Arévalo-Soler, Oriol Gomis-Bellmunt, Macarena Martin-Almenta, Edgar Nuño-Martínez, Javier Renedo
**出处**：2025 IEEE PES Innovative Smart Grid Technologies Conference Europe (ISGT Europe)
**年份**：2025
**DOI**：10.1109/isgteurope64741.2025.11305456
**Zotero key**：9S9UP87P
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
新能源变流器常因知识产权保护以闭源“黑盒”交付 [pdf:p1]。状态空间法需内部方程，频域阻抗/广义奈奎斯特判据（GNC）限于单节点且缺内部动态；现有黑盒状态空间辨识缺通用流程与复杂电网验证 [pdf:p1]。

### 方法机制
提出频域数据驱动拟合状态空间（FSS）法，借元件连接法（CCM）做全网小信号分析 [pdf:p1]，封装于 MATLAB `fitss2`/`redfit` [pdf:p3 Algorithm 1]：
1. **频域扫描**：稳态下经 EMT 在并网点（POC）注入多频小信号电压/电流扰动，提取 $J\times L\times f$ 导纳/阻抗矩阵 $Y_{vsc}(s)$ [pdf:p2 Eq.(1)]。
2. **SISO 拟合装配**：各通道用 `vecfit3` 做极点—留数逼近（迭代间阈值 $5\times10^{-6}$，目标 RMS 近 $10^{-6}$），按实/复极点拼分块对角状态空间 [pdf:p2 Eqs.(2),(4)–(6)]。
3. **降阶检稳**：支持 SVD（`svd` 截断并删 $<10^{-8}$ 留数）与平衡实现 BR（`balreal` 对角化 Gramian 后截断并经 `xelim` 消元），每轮检稳，失稳或未收敛时更新极点重算 [pdf:p2–p3 Eqs.(7)–(14)]。
4. **MIMO 总装**：拼装 $M$ 个子系统 $(A,B,C,D)$ [pdf:p3 Eqs.(15a)–(15d)]，嵌入 CCM 开展特征值与灵敏度分析 [pdf:p5–p6]。

### 精确边界条件
- **已验证范围**：① 平衡 $dq$（图排布 $qd$）下单机 VSC-GFL（含滤波器与变压器），完成频响、极点及 1% $V_{base}$ 阶跃 EMT 验证 [pdf:p3–p5 Fig.1–4]；② IEEE 9 节点改编的 84 阶含黑盒 VSC-GFM 测试网，完成 EMT 与变 $X_{Th}$ 灵敏度分析 [pdf:p5–p6 Fig.5–7]。
- **显式前置条件**：假定系统线性（非线性超出范围）[pdf:p2]；建议 $f_{vf,max}\le f_s/10$（$f_s$ 为扫描采样频率）[pdf:p2 Eq.(3)]；变 $X_{Th}$ 须在各工作点重辨识黑盒 FSS [pdf:p5]；频域扫描机理不在本文范围内 [pdf:p3]。
- **本文未涵盖或未报告**：未实测不平衡、非线性及 $abc$/$pn0$ 算例 [pdf:p2]；无法为黑盒模态（$\lambda_1,\lambda_2$）指派内部物理变量，仅归属至黑盒 VSC-GFM [pdf:p6]；未报告 EMT 软件与步长、$f_s$ 数值、9 节点详细网络参数（见仓库 [19]）、Fig. 6 在 $t=10$ s 扰动类型与幅值、Fig. 7 临界失稳 $X_{Th}$/最小 SCR 精确值及与 N4SID/灰盒实测对比（列为后续工作）[pdf:p4–p6]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- $Y_{vsc}(s)=\Delta I_o[\Delta V_s]^{-1}$，$Y_{vsc}(s)\approx\sum_{n=1}^N \frac{C_n}{s-p_n}+D+sE$，$f_{vf,max}\le f_s/10$ [pdf:p2 Eqs.(1)–(3)]。
- 状态空间子块（式 (4) 不含 $sE$）：实极点 $A_k=[p_k],B_k=[1],C_k=[C_k]$；复极点 $\alpha\pm j\beta$ 取 $A_k=[\alpha,\beta;-\beta,\alpha],B_k=[2;0],C_k=[\mathrm{Re}(C_k),\mathrm{Im}(C_k)]$ [pdf:p2 Eqs.(4a)–(6b)]。
- SVD：$v=Qq=U\Sigma V^T q$，$g=\Sigma V^T q$；按 $\Sigma_r/\Sigma_1<\sigma$（$\sigma>10^{-10}$）截断并求 $q_r=(V_r^T\Sigma_r^T\Sigma_r V_r)^{-1}V_r^T\Sigma_r^T g_r$，删 $<10^{-8}$ 项（原稿式 (12)–(13) 记 $V_r\in\mathbb{R}^{2r\times2N}$ 同时写 $V_r^T q_r$）[pdf:p2–p3 Eqs.(7)–(13)]。
- MIMO 与误差：$A=\mathrm{diag}(A_1,\dots,A_M)$ 及分块 $B,C,D$ [pdf:p3 Eqs.(15a)–(15d)]；$\mathrm{error}(\%)=|(\lambda^{fit}-\lambda^{bench})/\lambda^{bench}|\times100$ [pdf:p4 Eq.(16)]。

### 实验配置
- **平台**：MATLAB 2024b，1.6 GHz Intel i5，16 GB RAM（`vecfit3`/`svd`/`balreal`/`xelim`）[pdf:p2–p4]。
- **算例一（VSC-GFL，Table I）**：S_base=2.750 MVA、V_base=690.0 V、V_DC=2000 V、R_C=0.034 Ω、L_C=43.00 mH、R_trans=0.003 Ω、L_trans=4.300 mH；增益(pu) k_pPLL=1.420、k_iPLL=568.1、k_pCCL=1.378、k_iCCL=0.866、k_pPQ=0.100、k_iPQ=1.000；τ_PQ=50.00 ms，k_P=0.175、k_Q=0.073 pu/pu [pdf:p4 Table I]。P=0.5、Q=0.1 pu；串联电压扰动 1% V_base，0.1 Hz–1 kHz 线性 110 点；初始极点 1 mHz–1 kHz、阻尼 1.0 pu，每路初始 8 阶（“8 complex conjugate initial poles”），4 路共 32 阶 [pdf:p3–p4]。
- **算例二（9 节点改编网，Fig. 5）**：节点 1 接 100 MVA 戴维南源（$X_{Th}\in[0,1]$ pu 调 SCR<3 至 >3），节点 4 接 25 MVA 黑盒 VSC-GFM（同初始阶数，FSS-BR），节点 6 接 50 MVA 已知 VSC-GFL，其余建详细状态空间；参数见仓库 [19] [pdf:p5–p6]。

### 核心量化表

**表 1：VSC-GFL 极点对照（Table II，rad/s 与 %；实极点原表均写 +j0.000）[pdf:p4 Table II]**

|理论极点|FSS-BR|BR误差|FSS-SVD|SVD误差|
|---|---|---|---|---|
|-8.555|-8.692|1.60|-8.693|1.61|
|-8.655|-8.713|0.67|-8.713|0.67|
|-200.0|—|—|—|—|
|-251.3|-259.1|3.10|-251.0|0.12|
|-406.5-j407.1|-408.1-j409.8|0.55|-408.1-j409.7|0.53|
|-406.5+j407.1|-408.1+j409.8|0.55|-408.1+j409.5|0.50|
|—|-9192|—|-9191|—|
|-9674|-9601|0.76|-9529|1.50|
|-10E3|-9645|3.55|-9578|4.22|

**表 2：两算例阶数、耗时与动态指标 [pdf:p4–p6]**

|算例与方法|阶数变化|耗时|精度与关键模态|
|---|---|---|---|
|VSC-GFL(BR)|32→8|0.46 s|7 配对极点均误 1.54%；65.2 Hz 锁相环模态（PF 主导 $k_{p,PLL},\Delta\theta$） [pdf:p4]|
|VSC-GFL(SVD)|32→8|1.02 s|7 配对极点均误 1.31% [pdf:p4]；对近距模态更灵活 [pdf:p6]|
|9 节点黑盒 GFM(BR)|32→21(全网 84)|未报告|黑盒 $\lambda_1,\lambda_2$ 位于 33.84 Hz（$X_{Th}$ 增右移）；5.94 Hz 左移 [pdf:p5–p6]|

### 原稿口径微差注记
- Table II 对 7 组配对极点报均误 1.54%(BR)/1.31%(SVD)，漏捕 -200.0 且多出无对应 -9192/-9191 [pdf:p4]；结论概括为“>99% 精度保留主导模态” [pdf:p6]。
- SVD 复极点印为 -408.1-j409.7(0.53%) 与 -408.1+j409.5(0.50%)，虚部差 0.2 rad/s [pdf:p4]；Fig. 6(b) 题注写 `Voltages at bus 6`，右侧两子图实为电流 $i_{VSC6}^{q,d}$ [pdf:p5]；Fig. 5 称基于 9 节点但图面标号 1–6 [pdf:p5]；文献 [7] 与 [18] 重复 [pdf:p6]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产|核心内容|直看场景|
|---|---|---|---|
|[pdf:p1]|题录、摘要、Sec. I|8 作者（CITCEA-UPC/Redeia）、ISGT Europe 2025；黑盒痛点与综述|核验题录与立论|
|[pdf:p2]|Sec. II/II-A/II-B-1；Eqs.(1)–(10)|导纳、`vecfit3`、$f_{vf,max}\le f_s/10$、状态空间子块、SVD 与脚注 1|核对装配与 SVD|
|[pdf:p3]|Sec. II-B-2/C、Alg. 1、Fig. 1；Eqs.(11)–(15d)|SVD/BR、MIMO、`fitss2`/`redfit`、Fig. 1 VSC-GFL 电路/控制与扫描器|核查算法与接线|
|[pdf:p4]|Table I–II、Fig. 2–3、Eq.(16)|16 参数、$qd$ 频响、低/高阻尼极点图、9 行极点误差表与耗时|核查参数与极点|
|[pdf:p5]|Fig. 4–6、Sec. IV|单机 1% 阶跃 EMT、标号 1–6 测试网、多机 $t=10$ s 功率/电压/电流/频率 EMT|核查阻尼与 Fig.6(b)|
|[pdf:p6]|Fig. 7、Sec. V、致谢、文献 [1]–[19]|84 阶系统随 $X_{Th}\in[0,1]$ 特征值轨迹（33.84 Hz、5.94 Hz）；结论与仓库 [19]|直看特征值漂移|
