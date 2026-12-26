# Dynamic Phasors to Enable Distributed Real-Time Simulation

**作者**：Markus Mirz, Abouzar Estebsari, Francesco Arrigo, Ettore Bompard, Antonello Monti
**出处**：IEEE 会议论文（DOI 标识 ICCEP 2017；源 PDF 首页仅印 ©2017 IEEE，ISBN 978-1-5090-4682-9，印刷页 139–144）
**年份**：2017
**DOI**：10.1109/iccep.2017.8004805
**Zotero key**：R3MQR48W
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：跨广域网（WAN）地理分布式电力系统实时仿真（含 HIL 与多实验室共享）受制于大往返时延 RTT（泛欧数十 ms、欧美 >100 ms；>10 ms 延迟可致常规 EMT 大误差或失稳）[pdf:p1 Sec. I] [pdf:p3 Sec. III] [pdf:p4 Sec. V-A]。商用 EMT（RTDS、OPAL-RT eMEGAsim，默认 50 μs）受采样定理约束须覆盖至少 50/60 Hz 两倍频，难无补偿每步交换；传统复相量（OPAL-RT ePHASORsim）频点固定，不支持频控/频稳研究 [pdf:p2 Sec. II-C] [pdf:p3 Sec. III]。既有“本地 EMT + 接口提取动态相量”方案 [1][8] 计算重且削弱接口透明性 [pdf:p3 Sec. III] [pdf:p4 Sec. V]。
- **方法机制**：
  - **全域动态相量与频移**：全系统直接以动态相量（时变傅里叶系数）求解 [pdf:p4 Sec. V]，将中心频率 $\omega_c$（如 50 Hz）窄带内实值带通信号 $X_{bp}$ 频移至基带 $X_{bb}$，降低最高频率并把步长放宽至毫秒乃至数十毫秒，同时保留频偏动态 [pdf:p2 Sec. II-C] [pdf:p4 Sec. V-A, Fig. 2]。
  - **求解与插值重构**：由傅里叶微分性质导出动态相量状态方程与电感基波模型，在 RWTH Aachen 大学 ACS 自研等效电阻伴随法求解器中仿真，电压源内部转诺顿等效 [pdf:p1 Sec. I] [pdf:p4–p5 Eq. (1)–(7), Sec. V-B]。大步长还原时域波形时，先对基波动态相量实虚部分别线性插值，再频移回 50 Hz 取实部 [pdf:p5 Sec. V-B]。
  - **RE-SERVE 泛欧用例**：欧盟 H2020 RE-SERVE（Grant 727481）规划经 VILLASnode 与 Web 互联 RWTH、POLITO、UPB、UCD 四校实验室，仅换 WAN 边界量保数据机密；动态相量节点间免去相量提取，局部子网可经接口耦合 RTDS/OPAL-RT [pdf:p1 脚注] [pdf:p3–p4 Sec. IV, Fig. 1]。
- **精确边界条件**：
  - **已验证范围**：仅单相线性串联 RL 线路配阻性负载算例，在 50 μs–40 ms 步长下对比 EMT 与基波（$k=1$）动态相量（含/不含插值）的 $V_{Load}$ 波形及 MSE（含负载与频偏阶跃）[pdf:p5–p6 Sec. V-B, Fig. 3–6, Table I]。
  - **显式前置条件**：关注频率须集中在中心频率附近窄带内 [pdf:p4 Sec. V-A]；数十毫秒步长仅适于暂态不过快的系统 [pdf:p5 Sec. V-B]；大步长正弦重构须先实虚部插值再频移 [pdf:p5 Sec. V-B]。
  - **本文未涵盖或未报告**：实时执行与分布式并行实测（结论明示第 V 节求解器实时能力仍在添加、并行仿真属下一步计划 [pdf:p6 Sec. VI]，图 1 为规划架构 [pdf:p3–p4 Sec. IV]）；多节点电网、三相不对称、电力电子开关及高次谐波（$k\neq 1$）算例；数值积分格式、单步耗时/实时裕度、硬件平台、插值采样率、MSE 公式与单位及真实 WAN 时延/丢包实测，原文均未报告 [pdf:p5–p6 Sec. V-B–VI]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**（$\tau\in(t-T,t]$，$\omega_s$ 为基波角频率）[pdf:p4–p5 Eq. (1)–(7)]：
  - $x(\tau)=\sum_k X_k(t)e^{jkw_s(\tau)}$，$X_k(t)=\langle x\rangle_k(t)=\frac{1}{T}\int_{t-T}^{T}x(\tau)e^{-jkw_s(\tau)}d\tau$ [pdf:p4 Eq. (1)–(2)]。（注：Eq. (1)–(2) 印作 $w_s$ 而后文印作 $\omega_s$；Eq. (2) 积分上限印作 $T$，而前文区间为 $\tau\in(t-T,t]$ [pdf:p4–p5]。）
  - $\frac{d}{dt}\langle x\rangle_k(t)=\langle\frac{d}{dt}x\rangle_k(t)-jk\omega_s\langle x\rangle_k(t)$；$\frac{d}{dt}x=f(x,u)\Rightarrow\frac{d}{dt}\langle x\rangle_k=\langle f(x,u)\rangle_k-jk\omega_s\langle x\rangle_k$ [pdf:p5 Eq. (3)–(5)]。
  - 电感基波：$\frac{d}{dt}i=\frac{1}{L}v\Rightarrow\frac{d}{dt}\langle i\rangle_1=\frac{1}{L}\langle v\rangle_1-j\omega_s\langle i\rangle_1$ [pdf:p5 Eq. (6)–(7)]；频移图标注 $X_{bb}=X_{bp}(j\omega-j\omega_c)$ [pdf:p4 Fig. 2]。
- **实验配置与基线**：单相源峰值 $V_{Source}=1$ kV、内阻 $R_{Source}=1\ \Omega$（诺顿等效；图 3 未单绘 $R_{Source}$）、$R_{Line}=1\ \Omega$、$L_{Line}=100$ mH、$R_{Load}=100\ \Omega$，观测 $V_{Load}$ [pdf:p5 Sec. V-B, Fig. 3]。工况：0.2 s 时 $R_{Load}\to 50\ \Omega$，0.4 s 时源频 50→45 Hz；展示 0.1–0.5 s [pdf:p5–p6 Fig. 4–6]。对比未插值/线性插值 `EMT` 与回移 50 Hz 的 `DP`（图注 `DP shift`），另绘 `DP abs` 与 `Ref`；50 μs `EMT` MSE 为 `0`（公式与量纲未单列）；口径微差：正文称步长 `50 μs`–`45 ms`，Table I 仅列至 `40 ms`（缺 `45 ms` 行）[pdf:p5 Sec. V-B, Table I]。
- **核心量化表（Table I：$V_{Load}$ 均方误差 MSE，原文未标量纲）[pdf:p5 Table I]**：

|步长|EMT|EMT interp.|DP|DP interp.|
|---|---|---|---|---|
|50 μs|0|-|0.3973E−4|-|
|1 ms|105.6141|138.9220|97.0038|110.7485|
|5 ms|7.9126E+3|2.1133E+4|2.0867E+3|588.3851|
|10 ms|2.5305E+5|2.2442E+5|5.7648E+3|914.9802|
|15 ms|3.8408E+5|4.5783E+5|1.2080E+4|2.0503E+3|
|20 ms|2.4815E+5|1.0170E+6|1.6898E+4|3.1879E+3|
|25 ms|1.5840E+5|5.6950E+5|1.7379E+4|3.9371E+3|
|30 ms|1.4264E+5|3.1919E+5|2.6352E+4|3.2719E+3|
|35 ms|3.6699E+5|4.7725E+5|2.9534E+4|3.4567E+3|
|40 ms|2.6983E+5|0.9913E+6|2.8822E+4|3.6437E+3|

- **量化要点**：50 μs 下 DP 与 EMT 近乎一致（`0.3973E−4`）；步长 $\ge 5$ ms 时 DP 误差远低于 EMT，`DP interp.` 在 5–40 ms 维持 `588.3851`–`3.9371E+3`，而 20 ms `EMT interp.` 达 `1.0170E+6` [pdf:p5 Table I]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|章节与核心资产|展示内容|建议直看场景|
|---|---|---|---|
|`[pdf:p1]`|题名、Abstract、Sec. I–II-A、脚注|原题、RWTH/POLITO 署名、H2020 727481 脚注、HIL 动机与放大步长思路|核对题名、资助号与动机|
|`[pdf:p2]`|Sec. II-A（续）、Sec. II-B–C|分布式实时仿真五项优势；动态相量综述；RTDS/OPAL-RT 域模型对比|核对分布式收益与商用边界|
|`[pdf:p3]`|Sec. III–IV、RE-SERVE 脚注|>10 ms 延迟制约；本地 EMT+接口提取 [1][8] 局限；RE-SERVE 泛欧用例|核对接口提取与全域 DP 分野|
|`[pdf:p4]`|Fig. 1–2、Sec. IV（续）、Sec. V–V-A、Eq. (1)–(2)|Fig. 1 四校 VILLASnode/Web 与 RTDS/OPAL-RT 架构；Fig. 2 频移图（乱码）；Eq. (1)–(2)|直看四校拓扑、Fig. 2 与 Eq. (2)|
|`[pdf:p5]`|Fig. 3–4、Eq. (3)–(7)、Sec. V-B、Table I、Sec. VI|Fig. 3 RL 电路；Eq. (3)–(7)；算例工况；Fig. 4 50 μs 波形；Table I 全 MSE|核对 $R_{Source}$、Table I 与 45 ms 缺行|
|`[pdf:p6]`|Fig. 5–6、Sec. VI（续）、References [1]–[22]|Fig. 5/6 20 ms 插值前后波形（`EMT`/`DP shift`/`DP abs`/`Ref`）；实时/并行现状声明；文献|比对 20 ms 波形与阶段声明|
