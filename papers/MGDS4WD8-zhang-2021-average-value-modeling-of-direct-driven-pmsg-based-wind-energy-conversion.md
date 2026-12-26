# Average-Value Modeling of Direct-Driven PMSG-Based Wind Energy Conversion Systems

**作者**：Qiufang Zhang, Jinghan He, Yin Xu, Zeqi Hong, Ying Chen, and Kai Strunz
**出处**：IEEE Transactions on Energy Conversion, Vol. 37, No. 1, pp. 264–273, March 2022
**年份**：2022
**DOI**：10.1109/tec.2021.3095486
**Zotero key**：MGDS4WD8
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
直驱永磁同步风电系统（PMSG-based WECS）的控制设计与稳定性分析需大量时域仿真与频域阻抗/导纳分析 [pdf:p1 Sec. I]。详细开关模型因高频开关事件计算效率低；现有平均值模型（AVM）或采用罕见拓扑 [14]，或将 PMSG 与机侧变流器简化为直流源而丢失风机动态 [15]，或缺失卸荷（crowbar）电路而无法仿真低电压穿越（LVRT）[16]–[17] [pdf:p1 Sec. I]。本文针对工业界常用的 Freqcon 型直驱风电拓扑（六相 PMSG + 12 脉波二极管整流器 + 三相交错 Boost + 卸荷电路 + 双三相 VSI），建立兼顾大信号时域、小信号频域线性化与高效率的混合 AVM [pdf:p1–p2 Sec. I–II]。

### 方法机制
1. **机械子系统与控制**：风力机气动功率由功率系数 Cp(λ,β) 决定；低于额定风速时桨距角 β=0，经叶尖速比（TSR）控制追踪最优 λ 实现 MPPT；达额定转速后由变桨控制增大 β 限功限速 [pdf:p2 Sec. III-A, Fig. 1]。直驱传动链采用忽略摩擦的单质量块模型 [pdf:p3 Sec. III-B, Fig. 2]。
2. **电气接口选择**：在状态空间程序中，电感用电压输入-电流输出积分接口，电容用电流输入-电压输出积分接口，以保数值稳定并避免相邻同接口引入缓冲电路 [pdf:p3 Sec. IV-A]。由此定出 VSI 接口取决于交流侧电感，整流器与 Boost 接口取决于直流侧电容，整体级联见 Fig. 3 [pdf:p3–p4 Sec. IV-A, Fig. 3]。
3. **六相表贴式 PMSG 相域（PD）模型**：因非凸极且忽略转子阻尼绕组，定子电感矩阵 L6 为常值，可直接以六相戴维南等效电路与外网接口 [pdf:p3 Sec. IV-B, Fig. 4]。若计及阻尼绕组或凸极，须改用电压背电抗（VBR）模型 [pdf:p3 Sec. IV-B]。
4. **12 脉波二极管整流器 PAVM**：将相移 30° 的两组 Y 接三相绕组（中性点浮空，无零序）经 Park 变换至 dq 坐标系，按 1/(6fe) 周期平均，以代数函数 αk, βk, φk (k=1,2) 关联交直流量 [pdf:p3–p4 Sec. IV-C]。因解析推导难以覆盖 CCM-1/2/3、DCM 全模式及开关寄生参数，本文用受控电压源与可变电阻搭建详细开关提取模型（Fig. 5），以动态阻抗 zk 与线频率 fe 离线提取三维查表曲面（Fig. 6），并以定子电流与直流电压为输入实现（Fig. 7）[pdf:p4–p6 Sec. IV-C]。
5. **Boost、双三相 VSI 与 Crowbar 的 AAVM**：三相交错 Boost 忽略损耗，建立含 CCM/DCM 占空比 (d̄1,k, d̄2,k) 的积分状态空间解析平均模型（Fig. 8）[pdf:p5–p6 Sec. IV-D]；双三相 VSI 以电网电压定向至 dq 系，由调制波与功率因数角 φ1, φ2 建立交直流解析关系（Fig. 9）[pdf:p5–p6 Sec. IV-E]；卸荷电路在电网故障时按 PWM 模式建立平均电流模型 [pdf:p5 Sec. IV-F]。

### 精确边界条件
- **已验证范围**：MATLAB/Simulink 单机并网仿真，含 4.5 s 变风速运行（阵风+渐变风至 13 m/s+随机噪声，超 12 m/s 触发变桨）[pdf:p6 Sec. V-A1]、2.5 s 三相对称短路 LVRT（9 m/s 风速、t=0.5 s 压降 50%、卸荷维持直流电压 1.3 kV、t=1 s 清除故障）[pdf:p7 Sec. V-A2]，及 9 m/s 稳态点 PCC 处 1–250 Hz dq 导纳矩阵 Yqd 辨识 [pdf:p7–p9 Sec. V-B, Fig. 12, Fig. B.1]。
- **显式前置条件**：面向系统级研究，不计 WECS 内部故障 [pdf:p4 Sec. IV-C]；PMSG 非凸极、无阻尼绕组、中性点浮空 [pdf:p3 Sec. IV-B–C]；Boost 与 VSI 的 AAVM 忽略损耗 [pdf:p5 Sec. IV-D]；PAVM 提取覆盖 fe∈[5,25] Hz、动态阻抗上限 90 Ω [pdf:p5 Sec. V]。
- **本文未涵盖或未报告**：无硬件在环或实物实验；未测不对称故障与开关纹波；未给出时/频域量化误差指标（仅波形目视对比）[pdf:p6–p9 Sec. V]；未报告卸载电阻 Rcb 阻值、控制环 PI 参数、860 次离线仿真的网格分辨率及风速分量具体参数。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿注记
- **气动与传动链** [pdf:p2–p3 Eq. (1)–(7)]：Pm = 0.5Cp(λ,β)ρπR²vwind³，λ = Rωm/vwind，(Tm−Te)/J = dωm/dt，dθr/dt = ωr = pnωm，Tm = Pm/ωm。（注：原稿 Eq. (3) 印作 1/α = 1/λ + 0.08β − 0.035/β³ + 1，缺分母括号 [pdf:p2]。）
- **六相 PMSG** [pdf:p3 Eq. (8)–(13)] [pdf:p8 Eq. (A1)]：vabc6 = −R6iabc6 + pλabc6，λabc6 = −L6iabc6 + λpmF6(θr)，戴维南等效 vabc6 = −Zeqiabc6 + vabc6,eq（Zeq = R6 + jωL6）；L6 由 Lsσ、Ls0 构成 6×6 常值矩阵（Eq. (A1) 第 5 行第 6 列原稿印作 LB2C2 [pdf:p8]）。
- **12 脉波整流器 PAVM** [pdf:p4 Eq. (14)–(20)]：[v̄rec_d,k, v̄rec_q,k]^T = αk v̄rec_dc [sin(θrec_vqd,k), cos(θrec_vqd,k)]^T，θrec_vqd,k = arctan(īrec_d,k/īrec_q,k) − φk，īrec_dc = β1||īrec_qd,1|| + β2||īrec_qd,2||，zk = v̄rec_dc / ||īrec_qd,k|| (k=1,2)。
- **交错 Boost AAVM** [pdf:p5 Eq. (21)–(25)]：īL,k = ∫{[(d̄1,k+d̄2,k)v̄rec_dc − d̄2,k v̄inv_dc]/Lk}dt，v̄inv_dc = ∫{[Σ(d̄2,k īL,k/(d̄1,k+d̄2,k)) − īinv_dc − īcb]/C}dt，d̄1,k = 0.5(1+gk/Δ)，d̄2,k = min{2Lk īL,k fδ/(d̄1,k v̄rec_dc), 1−d̄1,k}。（注：原稿 Eq. (21) 第二式分母印作 d̄1,k+d̄1,k，Eq. (25) 为 d̄1,k+d̄2,k [pdf:p5]。）
- **双三相 VSI 与 Crowbar AAVM** [pdf:p5 Eq. (26)–(31)]：[v̄inv_d, v̄inv_q]^T = 0.5||vinv_qd,ref|| v̄inv_dc [sin(θinv_vqd), cos(θinv_vqd)]^T（Eq. (26) 范数竖线多印一组，Fig. 9 为 ||vinv_qd,ref|| 乘 v̄inv_dc [pdf:p5–p6]），īinv_dc = 0.75||vinv_qd,ref||(cosφ1||īinv_qd,1|| + cosφ2||īinv_qd,2||)；卸荷电流 īcb = d̄on² v̄inv_dc / Rcb [pdf:p5 Eq. (31)]。

### 实验配置与系统参数（核自原图 Table A.1 [pdf:p9]）
- **平台与求解器**：MATLAB/Simulink（详细模型用 SimScape，AVM [15] 与所提模型用标准库）[pdf:p5 Sec. V]；统一用 `ode23tb`，最大步长 1e-3 s，相对/绝对容差 1e-4，运行于 Intel Core i5-8265U @1.60 GHz PC [pdf:p7 Sec. V-A3]。
- **离线提取与频域辨识**：PAVM 在 5–25 Hz、动态阻抗 ≤90 Ω 下执行 860 次 0.2 s 详细仿真，耗时约 1.2 小时 CPU 时间 [pdf:p5–p6 Sec. V]；频域辨识中 AVM 用 Linear Analysis Tool 直接线性化，详细模型采用 20 频点（单次 5 s）扫频法 [pdf:p7–p8 Sec. V-B]。
- **WECS 参数（Table A.1 [pdf:p9]）**：PN=1.5 MVA，rN=1500 rpm，ρ=1.225 kg/m³，R=36.5 m，J=30000 kg·m²，λpm=4.7269 Wb，pn=60，rs=0.008 Ω，漏感 0.37 mH（表印 Ls0），互感系数 0.31 mH（表印 Lsσ），C1rec=C2rec=10 mF，L1=L2=L3=3 mH，Boost 载波频率 5 kHz（表印 fσ，正文为 fδ），C1inv=C2inv=18 mF，VSI 载波周期 Ts=100 μs，电网额定线电压 VN,L-L=0.62 kV。（注：Appendix A 正文定义 Lsσ 为漏感、Ls0 为互感系数，与表内符号互换 [pdf:p9]；rN=1500 rpm 与 pn=60、基频 5–25 Hz 存在口径差异，按原稿照录。）

### 核心量化表（核自原图 Table I–III [pdf:p7–p8]）

| 场景 | 模型 | CPU 时间 (s) | 步数 | 平均步长 (μs) | 加速比 / 正文报告降幅 | 定位 |
|---|---|---|---|---|---|---|
| 4.5 s 变风速 | Detailed | 821.83 | 2,295,918 | 1.96 | 基准 | [pdf:p7 Table I] |
| 4.5 s 变风速 | Proposed Model | 14.606 | 54,083 | 90.6 | CPU 降 98.22%，步数降 97.64%，步长增 4522.4% | [pdf:p7 Table I] |
| 2.5 s LVRT | Detailed | 594.4 | 925,925 | 2.7 | 基准 | [pdf:p7 Table II] |
| 2.5 s LVRT | AVM in [15] | 0.3 | 3,599 | 695 | CPU 降 99.95%，步数降 99.611%，步长增 256 倍 | [pdf:p7 Table II] |
| 2.5 s LVRT | Proposed Model | 1.1 | 3,645 | 686 | CPU 降 99.81%，步数降 99.606%，步长增 253 倍 | [pdf:p7 Table II] |
| 1–250 Hz 导纳 | Detailed（20 点） | 16810.36 | —（表未列） | —（表未列） | 基准 | [pdf:p8 Table III] |
| 1–250 Hz 导纳 | AVM in [15] | 0.69 | —（表未列） | —（表未列） | 24362 | [pdf:p8 Table III] |
| 1–250 Hz 导纳 | Proposed AVM | 1.276 | —（表未列） | —（表未列） | 13174 | [pdf:p8 Table III] |

注：变风速场景不含 AVM [15]（因其无 PMSG）[pdf:p6]；LVRT 恢复期与低频导纳非线性区 AVM [15] 偏差明显，所提模型与详细模型曲线吻合（具体误差值未报告）[pdf:p7–p8]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节 / 资产定位 | 核心展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头、Abstract、Sec. I | 元数据、IEEE TEC 2022 刊期、现有 PMSG-WECS AVM 综述与本文贡献 | 核对作者/出版日期与立论动机 |
| [pdf:p2] | Sec. II–III-A、Fig. 1、Eq. (1)–(4) | Freqcon 型完整主电路与控制框图（Fig. 1）；气动功率与变桨/TSR 方程 | 核查完整拓扑、控制环路与 Eq. (3) |
| [pdf:p3] | Sec. III-B、IV-A–C、Fig. 2、Eq. (5)–(13) | 机械子系统框图（Fig. 2）；积分接口原则；六相 PMSG 相域与戴维南方程 | 核查端口配对逻辑与 PD/VBR 边界 |
| [pdf:p4] | Sec. IV-C、Fig. 3–5、Eq. (14)–(20) | 全系统 AVM 框图（Fig. 3）、PMSG 实现（Fig. 4）、PAVM 提取电路（Fig. 5）与方程 | 核查模块级联信号流与动态阻抗定义 |
| [pdf:p5] | Sec. IV-D–F、V、Fig. 6、Eq. (21)–(31) | 整流器 α1,β1,φ1 三维曲面（Fig. 6）；Boost/VSI/Crowbar 方程与提取开销 | 核查重载非线性与 Eq. (21)/(26)/(31) |
| [pdf:p6] | Sec. V-A1、Fig. 7–10、Eq. (32) | 整流器/Boost/VSI 内部框图（Fig. 7–9）；4.5 s 变风速四联波形（Fig. 10） | 复现模块连线或核查变风速响应 |
| [pdf:p7] | Sec. V-A2–B、Fig. 11、Table I–II、Eq. (33) | 50% 压降 LVRT 四联波形含放大图（Fig. 11）；时域性能表（Table I–II） | 核查 LVRT 恢复偏差、1.3 kV 钳位及表数 |
| [pdf:p8] | Sec. V-B、VI、App. A、Fig. 12、Table III、Eq. (A1) | Ydd/Ydq 频响（Fig. 12）；频域加速表（Table III）；6×6 电感矩阵 L6（Eq. (A1)） | 核查低频导纳吻合度、Table III 与 L6 |
| [pdf:p9] | App. A–B、Table A.1、Fig. B.1、Ref. [1]–[22] | 系统参数表（Table A.1）；Yqd/Yqq 频响（Fig. B.1）；前半参考文献 | 核查全部参数、符号互换及 Yqd/Yqq |
| [pdf:p10] | Ref. [23]–[32]、作者简介 | 后半参考文献（Ref. [21] 与 [24] 重复）与六位作者简介 | 追溯文献出处或作者背景 |
