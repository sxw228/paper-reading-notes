# A Parallel Approach to Real-Time Simulation of Power Electronics Systems

**作者**：Andrea Benigni, Antonello Monti
**出处**：IEEE Transactions on Power Electronics, Vol. 30, No. 9, pp. 5192–5206（Sep. 2015；在线首发 Oct. 2014）
**年份**：2015
**DOI**：10.1109/tpel.2014.2361868
**Zotero key**：K7FGD3VE
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：15 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例变流器多物理场 EMT（解 ODE，异于相量/DAE 暂态稳定）RT/HIL 仿真需微秒步长；传统隐式非线性阻性伴随法步内迭代并在线重分解电导阵，耗时难预测且易超步，区域并行又需手工分区 [pdf:p1–p3 Sec. I–II]。
- **方法机制（LB-LMC）**：将非线性/时变元件从 LTI 网络隔离为电流或电压受控源（显式并联电导 G_i^n=0），离线 LU 分解恒定电导阵 G 存 {L,U,P}；在线依据上一步解 (v(k),i(k)) 并行显式积分元件状态方程（internal step），更新激励 b 后前代/回代，无步内迭代且耗时可预测 [pdf:p2–p4 Fig. 3]。单元件解耦免人工分区，理想开关预计算矩阵数随变流器数线性增长，源隔离使大网 G 呈块对角支持二级并行 [pdf:p2–p3 Sec. II]。联立隐式网络与线性化显式元件得 A_full 以 |λ_i|<1 判稳 [pdf:p4–p5 Sec. IV]；多速率约束 ΔT 为 Δt 整数倍，快传慢用线性插值平滑、慢传快可选外推（高阶遇不连续/快谐波易失稳）[pdf:p7–p8 Sec. V]；借 across/through 类比扩展至多物理场并推导 7 阶感应电机 stamp [pdf:p8–p9 Sec. VI]；VTB 自动生成 C 代码至 DSP/x86 [pdf:p9–p10 Sec. VII]。
- **精确边界条件**：
  - **已验证**：线性 RLC 稳定与多速率基准 [pdf:p5–p8 Sec. IV–V]；双 DSP 单相无缓冲二极管桥与三相 4 kHz 逆变器 [pdf:p10–p12 Sec. VII-A–B]；x86 直流微电网与多速率逆变器液冷系统 [pdf:p10 Sec. VII]、[pdf:p12–p14 Sec. VII-C–D]。
  - **显式前提**：非线性元件须写成显式 Eq. (1)–(2) 且接口具储能延时（小电缆电感收窄稳定界）[pdf:p2–p3 Sec. II–III]、[pdf:p13 Sec. VII-C]；稳定充要判据基于组件线性化（非线性充分条件见 [36]）[pdf:p5 Sec. IV]；多物理场限集总参数，多速率步长须整数倍且手选 [pdf:p7–p8 Sec. V–VI]、[pdf:p14 Sec. VIII]。
  - **未涵盖/未报告**：平台限制最小步长 10–20 μs，非平均化模型限 f_sw<10 kHz，未做 FPGA 求解器 [pdf:p14 Sec. VIII]；未报单步耗时、核利用率、OpenMP 线程数、加速比及外接 HIL 实测 [pdf:p10–p14 Sec. VII]；感应电机未入算例且无 αβ0/dq0 变换 [pdf:p8–p9 Sec. VI]；未报 Shockley 参数、源频、控制环及算例 4 稳定上限 [pdf:p10–p13 Sec. VII]；多速率步长未自动选取 [pdf:p14 Sec. VIII]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：
  - 内部步与节点方程 [pdf:p3 Eq. (1)–(7)]：di_i^n/dt, dv_j^n/dt=f(v,i,x^n,u^n,t)，显式聚合 I^n(k+1), V^n(k+1)=f(v(k),i(k),x(k),u(k),k)；节点方程印 Gx(k+1)=b(v(k),i(k),I^n(k),V^n(k),k)（前句及 Eq. (10) 用 k+1，Eq. (7) 实印 k [pdf:p3 Eq. (7)]、[pdf:p5 Eq. (10)]）。
  - 稳定矩阵 [pdf:p5 Eq. (8)–(22)]：A_full=[A+B_φ C_n B_z C, B_φ C_n(A_n+B_z D_φ C_n); B_z C, A_n+B_z D_φ C_n]，渐近稳定需 |λ_i(A_full)|<1 [pdf:p5 Eq. (20)]。
  - 感应电机 stamp [pdf:p8–p9 Eq. (23)–(38)]：dψ_S/dt=v_S+R_S I_S、dψ_R/dt=v_R+R_R I_R、C_n=[L_S,M_S;M_R,L_R]^{-1}(1–3,:)、dΩ_m/dt=(T_t-T_e)/J、T_e=p[I_s^t,I_R^t][ψ_S;ψ_R]；导纳 diag(G^n,G^n,G^n,1/R^n)，源向量 [I_1s,I_2s,I_3s,Ω_m/R^n]^T（注：正文误称 C_n 见 Eq. (11) 实为 Eq. (15)，R_S/R_R 定转子语序对调 [pdf:p5 Eq. (15)]、[pdf:p9 Eq. (34)]）。
- **平台与基线**：VTB 生成 C 代码至双 TigerSHARC TS201（600 MHz，Visual DSP++，消息传递，FPGA I/O）与 i7（3.4 GHz，RT Linux 3.13.0-24+3.14.3-rt4，GCC 4.8.2+OpenMP，Fig. 17 标 Code::Blocks）[pdf:p10 Sec. VII]。RLC 对照后向欧拉与全显式 [pdf:p6–p7 Sec. IV]；RT 算例对照全隐式阻性伴随解（算例 4 为 15 μs）[pdf:p10–p13 Sec. VII]。

| 算例（平台） | 步长与参数 | 对照全隐式误差 | 稳定上限与要点 | 来源 |
|---|---|---|---|---|
| RLC 基准（桌面） | 10 V, R_S=R_L=1 mΩ, 0.1 H, 10 mF, 10 Ω；100 μs 扫描；多速率 1/10 ms | 前 1 s 均值/方差（%）：1 ms 1.3754/0.3190；多速率 2.4275/10.3405；10 ms 7.3088/56.8102；优于全显式 | LB-LMC 73.9 ms（λ1=0.9824, λ2=0.5845；74 ms λ1=1.0001）；全显式 9.9 ms | [pdf:p6–p8 Table I–III] |
| 1. 二极管桥（DSP） | 20 μs；无缓冲 Shockley；10 V, 10 mF, 5 Ω | RMS：R1 0.06%，D2 0.35% | 失稳 >3 ms；隐式 3 ms 失真 | [pdf:p10–p11 Table V] |
| 2. 三相逆变（DSP） | 20 μs；理想开关；600 V, 10 mF, 6 mH, 0.05 Ω, 2 μF, 5 Ω, 4 kHz | RMS：R1 0.48%，V_S1 0.68% | 失稳 >25 ms；250 μs 均失真 | [pdf:p11–p12 Table VI] |
| 3. 直流微网（x86） | 15 μs；DC–DC(10 mF,1 mH,0.1 Ω,4 kHz)+3 逆变+电缆(0.1 Ω,1 μH)；0.2 s 负载 5→2 Ω | RMS：R7 0.23%；RL5 0.43%→0.47%；RL1 0.45% | 失稳 >250 μs（1 μH 电缆制约，远高于开关步长） | [pdf:p12–p13 Table VII–VIII] |
| 4. 逆变液冷（x86） | 电/电机 15 μs，泵/换热器 10 ms；DC–DC 4 kHz，2.35 GPM，0.009 K/W，298 K | RMS（15 μs 隐式）：DC–DC 0.35%，转速 0.25%，HE1 0.09% | 四域误差 <1%；稳定上限未报 | [pdf:p13–p14 Table IX–XI] |

> **原稿微差**：Table VI/VII/IX 印 `4 kH`（正文 `4 kHz`）[pdf:p11–p13]；Fig. 18 标 `C2` 而 Table V 标 `C1`、图注印 `schematic tin VTB` [pdf:p10]；Fig. 21/25 两子图注均印 `(a)`，Fig. 25 标题仅写 `Full implicit solver` 而图含双曲线 [pdf:p11–p12]；p3 引 `Fig. 2(a)` 而图 2 无子图 [pdf:p3]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与资产 | 内容与直看场景 |
|---|---|---|
| [pdf:p1] | 元数据、Sec. I | 题名、作者、DOI、2015 刊期/2014 在线首发与目标 |
| [pdf:p2] | Sec. I–II | EMT vs 暂态稳定、离线/在线分工、块对角与 [34] 对照 |
| [pdf:p3] | Sec. II–III；Fig. 1–2；Eq. (1)–(7) | 受控源接口、显式内部步与节点方程（核 Eq. (7)） |
| [pdf:p4] | Sec. III–IV；Fig. 3(a)–(b) | 传统阻性伴随 vs LB-LMC 无迭代并行流程图 |
| [pdf:p5] | Sec. IV；Eq. (8)–(22) | 隐式网络与显式元件状态空间联立及 A_full 推导 |
| [pdf:p6] | Sec. IV；Fig. 4–7；Table I–II | RLC 拆分、参数/特征值表、73.9 ms 衰减与 74 ms 发散 |
| [pdf:p7] | Sec. IV–V；Fig. 8–13 | 1 ms LB-LMC vs 全显式误差；多速率平滑/外推框图 |
| [pdf:p8] | Sec. V–VI；Fig. 14–15；Table III–IV；Eq. (23)–(24) | 多速率/10 ms 误差表与波形、五域类比、磁链方程 |
| [pdf:p9] | Sec. VI–VII；Fig. 16；Eq. (25)–(38) | 7 阶感应电机、四端口等效图与 stamp（核 Eq. (34)） |
| [pdf:p10] | Sec. VII、VII-A；Fig. 17–19；Table V | VTB 代码流、DSP/x86 规格、二极管桥图/表与 R1 误差 |
| [pdf:p11] | Sec. VII-A–B；Fig. 20–25；Table VI | D2 误差、3 ms 失真、三相逆变图/表、20/250 μs 波形 |
| [pdf:p12] | Sec. VII-B–C；Fig. 26–28；Table VII–VIII | 微网 VTB 图、DC–DC/电缆参数、R7 与 RL5 变载误差 |
| [pdf:p13] | Sec. VII-C–D；Fig. 29–31；Table IX–XI | RL1 误差、液冷 VTB 图、电机/泵热参数、DC–DC 误差 |
| [pdf:p14] | Sec. VII-D、VIII；Fig. 32–33；Ref. [1]–[22] | 转速与 HE1 温度误差、结论（10–20 μs/<10 kHz/FPGA） |
| [pdf:p15] | Ref. [23]–[40]、作者简介 | 文献 [32][34][36][39][40]（前序理论/DSP）与履历 |
