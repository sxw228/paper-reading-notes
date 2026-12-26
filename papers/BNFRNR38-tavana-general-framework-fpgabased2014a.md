# A General Framework for FPGA-Based Real-Time Emulation of Electrical Machines for HIL Applications

**作者**：Nariman Roshandel Tavana, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 62, No. 4, pp. 2041–2053, April 2015（在线出版：Oct. 3, 2014）
**年份**：2015
**DOI**：10.1109/tie.2014.2361314
**Zotero key**：BNFRNR38
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向 HIL 实时仿真建立统一状态空间 FPGA 电机仿真框架，从步长、精度与资源对比两类实现：① VHDL（TPL）32 位单精度浮点（IEEE 754）深度流水；② XSG 原理图 32 位定点大规模并行 `[pdf:p1–p3]`。
- **统一建模与离散**：任意旋转 $dq0$ 系下以磁链 $\lambda_{qdo}$ 为状态、电压 $V_{qdo}$ 为输入、电流 $I_{qdo}$ 为输出，统一覆盖感应电机（4 阶）、同步发电机（6 阶）、LSPMSM（4 阶）与并励直流机（2 阶）并耦合机械方程 `[pdf:p2–p3]`、`[pdf:p11–p12]`。采用一阶显式 Adams–Bashforth（前向欧拉）离散以省去隐式求根，凭 FPGA 纳秒时钟使步长远小于电机时间常数保证稳定 `[pdf:p3]`。
- **浮点深度流水（VHDL）**：含 Main Control（握手与超时标志 `dtOver`）、Source（23 周期流水，4096 点半周期余弦 LUT，分辨率 $\pi/4096$，以指数 `dexp` 与尾数左移寻址）、Timer & Switch（200 MHz 分频、RAM 开关时刻比较）及 Electrical Machine 四模块 `[pdf:p3–p4]`。电机经 6 态 FSM 推进（$S_0$ 更新 $A,K,K^{-1}$；$S_1$ 求 $V_{qdo}$；$S_2$ 求 $\lambda_{qdo}$；$S_3$ 求 $I_{qdo},T_e$；$S_4$ 求 $I_{abc},\omega_r$；$S_5$ 求位置与功角），级联 `SprMxMul`（37 位单向量稀疏存储：1 位行标签+4 位列号+32 位值；乘积转 40.100 定点经双累加器 `acc0`/`acc1` 乒乓零停顿累加后转回浮点）与 `FLPMAS`（5 周期乘+两级 7 周期加减，最长 19 周期）`[pdf:p4–p5]`。
- **定点大规模并行（XSG）**：Simulink 校验后按极值手定 32 位定点小数点，XSG 生成 HDL 经 Xilinx ISE 实现并 JTAG 下载 `[pdf:p5–p6]`。单步含 5 级并行流（寄存器配平延迟）：DDS 电压源、`abc2qd0` 变换、双端口 RAM 状态计算、输出计算（含 CORDIC 开方）及机械积分 `[pdf:p6–p7]`。
- **精确边界**：① **已验证范围**：XC7VX485T 四机延迟/步长/资源对比，3 hp 感应机离线多法及样机实测对比，VC707 示波器实拍四机暂态波形 `[pdf:p7–p10]`。② **显式前置条件**：绕组相同对称、集中参数 $dq$ 恒定 `[pdf:p2]`、`[pdf:p8]`；定点须预知极值定小数点 `[pdf:p3]`、`[pdf:p5]`；实用 HIL 步长受外设通信限不超数微秒 `[pdf:p7]`。③ **未涵盖或未报告**：未计空间谐波与磁路非线性 `[pdf:p8]`、`[pdf:p11]`；未接真实功放或外部控制器闭环 `[pdf:p8–p10]`；未报 BRAM、功耗、DAC 位数/延时及另三机离线误差值 `[pdf:p9]`；Appendix B 缺 $P,J$、阻尼及同步机 `rkq2`/`Lkq2` `[pdf:p12]`；未披露定点各通道位宽及 Figs. 11–14 属定点或浮点版 `[pdf:p5–p6]`、`[pdf:p9–p10]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：变换 $f_{qd0}=k(\theta)f_{abc}$ `[pdf:p2 Eq. (1)–(2)]`；$\dot{x}=Ax+Bu,\ y=Cx+Du$，$T_e=\frac{3P}{4}(\lambda_{ds}i_{qs}-\lambda_{qs}i_{ds}),\ \dot{\omega}_r=\frac{P}{2J}(T_e-T_{mech}-T_{damp})$ `[pdf:p3 Eq. (3)–(5)]`（四机矩阵见 `[pdf:p11–p12 Eq. (A1)–(A35)]`）；前向欧拉 $x(t)=x(t-T_s)+T_s[Ax+Bu]_{t-T_s}$ `[pdf:p3 Eq. (6)]` 及感应机首行展开 `[pdf:p6 Eq. (7)]`。
- **实验配置**：XC7VX485T（VC707），ISE/XSG/ISim/ChipScope、500 MHz 示波器；时钟定点 5 ns（200 MHz）、浮点 7.5 ns（133.33 MHz）`[pdf:p6–p9]`。离线基线：SimPowerSystems $dq$（DP+RK4+100 ns）`[pdf:p7–p8]`。四算例（App. B）：① 3 hp/230 V Baldor 感应机（联直流机）直起（ChipScope 对照探头/编码器）；② 26 kV/802.5 MVA 同步机 0.25 s 三相短路、0.5 s 切除；③ 4 hp/230 V LSPMSM 起动、1 s 加 80% 载、1.5 s 短路、1.65 s 切除；④ 240 V 并励直流机四级电阻起动、2.7 s 加额定载 `[pdf:p8–p10]`、`[pdf:p12]`。
- **核心量化表（Table I `[pdf:p7]` & Table II `[pdf:p9]`）**：XC7VX485T 可用 607,200 Regs、303,600 LUTs、2,800 DSPs（未单列 BRAM）：

| 电机 | 定点 clk/步长 (5 ns) | 定点 Regs/LUTs/DSP | 浮点 clk/步长 (7.5 ns) | 浮点 Regs/LUTs/DSP |
|---|---:|---:|---:|---:|
| Induction Motor | 46 / 230 ns | 25,127 / 36,567 / 26 | 234 / 1.755 μs | 6,689 / 29,115 / 38 |
| Synchronous Gen. | 55 / 275 ns | 42,287 / 61,024 / 43 | 256 / 1.920 μs | 7,670 / 30,493 / 67 |
| Line Start-PMSM | 52 / 260 ns | 36,915 / 53,298 / 28 | 240 / 1.800 μs | 7,253 / 29,540 / 59 |
| DC Motor | 29 / 145 ns | 9,886 / 14,551 / 9 | 126 / 0.945 μs | 13,102 / 6,585 / 27 |

- **精度与实测**：Fig. 8 显示 230 ns 32 位定点 XSG 虽呈阶梯量化，但较 1.755 μs 浮点（SP/DP）更近 100 ns RK4 参考解，表明实时步长拉长的截断误差可压过浮点精度优势 `[pdf:p7–p8]`。感应机起动约 0.4 s 稳态，实测与 FPGA 吻合，低速差归因于联轴间隙（backlash）与集中 $dq$ 近似 `[pdf:p8]`。
- **原稿微差注记**：① Sec. V-C 写 XC7VX485T 含 1955k logic cells / 68-Mb BRAM `[pdf:p8]`，Table II 列 607,200 Regs / 303,600 LUTs `[pdf:p9]`；② 正文称定点 Regs/LUTs 均高于浮点 `[pdf:p8–p11]`，但 Table II 中 DC Motor 浮点 Regs（13,102）高于定点（9,886），且四机 DSP 均浮点更高 `[pdf:p9]`；③ Fig. 8 图例印 `1.775us`，图注/正文/Table I 为 `1.755 μs` `[pdf:p7–p8]`；④ Sec. VI-A 称 Fig. 10 为示波器波形 `[pdf:p9]`，Sec. V-B 写 ChipScope 叠绘 `[pdf:p8]`；Fig. 14 图注多 `δ: 2.6 rad/div`，Fig. 13 缺 $T_{ind}$ 分度 `[pdf:p10]`。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节 / 资产 | 展示内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Sec. I | 题名、作者、刊期/在线日、符号表与综述 | 核题录、符号与引言 |
| [pdf:p2] | Sec. II–III, Eq. (1)–(2) | TPL/原理图与并行/流水对比；Park 变换 | 核路线边界与变换阵 |
| [pdf:p3] | Sec. III–IV-B, Fig. 1 | $dq$ 状态/机械方程、离散；顶层 FSM | 查握手与 `S0–S5` 态 |
| [pdf:p4] | Sec. IV-B1, Fig. 2–3 | Source 4096 点余弦 LUT、Timer & Switch | 核左移寻址与 `dtOver` |
| [pdf:p5] | Sec. IV-B1–B2, Fig. 4–5 | `SprMxMul` 存储/双累加时序、`FLPMAS` | 查 37 位格式与 40.100 |
| [pdf:p6] | Sec. IV-B2, Eq. (7), Fig. 6 | XSG 流程与感应机 5 级并行定点数据流 | 核配平、RAM 与 CORDIC |
| [pdf:p7] | Sec. V-A–B, Table I, Fig. 7 | **Table I**（嵌图：延迟/步长）、电流全览 | 必看原图核 Table I |
| [pdf:p8] | Sec. V-B–C, Fig. 8–10 | 局部放大误差、实验台实拍、ChipScope 叠绘 | 查阶梯量化与 `1.775us` |
| [pdf:p9] | Sec. V-C, Table II, Fig. 11 | **Table II**（嵌图：资源）、同步机短路波形 | 必看原图核 Table II |
| [pdf:p10] | Sec. VI-C–VII, Fig. 12–14 | 同步机 X-Y、LSPMSM/直流机波形与结论 | 查暂态及图注笔误 |
| [pdf:p11] | Sec. VII, App. A, Eq. (A1)–(A22) | 结论末尾、感应机（4 阶）与同步机（6 阶）矩阵 | 复现感应/同步机矩阵 |
| [pdf:p12] | App. A–B, Eq. (A23)–(A35), Refs | LSPMSM/直流机矩阵、App. B 参数、Refs [1]–[19] | 核电气参数与缺项 |
| [pdf:p13] | Refs [20]–[28], Biographies | Refs [20]–[28]（含 [20] Matar、[21] Chen） | 追溯基线与团队脉络 |
