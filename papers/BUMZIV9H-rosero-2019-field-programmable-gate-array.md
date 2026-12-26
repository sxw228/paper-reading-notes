# Field Programmable Gate Array Applications—A Scientometric Review

**作者**：Juan Ruiz-Rosero, Gustavo Ramirez-Gonzalez, Rahul Khanna
**出处**：Computation (MDPI), 2019, 7, 63 (Article)
**年份**：2019
**DOI**：10.3390/computation7040063
**Zotero key**：BUMZIV9H

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
1992–2018 年 FPGA 文献已逾七万篇，但既有综述与专著多局限于单一细分领域且未覆盖图像处理与机器学习全景，人工综述难以完整覆盖 [pdf:p1–p2 Sec. 1]、[pdf:p4 Sec. 2.2]。本文经科学计量识别排名前 150 的 FPGA 应用与实现主题，分析其演化趋势与关键词共现 [pdf:p1–p2]、[pdf:p22 Sec. 15]。

### 方法机制
1. **双库检索与去重**：2019 年 3 月 19 日从 WoS 与 Scopus 按 `"Field-programmable gate array*" OR "Field programmable gate array*" OR "FPGA*"` 执行主题检索（含标题、摘要、作者关键词与 KeyWords Plus）[pdf:p2 Sec. 2.1]。经 ScientoPy 仅保留 conference papers、articles、reviews、proceedings papers 与 articles in press 五类文献，按 DOI 或标题加第一作者姓氏去重，双库重复时优先保留 WoS [pdf:p2–p3 Sec. 2.1]。
2. **关键词归类与绘图**：从去重后 77,384 篇文献提取前 5,000 高频作者关键词，归并缩写、单复数及连字符变体，划为 11 主类 5 子类共 150 项 [pdf:p2 Fig. 1]、[pdf:p4 Sec. 2.2]、[pdf:p22 Sec. 15]。十项以内绘参数演化图（累计曲线加 ADY 与 PDLY 散点），十项以上绘趋势柱图（总发文量及近三年占比）；正文按相关性、高被引与最新性共引 1,675 篇文献 [pdf:p4 Sec. 2.2]、[pdf:p24–p111]。
3. **共现映射**：将 ScientoPy 输出（Scopus 格式）导入 VOSviewer，经同义合并并滤除前 100 非应用实现关键词后，按总连接强度取前 35 关键词绘 5 聚类网络（红：实时；蓝：高可靠容错；绿：安全加密；紫：低功耗；黄：信号处理）[pdf:p21–p22 Sec. 14]。

### 精确边界条件
- **已验证范围**：1992–2018 年 WoS 与 Scopus 五类去重文献 77,384 篇，覆盖 150 项头部主题与 35 节点共现网 [pdf:p1–p4]、[pdf:p21–p22]。
- **显式前置条件**：限定双库与五类文献；统计依赖作者关键词及人工合并；ADY 与 PDLY 固定采用 2016–2018 年三年窗口 [pdf:p2–p4 Sec. 2]。
- **未涵盖或未报告**：仅限两学术库，未含商业与工业界趋势（如 Google Analytics）[pdf:p24 Sec. 15]；未报告 ScientoPy 与 VOSviewer 版本号、完整同义表及滤除的 100 词清单 [pdf:p4 Sec. 2.2]、[pdf:p21 Sec. 14]；未开展硬件资源、频率、延迟或功耗横向评测，亦无 150 项完整数值表 [pdf:p5–p21]。

## 2. 关键公式、实验配置与核心量化表

### 核心指标与算式
- **ADY**：$\mathrm{ADY}=N_{2016\text{–}2018}/3$，衡量 2016–2018 年年均发文量（绝对增长）[pdf:p4 Sec. 2.2]。
- **PDLY**：$\mathrm{PDLY}=(N_{2016\text{–}2018}/N_{\text{total}})\times 100\%$，衡量近三年发文占总发文比例（相对增速）[pdf:p4 Sec. 2.2]。
- **未压缩视频速率例（压缩动机）**：12 MP 24-bit 图像需 36 MB；1920×1080、24-bit、60 fps 视频需 $(24\div 8)\times 1920\times 1080\times 60 = 355.957\ \text{MB}\cdot\text{s}^{-1}$（正文约记 356 MB 每秒或 1.22 TB 每小时）[pdf:p15 Sec. 9]。

### 数据集预处理统计（Table 1 与 Fig. 2）
| 项（Table 1） | 数量 | 占比 | 项（Table 1） | 数量 | 占比 |
| --- | ---: | ---: | --- | ---: | ---: |
| Loaded papers | 127,597 | — | Duplicated found | 46,592 | 37.6% |
| Omitted by type | 3,621 | 2.8% | Removed WoS dupl. | 836 | 1.6% |
| After omitted rem. | 123,976 | — | Removed Scopus dupl. | 45,756 | 62.7% |
| Loaded WoS | 51,010 | 41.1% | Total after rem. dupl. | 77,384 | — |
| Loaded Scopus | 72,966 | 58.9% | Kept WoS；Scopus | 50,174；27,210 | 64.8%；35.2% |

数据源自 [pdf:p3 Table 1]；Fig. 2 柱端将 WoS 与 Scopus 去重比四舍五入标为 2% 与 63% [pdf:p3 Fig. 2]。

### 15 类 150 项主题核心量化表（仅录原文明确数值，无估读）
| 类别与图号 | 项数 | 头部主题与明确数值 | 最高 PDLY 或 ADY 亮点 |
| --- | ---: | --- | --- |
| Sec. 3 数字控制 [pdf:p5 Fig. 3] | 6 | Fuzzy、PID、MPC 居前（精确篇数未单列） | MPC 最高 ADY；Sensorless 最高 PDLY |
| Sec. 4.1 并行接口 [pdf:p6–p7 Fig. 4] | 10 | CCD、CMOS 居前；PCI 1996–2016；SDRAM 至 HBM | DDR4（2016 起）与 HBM（2017 起）PDLY 均 100% |
| Sec. 4.2 串行接口 [pdf:p7–p8 Fig. 5] | 10 | Ethernet、MIMO、USB、PCIE、RFID 至 SATA | MIMO 最高 ADY |
| Sec. 5 网络 [pdf:p8–p9 Fig. 6] | 11 | Routing（1994 起）、SDR、NoC、LTE（2010 起）、5G（2014 起） | 5G 最高 PDLY；WiMAX 最低 ADY |
| Sec. 6 安全 [pdf:p9–p10 Fig. 7] | 14 | Fault tolerance 近 400 篇（30%）；SCA 39%、Fault inj. 37%、TMR 36% | PUF 最高 PDLY（62%） |
| Sec. 6 密码 [pdf:p10–p11 Fig. 8] | 9 | AES 510 篇居首；ECC、RSA、DES、SHA-3（2009 起）、S-Box | ECC 的 ADY 居次（27 篇每年） |
| Sec. 7 机器学习 [pdf:p11–p12 Fig. 9] | 5 | Neural network 居首；GA、SVM（2002 起）、SNN、AdaBoost（2005 起） | SNN 最高 PDLY（见下微差） |
| Sec. 8 DSP [pdf:p12–p13 Fig. 10] | 9 | FFT 近 677 篇（25%）；TDC 32%、DWT 24%、DCT 22%、Jitter 19% | THD 最高 PDLY（图 42%，文 43%） |
| Sec. 8 滤波器 [pdf:p13–p14 Fig. 11] | 7 | FIR、Kalman、Median、LMS、CIC、IIR、Matched（精确值未单列） | FIR 与 Kalman 累计与 ADY 领先 |
| Sec. 9 图像视频 [pdf:p14–p15 Fig. 12] | 10 | Stereo vision 161 篇（29%）；Face 25%、Watermarking 27%、Optical flow 16% | Edge 与 Object detection 并列最高（32%） |
| Sec. 9 压缩标准 [pdf:p15–p16 Fig. 13] | 6 | H.264（2003 起）最多；JPEG 与 MPEG-2 1996 起；MPEG-4 ADY 0.3 篇每年 | H.265（2012 起）最高 ADY 与 PDLY（文 50%） |
| Sec. 10 大数据 [pdf:p16–p17 Fig. 14] | 6 | MapReduce、Hadoop、Spark、Flink、Mesos、Phoenix | Spark 具 100% PDLY |
| Sec. 11 算法 [pdf:p17–p18 Fig. 15] | 9 | CORDIC、Floating Point、DA、Smith-Waterman 至 Montgomery | CORDIC 累计与 ADY 居首 |
| Sec. 12 其他实现 [pdf:p18–p19 Fig. 16] | 14 | PWM 居首（31%）；FSM 23%、PLL 27%、SVPWM 28%、Systolic 12% | Ring oscillator 最高 PDLY（52%） |
| Sec. 13 其他应用 [pdf:p19–p21 Fig. 17] | 24 | Simulation 居首（26%，含电力电子等 20 子向）；Low power 23%、Inverter 24%、UWB 6% | IoT 最高 PDLY（85%），HIL 居次（44%） |

### 原稿口径微差注记（中性并列）
① Table 1 表注称 WoS、Scopus 载入比与重复比以 127,597 为基数，但 41.1%、58.9%、37.6% 实以 123,976 为分母 [pdf:p3 Table 1]；② 正文称 SNN 的 PDLY 为 51%，而 Fig. 9 右图横轴止于 40% 且其点位在 30%–40% [pdf:p12 Fig. 9]；③ 正文称 THD 的 PDLY 为 43%，Fig. 10 标 42% [pdf:p13 Fig. 10]；④ p17 称 Fig. 15 含前 10 算法，p18 实绘 9 项（全篇 15 图恰合 150 项）[pdf:p17–p18 Fig. 15]；⑤ Fig. 1 的 6、8、9 子分支缺子节名，p4 枚举 11 类漏 Big Data，p8 首段将 SDR 调制应用误写为 SDN，Fig. 12 图注误含 compressing [pdf:p2 Fig. 1]、[pdf:p4]、[pdf:p8]、[pdf:p14–p15]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产定位 | 核心内容与建议直看场景 |
| --- | --- | --- |
| 1 | 标题、Abstract、Sec. 1 [pdf:p1] | 题录、单位、收发日期与综述背景；核元数据 |
| 2 | Fig. 1、Sec. 2.1 [pdf:p2] | 结构树（6、8、9 子项缺字）与检索式；核分类与检索词 |
| 3 | Fig. 2、Table 1 [pdf:p3] | 双库去重柱图与预处理表；核 77,384 样本与分母微差 |
| 4 | Sec. 2.2、Sec. 3 始 [pdf:p4] | ScientoPy 规则及 ADY、PDLY 定义；复核指标口径 |
| 5 | Fig. 3、Sec. 3 [pdf:p5] | 数字控制 6 项演化散点图；查 MPC、PID、电机引文 |
| 6 | Sec. 4.1、Fig. 4 [pdf:p6] | 并行接口 10 项图（CCD、PCI、DDR）；查内存接口演进 |
| 7 | Sec. 4.2、Fig. 5 [pdf:p7] | DDR4、HBM 100% PDLY；串行接口 10 项图（MIMO、PCIe） |
| 8 | Sec. 5、Fig. 6 [pdf:p8] | 网络 11 项图（SDR、NoC、5G）；核首段 SDR 与 SDN 笔误 |
| 9 | Sec. 5–6 [pdf:p9] | LTE、SDN、5G 及安全 Fault tolerance、SCA、PUF 说明 |
| 10 | Fig. 7、Cryptography [pdf:p10] | 安全 14 项柱图（精确 PDLY）；密码 AES 510 篇与 ECC |
| 11 | Fig. 8、Sec. 7 始 [pdf:p11] | 密码 9 项对数图（含 SHA-3 2009 起步）；机器学习 NN 与 GA |
| 12 | Fig. 9、Sec. 7–8 [pdf:p12] | 机器学习 5 项图与 DSP 开头；核 SNN 51% 与坐标轴微差 |
| 13 | Fig. 10、Digital Filters [pdf:p13] | DSP 9 项柱图与 FIR、Kalman；核 THD 42% 与 43% 微差 |
| 14 | Fig. 11、Sec. 9 始 [pdf:p14] | 滤波器 7 项对数图；Stereo、Face、Edge 视觉应用 |
| 15 | Fig. 12、Compression [pdf:p15] | 视觉 10 项柱图；355.957 MB 每秒码率算式与 H.264 |
| 16 | Fig. 13、Sec. 10 始 [pdf:p16] | 压缩 6 项演化图（H.265 崛起）；大数据 MapReduce、Hadoop |
| 17 | Fig. 14、Sec. 11 始 [pdf:p17] | 大数据 6 项图（Spark 100%）；CORDIC 等算法引文 |
| 18 | Fig. 15、Sec. 12、Fig. 16 [pdf:p18] | 算法 9 项图；其他实现 14 项柱图（PWM、Ring oscillator） |
| 19 | Sec. 12–13、Fig. 17 [pdf:p19] | PLL、SVPWM 说明；其他应用 24 项柱图（IoT 85%、HIL 44%） |
| 20 | Sec. 13 续 [pdf:p20] | Simulation 20 子向（电力电子、配电网等）、Low power、Robotics |
| 21 | Sec. 13–14 [pdf:p21] | Modeling 14 子向、IoT、HIL 引文与 VOSviewer 映射配置 |
| 22 | Fig. 18、Sec. 15 始 [pdf:p22] | 35 节点 5 聚类共现网络图（红蓝绿紫黄）与讨论开头 |
| 23 | Sec. 15 续 [pdf:p23] | 跨类别综合讨论与代表应用脉络汇总 |
| 24 | Sec. 15 结、Refs [1]–[9] [pdf:p24] | 双库局限性、未来方向、作者贡献、资助及前 9 条引文 |
| 25–111 | Refs [10]–[1675] [pdf:p25–p111] | 其余 1,666 条参考文献与尾页 CC BY 声明（无附录）；溯源引文 |
