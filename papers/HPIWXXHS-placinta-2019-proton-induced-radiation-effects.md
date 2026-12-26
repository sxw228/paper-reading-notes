# Proton-induced radiation effects in the I/O blocks of an SRAM-based FPGA

**作者**：V.M. Placinta, L.N. Cojocariu, C. Ravariu
**出处**：Journal of Instrumentation (JINST), Vol. 14, T10001 (Technical Report)
**年份**：2019
**DOI**：10.1088/1748-0221/14/10/t10001
**Zotero key**：HPIWXXHS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向 CERN LHCb-RICH 升级（亮度 2×10³³ cm⁻²s⁻¹、40 MHz 无触发读出，50 fb⁻¹ 下预期 200 krad (Si) TID 与 1.2×10¹² HEH/cm²），实验量化商用 SRAM 型 KINTEX-7 FPGA 在 35 MeV 质子下 I/O 模块及配置存储器（CRAM）的单粒子效应（SEE）失效截面与影响 [pdf:p2 Abstract] [pdf:p3–p4 Sec. 1]。
- **方法机制**：
  1. **单反相器 I/O 环振（RO）**：在 `XC7K70T-FBG484C6` 的 5/6 Bank（HR+HP）构建 4 路 RO；多级 IOBUF（三态端 T 置 0）经 I/O PAD 串联为延迟链，末级一路送示波器，另一路经单个 LUT 反相器反馈至首级自激振荡，无额外逻辑 [pdf:p4–p5 Sec. 2.2] [pdf:p5 Fig. 2]。固件占约 71% 可用 I/O 与 36688 bit essential bits（总 CRAM 的 0.19%）[pdf:p5 Sec. 2.2]。
  2. **监测与三类失效**：经 5 m 50 Ω 同轴线由示波器与 LabVIEW GUI 连续监测幅值、频率与占空比 [pdf:p4 Sec. 2.1] [pdf:p5 Fig. 1]：① **完全停振**（卡死于 0 V 或 1.5/1.8 V，因 CRAM SEU 置高 T 端、改道连线或破坏反相器）；② **占空比偏移**（仅占空比超 50%±2% 而频幅正常，因 CRAM 翻转或直击毛刺）；③ **频率偏移**（正/负频偏超 10%，因寄生电路或压摆率/驱动/标准改变）[pdf:p7–p8 Sec. 3]。
  3. **SEM IP 取舍与恢复**：加 Xilinx SEM IP 使 essential bits 增至 188458 bit（1%，SEM 占 154474 bit = 0.82%，约 RO 本体的 4 倍更易先失效），故束流关闭 SEM IP，仅实验室注入 SEU 对照；全部停振与频偏经完整重配置恢复 [pdf:p4 Sec. 2.1] [pdf:p6 Sec. 2.2] [pdf:p9–p10 Sec. 3–4]。
- **精确边界**：
  - **已验证**：3 颗无盖减薄 `XC7K70T` 在 35 MeV 质子束（单颗 50 krad (Si)、30 rad/s、约 2.3×10¹¹ p/cm²，总 6.9×10¹¹ p/cm²）下 LVCMOS15/18（12 mA、slow）RO 截面与重配置恢复 [pdf:p4–p8 Sec. 1–3]。
  - **显式前提**：倒装封装顶部由 0.185±0.02 mm 减薄至 ~0.05 mm（为离子束减损）[pdf:p4 Sec. 1]；Eq. (3.1) 假定全部 16 次停振源于 CRAM 翻转 [pdf:p7 Sec. 3]；LHCb-RICH 外推按 3000 颗、7000 h、50 fb⁻¹（512 K 输入、84 K 输出引脚）[pdf:p10 Sec. 4]。
  - **未涵盖/未报告**：未测目标型号 `XC7K160T-FBG676` 或 200 krad / 1.2×10¹² 剂量 [pdf:p3–p4 Sec. 1] [pdf:p6 Sec. 3]；未分 RO 或 HR/HP 单列失效数 [pdf:p8 Table 2]；未测差分 I/O、快压摆、其他驱动、GTX、局部重配置时延及离子/X 射线数据；未单列占空比上界与外推换算式 [pdf:p5 Sec. 2.2] [pdf:p8 Sec. 3] [pdf:p10 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：$N_{\text{crit}} = (\sigma_A \cdot N_{\text{CRAM}})/\sigma_{\text{CRAM}}$ [pdf:p7 Eq. (3.1)]。代入 $\sigma_A=2.22\times 10^{-11}\text{ cm}^2/\text{DUT}$、$N_{\text{CRAM}}=18884576$、全芯片 $\sigma_{\text{CRAM}}\approx 1.5\times 10^{-7}\text{ cm}^2/\text{device}$，得 $N_{\text{crit}}=2790\text{ bits}$（CRAM 的 0.015%、essential bits 的 ~8%）[pdf:p8 Sec. 3]。截面 $\sigma$ 为失效数除以注量，含泊松 68%/95% CL 与 7% 注量误差 [pdf:p7 Sec. 3] [pdf:p8 Table 2]。
- **平台**：于利希 JULIC 35 MeV 质子束（空气引出，封装能损 1.68±0.2 MeV）[pdf:p6 Sec. 3] [pdf:p7 Fig. 4]；3 颗 28 nm HPL HKMG `XC7K70T-FBG484C6`（82000 FF、240 DSP、4.86 Mb BRAM、65600 逻辑单元、8 GTX、最多 300 I/O）[pdf:p4 Sec. 1]；安全区 PC 经 TCP/IP 控示波器（Fig. 3：1.0 V/div、50 Ω、500 ns/div、500 MS/s、RL 2.5k）与 DAQ，5 m 屏蔽线连 DUT [pdf:p5 Fig. 1] [pdf:p6 Fig. 3]。

**表 1：单 FPGA 4 路 RO 参数（LVCMOS15/18、12 mA、slow [pdf:p5–p6 Sec. 2.2] [pdf:p6 Table 1] [pdf:p6 Fig. 3]）**

| RO | Bank | I/O | 电压[V] | Table 1[MHz] | Fig. 3 均值（通道） |
|---|---|---:|---|---:|---|
| RO1 | 13(HR) | 50 | 1.5 | ~4.1 | 4.194 MHz(C2) |
| RO2 | 15&16(HR) | 85 | 1.5&1.8 | ~1.6 | 1.645 MHz(C1) |
| RO3 | 33(HP) | 49 | 1.8 | ~4.1 | 4.143 MHz(C3) |
| RO4 | 34(HP) | 18 | 1.5 | ~11 | 11.241 MHz(C4) |

**表 2：35 MeV 质子 I/O RO 失效截面与外推（[pdf:p2 Abstract] [pdf:p8 Table 2] [pdf:p8–p10 Sec. 3–4]）**

| 类别/样本 | 失效数（68% / 95% CL） | 注量[10¹¹ p/cm²] | σ 68% CL[10⁻¹¹ cm²/DUT] | σ 95% CL[10⁻¹¹ cm²/DUT] |
|---|---|---:|---|---|
| 停振·S1 | 3(+2.9/−1.6)/(+5.8/−2.4) | 2.3 | 1.25(+1.2/−0.7) | 1.25(+2.4/−1) |
| 停振·S2 | 4(+3.2/−1.9)/(+6.3/−2.9) | 2.3 | 1.66(+1.3/−0.8) | 1.66(+2.6/−1.2) |
| 停振·S3 | 9(+4.1/−3)/(+8.1/−4.9) | 2.3 | 3.75(+1.7/−1.2) | 3.75(+3.4/−2) |
| 停振·总计 | 16(+5.1/−4)/(+10/−6.9) | 6.9 | 2.22(+0.7/−0.5) | 2.22(+1.4/−1) |
| 占空比(>±2%) | 0 | 6.9 | 未报告 | 1.53（上界） |
| 频偏(>10%) | 7(+3.8/−3.1)/(+7.5/−4.2) | 见注记 | 0.97(+0.5/−0.4) | 0.97(+1/−0.6) |
| LHCb 外推 | 95% CL 每小时上限 | — | 未报告 | 20 失能 / 1 占空比 / 11 频偏 |

- **原稿微差注记**：① 表 1 合计 202 I/O，正文记 ~71%（p4 仅列最多 300 I/O）[pdf:p4 Sec. 1] [pdf:p6 Table 1]；RO（36688）加 SEM（154474）和 191162，原文含 SEM 合计 188458 [pdf:p5–p6 Sec. 2.2]。② 失效数直除约数 2.3/6.9 得 1.30/1.74/3.91/2.32 及 1.01，原文截面 1.25/1.66/3.75/2.22 及 0.97 对应约 2.4/7.2×10¹¹ 有效注量；p8 报 7 次频偏写单颗 2.3×10¹¹，截面 0.97 按总注量得出 [pdf:p8 Sec. 3] [pdf:p8 Table 2]。③ 图 6 左图辐照前标 T~2.4×10⁻⁷ s（~4.17 MHz），右图标 T₁~1.15×10⁻⁷ s、T₂~0.67×10⁻⁷ s；正文写作 F₁~0.87 MHz、F₂~1.49 MHz 并称负向频偏，而周期倒数实为 ~8.70 与 ~14.93 MHz（高于辐照前，与图 5 右图脉冲变密一致）[pdf:p9 Sec. 3] [pdf:p9 Fig. 5–6]。④ p8 σ_CRAM 处注 `[8]`（实为 Xilinx 白皮书，作者团队辐照见 `[9]` `[10]` `[19]`）[pdf:p8 Sec. 3] [pdf:p11 References]；p2 扉页印 `T10001`，卡头按元数据用 `t10001` [pdf:p2]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 印刷页 / 章节与资产 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | IOP 封面 | 期刊名、题名、引文 `2019 JINST 14 T10001` | 核对出版引文 |
| [pdf:p2] | 扉页（Technical Report）、Abstract | 作者单位、收审发日期、95% CL 摘要 | 核对类型与摘要 |
| [pdf:p3] | 印刷页 1 · Contents、Sec. 1 | 目录；LHCb-RICH、`XC7K160T`、200 krad | 核对目标器件 |
| [pdf:p4] | 印刷页 2 · Sec. 1–2.2 | `XC7K70T` 资源与减薄、5 m 监测、SEM 局限 | 核对封装与前提 |
| [pdf:p5] | 印刷页 3 · Sec. 2.2、Fig. 1–2 | Fig. 1 架构框图；Fig. 2 IOBUF 环振图 | 核对接线与三态 |
| [pdf:p6] | 印刷页 4 · Table 1、Fig. 3、Sec. 3 | Table 1 参数；SEM 对比；Fig. 3 屏显；35 MeV | 核对示波器与束流 |
| [pdf:p7] | 印刷页 5 · Fig. 4、Sec. 3、Eq. (3.1) | Fig. 4 束线照；失效机理；Eq. (3.1) | 核对现场与机理 |
| [pdf:p8] | 印刷页 6 · Table 2、Sec. 3 | Table 2 停振与截面；N_crit=2790；占空比/频偏 | 核对主表与分母 |
| [pdf:p9] | 印刷页 7 · Fig. 5–6、Sec. 3–4 | Fig. 5–6 S1 RO3 波形（T/T₁/T₂）；重配置恢复 | 核对图 6 周期差 |
| [pdf:p10] | 印刷页 8 · Sec. 4、Ack.、Ref. [1]–[5] | 结论、3000 颗每小时上限外推、缓解与致谢 | 核对外推与缓解 |
| [pdf:p11] | 印刷页 9 · References [6]–[19] | 先前辐照研究、Xilinx 手册、JULIC、泊松限 | 追溯 σ_CRAM 来源 |
