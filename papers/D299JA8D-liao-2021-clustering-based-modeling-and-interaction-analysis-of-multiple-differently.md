# Clustering-Based Modeling and Interaction Analysis of Multiple Differently Parameterized Grid-Side Inverters in PMSG Wind Turbines

**作者**：Shuhan Liao, Yandong Chen, Meng Huang, Xikun Fu, Xiaoming Zha, Lei Wang, An Luo, and Josep M. Guerrero
**出处**：IEEE Transactions on Energy Conversion, vol. 36, no. 4, pp. 3031–3043, Dec. 2021
**年份**：2021
**DOI**：10.1109/tec.2021.3071155
**Zotero key**：D299JA8D
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
弱电网下多台并联 PMSG 网侧逆变器经 PCC 与电网阻抗 $Z_g$ 耦合，既有阻抗/导纳建模法多假设全站逆变器参数与集电线完全一致，借全局对称性将 $n$ 阶系统拆为内部与外部两个传递函数 [pdf:p1–p2 Sec. I]。但实际风电场中控制参数或集电线长度不全相同，系统失去全局对称性，全阶 $n\times n$ 传递矩阵求根计算量大 [pdf:p1–p2 Sec. I]。本文提出聚类降阶建模方法，并揭示异组互联对公共电流与交互电流稳定性的作用机理 [pdf:p2 Sec. I]。

### 方法机制
1. **分模块建模**：直流侧等效为受控电流源实现的恒功率源（CPS），网侧采用 VOC 与 SRF-PLL [pdf:p2 Fig. 1–2]。用叠加原理与戴维南等效建立集电网络导纳矩阵 $G(s)$ [pdf:p3–p4 Eq. (1)–(6)]，并在电网同步 $xy$ 坐标系下建立单机闭环模型 $H(s)=v_{oxyi}/i^*_{xyi}$ [pdf:p4 Eq. (14)]、[pdf:p12 Eq. (A.1)–(A.9)]。
2. **聚类降阶**：将参数与集电线长度相同的逆变器聚为一组 [pdf:p5 Sec. III-B]。以两组（Group A 含 $m$ 台，Group B 含 $n-m$ 台）为例，$G(s)$ 分块为 $G_{AA},G_{AB},G_{BA},G_{BB}$，各子块内部保持对称，组内仍可分解为交互电流（环流、不入网）与公共电流（平均、入网）[pdf:p5–p6 Eq. (17)–(26)]。
3. **三低阶判据与机理**：仅求解 $\det(G_{intA}^{xy}H_A)=0$、$\det(G_{intB}^{xy}H_B)=0$（内极点）与 $\det(R_c)=0$（外极点）[pdf:p6 Table I]。机理：异组互联**不影响**各组内部交互电流稳定性，但经公共电流耦合引入新外部极点对，在中频段（50–200 Hz）**恶化**公共电流阻尼 [pdf:p6–p8 Sec. III-C–IV, Fig. 7–11]。

### 精确边界条件
- **已验证范围**：6 台 1.5 MW、690 V/10.5 kV 并联 VOC 逆变器（两组各 3 台，SCR=3），覆盖电流环参数差异（Systems I–III，PSCAD + System I 的 RT-LAB 实验）与集电线长度差异（Systems IV–VI，PSCAD），验证 50–200 Hz 极点迁移、参与因子及 5% 小扰动响应 [pdf:p7–p11 Sec. IV–V]。
- **显式前置条件**：机侧/整流器简化为 CPS，单位功率因数运行（$i^*_{q0}=0,\Delta i^*_q=0$）[pdf:p2 Sec. II-A]、[pdf:p12 Appendix]；组内逆变器参数与集电线长度严格相同 [pdf:p6 Sec. III-B]；仅组内非对称扰动激发交互电流，电网电压统一跌落仅激发公共电流 [pdf:p5 Sec. III-A]、[pdf:p9–p11 Sec. V]。
- **未涵盖或未报告**：超 2 组聚类、其他控制策略及线路阻抗小容差近似聚类仅作文字展望，未给误差界或算例 [pdf:p6 Sec. III-B]；多机参数协同设计流程列为后续工作 [pdf:p11 Sec. VI]；未报告 RT-LAB 硬件型号、仿真/采样步长、开关频率与传感器变比，且未对 Systems IV–VI 做 RT-LAB 实验 [pdf:p11 Sec. V-B]；未报告 PSCAD 步长、额定 $U_{dc0}$ 精确值及是否采用详细开关模型 [pdf:p7–p10 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **网络导纳矩阵** [pdf:p3–p4 Eq. (1)–(6)]：$i = G(s)v_o$，对角元 $G_{ii}=1/(Z_{li}+Z_g//Z_{pi})$，非对角元 $G_{ij}=-\alpha_{ij}/(Z_{li}+Z_{eqi})$，其中 $Z_{pi}=(\sum_{k=1}^n Z_{lk}^{-1}-Z_{li}^{-1})^{-1}$，$Z_{pij}=(\sum_{k=1}^n Z_{lk}^{-1}-Z_{li}^{-1}-Z_{lj}^{-1})^{-1}$，$Z_{eqi}=Z_g//Z_{pi}$，$\alpha_{ij}=(Z_g//Z_{pij})/[Z_{lj}+(Z_g//Z_{pij})]$。
- **两组聚类分解与公共耦合矩阵 $R_c$** [pdf:p5–p6 Eq. (21)–(26), Table I]：Group A 电流分解为交互项 $\frac{1}{m}G_{intA}^{xy}H_A\sum_{j=1}^m(i^*_{xyi}-i^*_{xyj})$ 与公共项 $\frac{1}{m}(G_{comA1}^{xy}H_A\sum_{j=1}^m i^*_{xyj}+G_{comA2}^{xy}H_B\sum_{j=m+1}^n i^*_{xyj})$，其中 $G_{intA}=G_{11}-G_{12}$，$G_{comA1}=G_{11}+(m-1)G_{12}$，$G_{comA2}=mG_{1n}$；Group B 同理 [pdf:p6 Eq. (24)–(25)]。公共电流耦合为 $[i_{comA}; i_{comB}] = R_c [\sum_{j=1}^m i^*_{xyj}; \sum_{j=m+1}^n i^*_{xyj}]$，$R_c$ 四子块依次为 $G_{comA1}^{xy}H_A/m$、$G_{comA2}^{xy}H_B/m$、$G_{comB1}^{xy}H_A/(n-m)$、$G_{comB2}^{xy}H_B/(n-m)$ [pdf:p6 Eq. (26)]。Table I 给出三低阶稳定判据：内部稳定看 $G_{intA}^{xy}H_A$ 与 $G_{intB}^{xy}H_B$，外部稳定看 $R_c$ [pdf:p6 Table I]。
- **单机闭环模型** [pdf:p12 Eq. (A.1)–(A.9)]：$H(s)=\Delta v_{oxy}/\Delta i^*_{xy}=[K+T_v G_{pll}]/[K(I-G_{ir}G_i)^{-1}G_{iv}+T_i G_{pll}]$，$G_{ir}=(k_{pi}s+k_{ii})/(Ls^2+k_{pi}s+k_{ii})$；原稿 Eq. (A.8) 印刷为 $G_{pll}(s)=[0\;\; k_{pt}s+k_{it}/s^2]$（与 Eq. (A.7) $\Delta\omega=(k_{pt}+k_{it}/s)\Delta v_{oq}$ 及 $\omega=s\theta$ 存在一处 $s$ 幂次印刷差异）。

### 实验配置（6 台 1.5 MW 并联，SCR=3）
- **共有参数** [pdf:p7 Table II]、[pdf:p8 Table III]：690 V/10.5 kV 变压器阻抗 0.045 p.u.，$L_f=0.2$ mH，$C=11750\;\mu$F，$k_{pv}=3, k_{iv}=20, k_{pt}=50, k_{it}=900$。
- **控制参数差异（Systems I–III，线长 0）** [pdf:p7 Table II]、[pdf:p9 Sec. V-A1]：System I #1–3 与 System II 取 $k_{pi}=0.026, k_{ii}=20$；System I #4–6 与 System III 取 $k_{piB}, k_{iiB}$。根轨迹扫 $k_{piB}\in[0.015,0.085]$（步长 0.005）与 $k_{iiB}\in[16,44]$（步长 2）；仿真与 RT-LAB 取 $k_{piB}=0.05, k_{iiB}=20$。
- **线路长度差异（Systems IV–VI，逆变器参数全同 $k_{pi}=0.026, k_{ii}=20$）** [pdf:p8 Table III–IV]、[pdf:p10 Sec. V-A2]：线路 $0.0056$ mH/km、$0.002\;\Omega$/km；System IV #1–3 与 System V 为 10 km，System IV #4–6 与 System VI 为 $l_B$。根轨迹扫 $l_B\in[0,28]$ km（步长 2 km）；PSCAD 取 $l_B=20$ km。
- **时序与扰动** [pdf:p8–p11 Sec. V]：1.0 s 切入 CPS；2.0 s 施加 5% 扰动（$v_g$ 跌落激发公共电流，或 #1/#4 的 $P_{in}$ 跌落 0.05 s 激发交互电流）。

### 核心量化表（小信号特征根 vs. PSCAD 振荡频率）
| 表号与极点类型 | 系统 | 小信号特征根 $\lambda$ | $f_d$ (Hz) | 阻尼比 $\xi$ | $f_s$ (Hz) |
|---|---|---|---:|---:|---:|
| Table V 外部极点 [pdf:p9] | System I（主导/次要） | **$-1.084\pm j361.3$** / $-73.05\pm j367.6$ | **57.50** / 58.51 | **0.30%** / 19.5% | 57.14 |
| Table V 外部极点 [pdf:p9] | System II / System III | $-11.07\pm j384.8$ / $-87.71\pm j380.2$ | 61.27 / 60.51 | 2.88% / 22.5% | 62.50 / 61.72 |
| Table VI 内部极点 [pdf:p10] | System I（RHP / LHP） | **$8.743\pm j354.0$** / $-53.50\pm j356.0$ | **56.35** / 57.30 | **-2.47%** / 14.9% | 60.60 / 59.00 |
| Table VII 外部极点 [pdf:p10] | System IV（LHP / 主导 RHP） | $-9.228\pm j388.48$ / **$11.01\pm j368.30$** | 61.83 / **58.62** | 2.37% / **-2.99%** | 59.42 |
| Table VII 外部极点 [pdf:p10] | System V / System VI | $-11.07\pm j384.8$ / $-8.69\pm j392.0$ | 61.27 / 62.39 | 2.88% / 2.22% | 59.14 / 61.82 |

> **原稿口径与笔误并列注记**：① Table VI 表题仅写 Group A，表中两行分别对应 Group A 不稳定（RHP）与稳定（LHP，Group B）内部极点 [pdf:p10]；② p8 左栏正文对应 Fig. 9(b) 误将 group B 写为 group A [pdf:p7–p8]；③ p9 右栏引 Table V 实指 Table VI，p10 右栏正文将 Table VII 误称“internal poles”（表题与数值均为 external poles）[pdf:p9–p10]；④ p11 正文称 Fig. 22 记录 #4 机响应，图注标为 #1 机电流 [pdf:p11]；⑤ RT-LAB 实验中 #1 机 $P_{in}$ 跌落 5% 致 $U_{dc}$ 呈 60 Hz 振荡，#4 机 $P_{in}$ 跌落与 $v_g$ 跌落均恢复稳定 [pdf:p11 Fig. 21–23]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---:|---|---|---|
| [pdf:p1 Title/Sec. I] | Title, Abstract, Sec. I | 题名、8 位作者与基金、弱电网多逆变器交互背景与既有方法局限 | 核对出处与研究动机 |
| [pdf:p2 Sec. I–II-A] | Sec. I–II-A, Fig. 1–2 | 多 PMSG 弱电网拓扑（Fig. 1）；VOC+SRF-PLL 框图与 CPS 等效（Fig. 2） | 查一次拓扑与控制结构 |
| [pdf:p3 Sec. II-B] | Sec. II-B, Fig. 3–6, Eq. (1)–(4) | 分块建模框图（Fig. 3）；网络等效与 $G_{ii}/G_{ij}$ 推导电路（Fig. 4–6；末行 $v_{oi}$ 笔误实指 $v_{oj}$） | 复现 $\mathbf{G}(s)$ 推导 |
| [pdf:p4 Sec. II-B–III-A] | Sec. II-B–III-A, Eq. (5)–(15) | $G_{ij}$ 表达式；同参数多机交互/公共电流分解及 $xy$ 传递矩阵 | 查对称基准分解与坐标变换 |
| [pdf:p5 Sec. III-A–III-B] | Sec. III-A–III-B, Eq. (16)–(23) | $G_{int},G_{com}$ 简化式；两组分块导纳矩阵与 Group A 电流分解 | 核对聚类分块与对称性条件 |
| [pdf:p6 Sec. III-B–III-C] | Sec. III-B–III-C, Eq. (24)–(26), Table I | Group B 分解、$\mathbf{R}_c$、**Table I**（稳定性与三矩阵对应表）、五步流程与容差说明 | 查三低阶判据原表与边界 |
| [pdf:p7 Sec. III-C–IV-A] | Sec. III-C–IV-A, Fig. 7–8, Table II | 异组电流流向图（Fig. 7）；**Table II**（Systems I–III 参数）；外部极点根轨迹（Fig. 8） | 查控制参数表与新外部极点 |
| [pdf:p8 Sec. IV-A–V-A] | Sec. IV-A–V-A, Fig. 9–11, Table III–IV | 内部极点根轨迹（Fig. 9）；**Table III–IV**（Systems IV–VI 参数与线长）；$l_B$ 根轨迹（Fig. 10–11） | 查线路参数表与内部极点重合 |
| [pdf:p9 Sec. V-A1] | Sec. V-A1, Fig. 12–15, Table V | Systems I–III 响应（Fig. 12）；**Table V**；参与因子（Fig. 13–14）；#1 机发散响应（Fig. 15） | 查控制参数仿真与 Table V 原值 |
| [pdf:p10 Sec. V-A1–V-A2] | Sec. V-A1–V-A2, Fig. 16–20, Table VI–VII | #1/#4 机响应（Fig. 16–17）；**Table VI–VII**；Systems IV–VI 响应（Fig. 18–19）；参与因子（Fig. 20） | 查线路失稳波形与 Table VI–VII |
| [pdf:p11 Sec. V-B–VI] | Sec. V-B–VI, Fig. 21–23, Appendix | System I 的 RT-LAB 示波器实拍（Fig. 21–23）；结论与未来工作 | 查实验刻度与 Fig. 22 图注差异 |
| [pdf:p12 Appendix/Refs] | Appendix, Eq. (A.1)–(A.9), Refs [1]–[24] | 单机 $\mathbf{H}(s)$ 推导全过程（含 Eq. (A.8) 原稿印刷）及 24 篇参考文献 | 复现单机模型与查引文 |
| [pdf:p13 Biographies] | Biographies | 8 位作者履历与头像 | 仅查作者背景时回看 |
