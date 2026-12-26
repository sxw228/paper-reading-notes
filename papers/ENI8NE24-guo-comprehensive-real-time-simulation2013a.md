# Comprehensive Real-Time Simulation of the Smart Grid

**作者**：Feng Guo, Luis Herrera, Robert Murawski, Ernesto Inoa, Chih-Lun Wang, Philippe Beauchamp, Eylem Ekici, Jin Wang
**出处**：IEEE Transactions on Industry Applications, Vol. 49, No. 2, pp. 899–908 (March/April 2013)
**年份**：2013
**DOI**：10.1109/tia.2013.2240642
**Zotero key**：ENI8NE24
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：智能电网实时仿真面临两重瓶颈：大量高频 PWM 器件使离线仿真耗时且缺硬件接口，现有实时仿真器难兼顾开关规模与 10 kHz 频率 [pdf:p1 Sec. I]；分布式保护与控制依赖通信网，黑盒固定时延无法刻画争用接入下的非线性延迟激增与动态重构 [pdf:p1–p3 Sec. I–II]。

**方法机制**：
1. **通信分组分析**：针对 20 节点经 IEEE 802.11 CSMA/CA 接 AP 再连微电网控制中心（MCC），用非饱和服务率与 M/M/1 排队对比单组（$K=1$）与 $K$ 分组时隙轮询时延；因多跳解析缺紧致界，转用离散网络仿真器联合电力实时仿真 [pdf:p2–p3 Sec. II]。
2. **高频多开关电力仿真**：多台 Linux Opal-RT 仿真器高速互联，结合 RT-EVENTS+FPGA 步长内插值（或高速开关直建 FPGA）、State Space Nodal（SSN）解耦矩阵缓解 $O(2^N)$ 逆矩阵增长，及多核子系统并行同步 [pdf:p3 Sec. III]。
3. **墙钟联合仿真**：Simulink 电力模型运行于实时仿真器，另两台 PC 分跑 OPNET（SITL）与 MCC；仿真器用 Linux C 代码经以太网收发 TCP/UDP 报文，OPNET 按源 IP 过滤至对应 SITL 网关，以静态路由和虚拟链路逐包仿真缓存、协议、时延与误码，双侧按墙钟同步 [pdf:p4–p5 Sec. III]。
4. **微电网与切换控制**：社区微电网含本地储能（LES，梯次车用电池，计及 SOC 与温度）、光伏（PV，计及辐照与温度）、背靠背 DFIG 风机、3 组电力电子非关键负载、阻性关键负载与固态断路器 [pdf:p5–p6 Sec. IV-A]。并网时三台逆变器用外环 $V_{dc}$ PI + 内环 $dq$ 电流 PI（$I_q^*=0$），LES 与非关键负载 DC/DC 控电流、PV 走 MPPT；孤岛时 PV/DFIG 持受控电流源，LES 逆变器仅将外环反馈由 $V_{dc}$ 切为交流电压 $V_d$（内环不变）以平抑冲击，LES DC/DC 转双环稳 $V_{dc}$；MCC 协调限发及缺电减载重合闸 [pdf:p5–p7 Sec. IV-B]。

**精确边界条件**：
- **已验证范围**：单社区微电网（近 100 开关，并/离网均 10 kHz），Yokogawa 示波器验证：（1）无延迟下三相短路主动孤岛切换；（2）缺电时理想通信 vs. 含 OPNET 时延及 10 ms MCC 发数周期的减载重合闸 [pdf:p5–p8 Sec. IV–V]。
- **显式前置条件**：Sec. II 限单跳非饱和 CSMA/CA、M/M/1 与 $t=35$ ms [pdf:p2 Sec. II]；OPNET 采 6 SITL 网关与静态路由 [pdf:p4 Sec. III]；Sec. V-A 假定孤岛出力充足，Sec. V-B 假定最大出力 23.6 kW < 总负荷 25 kW 且 MCC 每 10 ms 发数 [pdf:p7–p8 Sec. V]。
- **本文未涵盖或未报告**：算例实际 CPU 步长、核数、子系统数、5 块 FPGA 分工（插值 vs. 直建开关）与单步耗时（仅报算力 ≤ 10%）[pdf:p3 Sec. III]、[pdf:p9 Sec. VI]；离线误差对照；OPNET 链路距离、误码/丢包设定与实测延迟毫秒数；$K=1 \leftrightarrow K=4$ 动态重构演示及 HIL/PHIL 闭环 [pdf:p2–p3 Sec. II]、[pdf:p7–p9 Sec. V–VI]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
- **CSMA/CA 时延**（无编号）[pdf:p2 Sec. II]：$\mu_0=F(N,\lambda)$，$D_0=1/(\mu_0-\lambda)$；$\mu_k=F(N/K,\lambda)$，$D_k=t((K-1)/2+\lfloor 1/(t(\mu_s-\lambda))\rfloor K+1)$（原稿将分组服务率分记为 $\mu_k$ 与 $\mu_s$）。
- **逆变器 $dq$ 开环传函**：并网内环 $I_d/V_{dl}^*=1/(L_f s+R_f)$（Eq. 1）、外环 $V_{dc}/I_d^*=1/(Cs)$（Eq. 2）[pdf:p5 Eq. (1)–(2)]；孤岛 LES 内环 $I_d/V_{dl}^*=C_f s/(L_f C_f s^2+R_f C_f s+1)$（Eq. 3）、外环 $V_d/I_d^*=(K_{cp}s+K_{ci})/[L_f C_f s^3+(R_f C_f+K_{cp}C_f)s^2+(K_{ci}C_f+1)s]$（Eq. 4，$K_{cp},K_{ci}$ 为电流 PI 增益；Fig. 7–8 调制器前 $d$ 轴参考标作 $V'_d$，对应 $V_{dl}^*$）[pdf:p6 Eq. (3)–(4)]、[pdf:p6–p7 Fig. 7–Fig. 8]。

**实验配置**：4 台 Opal-RT 仿真器（Dolphin PCI 互联，算例连 RT-LAB Server 1、2）+ OPNET PC + MCC PC；Yokogawa 示波器采样（Fig. 9：50 kS/s；Fig. 10：20 kS/s）[pdf:p3–p5 Sec. III Fig. 3–Fig. 5]、[pdf:p8 Fig. 9–Fig. 10]。OPNET 6 网关：`Load CB 1–3`（Node 3–5，Server 1）经 OC-1 光纤连核心路由器；`Grid Side CB`（Node 1，Server 2）经 WiFi 802.11、`LES DC Bus Voltage`（Node 2，Server 2）经以太网连独立路由器与交换机；第 6 网关连 MCC [pdf:p4–p5 Sec. III–IV-A Fig. 4]、[pdf:p6 Fig. 6(a)]。

**核心量化表**（Table I 为 PDF 第 6 页嵌入式图片，已目视核对全量值）：

| 类别 | 参数与指标 | 原文数值与口径 | 依据 |
|---|---|---|---|
| 平台规模 | 机箱、CPU、核、FPGA、I/O；SSN、并行、频率 | 4 台、8 CPU、48 核、5 FPGA、>500 I/O；单子系统 >100 开关、48 子系统、10 kHz | [pdf:p3 Sec. III] |
| CSMA/CA | $N$、$t$、约束；$K=1$ 优区、$K=4$ 激增点 | 20、35 ms、150 ms；$\lambda<2.5$、$\lambda>8$ packets/node/s | [pdf:p2–p3 Sec. II] |
| Table I | $f$、$f_{sw}$、$V_{dc}$、$V_{bus}$、$C$、$L_f$、$R_f$、$C_f$ | 60 Hz、10 kHz、800 V、240 V (L-g)、4.4 mF、0.76 mH、1 mΩ、8.3 μF | [pdf:p6 Table I] |
| 源荷开关 | $P_{PV}$、$P_{Wind}$、$P_{critical}$、$P_{noncritical}$、开关 | 5.3 kW、10 kW、10 kW、15 kW（3×5 kW）、近 100 | [pdf:p5 Sec. IV-A]、[pdf:p6 Table I]、[pdf:p7 Sec. V-B] |
| 减载通信 | LES 上限、$V_{dc}$ 阈值、重合闸、MCC 周期、光纤 | 8.3 kW、730 V、0.1 s、10 ms、51.8 Mbps（OC-1） | [pdf:p5 Sec. IV-A]、[pdf:p7–p8 Sec. V-B] |
| 验证结果 | 孤岛冲击、算力占用、步长与误差 | 电压电流 ≤ 2 倍正常值、≤ 10%、原文未报告 | [pdf:p7 Sec. V-A]、[pdf:p9 Sec. VI] |

*原稿口径注记*：Table I 未列 LES 功率，Sec. V-B 补为 8.3 kW；Sec. II 正文误将 $K=1$（黑点线）与 $K=4$（红虚线）分组指为 Fig. 2，实际在 Fig. 1，Fig. 2 为延迟曲线 [pdf:p2 Fig. 1–Fig. 2]、[pdf:p6 Table I]、[pdf:p7 Sec. V-B]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 页面内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 标题、摘要、Sec. I | 题名、作者单位、2011 ECCE 转刊、DOI、背景 | 核对元数据与前期基准 |
| [pdf:p2] | Sec. I–II、Fig. 1–2 | 20 节点拓扑（$K=1/4$ 分组）；$t=35$ ms 延迟曲线；排队公式 | 核查分组图及 $\mu_k/\mu_s$、图号微差 |
| [pdf:p3] | Sec. II–III-1、Fig. 3 | 到达率阈值；4 台仿真器机柜照；RT-EVENTS、FPGA、SSN 与并行 | 核对硬件规模与求解架构 |
| [pdf:p4] | Sec. III-2、Fig. 4 | OPNET SITL 拓扑（6 网关、核心路由器、交换机 S、3 类链路） | 核对 SITL 网关与链路映射 |
| [pdf:p5] | Fig. 5、Sec. IV-A–B1、Eq. (1)–(2) | 联合实验台照；微电网建模与链路；并网传函 | 核对实验台、模型与并网传函 |
| [pdf:p6] | Fig. 6–7、Table I、Eq. (3)–(4) | 单线图、逆变+DC/DC 电路、嵌入式 Table I、并网框图、孤岛传函 | **必直看**：核对嵌入式 Table I 与拓扑 |
| [pdf:p7] | Fig. 8、Sec. IV-B2、Sec. V-A–B | 孤岛 LES 框图；MCC 减载逻辑；并/离网与减载参数 | 核对孤岛框图与减载设定 |
| [pdf:p8] | Fig. 9–10、Sec. V-B 尾 | Yokogawa 实拍：Fig. 9 孤岛（20 ms/div）；Fig. 10 减载（50 ms/div） | **必直看**：核查标尺、波形与延迟压降 |
| [pdf:p9] | Sec. VI、Ref. [1]–[14]、一作简介 | 结论（算力 ≤ 10%）、前 14 条文献与 Feng Guo 简介 | 核对结论口径与算力声明 |
| [pdf:p10] | Ref. [15]–[26]、合作者简介 | Opal-RT、Dolphin、SSN、OPNET 与单元/保护文献及合作者简介 | 追踪 SSN 与单元模型出处 |
