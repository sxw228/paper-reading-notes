# An Evaluation of a High-Level Synthesis Approach to the FPGA-Based Submicrosecond Real-Time Simulation of Power Converters

**作者**：Federico Montano, Tarek Ould-Bachir, Jean Pierre David
**出处**：IEEE Transactions on Industrial Electronics, vol. 65, no. 1, pp. 636–644
**年份**：2018
**DOI**：10.1109/tie.2017.2716880
**Zotero key**：A8NTYDIB
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：>20 kHz 电力电子 HIL 仿真要求亚微秒步长，RTL 级 FPGA 硬件求解器（HS）开发门槛高，既有 HLS 仅限小电路 [pdf:p1–p2 Sec. I–II]。本文以 Vivado HLS（VHLS 2015.2）评估单精度浮点 HLS 求解器随规模与频率变化的步长、代价与精度，并与定制 RTL 对比 [pdf:p2 Sec. I–II]。

**方法机制**：采用后向欧拉与关联离散电路（ADC）开关模型保持导纳矩阵恒定，经 MANA 预求逆 $\mathbf{A}^{-1}$，归结为矩阵-向量乘法与开关更新 [pdf:p2 Sec. III] [pdf:p7–p8 Appendix]。对比三类实现：
1. **Custom**：System Generator v14.4 构建 Updater、Keeper、Multiplier、Output Selector 与预排程 Control Unit；8 个并行低延迟浮点点积（DP）单元各含 8 乘法器、加法树与累加器（每乘 2 DSP，总 128 DSP）[pdf:p2–p3 Sec. III-A]。
2. **VHLS `*DSP`**：C 顶层 `hw_solver` 顺序调用 `switch_update`、`vector_forming`、`mvmult`、`assign_vects`，外挂指令将单精度乘/加各限 64 个（乘 3 DSP、加 2 DSP，总 320 DSP），启流水与端口全分区 [pdf:p3–p4 Sec. III-B]。
3. **VHLS `*Ts`**：同源码，去算子上限，用 `pipeline -II` 与 `latency -max` 追求最小步长 [pdf:p3–p4 Sec. III-B2]。

先在 Kintex-7 做规模/频率探索，再以 41 状态三电平 NPC 逆变器接 RLE 负载完成综合、离线精度与在线实测 [pdf:p4–p7 Sec. III–IV]。

**精确边界**：
- *已验证范围*：探索覆盖 2–60 状态、40–320 MHz（Custom 全覆盖；VHLS 综合至 200 MHz，超 100 MHz 难达大电路时序/容量）[pdf:p4–p5 Sec. III-C]；NPC 覆盖 100 MHz 综合、630 ns/10 ms 离线精度及 20 ms 三段在线运行 [pdf:p5–p7 Sec. IV]。
- *显式前置条件*：仅限 ADC 恒定矩阵与单精度浮点；Sec. III 未启 `switch_update` [pdf:p3 Sec. III-B]；离线对比将 Custom 从 310 ns 放宽至 630 ns，离线/在线仅用 `*Ts` [pdf:p5–p6 Sec. IV-B–C]。
- *未涵盖或未报告*：未测其他 HLS 与定点/双精度；未给 $L_{sw},C_{sw}$ 与 $E_{abc}$ 值；Table III 未单列 BRAM，Table IV 未报 V7 频率/步长；未含变矩阵/非线性开关、闭环外接控制器 HIL、功耗及开发工时 [pdf:p2–p8 Sec. II–Appendix]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：MANA Eq. (1) $\mathbf{Ax}=\mathbf{b}$，ADC 等导纳 $C_{sw}/\Delta t=\Delta t/L_{sw}$；预求逆 Eq. (2) $[\mathbf{v}^{n+1};\mathbf{y}^n]^T=\mathbf{W}[\mathbf{u}^n;\mathbf{x}^n]^T$（分块 $\mathbf{W_{vu}},\mathbf{W_{vx}},\mathbf{W_{yu}},\mathbf{W_{yx}}$）；IGBT–二极管 Eq. (3) $s^{n+1}=c^{n+1}+s^n(i_s^n\le 0)+\overline{s^n}(v_s^n<0)$；二极管 Eq. (4) $s^{n+1}=s^n(i_s^n\ge 0)+\overline{s^n}(v_s^n\ge 0)$（上划线按页图核验）[pdf:p8 Appendix]。Cost 为 LUT/Reg/DSP/RAM 占用率最大值 [pdf:p4 Sec. III-C]；Fig. 1 约束 $T_s\le 1/(100f_{sw\_max})$、$T_s\le\tau^*/10$、$T_c=\text{latency}\cdot T_{clk}<T_s$ [pdf:p1 Fig. 1]。

**实验配置**：综合目标 XC7K325T-FFG676-1；在线平台 OP5707（7VX485TFFG1761-2，含 `*Ts` HS、PWM/$E_{abc}$ 与 I/O 模块），Infiniium 54845A 采集（增益 0.01）；参考为 MATLAB 双/单精度与 SPS [pdf:p4–p7 Sec. III–IV]。NPC（Table II）：$V_{dc}=100$ V、$R_{dc}=0.4$ Ω、$C_{dc}=1$ mF、$R=0.4$ Ω、$L=0.1$ mH，SPWM 400 Hz、调制度 0.8、载波 25 kHz；在线 20 ms：逆变 7.5 ms → 关门极 4.5 ms → 整流 8 ms [pdf:p6–p7 Table II]。

**量化结果**：DP 延迟（Table I）：40–50/100/200/250/320 MHz → 2/5/13/14/16 周期 [pdf:p3 Table I]。100 MHz NPC 综合（Table III）与整系统在线（Table IV；`—` 为 Table III 未单列，V7 频率/步长未报告）[pdf:p6–p7 Table III–IV]：

| 指标 | Custom(K7) | `*DSP`(K7) | `*Ts`(K7) | K7总量 | 整系统(V7) | V7总量 |
|---|---:|---:|---:|---:|---:|---:|
| Registers | 21,136 | 50,635 | 83,272 | 407,600 | 94,187 | 607,200 |
| LUTs | 35,726 | 52,249 | 73,161 | 203,800 | 88,403 | 303,600 |
| DSP | 128 | 320 | 703 | 840 | 754 | 2,800 |
| Block RAM | — | — | — | — | 45 | 1,030 |
| Clk/$\Delta t$(ns) | 10/310 | 10/680 | 10/630 | N/A | 未报告 | N/A |

- **趋势与实测**：步长随状态数二次增长；Custom 代价恒约 15%，`*DSP` ≤30 状态由 DSP 主导、>30 状态逻辑急升，`*Ts` 逼近 100% [pdf:p4–p5 Sec. III-C]。630 ns 离线对比中 Custom 与 `*Ts` 相对双精度误差与单精度重合，整体 <0.01%（$i_a$ 过零偏高）[pdf:p5–p6 Sec. IV-B]。示波器屏显：Ch1 $V_{p-p}=1.350$ V（135 A）、$T=2.49853$ ms、$f=400.235$ Hz、上升 843.26 μs；Ch2 $\text{DCV}_{\text{rms}}=437.836$ mV（约 43.8 V）、$V_{\text{top}}=470$ mV（47 V），与 SPS 吻合 [pdf:p7 Fig. 13–16]。
- **原稿微差**：① Sec. III-C 先称 VHLS 至 200 MHz，下文与摘要称超 100 MHz 难达标，Fig. 8–9 虚线为时序/超容量估算 [pdf:p1 Abstract] [pdf:p4–p5 Sec. III-C]；② Sec. IV-A 称可重构资源高 1.5–2×、DSP 增 150–450%，Table III 原值实为 LUT 1.46–2.05×、DSP +150%–+449.2%、Reg 2.40–3.94× [pdf:p4 Sec. IV-A] [pdf:p6 Table III]；③ Fig. 5 用 `y`/`u`/`mvmult`，Fig. 6–7 写 `yout`/`uin`/`"multiplication"` [pdf:p3–p4 Fig. 5–7]；④ Sec. IV-C 将 Fig. 14 电流刻度（增益 0.01、500 mV/div）印作“50 V/div”（实为 50 A/div）[pdf:p7 Fig. 14]；⑤ 文本层漏 Eq. (3)–(4) $\overline{s^n}$ 上划线，以页图为准 [pdf:p8 Appendix]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 关键内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I、Fig. 1–2 | 书目/DOI（页 636）；Fig. 1 流程约束；Fig. 2 Y-chart | 核资助、步长公式与边界 |
| [pdf:p2] | Sec. I–III-A、Fig. 3 | 综述；Fig. 3 定制 RTL 五模块 HS 架构 | 查定制 HS 数据流与反馈 |
| [pdf:p3] | Sec. III-A–B、Fig. 4–5、Table I | Fig. 4 DP；Table I 延迟；Fig. 5 C 源码 | 核 128/320 DSP 与源码 |
| [pdf:p4] | Sec. III-B2–IV-B、Fig. 6–7 | Fig. 6–7 VHLS 指令；探索与综合分析 | 核指令写法、虚线与倍数 |
| [pdf:p5] | Sec. IV-B、Fig. 8–10 | Fig. 8–9 步长/代价曲面；Fig. 10 NPC 电路 | 查二次增长、虚线与拓扑 |
| [pdf:p6] | Sec. IV-B–C、Table II–III、Fig. 11–12 | Table II–III 参数与 K7 表；Fig. 11–12 误差 | 核综合原表与过零误差 |
| [pdf:p7] | Sec. IV-C–V、Table IV、Fig. 13–16 | Table IV V7 表；Fig. 13–16 SPS 与示波器波形 | 核屏显数值、切变与刻度 |
| [pdf:p8] | Appendix、Eq. (1)–(4)、Ref. [1]–[30] | MANA、ADC、预求逆与开关更新式 | 核含 $\overline{s^n}$ 的 Eq. (3)–(4) |
| [pdf:p9] | Ref. [31]–[36]、作者简介 | 算子 [31]、ADC [33]、OP5707 [34] 与履历 | 追溯前置文献与作者背景 |
