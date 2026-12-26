# An Analysis of High-Current Events Observed on Xilinx 7-Series and UltraScale Field-Programmable Gate Arrays

**作者**：David S. Lee, Gary Swift, Michael Wirthlin
**出处**：IEEE NSREC 2016（首页未印会议全称，版权行 978-1-5090-6081-8/16/$31.00 ©2016 IEEE，DOI 归属 nsrec.2016）
**年份**：2016
**DOI**：10.1109/nsrec.2016.7891703
**Zotero key**：NB2RCZH3
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多家机构在重离子辐照测试中均发现，Xilinx 28 nm 7-series（Artix/Kintex/Virtex/Zynq）与 20 nm UltraScale FPGA 核心轨（VCCINT）会出现高电流事件：电流突发且持续急升（常超 10 A），极易触及电源限流、引起电压跌落并激活过流保护（OCP），且早期测试中硬件复位引脚（PROG）无响应，使业界难以区分其是否源于单粒子闩锁（SEL）[pdf:p1–p3]。

### 方法机制
1. **抗 OCP 改造与慢刷诊断**：将 KCU105 板的 VCCINT/VCCAUX 与板载稳压器解耦，改由外部 20 A 电源供电避免 OCP 跳闸，配合 ~13 Hz 电流记录与 BYU 基于 Zynq 的 JTAG 配置监视器（JCM），大幅降速刷新以观测电流爬升并人工介入 [pdf:p2–p4]。
2. **成因判定（Scrub SEFI）**：实测表明高电流上升斜率与刷新速率严格成正比（刷新放慢 5×，斜率同降 5×）；手动停刷后电流陡升即止；无刷新对照未见此类急升；未触发 OCP 时可经重刷消除争用或由 PROG 清除（前作 [3] 中 PROG 失效系 OCP 跳闸激活欠压保护 brown-out 所致）[pdf:p3–p5]。作者提出机理：运行期配置刷新不检帧 CRC（仅初始配置校验），全片盲刷耗时长，若帧地址寄存器（FAR）发生 SEU 致自动递增地址错乱，或馈送配置 SRAM 的边界扫描时钟线发生 SET 致数据前跳，会将刷新数据写入错误地址，导致内部驱动器大面积互连争用（contention）及自热温升正反馈，属于“Scrub SEFI” [pdf:p3–p5]。
3. **提出的缓解方案（6 步逐帧刷新）**：作者指出无法直接阻止 FAR SEU 或配置时钟 SET，且迄今全部已知快速高电流事件均源自全片盲刷（置 FAR 基址后整份写入）；为此提出单帧修复流程：（1）将含 SEU 帧地址写入 FAR；（2）回读 FAR 核验匹配；（3）仅写该单帧；（4）写后复读 FAR 确认未翻转；（5）回读该帧验证写入正确；（6）若 FAR 遭 SEU，原目标帧与错指地址帧可能均需修复 [pdf:p5 Sec. III-B]。

### 精确边界条件
- **已验证范围**：2015 年 12 月于 LBL 88 英寸回旋加速器真空腔内，对去盖减薄的 20 nm Kintex UltraScale `XCKU040-2FBVA1156E`（KCU105）在标称偏置与静态无时钟 FF/BRAM 设计下，以 16 MeV 氪离子正入射验证了 5× 刷新-斜率比例、停刷即止、无刷新未见急升、重刷恢复及非 OCP 下 PROG 清除 [pdf:p1–p5]。
- **显式前置条件**：该事件仅见于运行期开启无 CRC 校验的全片连续刷新 [pdf:p5 Sec. III-B]；PROG 清除以未触发 OCP（无 brown-out 介入）为前提 [pdf:p3 Sec. III-A]；启测温限 <90 °C、运行目标 <100 °C、强停阈值 110 °C [pdf:p3 Sec. II-D]。
- **本文未涵盖或未报告**：
  - 6 步逐帧刷新规程仅作方法建议，原文未报告其束流对比实测验证（结论称“验证该主张”将是迈向空间应用的关键一步）[pdf:p5 Sec. III-B–IV]。
  - 仅实测单款 20 nm UltraScale（XCKU040），未实测 28 nm 7-series；未报告样品总片数、事件总次数、注量率（flux）、总注量（fluence）与 Scrub SEFI 截面 [pdf:p1–p3]。
  - 未报告 JCM 最大及降速后绝对刷新率、外部电源型号、全程 XADC/热电偶连续温度曲线及动态时钟逻辑工况；未区分 FAR SEU 与边界扫描时钟 SET 各自占比 [pdf:p2–p5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与实验配置
- **定量判据（原文无编号公式）**：高电流事件判据为 VCCINT 突发且持续上升量 >2 A、速率 >1 A/s [pdf:p2 Sec. II-A]；高电流斜率与刷新速率呈线性正比（降速 5× -> 斜率降 5×，可控至 ~10 A/s）[pdf:p3–p4]；最小写入帧长在 7-series 为 3,232 bits、UltraScale 为 3,936 bits [pdf:p5 Sec. III-B]。
- **测控拓扑**：DUT 为 TSMC 20 nm 20SoC 工艺倒装焊、扩展温级 `XCKU040-2FBVA1156E`；真空腔内放置 KCU105 与 BYU Zynq 基 JCM（JTAG 互连），腔外测试机经 Ethernet 连 JCM 与电源，电源向腔内送 12 V、VCCINT、VCCAUX 及 JCM 用 5 V；测温采用片内 XADC 与衬底热电偶双路监测 [pdf:p1–p3]。

### 核心量化表

| 指标 / 阶段 | 原文数值或条件 | 备注与来源 |
| :--- | :--- | :--- |
| 衬底减薄厚度 | 名义 74 μm；单板实测 Min 74.06 / Max 74.41 / Mean 74.22 μm | 21/21 点，Std.Dev 0.1026 μm，Range 0.3510 μm，±0.2%，测区 12×24 mm [pdf:p1–p2 Fig. 2] |
| 供电与记录 | VCCINT 0.95 V；VCCAUX 1.8 V；I/O 1.2–3.3 V；外供 20 A；~13 Hz | 板载单路 12 V；JCM 5 V 仅见框图 [pdf:p1–p2 Fig. 3] |
| 束流与温控 | 16 MeV Kr 正入射，LET 40.15 MeV-cm²/mg；<90 / <100 / 110 °C | 启测温限 / 运行目标 / 强停阈值；测试设计为静态 FF+全 BRAM [pdf:p2–p3] |
| 早期事件例证 | 静态设计标称 0.75 A -> <100 ms 内跃升至 >10 A | 引述首次观测案例 [pdf:p2 Sec. II-A] |
| 刷新与斜率 | 平均回读 15 s；降速 ~5× 致斜率同降 5×；可控观测斜率 ~10 A/s | 停刷后电流陡升即止 [pdf:p3–p4] |
| Fig. 5 关键节点（~5× 慢刷） | 步 0（~90 °C 未配）2.5 A；步 1（已配）3 A；步 4（SEFI）~1.5 s 升 >6 A；步 7（自热）>100 °C；步 10（降温）6.5 A；步 11（PROG）~4.3 A | 步 5 手动停刷、步 6 停束、步 8 重刷、步 9 清除错误帧 [pdf:p4–p5 Fig. 5] |
| 配置帧长度 | 7-series：3,232 bits；UltraScale：3,936 bits | 拟用单帧刷新粒度 [pdf:p5 Sec. III-B] |

### 原稿口径与引文微差注记
- **引文指向微差**：Sec. II-A 首段写复现高电流的测试方法来自 `[2]`（实为 2014 年 Xcell 工艺简介），其余处指向 `[3]`（2015 REDW）；配置锁存器阵列后标注 `[4]`（质子 SEU 文献）[pdf:p1–p2] [pdf:p5 Sec. V]。
- **Fig. 5 步 10 口径微差**：正文步 10 写“Current draw is still at 6.5 A”，而在曲线上约 6.5 A 位于步 (9) 刚清完处，步 (10) 降温段曲线持续缓降至步 (11) 脉冲前，脉冲后跌至 ~4.3 A [pdf:p4–p5 Fig. 5]。
- **图示独有细节**：JCM 的 5 V 供电仅见 Fig. 3；步 11 正文写“PROG (reset) pin was asserted”，Fig. 5 标注具体写“PROG pulsed via JTAG” [pdf:p2 Fig. 3] [pdf:p4–p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 关键图表 / 章节定位 | 展示内容摘要 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | Abstract; Sec. I–II-A | 首页原题（`UltraScale`）、作者/单位、SAND2016-6514C 与 ©2016 IEEE 版权行、高电流背景、DUT 供电与 74 μm 减薄 | 核对首页元数据、DUT 轨参数与 `[2]`/`[3]` 引文微差 |
| [pdf:p2] | Fig. 1–Fig. 3; Sec. II-A–II-C | KCU105 DUT 照片（Fig. 1）、KU040 21 点厚度云图与统计表（Fig. 2，文本层缺失）、20 A 外供改造、真空腔拓扑（Fig. 3）与 Kr 束流 | 核对 Fig. 2 实测厚度表及 Fig. 3 含 5 V 供电的系统连接 |
| [pdf:p3] | Fig. 4; Sec. II-D–III-A | 真空腔内 DUT/束流口/JCM 实拍（Fig. 4）、静态 FF/BRAM 与 8 步流程、温控阈值、5× 比例结果、停刷即止及双机理假设 | 核对腔内实物布局、8 步流程、PROG 与 `[3]` 差异解释 |
| [pdf:p4] | Fig. 5; Sec. III-A（步 0–10） | 0–100 s VCCINT 电流-时间实测曲线（Fig. 5，含 0–11 完整标注）及步 0–10 逐段解说 | 必看原图核对骤升斜率、停刷拐点、自热缓升、重刷回落与步 9–10 走势 |
| [pdf:p5] | Sec. III-A（步 11）–V | PROG 复位 ~4.3 A、7-series/UltraScale 帧长、全片盲刷缺陷、6 步逐帧刷新、CRC 边界、结论及 7 篇文献 | 核对 6 步逐帧刷新、运行期无 CRC 边界、结论待验证表述与参考文献 |
