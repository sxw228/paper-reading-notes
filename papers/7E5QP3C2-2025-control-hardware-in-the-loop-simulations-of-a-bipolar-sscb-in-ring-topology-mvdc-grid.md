# Control Hardware In the Loop simulations of a bipolar SSCB in ring topology MVDC grid

**作者**：Alessio Clerici, Alessandro Veroni, Riccardo Chiumeo
**出处**：2025 Energy Conversion Congress & Expo Europe (ECCE Europe)
**年份**：2025
**DOI**：10.1109/ECCE-EUROPE62795.2025.11238478
**Zotero key**：7E5QP3C2
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：星形多端 MVDC 单极限流阻尼型 SSCB 不适用于环形电网；单极跳闸构成最极端线路不对称（开路极电阻无穷大），引发稳态环流（recirculating currents），致未开断极电流失控且故障段无法隔离 `[pdf:p1–p2 Sec. I]`。

**方法机制**：
- **稳态环流**：忽略 $L, C$ 与控制，以三端理想电压源纯阻环网导 KCL/KVL 电流式，证明环流属稳态现象 `[pdf:p1–p2 Fig. 1, Eq. (1)–(3)]`。
- **双极 SSCB 提速**：限流分断电路拆至 P/N 双极，每极电感减半维持总电感不变；单极分断电容不变使串联等效电容减半，双电容均预充至 $V_g$ 使初始总压翻倍至 $2V_g$，自然角频率增至 $\sqrt{2}$ 倍并引入超前相角 $\varphi$，缩短分断时间 `[pdf:p2–p3 Fig. 4, Eq. (7)–(11)]`。
- **限流与保护**：限流模式下在 $T_{lim}$ 内交替开关 IGBT 与续流晶闸管（限流电感作斩波电感），滞环限流于 $[I_{limmin}, I_{limMAX}]$，随后关断二者并导通分断晶闸管向电容充电至过零 `[pdf:p2 Fig. 3]`。3 馈线两端配 6 台方向性双极 SSCB，正向过流动作、反向闭锁，远端因近端电感平滑上升更慢，凭方向性过流隔离极间短路 `[pdf:p1 Abstract]` `[pdf:p4 Sec. III, Fig. 5]`。

**精确边界**：
- **已验证**：2000 V 三端环网 SSCB3–4 馈线距 SSCB3 1 km 处 P-N 短路，CHIL 对比单极 SSCB3 与双极 SSCB3/4 电流及分断时间 `[pdf:p4–p5 Fig. 5–8]`。
- **前置简化**：环流忽略 $L, C$ 与控制 `[pdf:p1 Sec. I]`；解析分断按 $R_g=0$ 且无限流（$I_{Llim}(t_1)=I_k$，最大电容应力）导出 `[pdf:p2–p3 Sec. II]`；CHIL 仅实现 SSCB3/4 控制，余 4 台未仿真 `[pdf:p4 Sec. III]`。
- **未报告**：离线波形略去 `[pdf:p4 Sec. III]`；未报告极对地/高阻/多位置故障、重合闸、SSCB1/2/5/6 波形及电容峰值电压；未报告 OPAL-RT 型号、FPGA 资源（LUT/FF/DSP/BRAM）与延时；无功率样机 `[pdf:p4–p5 Sec. III–IV]`。

## 2. 关键公式、实验配置与核心量化表

**关键公式**（16 项符号表见 `[pdf:p2 Table I]`）：
- **纯阻环网电流** `[pdf:p1 Eq. (1)–(2)]` `[pdf:p2 Eq. (3)]`：对称时 $I_{ijP}=I_{ijN}=(V_i-V_j)/(2R_{ij})$；仅线路 1 不对称（$R_{12P}\neq R_{12N}$），令 $R_s=R_{13}+R_{23}, D=R_{12N}(2R_{12P}+R_s)+R_{12P}R_s$，则 $I_{12P}=(V_1-V_2)(R_{12N}+R_s)/D$，$I_{12N}=(V_1-V_2)(R_{12P}+R_s)/D$。
- **单极分断** `[pdf:p2 Eq. (4)]` `[pdf:p3 Eq. (5)–(6)]`：$\ddot{I}_{Llim}+(R_g/L)\dot{I}_{Llim}+I_{Llim}/(LC)=0$（$L=L_{lim}+L_l, C=C_{lim}, \omega_N=1/\sqrt{LC}$）；$R_g=0$ 得 $I_{Llim}(t)=I_k\cos(\omega_N[t-t_1])$，$T_i=\pi/(2\omega_N)$（$t\ge t_1$）。
- **双极分断** `[pdf:p3 Eq. (7)–(11)]`：$C_{limT}=C_{lim}/2, \omega_N'=\sqrt{2}\omega_N$；初值 $I_{Llim}(t_1)=I_k, \dot{I}_{Llim}(t_1)=(-V_g-R_g I_k)/L$；$R_g=0$ 得 $I_{Llim}(t)=A\cos(\omega_N'[t-t_1]+\varphi)$，$T_i'=(\pi-2\varphi)/(2\sqrt{2}\omega_N)$，其中 $A=\sqrt{I_k^2+K^2}, \varphi=\mathrm{atg}(K/I_k), K=V_g/(\sqrt{2}\omega_N L)$。

**拓扑与平台（目视核对）**：
- **器件拓扑**：单极正极全桥 $D_1$–$D_4$ 串 IGBTp（带反并联二极管）与 $L_{lim}$，发射极经 $T_{fp}$ 接负极，集电极经 $T_i, C_{lim}, R_{cr}$ 接负极，$C_{lim}$ 下端经 $D_i$ 接 $T_{fp}$ 阴极；测试回路 $V_g$ 串 $L_l$ 接 $(R_l-R_g)$ 与 $R_g$，Fault 旁路 $(R_l-R_g)$ `[pdf:p2 Fig. 2]`。双极两极各置全桥（D1P–D4P/D1N–D4N）、IGBTP/DfP、IGBTN/DfN、Llim/2、TiP/ClimP、TiN/ClimN，由 RcrP/N 跨极预充至 $V_g$；原图仅正极标 DiP 与 TfP（负极未标 DiN/TfN）`[pdf:p3 Fig. 4]`。
- **环网与 CHIL**：三端环网经 Δ/Y 变接 MVAC，挂 DC/DC（接 LVDC 与 GD）及双端供电 MVDC 负荷，$t=0$ s 短路 `[pdf:p4 Fig. 5]`。离线 Simulink；CHIL 主电路在 OPAL-RT FPGA，SSCB3/4 控制在外置 CMOD A7（Artix-7）`[pdf:p4 Sec. III]` `[pdf:p5 Table V]`。

**表 2-1：SSCB 参数与分断时间** `[pdf:p3 Table II]` `[pdf:p4–p5 Fig. 6–7, Sec. III]`

| 参数/指标 | Monopolar | Bipolar |
|---|---|---|
| Vg/Ik/Tlim | 2000 V / 5000 A / 200 ms | 同左 |
| IlimMAX/Lllimmin(Ilimmin) | 4700 A / 4300 A | 同左 |
| Lim=Ll / Clim=ClimP=ClimN | 0.5 mH / 1.3 mF | 每极 Llim/2；ClimT=Clim/2 |
| 解析分断（$R_g=0$，无限流） | Ti=1.8 ms | Ti’=1 ms |
| CHIL 实测（SSCB3 $I_{P3}$） | 1.4 ms（负极环流） | 850 µs（两极重合） |

**表 2-2：环网参数与步长** `[pdf:p4 Table III]` `[pdf:p5 Table IV–V]`

| 类别 | 原表参数值 |
|---|---|
| AC/DC（×3） | MVDC 2000 V；AC 406 V；5 MVA；35 µH；1.95 kHz；100 mF |
| 负荷/DC-DC（×2） | MVDC 2000 V, 2 MW；DC/DC 2000/750 V, 1 MW, 75 µH, 5 kHz, 10 mF |
| 馈线长度 | SSCB1–2: 7 km(2/4/1)；SSCB3–4: 5 km(1/1/3,故障距 SSCB3 1 km)；SSCB5–6: 9 km(4/3/2) |
| 线路参数 | 0.001 Ω/km；0.13 mH/km；2.75 µF/km |
| 步长（Table V） | Ts 1 µs(Simulink)；TsFPGA 1 µs(OPAL-RT)；TsCPU 20 µs(CPU)；TsA7 1 µs(CMOD A7) |

**原稿口径注记**：(1) $T_i'$ 在 `[pdf:p2 Table I, Fig. 3-b]` 为含限流分断时间，在 `[pdf:p3 Eq. (11), Table II]` 复用为双极无限流分断时间；(2) `[pdf:p5 Sec. III]` 对比实测 1.4 ms/850 µs 误引 Table I（实为 `[pdf:p3 Table II]`）；(3) 解析与实测降幅 44.4% 与 39.3%，`[pdf:p5 Sec. IV]` 称“around 50%”；(4) 印误：Table I 印 SSCR inductive current，Table II 印 Lllimmin、Lim=Ll，Eq. (9) 印 Llim+LI，表用逗号小数点、正文用句点 `[pdf:p2–p5]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图场景 |
|---|---|---|---|
| `[pdf:p1]` | Meta, Sec. I, Fig. 1, Eq. (1)–(2) | 元数据、引言、纯阻环网与对称式 | 核对元数据与 Fig. 1 极性及电阻编号 |
| `[pdf:p2]` | Sec. I–II, Eq. (3)–(4), Table I, Fig. 2–3 | 环流式、符号表、单极拓扑、时序、微分方程 | 核查单极全桥、$T_i, C_{lim}, D_i, T_{fp}, R_{cr}$ 与 $T_i'$ |
| `[pdf:p3]` | Sec. II, Eq. (5)–(11), Fig. 4, Table II | 单/双极推导、双极拓扑、选型与解析分断 | 核对 Fig. 4（DiP, TfP、预充）与 Eq. (9)–(11) |
| `[pdf:p4]` | Sec. III, Fig. 5, Table III, Fig. 6–7 | 六 SSCB 环网、变流器表、CHIL、SSCB3 波形 | 核对 6 测点方向、Fig. 6 环流与 Fig. 7 重合 |
| `[pdf:p5]` | Sec. III–IV, Fig. 8, Table IV–V, Ref. [1]–[14] | SSCB4 波形、实测、线路与步长表、结论 | 核对 Fig. 8、误引 Table I 处及 Table IV–V |
| `[pdf:p6]` | Ref. [15]–[19] | 参考文献 [15]–[19]（先前 CHIL 与手册） | 追溯文献 [15, 16] 与 Cmod A7 手册 |
