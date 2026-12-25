# Applications of Data-Driven Dynamic Modeling of Power Converters in Power Systems: An Overview

**作者**：Sunil Subedi, Yonghao Gui, and Yaosuo Xue
**出处**：IEEE Transactions on Industry Applications, Vol. 61, No. 2, pp. 2434–2456
**年份**：2025
**DOI**：10.1109/TIA.2025.3529797
**Zotero key**：CEGDREBJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：23 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **背景与综述目标**：高比例 DER 与电力电子变流器（PEC）接入使电网演变为双向潮流、低惯量的变流器主导电力系统（CDPS），并需满足 IEEE 1547-2018、IEEE 2800-2022、UL1741、California Rule21 与 Hawaii Rule14H 等导则 [pdf:p2–p3 Sec. I]。微秒步长详细开关/EMT 模型难以大规模扩展且依赖厂商专有参数，而工频对称正序相量模型在大量表前/表后 DER 接入下前提失效 [pdf:p3 Sec. I]、[pdf:p10–p11 Sec. IV]。本文综述 PEC 拓扑控制、白/灰/黑箱动态建模、并网技术挑战、ML/AI 四大应用域及趋势，引述 242 篇文献 [pdf:p3–p4 Sec. I]、[pdf:p18–p23 References]。
- **PEC 拓扑与控制**：按端口分为 DC/DC（Buck/Boost/Buck-Boost/Cuk/Sepic/Zeta）、DC/AC（单/三相/四线制）、AC/DC（半波/全波/桥式）与 AC/AC（直流母线储能/混合矩阵/矩阵）[pdf:p4 Sec. II-A]。应用级并网控制分三类 [pdf:p4–p5 Sec. II-B]：跟网型（Grid-Following，高阻电流源，PLL 提 $\theta_e$、PQ PI 外环与 $dq$ 解耦电流内环，Fig. 3）；构网型（Grid-Forming，低阻电压源，$f^*$ 积分得 $\theta_e$ 并稳压 $V_s$，支持离网，Fig. 4）；支撑型（Grid-Supporting，以 $K_p,K_q$ 下垂融合构网与跟网特性，Fig. 5）。
- **白/灰/黑箱建模与 ML/AI 应用**：按结构与参数已知度分类 [pdf:p5–p9 Sec. III]、[pdf:p6 Fig. 6]、[pdf:p10 Table IV]：白箱全知机理与参数（RLS/KF、分段线性、详细元件、物理模糊逻辑）[pdf:p5–p7 Sec. III-A]；灰箱部分已知，并联（Fig. 7）或串联耦合白箱与黑箱模型（CVA/PCR、EKF/UKF、半经验及物理信息 NN/DL）[pdf:p7 Sec. III-B]；黑箱结构参数均未知，由时域（DFR/PMU）或频域（扫频/谐波注入）量测经采集、特征工程、预处理、辨识验证到部署（Fig. 9），按学习范式分监督、无监督、强化与集成四支 [pdf:p7–p9 Sec. III-C]、[pdf:p8 Fig. 8]。Sec. IV 归纳五大并网技术挑战及缓解举措 [pdf:p9–p12 Sec. IV]；Sec. V 将 ML/AI 按实时运行、综合感知与智能决策三翼（Fig. 10）展开为电网稳定（引用 IEEE PES-TR77 含变流器主导与谐振稳定；参数辨识 Fig. 11）、故障诊断与保护（Fig. 12）、优化控制（ANN 控制器 Fig. 13）及预测监测四域 [pdf:p12–p16 Sec. V]。Sec. VI 提出数据质量/隐私/缺基准（提联邦学习与物理混合）、精度-可解释权衡（Fig. 14）及高频开关实时延迟同步三大瓶颈，并指出数字孪生、产学实证、专家知识融合、开源 HIL 数据集 [240] 与小样本、可解释性及抗篡改网络安全六方向 [pdf:p15 Sec. VI]、[pdf:p17–p18 Sec. VI-D]。
- **精确边界与未报告项**：本文为纯综述，无新建仿真/实验算例，未报告实测误差、加速比、FPGA/DSP/GPU 资源或推理延迟数值 [pdf:p1–p23 Sec. I–VII]；显式排除监管、并网流程、成本与体制等非技术挑战 [pdf:p10 Sec. IV]；7 张汇总表（Table I–VII）均为嵌入图像且仅作定性索引，未收录原文献量化误差、样本量、阶数或步长，Fig. 2 与 Fig. 14 纵轴无数值刻度 [pdf:p3 Fig. 2]、[pdf:p6–p7 Table I–II]、[pdf:p9–p12 Table III–VI]、[pdf:p15–p16 Fig. 14 & Table VII]。原文局部口径差异：Table V 将 Wiener/Hammerstein 列于 Linear Techniques 栏（Sec. III-C 与 Fig. 6 归非线性）[pdf:p6 Fig. 6]、[pdf:p9 Sec. III-C]、[pdf:p11 Table V]；[53] 同见于 Table I 与 III [pdf:p6 Table I]、[pdf:p9 Table III]；Table VII 将 [67] 记为 DC-DC 变流器，而 Table III 与文末 [67] 原题为不对称电网并网逆变器 [pdf:p9 Table III]、[pdf:p16 Table VII]、[pdf:p19 Ref. 67]；Fig. 6 灰箱线性栏印作 `Uncended Kalman Filter (EKF)` [pdf:p6 Fig. 6]。

## 2. 关键公式、实验配置与核心量化表

- **白箱（Eq. 1–5）** [pdf:p6–p7 Sec. III-A]：$\dot{x}=f(x,u)$、$y=g(x,u)$（$x\in\mathbb{R}^{n_x},u\in\mathbb{R}^{n_u},y\in\mathbb{R}^{n_y}$）；雅可比线性化 $\dot{x}(k)=Ax_k+Bu_k$、$y(k)=Cx_k+Du_k$（稳态辨识 $L,C,R$，暂态估闭环传函系数）；频域 LTI 传函 $H(s)=\frac{b_0+b_1 s^1+\cdots+b_m s^m}{a_0+a_1 s^1+\cdots+a_n s^n}$。
- **灰箱（Eq. 6–7）** [pdf:p7 Sec. III-B]：$\dot{x}(k)=Ax_k+Bu_k+B_{uc}u_{uc}$、$y(k)=Cx_k+Du_k+D_{uc}u_{uc}$，$A,B,C,D$ 为已知机理矩阵，$B_{uc},D_{uc}$ 为待辨识不确定参数矩阵，$u_{uc}$ 为不确定输入。
- **黑箱（Eq. 8–11）** [pdf:p8–p9 Sec. III-C]：观测 $y(k)=g(x_k,\theta)+e_k$（$g=\theta_1+\theta_2 x+\cdots+\theta_n x^{n-1}$）；预测 $\hat{y}(k|\theta)=g(x_k,\theta)$；最小二乘 $\hat{\theta}_N=\arg\min_\theta V_N(\theta,Z^N)$，$V_N=\frac{1}{N}\sum_{t=1}^{N}\|y(t)-\hat{y}(t|\theta)\|^2$。

原文无实验配置与基准数值；下表据源 PDF 嵌入图表提取步长定位与 7 表结构化事实：

| 资产定位 | 规模与维度 | 核心对象、方法与验证形态（原文如实记录） |
|---|---|---|
| [pdf:p3 Fig. 2] | 5 范式，$10^{-6}$–$10^{3}$ s | 详细开关 $10^{-6}$–$10^{-4}$ s（最高）；数据驱动 $10^{-5}$–$10^{1}$ s（随数据步长）；动态相量 $10^{-4}$–$10^{0}$ s；平均模型 $10^{-4}$–$10^{-1}$ s；正序相量 $10^{-4}$–$10^{2}$ s（最低）；纵轴定性 |
| [pdf:p6 Table I] | 白箱 7 篇 [47]–[53] | Buck、单相 PV、GFL/GFM；参数/谐波/阻抗/EMT 建模；验证含仿真、实验、HIL、GridLAB-D、PSCAD、MATLAB/PLECS |
| [pdf:p7 Table II] | 灰箱 5 篇 [54], [57]–[60] | 单相 PEC、Buck、EV 充电器、并网变流器、NETS-NYPS 68 节点；母线电容、简约模型、主导模态、状态参数辨识；仿真/实验/HIL |
| [pdf:p9 Table III] | 黑箱 8 组 10 篇 [53], [66]–[74] | 航空 Buck、不对称电网 GFL、CDPS、DC-DC、IEEE 14/240 WECC、GFM/GFL；小波 CNN、降阶、NARX-ANN、稳定与阻抗；仿真及实验 |
| [pdf:p10 Table IV] | 三范式 5 维对比 | 黑箱 [75]–[82] 适复杂非线性但缺可解释、易过拟合；灰箱 [54], [83]–[86] 平衡机理与数据但需先验；白箱 [48], [49], [87], [88] 精确但耗时 |
| [pdf:p11 Table V] | 17 类黑箱技术 | 线性栏 8 类（AR/MA、ARMA、ARIMA、最小二乘传函、IV、Polytopic、Wiener、Hammerstein）与非线性栏 9 类（NARMAX、HW、ANN、前馈、RNN、RBF、核方法/SVM、多项式、DL）；列优缺点、权衡及验证法 |
| [pdf:p12 Table VI] | 5 类挑战 12 细目 [129]–[167] | 电网稳定、间歇性、高渗透（潮流倒送/暂态过压）、保护控制（短路电流/非计划孤岛）、谐波谐振；对应 FACTS、Volt-VAr/Watt、ESS、ML/AI、限流器与滤波器 |
| [pdf:p16 Table VII] | 4 应用域共 54 行 | 稳定 16 行（小波 CNN、NARX-ANN、Polytopic/HWM、LSTM/MLSTM/CNN-LSTM，含新加坡、IEEE 118、14/240 WECC）；故障保护 16 行（SSA-SVM、KF+ANN、ANFIS、PCA-HMM、行波、Multi-LSTM/CWT-CNN 孤岛）；优化控制 12 行（LSTM、NN、RF、DDPG、SVR/GPR、Q-learning、KNN）；预测监测 10 行（RF 过欠压、SVM/KNN/DT/TDNN/GPR 测 IGBT 健康与 RUL、克里金谐波、谐波状态空间攻防、CNN 测 Nordic32） |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页定位 | 核心资产与内容概要 | 建议回查源页图场景 |
|---|---|---|
| [pdf:p1 Title & Abstract] | 首页题录、ORNL 作者、DOI、Abstract、缩写表（A–Q） | 核对元数据与缩写 |
| [pdf:p2 Fig. 1] | 缩写表（R–V）、Sec. I；CDPS 双向电网概念图与并网导则 | 查 Fig. 1 系统组成 |
| [pdf:p3 Fig. 2] | Sec. I；步长-精度权衡图；5 篇旧综述 [2], [18]–[22] 对比与三贡献 | 核 Fig. 2 步长区间 |
| [pdf:p4 Sec. II-A] | 全文导航；DC/DC、DC/AC、AC/DC、AC/AC 拓扑与跟网简介 | 查基础拓扑定义 |
| [pdf:p5 Figs. 3–5] | Sec. II-B、Sec. III；三相 LCL 跟网/构网/支撑控制框图 | 直看 Figs. 3–5 环路 |
| [pdf:p6 Fig. 6 & Table I] | Sec. III-A、Eq. (1)–(4)；黑/灰/白箱分类树；白箱表（嵌入图） | **必看**：Table I 无文本层，核 Fig. 6 |
| [pdf:p7 Fig. 7 & Table II] | Sec. III-B、Eq. (5)–(7)；并联灰箱图；灰箱表（嵌入图） | **必看**：Table II 无文本层，核 Fig. 7 |
| [pdf:p8 Figs. 8–9] | Sec. III-C、Eq. (8)；ML/AI 分类导图与数据驱动五阶段流程图 | 直看 Fig. 8 算法谱与 Fig. 9 |
| [pdf:p9 Table III] | Sec. III-C、Eq. (9)–(11)；黑箱评述与黑箱表（嵌入图） | **必看**：Table III 无文本层 |
| [pdf:p10 Table IV] | Sec. IV；三范式对比表（嵌入图）；非技术边界与并网难题 | **必看**：Table IV 无文本层 |
| [pdf:p11 Table V] | Sec. IV 续；17 类黑箱优劣/权衡/验证全页表（嵌入图）；两尺度鸿沟 | **必看**：Table V 无文本层大表 |
| [pdf:p12 Table VI] | Sec. IV 尾、Sec. V–V-A；5 类挑战与举措表（嵌入图）；PES-TR77 分类 | **必看**：Table VI 无文本层 |
| [pdf:p13 Figs. 10–11] | Sec. V-A–B；ML/AI 三翼光谱图；FFNN/RNN/ANFIS 参数辨识图 [20] | 核 Fig. 10–11 回归结构 |
| [pdf:p14 Figs. 12–13] | Sec. V-B–D；故障诊断框架图；ANN 并网控制器（含 PLL-SOGI） | 直看 Fig. 12–13 框图 |
| [pdf:p15 Fig. 14] | Sec. VI-A–C；数据/可解释/实时瓶颈；精度-可解释权衡图 | 核 Fig. 14 模型定位 |
| [pdf:p16 Table VII] | 全页 ML/AI 应用汇总表（嵌入图，4 域 54 行） | **必看**：Table VII 无文本层 |
| [pdf:p17 Sec. VI-D] | 6 项未来方向详解（含开源 HIL 数据集 [240]） | 核对未来方向与引文 |
| [pdf:p18–p22 Sec. VII & Refs] | 结论与致谢（p18）；参考文献 [1]–[220]（p18–p22） | 追查正文文献完整题录 |
| [pdf:p23 Refs & Bios] | 参考文献 [221]–[242]（含 [240]）与三位 ORNL 作者履历 | 核末尾文献与团队背景 |
