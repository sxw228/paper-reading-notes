# A Direct Mapped Method for Accurate Modeling and Real-Time Simulation of High Switching Frequency Resonant Converters

**作者**：Hossein Chalangar, Tarek Ould-Bachir, Keyhan Sheshyekani, Jean Mahseredjian
**出处**：IEEE Transactions on Industrial Electronics（arXiv 录用稿 `arXiv:2006.04155v1`，2020-05-14 录用）
**年份**：2020
**DOI**：—
**Zotero key**：8BIZE27F
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：针对 >50 kHz 高频谐振变换器（以最高 500 kHz 全桥 LLC 为例），解决 FPGA 实时仿真中电阻开关模型（RSM）更新导纳矩阵及迭代求二极管状态的瓶颈 `[pdf:p1–p2 Sec. I]`。常规 ADC 易生虚假振荡并干扰谐振腔 `[pdf:p1]`；已有显式前向欧拉（FE）方案 `[23]` 仅判正、负导通，忽略 fr2<fs<fr1 区的阻断与短路模态，致阻断期 ir 振荡、在 Set #2 偏离迭代后向欧拉（BE），且 Δt≥30 ns 失稳 `[pdf:p2–p4 Figs. 3–4]`。
- **DMM 映射机制**：将整流桥交、直流侧用 BE 离散 Norton 等值（电导 g1, g2 并联历史电流源 i1h, i2h）表示，由节点方程导出导通判据，经 Fourier-Motzkin 消元证明 16 态仅 4 态可行（d1=d4, d2=d3）：阻断 (0,0,0,0)、负导通 (0,1,1,0)、正导通 (1,0,0,1)、短路 (1,1,1,1) `[pdf:p4 Figs. 5–6]`。四区在 (i1h, i2h) 平面由斜率 ±m1、±m2 的射线划分；g_off≃0 时 m1≃g2/g1，解释显式法设 g1=0（m1→∞）为何抹去阻断区 `[pdf:p4–p5]`。
- **MANA 与单级架构**：整机按 BE 离散与改进增广节点分析（MANA）离线预计算各开关组合 σ 的矩阵块；在线经符号判别与查表得 σ_rec，与受控逆变状态 σ_inv(c(t))∈{6,9} 拼接为 σ(t) `[pdf:p5 Sec. III-B]`。将状态更新代入历史电流展开为单级并行算法（Eq. (31)），打破两级算法经 σ(t) 的串行依赖，步长减半，输入-输出延迟 2Δt `[pdf:p5–p6 Fig. 7]`。硬件含 7×5（Eq. (24)）与 4×6（Eqs. (29)、(31)）并行 MVM、LUT（Eq. (30)）和零开销位拼接；每 (N,m) MVM 含 N×m 个 ROM 与 N 个 m 输入点积单元（DP Unit），采用标幺化定点数（FXP），对比全并行 FPI（N1=7, N2=4）与硬件复用 HRT（N1=N2=1） `[pdf:p6–p7 Figs. 8–9]`。
- **边界与未报告项**：离线对比覆盖 Set #1（160 kHz）与 Set #2（500 kHz）15 ns 波形 `[pdf:p3–p4]`；资源探索覆盖 XC7K325T 六组配置 `[pdf:p7 Table II]`；精度仅报 200 MHz FPI 在 Set #2 下 0.6 s 序列相对离线迭代 BE 的误差 `[pdf:p7–p8 Table IV]`。模型限定逆变桥 50% 占空比受控（2 态，无死区/自然换相）、理想变比 n:1 并联 Lm，且仅实现单相全桥 LLC `[pdf:p2 Fig. 1]` `[pdf:p5]`。原文未报 R_on/R_off 值、标幺基准、ROM 深度、综合工具、开发板型号、DAC/ADC 接口、示波器实拍及 HRT/Set #1 的 FPGA 误差 `[pdf:p4–p8]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：fr1=1/(2π√(LrCr))，fr2=1/(2π√((Lr+Lm)Cr))，增益 G(F) 见 Eqs. (1)–(2) `[pdf:p2]`；整流映射 vd=T(Y^σ_rec)^−1 B ih，斜率 m1=(g_off+g2)/(g_off+g1)≃g2/g1、m2=(g_on+g2)/(g_on+g1)，符号查表得 σ_rec∈{0,6,9,15}、σ=16σ_inv+σ_rec `[pdf:p4–p5 Eqs. (5)–(30)]`；MANA 输出 y=[vo,ir,im]^T，单级展开见 Eq. (31) `[pdf:p5–p6]`；2-范数误差 e=||fs−fr||2/||fr||2 `[pdf:p8 Eq. (32)]`。
- **算例与序列**：XC7K325T（25×18 乘法器），40 MHz 时 DP Unit 纯组合，高主频增流水级 `[pdf:p7]`。Table I：Set #1 `[23]`（160/60 kHz, 1.5:1, 600/400 V, 25/150 µH, 40 nF/1000 µF, 5.3 kW, 30 Ω）；Set #2 `[30]`（500/210 kHz, 33:1, 400/12 V, 4.5/21.6 µH, 22 nF/3000 µF, 1 kW, 0.144 Ω） `[pdf:p3]`。0.6 s 测试（Vin=400 V）：0–0.1 s（312.5 kHz）、0.1–0.13 s（短路）、0.13–0.25 s（清除）、0.25–0.48 s（扫频至 500 kHz）、0.48–0.6 s（500 kHz，vo≈12 V） `[pdf:p7–p8 Fig. 10]`。

### XC7K325T 资源与步长（Table II）`[pdf:p7 Table II]`
| 指标 | 40 MHz | 200 MHz | 320 MHz |
|---|---|---|---|
| FPI 步长/延迟(ns) | 25/50 | 25/50 | 25/50 |
| FPI Reg/LUT | 1,224(0.3%)/1,090(0.5%) | 1,697(0.4%)/1,095(0.5%) | 2,373(0.6%)/1,223(0.6%) |
| FPI DSP/BRAM | 88(10.5%)/22(4.9%) | 88(10.5%)/22(4.9%) | 88(10.5%)/22(4.9%) |
| HRT 步长/延迟(ns) | 100/200 | 40/80 | 34.375/68.750 |
| HRT Reg/LUT | 211(0.1%)/277(0.1%) | 350(0.1%)/329(0.2%) | 498(0.1%)/311(0.2%) |
| HRT DSP/BRAM | 22(2.6%)/5.5(1.2%) | 22(2.6%)/5.5(1.2%) | 22(2.6%)/5.5(1.2%) |

Table III 对照 7 篇 50–200 kHz 文献：显式 FE `[23]`（160 kHz, K7-410T）15 ns/45,560 LUTs/106 BRAM，`[22]`（60 kHz LLC）100 ns；隐式 BE `[18]`（50 kHz, V7-485T, SFP）36 ns/116,670 LUTs/762 DSP，`[16]`（200 kHz, V5-50T）80 ns/176 DSP `[pdf:p8 Table III]`。

### 200 MHz FPI 2-范数误差（Table IV，Set #2）`[pdf:p8 Table IV]`
| 信号 | 0–0.10s | 0.10–0.13s | 0.13–0.25s | 0.25–0.48s | 0.48–0.60s | 全程 |
|---|---|---|---|---|---|---|
| vo | 0.024% | 0.001% | 0.021% | 0.006% | 0.023% | 0.018% |
| ir | 0.383% | 0.001% | 0.338% | 0.391% | 0.499% | 0.336% |
| im | 0.120% | 0.016% | 0.131% | 0.131% | 0.048% | 0.124% |

全段误差 <0.5%；500 kHz 稳态 vo 具 ≤0.2% 直流偏置（Fig. 11g） `[pdf:p8 Sec. IV-D]`。

- **源 PDF 内部微差**：① p7 称 Table III 复现 200 MHz 结果（步长与资源均合 Table II 200 MHz 列），但 p8 Table III `Clk` 印 `320`；p7 记向量 `FXP 25.23`/矩阵 `FXP 35.29`，p8 印 `FXP 32.29/25.22`；FPI DSP 占比 p7 印 `88(10.5%)`，p8 印 `88(1.05%)` `[pdf:p7–p8]`。② 电容 p2/p5 记 Cf、p3 Table I 记 Co；p4 Eq. (16) 末项印 `-g_d2 g_2`；p6 写 `1<N<n` 而 p7 取端点；p7 Fig. 10 下子图标 `(c)` 图注记 `(b)`；p10 拼 `Shesheykani`，p1 为 `Sheshyekani` `[pdf:p1–p4]` `[pdf:p6–p7]` `[pdf:p10]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 定位 | 回查要点 |
|---|---|---|
| `[pdf:p1]` | 摘要、Sec. I | 题名、作者、录用日、ADC/RSM 综述与 25 ns 声明。 |
| `[pdf:p2]` | Sec. I–II-B | LLC 拓扑（Fig. 1）、增益曲线（Fig. 2）与 Eqs. (1)–(2)。 |
| `[pdf:p3]` | Sec. II-B–C | 两组参数（Table I）及 15 ns FE 阻断振荡（Figs. 3–4）。 |
| `[pdf:p4]` | Sec. II-C–III-A | FE ≥30 ns 失稳、Norton 电路、DMM 分区（Figs. 5–6）与 Eq. (16)。 |
| `[pdf:p5]` | Sec. III-A–B | m1≃g2/g1、MANA Eq. (24) 与两级判别（Eqs. (18)–(30)）。 |
| `[pdf:p6]` | Sec. III-C–IV-A | 两级/单级流图、Eq. (31) 与 FPGA/MVM 框图（Figs. 7–9）。 |
| `[pdf:p7]` | Sec. IV-A–D | FXP 说明、K325T 资源（Table II）与 0.6 s 全景（Fig. 10）。 |
| `[pdf:p8]` | Sec. IV-D–V | 放大波形（Fig. 11）、文献对比微差与误差表（Tables III–IV）。 |
| `[pdf:p9]` | Sec. V, Refs | 结论与对照方法出处（`[16]`–`[23]`、`[30]`）。 |
| `[pdf:p10]` | 作者简介 | 四位作者全名、机构背景与姓名拼写微差。 |
