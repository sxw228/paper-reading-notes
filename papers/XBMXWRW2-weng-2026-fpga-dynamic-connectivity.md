# High-Fidelity Real-Time Simulation of Power Electronics Converters via FPGA-Accelerated Dynamic Connectionist Neural Network

**作者**：Haowen Weng, Zixiang Liao, Yinbin Chen, and Can Wang
**出处**：IEEE Trans. Power Electron., vol. 41, no. 1, pp. 716–728
**年份**：2026
**DOI**：10.1109/TPEL.2025.3595452
**Zotero key**：XBMXWRW2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：理想开关与 ADC 模型难刻画开关尖峰、EMI 与损耗；物理模型难实时化；既有器件级行为与网络模型（128–132 DSP48s）在 5–10 ns 步长、时序关联与资源间存瓶颈 [pdf:p1–p2 Sec. I]。
- **双层解耦机制**：FPGA 并行执行微秒级系统仿真（Δt1）与 5 ns 器件暂态（Δt2）[pdf:p8–p9 Fig. 12–13]：
  1. **系统级**：广义 ADC 恒导纳模型（Ls/Cs）配阻尼匹配与初值校正抑虚拟损耗 [pdf:p2–p3 Fig. 1]；重构 EMTP 为两级顺序算，预存常阵 B、C 并行求支路电压电流 [pdf:p3 Sec. II-B]。
  2. **器件级连接主义网络**：5 ns 离散为 650 节点（开 150、关 500），单隐层 FNN 输出叠加反馈层 WF(t)y(t-1) [pdf:p3–p4 Fig. 3]、[pdf:p8 Sec. V-A]。两次展开将依赖推至 y(t-3)，映射 200 MHz 四级流水线，每 5 ns 出一拍 [pdf:p4–p5 Fig. 4]；tanh 用 LUT 并在离线训练即替换原函数 [pdf:p8 Sec. V-A]。
  3. **动态神经元分配（DNAS）**：节点非线性差异大（170 线性，267 跨工况相位错位强非线性）[pdf:p5–p6 Fig. 7]。固定硬件神经元 HardNeural=3，训练按 E_Gain=1.25、冗余 Neural_least 与初始矩阵 HiddenData 逐节点增减 [pdf:p6–p7 Fig. 8–9]。FPGA 运行在简单节点 tm 仅启 (n-j) 神经元，借短时恒定稳态输入，由分配引擎调度空闲 j 神经元预算后续复杂节点 tn 辅助项存 Storage BRAM，至 tn 按 index2 从 Output BRAM 取出叠加 [pdf:p7 Fig. 10]。
  4. **同步与延迟**：g(t)⊕g(t-Δt1)=1 检出开关并锁存稳态（开取 Vce(t-Δt1),Ic(t)，关取 Vce(t),Ic(t-Δt1)），按索引读 BRAM 权重；流水线具 32 周期（160 ns）启动延迟，至节点 N 切回系统级 [pdf:p8–p9 Fig. 12–13]。
- **边界与微差**：
  - **前提与边界**：XC7K325T+DAC3174 验证 Buck-Boost 与三相逆变，基准均为 Onsemi SPICE 离线 LTspice 仿真（无实物功率实验）[pdf:p3 Sec. III-A]、[pdf:p9–p11 Sec. V-A–V-C]。输入仅稳态 Vce,Ic,T（固定 Rg,Vg）；两层单向稳态驱动解耦；结论明确适用于**暂态无复杂寄生振荡**器件，热与 EMI 留待未来 [pdf:p3 Sec. III-A]、[pdf:p8 Sec. V-A]、[pdf:p12 Sec. VI]。
  - **未报告项**：FPGA 位宽/格式、tanh LUT 深度、训练优化器/耗时、算例 2 训练网格与全工况误差、Table III 模块细分资源 [pdf:p3–p12]。
  - **原稿微差**：Fig. 6(d)[pdf:p5]、Fig. 11(d)[pdf:p7]、Fig. 17(d)[pdf:p10]、Fig. 21(d)[pdf:p11] 图注均印 `ic of turn-ON transient`，实绘均为关断暂态；Fig. 14 标注 `FPGA+DAC Borad`[pdf:p9]。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：
  - ADC [pdf:p2 Eq. (1)]：`ion=αonYs·u(t-Δt)+βon·i(t-Δt)`，`ioff=αoffYs·u(t-Δt)+βoff·i(t-Δt)`。
  - EMTP [pdf:p3 Eq. (2)–(3)]：`itemp=ja+js`，`vb=B·itemp`，`ib=C·itemp`，`ja(t+Δt)=(α+β)ib-α·itemp`；`B=-A^T Yn^(-1) A`，`C=-Yb A^T Yn^(-1) A+E`。
  - 数据集与展开 [pdf:p4 Eq. (4)–(7)]：`X=[X1..X_OP]^T`(OP=9225)，`Yj=[Yj1..Yj_OP]^T`；`y(t)=Y(t)+WF(t)y(t-1)=Y(t)+WF(t)WF(t-1)[Y(t-1)/WF(t-1)+Y(t-2)+WF(t-2)y(t-3)]`。
  - 误差与 DNAS 判据 [pdf:p5 Eq. (8)]、[pdf:p6 Fig. 8]：`yRRMSE=sqrt(Σ(ypro,j-yref,j)^2/Σyref,j^2)×100%`；减条件 `MSE_dec<E_Gain·MSE`，增条件（`Neural_least>0`）`MSE_add·E_Gain<MSE`。
- **实验配置**：
  - **采集(FGY160T-65SPD-F085)** [pdf:p3–p4 Fig. 2]：Python+LTspice；Vce 400–600 V(5 V)、Ic 5–125 A(5 A)、T 20–100 °C(10 °C)，共 9225 工况；Rg1=Rg2=20 Ω，Vg=15 V；5 ns 步长（开 750 ns/150 点，关 2500 ns/500 点）。
  - **硬件** [pdf:p9–p10 Fig. 14]：XC7K325T(407,600 Regs/203,800 LUTs/840 DSP48s/445 BRAMs)，200 MHz，LabVIEW FPGA；TI DAC3174(14-bit 双通道/500 MSPS/缩放 ±5 V)；JTAG+PCIe。
  - **算例 1(Buck-Boost)** [pdf:p9 Table I]：C1=220 nF, C2=100 μF, L=9.1 mH, Uhigh=600 V, Rload=2.64 Ω, fsw=20 kHz, D=44%; Δt1=400 ns, Δt2=5 ns。
  - **算例 2(三相逆变)** [pdf:p10 Table II]：FGY100T120RWD(1200 V), Udc=700 V, L=1.5 mH, C=60 μF, R=7.26 Ω, fsw=10 kHz; PCIe SPWM(50 Hz/10 kHz/M=0.889/死区 800 ns); Δt1=1 μs, Δt2=5 ns。
- **核心量化表**：

| 评测项 | 口径 | 量化结果 | 证据 |
|---|---|---|---|
| 单工况(505V,15A,50°C) | 5神经元FNN vs 3神经元 | vce开1.07% vs 0.82%; 关2.40% vs 0.52%; ic开1.62% vs 1.24%; 关(印ON)4.22% vs 1.82% | [pdf:p5 Fig. 6] |
| 全工况DNAS(9225) | 优化前→后(RRMSE<1%) | vce开80.83%→96.65%; 关78.34%→85.39%; ic开82.69%→91.51%; 关(印ON)38.01%→62.92% | [pdf:p7–p8 Fig. 11] |
| XC7K325T整板资源 | Case 1 / Case 2 | Reg 25,419(6.2%)/46,173(11.3%); LUT 26,989(13.2%)/50,787(24.9%); BRAM 96(21.6%)/171(38.4%); DSP 91(10.8%)/291(34.6%) | [pdf:p11 Table III] |
| 横向对比(单管/半桥) | [19] / [26] / 本文 | [19]等效电路 10ns,132 DSP,<5%; [26]数据驱动 5ns,128 DSP,<5%; 本文 5ns,47 DSP,<2%(多数工况) | [pdf:p1–p2 Sec. I]、[pdf:p12 Table IV] |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 回查要点 |
|---|---|---|
| [pdf:p1] | Title, Abs., Sec. I | 元数据、DOI、单位；[19]综述。 |
| [pdf:p2] | Sec. I–II-A, Fig. 1, Eq. (1) | 数据驱动综述、47 DSP；ADC Fig. 1/Eq. (1)。 |
| [pdf:p3] | Sec. II-A–III-A, Eq. (2)–(3) | 初值校正、重构 EMTP；器件与固定 Rg,Vg。 |
| [pdf:p4] | Sec. III-A–B, Fig. 2–3, Eq. (4)–(7) | 关键：Fig. 2 网格与 Rg,Vg；Fig. 3 与展开。 |
| [pdf:p5] | Sec. III-B–IV-A, Fig. 4–6, Eq. (8) | 关键：Fig. 4 流水线；Fig. 5–6 误差与微差。 |
| [pdf:p6] | Sec. IV-A–B, Fig. 7–8 | Fig. 7 节点 170/267；Fig. 8 DNAS 流程判据。 |
| [pdf:p7] | Sec. IV-B, Fig. 9–11 | 关键：Fig. 9–10 冗余与 BRAM；Fig. 11 直方图。 |
| [pdf:p8] | Sec. IV-B–V-A, Fig. 12–13 | 关键：Fig. 12 双层架构；Fig. 13 时序与 LUT。 |
| [pdf:p9] | Sec. V-A–B, Fig. 14–16, Table I | 实物照、32 周期延迟；Buck-Boost Table I。 |
| [pdf:p10] | Sec. V-B–C, Fig. 17–18, Table II | Fig. 17 对标；三相逆变拓扑、Table II/SPWM。 |
| [pdf:p11] | Sec. V-C–D, Fig. 19–21, Table III | 关键：Fig. 19–21 PCIe 对标；Table III 资源。 |
| [pdf:p12] | Sec. V-D, Table IV, Sec. VI | 关键：Table IV 对比；无振荡边界；Ref.[1]–[21]。 |
| [pdf:p13] | Ref. [22]–[30] | 参考文献 [22]–[30]([26] FNN/[27] 校正/[28])。 |
