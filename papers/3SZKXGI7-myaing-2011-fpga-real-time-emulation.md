# FPGA-Based Real-Time Emulation of Power Electronic Systems With Detailed Representation of Device Characteristics

**作者**：Aung Myaing, Venkata Dinavahi
**出处**：IEEE PES General Meeting（PDF 首页版权行 978-1-4577-1002-5/11/$26.00 ©2011 IEEE）
**年份**：2011
**DOI**：10.1109/pes.2011.6039125
**Zotero key**：3SZKXGI7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
商用实时数字仿真器（RTDS、RT-LAB PC 集群）依赖 DSP 或通用处理器，多采用理想开关、开关函数或平均模型，难以在纳秒尺度实时复现 IGBT 非线性开关瞬态、损耗、拖尾电流及二极管反向恢复；SABER、SPICE 等离线器件级工具需迭代求解非线性方程，耗时过高，难以用于多电平电机驱动实时仿真 [pdf:p1] [pdf:p2]。

### 方法机制
1. **实测与标幺化查表（LUT）**：以 0.2 ns 分辨率测取 Powerex CM50DU-24F IGBT 模块硬开关开通、关断、拖尾电流与反并联二极管反向恢复波形；基于电压电流上升/下降时间近似恒定且幅值与终值成比例的特性，按 12.5 ns（80 MHz 时钟）平均并归一化为标幺特性存入 FPGA 片上 RAM LUT，实时按瞬时幅值缩放重构开关波形 [pdf:p2–p5]。
2. **三电平 12 脉冲 VSC 状态机**：单相桥臂含 4 只 IGBT（A1–A4）、4 只反并联二极管（D1–D4）与 2 只钳位二极管（D5、D6），排除 11 种无效组合及故障状态，保留 5 种合法状态（3 种导通状态与 2 种死区状态）[pdf:p5]。FPGA 以 12.5 ns 步长运行，接收 2 路门极信号经死区计数器（$2\ \mu\text{s}$）生成互补门极，由负载电流 $i_{\text{out}}$ 符号比较器驱动 5 状态机查表输出 $v_{\text{out}}$ 与 $I_{\text{DC}}$，复制三份构成三相 VSC；电压电流采用 24 位有符号定点数（19.5 格式），门极信号为单比特 [pdf:p6] [pdf:p7]。
3. **多速率驱动全系统集成**：单片 Altera Stratix EP1S80F FPGA 上用 VHDL 集成 12.5 ns 三电平 VSC、$10\ \mu\text{s}$ 梯形法离散五阶静止坐标系鼠笼感应电机、$62.5\ \mu\text{s}$（16 kHz）直接磁场定向控制（FOC）及 8 kHz（$125\ \mu\text{s}$）双三角载波非对称规则采样 PWM（注入 1/6 三次谐波使调制度提升 15%）[pdf:p6–p8]。

### 精确边界条件
- **已验证范围**：器件级开关波形与五项损耗在 300 V、15 A（8 kHz、调制度 1.0）对比实测，损耗误差 0.27%–0.51% [pdf:p3] [pdf:p4] [pdf:p8] [pdf:p9]；系统级稳态（$\omega_r^* = 377\ \text{rad/s}$）与四类暂态（150 rad/s 启动、阶跃至 377 rad/s、反转至 -377 rad/s、突加/突卸 100 N·m 负载）经示波器输出并与 MATLAB/Simulink 离线仿真核对 [pdf:p2] [pdf:p9] [pdf:p10]。
- **显式前置条件**：假设开关上升/下降时间恒定且波形可按终值幅值线性标幺缩放 [pdf:p3] [pdf:p4]；不含变流器故障开关状态 [pdf:p5]；损耗计算忽略探头扰动、测量误差及超快续流二极管开通损耗 [pdf:p4]；实测受实验设备额定限制在 300 V、15 A 完成（手册条件为 600 V、50 A）[pdf:p3] [pdf:p4]。
- **本文未涵盖或未报告**：未含变流器故障工况与热网络/结温耦合 [pdf:p5]；未报告结温对 LUT 的修正；未给出系统级实时与离线仿真的逐点误差表（图 19–20 仅示波器轨迹）[pdf:p9] [pdf:p10]；未报告外接实体控制器的闭环 HIL 实测（控制器集成于同片 FPGA）[pdf:p7]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **开关瞬时功率与开关能量**（式 1–2）[pdf:p4]：
  $$p_{\text{sw}}(t) = v_{ce}(t) \cdot i_c(t), \quad E_{\text{sw}} = \int_{t_0}^{t_1} v_{ce}(t) \cdot i_c(t)\,dt$$
  其中 $t_0, t_1$ 为开通或关断瞬态起止时刻；二极管关断损耗采用 $v_d(t)$ 与 $i_d(t)$ 按同式计算 [pdf:p4]。
- **导通功率与导通能量**（式 3–4）[pdf:p4]：
  $$p_{\text{cond}}(t) = V_{ce(\text{sat})} \cdot i_c(t), \quad E_{\text{cond}}(t) = p_{\text{cond}}(t) \cdot t_{\text{cond}}$$
  其中 $t_{\text{cond}} = t_{\text{sw}} - t_{d(\text{on})} - t_{\text{on}} + t_{d(\text{off})}$，$t_{\text{sw}}$ 为门极导通持续时间 [pdf:p4]。
- **感应电机五阶静止坐标系模型**（式 5–11）[pdf:p6]：
  $$\dot{\mathbf{x}} = \mathbf{A}\mathbf{x} + \mathbf{B}\mathbf{u}, \quad \mathbf{y} = \mathbf{C}\mathbf{x}$$
  $$\mathbf{x} = [\lambda_{\alpha s}\ \lambda_{\beta s}\ \lambda_{\alpha r}\ \lambda_{\beta r}]^T, \quad \mathbf{u} = [V_{\alpha s}\ V_{\beta s}]^T, \quad \mathbf{y} = [i_{\alpha s}\ i_{\beta s}\ i_{\alpha r}\ i_{\beta r}]^T$$
  $$\dot{\omega}_r(t) = \frac{P}{2J}[T_e(t) - T_L(t)], \quad T_e(t) = \frac{3}{2}\frac{P}{2}[i_{\beta s}(t)i_{\alpha r}(t) - i_{\alpha s}(t)i_{\beta r}(t)]$$
  （注：式 11 按原稿印刷式照录，未显式写出互感系数 $L_m$ [pdf:p6]。）

### 实验与仿真平台配置
- **被测器件与测试电路**：Powerex CM50DU-24F 双管 IGBT 模块（额定 1200 V、50 A），实测工况 300 V、15 A；二极管反向恢复测得寄生参数 $L_p = 2.46\ \mu\text{H}$、$C_p = 7.8\ \text{nF}$，阻尼电感 $L = 250\ \text{mH}$，吸收电容 $C = 1800\ \mu\text{F}$，拖尾时间实测 $t_{\text{tail}} = 196\ \text{ns}$ [pdf:p2] [pdf:p3] [pdf:p5]。
- **电机参数（Table IV）**：4 极、50 HP、460 V 鼠笼感应电机，$R_s = 0.087\ \Omega$、$R_r = 0.228\ \Omega$、$L_m = 34.7\ \text{mH}$、$L_s = 35.5\ \text{mH}$、$L_r = 35.5\ \text{mH}$、$J = 1.662\ \text{kg}\cdot\text{m}^2$ [pdf:p6] [pdf:p10]。
- **FPGA 硬件与仪器**：Altera Stratix EP1S80 开发板（79,040 LE、7,427,520 RAM bits、176 个 9-bit DSP 块、12 PLL、80 MHz 晶振、两路 14-bit 165 MHz DAC、两路 12-bit 125 MHz ADC，外接 40-pin 辅助 14 通道 1 MHz DAC 板）；编译环境为 Altera Quartus 与 DSP Toolbox/Blockset（IBM IntelliStation Z Pro，Xeon 3.4 GHz）；波形由 500 MHz Tektronix DPO7054 四通道示波器采集 [pdf:p6–p8]。

### 核心量化结果表

**表 A：FPGA 资源占用与多速率时序汇总（Table I 与 Fig. 15）[pdf:p8]**

| 子模块 | 逻辑单元 (LE) | DSP 块 | 存储位 (Memory Bits) | 仿真步长 $\Delta t$ | 实际执行时间 $T$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 3-level VSC | 20,669 (26.2%) | 40 (22.7%) | 26,880 (0.4%) | 12.5 ns | 11 ns |
| Ind. Mach. | 21,881 (27.7%) | 128 (72.7%) | 0 | 10 μs | 9 μs |
| Controller | 9,676 (12.2%) | 8 (4.6%) | 0 | 62.5 μs | 61 μs |
| PWM | 250 (0.3%) | 0 | 0 | 125 μs | 122 μs |
| Conn. Sys. / Ref. / Interface | 350 / 118 / 99 (0.7%) | 0 | 0 | 原文未单列 | 原文未单列 |
| **Total** | **53,043 (67.1%)** | **176 (100%)** | **26,880 (0.4%)** | — | — |

**表 B：IGBT 与二极管损耗实测 vs 实时仿真对比（Table II，300 V、15 A、8 kHz、调制度 1.0）[pdf:p4] [pdf:p9]**

| 损耗项 | 实验实测 | FPGA 实时仿真 | 相对误差 |
| :--- | :---: | :---: | :---: |
| $E_{\text{on}}$ (IGBT) | 73.65 μJ | 73.85 μJ | 0.27% |
| $E_{\text{off}}$ (IGBT) | 0.925 mJ | 0.928 mJ | 0.32% |
| $E_{\text{cond}}$ (IGBT) | 3.34 mJ（27 W） | 3.35 mJ | 0.29% |
| $E_{\text{rev.recov}}$ (Diode) | 0.396 μJ | 0.398 μJ | 0.51% |
| $E_{\text{cond}}$ (Diode) | 3.06 mJ | 3.07 mJ | 0.33% |

**表 C：CM50DU-24F 实测开关参数与器件手册对比（Table III）[pdf:p10]**

| 参数 | 实测值（300 V, 15 A） | 手册值（600 V, 50 A） | 参数 | 实测值（300 V, 15 A） | 手册值（600 V, 50 A） |
| :--- | :---: | :---: | :--- | :---: | :---: |
| $t_{d(\text{on})}$ | 300 ns | 100 ns | $t_f$ | 100 ns | 300 ns |
| $t_r$ | 100 ns | 50 ns | $t_{\text{off}}$ | 230 ns | — |
| $t_{\text{on}}$ | 120 ns | — | $t_{i(\text{off})}$ | 550 ns | — |
| $t_{i(\text{on})}$ | 420 ns | — | $V_{ce(\text{sat})}$ | 1.8 V | 1.8 V |
| $t_{d(\text{off})}$ | 350 ns | 300 ns | $V_{d(\text{sat})}$ | 1.65 V | 1.65 V |

**原稿口径微差注记**：（1）第 8 页 Table I 总 LE 为 53,043（占 67.1%），而同页左栏正文文字写为占用约三分之一（"approximately one-third"）[pdf:p8]；（2）第 7 页 Fig. 12 框图标注 `10MHz Clock Signal`，同页正文说明 16 位计数器以 12.5 ns 分辨率（对应 80 MHz）生成载波 [pdf:p7]；（3）第 5 页左栏合法状态 4) 与 5) 文字分别将 dead-time1 与 dead-time2 关断开关记为 A1/A2/A4 与 A1/A3/A4，同页右栏门极序列分别给出 dead-time1 为 0,1,0,0（A1/A3/A4 关断）与 dead-time2 为 0,0,1,0（A1/A2/A4 关断）[pdf:p5]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 主要资产 | 展示内容与关键信息 | 建议直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 首页、Abstract、Sec. I | 完整题名、作者单位、12.5 ns 三电平 VSC 摘要、会议版权行与离线模型综述 | 核对版本出处与背景引文 |
| [pdf:p2] | Fig. 1–2, Sec. I–II.A | CM50DU-24F 实物照、IGBT 硬开关测试回路（$L_p, C_p, L, C$） | 核对测试接线与寄生参数 |
| [pdf:p3] | Fig. 3–6, Sec. II.A | 开关时间与损耗定义图；0.2 ns 实测与 12.5 ns 拟合开通/关断/二极管恢复波形 | 核对开关时间定义与拟合贴合度 |
| [pdf:p4] | Eq. (1)–(4), Fig. 7–8 | 开关与导通损耗公式；开通/关断瞬时功率与能量积分曲线；探头误差说明 | 核对损耗公式与积分边界 |
| [pdf:p5] | Fig. 9, Sec. II.C–III | 拖尾电流机理（$t_{\text{tail}} = 196\ \text{ns}$）；单相三电平 NPC 桥臂与 5 状态换流分析 | 核对桥臂拓扑、端电压式与死区编号差 |
| [pdf:p6] | Fig. 10, Eq. (5)–(11) | 单相 VSC FPGA 框图（80 MHz、死区计数器、5 状态机、RAM LUT、19.5 定点）；电机方程 | 核对硬件通路、定点数与式 (11) |
| [pdf:p7] | Fig. 11–14, Sec. IV–V | 3 电平 PWM 载波与框图、完整驱动系统框图、Stratix EP1S80 开发板实物 | 核对 Fig. 12 时钟口径差与开发板外设 |
| [pdf:p8] | Table I, Fig. 15–17 | FPGA 资源表、四速率步长与执行时间时序图、示波器实拍 IGBT 开通/关断波形 | 核对 LE 占比微差、时序裕度与器件波形 |
| [pdf:p9] | Fig. 18, Table II, Sec. VII | 示波器实拍二极管反向恢复波形；五项损耗对比误差表；结论与附录说明 | 核对损耗误差表（Table II）与结论 |
| [pdf:p10] | Fig. 19–20, Table III–IV | 稳态线电压/电流及 FFT 示波器图；四阶段调速/加减载暂态图；IGBT 与电机参数表 | 核对系统波形、Table III 与 Table IV |
| [pdf:p11] | Refs [25]–[35], 作者简介 | 剩余参考文献与作者履历 | 追查核心引文 [24] [27] [30] |
