# Electromagnetic Transient Simulation of Large-Scale Inverter-Based Resources With High-Granularity

**作者**：Jongchan Choi, Yaosuo Xue, Hong Wang
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 12, pp. 664–677
**年份**：2025
**DOI**：10.1109/oajpe.2025.3615786
**Zotero key**：UT6F8MTW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模并网逆变器型电源（IBR，如光伏电站）的传统电磁暂态（EMT）仿真多采用单机聚合或平均值模型，难以复现大扰动下局部脱网、瞬时闭锁及场站内电气路径与控制参数异质性引发的非均匀动态 `[pdf:p1 Sec. I]` `[pdf:p2–p3 Sec. II]`。若按 IEEE Std. 2800-2022 对独立逆变器、控制器、单元变压器与中压集电系统做高粒度开关级 EMT 建模，微秒级步长与高维线性系统将带来极高计算开销（PSCAD 基准库仿真 0.25 s 需 58 h） `[pdf:p1–p2 Sec. I]` `[pdf:p9 Table 2]`。

### 方法机制
论文沿用前期组件级离散算法，重点攻关中压集电系统的矩阵降维与并行求解，形成三层分层架构 `[pdf:p6 Fig. 8]`：
1. **IBR 单元（光伏逆变器模块）刚度分区混合离散**：含光伏阵列（5 点模型）、DC-DC Boost 变换器、三相逆变器与 LCL 滤波器，由 6 组 DAE 描述 `[pdf:p3 Fig. 2]` `[pdf:p3 Eqs. (1)–(6)]`。非刚性方程 (1)、(3) 用前向欧拉法，刚性方程 (2)、(4)–(6) 用后向欧拉法 `[pdf:p6 Sec. III-A1]`；控制器采用多速率离散以体现 MPPT、PLL 与环路带宽的单元异质性 `[pdf:p4 Fig. 3]` `[pdf:p4 Sec. II-B]`。
2. **光伏子系统（单元变压器）DAE 聚类与聚合**：每 5 台逆变器接入 1 台 480 V–34.5 kV 单元变压器，由式 (7)–(9) 描述 `[pdf:p4 Fig. 4]` `[pdf:p4 Fig. 5]` `[pdf:p4–p5 Eqs. (7)–(9)]`。通过聚类相似动态并应用二阶梯形法（多阶离散）降低计算负担 `[pdf:p6–p7 Sec. III-A2]`。
3. **中压集电系统双镶边块对角矩阵求解**：5 条中压馈线、51 段三相 $\pi$ 型互耦线路（60 m 主干线、30 m 分支线）经二阶梯形法离散后构成 $306 \times 306$ 双镶边块对角线性系统 $Ax=b$ `[pdf:p5 Fig. 6]` `[pdf:p5 Fig. 7]` `[pdf:p7 Eq. (13)]`。除单矩阵直接求解（SA）外，提出两种降维算法 `[pdf:p7 Fig. 9]`：
   - **矩阵分裂（MS）**：将集电系统分为 5 条馈线与 1 条集电母线共 6 个子系统，把镶边耦合块 $A_{1i}, A_{i1}$ 移至右端项 $\hat{b}_n$ 并引入 1 步时延，最大求解子矩阵由 $306 \times 306$ 降至 $60 \times 60$；为抑制时延在状态突变时诱发的数值失稳，须在子系统端口附加小电容 `[pdf:p7–p8 Eq. (14)]`。
   - **舒尔补（SC）**：对式 (13) 精确消元，先按式 (18) 求解耦合母线状态 $x_1$，再按式 (16a)–(16b) 并行回代各馈线状态 $x_2, \dots, x_n$；最大子矩阵同样降至 $60 \times 60$，完全消除 1 步时延与附加电容需求，精度与稳定性同 SA，仅拓扑改动时须同步调整式 (18) `[pdf:p8 Eqs. (15)–(18)]`。

### 精确边界条件
- **已验证范围**：在 PSCAD 及 Fortran 自定义组件环境下，对含 125 台光伏逆变器、125 个控制器、25 台单元变压器与 51 段中压馈线的光伏电站完成离线仿真；验证正常运行、有功参考阶跃（1.0 pu 降至 0.5 pu）及并网点电压跌落（1.0 pu 降至 0.8 pu 持续 3 周期后恢复）三种工况 `[pdf:p8–p12 Sec. IV]`。
- **显式前置条件**：集电系统需呈多条辐射馈线汇集于集电母线的双镶边块对角稀疏结构 `[pdf:p7 Sec. III-B1]`；MS 方案需端口小电容稳态 `[pdf:p8 Sec. III-B2]` `[pdf:p12 Table 3]`；架构图显示单元层—变压器层—集电系统层间存在 $[k-1]$ 接口传递 `[pdf:p6 Fig. 8]`。
- **本文未涵盖或未报告**：未报告仿真 CPU 型号、内存、核数及是否开启多核并行；未给出 MS 端口小电容容值；未列出逆变器异质参数分布与控制器 PI 增益；未给出 Fig. 13 误差直方图的计算基准与 RMSE/最大误差等统计值；无实时仿真或硬件在环实测，亦未验证非对称故障或风电/储能算例 `[pdf:p8–p13]`。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **光伏逆变器模块 DAE** `[pdf:p3 Eqs. (1)–(6)]`：式 (1)–(2) 描述输入电容 $C_{\text{pv}}$ 与 Boost 电感 $L_{\text{dc}}$ 动态（含开关状态 $S_{1,\text{dc}}, S_{2,\text{dc}}$ 及 $\operatorname{sgn}(i_{L\text{pv}})$）；式 (3) 描述直流母线电容 $C_{\text{dc}}$ 与三相开关桥电流耦合；式 (4)–(6) 描述机侧/网侧电感 $L_{1,\text{ac}}, L_{2,\text{ac}}$ 与滤波电容 $C_{\text{ac}}$ 动态（$j \in \{a,b,c\}$）。
- **单元变压器与 $\pi$ 型线路 DAE** `[pdf:p4–p5 Eqs. (7)–(12)]`：式 (7)–(9) 联立 5 机汇总电流 $\sum_k i_{j,\text{ac,fil}}^k$、折算一次侧量 $v_{j,\text{grid}}^p(s), i_{j,\text{grid}}^p(s)$ 与励磁电感 $L_m^s$；式 (10)–(12) 描述含相间互阻/互感/互容的三相 $\pi$ 型线路动态。
- **集电系统舒尔补消元** `[pdf:p8 Eqs. (16)–(18)]`：
  $$x_1 = (A_{11} - \sum_{i=2}^{n} A_{1i}A_{ii}^{-1}A_{i1})^{-1}(b_1 - \sum_{i=2}^{n} A_{1i}A_{ii}^{-1}b_i),\quad x_i = A_{ii}^{-1}(b_i - A_{i1}x_1)$$

### 实验配置与模型参数
- **软件实现**：Baseline 用 PSCAD 标准库；SA、MS、SC 在 PSCAD 中通过 Fortran 自定义组件实现 `[pdf:p8–p9 Sec. IV-A]`。
- **多速率步长**：全场站 EMT 电路与开关脉冲步长 $1\ \mu\text{s}$，DC-DC 控制步长 $50\text{–}100\ \mu\text{s}$，DC-AC 控制步长 $100\ \mu\text{s}$（原稿 p4 印刷为 `1 µ`、`50–100 µ`、`100 µ`，缺 `s`） `[pdf:p4 Sec. II-B]`。
- **主要电气参数**（Table 4–6 为嵌入式图片，经高清页图核对）：
  - 集电系统（51 段 $\pi$ 型线，主干 60 m / 分支 30 m）：相自阻 $R_{aa}=0.8351\text{ m}\Omega$、$R_{bb}=0.8270\text{ m}\Omega$、$R_{cc}=0.8305\text{ m}\Omega$；相自感 $L_{aa}=2.194\ \mu\text{H}$、$L_{bb}=2.231\ \mu\text{H}$、$L_{cc}=2.215\ \mu\text{H}$；相自容 $C_{aa}=2.974\text{ pF}$ 等（18 项完整精度见原表） `[pdf:p5 Sec. II-D]` `[pdf:p12 Table 4]`。
  - 单元变压器（25 台 Y-Y、1.5 MVA）：$n_s/n_p = 0.48/34.5$，$L_{lp}^{(s)}=L_{ls}=8.4883\ \mu\text{H}$，$R_{lp}^{(s)}=R_{ls}=12.8\ \mu\Omega$，$L_m^{(s)}=16.97\text{ mH}$ `[pdf:p13 Table 5]` `[pdf:p13 Appendix]`。
  - 光伏逆变器（125 台、1 MW）：$C_{\text{pv}}=10^{-3}\text{ mF}$，$L_{\text{dc}}=10^{-3}\text{ mH}$，$C_{\text{dc}}=4.95\times 10^{-3}\text{ mF}$，$L_{1,\text{ac}}=L_{2,\text{ac}}=0.125\times 10^{-3}\text{ mH}$，$C_{\text{ac}}=0.2\times 10^{-3}\text{ mF}$，$R_{L,\text{dc}}=R_{1,\text{ac}}=R_{2,\text{ac}}=10^{-3}\ \Omega$，$R_{C,\text{pv}}=R_{\text{dc}}=R_{c,\text{ac}}=20\text{ k}\Omega$ `[pdf:p13 Table 6]` `[pdf:p13 Appendix]`。

### 核心量化结果表（汇整自 Table 1–3）
Table 1–3 在原 PDF 中为嵌入式图像，经高清页图核对 `[pdf:p9 Table 1]` `[pdf:p9 Table 2]` `[pdf:p12 Table 3]`：

| 方案配置 | 启用算法（Table 1） | 矩阵最大维数 | 0.25 s 耗时 | 加速比 | 精度 / 稳定性 / 模块化（Table 3） |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Baseline** | PSCAD 标准库 | 原文未报告 | 58 hours | 1x | Table 3 未单列 |
| **SA** | 混合离散+DAE聚类+多阶离散 | $306 \times 306$ | 2.58 hours | 22.4x | 加速 Moderate / 精度 High / 稳定 High / 模块化 Difficult |
| **MS** | SA + 矩阵分裂 | $60 \times 60$ | 0.18 hours | 326.4x | 加速 Faster / single time-step delay / Capacitors needed / Easy |
| **SC** | SA + 舒尔补 | $60 \times 60$ | 0.21 hours | 273.5x | 加速 Fast / 精度 High / 稳定 High / 模块化 Moderate |

### 原稿口径与表述微差注记
1. **规模口径**：摘要称 `52-bus collector system` `[pdf:p1]`，Fig. 6 与 Sec. IV 称 `153-node collector system` `[pdf:p5 Fig. 6]` `[pdf:p8 Sec. IV]`。
2. **Sec. IV-C 缩写与表述微差**：p10 左栏及 p12 左栏均报告 SA 与 SC 曲线重合、MS 有单步时延偏差与暂态振荡 `[pdf:p10 Sec. IV-C]` `[pdf:p12 Sec. IV-C]`；但 p10 右栏末至 p11 左栏描述 Fig. 11–12 时出现未定义缩写 `MA` 与 `KR`，并称 `MA and SC` / `MA and KR` 较 `SA` 更稳定 `[pdf:p10–p11 Sec. IV-C]`。
3. **耗时窗口与波形时长**：Table 2 耗时对应 0.25 s 仿真 `[pdf:p9 Table 2]`；Fig. 10/14 展示 0–0.25 s，Fig. 11/12 展示 0–3 s（$t=0.25\ \text{s}$ 扰动），Fig. 15/16 展示 0.1–0.4 s `[pdf:p9–p11]`。
4. **段落重复**：p6 左栏第 3–4 段关于线性系统求解与分块策略的文字存在原稿重复 `[pdf:p6 Sec. III]`。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 章节与资产编号 | 页面核心内容 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题头、Abstract、Sec. I | 题名、ORNL 作者、摘要（125 逆变器/25 变/52-bus）与背景 | 核对题录、DOI 与摘要口径 |
| [pdf:p2] | Sec. I、Fig. 1、Sec. II | 加速方法综述、3 条贡献、IEEE 2800-2022 场站图（Fig. 1） | 核对 POC/POM/POI 场站边界 |
| [pdf:p3] | Sec. II-A、Fig. 2、Eqs. (1)–(6) | 光伏逆变器一次电路（Fig. 2）与 6 组开关级 DAE | 核对电路符号与 $\operatorname{sgn}(\cdot)$ 项 |
| [pdf:p4] | Sec. II-B–C、Fig. 3–5、Eqs. (7)–(8) | DC-DC/DC-AC 控制框图、多速率步长、5 机并 1 变与变压器电路 | 核对控制环路与步长印刷原貌 |
| [pdf:p5] | Eq. (9)、Sec. II-D–E、Fig. 6–7、Eqs. (10)–(12) | 153 节点集电系统图（Fig. 6）、三相 $\pi$ 型互耦线路与场站控制 | 核对 5×5 馈线布局与互耦方程 |
| [pdf:p6] | Sec. III、Fig. 8、Sec. III-A | 三层求解架构图（Fig. 8）、混合离散与 DAE 聚类 | 核对 $[k-1]$ 跨层数据流及重复段 |
| [pdf:p7] | Sec. III-B1–B2、Eqs. (13)–(14)、Fig. 9 | 双镶边矩阵式 (13)、算法流程图（Fig. 9）、矩阵分裂式 (14) | 核对 $306\times 306\to 60\times 60$ 分块 |
| [pdf:p8] | Sec. III-B3、Eqs. (15)–(18)、Sec. IV-A | 舒尔补推导（Eqs. (15)–(18)）与 4 种仿真配置定义 | 核对舒尔补公式与实验设置 |
| [pdf:p9] | Fig. 10、Table 1–2、Sec. IV-B–C | 正常工况波形（Fig. 10）、配置表（Table 1）与耗时表（Table 2） | 必看原图：Table 1–2 为嵌入式图片 |
| [pdf:p10] | Fig. 11–13、Sec. IV-C | 功率阶跃/电压跌落波形（Fig. 11–12）与误差直方图（Fig. 13） | 核对放大偏差、直方图与 `MA` 拼写 |
| [pdf:p11] | Fig. 14–16、Sec. IV-C | 3 工况下变压器、馈线与并网点电流波形（Fig. 14–16） | 核对电流放大窗口与 `KR` 拼写 |
| [pdf:p12] | Table 3–4、Sec. IV-C–D、Sec. V | 算法对比表（Table 3）、线路 18 项参数表（Table 4）与结论 | 必看原图：Table 3–4 为嵌入式图片 |
| [pdf:p13] | Table 5–6、Appendix、Ref. [1]–[22] | 变压器/逆变器参数表（Table 5–6）、附录与前半参考文献 | 必看原图：Table 5–6 为嵌入式图片 |
| [pdf:p14] | Ref. [23]–[33]、作者简介 | 后半参考文献（含前序工作 [26]–[31]）与作者履历 | 追溯作者前序离散与求解器脉络 |
