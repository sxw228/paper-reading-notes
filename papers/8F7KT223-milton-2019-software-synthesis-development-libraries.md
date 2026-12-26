# Software and Synthesis Development Libraries for Power Electronic System Real-Time Simulation

**作者**：Matthew Milton, Andrea Benigni
**出处**：2019 IEEE Electric Ship Technologies Symposium (ESTS)（PDF 页脚载 ©2019 IEEE / 978-1-5386-7560-1/19，pp. 368–376；页眉未印全称，据 DOI 对应）
**年份**：2019
**DOI**：10.1109/ests.2019.8847940
**Zotero key**：8F7KT223
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
舰船 100–200 kHz（如 SiC）变流器 RT/HIL 仿真需 <100 ns 步长；商用平台多为 CPU（≥10 µs），FPGA 支持常限小规模系统（300–500 ns），面向 FPGA 的纳秒级通用建模工具稀缺 [pdf:p1 Sec. I]。本文介绍两套基于 LB-LMC 的开源 C++ 库，支持 CPU 编译与 FPGA 高层次综合（HLS）[pdf:p1 Abstract]。

### 方法机制
1. **LB-LMC 恒矩阵解耦**：将网络离散为恒矩阵 $Gx = b$。线性元件按梯形法离散为伴随电导/电阻源嵌入 $G$；非线性及开关元件以显式法（前向欧拉或显式 Runge-Kutta）离散为理想源注入 $b$，免步内迭代 [pdf:p1–p2 Sec. II] [pdf:p2 Fig. 1]。
2. **并行与实时调度**：各元件子求解器仅依上步解、控制输入与自身状态独立并行，再由系统求解器汇总 $b$ 解 $x = G^{-1}b$ [pdf:p2 Fig. 3]。CPU 端多线程分批更新并由定时中断触发；FPGA 端各元件独立例化逻辑核且采无周期数据流并行，时钟上升沿触发单周期步进（周期等于步长）[pdf:p3 Sec. III]。
3. **面向对象库（LBLMC-Solver）**：提供统一组件类（update 接口）与源汇聚/求解模板，经 typedef 切换浮点/定点，可作静态对象函数（HLS/单实例）或类（多实例）；作者明示已被代码生成库取代 [pdf:p3–p5 Sec. IV]。
4. **代码生成库（LBLMC-CodeGen）**：解析含 #name/#const 与元件行的文本网表，经组件与引擎生成器（内置 $G^{-1}$ 与源汇聚生成器）由 generateFunction(eps) 生成无循环积之和（SOP）C++ 源码（按 $\epsilon$ 裁零/近零项、非零系数内联字面量、省去关联矩阵），交 C++ 编译器或 Vivado HLx 综合 [pdf:p5–p7 Sec. V] [pdf:p6 Fig. 11]。
5. **FPGA 顶层接口与同步**：HLS 核设 Clock/Start/Done 与 u[]/x[]/y[]（多周期配 valid[]），核内外可做格式转换；跨钟域采多级触发器、多路复用再循环或 FIFO，同钟域多速率采 FSM、FIFO 或握手，必要时组合 [pdf:p7 Sec. VI] [pdf:p7 Fig. 12–Fig. 13]。

### 精确边界条件
- **已验证范围**：实测均引自前作 [6][7]，在 Xilinx VC707（Virtex-7）上对双母线舰船系统（含三相半桥变流器）完成 50 ns、100 kHz、72-bit 定点开环 RT 与外部控制器闭环 HIL 测试 [pdf:p1 Abstract] [pdf:p7–p9 Sec. VII]。
- **显式前置条件**：非线性/开关元件须显式离散以保 $G$ 恒定 [pdf:p1–p2 Sec. II]；单周期实时要求时钟周期等于步长且单周期算完 [pdf:p3 Sec. III-C] [pdf:p7 Sec. VI-A]；稀疏裁剪须指定 $\epsilon$ [pdf:p6 Sec. V-D]；异钟域/异速率外设须配同步与格式转换 [pdf:p7 Sec. VI]。
- **本文未涵盖或未报告**：未报 VC707 的 LUT/FF/DSP/BRAM、主频、关键路径延迟或 HLS 耗时（见前作 [6][7]）[pdf:p2 Sec. III] [pdf:p8 Sec. VII]；未给误差定量、$\epsilon$ 敏感性、稳定性界及 72-bit 位宽分配 [pdf:p6 Sec. V-D] [pdf:p8 Sec. VII]；未报 CPU 步长及两库对比 [pdf:p4–p6 Sec. IV–V]；未披露 Fig. 14–15 节点/源数、元件参数、PI 增益及 HIL 闭环总延迟 [pdf:p7–p9 Sec. VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿口径注记
- **核心算式**：$Gx = b$、$x = G^{-1}b$ [pdf:p1–p2 Sec. II]。面向对象库循环为 `b[i] += incid[i*num_solutions+j]*sources[j]`（元素 -1/0/1）与 `x[i] += invG[i*num_solutions+j]*b[j]` [pdf:p4 Fig. 5–Fig. 6]；代码生成库在 `generateFunction(eps)` 中展开无循环 SOP 并按 $\epsilon$ 裁剪近零项、字面量内联非零元素 [pdf:p6 Sec. V-D]。
- **原稿口径微差与笔误**：① 正文 Sec. II-C 及 Sec. III–V 写离线求逆 $G^{-1}$、在线乘 $G^{-1}b$ [pdf:p2 Sec. II-C] [pdf:p4 Sec. IV-D]，而 Fig. 2 绘为离线 LU 分解与在线前代/回代（$Ly = Pb$、$Ux = y$）[pdf:p2 Fig. 2]；② Fig. 9 图题误印同 Fig. 8（Component Generator），实为 SolverEngineGenerator [pdf:p5 Fig. 8–Fig. 9]；③ Fig. 5/Fig. 7 拼作 aggregrateSources（正文作 aggregateSources），Fig. 5 索引写 `i*num_solutions+j` 而内层上限为 `num_sources`；Fig. 7 `static x[2]` 缺类型、`sources[3]` 仅 2 初值，正文误称向量 v；正文拼作 Vivado Hlx，基金号印作 NOOO14-16-1-3042 [pdf:p4–p5 Sec. IV] [pdf:p7–p9]。

### 实验配置与核心量化表

| 项目 / 算例 | 平台与工具链 | 关键参数与接口 | 报告指标 / 观测 | 未报告项 |
|---|---|---|---|---|
| 商用平台对比 [pdf:p1 Sec. I] | 商用 CPU / FPGA | 舰船变流器 100–200 kHz，步长 <100 ns | CPU ≥10 µs；FPGA 小规模 300–500 ns；近年 FPGA 文献 ≤1 µs | 型号与规模上限 |
| 两套 C++ 库 [pdf:p3–p6 Sec. IV–V] [pdf:p9 Ref. 8–9] | LBLMC-Solver（已取代）与 LBLMC-CodeGen（GitHub）；C++ / Vivado HLx | float/double/ap_fixed/int/long；Fig. 7 RLC（2 节点 3 源，dt=50e-9，VG 1000/0.001，L=100e-6，C=10e-6）；Fig. 10 网表（dt=50e-9，半桥变流器、CFILTER=10e-6、RLOAD=10） | 自动求 $G^{-1}$、SOP 展开、$\epsilon$ 裁剪与字面量内联 | CPU 步长、两库对比 |
| 案例 A：双母线 RT [6] [pdf:p7–p8 Sec. VII-A] | VC707 Virtex-7 + TI DAC34H84EVM（1.25 Gbps、4 通道）+ 示波器 | 双母线（Fig. 14）+ 三相半桥（Fig. 15）；开环 100 kHz；50 ns；核内 72-bit 定点 | Fig. 16 示 ±6 kV 母线降至 1/3 时母线与两相电压暂态 | 资源、主频、节点数、元件值、误差 |
| 案例 B：高频 HIL [7] [pdf:p8–p9 Sec. VII-B] | VC707 + DAC34H84EVM + 电平转换板 + TI F28335 Delfino MCU | 单台三相变流器外部闭环 PI（100 kHz、50 ns）；异步输入触发器链；72-bit 转 16-bit 有符号整数；FIFO + 32-bit DDR-LVDS (1.8 V) + 0°/90° MMCM/PLL（Data/DAC Clk 差 90°）；模拟 0.5↔3.3 V、PWM 3.3↔1.8 V | Fig. 19 闭环降压三相输出；Fig. 20 标示 ~10 µs (100 kHz) 纹波周期 | 资源、PI 增益、闭环总延迟、误差 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与图/代码 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Abstract / Sec. I–II-A | 题名、作者、舰船高频背景、商用步长与恒矩阵原理；页脚 ©2019 IEEE / p.368 | 核对元数据与背景步长 |
| [pdf:p2] | Fig. 1–3 / Sec. II–III-A | Fig. 1 等效源；Fig. 2 流程图（LU 分解）；Fig. 3 求解器框图；HLS 封装 | 核对元件模型与 Fig. 2/正文差异 |
| [pdf:p3] | Fig. 4 / Sec. III–IV-B | CPU/FPGA 并行与单周期调度；Fig. 4 ComponentType 伪代码；接口与数制 | 查证并行粒度与组件签名 |
| [pdf:p4] | Fig. 5–7 / Sec. IV-C–E | Fig. 5–6 模板函数与 Fig. 7 RLC 伪代码；嵌套循环稀疏低效分析 | 核对模板代码、笔误与 RLC 参数 |
| [pdf:p5] | Fig. 8–9 / Sec. IV-E–V-D | 函数 vs 类引擎；代码生成动机；Fig. 8–9 生成器类伪声明 | 核对生成器结构与 Fig. 9 误印 |
| [pdf:p6] | Fig. 10–11 / Sec. V-D–F | generateFunction(eps) 裁剪内联；Fig. 10 网表；Fig. 11 工具链框图 | 核对网表语法与端到端流程 |
| [pdf:p7] | Fig. 12–15 / Sec. V-F–VII | Fig. 12 核端口；Fig. 13 同步；Fig. 14 双母线；Fig. 15 三相半桥 | 核对端口、同步与一次拓扑 |
| [pdf:p8] | Fig. 16–19 / Sec. VII | Fig. 16 ±6 kV 波形；Fig. 17 HIL 平台；Fig. 18 FPGA 架构；Fig. 19 HIL 波形 | 核对总线、90° 移相架构与波形 |
| [pdf:p9] | Fig. 20 / Sec. VII–VIII / Ref. | Fig. 20 ~10 µs 纹波放大；结论、ONR 致谢与 9 篇文献（含 GitHub） | 核对纹波实拍与开源链接 |
