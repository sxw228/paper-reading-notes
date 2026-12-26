# FPGA-Based Real-Time Simulation for Multiple Energy Storage Systems

**作者**：Wenzuo Tang, Zirun Li, Yang Wang, Chengke Zhang, Li Shao, Keyou Wang
**出处**：Journal of Physics: Conference Series, Vol. 1659, 012047 (UPIOT 2020, IOP Publishing)
**年份**：2020
**DOI**：10.1088/1742-6596/1659/1/012047
**Zotero key**：82D4M8TI
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多台储能（ES）变流器与并网逆变器构成的储能电站需在投运前开展电磁暂态实时仿真验证 [pdf:p2 Sec. 1]。传统 EMTP 节点分析法串行步骤多，限制 FPGA 亚微秒级并行求解；控制策略串行计算多，与主电路同置单片 FPGA 会拖慢步长 [pdf:p2–p3 Sec. 1]。本文旨在单块 FPGA 与 CPU 协同平台上实现多台储能变流器并网系统的亚微秒级实时仿真，验证多运行模式与交流侧故障穿越 [pdf:p2 Abstract]、[pdf:p3 Sec. 1]。

### 方法机制
1. **电站拓扑与控制**：研究 5 台并联双有源桥（DAB）变流器经公共直流母线和 1 台并网逆变器（正文称 two-stage converter，图示为三相两电平拓扑配 LCL 滤波）并网系统 [pdf:p3 Sec. 2.1, Fig. 1]。逆变器用 $dq$ 双闭环稳直流母线电压，各 DAB 用功率—电压双环移相 PWM 独立控制充放电功率 [pdf:p3 Sec. 2.1, Fig. 1]。
2. **CPU-FPGA 异步多步长交互**：主控板 NI PXIe-8135（CPU）以 100 μs 步长跑控制策略；从板 Xilinx Kintex-7 XC7K410T FPGA（160 MHz）以 250 ns 步长跑电气仿真与 PWM 生成 [pdf:p4 Sec. 2.2]、[pdf:p7 Sec. 3.2]。两者经 PXIe（8 GB/s）每 100 μs 交换一次控制与电气信号，期间 FPGA 沿用上一拍控制信号独立推进 [pdf:p4 Sec. 2.2]、[pdf:p6 Fig. 5]、[pdf:p7 Sec. 3.2]。
3. **定导纳改进 EMTP 算法**：支路按后向欧拉法离散为诺顿等效电路；开关用小电感 $L_s$（通）/小电容 $C_s$（断）的 $L/C$ 模型，令导通与关断导纳相等以保持 $\mathbf{Y}_n$ 恒定 [pdf:p5 Eq. (1)–(4), Fig. 4]、[pdf:p6 Eq. (5)]。节点电压、支路电流与历史电流更新合并为预计算常矩阵乘法，压缩为三个并行子任务，每步直接由 $\mathbf{I}_h^n$ 更新 [pdf:p5 Fig. 3]、[pdf:p6 Eq. (10)–(12)]。
4. **矩阵硬件优化**：将电站划分为多子系统以降低矩阵维数并实现多变流器并行；对仅含 0/1 的矩阵改用逻辑单元代替乘法器，并结合流水线提升资源利用率 [pdf:p3 Sec. 1]、[pdf:p7 Sec. 3.2]。

### 精确边界条件
- **已验证范围**：单块 XC7K410T + PXIe-8135 平台，250 ns/100 μs 双步长仿真 5 台 DAB + 1 台并网逆变器；经示波器与曲线验证独立充电功率阶跃与 10.0 s 发生、持续 0.2 s 的单相接地故障穿越 [pdf:p3 Sec. 2.1]、[pdf:p7–p9 Sec. 4]。
- **显式前置条件**：满足 $Y_{sw}=dt/L_s=C_s/dt$ 保持 $\mathbf{Y}_n$ 恒定 [pdf:p5–p6 Eq. (4)–(5)]；控制动态慢于电气动态，允许 100 μs 内保持控制信号不变 [pdf:p7 Sec. 3.2]；依赖低延迟 PXIe 通信保障亚微秒步长稳定性 [pdf:p4 Sec. 2.2]。
- **本文未涵盖或未报告**：无离线基准仿真器对比与定量误差（RMSE/相对误差）；未报告实际 FPGA 资源占用（仅列芯片总资源）及单步实测周期数 [pdf:p4 Sec. 2.2]；未披露子系统解耦数学模型、划分数、矩阵维度及定点/浮点位宽 [pdf:p5 Fig. 3]、[pdf:p7 Sec. 3.2]；未给 $L_s, C_s, \alpha, \beta$ 与 PI 参数及示波器模拟通道标定系数；多 FPGA 扩展仅作未来展望 [pdf:p9 Sec. 5]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **支路离散化（后向欧拉法）**[pdf:p5 Eq. (1)–(4)]：
  - 源支路：$I_h^n = I_s^n$ [pdf:p5 Eq. (1)]。
  - 电感支路：$I_h^{n+1} = I_b^n,\; Y_b = dt/L$ [pdf:p5 Eq. (2)]。
  - 电容支路：$I_h^{n+1} = -Y_b V_b^n,\; Y_b = C/dt$ [pdf:p5 Eq. (3)]。
  - 开关 $L/C$ 支路：导通时等效小电感 $L_s$（$I_h^{n+1}=I_b^n,\; Y_{sw}=dt/L_s$），关断时等效小电容 $C_s$（$I_h^{n+1}=-Y_{sw}V_b^n,\; Y_{sw}=C_s/dt$），并令定导纳条件 $Y_{sw}=dt/L_s=C_s/dt$ [pdf:p5 Eq. (4)]、[pdf:p6 Eq. (5)]。
- **网络方程与历史电流统一表达**[pdf:p6 Eq. (6)–(9)]：
  - $\mathbf{V}_n^n = \mathbf{Y}_n^{-1}\mathbf{A}^T \mathbf{I}_h^n$，$\mathbf{V}_b^n = \mathbf{A}\mathbf{V}_n^n$，$\mathbf{I}_b^n = \mathbf{Y}_b\mathbf{V}_b^n + \mathbf{I}_h^n$，$\mathbf{I}_h^{n+1} = \alpha \mathbf{Y}_b \mathbf{V}_b^n + \beta \mathbf{I}_b^n$，其中 $\mathbf{I}_h \in \mathbb{R}^{N_b\times 1}$ 为支路注入/历史电流向量，$\mathbf{Y}_n \in \mathbb{R}^{N_n\times N_n}$ 为节点导纳矩阵，$\mathbf{A}$ 为关联矩阵，$\alpha, \beta$ 为不同数值积分方法对应的历史电流系数。
- **三路并行子任务压缩形式**[pdf:p6 Eq. (10)–(12)]：
  - Subtask 1（节点电压）：$\mathbf{V}_n^n = \mathbf{Y}_n^{-1}\mathbf{A}^T \mathbf{I}_h^n = \mathbf{G}_V \mathbf{I}_h^n$ [pdf:p6 Eq. (10)]。
  - Subtask 2（支路电流）：$\mathbf{I}_b^n = \mathbf{Y}_b\mathbf{A}\mathbf{Y}_n^{-1}\mathbf{A}^T\mathbf{I}_h^n + \mathbf{I}_h^n = \mathbf{G}_i \mathbf{I}_h^n$ [pdf:p6 Eq. (11)]。
  - Subtask 3（历史电流更新）：$\mathbf{I}_h^{n+1} = [(\alpha+\beta)\mathbf{G}_i - \alpha]\mathbf{I}_h^n = \mathbf{G}_h \mathbf{I}_h^n$（原式括号内 $-\alpha$ 隐含乘以单位阵）[pdf:p6 Eq. (12)]。

### 实验配置与系统参数
| 类别 | 参数/配置项 | 原文数值或规格 | 来源定位 |
|---|---|---|---|
| 硬件平台 | 主控 CPU 板 | NI PXIe-8135（Intel i7-3610QE 四核 2.3 GHz，双通道 DDR3 1600 MHz） | [pdf:p4 Sec. 2.2] |
| 硬件平台 | 仿真 FPGA 板 | Xilinx Kintex-7 XC7K410T，时钟 160 MHz（芯片总资源：254,200 LUT，508,400 FF，1,540 DSP；原文另写 "28620 block RAMs"，实际硬件规格为 28,620 Kb） | [pdf:p4 Sec. 2.2] |
| 硬件平台 | 总线与外设 | PXI Express（可用带宽 8 GB/s）、Host PC（HMI）、Router、I/O Box、Tektronix 示波器 | [pdf:p4 Sec. 2.2, Fig. 2]、[pdf:p7 Fig. 6] |
| 仿真步长 | 电气 / 控制步长 | FPGA 电气系统 250 ns；CPU 控制系统 100 μs（步长比 400:1） | [pdf:p7 Sec. 3.2] |
| 储能电站 | 系统规模 | 5 台 DAB 储能变流器 + 1 台并网逆变器 | [pdf:p3 Sec. 2.1, Fig. 1] |
| 电气参数 | 交流电网电压 / 直流母线额定电压 | 220 V / 800 V | [pdf:p3 Table 1] |
| 电气参数 | 整流/逆变器滤波电感 / 滤波电容 | 1 mH / 100 μF | [pdf:p3 Table 1] |
| 电气参数 | 直流母线电容 / 输出滤波电容 | 800 μF / 800 μF | [pdf:p3 Table 1] |
| 电气参数 | 变压器漏感 / 变比 | 160 μH / 2:1 | [pdf:p3 Table 1] |
| 电气参数 | DAB 输出电压 / 输出功率范围 | 300–500 V / 0–8 kW | [pdf:p4 Table 1] |
| 电气参数 | 整流器 / DAB 开关频率 | 10 kHz / 50 kHz | [pdf:p4 Table 1] |

### 核心量化结果与原稿微差注记
- **仿真测试结果（无数值误差表与资源表，仅波形验证）**[pdf:p7–p9 Sec. 4]：
  - **功率控制**：5 台变流器在 5–30 s 内独立多级阶跃充电（4–8 kW 区间），交直流母线电压小幅波动后保持稳定，交流电流随总功率平滑变化 [pdf:p7 Fig. 6–7]、[pdf:p8 Fig. 8]。
  - **故障穿越**：10.0 s 单相接地故障持续 0.2 s 后清除；故障相电压跌至近零、交流电流幅值大增、直流电压微幅纹波，清除后恢复稳态，各变流器充电功率（约 4–8 kW）仅轻微扰动 [pdf:p8 Fig. 9]、[pdf:p9 Fig. 10–11]。
- **原稿笔误与口径微差**：
  1. p3 与 p6 Eq. (10)–(12) 称压缩为 3 个并行子任务，p4 Sec. 3.1 首段称 2 个并行子任务 [pdf:p3]、[pdf:p4]、[pdf:p6]。
  2. p5 Eq. (4) 前正文误引 "(1) and (2)"（实为 (2) 与 (3)），且 Eq. (4) 中 $L, C$ 漏下标 $s$（p6 Eq. (5) 写作 $L_s, C_s$）[pdf:p5–p6]。
  3. p3 正文称并网逆变器为 "two-stage converter"，Fig. 1 实为三相两电平拓扑 [pdf:p3]。
  4. p8 正文称 Fig. 9–11 含 "output voltage"，但 Fig. 11 实为充电功率曲线，且横轴末刻度印为 `12.2`（按 2.5 s 步进应为 `20`）[pdf:p8–p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 印刷页 | 原文资产 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 封面 | IOP 封面页 | 题名、引用格式、下载记录与广告 | 核验卷期与出版信息 |
| [pdf:p2] | 1 | 标题、Abstract、Sec. 1（上） | 作者单位、摘要、背景与 CPU-FPGA 分工动机 | 核对署名与动机 |
| [pdf:p3] | 2 | Sec. 1（下）、Sec. 2.1、Fig. 1、Table 1（上） | 两层并行概述；5 台 DAB + 三相两电平逆变器主电路与控制框图（Fig. 1）；主电路参数表上段 | 核查系统拓扑、控制环路与电气参数 |
| [pdf:p4] | 3 | Table 1（下）、Sec. 2.2、Fig. 2、Sec. 3.1（上） | 输出电压/功率与开关频率；PXIe-8135 + XC7K410T 规格与平台实物连接图（Fig. 2） | 核对硬件平台连接与芯片总资源 |
| [pdf:p5] | 4 | Sec. 3.1（中）、Fig. 3、Eq. (1)–(4)、Fig. 4 | 改进 EMTP 流程图（Fig. 3）；后向欧拉离散式；开关 $L/C$ 模型图与公式（Fig. 4, Eq. (4)） | 核对离散公式、开关模型与流程框图 |
| [pdf:p6] | 5 | Sec. 3.1（下）、Eq. (5)–(12)、Sec. 3.2（上）、Fig. 5 | 定导纳式、三路并行子任务矩阵式（Eq. (10)–(12)）；CPU-FPGA 多步长交互时序（Fig. 5） | 核对矩阵压缩式与异步交互时序 |
| [pdf:p7] | 6 | Sec. 3.2（下）、Sec. 4.1（上）、Fig. 6、Fig. 7 | 250 ns/100 μs 步长与矩阵优化；功率控制场景示波器交直流电压（Fig. 6）与交流电流（Fig. 7） | 核对示波器时基量程与稳态/变功率波形 |
| [pdf:p8] | 7 | Fig. 8、Sec. 4.1（下）、Sec. 4.2（上）、Fig. 9 | 5 台变流器充电功率阶跃曲线（Fig. 8）；单相接地故障说明与故障期母线电压示波器图（Fig. 9） | 核对功率阶跃轨迹与 0.2 s 电压跌落 |
| [pdf:p9] | 8 | Fig. 10、Fig. 11、Sec. 5、Ref. [1] | 故障期交流电流示波器图（Fig. 10）与变流器功率曲线（Fig. 11，含横轴笔误）；结论与多 FPGA 展望 | 核对故障电流恢复与功率抗扰度 |
| [pdf:p10] | 9 | References [2]–[15] | 完整参考文献（含 ADC 模型与微网解耦 FPGA 仿真文献 [12]–[14]） | 追溯算法承接的前序文献 |
