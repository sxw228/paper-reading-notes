# FPGA-based Real-Time Simulation of Floating Interleaved Boost Converter for FCEV Powertrain

**作者**：Hao Bai, Huan Luo, Chen Liu, Rui Ma, Damien Paire, Fei Gao
**出处**：2018 IEEE Transportation Electrification Conference and Expo (ITEC), pp. 90–95（页脚印 ©2018 IEEE，会议由 DOI 对应）
**年份**：2018
**DOI**：10.1109/itec.2018.8450104
**Zotero key**：URY6K7Y9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
FCEV 动力总成采用四相浮地交错升压变换器（FIBC）以获高升压比与低输入纹波 `[pdf:p1 Sec. I]` `[pdf:p2 Sec. II]`。针对 100 kHz 及以上开关频率，按步长约开关周期 1/100 须达纳秒级；CPU 仿真受限于微秒级，FPGA 除法延迟亦制约最小步长 `[pdf:p1 Sec. I]`。本文提出显式积分解耦与系数预存的并行无除法 FPGA 求解器，达成 25 ns 步长 `[pdf:p1 Abstract]` `[pdf:p4 Sec. IV-B]`。

### 方法机制
1. **显式积分解耦**：对 4 个电感电流与 2 个电容电压用前向欧拉法离散，在当步等效为恒流源与恒压源，将整机拆分为 5 个独立并行子电路（SUB1 为输入/输出公共回路，SUB2–SUB5 对应 4 相桥臂） `[pdf:p2 Sec. III-A]` `[pdf:p2 Fig. 2–3]`。
2. **二值电导与无除法查表**：IGBT 与二极管均以二值电导（$G_{on}/G_{off}$）建模；SUB1 系数恒定可预算，SUB2–SUB5 各含 2 个开关（4 种状态组合），离线预存 $2\times 2$ 系数矩阵 $Coef^{(i)}$ 按状态加载相乘，消除实时除法 `[pdf:p2 Sec. III-A]` `[pdf:p3 Sec. III-A]`。
3. **无延迟开关判别**：IGBT 由 PWM 门极信号判定；`PWM != 1` 时直接依据本步起始已得的电感电流 $I_L > 0$ 与否判定二极管通断，不引入一拍延迟 `[pdf:p3 Sec. III-B]` `[pdf:p3 Fig. 4]`。
4. **单周期定时循环（SCTL）实现**：在 LabVIEW FPGA 中划分显式积分、状态识别、子电路计算与历史项更新 4 模块，40 位定点部署于 40 MHz SCTL，单周期完成 25 ns 迭代 `[pdf:p4 Sec. IV-B]` `[pdf:p4 Fig. 7]`。

### 精确边界条件
- **已验证范围**：四相 FIBC（90° 相移 PWM） `[pdf:p1 Fig. 1]` `[pdf:p2 Sec. II]`；离线 MATLAB 对比 Simulink/SPS（Ode23tb，100 ns，开环阻性负载）平均相对误差 < 0.2% `[pdf:p3 Sec. III-D]`；NI PXIe 平台 25 ns 实时仿真与同参数实物样机在闭环电感电流控制下对比 $i_{L1}$ 阶跃波形 `[pdf:p4 Sec. IV-A]` `[pdf:p5 Sec. IV-C]`。
- **显式前置条件**：显式离散须满足全局极点全在单位圆内（文中确认 25 ns 稳定） `[pdf:p3 Sec. III-C]`；开关为二值电导模型，二极管关断依赖 $I_L > 0$ 判据 `[pdf:p2 Sec. III-A]` `[pdf:p3 Sec. III-B]`。
- **未涵盖或未报告**：未报告具体极点值与最大稳定步长 `[pdf:p3 Sec. III-C]`；未报告负载阻值 $R_L$、开环占空比、闭环控制律/参数、实物器件型号与滤波参数 `[pdf:p3 Sec. III-D]` `[pdf:p5 Sec. IV-C]`；未报告 40 位定点小数位宽、资源占比、Fmax 裕量、功耗及 P&R 后实测结果 `[pdf:p4 Sec. IV-B]` `[pdf:p5 Table II]`；实物对比未给定量误差，亦未展示其余三相及输出实验波形 `[pdf:p5 Sec. IV-C]`；多相与其他变换器扩展未验证 `[pdf:p5 Sec. V]`。

## 2. 关键公式、实验配置与核心量化表

### 关键公式
- **纹波比与增益** `[pdf:p2 Eq. (1)–(2)]`：$\frac{\Delta i_{FC}}{\Delta i_L}=\frac{(X-4D)(D-0.25(X-1))}{D(1-D)}$（$X$ 为占空比区间序号，$D$ 为占空比）；常规 Boost $M(D)=\frac{1}{1-D}$，四相 FIBC $M(D)=\frac{1+D}{1-D}$。
- **前向欧拉源更新** `[pdf:p2 Eq. (3)]`：$J_L^{n+1}=J_L^n+\frac{h}{L}V_L^n$，$V_C^{n+1}=V_C^n+\frac{h}{C}I_C^n$（$h$ 为步长）。
- **桥臂子电路求解** `[pdf:p2 Eq. (4)]` `[pdf:p3 Sec. III-A]`：$Y^{(i)}=Coef^{(i)}\cdot S^{(i)}$（$i=2,\dots,5$），$Y^{(i)}=[V_S,I_D]^T$，$S^{(i)}=[V_C,J_L]^T$，$Coef^{(i)}=\frac{1}{G_S+G_D}\begin{bmatrix}G_D & 1\\-G_SG_D & G_D\end{bmatrix}$。
- **历史项更新（$L_1,C_1$）** `[pdf:p3 Eq. (5)]`：$V_{L1}=V_{FC}-V_{S1}$，$I_{C1}=I_{D1}+I_{D2}-I_{out}$。

### 实验配置与核心量化表
- **平台**：离线为 MATLAB 脚本对比 Simulink/SPS（Ode23tb，100 ns，开环阻性负载） `[pdf:p3 Sec. III-D]`；实时台为 NI PXIe-8135 + NI PXIe-7975R（文中称内置 Kintex-7 XC7K70T、40.00 MHz）+ NI-5741 D/A 接示波器（图见 Tektronix MSO2000B），由 LabVIEW 与 NI IP Builder（Vivado HLS）综合 `[pdf:p4 Sec. IV-A–B]` `[pdf:p4 Fig. 6]`。

| 类别 | 参数 / 指标 | 原文报告值 | 证据与口径注记 |
| :--- | :--- | :--- | :--- |
| 电路 | PWM / $V_{FC}$ / $L_1$–$L_4$ | 20 KHz / 72 V / 100 μH | `[pdf:p3 Table I]` |
| 电路 | $C_1$–$C_2$ / $G_{on}$ / $G_{off}$ | 原印 `2200 μH` / `1×10⁻³ S` / `1×10³ S` | `[pdf:p3 Table I]`（电容印 `μH`，两电导均印 `Turn-on Equivalent Conductance`） |
| 离线 | 步长 / 平均相对误差 | 100 ns / < 0.2% | `[pdf:p3 Sec. III-D]`（与 FPGA 25 ns 不同） |
| FPGA | 定点 / 循环 / Clock / Step | 40-bit / SCTL / 40 MHz / 25 ns | `[pdf:p4 Sec. IV-B]` `[pdf:p5 Table II]` |
| FPGA | II / Pipelined / Latency | 1 / NO / 0 | `[pdf:p5 Table II]`（Latency=0 指单周期完成） |
| 资源 | Reg / LUT / DSP48 / BRAM | 624 / 2840 / 83 / 0 | `[pdf:p5 Table II]`（Vivado HLS 估算，未报占比） |
| 实物 | $i_{L1}$ 闭环阶跃 | 13→20 A（1 ms 含纹波）；10→20→10 A（10 s 滤波） | `[pdf:p5 Fig. 8–9]`（无定量误差） |

> **原稿微差**：Sec. III-A 正文称电感/电容源由 (3) 和 (4) 算得，实际均在 Eq. (3)，Eq. (4) 为矩阵式 `[pdf:p2 Sec. III-A]`；Fig. 3 中 SUB1 的 $V_{C1}/V_{C2}$ 位置与 $V_{out}$ 极性与 Fig. 1 相反，SUB4/SUB5 电流源分别印作 $J_{L4}$/$J_{L3}$ `[pdf:p1 Fig. 1]` `[pdf:p2 Fig. 3]`；Fig. 7 印作 `Regsiters` `[pdf:p4 Fig. 7]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与核心资产 | 页面核心证据内容 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| `[pdf:p1]` | Abstract、Sec. I、Fig. 1 | 元信息、纳秒步长与无除法动机、四相 FIBC 拓扑（节点 ①–⑦） | 核对作者与主电路接线 |
| `[pdf:p2]` | Sec. II–III-A、Eq. (1)–(4)、Fig. 2–3 | 纹波/增益公式、显式解耦、5 子电路等效图与前向欧拉式 | 核对拆分与 Fig. 3 标注 |
| `[pdf:p3]` | Eq. (4) 展开、Eq. (5)、Sec. III-B–D、Fig. 4–5、Table I | $Coef^{(i)}$、状态判别、稳定性、参数表与 SPS 对比波形 | 核对 Table I 与 Fig. 5 |
| `[pdf:p4]` | Sec. IV-A–B、Fig. 6–7 | NI PXIe 实拍台与 40 MHz SCTL 四模块并行硬件框图 | 核对硬件清单与数据流 |
| `[pdf:p5]` | Table II、Sec. IV-C、Fig. 8–9、Sec. V、Refs [1]–[2] | 资源/时序表、$i_{L1}$ 闭环阶跃波形对比及结论 | 核对 Table II 与 Fig. 8–9 |
| `[pdf:p6]` | References [2]–[18] | 参考文献（含团队工作 [1]–[3][11][16][18] 与 NI 指南 [17]） | 追溯文献 [10] 与 [18] |
