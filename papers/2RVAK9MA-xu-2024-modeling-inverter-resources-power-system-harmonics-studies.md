# Modeling of Inverter-Based Resources for Power System Harmonics Studies

**作者**：Wilsun Xu, Roberto Langella, Antonio Bracale, Yuanyuan Sun, Kuo Lung Lian, Yang Wang, and Jason David
**出处**：IEEE Transactions on Power Delivery, Vol. 40, No. 1, pp. 166–177
**年份**：2025
**DOI**：10.1109/tpwrd.2024.3486566
**Zotero key**：2RVAK9MA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
针对工业界 50 次以内电力系统谐波评估，IEEE 谐波建模、仿真与评估工作组系统梳理 VSC 型逆变型电源（IBR）单机谐波特性、实用等效模型及参数测定法 [pdf:p1 Sec. I]。论文旨在厘清 VSC 型 IBR 与晶闸管相控换流器（LCC）负荷的谐波建模差异，并通过与同步发电机对比阐明 IBR 单机谐波行为本质 [pdf:p1 Abstract] [pdf:p2 Sec. II]。

### 方法机制
1. **谐波发射机理**：两电平三相跟网型 VSC 采用高频（$\ge 2\text{ kHz}$）双极性同步 PWM 时，桥臂输出 $V_{\text{con}}$ 为谐波电压源，特征谐波集中于高频 $f_c$ 及 $f_c \pm 2f_1$ 等处，经前端 L、LC 或 LCL 滤波器及机组变压器大幅衰减；各机载波初相 $\theta_c$ 不受控且 $f_c$ 有微差，导致多机相对相位随机 [pdf:p2–p3 Sec. III-A]。非特征谐波主要由死区时间 $T_d$（产 5、7 次等低次谐波）、电网基波电压不平衡（经直流电容 2 次纹波产生非零序 3 次谐波）及谐波耦合与硬件非理想性引起，量级较小且与同步机相当 [pdf:p3–p4 Sec. III-B]。
2. **谐波响应与解耦简化**：面对低次背景谐波 $[\mathbf{V}_g]$，VSC 通过控制环与功率环形成受控电压源 [pdf:p5 Sec. IV-A]。综述 TDM、FCM、共轭矩阵、EHD、HSS、DP 及闭式分序耦合阻抗矩阵后指出，直流电容与恒功率/恒压控制引起的非对角耦合远小于主对角项，低次谐波下 VSC 可解耦为正、负序两个频变阻抗 $Z_{h+,h+}$ 与 $Z_{h-,h-}$ [pdf:p5–p6 Sec. IV-B–IV-C]。前端滤波器占主导（仅计滤波器在 5、7 次误差约 30%，高次拟合良好）；$\le 7$ 次受电流内环及锁相环影响可呈负阻与容性且正负序不同；外环、功率环及稳态出力工况对阻抗影响较弱 [pdf:p6–p7 Sec. IV-C]。
3. **实用模型与参数测定**：推荐分序解耦的戴维南或诺顿等效电路（诺顿便于频域潮流计算，其中阻抗为核心参数，电流源表征非特征及残留特征谐波）[pdf:p7 Sec. V-A]。提出三类测定法：（1）通用两状态扰动法（$\Delta\mathbf{V}/\Delta\mathbf{I}$ 法）；（2）理想电源（$Z_{\text{test}}=0$）直测电流源 $\mathbf{I}_s(h)=-\mathbf{I}_{m1}(h)$；（3）$\mathbf{I}_s$ 极小时退化为单状态频扫 $\mathbf{V}/\mathbf{I}$ 法。另给出按机组可测性分级的参数获取流程，并建议用 LC 或 LCL 滤波器轮廓校验阻抗数据 [pdf:p7–p8 Sec. V-B]。
4. **延伸讨论**：IBR 与同步机在低次谐波均呈阻抗特性，但 IBR 易因负阻、容性电抗及场站电容引发谐波谐振 [pdf:p10 Sec. VII-A]；高载波（$>50$ 次）异步 PWM 仍可近似用诺顿模型（特征分量变为间谐波源）[pdf:p10–p11 Sec. VII-B]；区分稳态谐波畸变与非稳态“换流器主导稳定性”，后者源于状态矩阵不稳定模态特征值 [pdf:p11 Sec. VII-C]。

### 精确边界条件
- **已验证范围**：理论面向 50 次以内稳态谐波；实验在一台 10 kW、380 V、$f_c=3\text{ kHz}$、LC 滤波的物理 PMSG 机组完成，覆盖 3–23 次谐波、4 档出力（25%、50%、75%、87%，近单位功率因数）及 3.5% 单次电压耦合测试 [pdf:p1 Sec. I] [pdf:p8–p10 Sec. VI]。
- **显式前置条件**：核心分析基于两电平跟网型 VSC、同步 PWM、基波平衡（不平衡单列）及稳态小扰动假设；两状态实测要求两状态工况相近且 $\mathbf{I}_s(h)$ 不变 [pdf:p2 Sec. III] [pdf:p5 Sec. IV-A] [pdf:p7 Sec. V-B]。
- **本文未涵盖或未报告**：不涵盖 MMC [pdf:p2 Sec. II]、设计期无实物的超大型 VSC-HVDC 迭代建模 [pdf:p8 Sec. V-B]、次同步及近同步工况强相关性 [pdf:p7 Sec. IV-C] 及场站级多机概率叠加与谐振评估（留待后续论文）[pdf:p11 Sec. VIII]；$\mathbf{V}/\mathbf{I}$ 法是否适用于有源前端（active front end）IBR 待进一步研究 [pdf:p9 Sec. VI-C]；实验机组的控制器传递函数、LC 滤波元件标称值及开关型号原文未报告 [pdf:p8 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与实验配置
- **PWM 谐波相位** [pdf:p3 Eq. (1)]：$V_{\text{con}}(t)=V_1\cos(\omega_1 t+\theta_1)+V_{f_c/f_1-2}\cos[(\omega_c-2\omega_1)t+\theta_c-2\theta_1]+V_{f_c/f_1+2}\cos[(\omega_c+2\omega_1)t+\theta_c+2\theta_1]+\dots$（$\theta_c$ 决定高频谐波相位但不影响基波）。
- **死区非特征谐波幅值** [pdf:p3 Eq. (2)]：$V_h/V_1=(8/\pi h M)(T_d/T_c)\approx (3.18/h)(T_d/T_c)$，$M$ 为调制度（典型 0.8），$T_d/T_c=0.01$ 时 5 次约 0.64%。
- **分序耦合与解耦阻抗模型** [pdf:p5–p6 Eq. (3), Eq. (6)–(8)]：$[\mathbf{I}_g]=\mathbf{f}([\mathbf{V}_g],\mathbf{V}_{g1},\mathbf{I}_{g1})$，闭式矩阵含主对角 $[\mathbf{Z}_{+,+}]$、$[\mathbf{Z}_{-,-}]$ 与跨序跨频项 $[\mathbf{Z}_{+,-}]$、$[\mathbf{Z}_{-,+}]$，忽略非对角项后解耦为 $\mathbf{I}_{gh\pm}\approx \mathbf{V}_{gh\pm}/\mathbf{Z}_{h\pm,h\pm}$。
- **两状态与简化测定式** [pdf:p7–p8 Eq. (9)–(13)]：$\mathbf{Z}(h)=\Delta\mathbf{V}_m(h)/\Delta\mathbf{I}_m(h)$，$\mathbf{I}_s(h)=-\mathbf{I}_{m1}(h)+\mathbf{V}_{m1}(h)/\mathbf{Z}(h)$；当 $Z_{\text{test}}=0$ 时 $\mathbf{I}_s(h)=-\mathbf{I}_{m1}(h)$，若 $\mathbf{I}_s(h)$ 极小则 $\mathbf{Z}(h)\approx \mathbf{V}_{m2}(h)/\mathbf{I}_{m2}(h)$。
- **实验配置**：10 kW、380 V 物理 PMSG 机组（电机驱动、机侧/网侧换流器、前端 LC 滤波、$f_c=3\text{ kHz}$）直连 60 kVA 可编程电网模拟器（低内阻），量测通道精度 0.1%；基准工况 $V_{\text{phase}}=219.6\text{ V}$、$I=13.2\text{ A}$、$P=8.7\text{ kW}$（87%）、$Q=1\text{ kVAr}$ [pdf:p8 Sec. VI, Fig. 10]。两状态法注入 4.5% 正/负序谐波电压；$\mathbf{V}/\mathbf{I}$ 频扫法步长 0.2 次间谐波；耦合测试注入 3.5% 单次正/负序电压 [pdf:p9–p10 Sec. VI-C, VI-E]。

### 核心量化表
**表 A：VSC 与同步机非特征谐波文献对比（Table I 与 Table II）** [pdf:p3 Table I] [pdf:p4 Table II]

| 来源与工况 | 设备类别 | 谐波量值 | 源表备注 |
|---|---|---|---|
| 死区与绕组 [pdf:p3 Table I] | VSC 现场 / 实验与仿真 | 现场 $V_5/I_5\sim 0.6\%$, $V_7/I_7\sim 0.4\%$；实验仿真 $0.5\%$–$1\%$ / $0.2\%$–$0.7\%$ | 实验仿真归一化至 1% 死区 |
| 死区与绕组 [pdf:p3 Table I] | 同步机实测与 FEM 开路电压 | $V_5,V_7\sim 0.5\%$；$V_{11},V_{13}\sim 1.4\%$ | 5/7 次空间谐波；11/13 次齿槽谐波 |
| 2% 电压不平衡 [pdf:p4 Table II] | VSC-IBRs / 同步发电机 | VSC：$I_3=0.8\%$–$1.20\%$；同步机：$I_3=0.3\%$–$2.25\%$ | 分别受直流电容 / 转子凸极影响 |

**表 B：10 kW PMSG 机组 87% 出力实测（Table III 与 Table IV）** [pdf:p9 Table III, Table IV]

| $h$ | $V_{+Seq}$ | $V_{-Seq}$ | $I_{+Seq}$ | $I_{-Seq}$ | $R_+(\Omega)$ | $X_+(\Omega)$ | $Z_+(\Omega)$ | $R_-(\Omega)$ | $X_-(\Omega)$ | $Z_-(\Omega)$ |
|---|---|---|---|---|---|---|---|---|---|---|
| 1st | 219.6 V | 0.1 V | 13.2 A | 0.1 A | — | — | — | — | — | — |
| 3 | 0.0% | 0.0% | 0.0% | 0.0% | 4.62 | 0.81 | 4.69 | 3.45 | 0.15 | 3.46 |
| 5 | 0.0% | 0.1% | 0.1% | **1.3%** | 5.63 | 2.50 | 6.16 | 3.60 | 2.13 | 4.18 |
| 7 | 0.0% | 0.0% | **0.6%** | 0.0% | 8.86 | 5.16 | 10.25 | 4.44 | 6.57 | 7.93 |
| 11 | 0.0% | 0.0% | 0.0% | 0.2% | 4.54 | -21.26 | 21.73 | -4.00 | -20.46 | 20.85 |
| 13 | 0.0% | 0.0% | 0.1% | 0.0% | -0.72 | -10.50 | 10.52 | -1.28 | -9.72 | 9.80 |
| 17 | 0.0% | 0.0% | 0.0% | 0.0% | -0.53 | -5.57 | 5.60 | -0.51 | -5.48 | 5.50 |
| 19 | 0.0% | 0.0% | 0.0% | 0.0% | -0.41 | -4.55 | 4.57 | -0.41 | -4.47 | 4.49 |
| 23 | 0.0% | 0.0% | 0.0% | 0.0% | -0.35 | -3.46 | 3.48 | -0.32 | -3.47 | 3.49 |

- **补充量化与原稿注记**：3.5% 单次注入下对角电流 2.6%–20.4% $I_r$，非对角耦合除固定 $I_{5-}=1.3\%$、$I_{7+}=0.6\%$ 外多为 0% 或 $\le 1.3\%$ [pdf:p10 Fig. 14]；25%–87% 出力下正序阻抗近乎不变，电流源随出力增加 [pdf:p9–p10 Fig. 12–13]。原稿存在几处印刷微差：Fig. 14 纵轴外侧正负序大标签与内侧行标 $I_{h+}$/$I_{h-}$ 互换 [pdf:p10 Fig. 14]；Sec. VI-B 印作“undistorted and unbalanced”（Table III 实测 $V_{-Seq}=0.1\text{ V}$）[pdf:p8 Sec. VI-B]；三处节号误引（Sec. V-B 引 IV-A、VI-D 引 IV-D、VII-A 引 VI-B）[pdf:p8 Sec. V-B] [pdf:p9 Sec. VI-D] [pdf:p10 Sec. VII-A]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract, Sec. I–II | 元数据、IEEE 1547/2800 背景、IBR 两类接口与容量上限（风电 15 MW/3 kV，光伏 5 MW/900 V） | 核对元数据与范围 |
| [pdf:p2] | Sec. II–III-A, Fig. 1–2 | 两电平 VSC 结构（Fig. 1）、VSC/LCC 差异、同步 PWM 与 $f_c=1980\text{ Hz}$ 频谱（33 次 ~80%、31/35 次 ~22%，Fig. 2） | 查特征谐波频谱 |
| [pdf:p3] | Sec. III-A–B, Fig. 3, Eq. (1)–(2), Table I | LCL 滤波衰减（Fig. 3）、载波相位式、死区式、VSC 与同步机非特征谐波表（Table I，图） | 查 Table I 与死区式 |
| [pdf:p4] | Sec. III-B–IV-A, Table II | 2% 电压不平衡 3 次谐波表（Table II，图）、耦合发射机理及 Sec. III 小结 | 查 Table II 原表 |
| [pdf:p5] | Sec. IV-A–B, Fig. 4, Eq. (3)–(6) | $V_{\text{con}}=0$ 滤波器阻抗（Fig. 4）、双反馈环及 TDM、FCM、共轭矩阵、EHD-HSS-DP 与闭式矩阵综述 | 查频域模型演进 |
| [pdf:p6] | Sec. IV-B–C, Fig. 5, Eq. (7)–(8) | 耦合阻抗矩阵展开、对角/非对角幅值（Fig. 5，7 次峰、10 次谷）、解耦式及灵敏度 | 查解耦依据与权重 |
| [pdf:p7] | Sec. IV-C–V-B, Fig. 6–7, Eq. (9)–(10) | 工况弱相关性、戴维南/诺顿实用电路（Fig. 6）、两状态 $\Delta\mathbf{V}/\Delta\mathbf{I}$ 测量电路（Fig. 7） | 查等效电路与测法 |
| [pdf:p8] | Sec. V-B–VI-B, Fig. 8–10, Eq. (11)–(13) | 参数测定流程图（Fig. 8）、LCL/LC 轮廓图（Fig. 9）、10 kW PMSG 实验框图（Fig. 10）与简化式 | 查流程与实验配置 |
| [pdf:p9] | Sec. VI-B–D, Table III–IV, Fig. 11–12 | 基准实测（Table III，图）、87% 出力阻抗（Table IV，图）、测法对比（Fig. 11）、出力柱图（Fig. 12） | 查实测表与负阻频段 |
| [pdf:p10] | Sec. VI-E–VII-B, Fig. 13–14 | 出力-电流源折线（Fig. 13）、3.5% 耦合矩阵（Fig. 14，纵轴标签互换）、IBR/同步机五点对比 | 查耦合值与同步机对比 |
| [pdf:p11] | Sec. VII-B–VIII, Ref. [1]–[10] | 异步 PWM、换流器主导稳定性辨析、结论、场站级后续方向及文献 [1]–[10] | 查结论边界与辨析 |
| [pdf:p12] | Ref. [11]–[41] | 参考文献 [11]–[41] | 溯源关键文献 |
