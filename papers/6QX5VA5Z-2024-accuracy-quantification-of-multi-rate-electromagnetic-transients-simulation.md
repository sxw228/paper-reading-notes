# Accuracy Quantification of Multi-Rate Electromagnetic Transients Simulation

**作者**：Huanfeng Zhao, Ajinkya Sinkar, Aniruddha M. Gole, Yi Zhang
**出处**：IEEE Transactions on Power Delivery, Vol. 39, No. 2, pp. 1051–1062
**年份**：2024
**DOI**：10.1109/TPWRD.2023.3348467
**Zotero key**：6QX5VA5Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 问题与局限
含换流器电网需小步长 EMT 仿真，全网小步长算力开销过大，常分区行多速率仿真（开关子网用 Δt，其余用 ΔT=MΔt）[pdf:p1–p2 Sec. I]。既有评估有三类局限：与 TSA 潮流对比不反映宽频暂态精度；逐元件分析不代表整体精度；线性化切换法忽略接口上/下采样，且既往方法假定单频激励仅产同频响应，忽略频率混叠 [pdf:p2–p3 Sec. I, III]。

### 1.2 方法机制
论文建立纯频域量化法，无需运行多速率时域仿真即可由网络参数一次性求精度谱 [pdf:p2 Sec. I]：
1. **重构变换（RT）**：假定网络无 [0,2π/Δt] 外频谱，以带限 DTFT 由离散样本 x_sim(nΔt) 唯一重构连续频谱 X_rc(jω)，以 FFT 计算 [pdf:p2 Eq. (1)–(3)]。
2. **接口采样建模**：基于 Moreira–Martí 的 MATE 框架 [pdf:p1 Sec. I]、[pdf:p3 Sec. IV-B]。直接降采样（M=ΔT/Δt）按 2πl/(MΔt) 移频叠加引发混叠与折叠频率 [pdf:p4 Eq. (5), Fig. 3]；滑动平均后降采样串联低通 H_a(jω)，抑高频混叠但引低频幅值误差 [pdf:p4–p5 Eq. (6)–(7), Fig. 4, Table II]；线性插值上采样将大步长已知历史电流源插值至小步长时刻并全网求解，低通 H_int(jω) 在 ω>2π/(MΔt) 强衰减，截断为 H_int^a(jω) [pdf:p5 Eq. (8)–(10), Fig. 5]。
3. **DSS 联立与精度谱**：利用 Dommel 伴随电路与梯形法解描述符状态空间（DSS）的等价性，先求大步长线性子网 ΔT 频域解 X_L [pdf:p6 Eq. (11)–(14)]；再对每步 Δt 全网联立求解（历史项插值、当前项不插值）作 RT 变换，代入 X_L 与平均降采样电流 I_link_ΔT 得状态频谱 X_S [pdf:p6–p7 Eq. (15)–(20)]。经矩阵 C 得边界电压 V_bnd_mrate=Z_multi_rate·I+V_alias（单速率无 V_alias；增广 C 可观任意内部量）[pdf:p7–p8 Eq. (21)–(24), Fig. 7]。在带宽 f_link-max、f_s-max 内施单位激励，定义阻抗误差谱 A_Z 与混叠误差上界谱 A_E [pdf:p9–p10 Eq. (25)–(32)]。

### 1.3 核心发现、边界与未报告项
- **反直觉结论与划区**：VSC+IEEE 39 算例中，多速率（50/1 μs）边界最大阻抗误差 A_Z 显著高于 50 μs 单速率，说明接口上下采样劣化边界精度；因小步长侧局部精度更高，划区边界应距高频源留足电气距离以衰减高频 [pdf:p10–p11 Sec. VII-A, Fig. 12]。
- **前提与限制**：① 仅推导两子网整数倍双步长（ΔT=MΔt），三子网及以上留待后续 [pdf:p4 Sec. IV-B-1]、[pdf:p11 Sec. VIII]；② 快速非线性须全置小步长侧且假定精确，大步长侧慢动态非线性作有限带宽源 i_s，其余线性 [pdf:p5 Fig. 6]；③ 忽略 ω>2π/(MΔt) 插值镜像 [pdf:p5 Eq. (10)]；④ 推导限于梯形法与 MATE 插值/平均接口，未验其他接口 [pdf:p3 Sec. IV-B]、[pdf:p6 Sec. V-A]。
- **未报告项**：时域仿真软件/求解器、IEEE 39 详细元件参数、精度谱自身耗时 [pdf:p8–p10 Sec. V-G, VII]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 关键公式
- **RT 与降采样**：X_rc=Δt·Σx_sim(nΔt)e^(-jωnΔt)（ω∈[0,2π/Δt]）[pdf:p2 Eq. (3)]；X_aT=Σ_{l=0}^{M-1}X_t(jω_l)H_a(jω_l)，ω_l=ω+2πl/(MΔt)，H_a=(1/M)e^(-jω(M-1)Δt/2)sin(ωMΔt/2)/sin(ωΔt/2) [pdf:p4 Eq. (5)–(7)]。
- **插值与边界**：H_int=(1/M²)[sin(ωMΔt/2)/sin(ωΔt/2)]²，X_Δt=H_int^a X_{MΔt} [pdf:p5 Eq. (8)–(10)]；Eẋ=−Gx+B_link i_link+B_s i_s [pdf:p6 Eq. (12)]；V_bnd_mrate=Z_multi_rate·I+V_alias（p7 脚注 1）[pdf:p7–p8 Eq. (20)–(24)]。
- **精度谱**：A_Z=max_{i,j}(|ΔZ_ij|/max_k|Z_th,ik|)（ω≤2πf_link-max）；A_E=max_i(ΔV_alias,i)（ω≤π/Δt）[pdf:p10 Eq. (31)–(32)]。

### 2.2 算例配置与量化表
- **算例 1（RLC）**：左 Δt=50 μs（v_s、1 Ω、0.005 H∥1 Ω、40 μF），右 ΔT=500 μs（M=10，50 μF、0.001 H∥10 Ω、100 Ω）；180/2060 Hz（各 10 kV），测 i_s [pdf:p3 Fig. 1, Eq. (4)]、[pdf:p5 Table II]。
- **算例 2（VSC+IEEE 39）**：两电平 VSC（±500 kV、1000 MW、60 Hz、1.98 kHz PWM、1000 MVA 500/230 kV 变、边界 1 Ω/40 μF）用 Δt=1 μs；IEEE 39 用 ΔT∈{10,50,100} μs；调制比 0.8 于 0.15 s 降 0.5；测 v_N2_a，f_link-max=2.5 kHz、f_s-max=100 Hz；i5-9400@2.90 GHz/12 GB 仿 250 ms [pdf:p8–p10 Sec. V-G, VII, Fig. 8]。

**表 A：算例 1 源电流 i_s 幅值** [pdf:p3 Table I]、[pdf:p4 Sec. IV-B-2]、[pdf:p5 Table II]

| 频率 | 理论解 | 无平均 | 带平均 |
|---|---|---|---|
| 60 Hz | 未列 | 0.7351 kA（p4:0.7356） | 0.022 kA |
| 180 Hz | 1.034 kA | 1.034 kA | 1.198 kA（偏差~15.8%） |
| 1820/1940 Hz | 未列 | 8.1×10⁻³/5.5×10⁻⁴ kA | 9.7×10⁻³/1.7×10⁻⁵ kA |
| 2060 Hz | 3.05 kA（p5:2180） | 3.344 kA | 3.344 kA |

**表 B：算例 2 精度谱与 250 ms 耗时** [pdf:p8–p11 Sec. V-G, VII, Fig. 10–12]

| 方案（Δt/ΔT） | 耗时 | A_Z（≤2.5 kHz,10%） | A_E | 时域 v_N2_a（对 1 μs） |
|---|---|---|---|---|
| 1 μs 单速率 | 2026.69 s | — | — | 参考基准 |
| 1/10 μs | 未报告 | 全频 ≤10% | 忽略 | 1980 Hz 纹波误差小 |
| 1/50 μs | 未报告 | <2.5 kHz 超限 | 忽略 | 高频纹波误差显著 |
| 1/100 μs | 30.07 s | <2.5 kHz 超限 | 忽略 | 吻合 Eq.(24)；偏差最大 |
| 50 μs 单速率 | 未报告 | 远低于 1/50 μs | 无混叠 | 未报告 |

**原稿微差**：① 无平均 60 Hz p4 为 0.7356 kA，p3/p5 表为 0.7351 kA [pdf:p3–p5 Table I–II]；② p3 “does match” 与 Table I（3.05 vs 3.344 kA）相反，p5 表印 2180 Hz [pdf:p3 Sec. III]、[pdf:p5 Table II]；③ p4 印 “M=68 and 10”，Fig. 4 为 M=6,8,10 [pdf:p4 Fig. 4]；④ p11 Fig. 12 纵轴标 “A_Z %” 但用 0–0.4 刻度（0.2 叠印 “(b)”），高频端约 0.45，对照 p10 Fig. 10（0–100 标度约 40%–45%）实为小数 [pdf:p10–p11 Fig. 10, Fig. 12]；⑤ 笔误：p7 引 IV-C（实 V-C）、p8 印 Δt=100 μs、p9 印 I_link_Δtlink_Δt、p10 引 V-F（实 V-G）且混用 f_link-high/f_link-max [pdf:p7–p10 Sec. V–VII]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码与定位 | 内容与回查点 |
|---|---|
| [pdf:p1 Sec. I] | 元数据、多速率 EMT 与 MATE/SSN 流程 |
| [pdf:p2 Eq. (1)–(3)] | 既有综述、两大贡献、带限重构变换 RT |
| [pdf:p3 Fig. 1–2, Table I] | RLC 电路、混叠表与上下采样框图 |
| [pdf:p4 Fig. 3–4, Eq. (5)–(7)] | 60/2060 Hz 混叠、平均响应 H_a 与微差 |
| [pdf:p5 Table II, Fig. 5–6] | 平均对比表、插值截断与线性分区框图 |
| [pdf:p6 Eq. (11)–(15)] | DSS 建模、大步长单速率与历史源插值 |
| [pdf:p7 Eq. (16)–(22)] | 小步长状态频谱与脚注 1 展开 |
| [pdf:p8 Fig. 7–8, Eq. (23)–(24)] | 戴维南失真等效、VSC+IEEE 39 与耗时 |
| [pdf:p9 Fig. 9, Eq. (25)–(30)] | V_N2_a 频谱误差与混叠上界 |
| [pdf:p10 Fig. 10–11, Eq. (31)–(32)] | 精度谱 A_Z/A_E 与纹波放大 |
| [pdf:p11 Fig. 12, Sec. VIII] | 多/单速率 A_Z（查小数标度）与双子网边界 |
| [pdf:p12 Refs, Biographies] | 文献 [19]–[25] 与作者履历 |
