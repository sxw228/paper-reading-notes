# MPSoC-Based Dynamic Adjustable Time-Stepping Scheme With Switch Event Oversampling Technique for Real-Time HIL Simulation of Power Converters

**作者**：Jialin Zheng, Yangbin Zeng, Zhengming Zhao, Weicheng Liu, Han Xu, Haoyu Wang, and Di Mou
**出处**：IEEE Transactions on Transportation Electrification, Vol. 10, No. 2, pp. 3560–3575
**年份**：2024
**DOI**：10.1109/TTE.2023.3310509
**Zotero key**：RTSQC3D8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：20–400 kHz 变换器固定步长 HIL 在有限资源下面临精度与开销冲突；异步时钟造成 0–Tdisc 采样延迟、单步延迟、占空比误差及振荡，且固定步长难利用过采样点并定位二极管自然换流 [pdf:p1–p3 Sec. I–II-A]。
- **SEO 过采样**：解耦采样与仿真步长 [pdf:p2 Sec. I]。对称调制经三步（边沿中点同步或直连时钟、前半周期过采样结合已知载波参数反推参考波预测后半周期事件、后半周期校验）消除单步延迟，大步长扩至一控制周期 [pdf:p3–p4 Fig. 2]；非对称调制打包事件序列 s，保留单步延迟（典型 1–2 μs）[pdf:p4 Fig. 3] [pdf:p12 Sec. V-D]。
- **开关分离与 DAT 求解**：半桥等效为两二极管（Vf/Rdon/理想二极管）、两受控压源、一受控流源与 Ron [pdf:p4–p5 Fig. 4]；分离 Kk 并预存 Kk 与 Qk=(I-D21 Kk)^-1 免在线求逆 [pdf:p5 Sec. III-A–B]。按 Δts 与 Δtmax 排步长，单步 LTI 递推导数与泰勒增量选阶 [pdf:p5–p6 Fig. 5]；二极管过零用 q 阶泰勒解监控方程，大规模线性插值（1 次）、小规模割线法（图 6d 2 次迭代），插回重排 [pdf:p6 Fig. 6]。
- **MPSoC 实现**：XCZU5EV 上 PS 侧 600 MHz R5（弃 1.5 GHz A53 保确定性与 TTC）跑 Task 1（调度）与 Task 3（过零，图 8a 含选阶），PL 侧 100 MHz FPGA 跑 Task 2（导数）与 Task 4（积分）；TCM+AXI4 通信，HLS（UNROLL/PIPELINE/ARRAY_PARTITION）实现 MVM 行并行与跨阶流水 [pdf:p7–p9 Fig. 7–8] [pdf:p11 Sec. V-C]。
- **验证边界与未报告项**：4 端口 32 开关 MMAB [pdf:p9 Fig. 9] 验证 0.6 s LVRT（跌至 0.65 p.u.）[pdf:p9–p10 Sec. V-B]、0.01 s 端口 3 封锁 [pdf:p10–p11 Fig. 11]、20–400 kHz 开环 HIL（vs OP5700/eHS）[pdf:p12–p14 Sec. V-D/F]及 50 kHz 样机（单相移+PI）[pdf:p13–p14 Sec. V-E]。局限：无单步延迟需对称调制与参数先验 [pdf:p4 Sec. II-B] [pdf:p14 Sec. V-F]；显式泰勒稳定性弱于隐式法，刚性系统需略次要杂散参数（样机对比未计母排杂散电容）[pdf:p7 Sec. III-C] [pdf:p13–p14 Sec. V-E]；>100 kHz 时 PS–PL 通信成瓶颈需放宽容差 [pdf:p11–p12 Sec. V-C–D]；仅用单核 [pdf:p14 Sec. V-F]。未报告：离线商业软件名、PL 位宽、400 kHz 闭环实测与预存矩阵总数。

## 2. 关键公式、实验配置与核心量化表

- **公式**：D=Ton/Tsw，DHIL=(Ton+Doff-Don)/Tsw，|DHIL-D|<Tdisc/Tsw，过采样原文记 Tdisc/i×Tsw；s={e1(t1,state1),...,ek} [pdf:p3–p4 Eq. (1)–(4)]。us=Kk ys，Qk=(I-D21 Kk)^-1，Ak=A0+B1KkQkC2，Bk=B2+B1KkQkD22，Ck=C1+D11KkQkC2，Dk=D12+D11KkQkD22 [pdf:p5 Eq. (6)–(15)]（全桥 [pdf:p15 Eq. (21)]）。x_{k+1}=x_k+Σ(x_k^(i)/i!)Δtk^i+Rn，x_k^(i)=Ak x_k^(i-1)+Bk u_k^(i-1)，|yd(t)-δbias|≤ε（关断0/导通Vf）[pdf:p5–p6 Eq. (12)–(20)]；误差 ||ysim-yref||2/||yref||2 [pdf:p10 Table I]。
- **配置**：XCZU5EV（Vitis/Vivado HLS）+TI DAC34H84+DL850/DL850E+Zynq-7000（SFP+/Aurora）[pdf:p7–p8 Fig. 7]；对比 Virtex-7 XC7VX485T、OP5700（RT-LAB/eHS）、i7-10700 PC [pdf:p9 Sec. V-B] [pdf:p12–p14 Table V–VI]。MMAB（Table VII）：Lg=2 μH，LO=15 μH，C1–4=1 mF，n=1:1，基准 50 kHz，V1–4=700/666.7/700/700；20/50/200/400 kHz 漏感 Ls1..4 为 (96,64,64,96)/(38.4,25.6,25.6,38.4)/(9.6,6.4,6.4,9.6)/(4.8,3.2,3.2,4.8) μH [pdf:p15 Table VII]，容差 1e-6/2e-5/5e-4/1e-3 s [pdf:p12 Sec. V-D]。样机（Table VIII）：C3M0021120K，50 kHz，V1–4=300/400/100/400 V，R2=360 Ω，Ls1–4=15/20/8/50 μH，n1–4:1=1/1/0.5/1 [pdf:p15 Table VIII]。

**表 2-1：离线 LVRT（Table I）与任务/方案/芯片资源（Table II, IV–V）** [pdf:p10–p12 Table I–V]

| 方案 | PS% | 耗时(周期) | DSP48 | LUT | BRAM(Kb) | 补充 |
|---|---|---|---|---|---|---|
| 离线参考/DAT | — | 23.5/0.6s(40:1) | — | — | — | 点335120/281657；误差 iAC1 5.24e-6,vDC2 3.47e-7,vDC3 4.56e-6,iHF1 1.64e-5 |
| DAT 全PS/全PL | 100/0 | 58.7/41.3μs(0/4130) | 0/977(78.5%) | 0/76518(65.4%) | 未单列/6755.1(24.8%) | Table II/V |
| DAT PS+PL | 45.59 | 13.9μs(1390) | 319(25.6%) | 15444(13.2%) | 1716.0(6.3%) | T1,3 PS/T2,4 PL |
| EMTP 含/无管 | 0 | 未单列 | 771(61.8%)/713(57.2%) | 44928(38.4%)/34749(29.7%) | 13237.9(48.6%)/10677.4(39.2%) | 100ns(40vs5点) |
| DAT V7 485T | 0 | 未单列 | 1494(53.4%) | 79848(16.4%) | 7092.8(19.1%) | 纯FPGA |

**延迟（Table III）** [pdf:p11 Table III]：GPIO 进/出各 10 ns；两轮 PS–PL 各含 PL→TCM 120、IRQ 240、读 TCM 44、写 TCM 57、TCM→PL 36 ns；Task 1–4 耗时 25/128/68/114 ns（计算 335 ns；400 kHz 步长 2.5 μs 占 1.35 μs、余 1.15 μs [pdf:p11–p12 Sec. V-C–D]）。

**表 2-2：DAT vs 商用 HIL（OP5700/eHS，Table VI）** [pdf:p14 Table VI]

| 指标 | DAT(XCZU5EV) | 商用(XC7VX485T/eHS) | 原表比值 |
|---|---|---|---|
| 采样/DSP/LUT/BRAM(Kb) | 5ns/319/15444/1716.0 | 200ns/1421/57428/18452.3 | 1:20/4.45/3.71/10.75 |
| 20/50 kHz vHF,iHF2 | 2.64e-3,3.36e-3 / 2.96e-3,3.87e-3 | 2.81e-3,3.75e-3 / 2.45e-2,3.37e-2 | 1.06,1.12 / 8.27,8.71 |
| 200/400 kHz vHF,iHF2 | 7.03e-3,7.48e-3 / 9.83e-3,1.34e-2 | 1.28e-1,1.90e-1 / 3.42e-1,5.69e-1 | 18.2,25.4 / 34.8,42.4 |

- **源 PDF 客观微差**：① 400 kHz 倍数：[pdf:p13 Sec. V-D] 写 39.8×/62.4×，[pdf:p14 Table VI] 为 34.8:1/42.4:1（摘要结论取 42×）；② 采样步长：[pdf:p14 Table VI] 5 ns vs 200 ns 标 20:1（实除 40）；③ 延迟和：[pdf:p11 Table III] 16 项和 1349 ns（通信 994 ns，合 [pdf:p12 Sec. V-D] 1.35 μs），[pdf:p11 Sec. V-C] 称通信 874 ns（差 120 ns）；④ 标注：[pdf:p12 Sec. V-C–D] 误引 Table III/Fig. 7(a)；[pdf:p5 Eq. (6)] idc± 与 Fig. 4b iAC±、[pdf:p6 Sec. III-B] 与 Fig. 6a/b 导通/关断、[pdf:p8 Fig. 8b] 与 [pdf:p5 Eq. (10)–(11)] C/D 脚标互换；[pdf:p10 Fig. 10] 放大图单位印 A 且 (e) 纵轴 iAC1 与图注不符；[pdf:p13 Fig. 12] 图注漏提右列 iHF2。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 内容与图/表/公式 |
|---|---|
| [pdf:p1 p.3560] | 题录、摘要、Sec. I–I-A（元数据与 42×/90% 口径） |
| [pdf:p2 p.3561] | Sec. I-B/C、贡献、Sec. II-A |
| [pdf:p3 p.3562] | Sec. II-A/B；Fig. 1–2, Eq. (1)–(3)（采样误差与对称 SEO） |
| [pdf:p4 p.3563] | Sec. II-C、III-A；Fig. 3, Eq. (4)–(5)（非对称延迟与序列） |
| [pdf:p5 p.3564] | Sec. III-A/B；Fig. 4–5, Eq. (6)–(15)（开关等效、分离矩阵与流程） |
| [pdf:p6 p.3565] | Sec. III-B-3/4、III-C；Fig. 6, Eq. (16)–(20)（变阶泰勒与过零） |
| [pdf:p7 p.3566] | Sec. III-C、IV-A/B；Fig. 7（刚性边界、XCZU5EV 与台架实拍） |
| [pdf:p8 p.3567] | Sec. IV-B/C；Fig. 8（PS/PL 分工、MVM 与跨阶流水） |
| [pdf:p9 p.3568] | Sec. IV-C、V-A/B；Fig. 9（R5/DAC 说明与 MMAB 拓扑） |
| [pdf:p10 p.3569] | Sec. V-B；Fig. 10, Table I（LVRT 误差/加速及微差） |
| [pdf:p11 p.3570] | Sec. V-B/C；Fig. 11, Table II–III（封锁变阶与 16 项延迟） |
| [pdf:p12 p.3571] | Sec. V-C/D；Table IV–V（DAT/EMTP/V7 资源与容差） |
| [pdf:p13 p.3572] | Sec. V-D/E；Fig. 12–14（4 频点波形、OP5700 与倍数微差） |
| [pdf:p14 p.3573] | Sec. V-E/F、VI；Fig. 15, Table VI（实测示波器 10 μs/div 与总表） |
| [pdf:p15 p.3574] | Appendix、Refs [1]–[21]；Fig. 16, Eq. (21), Table VII–VIII（参数） |
| [pdf:p16 p.3575] | Refs [22]–[37]（含同组前作 [27],[35]）与作者简历 |
