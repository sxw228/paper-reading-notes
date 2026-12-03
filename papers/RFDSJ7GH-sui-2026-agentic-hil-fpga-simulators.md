# Agentic HiL: A Multi-Agent LLM Framework for Autonomous Generation of FPGA-based Real-Time Power Electronics Simulators

**作者**：Qingcheng Sui, Yang Li, Jiaze Kong, Yu Zuo, Wilmar Martinez
**出处**：IEEE Energy Conversion Congress and Exposition (ECCE 2026；源 PDF 为 6 页会议投稿稿，正文未印刊会页眉)
**年份**：2026
**DOI**：未报告
**Zotero key**：RFDSJ7GH

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题** `[pdf:p1 Sec. I]`：宽禁带器件推动开关频率达百 kHz 级，要求亚微秒 HiL 步长 $\Delta t$；UltraZohm 等开源 RCP `[8]` 与 FPGA 控制器 `[9–10]` 亦催生“被控对象仿真器与控制器共置单颗 FPGA”需求。但手写并行定点 Verilog 门槛高；现有数字 EDA 智能体（VerilogCoder `[13]`）聚焦 FSM 功能逻辑，MATLAB HDL Coder 仍依赖专家手工完成物理建模、离散化与定点配置。

**方法机制** `[pdf:p1–p3 Sec. II, Fig. 1–2]`：Physics Agent 经 `model_fixed.cpp/.c` 与 `spec.json` 对接 Hardware/Verilog Agent（底层 `C/Python` + `iverilog/yosys/Pyverilog`）：
- **物理感知建模（`Sec. II-A`）**：支持两条路线——**状态空间（SS）**（前向欧拉 FE / 后向欧拉 BE，离线预计算 $2^n$ 种开关矩阵并在线查表，适用低开关数拓扑）与 **ADC+MNA**（被动符号约定 + BE，电感/电容转为诺顿等效电导与历史电流源，结构恒定的导纳矩阵 $\mathbf{Y}$ 不随开关切换重建）。随后执行静态量程分析、选定点 Q 格式、生成 C 黄金参考，并在出 RTL 前对 `SS+FE`、`SS+BE`、`ADC+MNA+BE` 三法交叉校验 RMSE `[pdf:p2–p3]`。
- **波形驱动硬件调试（`Sec. II-B`）**：仿真 Verilog 生成 VCD 波形并与 C 黄金参考比对 RMSE，定位移位、缺符号扩展、回绕或 DSP 溢出后沿 RTL 语法层级与 AST 回溯修补；在 Buck DCM 下自动施加零电流钳位分段方程 `[pdf:p3]`。
- **延迟导向综合闭环（`Sec. II-C`）**：以超低单步计算延迟（$t_{\text{calc}} \ll \Delta t$）而非吞吐量为目标，按原语迭代寻找最浅流水——DSP48E1 保留原生乘加流水，LUT 方案用浅组合逻辑，仅在时序违例处插级 `[pdf:p3]`。

**精确边界条件（事实陈述）** `[pdf:p1–p6]`：
- **已验证范围**：Zynq-7020（`xc7z020clg400-2`）上 DCM Buck 与 CCM Boost（20 kHz、50 ns 步长）RTL 生成、三法软件互验及板级示波器波形验证；单拓扑 `< 500` 行 Verilog（求解核 ~200 行 + 板级集成 ~200 行）。
- **作者自述边界** `[pdf:p6 Sec. IV]`：面向有 HiL 经验的工程师，上板前须人工审阅；当前仅验证二状态拓扑（DAB/LLC 需人工引导流水与刚度）；当前 MNA 由自然语言推导易出矩阵细微错误，拟改用 SPICE 网表解析。
- **文中未报告项与原稿微差**：未披露 LLM 型号、提示词、耗时、迭代轮数与成功率；无 HDL Coder/HLS 同算例定量对比；未报示波器定量误差或闭环带控制器实测；ADC+MNA 仅止于 Python 互验；原稿存在微小口径差（裕量 `p5` `+0.201 ns` vs `p6 Tab. IV` `+0.01 ns`；Buck LUT `Tab. IV` `156 (core: 128)` vs `Sec. IV` `129`；`p5` 正文称留 `>44 ns` I/O 实对应 Boost 5.56 ns，而 `Fig. 10` Buck 22.22 ns 留 `>27 ns`）。

## 2. 关键公式、实验配置与核心量化表

**核心公式** `[pdf:p2]`：SS 递归 $x[k+1]=\Phi_{M_s}\cdot x[k]+\Gamma_{M_s}\cdot u[k]$ `Eq. (1)`；MNA 方程 $\mathbf{Y}\cdot\mathbf{v}=\mathbf{i}$ `Eq. (2)`（$G_L=h/L,\; J_L=\pm i_L[k]$；$G_C=C/h,\; J_C=-G_C\cdot v_C[k]$）。

**目标 FPGA 与时钟** `[pdf:p4–p6]`：Zynq-7020（53,200 LUT、106,400 FF、4.9 Mbit 即 140×36 Kb BRAM、220 DSP48E1）；**180 MHz**（5.56 ns）计算时钟 + 派生 **20 MHz** 时钟使能（**50 ns** 步长），同源时钟省去求解核与 I/O 使能间 CDC。

**表 A：电路参数、PLECS 交叉精度（`Tab. III`, `[pdf:p5]`）与定点扫描（`Tab. I–II`, `[pdf:p4]`）**

| 算例与参数 | PLECS 参考 $v_C$ | 三法相对 PLECS | 选定 Q 格式与误差 | 扫描对照（位宽→误差 / 单乘 DSP） |
| --- | --- | --- | --- | --- |
| **Buck (DCM)** `24V, 100μH, 100μF, 10Ω, 20kHz, D=0.5` | `12.92612 V`（10ms 末 2ms） | 三法均 MAE `0.19 mV`（互差 `<1μV`） | **`Q7.17`**（24b, ±64V）: **`4.87 mV`** (`<0.04%`) | `32b/28b: 0.56 mV (2)`; `24b: 4.87 mV (1)`; `20b: 97.2 mV (1)` |
| **Boost (CCM)** `100V, 1mH, 470μF, 20Ω, 20kHz, D=0.5` ($\zeta\approx 0.036, \tau\approx 18.8$ms) | `201.9418 V`（60ms, $\Delta i_L\approx 2.65$A） | SS `2.98 mV`; MNA `3.15 mV` | **`Q9.15`**（24b, ±256V）: **`7.45 mV`** | `32b: 3.02 mV (2)`; `28b: 3.39 mV (2)`; `24b: 7.45 mV (1)`; `22b: 40.8 mV (1)` |

**表 B：Zynq-7020 资源与时序（`Tab. IV` 与 `Sec. III-C`, `[pdf:p5–p6]`）**

| 拓扑（原语） | LUTs (53,200) | FFs (106,400) | DSP48E1 (220) | BRAM | 延迟 $t_{\text{calc}}$ | 时钟 / 步长 |
| --- | --- | --- | --- | --- | --- | --- |
| **Buck** (DSP 4 级) | `156` (core `128`, `0.29%`) | `264` (core `187`, `0.25%`) | `3` (`1.4%`) | Table IV 未单列（未报告） | **`22.2 ns`** (`22.22 ns`, `<45%`) | 180 MHz / 50 ns |
| **Boost** (LUT 组合) | `61` (`0.11%`) | `57` (`0.05%`) | `0` (`0%`) | Table IV 未单列（未报告） | **`5.56 ns`**（留 `>44 ns` I/O） | 180 MHz / 50 ns |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
| --- | --- | --- | --- |
| `[pdf:p1]` | 首页 / Sec. I | 摘要、单 FPGA RCP+HiL 动机、与 VerilogCoder/HDL Coder 边界 | 核对共置场景定位与 3 条贡献 |
| `[pdf:p2]` | `Fig. 1–2`, `Eq. (1)–(2)` | 双智能体接口/工具框图；传统 vs 自动流程对比；SS 与 MNA 公式 | 核查交接产物与两条离散路线 |
| `[pdf:p3]` | `Fig. 3–4` | Buck 稳态 DCM 零电流钳位四法叠加；对 PLECS 对数绝对误差 | 核查 DCM 钳位波形与误差收敛 |
| `[pdf:p4]` | `Fig. 5–7`, `Tab. I–II` | Buck/Boost 启动仿真；Buck 示波器实拍；定点扫描表 | **必查**：`Fig. 6` 屏显通道（CH1 蓝=$i_L$, CH2 青=$v_C$）与图注互换 |
| `[pdf:p5]` | `Fig. 8–10`, `Tab. III` | Boost 稳态与示波器实拍；Buck GTKWave 流水图；PLECS 交叉表 | 核查 `Fig. 10` 4 拍 `22.22 ns`/`50 ns` 窗口及 `Fig. 9` 通道标度 |
| `[pdf:p6]` | `Tab. IV`, `Sec. IV`, `Ref` | Zynq-7020 资源总表；作者自述局限与 DAB/LLC 计划；15 篇文献 | 核对表注裕量、前作 [10] 与 UltraZohm [8] |
