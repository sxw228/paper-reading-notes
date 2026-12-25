# Review of Methods to Accelerate Electromagnetic Transient Simulation of Power Systems

**作者**：Sunil Subedi, Manisha Rauniyar, Saima Ishaq, Timothy M. Hansen, Reinaldo Tonkoski, Mariko Shirazi, Richard Wies, Phylicia Cicilio
**出处**：IEEE Access, Vol. 9, pp. 89714–89731
**年份**：2021
**DOI**：10.1109/access.2021.3090320
**Zotero key**：W8X3ZHAV
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：18 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**问题**：风电、光伏、HVDC、FACTS 与储能等电力电子（PE）设备高渗透形成变流器主导电力系统（CDPS），引发低惯量、强非线性、控制器/PWM 时延致谐振失稳、异频开关谐波及次/超同步振荡 [pdf:p2–p3 Sec. I–II]。正序/RMS 暂态稳定（TS）仅计基频；全网电磁暂态（EMT）需 ns–µs 步长，大网开销过高 [pdf:p2 Sec. I]；[pdf:p7–p8 Sec. V-A]。本文从系统等值、仿真方法与硬件加速三线综述 EMT 加速方案 [pdf:p1 Abstract]；[pdf:p13 Fig. 11]。

**方法机制**：
1. **系统等值（Sec. III）**：精细建内部研究区、化简外部系统 [pdf:p3 Sec. III]。高频等值（HFE）由端口导纳建有理函数或递归卷积集总模型，分 FDNE（矢量拟合转 RLC）、TLNE（简线表层+低阶 FDNE 深层）与 M-TLNE（恒阻表层+端口一阶有理函数）[pdf:p3–p5 Sec. III-A]；低频等值（LFE）保留 0–2 Hz 机电模态，含模态法、同调聚合与仿真/PMU 最小二乘辨识 [pdf:p5–p6 Sec. III-B]；宽频带等值兼顾低高频，常配实时仿真器 [pdf:p6 Sec. III-C]。
2. **动态相量（DP）与联合仿真（Secs. IV–V）**：DP/移频分析（SFA）基于广义平均以电气量作状态变量，将 $\omega_s$ 附近带通谱移至 0 Hz 以放宽步长，并衍生 EMT/DP 切换频率自适应及波形-相量同步时域变换（混合 MMC）[pdf:p6–p7 Sec. IV]。TS-EMT 内区 EMT、外网 TS，经边界等值交互，难点含边界划分（高 PE 无通用法）、等值模型（FDNE 在非对称故障/高阶下易失稳；多端口戴维南需缓冲区）、数据互转（RMS/滤波/FFT/最小二乘，强非线性用不动点或牛顿迭代）与串/并行/混合协议（并行用前步更新引入误差）[pdf:p7–p9 Sec. V-A]。DP-EMT 与 TS-DP/SFA-EMT 多速率求解用 DP 缓冲削弱时延；谐波交互用稳态线性化谐波状态空间（HSS）或支持故障大信号的谐波相量域，另提 DOE HELICS [pdf:p9–p10 Sec. V-B]。
3. **硬件加速（Sec. VI）**：并行计算经行波解耦、节点分裂、MATE 与线性/非线性细粒度划分映射至多核/GPU（适于 MMC、器件级与动态并行变步长）[pdf:p10–p11 Sec. VI-A]。实时仿真须满足 $T_e \le t_n$ 且同步挂钟，含研发软件 HIL、定/变步长、纳秒级且与 CPU 协同的 FPGA（HDL/HLS 建模难）及 GPU 平台 [pdf:p10–p12 Sec. VI-B]。

**边界与未报告项**：纯综述（140 篇文献），未作新算例或实测 [pdf:p1 Abstract]；[pdf:p14–p18 References]；两处排除实物接入的 PHIL/CHIL [pdf:p10 Sec. VI]；[pdf:p12 Sec. VI-B]。原文指明边界划分无通用法、变步长 EMT 限小研究区且处早期、多速率 DP-EMT 与谐波相量仍在演进、多软件耦合难 [pdf:p8 Sec. V-A1]；[pdf:p13–p14 Sec. VII]。商业实时机规格、FPGA 资源/主频及同基准误差/加速比横评原文未报告 [pdf:p8 Table 3]；[pdf:p10–p12 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

**关键公式与量化**：
- HFE/FDNE：$[Y][V]=[I]$，$f_{\text{fit}}(s)=c_0+\sum_{i=1}^{N}\frac{c_i}{s-a_i}$（$2N+1$ 参数，矢量拟合）[pdf:p4 Eqs. (1)–(2)]。
- SFA/DP：$u(t)=u_I(t)\cos(\omega_s t)-u_Q(t)\sin(\omega_s t)$，$z(t)=U(t)e^{j\omega_s t}$，$U(t)=z(t)e^{-j\omega_s t}=u_I(t)+ju_Q(t)=u(t)+jH[u(t)]$，$H(u(t))=\frac{1}{\pi}\int_{-\infty}^{+\infty}\frac{u(\tau)}{t-\tau}d\tau$，$u(t)=\operatorname{Re}[U(t)e^{j\omega_s t}]$ [pdf:p6–p7 Eqs. (3)–(9)]。
- 实时与频段/步长（引自所引文献）：实时需 $T_e \le t_n$（$T_e > t_n$ 超步致误）[pdf:p11 Fig. 9]；LFE 0–2 Hz [pdf:p5 Sec. III-B]、M-TLNE 简表层 0–150 Hz [pdf:p5 Sec. III-A3]、基频 50–60 Hz [pdf:p6 Sec. IV]、Fig. 1 示 EMT 覆 1 Hz–MHz（次同步、间谐波、控制失稳、传统/PWM 谐波）而 RMS 限低频 [pdf:p2 Fig. 1]；TS 数 ms、EMT 数 ns–µs [pdf:p8 Table 3]；实时 EMT（[101]）2 kHz 用 30–50 µs、10 kHz 用 10 µs、PWM 载波 $\le 10$ kHz 无插值 250 ns / 有插值 10 µs，FPGA 达 ns 级，变步长 ms–s [pdf:p12 Sec. VI-B]；[111] GPU-EMT 风电较 CPU 提速 $>10\times$ [pdf:p11 Sec. VI-A]。

**嵌入图表汇总（Table 1–3、Fig. 11）**：

| 路线 / 方法 | 场景与代表工具 | 优势与原文局限 | 证据页 |
|---|---|---|---|
| **HFE（FDNE/TLNE/M-TLNE）** | 单/多端口、高频 PE/变压器、多电平交直流与实时仿真 | TLNE 免优化且无源性/收敛佳；M-TLNE 固有稳定、省统计耗时；限高频振荡 | [pdf:p5 Table 1]；[pdf:p13 Fig. 11] |
| **LFE（模态/同调/量测）** | 调度暂态、主动解列、元件校验与实时监测 | 降维灵活、在线监测；仅含 0–2 Hz 机电振荡 | [pdf:p6 Table 2]；[pdf:p13 Fig. 11] |
| **宽频带等值** | 多母线宽频带 EMT 实时仿真 | 兼具效率与精度；硬件昂贵 | [pdf:p6 Sec. III-C]；[pdf:p13 Fig. 11] |
| **TS vs. EMT** | TS（ms，平衡正序基频：OpenDSS/InterPSS/CYME/PowerWorld/PSSE/PSLF/PowerFactory/ePHASORsim）暂态/互联/调压规划；EMT（µs，不平衡三序全频：EMTP-RV/PSCAD/PLECS/eMEGAsim/MATLAB/ETAP）故障定级/电能质量/保护/绝缘/孤岛 | TS 高效缺开关谐波；EMT 高精度难扩至大网 | [pdf:p8 Table 3] |
| **DP / EMT-TS / EMT-DP** | DP 加速时域；EMT-TS 规划运行；EMT-DP 谐波主导 CDPS | DP 慢于 TS；EMT-TS 有交互时延误差；EMT-DP 免 FDNE 但双接口（EMT-DP/DP-TS）增耗时 | [pdf:p13 Fig. 11] |
| **并行 / 实时** | 并行提速离线/混合；实时覆研发至运行（模拟→混合→定制→超算→COTS→FPGA→GPU） | 并行免模型简化但搭建繁重；实时同步挂钟但设备昂贵 | [pdf:p10 Fig. 8]；[pdf:p13 Fig. 11] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容与看图建议 |
|---|---|---|
| [pdf:p1] | 首页、Abstract、术语 | 作者机构、DOE DE-SC0020281、术语（CDPS–PE） |
| [pdf:p2] | Sec. I、Fig. 1 | 术语（PV–TS）、动机；看 **Fig. 1** 核 1 Hz–MHz 边界 |
| [pdf:p3] | Sec. II–III | 导览、CDPS 谐振/时延失稳、内外分区 |
| [pdf:p4] | Eqs. (1)–(2)、Fig. 2 | 导纳与 FDNE 公式；看 **Fig. 2** 核 TLNE 分层 |
| [pdf:p5] | **Table 1**、Fig. 3、III-B | 必看 **Table 1**（嵌入图）与 **Fig. 3**（M-TLNE） |
| [pdf:p6] | **Table 2**、Eqs. (3)–(6) | 必看 **Table 2**（嵌入图）；宽频等值与 SFA |
| [pdf:p7] | Eqs. (7)–(9)、Fig. 4、V | 希尔伯特/逆变换；看 **Fig. 4** 核 $\pm\omega_s/\Delta\omega$ |
| [pdf:p8] | **Table 3**、Fig. 5、V-A1 | 必看 **Table 3**（嵌入图）与 **Fig. 5**（TS-EMT） |
| [pdf:p9] | V-A2–A4、Figs. 6–7 | 等值/相量提取；看 **Figs. 6–7** 核串/并行步序 |
| [pdf:p10] | V-B、VI、Fig. 8 | DP-EMT/HSS/谐波相量/HELICS；看 **Fig. 8**（演进） |
| [pdf:p11] | VI-A–B、Fig. 9 | 并行、GPU（$>10\times$）；看 **Fig. 9**（$T_e \le t_n$/overrun） |
| [pdf:p12] | VI-B、Fig. 10、VII | 看 **Fig. 10**（HIL）；核 30–50/10 µs、250 ns、FPGA/GPU |
| [pdf:p13] | **Fig. 11**、VII | 必看 **Fig. 11**（嵌入图，CDPS 三路线总图） |
| [pdf:p14] | VII–VIII、Refs [1]–[12] | 瓶颈、结论、致谢与参考文献起始 |
| [pdf:p15–p18] | Refs [13]–[140]、简历 | 140 篇文献与八位作者简历（p18） |
