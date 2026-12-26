# Extended Physics-Informed Neural Networks for Parameter Identification of Switched Mode Power Converters With Undetermined Topological Durations

**作者**：Yangxiao Xiang, Hongjian Lin, Henry Shu-Hung Chung
**出处**：IEEE Transactions on Power Electronics, Vol. 40, No. 1, pp. 2235–2247
**年份**：2025
**DOI**：10.1109/tpel.2024.3481158
**Zotero key**：9MWPSD9R
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：DCM 或谐振等变换器存在拓扑持续时间未定模态（如 DCM Buck 二极管续流 $T_C$、断续 $T_D$ 及切换电压 $v_{o\_C}$ 未知）；传统法须加过零检测（ZCD）或 ~10 MHz 高频采样，否则线性近似损精度，常规 PINN 亦因缺分段边界无法训练 [pdf:p1–p2 Sec.I]。
- **方法机制**：提出上下游联合的扩展 PINN（e-PINN），无 ZCD 与高频采样且不扰动运行，仅采主开关通断瞬态 $(i_L,v_o)$ 即可辨识参数并反演未知切换点 [pdf:p2 Sec.I]。上游将 7 维观测量 $[i_{L\_I}(l),v_{o\_I}(l),i_{L\_II}(l),v_{o\_II}(l),i_{L\_I}(l+1),v_{o\_I}(l+1),T_O(l)/T]$ 送入前馈 `ANN_PLG`（Sigmoid）与动态 Sigmoid 约束层 `DynSigConst`，按物理边界输出伪标签 $T_C,v_{o\_C}$（已知 $i_{L\_C}=0,T_D=T-T_O-T_C$）以抑制非物理局部最优 [pdf:p3–p5 Sec.II-B–D]；下游为 $T_O/T_C/T_D$ 建 3 路共享权重残差网络 `ANN_PINN`，预测 $q$ 个隐含中间态并由隐式 $q$ 阶 Runge–Kutta（RK）物理层映射回边界构造加权损失 [pdf:p3–p6 Sec.II-C–D]；半监督梯度下降联合更新两网络与参数 $\lambda$，实现物理规律与伪标签双向促进 [pdf:p4 Sec.II-C] [pdf:p10 Sec.III]。
- **精确边界**：
  - *已验证范围*：DCM Buck（20 kHz、48→24 V），3 组 MATLAB 仿真（DS1–3：202→101 Ω、50.5→101 Ω、18→24 V，1200/1100/1000 切片）与 3 组硬件实测（DS4–6，同工况，1714/1626/1618 切片），及 DS1 消融、扰动与 8 种下采样测试 [pdf:p6–p11 Sec.III–IV]。
  - *显式前置条件*：每周期通断处采 $(i_L,v_o)$ 及 $T_O,T$；拓扑次序先验已知且满足 $i_{L\_C}=0$、关断期 $v_o$ 单降 [pdf:p4–p5 Sec.II-D]；寄生电阻 $R_L=0.195\,\Omega,R_{dson}=0.17\,\Omega$ 固定已知（Fig. 9 示 DCM 低流下 $dv_o/dt$ 对其极不敏感，偏差对余参影响可忽略）[pdf:p6–p9 Fig.9]；需宽动态数据，纯稳态精度退化 [pdf:p11 Table XI]。
  - *本文未涵盖或未报告*：未在其他拓扑时长未定电路（如谐振变换器）或 CCM/DCM 跨模式切换下验证 [pdf:p12 Sec.V]；未在 MCU/树莓派实测训练（实验由示波器采数、RTX 2080Ti 训练；树莓派 4B 1.6 h 系理论推算）[pdf:p10–p12 Sec.IV]；未报告 GPU 实测耗时、优化器型号、batch size、下采样算法及 DS4–6 伪标签实测误差 [pdf:p7–p12 Sec.III–IV]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：隐式 $q$ 阶 RK 正反向离散（$u_t+N[u;\lambda]=0$，Butcher 表 $\{a_{ij},b_j,c_j\}$）：$u_i(k)=u(k+c_i)+\Delta t\sum_{j=1}^q a_{ij}N[u(k+c_j);\lambda]$，$u_i(k+1)=u(k+c_i)+\Delta t\sum_{j=1}^q(a_{ij}-b_j)N[u(k+c_j);\lambda]$ [pdf:p3–p4 Eqs.(2)-(4)]。DCM Buck 状态方程与非线性压降：$di_L/dt=-[(S_w R_{dson}+R_L)i_L+v_o+(1-S_w)V_F-S_w V_{in}]S_c/L$，$dv_o/dt=[(CR_C R\cdot di_L/dt+Ri_L)S_c-v_o]/[C(R_C+R)]$，$V_F=\beta\log(i_L/\alpha+1)$；三段 $(S_w,S_c)=(1,1)/(0,1)/(0,0)$，$\lambda=\{L,C,R_C,R,V_{in},\alpha,\beta\}$ [pdf:p4–p5 Eqs.(5)-(10)]。动态约束 `DynSigConst`：$v_{o\_C}\mapsto (v_{o\_II}(l)-v_{o\_I}(l+1))/(1+e^{-v_{o\_C}})+v_{o\_I}(l+1)$，$T_C\mapsto (T-T_O(l))/(1+e^{-T_C})$ [pdf:p5 Eqs.(11)-(12)]。联合损失 $\text{Loss}=\text{Loss}_1+\mu_1\text{Loss}_2+\mu_2\text{Loss}_3$ [pdf:p6 Eq.(13)]；单参相对误差、$V_F$ 在 $i_F\in[0.2,1.6]$ A 均匀 15 点均差及 $dv_o/dt$ 对数灵敏度见式 (14)–(16) [pdf:p6–p8 Eqs.(14)-(16)]。
- **配置与消融**：Table I 真值（Agilent 4294A）/初值（初差）：$V_{in}$ 48/57.6V(20%)、$L$ 260/234μH(10%)、$C$ 214.5/236μF(10%)、$R$ 101/202Ω(100%)、$R_C$ 0.075/0.15Ω(100%)、$V_F$ 实测拟合 $\alpha=9.8\text{e-4},\beta=0.15$（初值取 75°C 手册 $32.55\text{e-4},0.158$，13.7%）[pdf:p6–p7 Table I]。Table II–VI 超参：`ANN_PLG` 4×30、`ANN_PINN` 5×50 残差、$q=20$（$q=2/5/10/20/50$ 均差 1.73/1.45/1.08/0.75/1.36%）、循环学习率 $\eta=5\text{e-5}$、$\mu_1=\mu_2=10$、8:2 划分、RTX 2080Ti 训练 [pdf:p7–p8 Tables II-VI]。硬件样机：FGH40N60UFD、20 kHz、Keysight DSOS104A 10-bit 示波器（探头 N2873A、TCP202A）[pdf:p10 Sec.IV]。

**表 1：六数据集辨识误差（Table VII）与仿真伪标签 MAE（Table VIII）**[pdf:p9 Tables VII-VIII]

| 数据集(切片) | L | C | RC | R | Vin | VF/(α/β) | Mean | MAE(vo_C/TC) |
|---|---|---|---|---|---|---|---|---|
| 仿DS1 202→101Ω(1200) | 0.9% | 0.4% | 0.3% | 0.1% | 0.2% | 2.6%/(195.8/16.4%) | 0.75% | 0.23mV/210ns |
| 仿DS2 50.5→101Ω(1100) | 0.7% | 0.2% | 0.4% | 0.1% | 0.1% | 4.4%/(173.9/23.1%) | 0.98% | 0.17mV/150ns |
| 仿DS3 18→24V(1000) | 0.3% | 0.2% | 0.4% | 0.4% | 0.1% | 4.6%/(173.8/23.3%) | 1.0% | 0.16mV/110ns |
| 测DS4 202→101Ω(1714) | 0.8% | 0.2% | 7.7% | 4.5% | 1.7% | 4.6%/(203.5/14.6%) | 3.25% | 原文未报告 |
| 测DS5 50.5→101Ω(1626) | 1.1% | 4.0% | 3.9% | 3.3% | 1.2% | 3.3%/(178.1/21.9%) | 2.80% | 原文未报告 |
| 测DS6 18→24V(1618) | 1.2% | 0.5% | 9.2% | 4.1% | 1.7% | 5.0%/(173.8/23.8%) | 3.62% | 原文未报告 |

**表 2：方法对比（Table IX）与抗扰动测试（DS1，Table X）**[pdf:p10 Tables IX-X]

| 方法/扰动 | L | C | RC | R | Vin | VF | Mean/采样率 |
|---|---|---|---|---|---|---|---|
| M1 最小二乘[16] | × | 8% | 0.3% | × | × | × | 100kHz(5点) |
| M2 线性化+GA[17] | 2.3% | 17% | 67% | 60% | 1.7% | 147% | 20kHz |
| M3 常规PINN[18] | 1.2% | 5.3% | 1.1% | 2.4% | 0.4% | × | 20kHz |
| e-PINN(Clean) | 0.9% | 0.4% | 0.3% | 0.1% | 0.2% | 2.6% | 0.75%/20kHz |
| +10-bit ADC量化 | 1.1% | 0.6% | 0.3% | 0.1% | 0.3% | 3.7% | 1.02% |
| +不同步 U[0,2]μs | 1.2% | 3.2% | 5.2% | 0.3% | 0.3% | 6.7% | 2.82% |
| +噪(20mA/40mV) | 1.7% | 7.4% | 4.5% | 0.6% | 0.8% | 4.2% | 3.20% |
| +三扰动叠加 | 2.1% | 16% | 7.7% | 0.9% | 1.2% | 11.4% | 6.55% |

- **下采样与开销**：DS1 随机下采样 100/75/50/33%（Case 1–4）均差 0.75/0.86/1.4/1.5%；同 400 切片动态前/中/后 1/3（Case 5–7）均差 1.3/2.6/3.6%，纯稳态（Case 8）4%（$V_F$ 19.1%）[pdf:p11 Table XI]。单 epoch 算力 78.0 MFLOPs（乘 36.59/加 35.49/激活 5.92），存储 89.0 kB（数据 27/权重 61.5/偏置 0.48/参数 0.0068 kB）；按 $10^6$ epochs 收敛，树莓派 4B（13.5 GFLOPS）推算耗时 1.6 h [pdf:p8 Fig.8] [pdf:p12 Table XII]。
- **原稿微差注记**：① Table I–XII 皆为嵌入式图片表（文本层缺数值），p4 `∈` 乱码、p6 式 (13) 缺 `~`，均以页图核准；② Table III–IV 表题误作 `ALG_PINN`/`ALG_PLG` [pdf:p7 Tables III-IV]；③ 称 6 参数而 $\lambda$ 含 7 量（含 $\alpha,\beta$），Mean 计 6 项 [pdf:p5 Sec.II-D]；④ 式 (5) 记 $R_{load},R_c$，余处记 $R,R_C$；⑤ 通断双刻采样而 Table IX 标 20 kHz [pdf:p10 Table IX]；⑥ 扰动节混写 `Case I`/`Dataset 1` [pdf:p9–p10 Sec.III]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 核心资产 | 内容摘要与建议直看场景 |
|---|---|---|
| [pdf:p1 Sec.I] | — | 题名/作者/DOI、摘要、拓扑时长未定与 ZCD 评述；核对元信息 |
| [pdf:p2 Fig.1–2] | Fig. 1–2 | Buck 与 DCM 三模态等效电路、现有方法综述与 Sec. II-A；核对电路符号 |
| [pdf:p3 Fig.3] | Fig. 3, Eqs.(1–3) | e-PINN 通用框架、伪标签网络与 RK 正向式；直看上下游信号流 |
| [pdf:p4 Fig.4–5] | Fig. 4–5, Eqs.(4–6) | RK 节点图、DCM 开关波形与三类状态标注、状态方程；核对采样点 |
| [pdf:p5 Fig.6] | Fig. 6, Eqs.(7–12) | DCM Buck e-PINN 详图（8-D 切片/共享权重/损失）与 `DynSigConst` |
| [pdf:p6 Table I] | Table I, Eqs.(13–14) | 残差结构、联合损失式(13)波浪号记法、Table I 图片表；核对初真值 |
| [pdf:p7 Fig.7] | Fig. 7, Tables II–IV, Eq.(15) | 二极管 $V_F$ 拟合图、DS1–3 定义、超参与尺寸消融图片表；核对 $\alpha/\beta$ |
| [pdf:p8 Fig.8] | Tables V–VI, Fig. 8, Eq.(16) | $q$/$\mu$ 消融表、DS3 收敛曲线、灵敏度公式与 M1/M2；核对收敛轮次 |
| [pdf:p9 Table VII] | Tables VII–VIII, Fig. 9 | 六集误差主表、$dv_o/dt$ 灵敏度热图、伪标签 MAE 表与扰动设定 |
| [pdf:p10 Table IX] | Tables IX–X, Fig. 10–11 | M1–M3 对比表、扰动误差表、样机实物照与系统框图；核对仪器型号 |
| [pdf:p11 Table XI] | Table XI, Fig. 12–13 | Case 1–8 下采样表、DS6 实测波形与采样点放大图、Case 划分图 |
| [pdf:p12 Table XII] | Table XII | 单 epoch 算力与存储表、树莓派 1.6 h 推算、Sec. V 结论、Ref.[1–17] |
| [pdf:p13 Ref.&Bio] | — | Ref.[18–32] 与三位作者简历照片；追溯常规 PINN[18] 与对比文献 |
