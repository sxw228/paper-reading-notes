# Real-time Simulation Platform for a Solid-State Transformer with Multilevel Cascaded H-Bridge Dual-Active Bridge Back-to-Back Converters

**作者**：Zerui Dong, Aditya Ashok, Juan Paez-Alvarez, Satish Kumar Ancha
**出处**：2026 IEEE Applied Power Electronics Conference and Exposition (APEC), pp. 2989–2995
**年份**：2026
**DOI**：10.1109/APEC51134.2026.11517001
**Zotero key**：AK7IRX4K
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 研究对象与建模方法
论文面向配电网馈线互联与电网服务，为多电平级联 H 桥（CHB）—双有源桥（DAB）背靠背固态变压器（SST）能源枢纽构建 CPU–FPGA 多步长实时仿真平台 [pdf:p1 Abstract, Sec. I]、[pdf:p2 Sec. II-A]。验证拓扑引自 [11]，在三级式 SST 上增设对称 DAB，构成两侧 HVDC/MVDC 电容与中间隔离 LVDC 公共母线：三相共 9 个背靠背模块、18 个 CHB H 桥、18 个 DAB（216 开关）及 21 个电容（18 个中压电容 + 3 个共享 LVDC 电容） [pdf:p2 Sec. II-A, Fig. 1]。因高频 DAB 与数百开关需 1–5 µs 及亚微秒步长，纯 CPU 难以满足实时仿真与控制器硬件在环（C-HIL）需求 [pdf:p1–p2 Sec. I, Sec. II-A]。

核心实现分四层：
1. **开关等效**：沿用 [12] 将单 H 桥等效为两条“可控电压源串二极管”并联支路（$i_{in}>0$ 经 $D_p,v_{sp}$；$i_{in}<0$ 经 $D_n,v_{sn}$）；级联 CHB 仅用一个等效电路；DAB 两侧 H 桥各由一组源-二极管等效，中频变压器简化为含变比的漏感 $L_{eq}$ 与电阻 $R_{eq}$；同模型兼容直流侧非级联 H 桥（HB） [pdf:p2–p3 Sec. II-B, Fig. 2–3, Table I]。
2. **FPGA 离散与流水线**：电容与漏感方程按固定步长 $T_s$ 前向欧拉离散，以 Simulink Xilinx 库搭建，并以流水线（pipeline）使单实例并行计算多单元状态 [pdf:p3 Sec. II-B, Eq. (1)–(4)]。
3. **模块化管理与跨速率交互**：CPU 与 FPGA 经 PCIe 互联 [pdf:p3 Fig. 4]。FPGA 域由 Management System 互联四类解耦块（DAB/CHB/HB/Cap）、SM Control 及 C-HIL 用 SFP/I/O，每拍按拓扑映射分发上拍电容电压与门极并更新状态 [pdf:p3–p4 Sec. II-B, Fig. 4]。CPU 域运行电网、电网接口、厂级控制及用户界面；每 CPU 步长将接口电流与指令上采样送 FPGA，同时将 FPGA 电压在单 CPU 步长内平均下采样回传驱动接口电压源 [pdf:p3 Fig. 4]、[pdf:p4 Sec. II-B]。
4. **分层控制**：CPU 厂级控制两侧对称（功率、直流电压、电流控制）；FPGA 子模块控制含 6 套 CHB 均压算法与按移相角输出独立高频门极的 DAB 调制器 [pdf:p4 Sec. III-B, Fig. 5]。

### 1.2 验证边界、未报告项与客观微差
- **验证范围**：在 OPAL-RT OP5707（RT-LAB）上完成全数字实时仿真，电网简化为两侧等压三相无穷大源串阻抗，验证有功阶跃/反向与无功传递/双侧吸收 [pdf:p4–p5 Sec. III-A, Sec. III-C–D]。
- **限定与未报告项**：Table I 仅列正常模式（不含故障/死区）[pdf:p3 Sec. II-B]；FPGA 仅报 Virtex-7 与“亚微秒分辨率”，未报精确 $T_s$、芯片后缀、时钟与资源占用 [pdf:p4 Sec. III-A]；未报离线开关模型误差、外接控制器 C-HIL 实测及 DAB 变比；直流侧接新能源列为未来工作 [pdf:p4 Table II]、[pdf:p6 Sec. IV]。
- **原文微差**：(1) Sec. II-B 正文将 Table I 归引 [12]，而 Table I 与 Fig. 3 标题标 [10] [pdf:p3]；(2) Sec. III-C 按 450 kW = 1 p.u. 计（225 kW = 0.5 p.u.），而 Sec. III-D 写无功 `−90 kVar (−0.1 p.u.)`、`90 kVar (0.1 p.u.)` 且 Fig. 7(a) 纵轴为 ±0.1 p.u.（隐含 900 kVA，即 18×50 kW）[pdf:p4 Sec. III-C, Table II]、[pdf:p5 Sec. III-D]、[pdf:p6 Fig. 7(a)]；(3) Sec. III-C 称 CHB 电容均衡在额定 3 kV 的 ±2% 内，Fig. 6(a) 示同侧 9 曲线紧贴，但 1.0 s 反向暂态瞬间右侧峰值约 3500–3600 V、左侧跌至约 2750 V 后恢复 [pdf:p4–p5 Sec. III-C, Fig. 6(a)]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 状态方程、离散格式与等效查表
连续及前向欧拉离散方程 [pdf:p3 Eq. (1)–(4)]：

$$C\frac{dV_C(t)}{dt}=I_C(t)\;(1),\quad L\frac{dI_L(t)}{dt}+RI_L(t)=V_{RL}(t)\;(2)$$

$$V_C[t]=V_C[t-T_s]+\frac{T_s}{C}I_C[t-T_s]\;(3),\quad I_L[t]=I_L[t-T_s]+\frac{T_s}{L}\big(V_{RL}[t-T_s]-RI_L[t-T_s]\big)\;(4)$$

$C,V_C,I_C$ 为 MVDC/LVDC 电容及电压、电流；$L,R,I_L,V_{RL}$ 为 DAB 等效漏感、电阻、电流与总压降；$T_s$ 为 FPGA 步长 [pdf:p3 Sec. II-B]。正常模式单 H 桥可控电压源查表见 Table I [pdf:p3 Table I]：

| Mode | $T_1,T_2,T_3,T_4$ | $v_{sp}\ (i>0)$ | $v_{sn}\ (i<0)$ |
|---|---|---|---|
| Positive / Negative Insert | 1,0,0,1 / 0,1,1,0 | $V_{HB}$ / $-V_{HB}$ | $V_{HB}$ / $-V_{HB}$ |
| Diode / Bypass（两态） | 0,0,0,0 / (1,0,1,0 或 0,1,0,1) | $V_{HB}$ / 0 | $-V_{HB}$ / 0 |

### 2.2 平台配置、参数与工况结果

| 项目 | 数值 / 配置 | 源页定位 |
|---|---|---|
| 仿真平台 | OPAL-RT OP5707；RT-LAB；Simulink Xilinx 库；PCIe 互联 | [pdf:p3 Sec. II-B, Fig. 4]、[pdf:p4 Sec. III-A] |
| 硬件步长 | Virtex-7 FPGA（亚微秒，未报精确值）/ CPU（40 µs） | [pdf:p4 Sec. III-A] |
| 拓扑规模 | SST 450 kW；单 HB-DAB 50 kW×18（9 模块，216 开关，21 电容） | [pdf:p2 Sec. II-A]、[pdf:p4 Table II] |
| 电压与频率 | AC 11 kV（相峰值约 9 kV）/ 60 Hz；CHB 3 kV；DC 2 kV；CHB 10 kHz / DAB 20 kHz | [pdf:p4 Table II]、[pdf:p5 Fig. 6] |
| 无源与电网 | CHB 1 mF；DC 1.6 mF；DAB 漏感 270 µH、漏阻 26 mΩ（原拼 leakeage）；AC 5.4 Ω / 85.9 mH | [pdf:p4 Table II] |
| 工况 1（有功） | 0/0.5/1.0 s：右→左 450 kW (1 p.u.)→225 kW (0.5 p.u.)→左→右 −225 kW (−0.5 p.u.)；稳态跟踪，CHB 均衡 ±2% 内，DC 约 2 kV | [pdf:p4–p5 Sec. III-C, Fig. 6] |
| 工况 2（无功） | 恒定有功 −0.5 p.u.；0.5 s 右→左 −90 kVar (−0.1 p.u.)；1.0 s 双侧吸收 90 kVar (0.1 p.u.)；稳态跟踪，CHB 3 kV ±2% 内，DC 近 2 kV | [pdf:p5 Sec. III-D]、[pdf:p6 Fig. 7] |
| 未报告指标 | FPGA 资源占用、时钟频率、精确 $T_s$、离线详细模型误差 | [pdf:p1–p7] |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页（印刷页） | 章节与图表 / 公式 | 摘要与回查点 |
|---|---|---|
| [pdf:p1] (2989) | 题名、作者、Abstract、Sec. I | APEC 2026 元数据、OPAL-RT 署名与 SST 步长瓶颈（1–5 µs 及更小） |
| [pdf:p2] (2990) | Sec. I 续、Sec. II-A/B、**Fig. 1–2** | 背靠背 CHB–DAB 原理图（216 开关、21 电容）与单 H 桥等效电路 |
| [pdf:p3] (2991) | Sec. II-B 续、**Fig. 3–4**、**Table I**、**Eq. (1)–(4)** | 单侧 CHB–DAB 等效图、电压源查表、前向欧拉方程与 CPU–FPGA 架构 |
| [pdf:p4] (2992) | Sec. II-B 续、Sec. III-A–C、**Table II**、**Fig. 5** | 多速率接口、OP5707/Virtex-7/40 µs 配置、测试框图、参数表与分层控制 |
| [pdf:p5] (2993) | Sec. III-C/D、Sec. IV、**Fig. 6(a)–(c)** | 有功阶跃/反向 2 s 与放大波形；核对 CHB 电容暂态峰谷、均衡度与 DC 母线 |
| [pdf:p6] (2994) | Sec. IV 续、Ack.、Refs [1]–[9]、**Fig. 7(a)–(c)** | 无功阶跃与双侧吸收 2 s 与放大波形；核对无功方向、±0.1 p.u. 刻度 |
| [pdf:p7] (2995) | Refs [10]–[14] | OPAL-RT 同系列 FPGA 实时仿真前作（SST/MMC/MARS/DC Chopper）与 [11] |
