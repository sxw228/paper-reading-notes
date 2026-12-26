# FPGA-based Switched Reluctance Motor Drive and DC-DC Converter Models for High-Bandwidth HIL Real-Time Simulator

**作者**：Christian Dufour, Sébastien Cense, Jean Bélanger
**出处**：IEEE EPE 2013（依 DOI 10.1109/epe.2013.6632007 确认；源 PDF 页眉与页脚未印会议名称）
**年份**：2013
**DOI**：10.1109/epe.2013.6632007
**Zotero key**：V7SS3FB5
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
HEV 高速 SRM 驱动（开关频率达 20 kHz）与升压 DC-DC（PWM 达 100 kHz）的 HIL 测试要求：100 kHz 下优选 <500 ns 采样周期（1% 精度需采样率达 PWM 的 100 倍）[pdf:p1]、[pdf:p3]；部分场景要求门极至电流输出延迟 <1 µs [pdf:p3]；并避免 Virtex-6 改参重编译耗时 1–2 小时 [pdf:p3]、[pdf:p7]。

### 方法机制
系统集成于 RT-LAB，含 SRM 电机、逆变器、H 桥 Buck-Boost、内部调制器、I/O 与 CPU 接口 6 组件：Intel Core i7 CPU 跑 Simulink/RTW 机械方程，Virtex-6 FPGA 执行电气求解并直连 I/O [pdf:p2 Fig. 1]。
- **SRM 电机**：假设相间无互感，逐相积分得磁链 [pdf:p4 Eq. (1)]；以 FEA（JMAG-Studio 或 MotorSolve）求 $\psi(I,\theta)$，经样条求逆得 $I(\psi,\theta)$，由共能偏导预算 $T_e(I,\theta)$ 存入片上查表 [pdf:p4 Fig. 2]、[pdf:p4 Fig. 3]、[pdf:p5 Eq. (2)]。支持 6/4、10/8、12/10 极槽及定子相并联整数倍（如 12/8）[pdf:p2]。采用单精度浮点 TDM 流水线以压缩采样周期，但延迟大于采样周期 [pdf:p5]。
- **SRM 逆变器**：每相 2 只带反并联二极管 IGBT + 2 只二极管构成不对称半桥 [pdf:p2 Fig. 1]；采用带关断高阻态的开关函数法与单精度浮点 TDM 流水线（采样周期 30 ns）[pdf:p3 Table 1]、[pdf:p5]。
- **H 桥 Buck-Boost**：4 只带反并联二极管 IGBT、跨接电感与输出电容组成双向拓扑 [pdf:p2 Fig. 1]；采用单精度浮点 2 状态（电感电流、电容电压）状态空间法，预算全部 16 种导通组合以支持正常与故障工况 [pdf:p5]。
- **在线免重编译配置**：SRM 电阻、极数、磁链/转矩表及 Buck-Boost 的 R/L/C 均以信号加载至固定比特流；结合 eHS 通用 FPGA 求解器可免重编译改拓扑 [pdf:p3]、[pdf:p7]。

### 精确边界条件
- **已验证范围**：Buck-Boost 负载阶跃动态测试 [pdf:p5]、[pdf:p6 Fig. 4]；12/8 SRM 电流阶跃动态测试 [pdf:p6 Fig. 5]；OP5600 I/O 口 SRM 驱动端到端延迟实测 [pdf:p7 Fig. 6]。
- **显式前置条件**：SRM 相间无互感且依赖离线 FEA 查表 [pdf:p4]；波形对比均由 FPGA 内部调制器驱动 [pdf:p2]、[pdf:p5]；总延迟受限于 1 µs 非同步 D/A [pdf:p3]、[pdf:p7]。
- **本文未涵盖或未报告**：外部客户控制器闭环 HIL（文末称仍在等待客户控制器测试）[pdf:p7]；DC-DC 与 SRM 级联联调波形、SRM 转矩波形（称吻合但未示）及静态测试 [pdf:p5–p6]；Virtex-6 料号、FPGA 资源占用、查表维度与插值算法、离散积分法、SPS 步长及定量波形误差指标均未报告。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **SRM 磁链积分** [pdf:p4 Eq. (1)]：$\int (V_{abc} - R_s I_{abc})\,dt = \psi_{abc}$（$V_{abc}, I_{abc}, R_s, \psi_{abc}$ 为定子电压、电流、电阻、磁链），查表 $I(\psi,\theta)$ 得电流。
- **SRM 电磁转矩** [pdf:p5 Eq. (2)]：$T_e(I,\theta) = \frac{\partial}{\partial \theta} W_c(I,\theta)$，$W_c = \int_0^i \psi(I,\theta)\,dI$（$W_c$ 为磁共能，$\theta$ 为电角度；12/8 SRM 按 0–90° 电角度标度）[pdf:p4–p5]。

### 实验配置
- **硬件与基准**：OP5600 + ML605（Virtex-6，200 MHz 时钟，5 ns 门极输入，16 路 1 µs 同步 D/A）[pdf:p2 Fig. 1]、[pdf:p3]、[pdf:p7]；参考软件 SimPowerSystems (SPS) v5.5（MATLAB R2011B），FEA 为 MotorSolve v.4.1（亦支持 JMAG-RT v.10.5）[pdf:p4–p5]、[pdf:p8]。
- **测试工况**：DC-DC（参数载于 Fig. 4 右图）：$V_{in}=100\text{ V}$，$L=1\text{ mH}$（$r_{L_{\mathrm{LOSS}}}=0.1\text{ }\Omega$），$C=100\text{ }\mu\text{F}$，$R_{\mathrm{load}}=1000\text{ }\Omega$，$F_{\mathrm{pwm}}=50\text{ kHz}$，占空比 20%，死区 1 µs，负载电流 -10→+40 A（250 kSa/s、10 ms/div）[pdf:p5]、[pdf:p6 Fig. 4]。SRM：12/8 电机，$R_s=0.63\text{ }\Omega$，2500 RPM，$V_{dc}=300\text{ V}$，内部滞环控制器 5→10 A、滞环带 $\pm 1\text{ A}$（载于 Fig. 5 右图）、开通/关断角 20°/43.5°（1.00 MSa/s、500 µs/div）[pdf:p6 Fig. 5]。延迟实测在 OP5600 I/O 口以 500 MSa/s、500 ns/div 余辉色阶采集 [pdf:p7 Fig. 6]。

### 核心量化表

| 模块 / 测试项 | 指标 | 原文报告值 | 口径与来源 |
|---|---|---|---|
| SRM 逆变器 | 采样 / 延迟（gate-to-$V_{abc}$） | 30 ns / 25–50 ns | 浮点 TDM，不含 D/A [pdf:p3 Table 1] |
| SRM 逆变器 | 采样 / 延迟（gate-to-$I_{dc}$） | 30 ns / 60–105 ns | 浮点 TDM，不含 D/A [pdf:p3 Table 1] |
| SRM 电机 6/4 | 采样 / 延迟（$V_{abc}$-to-$I_{abc}$） | 120 ns / 210–300 ns | 浮点 TDM，不含 D/A [pdf:p3 Table 1] |
| SRM 驱动片上合计 | 门极至电流计算延迟 | 235–350 ns | 逆变器 + 电机，不含 D/A [pdf:p3] |
| H 桥 Buck-Boost | 采样 / 延迟（gate-to-$V_{\mathrm{capa}}/I_{\mathrm{ind}}$） | 120 ns / 85–200 ns（表）；120 ns（文） | 16 态状态空间；100 kHz 精度 1.2% [pdf:p3 Table 1]、[pdf:p5] |
| OP5600 实测 | 数字输入至电压 / 电流模拟输出 | 1.75 ± 0.5 µs / 2 ± 0.5 µs | 含 1 µs 非同步 D/A 离散带 [pdf:p7 Fig. 6] |
| DC-DC 负载阶跃 | 电感电流初/终值；电容电压 | 约 -60 A / 约 +160 A；钳位至 0 V | 频率与阻尼与 SPS 吻合 [pdf:p5]、[pdf:p6 Fig. 4] |

> **原稿口径与图表微差**：(1) Table 1 [pdf:p3] 标 Buck-Boost 延迟为 85–200 ns，正文 [pdf:p5] 称其等于 120 ns 采样周期；(2) 正文 [pdf:p5] 仅述 -10→+40 A，Fig. 4 右图 [pdf:p6] 另含 -10→+50 A（蓝线）且纵轴单位误印 `I_L DCDC (V)`；(3) Table 1 [pdf:p3] 标 `SRM motor (6/4)`，实测为 12/8 SRM（相并联，电学等效 6/4 [pdf:p2]、[pdf:p4]）。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 核心资产 | 展示内容与要点 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名、Abstract、Introduction | 作者单位；HEV 电机背景；20 kHz SRM 与 100 kHz DC-DC 需求 | 核对元数据与立题背景 |
| [pdf:p2] | Fig. 1；6 组件说明 | RT-LAB 架构（Core i7 + Virtex-6 拓扑 + 内部调制器 + 5 ns 门极/旋变/CAN/电流 I/O） | 核查电路接线与 CPU-FPGA 接口 |
| [pdf:p3] | Table 1；Latencies；Configurability | 200 MHz ML605 与 16 路 1 µs D/A；各模块采样/延迟与 235–350 ns 合计；在线改参 | 核对 Table 1 原表与延迟定义 |
| [pdf:p4] | Eq. (1)；Fig. 2；Fig. 3 | 磁链方程；12/8 SRM 磁链曲线与 MotorSolve FEA 云图；电流反特性与转矩曲面 | 核对 Eq. (1)、FEA 色阶与查表范围 |
| [pdf:p5] | Eq. (2)；三模块建模；验证引言 | 共能转矩；TDM、高阻态开关函数、16 态状态空间与 1.2% 精度；SPS v5.5 基准 | 核对 Eq. (2) 与 Buck-Boost 120 ns 表述 |
| [pdf:p6] | Fig. 4；SRM 验证；Fig. 5 | DC-DC 实拍 vs SPS（含 RLC/$V_{in}$ 与双阶跃线）；SRM 阶跃实拍 vs SPS（含 ±1 A 滞环） | 必看：核查图内电路/滞环参数与实拍波形 |
| [pdf:p7] | Fig. 6；HIL latency；Conclusion | OP5600 电压/电流 500 ns/div 余辉延迟图；非同步 D/A 分析与待接 ECU 说明 | 核查延迟余辉分布与未接控制器声明 |
| [pdf:p8] | References [1]–[10] | OPAL-RT 前期文献 [1]、[2]、[8]、SRM 文献 [3]–[7] 与 JMAG/MotorSolve 版本 [9]、[10] | 追查开关函数 [1]、eHS [8] 与样条法 [6]、[7] |
