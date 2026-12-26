# Real-time Simulation Method for Power Electronic Converters Based on the Ideal Switch Model

**作者**：Zonghui Sun, Zhuolan Li, Wenao Li, Yu Zhang
**出处**：2025 10th Asia Conference on Power and Electrical Engineering (ACPEE)
**年份**：2025
**DOI**：10.1109/acpee64358.2025.11040543
**Zotero key**：AC22JMFT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：5 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
理想开关模型（导通零阻、关断无穷阻）计算量低，但在定步长实时仿真中电感电流难精确归零，无法识别二极管半桥臂仅在零电流时进入的封锁模式（blocking mode），导致前/后向欧拉离散均出现过零振荡 [pdf:p1 Sec. I]。文献 [12] 的过零强置零法虽可将过零电流清零，但传统方式仅靠门极退出封锁，二极管桥臂置零后无法自动退出 [pdf:p3 Sec. II-B]。

### 方法机制
论文以 $g_1$–$g_4$ 全置低电平的四象限变流器（4-QC）不控整流工况为例 [pdf:p1–p2 Sec. II]，提出非迭代封锁识别方法：

1. **半桥等效与显式解耦**：视理想开关为 $R_{on}=0$、$R_{off}=\infty$ 特例，沿用 [11] 半桥等效法以受控电流源 $i_a$ 和受控电压源 $v_b$ 等效半桥臂，并用前向欧拉解耦状态与开关量求解 [pdf:p2 Sec. II-A, Fig. 2, Eqs. (1)–(2)]。
2. **过零置零与退出判据**：以相邻拍 $i_L$ 乘积符号置位 $flag$ 并借 [12] 强置 $i_L=0$ [pdf:p3 Sec. II-B, Eqs. (5)–(6)]。封锁时电感等效导线、四管均为 $R_{off}$，由叠加定理得 $v_1,v_2$，以正偏条件 $v_1>0$ 或 $v_2>0$ 自动退出 [pdf:p3 Sec. II-B, Fig. 4, Eqs. (7)–(8)]。
3. **非迭代流程与移位加法**：每步依次更新状态 → 更新 $flag(k)$ → 分支定状态码 $\sigma_h(k)\in\{0,1,2\}$（Fig. 3 中 0 封锁 $\{0,0,0,0\}$、1 为 $\{0,1,1,0\}$、2 为 $\{1,0,0,1\}$）→ $\sigma_h(k)=0$ 置 $i_L(k)=0$ → 更新 $i_1,i_3,v_2,v_4$ [pdf:p2 Fig. 3] [pdf:p3 Fig. 5]。因 Eq. (2) 全为变量乘常量，FPGA 以移位加法代乘并用 BRAM 存交流源 [pdf:p3–p4 Sec. II–III]。

### 精确边界条件
- **已验证范围**：单相 4-QC 在 $g_1$–$g_4=0$ 不控整流稳态、20 ns 步长下的离线对比（参考 MATLAB/Simulink）与 XC7K325TFFG900-2 FPGA 示波器实时输出及资源统计 [pdf:p1–p4 Sec. II–III, Tables I–III, Figs. 6–8]。
- **显式前置条件**：理想开关假设；Eqs. (3)–(4) 仅适用单桥臂一通一断态；封锁推导假定 $i_L=0$ 后电感等效导线且四管关断电阻同为 $R_{off}$；定点位宽见第 2 节 [pdf:p2–p4 Sec. II–III]。
- **本文未涵盖或未报告**：未验证 PWM 受控开关（含死区与四象限切换）、三相/多电平拓扑及动态扰动；未给无封锁识别或已有方法对照波形、误差与资源数据；未报告 Simulink 求解器、参考步长、器件非理想参数与误差统计窗口；未报告 FPGA 时钟、单步周期数、$f_{\max}$、DAC 型号/位宽/延迟及实时定量误差 [pdf:p1–p5]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **状态与离散方程** [pdf:p2 Eqs. (1)–(2)]：$\dot{x}=M_A x+M_B u+M_i i+M_v v$；$x(k)=(I+\Delta t M_A)x(k-1)+\Delta t M_B u(k-1)+\Delta t M_v v(k-1)+\Delta t M_i i(k-1)$，其中 $x=[i_L,v_C]^T$，$u=v_{in}$，$i=[i_1,i_3]^T$，$v=[v_2,v_4]^T$。
- **桥臂开关表达式** [pdf:p2 Eqs. (3)–(4)]：Eq. (3) 为 $i_1=\frac{R_2}{R_1+R_2}i_L-\frac{1}{R_1+R_2}v_o$、$v_2=-\frac{R_1 R_2}{R_1+R_2}i_L-\frac{R_2}{R_1+R_2}v_o$；Eq. (4) 对 $(i_3,v_4)$ 同构，下标 $(1,2)\to(3,4)$，右乘向量同为 $[i_L,v_o]^T$（$R_1$–$R_4$ 为开关等效电阻）。
- **过零检测与置零** [pdf:p3 Eqs. (5)–(6)]：$i_L(k+1)i_L(k)<0$ 时 $flag(k+1)=1$、$>0$ 时为 $0$；$flag(k+1)=1$ 置 $i_L(k+1)=0$，$=0$ 时 $i_L(k+1)=\frac{\Delta t v_L(k)}{L}+i_L(k)$。
- **封锁退出与误差** [pdf:p3 Eqs. (7)–(8)] [pdf:p4 Eq. (9)]：$v_1=(v_{in}-v_C)/2$，$v_2=(-v_{in}-v_C)/2$；退出判据 $v_{in}>v_C$ 或 $-v_{in}>v_C$；二范数相对误差 $\delta\%=\|X_{ref}-X_{model}\|/\|X_{ref}\|\times 100\%$。

### 实验配置与核心量化表
| 类别 | 项目 / 指标 | 原文报告值 | 依据定位 |
|---|---|---|---|
| 电路参数 | $R_o$ / $L$ / $C$ / $v_{in\_max}$ / 频率 | 10 Ω / 5 mH / 500 μF / 381 V / 50 Hz | [pdf:p2 Table I] |
| 平台与步长 | 步长 / FPGA / 板卡 / 工具 | 20 ns / XC7K325TFFG900-2 / AX7325B / HDL + Vivado + DAC + 示波器 | [pdf:p1 Abstract] [pdf:p4 Fig. 7] |
| 定点与运算 | 变量 / 系数小数 / 乘法实现 | 40 bit（1 符号 + 10 整数 + 29 小数）/ 29 bit / 移位加法代乘 | [pdf:p3–p4 Sec. II–III] |
| 离线绝对误差 | $i_L$ / $v_C$（vs. Simulink） | < 0.03 A / < 0.15 V | [pdf:p3 Sec. III] [pdf:p4 Fig. 6] |
| 二范数误差 | $\delta\%$（$i_L$ / $v_C$） | 0.0891% / 0.0565%（正文与结论表述为 “less than”） | [pdf:p4 Table II] [pdf:p5 Sec. IV] |
| 实时波形 | 频率与纵轴刻度（$i_L$ / $v_C$） | 50 Hz（15 A/div）/ 100 Hz（40 V/div）；横轴未标 | [pdf:p4 Sec. III, Fig. 8] |
| FPGA 资源 | LUTs / FFs / BRAMs / DSP48s | 1351 (0.66%) / 327 (0.08%) / 5 (1.12%，存交流源) / 0 | [pdf:p4 Table III] |

**原稿口径与印刷注记**：① 输出电容电压混用 $v_o$（Fig. 1–2、Eqs. (3)–(4)、Fig. 4）与 $v_C$（$x$、Eqs. (7)–(8)、Fig. 5–8、Table II）[pdf:p2–p4]；② Fig. 5 框图标 `Eq.(4)` 更新 `flag(k)`（正文为 Eq. (5)），仅标 `Eq.(3)` 更新 $i_1,i_3,v_2,v_4$（正文 $i_3,v_4$ 为 Eq. (4)）[pdf:p2–p3]；③ Fig. 8 图注误印 `Offline simulation`，正文与图内标题均为 `Real-time simulation` [pdf:p4 Fig. 8]；④ Table II 给出精确值 0.0891% / 0.0565% 而正文/结论写 “less than”，结论称 LUT 占用最多仅 0.66% 而 Table III 占比最高项为 BRAM（1.12%）[pdf:p4–p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 元数据、Abstract、Sec. I–II 开头 | 题名、华中科技大学四位作者与基金/通讯、ACPEE 2025 页眉与 DOI；过零振荡成因与不控整流设定 | 核对元数据、资助与测试前提 |
| [pdf:p2] | Sec. II-A/B、Fig. 1–3、Table I、Eqs. (1)–(4) | 4-QC 拓扑（Fig. 1）、参数（Table I）、半桥等效（Fig. 2）、Eqs. (1)–(4) 与 $(i,v)$ 状态图（Fig. 3） | 核对开关极性、Eqs. (3)–(4) 与状态编号 |
| [pdf:p3] | Sec. II-B 续、Sec. III 开头、Fig. 4–5、Eqs. (5)–(8) | 封锁态全 $R_{off}$ 等效图（Fig. 4）、过零置零与退出判据（Eqs. (5)–(8)）及流程图（Fig. 5） | 核对退出推导、Fig. 5 分支与标号偏移 |
| [pdf:p4] | Sec. III 续、Sec. IV 开头、Fig. 6–8、Eq. (9)、Tables II–III | 20 ns 离线对比与误差（Fig. 6）、实验台（Fig. 7）、示波器波形（Fig. 8）、Eq. (9)、Tables II–III 与定点格式 | 查验误差波形、Fig. 8 实时图与误印、资源账 |
| [pdf:p5] | Sec. IV 续、References [1]–[12] | 全文结论及 12 篇参考文献（含半桥等效 [11] 与过零置零 [12]） | 追溯 [11][12]，核对结论与正文微差 |
