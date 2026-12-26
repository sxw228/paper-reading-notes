# I/O Blocks Reliability for an SRAM-Based FPGA when Exposed to Ionizing Radiation

**作者**：V. M. Placinta, L. N. Cojocariu, C. Ravariu
**出处**：IEEE 会议论文集（原 PDF 仅印版权行 978-1-5386-4482-9/18/$31.00 ©2018 IEEE，pp. 197–200；首页未印会议全称）
**年份**：2018
**DOI**：10.1109/smicnd.2018.8539743
**Zotero key**：ZDUKHK5B
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：CERN LHCb RICH 子探测器拟于 2019 年 LS2 升级至 40 倍触发率，前端触发通信板拟用 28 nm HKMG HPL 工艺 COTS Xilinx KINTEX-7 FPGA [pdf:p1 Sec. 1]。因 IOB 直连外部器件，CRAM 单粒子翻转（SEU）可致 IOB 收发反转或压摆率、驱动强度等属性变化，本文经重离子与 X 射线测试评估其失效模式与截面 [pdf:p1–p2 Sec. 1]。

**方法机制**：
- **环形振荡器（RO）架构**：选用 KINTEX-7 最小型号 XC7K70T，仅调用厂商 7 系列 IOBUF 原语、不加额外用户逻辑或 PCB 外连，在 6 个 I/O bank 中的 5 个上建 4 条 RO [pdf:p2 Sec. 2]。每条 RO 将 IOB 级联为缓冲延迟链，末级经 1 个 NOT 门反相回馈首级实现自激振荡，整套固件占总 CRAM 关键位约 0.19% [pdf:p2 Sec. 2]。
- **监测、恢复与分类**：4 路 RO 经 5 m 同轴线接示波器，由 LabVIEW™ GUI 连续记录频率、占空比与幅值至 ASCII 文件 [pdf:p2–p3 Sec. 2]。辐照中以 Xilinx SEM Controller v4.1 监测 CRAM，所有失效均经 CRAM 监测器或整片重配置恢复 [pdf:p3 Sec. 3.A]。失效分为频率失效（大幅频偏，归因于压摆率/驱动强度变更或局部电荷沉积）、占空比失效（半周期受影响的瞬态属性变化或瞬态效应）和幅值失效（振荡全失，至少 1 个 IOB 受损）[pdf:p3–p4 Sec. 3.A]。

**精确边界条件**：
- **已验证范围**：单片 XC7K70T 上 5 个 bank（HR/HP）、93 个 IOB（4 条 RO，~4–11 MHz），在意大利 INFN-LNL SIRAD 接受 157 MeV $^{28}\mathrm{Si}$ 离子束（LET 8.59 MeV·cm²/mg，3186 s，总注量 5×10⁵ particles/cm²）与 50 keV X 射线束（200 krad）测试 [pdf:p2–p4 Sec. 2–3]。
- **显式前置条件**：倒装芯片顶面热界面材料与衬底须从 ~250 μm 减薄至 ~60 μm 以供离子达有源层；重离子试验须在真空室内经穿墙连接器引出电源、通信与控制线，以保束管真空并降空气能损 [pdf:p2–p3 Sec. 2–3.A]。
- **本文未涵盖或未报告**：未报告余下 1 个 bank 及 207 个 IOB 的响应，截面仅按整片 cm²/device 报告而未归一化至单 IOB [pdf:p2 Table 1] [pdf:p4 Sec. 3.A]；未报告 CRAM SEU 计数、SEM 修复耗时、逐事件 CRAM 与瞬态归因占比、X 射线剂量率/参考介质/电源轨电流增量精确值、环境温度，以及 RO2 单元多于 RO1 却频率更高的原因 [pdf:p2–p4 Sec. 2–3]；瑞士、德国及质子束数据未在本文报告 [pdf:p4 Sec. 4]。

## 2. 关键公式、实验配置与核心量化表

**核心公式与配置**：
- RO 频率式 [pdf:p2 Eq. (1)]：$F_{\mathrm{RO}} = 1/(2\cdot T\cdot n)$，原文定义 $T$ 为总传播延迟（total propagation delay）、$n$ 为延迟单元数（IOB 与 NOT 门数）[pdf:p2 Sec. 2]。截面 $\sigma_1$（幅值失效）与 $\sigma_2$（占空比失效）未列解析式，直接给出 5×10⁵ particles/cm² 下的 68% 与 95% 置信水平（CL）区间 [pdf:p4 Sec. 3.A]。
- **DUT 与仪测**：XC7K70T（28 nm HKMG HPL，原文拼作 TMSC）含 240 DSP slices、82,000 用户触发器、65.6k 逻辑单元、4.86 Mb BRAM、8 GTX 收发器、300 IOB、18,884,576 bits CRAM [pdf:p1–p2 Sec. 1–2]；Tektronix 示波器截屏为 4 通道 2.00 V/div、100 ns/div、2.50 GS/s、10M points、触发 880 mV、CH1 4.072 MHz [pdf:p3 Fig. 3]；辐照前/中/后均测录 [pdf:p3 Sec. 3.A]。

**表 1：RO 配置与 $^{28}\mathrm{Si}$ 离子束失效统计**（[pdf:p2 Table 1] [pdf:p3 Table 2]）

| RO | I/O | Bank | 类型 | VCC [V] | 频率 [MHz] | Amp | Freq | Duty | Total |
|---|---|---|---|---|---|---|---|---|---|
| RO1 | 20 | 13 | HR | 1.5 | ~4 | 0 | 0 | 0 | 0 |
| RO2 | 35 | 15&16 | HR | 1.5&1.8 | ~10 | 3 | 0 | 2 | 5 |
| RO3 | 20 | 33 | HP | 1.8 | ~10 | 0 | 0 | 2 | 2 |
| RO4 | 18 | 34 | HP | 1.5 | ~11 | 0 | 0 | 4 | 4 |
| 汇总（原表未单列） | 93 | 5 个 | HR/HP | 1.5/1.8 | ~4–11 | 3 | 0 | 8 | 11 |

**表 2：SIRAD 辐照核心量化结果**（[pdf:p1 Abstract] [pdf:p3–p4 Sec. 3]）

| 束流 | 指标 / 对象 | 68% CL / 结果 | 95% CL |
|---|---|---|---|
| $^{28}\mathrm{Si}$ | 幅值失效 $\sigma_1$ [$10^{-5}\ \mathrm{cm^2/device}$] | $0.6^{+0.58}_{-0.32}$ | $0.6^{+1.15}_{-0.47}$ |
| $^{28}\mathrm{Si}$ | 占空比失效 $\sigma_2$ [$10^{-5}\ \mathrm{cm^2/device}$] | $1.6^{+0.79}_{-0.55}$ | $1.6^{+1.55}_{-0.91}$ |
| 50 keV X 射线（原文 50 KeV，200 krad） | CRAM 与 IOB / 电源轨 | 均 0 失效；电源轨电流微增（未报值） | — |

**原稿口径与文本层注记**：
- 频率失效口径：[pdf:p3 Sec. 3.A] 概述称多数失效为频率与占空比偏移，但 Table 2 中 Freq 均记 `0`，下文称仅见微小频偏、幅度过小未作时域/FFT 分析；摘要与截面仅报幅值与占空比失效 [pdf:p1 Abstract] [pdf:p4 Sec. 3.A]。
- 文本层乱码：源 PDF 文字层存在字体编码整体偏移乱码，本卡全部字符、公式与表项均以高清页图像素核验为准。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图表资产 | 展示内容与关键证据 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、作者、Abstract、Sec. 1 | 首页原题（`when` 小写）、IEEE 版权行（pp. 197–200）、截面摘要、LHCb RICH 背景与辐射效应 | 核对元数据、背景与术语原表述 |
| [pdf:p2] | Sec. 1 续、Sec. 2、Fig. 1–2、Eq. (1)、Table 1 | XC7K70T 资源与 250→60 μm 减薄、IOBUF、RO 结构、Eq. (1)、Table 1 与 0.19% essential bits | 核对 RO 拓扑、公式与 Bank/电压 |
| [pdf:p3] | Sec. 2 续、Fig. 3、Sec. 3.A、Fig. 4–5、Table 2 | 4 通道示波器截屏、真空室实拍、$^{28}\mathrm{Si}$ 参数、Table 2、占空比双纵轴曲线（Fig. 5） | 核对波形、现场、Table 2 与 Fig. 5 |
| [pdf:p4] | Sec. 3.A 续、Sec. 3.B、Sec. 4、Ref. [1]–[16] | 68%/95% CL 下 $\sigma_1$、$\sigma_2$ 区间、50 keV X 射线 200 krad 零失效、后续计划与 16 篇文献 | 核对置信区间、X 射线与同组文献 |
