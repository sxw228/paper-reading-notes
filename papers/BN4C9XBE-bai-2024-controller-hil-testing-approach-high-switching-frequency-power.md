# A Controller HIL Testing Approach of High Switching Frequency Power Converter via Slower-Than-Real-Time Simulation

**作者**：Hao Bai, Gang Huang, Chen Liu, Yigeng Huangfu, Fei Gao
**出处**：IEEE Transactions on Industrial Electronics, vol. 71, no. 8, pp. 8690–8702, Aug. 2024
**年份**：2024
**DOI**：10.1109/tie.2023.3321992
**Zotero key**：BN4C9XBE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高频（>100–200 kHz）变换器的传统实时仿真（RTS）CHIL 受两大瓶颈制约 [pdf:p1–p2]：① **步长瓶颈**：为控 PWM 采样误差，步长 $h_s$ 需小于开关周期 $T_{pwm}$ 的 1/100；商用 RTS 最小步长 100–200 ns（HIL 404 为 200 ns、OP5707 为 145 ns），学界 FPGA 最细 25–80 ns，高频下 $h_s<T_s$ 无法实时求解 [pdf:p1] [pdf:p4]；② **AO 速率瓶颈**：主流 RTS 模拟输出（AO）最大速率 500 kSPS–7.8 MSPS（Table I），高频点数不足致失真（NI USB-7845R 100 kHz 正弦已完全畸变）[pdf:p2] [pdf:p4]。

**方法机制（STRTS-CHIL）**：不升级硬件，将仿真器主电路与控制器模型同步放慢倍率 $K$，维持时间轴一致 [pdf:p2–p3] [pdf:p5]：① **倍率选取**：由 PWM 误差 $\varepsilon$ 得 $K_1=T_s/(\varepsilon T_{pwm})$，由每周期最少 AO 点数 $P$ 得 $K_2=P T_{sAO}/T_{pwm}$，取 $K=\max(K_1,K_2)$ 并尽量取小 [pdf:p4–p5]；② **仿真侧**：保持 $h_s$ 不变，将 FPGA 单周期定时循环（SCTL）执行周期延至 $T_s'=K h_s$ [pdf:p5] [pdf:p7]；③ **控制侧**：保持 $h_c$ 与算法不变，将 DSP 寄存器 TBPRD、DBRED/DBFED、CMPA 乘以 $K$，使 $T_{pwm}'=K T_{pwm}$、中断周期 $T_c'=K h_c$ [pdf:p5–p6] [pdf:p8]；④ **与 PIL 区别**：PIL 仅验处理器目标码位/周期精度且无真实 I/O 时序约束，STRTS-CHIL 面向含真实 I/O 的控制器 [pdf:p6]。

**精确边界条件**：
- **已验证范围**：① 10 kHz 同步 Buck（电流环 PI）：RTS vs. $K=2$ STRTS，稳态 4 A 与 1↔4 A 阶跃 [pdf:p9–p10]；② 200 kHz 原型机（双环 PI）vs. $K=10$ STRTS：稳态（4 A；6/8/10 V）、电流阶跃（1↔4 A）、电压阶跃（2↔10 V）及电流环 3 A 负载扰动（2↔4 Ω）[pdf:p9–p12]。
- **显式前提与明示局限**：需仿真器分设 $h_s$ 与 $T_s$、控制器支持周期与中断缩放（部分商用 RTS/RCP 不支持）[pdf:p8–p9]；减速增加调试耗时与存储量 [pdf:p8]；慢于物理实时，不适用于含真实功率级（PHIL）或实物理联调场景 [pdf:p9]。
- **原文未涵盖或未报告**：DC-AC、AC-DC 及 >200 kHz 仅作可推广陈述，无算例 [pdf:p2] [pdf:p12]；Fig. 14–19 仅为示波器波形目视对比，未报告 NRMSE、超调或调节时间偏差等定量误差 [pdf:p9–p12]；未报告二值开关阻值、FPGA 位宽/数制、PI 参数、AO 标度及 $T_{sDI}$、$T_{csamp}$ 实测值 [pdf:p6–p9]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **延迟与缩放**（Eq. (1)–(11)）：$T_{RTS}=T_{sDI}+T_s+T_{sAO}\le T_{pwm}/N$（DIO 延迟可低至 3.5 ns [5]，$T_{sAO}$ 主导）；$\varepsilon=h_s/T_{pwm}$，$K_1=T_s/h_s$，$N=T_{pwm}/T_{sAO}$，$K_2=P T_{sAO}/T_{pwm}$，$K=\max(K_1,K_2)$，$T_s'=K h_s$，$T_c'=K h_c$，$T_{pwm}'=K T_{pwm}$ [pdf:p4–p5]。
- **Buck 离散节点模型**（Eq. (12)–(16)）：开关用二值电阻，电感/电容隐式欧拉离散 $i_L^{n+1}=G_L v_L^{n+1}+i_L^n$（$G_L=h_s/L$）、$i_C^{n+1}=G_C(v_C^{n+1}-v_C^n)$（$G_C=C/h_s$），构建 4 节点方程 $GV=I$；离线预存各开关态 $G^{-1}$，在线并行点积求解 [pdf:p6–p7]。

**实验配置与倍率识别**：NI USB-7845R（XC7K70T，AO 标称 1 MS/s、±10 V，多通道 ±5 V 实测建立时间 $T_{sAO}=3$ μs），LabVIEW FPGA 6 子模块转 VHDL 经 Vivado 综合（场景 1 while 循环 1 μs；场景 2 为 5 MHz SCTL 200 ns）；控制器为 TMS320F28335 DSP（ADC ISR 控制，PWM 接 DIO，AO 接 ADC），配 200 kHz 原型机与电子负载 [pdf:p2] [pdf:p7–p9]。200 kHz 倍率（Sec. IV-D）：$\varepsilon=0.4\%\Rightarrow h_s=20$ ns；对标 HIL 404 取 $T_s=200$ ns $\Rightarrow K_1=10$；$T_{sAO}=3$ μs、$P=10\Rightarrow K_2=6$；定 $K=10$ [pdf:p8]。离线基准（Fig. 4，Simscape）：10–500 kHz 二范数误差 <2% 约需 $h_s\le T_{pwm}/100$ [pdf:p4]。

**主流 RTS AO 速率（Table I [pdf:p2]，SPS）**：Typhoon HIL 402/604(1M)、404/606(5M)；Opal-RT OP5332(2M)；Speedgoat IO104(500k)；RTDS Novaco GTAO(1M)；PLEXIM RT BOX 2/3(5M)；dSPACE SCALEXIO DS2655M1(7.8M)；NI FlexRIO 5741(1M)；Modeling Tech MT6020/6040(1M)。

**表 1：XC7K70T 资源（Table II [pdf:p8]）与两场景配置（Table III [pdf:p9]）**

| 指标（芯片总量） | 场景 1（10 kHz: RTS / STRTS） | 场景 2（200 kHz: 原型 / STRTS） |
|---|---|---|
| Slices(10250)/Regs(82000)/LUTs(41000) | 2920 / 6897 / 8361 | 3436 / 6736 / 9413 |
| BRAMs(135) / DSP48s(240) | 1 / 202 | 1 / 220 |
| $V_{in}/R_{in}/C_{in}$；自举 $C_B/R_B$ | 50V/1mΩ/242.3μF；10μF/10Ω | 20V/1mΩ/242.3μF；2.2nF/3.3Ω |
| $L/C_{out}/R_{out}/R_{load}$ | 1mH/242μF/10kΩ/5Ω | 16μH/242μF/10kΩ/2Ω(扰动↔4Ω) |
| PI 闭环；$h_c$ / $T_c(T_c')$ | 电流环；100μs / 100,200μs | 双环(扰动3A)；10μs / 10,100μs |
| $h_s$ / $T_s(T_s')$；死区；$K$ | 1μs / 1,2μs；2,4μs；$K=2$ | 20ns / 200ns；0.1,1μs；$K=10$ |

**原稿口径微差**：① Sec. IV-A/Eq. (14)/Fig. 11 按 MOSFET+二极管记 $G_S,G_D$ 并据二极管电压判态 [pdf:p6–p7]，Fig. 8 与 Sec. IV-C 为双 MOSFET 同步 Buck [pdf:p6] [pdf:p8]；② Eq. (8) 作 $K=\max(K_1,K_2)$，Eq. (11) 下文作 $K>\max(K_1,K_2)$ [pdf:p5]；③ Sec. IV-C 将控制周期笔误为 $T_s$ [pdf:p8]，Eq. (15) 电压下标印 $n$（Eq. (12)/Fig. 11 为 $n+1$）[pdf:p6–p7]；④ Table I 印 `OP5332`/`Novaco`，文献 [20] 为 `OP5330` [pdf:p2] [pdf:p13]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产 / 章节 | 核心内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Sec. I | 题录、高频 CHIL 瓶颈与步长综述 | 核对元数据与基准 |
| [pdf:p2] | Table I、Fig. 1 | 主流 AO 速率图片表；正弦 AO 失真 | 必看：无文本层表 |
| [pdf:p3] | Fig. 2–3、Sec. II | RTS/STRTS 框图；同步时序；精度要素 | 核查 DI/AO 缩放 |
| [pdf:p4] | Fig. 4–5、Eq. (1)–(3) | 10–500 kHz 误差曲线；RTS 延迟图式 | 核对误差与延迟式 |
| [pdf:p5] | Fig. 6、Eq. (4)–(11) | $K_1,K_2,K$ 缩放式；$K=2$ 慢化时序 | 核对倍率与时轴 |
| [pdf:p6] | Fig. 7–9、Eq. (12) | 双流流程图；vs. PIL；Buck 伴随网络 | 核对判据与节点号 |
| [pdf:p7] | Fig. 10–11、Eq. (13)–(16) | 4×4 阵 $G$；LabVIEW 流；6 模块 SCTL | 核对矩阵与点积图 |
| [pdf:p8] | Table II、Fig. 12 | XC7K70T 资源图片表；DSP 改写流 | 必看：无文本层表 |
| [pdf:p9] | Fig. 13–14、Table III | 实验台实拍；参数图片表；10 kHz 稳态 | 必看：无文本层表 |
| [pdf:p10] | Fig. 15–16、Sec. V-B | 10 kHz 阶跃；200 kHz 稳态电流电压 | 核对 10× 时基标度 |
| [pdf:p11] | Fig. 17–18、Sec. V-B | 200 kHz 电流(1↔4A)与电压(2↔10V)阶跃 | 核对暂态与时基 |
| [pdf:p12] | Fig. 19、Sec. VI、Refs | 200 kHz 负载 2↔4Ω 扰动；结论；文献 | 核对扰动与边界 |
| [pdf:p13] | Refs [17]–[28]、Bios | 商用平台手册链接、文献与作者简介 | 追查 Table I 手册 |
