# System Identification–Based Adaptive Real-Time Simulators for Power Electronic Converters—Application to Three-Phase and NPC Inverters

**作者**：Lahoucine Idkhajine, Mohamed Aarab, Eric Monmasson
**出处**：Electronics, Vol. 12, No. 5, Art. 1094
**年份**：2023
**DOI**：10.3390/electronics12051094
**Zotero key**：ITT9T857
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

本文栏目为 Review，延续前作 [26]（半桥 DC-DC、全桥 DC-AC、5/9 电平级联 H 桥），针对开关尺度嵌入式实时仿真器（eRTS）在复杂度、步长与资源间的折中，新增三相 VSI、半桥 NPC 与三相 NPC 三个 FPGA 案例，面向 HIL 验证与片上数字孪生 [pdf:p1–p2]。

核心机制四环：
1. **单元分解与辨识**：拆为两管两二极管互补换流单元，采实测标幺电压/电流通断窗，在 MATLAB 系统辨识工具箱试错辨识满足 90% 拟合度阈值的离散线性传函（TF）[pdf:p2–p4 Fig. 1–Fig. 2]。
2. **变系数重构与后处理**：单管通断合为变系数 $H_{iT}(z)$、$H_{vT}(z)$ 并存片上存储；每步按门极信号与负载电流符号查表切系数并翻转阶跃输入，后处理用 $V_{DC}$、$i_{Lx}$ 反标幺并按符号推导二极管变量 [pdf:p3–p5 Sec. 2.2]。
3. **并联滤波与全并行 FPGA**：依 [27] 将 $N$ 阶 IIR 拆为 1 阶与 2 阶并联，使执行延迟恒等于单 2 阶环节并与阶数解耦；手工 VHDL（Xilinx ISE）实现单元内、桥臂间与负载间全并行同步执行 [pdf:p5–p7 Fig. 4]。
4. **拓扑扩展**：三相 VSI 并行 3 桥臂由 $v_{T2},v_{T4},v_{T6}$ 重建相电压并耦合前向欧拉 RLE 负载 [pdf:p6–p7 Fig. 5]；半桥 NPC 拆为 $(S_{a1},\bar{S}_{a1})$、$(S_{a2},\bar{S}_{a2})$ 驱动的两单元共 8 TF，配双载波 PWM 对应四象限（Q1–Q4）并输出 $D_{c1},D_{c2}$ 变量 [pdf:p8–p10 Fig. 8–Fig. 10]；三相 NPC 扩至 3 桥臂接 RLE 负载 [pdf:p10] [pdf:p12]。

边界、未报告项与原稿微差：
- **离线辨识**：框架支持电/热工况在线更新，但本文仅做 MATLAB 离线辨识；结论指出在线辨识与高动态传感/ADC 采集链仍在研究中 [pdf:p1] [pdf:p4] [pdf:p13]。
- **复用与参照**：三案例均复用前作 [26] 单一 SiC MOSFET（CMF20120D，500 kHz、50 ns 平均）的 Table 1 系数，仅对浮点 Simulink 验证，无三相/NPC 实物台架对比 [pdf:p4–p5] [pdf:p7] [pdf:p10] [pdf:p12]。
- **工况与采集**：全为开环正弦参考（三相假设反电动势 $e_x$ 已补偿）与理想直流源，无闭环、负载突变、死区、故障或 NPC 中点波动；波形由 ChipScope 以 1 µs 导出（无 DAC/示波器实拍），案例图无法分辨 50 ns 换流瞬态（原文指引看 Fig. 3）[pdf:p7] [pdf:p9–p12]。
- **未报告项**：并联系数 $(b_{p10},b_{p11},a_{p11},a_{p12},b_{p20},a_{p21})$ 数值、BRAM、$f_{\max}$、功耗、半桥 NPC 误差值（称 very low）、误差公式、电流标幺基值（$0.11$ pu）、二极管及三相 NPC 电压式 [pdf:p4–p12]。
- **原稿微差**：(1) [pdf:p12] 称 Fig. 14 示三相电压与电流 $(i_{La},i_{Lb},i_{Lc})$，但 [pdf:p13 Fig. 14] 电流图虽勾选 `iL_a,iL_b,iL_c`，绿线旁印为 `v_{Lc}`；(2) [pdf:p6] 仅预告三相 VSI 与单相 NPC，实含三相 NPC [pdf:p1–p2] [pdf:p13]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：变系数 TF 为 $H(z)=(\sum_{m=0}^M b_m z^{-m})/(1+\sum_{n=1}^N a_n z^{-n})$ [pdf:p4 Fig. 2b]；3 阶辨识式 $H(z)=(b_0+b_1 z^{-1})/(1+a_1 z^{-1}+a_2 z^{-2}+a_3 z^{-3})$ [pdf:p4 Eq. (1)] 拆为 2+1 阶并联 [pdf:p6 Fig. 4]。三相 VSI 电压与 RLE 负载 [pdf:p6 Eq. (2)–(3)]：$v_{La}=(2v_{T2}-v_{T4}-v_{T6})/3$（b/c 轮换）；$i_{Lx}[k]=b_L(v_{Lx}[k-1]-e_x[k-1])+a_L i_{Lx}[k-1]$，$a_L=1-T_{sim}R/L$，$b_L=T_{sim}/L$，$T_{sim}=50$ ns。

**表 2-1：CMF20120D（500 kHz，50 ns 平均）3 阶系数与拟合度** [pdf:p4–p5 Table 1]

| 变量 | ON $(a_1,a_2,a_3;b_0,b_1)$ / 拟合度 | OFF $(a_1,a_2,a_3;b_0,b_1)$ / 拟合度 |
|---|---|---|
| $i_T$ | $(0.3428,0.2966,0.08111;0.5694,1.132)$ / 91.87% | $(-1.668,1.128,-0.2927;-0.004497,0.1712)$ / 96.18% |
| $v_T$ | $(0.03343,0.009234,-0.01028;0.3424,0.6848)$ / 98.92% | $(-1,0.556,-0.1435;0.1219,0.2892)$ / 96.99% |

**硬件与共用配置** [pdf:p6–p7] [pdf:p9–p12]：AC701 板 `XC7A200T-2`（13 Mb RAM、269,200 FF、134,600 LUT、740 DSP48E）；手工 VHDL/ISE；ChipScope 1 µs（8,192 点）；200 MHz，全案例 $T_{ex}=45$ ns、$T_{sim}=50$ ns；桥臂 `25Q18`、负载 `32Q28`；$R=5\ \Omega,L=15$ mH，200 Hz（$T=5$ ms），$V_{DC}=600$ V（NPC 中点 300 V）。

**表 2-2：三类逆变器 FPGA 资源、工况与误差** [pdf:p6–p13]

| 拓扑 | 单元/TF | 调制与工况 | $T_{ex}$/$T_{sim}$ | FF | LUT(slice%) | DSP48E(%) | 对 Simulink 误差 |
|---|---|---|---|---|---|---|---|
| 三相 VSI [pdf:p6–p8] | 3/12 | 100 kHz,0.25 pu($V_{DC}$),RLE | 45/50 ns | 6,088 | 3,790(2.5%) | 201(27%) | `<1.5%` |
| 半桥 NPC [pdf:p8–p11] | 2/8 | 双载波 10 kHz,0.9 pu($V_{DC}/2$),RL | 45/50 ns | 4,320 | 2,617(1.6%) | 124(16.7%) | 未报告(very low) |
| 三相 NPC [pdf:p10] [pdf:p12–p13] | 6/24 | 双载波 10 kHz,0.9 pu($V_{DC}/2$),RLE | 45/50 ns | 10,703 | 6,055(3.9%) | 372(50%) | `<2%` |

注：BRAM 与前作 [26] 单单元资源未单列；三相 NPC DSP48E 为半桥 3 倍 [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 核心证据与回查要点 |
|---|---|---|
| [pdf:p1] | 元数据,Abs,Sec.1 | 题名、CY Cergy-Paris、Review、DOI、HIL/孪生与三约束 |
| [pdf:p2] | Sec.1–2 | 四类建模综述、前作 [26] 三贡献与本文三拓扑增量 |
| [pdf:p3] | Sec.2,Fig.1 | 三相 VSI 电路与单单元 4 TF eRTS（Fig.1b 引自 [26]） |
| [pdf:p4] | Fig.2,Sec.2.1–2.2,Eq.(1) | 流程与变系数 TF（引自 [26]）；CMF20120D、90%、Eq.(1) |
| [pdf:p5] | Fig.3,Table 1,Sec.2.3 | CMF20120D 50 ns 瞬态对比（引自 [26]）及 Table 1 |
| [pdf:p6] | Fig.4,Sec.2.3–3,Eq.(2)–(3) | 2+1 并联图；XC7A200T-2、45/50 ns 时序及 Eq.(2)–(3) |
| [pdf:p7] | Fig.5,Sec.3 | 三相 VSI 并行架构；100 kHz、201 DSP 与 `<1.5%` 误差 |
| [pdf:p8] | Fig.6–7,Sec.4 | 三相 VSI ChipScope 1 µs 波形（0.33/0.66 pu）与电流 |
| [pdf:p9] | Sec.4,Fig.8–9 | 半桥 NPC 电路与 8 TF eRTS；0.9 pu/200 Hz、双 10 kHz |
| [pdf:p10] | Fig.10,Sec.4 | NPC 四象限导通图；半桥与三相 NPC 资源（124/372 DSP） |
| [pdf:p11] | Fig.11–12 | 半桥 NPC：$v_{ref}$、$i_L$、$v_L$（0.9、0.11、1 pu）及 8 组管流 |
| [pdf:p12] | Fig.13,Sec.4,Fig.14 | 三相 NPC；0.9 pu/10 kHz、`<2%` 误差及 0.33–1.33 pu 阶梯 |
| [pdf:p13] | Fig.14,Sec.5 | 三相 NPC 电流（含 `v_{Lc}` 微差，0.11 pu）；结论与局限 |
| [pdf:p14] | Nomenclature,Ref.[1–20] | 符号表与文献 [1–20]（HIL、孪生、ADC 与器件建模） |
| [pdf:p15] | Ref.[21–29],Disclaimer | 文献 [21–29]（前作 [26]、并联 IIR [27]、FPGA [28]、Xilinx [29]） |
