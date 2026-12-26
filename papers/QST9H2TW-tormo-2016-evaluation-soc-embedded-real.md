# Evaluation of SoC-based Embedded Real-Time Simulators for Electromechanical Systems

**作者**：D. Tormo, L. Idkhajine, E. Monmasson, and R. Blasco-Gimenez
**出处**：IEEE IECON 2016（pp. 4772–4777；页脚印 ©2016 IEEE / 978-1-5090-3474-1/16，会议名据 DOI 确认，页眉未印全称）
**年份**：2016
**DOI**：10.1109/iecon.2016.7793185
**Zotero key**：QST9H2TW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：评估单芯片异构 SoC（Xilinx Zynq-7000 Z-7020）实现机电系统嵌入式实时仿真（RTS）的能力，对比纯软件（ARM PS）与纯硬件（Vivado HLS PL）的耗时、资源与精度 [pdf:p1 Sec. I]。
- **方法机制**：
  - **算例与分工**：孤岛双馈感应发电机（DFIG）带三相 RL 负载及定子磁链定向间接矢量控制器 [pdf:p2–p3 Sec. II]。文中构想双核 ARM 分跑控制器与 DFIG、PL 跑负载与变换器，但全文实作聚焦 DFIG 模型在 PS/PL 的对比 [pdf:p2 Sec. II]。
  - **建模与离散**：dq 系建 4 阶电磁状态空间与 1 阶机械方程，对比前向 Euler（ZOH）与双线性 Tustin（FOH）；因 A 随转速时变，Tustin 每步须在线求逆与矩阵乘 [pdf:p2–p3 Sec. II-A, Sec. III]。
  - **PS/PL 实现**：PS 端 C 编 32/64b 浮点版，经常量预计算、除法改倒数乘与顺序访存优化，用 VFPv3 FPU 与 NEON SIMD 测 5 档 gcc 优化 [pdf:p3–p4 Sec. IV]。PL 端微调接口后经 Vivado HLS 转 RTL，完成综合前 C 与综合后 RTL 验证；Sec. V 仅评 64b 浮点，测 Euler 5 方案、Tustin 2 方案 [pdf:p5–p6 Sec. V]。
- **精确边界条件**：
  - **已验证范围**：ZedBoard 上 DFIG 线性 dq 模型 32/64b ARM 耗时与内存 [pdf:p4–p5 Table III–Table IV]；对 Simulink 基线的平均相对误差 [pdf:p4–p5 Sec. IV-D-3]；100 MHz HLS 64b 延迟、启动间隔（II）与资源柱图 [pdf:p5–p6 Table V–Table VI, Fig. 4–Fig. 5]。
  - **显式前置条件**：DFIG 忽略磁饱和、开槽、磁滞/涡流损耗与温升 [pdf:p2 Sec. II-A]；NEON 仅支持 32b 浮点 [pdf:p3 Sec. IV-A]；控制器按额定轴速 157.1 rad/s ±30% 验证 [pdf:p3 Sec. II-B, Fig. 2]。
  - **本文未涵盖或未报告**：无双核+PL 闭环 HIL 实测及示波器波形（Fig. 2 为仿真）[pdf:p2–p3]；未给电机/负载/控制器参数值 [pdf:p3–p4]；未评测 FPGA 32b 浮点或定点（结论仅定性提及定点降耗时）[pdf:p5–p6]；未披露 HLS directives、Tustin 方案 1 周期与 Fig. 4/5 精确资源表 [pdf:p5–p6]；未报误差测试 ARM 步长 Ts、误差定义与分状态误差，以及布线后 Fmax 与功耗 [pdf:p4–p5]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - **电磁与机械模型** [pdf:p2 Eq. (1)–(3)]：dq 电压-磁链式与 ωr=ωs−pΩ 化为 di/dt=(1/σ)Ai+(1/σ)Bv，σ=(LrLs−Msr²)/(LrLs)；4×4 矩阵 A 含 −Rs/Ls、−Rr/Lr、频差交叉与 ±pΩMsr/Ls,r 项，B 对角 [1/Ls,1/Ls,1/Lr,1/Lr]、副对角 −Msr/(LsLr)（完整阵见原图，文本层错排）。机械与转矩：dΩ/dt=−(B/J)Ω+(Tm−Te)/J；Te=Msr(ird·isq−irq·isd)。
  - **离散格式（dx/dt=Ax+Bu）** [pdf:p3 Eq. (4)–(5)]：Euler 为 xk=(I+TsA)x(k−1)+TsBu(k−1)；Tustin 原式作 xk=M[I+(Ts/2)A]x(k−1)+MBTs(u(k−1)+uk)，M=[I−(Ts/2)A]⁻¹（原稿 Eq. (5) 未写 1/2，Sec. III 未显式带 1/σ）。
- **实验配置**：ZedBoard（Zynq Z-7020）：双核 Cortex-A9 @ 667 MHz（VFPv3+NEON）、512 MB RAM；Artix-7 级 PL（85K LC、106,400 FF、220×18×25b DSP、560 KB BRAM、53,200 LUT，100 MHz/10 ns）[pdf:p1 Sec. I] [pdf:p4–p5 Sec. IV-D, Sec. V-A]。6 输入（vsd,vsq,vrd,vrq,Ω,Tm）、6 输出（isd,isq,ird,irq,Ω,Te）、10 常量（Rs,Ls,Rr,Lr,Msr,B,J,p,ωs,Ts）[pdf:p4 Sec. IV-C]。gcc：`-O0`、`-O3`；`-O3a/b/c` 于 `-O3 -mcpu=cortex-a9` 分加 `-mfpu=vfpv3 -ffast-math`、`-mfpu=neon -ffast-math`、无附加项 [pdf:p4 Sec. IV-D-1]。基线：Simulink 连续模型（2 μs 定步长、ODE4、双精度、1.5 s）[pdf:p4–p5 Sec. IV-D-3]。
- **核心量化表**：

| 指标 | 项目 | 量化结果（来源页） |
|---|---|---|
| 运算量 | ADD/SUB/MUL/DIV | Euler 25/6/40/2；Tustin 152/46/324/2（求逆 43/40/212/1、乘 64/0/64/0）[pdf:p4 Table II] |
| FPU 周期 | 吞吐/延迟(SP;DP) | VADD/VSUB 1/4;1/4；VMUL 1/5;2/6；VMLA 1/8;2/9；VDIV 10/15;20/25；VSQRT 13/17;28/32 [pdf:p4 Table I] |
| HLS 64b | 延迟/DSP/FF/LUT | DADD & DSUB 4/3/445/1149；DMUL 5/11/317/578；DDIV 30/0/3211/3658 [pdf:p5 Table V] |
| ARM 耗时 | 667 MHz 最优单步 | Tustin 64b(`-O3b`) 1.891 μs、32b(`-O3c`) 1.713 μs；Euler 64b/32b(`-O3c`) 0.372/0.367 μs [pdf:p4 Table III] |
| ARM 内存 | 总计(text/data/bss,B) | Tustin 64b 123228(93276/3280/26672)、32b 122908(93500/2896/26512)；Euler 64b 120648(91208/2768/26672)、32b 120532(91380/2640/26512)[pdf:p5 Table IV] |
| 平均误差 | 对 Simulink 误差 | 32b Euler 1.1%–0.3%、Tustin 0.23%–0.1%；64b Euler 0.06%–0.016%、Tustin 0.014%–0.0016% [pdf:p5 Sec. IV-D-3] |
| FPGA 64b | 100 MHz 延迟/II | Euler No.1 142/143、No.2 117/118(1.17 μs)、No.3–5 298/299 [pdf:p5 Table VI]；Tustin No.2 223/224(2.23 μs)，No.1 未报 [pdf:p5–p6 Sec. V-B] |

- **原稿微差注记**：① 原文多用欧式逗号小数点（1,891、1,17、2,23）与点号千位分隔（106.400、53.200），表内已规范 [pdf:p4–p6]；② Sec. V-B [pdf:p6] 比对 FPGA 64b Tustin（2.23 μs）与 ARM 引 1.713 μs（实为 ARM 32b，64b 为 1.891 μs）；Sec. VI [pdf:p6] 称 Tustin 慢 4.6 倍（0.367 vs 1.713 μs）亦取 32b（64b 约 5.08 倍）；③ Sec. V-B [pdf:p5] 称 Fig. 4 含延迟，实则仅画资源占比 3D 柱图，延迟/II 列于 Table VI [pdf:p5]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与资产 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、摘要、Sec. I | 题名、作者单位、版权与页码 4772；Zynq-7000 选型与双路径目标 | 核对出处与立意 |
| [pdf:p2] | Sec. II、II-A、Eq. (1)–(3) | 孤岛 DFIG 与 PS/PL 分工；4 条假设；完整 4×4 矩阵 A、B 与转矩式 | 复核矩阵 A（错排）与假设 |
| [pdf:p3] | Fig. 1–2、Sec. II-B、III、IV-A、Eq. (4)–(5) | 间接矢量控制框图；±30% 变速波形；Euler/Tustin 式；NEON 限制 | 看控制框图、波形与 Eq. (5) |
| [pdf:p4] | Table I–III、Fig. 3、Sec. IV-B–D | VFPv3 周期、运算量、5 档编译优化柱图与 ARM 最优耗时 | 核对 `-O0`–`-O3c` 加速趋势 |
| [pdf:p5] | Table IV–VI、Fig. 4、Sec. IV-D-3、V-A–B | ARM 内存与误差；Z-7020 规格、HLS 算子、Euler 资源柱图与周期 | 核对 HLS 代价与 Euler 权衡 |
| [pdf:p6] | Fig. 5、Sec. V-B、VI、Ref. [1]–[20] | Tustin 资源柱图与方案 2 周期（223/224）；结论（推荐 ARM 64b）与引文 | 看 Fig. 5、跨位宽对比与引文 |
