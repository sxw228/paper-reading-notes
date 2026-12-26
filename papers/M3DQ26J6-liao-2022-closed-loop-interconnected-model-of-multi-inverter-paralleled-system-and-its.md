# Closed-Loop Interconnected Model of Multi-Inverter-Paralleled System and Its Application to Impact Assessment of Interactions on Damping Characteristics

**作者**：Shuhan Liao, Yandong Chen, Wenhua Wu, Lei Wang, Qianming Xu
**出处**：IEEE Transactions on Smart Grid, Vol. 14, No. 1, pp. 41–53
**年份**：2023
**DOI**：10.1109/TSG.2022.3194148
**Zotero key**：M3DQ26J6
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 核心问题
非理想电网下，并联逆变器经公共耦合点（PCC）电压耦合交互，使参数对阻尼特性的影响异于单机系统 `[pdf:p1–p2 Sec. I]`。对同参对称系统，既有状态空间与阻抗法可解耦内外稳定性；但实际新能源电站（如风场扩容）因尾流布局导致各机集电线长度不同、系统失对称，传统根轨迹或伯德图仅能对特定算例试错分析，难提炼普遍规律 `[pdf:p2 Sec. I]` `[pdf:p5 Sec. III-A]`。本文建立闭环互联模型以量化新增逆变器与原系统的交互程度，并揭示新增集电线长度对系统阻尼的普遍影响机理 `[pdf:p1 Abstract]` `[pdf:p2 Table I]`。

### 1.2 方法机制
1. **子系统划分与闭环互联**：沿 PCC 将扩容微电网分为子系统 A（原有逆变器与电网戴维南等值 $v_g, Z_g$）与子系统 B（新增逆变器） `[pdf:p2–p3 Sec. II-A]`。各机直流侧以恒功率源（CPS）等效，采用电压定向控制（VOC，含直流电压环、电流环与 PLL），经 $L$ 滤波、升压变和集电线并网 `[pdf:p2–p3 Fig. 1–Fig. 3]`。以新增机电流 $\Delta i_{xy2}$ 为 B 输出/A 输入、PCC 电压 $\Delta v_{pxy}$ 为 A 输出/B 输入，在电网电压同步 $xy$ 坐标系建闭环互联模型 `[pdf:p3–p4 Sec. II-B]`。
2. **开环子系统与交互量化**：令 $\Delta i_{xy2}=0$（B 代以恒流源 CCS）得开环子系统 A；令 $\Delta v_{pxy}=0$（A 代以恒压源 $v_{p0}$）得开环子系统 B（内部仍含各控制闭环） `[pdf:p4–p5 Sec. II-B–II-C]`。闭环特征值 $\hat{\lambda}_{Ai}, \hat{\lambda}_{Bi}$ 与开环特征值 $\lambda_{Ai}, \lambda_{Bi}$ 一一对应，偏移量 $\Delta \lambda_{Ai}=\hat{\lambda}_{Ai}-\lambda_{Ai}$、$\Delta \lambda_{Bi}=\hat{\lambda}_{Bi}-\lambda_{Bi}$ 量化交互强度 `[pdf:p5 Sec. II-C]`。
3. **中频阻尼退化证明与多机推广**：两机同参系统（仅线长 $l_A, l_B$ 不同）在 $l_B=l_A=l_0$ 时存在电网电流不可观的内部模态（$\Delta i_{gxy}=0 \Rightarrow \Delta v_{pxy}=0$），故 $\hat{\lambda}_B(l_0,l_0)=\lambda_B(l_0)$；结合互换对称性推得灵敏度二倍关系 `[pdf:p6–p7 Eq. (11)–(20)]`。由开环子系统 B 中频轨迹近乎平行虚轴（$\arg(\partial\lambda_B/\partial l_B)\approx\pi/2$），证得 $\hat{x}_B(l_1,l_2)\le\max\{x_B(l_1),x_B(l_2)\}$ 且等号在 $l_1=l_2$ 取得——线长越接近，中频阻尼越弱，等长处最易失稳 `[pdf:p7–p8 Eq. (23)–(30)]`。推广至 $n+1$ 机：$l_{n+1}=l_i$ 时两等长机间交互环流内部极点不受外部影响，满足 $\hat{\lambda}_B=\lambda_B(l_i)$，故 $l_{n+1}$ 等于任一既有线长时最易失稳 `[pdf:p8 Sec. III-C]` `[pdf:p9 Fig. 15]`。
4. **增稳措施**：参与因子显示中频模态由电流环状态（$I_d^*, I_d, \gamma_d$）主导 `[pdf:p9 Fig. 13]`，据此提出：（i）拉大新增线与既有各线的长度差；（ii）增大电流环比例系数 $k_{pi}$ `[pdf:p9 Sec. III-D]`。

### 1.3 精确边界条件
- **已验证范围**：两机中频特征值扫参（$l_A = 10\text{ km}$，$l_B = 0\text{–}34\text{ km}$ 步长 $2\text{ km}$，理想电网及 $\text{SCR} = 9, 5$；$k_{pi} = 0.026\text{–}0.054$ 步长 $0.002$） `[pdf:p6 Fig. 9–Fig. 10]` `[pdf:p9 Fig. 14]`；两机 3 算例与五机 2 算例在 $\text{SCR} = 5, 9$ 下的时域非线性仿真及 $k_{pi} = 0.035$ 增稳仿真 `[pdf:p9–p11 Sec. IV]`。
- **显式前置条件**：逆变器均采用 VOC 且单位功率因数运行（$i_q^* = 0$），直流侧为 CPS，电网为戴维南等值 `[pdf:p2–p3 Sec. II-A]` `[pdf:p11 Appendix]`；普遍阻尼规律推导假定各机电路与控制参数相同（仅线长不同），且依赖开环子系统 B 轨迹近乎平行虚轴的前提 `[pdf:p5 Sec. III-A]` `[pdf:p7–p8 Eq. (23)–(35)]`；两机聚合模型仅在原机组/新增机组各自特性相近时成立 `[pdf:p3 Sec. II-A]`。
- **本文未涵盖或未报告**：未报告仿真软件、仿真步长、开关级或平均化模型口径、PWM 载波频率及稳态直流电压 $U_{dc0}$ 数值；无 HIL 或硬件实物实验；未给出构网型控制、$LCL$ 滤波或逆变器本体参数异构算例。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式（按页图补全文本层缺失的 $\Delta$ 符号）
- **闭环互联传递函数** `[pdf:p3–p4 Eq. (1)–(7)]`：$\Delta i_{gxy}=\Delta i_{xy1}+\Delta i_{xy2}$，$\Delta v_{pxy}-\Delta v_{gxy}=Z_g(s)\Delta i_{gxy}$，$Y_i(s)=\Delta i_{xyi}/\Delta v_{pxy}$；$G_A(s)=[I-Z_g(s)Y_1(s)]^{-1}Z_g(s)$，$G_B(s)=Y_2(s)$；闭环 $G(s)=\Delta i_{xy2}/\Delta v_{gxy}=Y_2(s)(I-Z_gY_1-Z_gY_2)^{-1}$。
- **单机导纳展开** `[pdf:p11–p12 Eq. (A.1)–(A.12)]`：联立电压环 $G_{iv}, G_i$、电流环 $G_{ir}=(k_{pi}s+k_{ii})/(L_fs^2+k_{pi}s+k_{ii})$、$dq\to xy$ 变换及 PLL $G_{pll}$，得 $H(s)=(K+T_vG_{pll})[KG_{ir}(I-G_{ir}G_i)^{-1}G_{iv}+T_iG_{pll}]^{-1}$ 与 $Y_i(s)=[H_i(s)-Z_{\text{line}i}(s)]^{-1}$。
- **灵敏度与阻尼上界** `[pdf:p7–p8 Eq. (19), (30), (35)]`：$\partial\lambda_B/\partial l_B|_{l_0}=2\,\partial\hat{\lambda}_B/\partial l_B|_{l_0}$；两机 $\hat{x}_B(l_1,l_2)\le\max\{x_B(l_1),x_B(l_2)\}$，$n+1$ 机 $\hat{x}_B(l_1,\dots,l_{n+1})\le x_B(l_i)$（$l_{n+1}=l_i$ 取等）。
- **原稿微差注记**：`[pdf:p12 Eq. (A.8)]` 印作 $G_{pll}(s)=[0, k_{pt}s+k_{it}/s^2]$（前式 Eq. (A.7) 为 $\Delta\omega=(k_{pt}+k_{it}/s)\Delta v_{fq}$ 且 $\Delta\omega=s\Delta\theta$）；`[pdf:p12 Eq. (A.11)–(A.12)]` 阻抗记号由 $Z_{lTi}$ 变为 $Z_{\text{line}i}$；`[pdf:p6 Fig. 11]` 框图内导纳标为 $R_1(s), R_2(s)$。

### 2.2 仿真基准配置与原稿口径微差
- **基准参数** `[pdf:p5 Table II]` `[pdf:p5 Sec. III-A]`：单机额定功率 1.5 MW；升压变 690 V 至 10.5 kV（0.045 p.u.）；电缆 $0.46+j0.4\;\Omega/\text{km}$；电网 10.5 kV，$X_g/R_g=10$。Table II（嵌入图已核）：$L_f=0.2\text{ mH}$，$C=11.75\times 10^3\,\mu\text{F}$，$k_{pv}=3, k_{iv}=20, k_{pi}=0.026, k_{ii}=20, k_{pt}=0.05, k_{it}=0.9$。
- **扰动与口径微差** `[pdf:p9–p11 Sec. IV]`：两机算例在 6.0 s 将 $P_{in1}$ 降 5%。五机算例 `[pdf:p10 Sec. IV-B]` 正文称 $P_{in4}$ 降 5% 且误引参数表为 Table I（实为 Table II），而 `[pdf:p10 Fig. 18]`、`[pdf:p11 Fig. 19]` 图注及 `[pdf:p11]` 增稳段正文均标 $P_{in4}$ 降 10%（稳态由 1.5 MW 降至约 1.35 MW）。

### 2.3 核心量化结果表

| 算例与工况 | 集电线长（km） | SCR | 关键参数 | 观测结果 / 调节时间（原文报告） | 来源页码 |
|---|---|---|---|---|---|
| 建模法对比 | — | — | — | 状态空间 [13] 与阻抗法 [9] 对异参多机仅支持试错、无机理结论；闭环互联法两者兼备 | `[pdf:p2 Table I]` |
| 两机 I/II/III | 10,1 / 10,34 / 10,10 | 5 | $k_{pi}=0.026$ | 均稳定；System III（等长）调节时间最长、阻尼最弱（未报秒数） | `[pdf:p9 Table III]` `[pdf:p10 Fig. 16]` |
| 两机 I / II / III | 10,1 / 10,34 / 10,10 | 9 | $k_{pi}=0.026$ | 调节时间依次约 1 s / 3 s（含微纹波）/ 约 35 s（弱阻尼） | `[pdf:p9 Sec. IV-A]` `[pdf:p10 Fig. 17]` |
| 五机 IV / V | 1,3,5,10,10 vs 1,3,5,10,34 | 5 | $k_{pi}=0.026$ | 均稳定；System IV（$l_5=l_4$）调节时间长于全异长的 System V | `[pdf:p10 Table IV]` `[pdf:p10 Fig. 18]` |
| 五机 IV / V | 1,3,5,10,10 vs 1,3,5,10,34 | 9 | $k_{pi}=0.026$ | System IV 失稳（发散等幅振荡，$\text{Re}(\hat{\lambda}_{\text{IV}})>0$）；System V 稳定 | `[pdf:p11 Sec. IV-B]` `[pdf:p11 Fig. 19]` |
| 五机 IV 增稳 | 1,3,5,10,10 | 9 | $\#4,\#5$ $k_{pi}=0.035$ | 由失稳转为稳定，验证增大 $k_{pi}$ 的增稳效果 | `[pdf:p11 Sec. IV-B]` `[pdf:p11 Fig. 20]` |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 展示内容摘要 | 建议直看源页场景 |
|---|---|---|---|
| `[pdf:p1]` | 题名、摘要、Nomenclature、Sec. I 起 | 真实题名、5 作者、湖南大学、卷期页码及符号表 | 核对符号定义与出版日期 |
| `[pdf:p2]` | Table I、Sec. I 续、Sec. II-A 起 | **Table I**（嵌入图，文本层缺失）建模对比；引言综述 | 复核 Table I 原表措辞 |
| `[pdf:p3]` | Fig. 1–Fig. 3、Sec. II-A–B、Eq. (1) | 微电网扩容拓扑、VOC 框图、子系统 A/B 划分与 Eq. (1) | 核对一次接线与切分边界 |
| `[pdf:p4]` | Fig. 4–Fig. 8、Sec. II-B、Eq. (2)–(7) | 闭环互联框图、开环子系统电路、特征值映射与 Eq. (2)–(7) | 复核传递函数（文本层缺 $\Delta$） |
| `[pdf:p5]` | Table II、Sec. II-C、Eq. (8)–(9)、Sec. III-A | **Table II**（嵌入图，文本层缺失）逆变器参数；6 步流程；风场参数 | 获取全部基准参数原值 |
| `[pdf:p6]` | Fig. 9–Fig. 11、Sec. III-A–B | 全频段与中频特征值轨迹（理想电网/SCR=9/5）及解耦框图 | 直看 $l_B=l_A=10$ km 折返重合 |
| `[pdf:p7]` | Sec. III-B 续、Eq. (10)–(29) | 两机复灵敏度二倍关系与实部不等式完整证明 | 核对 Eq. (10)–(29)（缺 $\Delta$） |
| `[pdf:p8]` | Fig. 12、Eq. (30)–(35)、Sec. III-C–D | 多机开环子系统电路与 $n+1$ 机实部上界推广判据 | 复核多机推广前提与 Eq. (35) |
| `[pdf:p9]` | Fig. 13–Fig. 15、Table III、Sec. III-D、IV-A | 参与因子、$k_{pi}$ 根轨迹、环流图与 **Table III**（嵌入图） | 核对电流环主导与 $k_{pi}=0.03$ 点 |
| `[pdf:p10]` | Fig. 16–Fig. 18、Table IV、Sec. IV-A–B | 两机 SCR=5/9 响应、**Table IV**（嵌入图）与五机 SCR=5 响应 | 核对阻尼对比与 5%/10% 微差 |
| `[pdf:p11]` | Fig. 19–Fig. 20、Eq. (36)–(37)、Sec. V、Appendix | 五机 SCR=9 失稳/稳定与 $k_{pi}=0.035$ 增稳波形、结论及 Eq. (A.1)–(A.2) | 核对失稳局部放大与增稳波形 |
| `[pdf:p12]` | Appendix 续、Eq. (A.3)–(A.12)、Refs [1]–[19] | 单机导纳 $Y_i(s)$ 完整推导与参考文献 [1]–[19] | 核对 Eq. (A.8)/(A.11)–(A.12) 记号 |
| `[pdf:p13]` | References [20]–[24]、作者简介 | 参考文献 [20]–[24] 与 5 位作者履历 | 追溯风场布局与聚合引文 |
