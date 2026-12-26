# Data-driven load profiles and the dynamics of residential electricity consumption

**作者**：Mehrnaz Anvari, Elisavet Proedrou, Benjamin Schäfer, Christian Beck, Holger Kantz, Marc Timme
**出处**：Nature Communications, 13:4593
**年份**：2022
**DOI**：10.1038/s41467-022-31942-9
**Zotero key**：H4NQVH66
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：欧盟居民用电占 29%，电气化与屋顶光伏（PV）渗透使配/微网亟需秒级负荷模型 [pdf:p2]。德奥现行 H0 SLP（1999 发布）90% 基于 1970s 及以前 1 h 记录、仅 10% 为 15 min，且假设 332 户聚合，难以刻画现代电器、PV 负净负荷及中小户群（12–30 户）趋势偏差与秒级尖峰 [pdf:p2–p3 Fig. 1]、[pdf:p9]。既有自上而下、自下而上（依赖在室人数、家电与马尔可夫链）及混合（SAE）高分辨率模型均需大量微观参数 [pdf:p2–p3]、[pdf:p8]。同时率表明 30 户与 70 户在午/晚餐时段同步用电，尖峰不被聚合消除 [pdf:p4 Fig. 2]。

**两阶段解耦机制（DLP = ALP + SFP）**：仅输入功率序列，拆为周趋势（ALP）与随机波动（SFP）[pdf:p2]、[pdf:p5 Eq. (1)]。
- **趋势（ALP，EMD）**：取无缺失连续 4 周均值（称 4 周为平滑噪声且不抹除日内尖峰上限）[pdf:p5]、[pdf:p10 Eq. (6)]；经三次样条包络迭代的经验模态分解（EMD）无损拆出 IMF 与单调余项，累加最低频 $N$ 模态得区分各工作日及周末的 ALP，由验证集最小化 MSE 选 $N_{optimal}$ 防欠/过拟合 [pdf:p4–p6 Fig. 3]、[pdf:p9–p10]。
- **波动（SFP，超统计）**：高频残差右偏重尾，全局密度可用矩估计 $q$-MB 拟合 [pdf:p5–p7 Fig. 4]；按长时尺度 $T\approx 2000$ s 划窗，各窗服从参数慢变局域 Maxwell–Boltzmann（MB）分布（$\sigma_{MB},\mu_{MB}$）[pdf:p6–p7 Fig. 5]。动力学生成用 $J$ 个独立 Ornstein–Uhlenbeck（OU）过程求欧氏范数加 $\mu_{MB}$，$J=3$ 精确导出 MB 且补充材料验最优；短时弛豫 $\tau=1/\gamma\approx 300\text{–}400$ s 与 $T$ 尺度分离（称差约 20 倍）[pdf:p6–p7]。
- **合成（DLP）**：ALP 加 SFP 生成高分辨率负荷，不求逐点复现原轨迹，而是匹配经验分布与高功率重尾 [pdf:p8 Fig. 6]。

**验证边界与未报告项**：正文定量验证集中于 NOVAREF 冬/4 月集；ADRES 用于对比 H0 SLP 与 14 天 DF，OPSD 单户 PV 示冬/夏 1 天 [pdf:p3–p8]。ENERA DF、英国 IDEAL 迁移、跨季节与 MAE 在补充 Notes 2/4/5 [pdf:p3–p5]、[pdf:p8]。ALP 仅作训练周邻近半静态预测，长期预测划出范围；数据采自 COVID-19 前，疫情后变化及工业/国家级拓展留待后续 [pdf:p8–p9]。未报告项：$q$-MB 参数、$(\sigma_{MB},\mu_{MB})$ 跨窗演化规则、DLP 分布距离（KS/KL）、MAE、耗时及 IDEAL/ENERA 误差 [pdf:p5–p8]、[pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- **聚合与同时率** [pdf:p3 Fig. 1a]、[pdf:p4]：$P_{avg}(t)=(1/N)\sum_{i=1}^N P_{h_i}(t)$；$DF=P_{cd}/P_{ncd}\in[0,1]$（15 min 窗与全日各户最大功率和之比）。
- **分解、EMD 与误差** [pdf:p5 Eq. (1)]、[pdf:p9 Eq. (5)]、[pdf:p10 Eqs. (6)–(10)]：$P=P^{(trend)}(t)+P^{(fluc.)}(t)$；$X(t)=\sum_{i=1}^n c_i+r_n$；$E_{mean}(t)=\frac{1}{4}\sum_{i=1}^4 E_i(t)$；$ALP=\sum_{i=1}^N M_{i+s}$（17 模态例取 $N=8,s=9$ 即 10–17 模态）；$MSE=(1/L)\sum_{i=1}^L[P(ALP,t_i)-P(meas.,t_i)]^2$（$L$ 为 7 天 2 s 点数）；$MSE_{fraction}=MSE_{ALP}/MSE_{H0SLP}<1$。
- **超统计 SFP 与局域 MB 密度**（$J=3$，令 $u=P^{(fluc.)}-\mu_{MB}$）[pdf:p6 Eq. (2)]、[pdf:p7 Eqs. (3)–(4)]：
  $$dx_i=-\gamma x_i dt+\epsilon dW_i,\quad P^{(fluc.)}(t)=\sqrt{\sum_{i=1}^J x_i(t)^2}+\mu_{MB},\quad p(P^{(fluc.)})=\frac{1}{\sigma_{MB}^3}\sqrt{\frac{2}{\pi}}u^2\exp\!\left(-\frac{u^2}{2\sigma_{MB}^2}\right)$$
  $\gamma$ 为阻尼、$\epsilon$ 为幅值、$W_i$ 为独立维纳过程、$\sigma_{MB}=\sigma=\epsilon/\sqrt{2\gamma}$（文本漏 Eq. (2) 负号，以页图为准 [pdf:p6 Eq. (2)]）。

| 数据集/基线 | 地区、规模与采样 | 用途、划分与获取 |
|---|---|---|
| NOVAREF | 德 12 户；2013–2016；2 s | 主验证：冬训 4 周（p5 列 01.07–01.21、02.04–02.18；p10 末周印 02.11–04.18）、验 9 周（短数据 1 周可）、测 4 周及 4 月集；OSF CC-BY-4.0 [pdf:p5]、[pdf:p10] |
| ADRES / ENERA | 奥 30 户（09–10，2 s/15 min）/ 德 70 户（19-08–09） | ADRES 对比 H0 SLP 与 14 天 DF；ENERA 引补充 DF；按申请获取 [pdf:p3–p4]、[pdf:p10] |
| OPSD PV / IDEAL | 单户 1 min PV（17 冬/夏 1 天）/ 英（规模未报） | PV 负净负荷示意；IDEAL 见补充 Note 5，爱丁堡/OSF 公开 [pdf:p3]、[pdf:p10] |
| H0 SLP（基线） | 德标 332 户；1999；15 min（对比上采样 2 s） | 基线；BDEW 估偏差 10%–20% [pdf:p2–p3]、[pdf:p8–p9] |

| 指标/参数 | 条件与样本 | 原文/页图精确值 | 证据 |
|---|---|---|---|
| EMD 与 $N_{optimal}$ | NOVAREF 9 周验证 | 17 模态；$N_{optimal}\approx 6\text{–}8$（多数周与 Fig. 3b 为 7）；$5<N<12$ 优于基线 | [pdf:p5–p6 Fig. 3b]、[pdf:p10] |
| 测试全周平均 MSE | NOVAREF（Fig. 3c 顶注） | MSE ALP = 22,738 vs MSE H0SLP = 24,054（功率 W，未印单位） | [pdf:p6 Fig. 3c] |
| 4 月 3 天失配 MSE | NOVAREF 4-15 起（Fig. 6b） | MSE(ALP) = 14,564 vs MSE(H0 SLP) = 35,003 | [pdf:p8 Fig. 6b] |
| 同时率 DF | ADRES 30 户 / ENERA 70 户 | ADRES 达 0.6；ENERA 局部 0.3–0.4，最高 0.6 | [pdf:p4 Fig. 2a] |
| 超统计维数与尺度 | NOVAREF 高频波动 | $J=3$；$T\approx 2000$ s（1000 点）；$\tau=1/\gamma\approx 300\text{–}400$ s（称差 20 倍） | [pdf:p6–p7 Fig. 5] |
| DLP 分布匹配 | NOVAREF 4 月集（Fig. 6c） | H0 SLP 仅覆中低功率，DLP 重尾与实测定性吻合；定量距离未报 | [pdf:p8 Fig. 6c] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产定位 | 核心内容与直看场景 |
|---|---|---|
| [pdf:p1] | 标题、作者、Abstract | 6 作者（前三共一）、10 单位、卷号与摘要；核对署名 |
| [pdf:p2] | Intro；Results 开篇 | 欧盟 29%、H0 SLP 由来、三类模型与框架总览 |
| [pdf:p3] | Fig. 1a–d | NOVAREF/ADRES 2 s 与 15 min 对比 H0 SLP；冬/夏 PV 负负荷 |
| [pdf:p4] | Fig. 2a–c | ADRES 30 户 14 天 DF 热图及第 13 天 06:00/11:30 轨迹 |
| [pdf:p5] | Demand trend；Eq. (1) | 4/9/4 周划分、17 模态、$N_{optimal}\approx 6\text{–}8$ 与分解式 |
| [pdf:p6] | Fig. 3a–c；Eq. (2) | 训/验/测、模态 1/2/17、$N=7$、顶注 22738/24054、OU；必看补提 MSE 与负号 |
| [pdf:p7] | Fig. 4–5；Eqs. (3)–(4) | 趋势/波动分离、全局 PDF（$q$-MB）、$T=2000$ s 窄/宽 MB 与 CDF；必看核重尾 |
| [pdf:p8] | Fig. 6a–c；Discussion | 4 月 3 天轨迹、$|\Delta P|$ 失配（14564/35003）、DLP 重尾、ML 对比；必看补提 MSE |
| [pdf:p9] | Discussion；Methods；Eq. (5) | 低惯量配网、微网（<332 户）、疫情前边界、EMD 四步法与重构式 |
| [pdf:p10] | Methods；Eqs. (6)–(10)；Data/Code | 4 周均值、低频求和、MSE、四套数据与 OSF 代码、收稿/上线日、Refs. 1–24；核日期差 |
| [pdf:p11–p12] | Refs. 25–70；致谢；分工；版权 | 参考文献、基金、分工、审稿与 CC-BY-4.0 |
