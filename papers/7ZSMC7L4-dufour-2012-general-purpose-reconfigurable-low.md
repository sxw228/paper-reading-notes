# General-Purpose Reconfigurable Low-Latency Electric Circuit and Motor Drive Solver on FPGA

**作者**：Christian Dufour, Sébastien Cense, Tarek Ould-Bachir, Luc-André Grégoire, Jean Bélanger
**出处**：IECON 2012 (IEEE), pp. 3073–3081
**年份**：2012
**DOI**：10.1109/iecon.2012.6389407
**Zotero key**：7ZSMC7L4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：电机控制器采样常 <25 µs、PWM >10–20 kHz，HIL 需将延迟压至控制器步长的 1/2–1/10；监测门极响应及混动车驱动场景要求含 DAC 延迟 <2 µs 或近 2 µs [pdf:p1]。CPU 仿真难 <5 µs 且受 I/O 延迟制约；手工 FPGA 建模受限于 ISE 离线仿真慢（1 ms 需 1–10 h）、大芯片编译 >1 h 且难调试、定点定标易错及隐式求解器难复用 [pdf:p1–p2]。本文提出通用可重构 FPGA 求解器 eHS，依 9 项需求在免重编译比特流下实现亚微秒浮点仿真 [pdf:p2–p3]。

**方法机制**：
- **预布线与三总线**：片上预布线 ANECS、电机（IM/PMSM/SM/SRM）、变换器（两电平/三电平 NPC/Boost）、PWM、旋变、I/O 及板间链路 [pdf:p3]。模块按显式因果信号流经三总线互联：RT-LAB CPU 初始化总线凭模型/实例标签加载或在线改参；单精度浮点与数字总线经全局多路选择器按“数值+UID”有序组播，依网表订阅 [pdf:p3–p4]。
- **ANECS 与 FAMNM**：读 SimPowerSystems/EMTP-RV/SPICE 网表，解 R/L/C 与理想开关/IGBT/MOSFET/GTO/晶闸管/二极管，改拓扑或参数仅重载网表 [pdf:p3–p4]。用固定导纳矩阵节点法（FAMNM）与后向欧拉离散，断态等效电容 $C$、通态等效电感 $L$，导纳矩阵恒定，消除开关组合存储限制 [pdf:p3]。
- **专用库与状态机**：内置 4 状态状态空间双向 Boost（理想开关，含电感损耗、电容 ESR 与电流负载）、经典节点法两电平逆变器带 LC 滤波器 [pdf:p3] [pdf:p6–p7]，及 JMAG-RT（v10.5+）/MotorSolve FEA PMSM（VDQ 稳态饱和查表；SH 以 3-D 表存微分电感、总磁链与转矩，含开槽与齿槽转矩，兼具稳态与动态精度）[pdf:p3] [pdf:p7]。浮点模块按状态机实现，延迟等于步长 [pdf:p8]。
- **四步验证流**：图形仿真→网表→MATLAB m-file 离线仿真（较 System Generator ≥100×，校验 $g$ 并格式化数据）→FPGA 运行，配 I/O 与 5 ns LabVIEW 虚拟示波器 [pdf:p4]。

**精确边界条件**：
- **已验证范围**：ML605（Virtex-6）完成 ANECS 整流器/单向 DCM Boost、双向 Boost 示波器实测及 SimPowerSystems 对照，及 JMAG-RT 10.5 SH PMSM 片上验证（≤2 台/芯片）[pdf:p5–p7]；报 6 类模块延迟（100–500 ns）与 [3] 逆变器 HIL 延迟（1.5–3.5 µs）[pdf:p8]。现行 ANECS 支持 ≤24 开关与 R/L/C，步长 100 ns–1 µs [pdf:p3]。
- **显式前置条件**：FAMNM 切换耗散 $\frac{1}{2}Li^2$ 或 $\frac{1}{2}Cv^2$，高频下须 <1 µs 步长抑损并保后向欧拉精度 [pdf:p1] [pdf:p3]；互联须显式因果；新增自定义硬件模块仍需重编译 [pdf:p3–p4] [pdf:p8]。
- **本文未涵盖或未报告**：96 元件 ANECS、VDQ PMSM、浮点 SRM/SRM 逆变器、感应电机、三电平 NPC 与 OP7000 多 FPGA 均在设计/规划中，无实测 [pdf:p3] [pdf:p7–p8]。未报芯片后缀、主频、LUT/FF/BRAM/DSP 占用、定量误差、D/A 比例、ANECS 实测 $g$ 值、双向 Boost 寄生电阻及 SH 实测波形与 3-D 表容量 [pdf:p5–p8]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：① FAMNM（Eq. (1)）[pdf:p3]：$g=C/h=h/L$（$h$ 步长，$g$ 用户选定；$h=1\ \mu\text{s},g=1\Rightarrow C=1\ \mu\text{F},L=1\ \mu\text{H}$）。② PMSM（Eq. (2)–(3)）[pdf:p7]：$I_{abc}=[L_{abc}(\theta)]^{-1}\{\int(V_{abc}-RI_{abc})dt-\psi_{abc}\}$，$T_e=pp[\psi i_q+(L_d-L_q)i_di_q]$（SH 为微分电感与总磁链，VDQ 仅永磁磁链；正交归一化 Park 变换无 $3/2$）。③ 三相逆变器 FAMNM 损耗（Appendix I）[pdf:p9]：$P_{on}=6\cdot 0.5\cdot CV_{dc}^2f_{pwm}$，$P_{tot}=3f_{pwm}(CV_{dc}^2+LI_{eff}^2)=3f_{pwm}h(gV_{dc}^2+I_{eff}^2/g)$（设 $K=f_{pwm}/f_{load}$ 为整数，$I_{eff}$ 为 RMS 电流）。

**实验配置**：ML605（Virtex-6），离线基准 SimPowerSystems，D/A 接示波器（1 MSa/s–8 GSa/s）与 5 ns 虚拟示波器 [pdf:p4–p8]。① ANECS 整流器：1 kHz 100 V，RL $1\ \Omega$/1 mH，缓冲 $100\ \Omega$/100 nF [pdf:p5]；② ANECS 单向 DCM Boost：100 V，2 kHz，duty 0.1，25 µH/200 µF/$50\ \Omega$ [pdf:p5–p6]；③ 双向 Boost：200→300 V，50 kHz，duty 0.5，25 µH/200 µF/$50\ \Omega$/10 A，死区 0.1/2 µs [pdf:p6–p7]。下表模块延迟均取自 Table I（ML605，延迟=步长）[pdf:p8]：

| 模块 / 测试项 | 报告数值 | 补充实测与来源 |
|---|---|---|
| ANECS 整流器 / Boost | 270 / 110 ns | Fig. 8 CH1 2.006 kHz/3.00 V，CH2 均 4.22 V（4.04–4.44 V）[pdf:p6] [pdf:p8] |
| 双向 Boost（状态空间） | 100 ns | 阶跃 CH1 $V_{\max}$：0.1 µs 死区 7.027 V，2 µs 死区 6.006 V [pdf:p6] [pdf:p8] |
| JMAG-RT 10.5 PMSM（SH / VDQ） | 400–500 / 100–150 ns | SH ≤2 台/芯片；正文称 VDQ 正设计中 [pdf:p7–p8] |
| 两电平逆变器带 LC 滤波器 | 150 ns | 经典节点法全排列预计算 [pdf:p7–p8] |
| 逆变器 HIL 端到端延迟 | 1.5–3.5 µs | [3] 模型门极→模拟输出实测，抖动因门极与 DAC 不同步 [pdf:p8] |
| ANECS 容量 / 加速 / 多板规划 | 24 开关与 RLC（规划 96）；≥100×；5 Gbit/s（8 板） | 步长 100 ns–1 µs；m-file 相对 SysGen；OP7000 GTX+Aurora [pdf:p3–p4] [pdf:p8] |

**原稿口径微差**：① 整流器源电感 Fig. 3 标 `0.1uH` 且无缓冲，正文写 `0.1 mH` 且含缓冲；Fig. 5 图题印 `Inverter input voltage and load voltage`（实测为整流器）[pdf:p5]。② Structure Sec. B 称 `PMSM and SRM are available`，Upcoming Sec. A 将浮点 SRM 列 2012 年底前计划；Achieved Sec. C 称 VDQ 正设计，Table I 列 100–150 ns [pdf:p3] [pdf:p7–p8]。③ Appendix I 关断求和项印 $\sqrt{2}I_{eff}\cos^2(2\pi k/K)$（缺平方与 $1/K$），下式改记 $E_{off}=6\cdot 0.5\cdot Lf_{pwm}I_{eff}^2$ 并入 $P_{tot}$；末句称 $g$ 为 `discrete resistance value`，Eq. (1) 称 `discrete admittance` [pdf:p3] [pdf:p9]。另 Fig. 1 印 `DIGINAL INPUT`、Sec. D 印 `MANMN`、Requirements 8 自指 `1 to 8` [pdf:p2–p3] [pdf:p7]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容 | 直看场景 |
|---|---|---|---|
| `[pdf:p1]` | Title, Abstract, Intro | 题名作者版权（印刷 3073）；<25 µs 采样、>20 kHz PWM、<2 µs 延迟动机 | 核对元数据与动机 |
| `[pdf:p2]` | Difficulties；Requirements | FPGA 4 类开发障碍与 eHS 9 项需求 | 回查 9 项需求 |
| `[pdf:p3]` | Structure；Fig. 1；Eq. (1) | Fig. 1 全局架构；Eq. (1) FAMNM；24 开关与库 | 查验框图与 Eq. (1) |
| `[pdf:p4]` | Sec. D–E；Flow；Fig. 2 | 三总线组播互联；Fig. 2 四步流与 ≥100× 加速 | 核对互联与流程 |
| `[pdf:p5]` | Achieved (A)；Fig. 3–6 | Fig. 3 整流器；Fig. 4 SPS；Fig. 5–6 示波器 | 核验 0.1 µH/0.1 mH |
| `[pdf:p6]` | Boost；Sec. B；Fig. 7–11 | Fig. 7–8 DCM 读数；Fig. 9–11 双向死区实拍 | 查验 DCM 与死区 |
| `[pdf:p7]` | Fig. 12；Sec. C–D；Fig. 13；Eq. (2)–(3) | Fig. 12 仿真；Eq. (2)–(3) PMSM；Fig. 13 3-D 表 | 核对 Boost 与电机式 |
| `[pdf:p8]` | Sec. E；Upcoming；Table I；Fig. 14–15 | Table I 延迟；Fig. 14 HIL 实拍；Fig. 15 OP7000 | 查验延迟与多板图 |
| `[pdf:p9]` | Conclusion；Appendix I；Refs | 总结；Appendix I 损耗推导；11 篇文献（印刷 3081） | 核对损耗排印与引文 |
