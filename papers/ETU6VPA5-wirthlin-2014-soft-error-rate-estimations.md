# Soft error rate estimations of the Kintex-7 FPGA within the ATLAS Liquid Argon (LAr) Calorimeter

**作者**：M.J. Wirthlin, H. Takai, A. Harding
**出处**：Journal of Instrumentation (JINST), Vol. 9, C01025（TWEPP 2013 会议论文集）
**年份**：2014
**DOI**：10.1088/1748-0221/9/01/c01025
**Zotero key**：ETU6VPA5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：评估 28 nm SRAM FPGA（Xilinx Kintex-7 7K325T）用于 CERN ATLAS 液氩量能器（LAr）前端电子学（拟替代定制 ASIC 负责光链路路由、ADC 监测与前端信号处理）的可行性，测算 CRAM/BRAM 静态 SEU 截面、MBU 分布及 LAr 软错误率 [pdf:p2–p3 Sec. 1]。
- **方法机制**：
  1. **静态辐照回读**：Kintex 705 板置束流远程监控，单轮经 JTAG 加载 DUT 位流、定量辐照、JTAG 静态回读并重配置或重上电 [pdf:p5 Sec. 2.1]。DUT 含 LED 计数器与全部 445 个 BRAM 原语；回读位流分 CRAM/BRAM 比对黄金位流，累加有效轮次事件与注量算静态截面 [pdf:p5 Sec. 2.1]。
  2. **帧交织 MBU**：CRAM 按 101×32 bit（3232 bits）分帧，含 32-bit ECC 字；FrameECC 可修帧内单错、检帧内多错 [pdf:p6 Sec. 2.3]。因相邻位跨帧交织 [pdf:p6–p7 Fig. 2]，宽谱中子 MBU 分帧内（评 FrameECC 覆盖率）与跨帧（表征物理受扰位数）统计 [pdf:p6–p7 Sec. 2.3]。
  3. **LAr 外推**：以 Weibull 函数近似强子响应 $w(E)$，借 LANSCE 下 Timepix 硅探测器快中子截面（假定 230 keV 簇触发 SEU）拟合参数，由 LANSCE-WNR 能谱反推 $\sigma_0$，再与 ATLAS 仿真能谱积分；并以 LANSCE-WNR 截面乘 >20 MeV 通量作 Simple 对照，换算至 7 款器件翻转率 [pdf:p8–p9 Sec. 3]。
- **精确边界条件**：
  - **已验证范围**：7K325T 在 4 组束流的静态截面 [pdf:p6 Table 1]；宽谱中子 CRAM 帧内/跨帧 MBU 分布 [pdf:p7 Table 2]；7 款型号 LAr 翻转率外推 [pdf:p9 Table 4]。
  - **显式前置条件**：① 外推仅用 LANSCE-WNR 中子数据，未用偏高 2.2× 的 CERN H4 数据 [pdf:p6 Sec. 2.2]、[pdf:p8 Sec. 3]；② 假定 Timepix 230 keV 簇等效 Kintex-7 SEU 阈值 [pdf:p8 Sec. 3]；③ 通量按 10 h 积分 2 fb（5.56E-5 fb/s）算，单比特率精度标 50% [pdf:p8 Sec. 3]；④ LAr 部署须配主动刷新、TMR 及 BRAM ECC [pdf:p9 Sec. 3]。
  - **本文未涵盖或未报告**：① 总计划 4 项中的 SEFI 机理与 SEE 缓解验证留待后续发表 [pdf:p4 Sec. 2]；② 2013.09 Texas A&M 重离子（氮、氙、氩）与 LANSCE 复测（刷新器、MGT、TMR）数据未报 [pdf:p5 Sec. 2.1]、[pdf:p10 Sec. 4]；③ TID 与 MGT 实测列为后续工作 [pdf:p10 Sec. 4]；④ 各轮注量 Φ、事件数、动态截面、TSL 中子 BRAM（N/A）及 H4 偏高 2.2× 确切原因均未报告 [pdf:p5–p6 Sec. 2.1–2.2]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：静态截面 $\sigma=N_{\text{events}}/(\Phi N_{\text{elements}})$，$N_{\text{CRAM}}=67,930,000$、$N_{\text{BRAM}}=16,404,480$ [pdf:p5 Eq. (2.1)]；积分截面与速率 $\sigma_{\text{SEU}}=\sigma_0\frac{\int_{E_0}^{\infty}w(E)\frac{dn}{dE}dE}{\int_{E_0}^{\infty}\frac{dn}{dE}dE}$、$\sigma_{\text{SEU}}=\sigma_0\int_{E_0}^{\infty}w(E)\frac{dn}{dE}dE$（$dn/dE$ 单位 neutrons·cm⁻²s⁻¹，$E$ 单位 MeV）[pdf:p8 Eq. (3.1)–(3.2)]；Weibull $w(E)=1-\exp(((E-E_0)/W)^{-\alpha})$，$E_0=0.5\pm0.4$、$W=63.6\pm4.6$、$\alpha=0.986\pm0.038$ [pdf:p8 Eq. (3.3)]。
- **配置**：7K325T（840 DSP、>300k 逻辑单元、445 BRAM/16.4 Mb、16×12.5 Gb/s 收发器）[pdf:p3 Sec. 1]，Kintex 705 板 JTAG 回读 [pdf:p4 Fig. 1]、[pdf:p5 Sec. 2.1]。2012.10–2013.09 测 LANSCE、CERN H4IRRAD（最接近 LAr）、TSL PAULA/ANITA、Texas A&M 重离子及 LANSCE 复测（后两项未报），以 Xilinx [6] 对照 [pdf:p4–p6 Sec. 2.1–2.2]。

**表 1：静态截面（cm²/bit）** [pdf:p6 Table 1]

|设施/束流|CRAM|BRAM|
|---|---|---|
|LANSCE (WS Neutron)|6.89E-15|6.15E-15|
|CERN H4 (HE Hadron)|1.50E-14|1.40E-14|
|TSL (180 MeV Proton)|8.29E-15|8.19E-15|
|TSL (WS Neutron)|6.55E-15|N/A|
|LANSCE (Xilinx) [6]|6.99E-15|6.32E-15|

> 中子源吻合；BRAM 平均低 7%；180 MeV 质子高 ~20%；H4 高 2.2×（推测涉高能粒子、剂量标定、热中子等）[pdf:p6 Sec. 2.2]。

**表 2：宽谱中子 CRAM MBU 占比** [pdf:p7 Table 2]

|口径|1|2|3|4|5|6+|
|---|---|---|---|---|---|---|
|Intra-Frame|90.1%|7.5%|1.4%|0.60%|0.26%|0.16%|
|Inter-Frame|65.0%|26.8%|2.9%|3.5%|0.61%|1.3%|

> 帧内 90.1% FrameECC 可修，9.9% 需外部刷新；跨帧 35.0% 多位（6+ 位 1.3%），4 位 > 3 位（脚注 1 归因专有版图）[pdf:p7 Sec. 2.3]。

**表 3：LAr 单比特率（每 bit·fb⁻¹ 及 upsets/bit/s）** [pdf:p8 Sec. 3]、[pdf:p9 Table 3]

|区|σ₀（原表 cm⁻²）|Timepix|Simple|每秒率（精度 50%）|
|---|---|---|---|---|
|CRAM|7.13E-15|1.87E-6|1.96E-6|1.1E-10|
|BRAM|7.13E-15|1.67E-6|1.75E-6|9.06E-11|

**表 4：Kintex-7 器件级翻转率（upsets/device/s）** [pdf:p9 Table 4]

|指标|7K70|7K160|7K325|7K355|7K410|7K420|7K480|
|---|---|---|---|---|---|---|---|
|#CRAM|1.7E+7|3.7E+7|6.8E+7|7.7E+7|8.7E+7|1.0E+8|1.0E+8|
|#BRAM|5.0E+6|1.2E+7|1.6E+7|2.6E+7|2.9E+7|3.1E+7|3.5E+7|
|CRAM|1.72E-3|3.75E-3|6.85E-3|7.77E-3|8.83E-3|1.04E-2|1.04E-2|
|BRAM|4.51E-4|1.08E-3|1.49E-3|2.39E-3|2.65E-3|2.79E-3|3.19E-3|

- **间隔与原稿注记**：7K325 每 150 s 1 次 CRAM、每 670 s 1 次 BRAM 翻转 [pdf:p9 Sec. 3]。原稿微差：① Eq. (3.2) 算速率而左端印 $\sigma_{\text{SEU}}$，Eq. (3.3) 原页印 $1-\exp(((E-E_0)/W)^{-\alpha})$ [pdf:p8]；② Table 3 表头印 `σ0 (cm^-2)` 且两行均印 7.13E-15，正文称 first column 误差 45%、second column 误差 35% [pdf:p8–p9]；③ 7K325 CRAM 率摘要与 Table 4 为 6.85E-3，Sec. 3 正文为 6.84E-3 [pdf:p2]、[pdf:p9]；④ 正文写 `2 fb in 10 hours (5.56E-5 fb/s)`，Table 3 标题写 `per fb^-1` [pdf:p8–p9]。

## 3. 视觉与证据地图（逐页回查索引）

|页码|资产定位|核心内容|直看场景|
|---|---|---|---|
|[pdf:p1]|IOP 封面页|期刊名、Open Access、原题与 `2014 JINST 9 C01025`|核对封面引文|
|[pdf:p2]|论文首页|作者单位、TWEPP 2013、日期、摘要、DOI|核对元数据摘要|
|[pdf:p3]|p.1；Sec. 1|目录；7K325T 规格；LAr 前端背景|查规格与动机|
|[pdf:p4]|p.2；Fig. 1，Sec. 2–2.1|LANSCE 实拍；4 目标与仅报 (1)(2) 边界|看现场与边界|
|[pdf:p5]|p.3；Sec. 2.1，Eq. (2.1)|重离子复测；4 步流程；DUT；Eq. (2.1)|核对公式 DUT|
|[pdf:p6]|p.4；Table 1，Sec. 2.2–2.3|Table 1（5 组截面）；规律；FrameECC|查截面与 ECC|
|[pdf:p7]|p.5；Fig. 2，Table 2|交织位彩图；MBU 占比表与脚注 1|看交织与 MBU|
|[pdf:p8]|p.6；Sec. 3，Eq. (3.1)–(3.3)|Eq. (3.1)–(3.3)；Timepix 参数；单比特率|核对公式原貌|
|[pdf:p9]|p.7；Table 3–4，Sec. 3–4|Table 3–4；150 s 与 670 s；缓解建议|查表与口径差|
|[pdf:p10]|p.8；Sec. 4，Ref. [1]–[12]|后续项（scrubber、TMR、SEFI、TID、MGT）；文献|查后续与引文|
