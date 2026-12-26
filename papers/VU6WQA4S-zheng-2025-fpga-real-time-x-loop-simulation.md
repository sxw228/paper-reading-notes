# FPGA-Based Real-Time X-in-the-Loop Simulation Testbench for Dynamic Wireless Power Transfer System With Stochastic and Nonlinear Inductance

**作者**：Jialin Zheng, Yangbin Zeng, Han Xu, Kainan Chen, Weicheng Liu, Yunjie Gu, Zhengming Zhao
**出处**：IEEE Transactions on Transportation Electrification, Vol. 11, No. 1, pp. 1779–1790, Feb. 2025
**年份**：2025
**DOI**：10.1109/tte.2024.3410683
**Zotero key**：VU6WQA4S
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
动态无线电能传输（WPT）等动态电力电子系统（DPES）受位移、温度等外部量影响，呈非线性与随机性 [pdf:p1]。传统 HIL 面向定参数系统（FPES），缺外部动态接口，且实时求解难兼顾两者：MC 采样代价高，全隐式迭代（如 TR）迭代不定且 FPGA 资源超限，全显式法（如 AB2）受刚性与开关切换影响易发散 [pdf:p1–p3]、[pdf:p10–p11]。本文提出 FPGA 实时 X-in-the-loop（XIL）测试台，将外部动态环境与真实 ECU 纳入闭环 [pdf:p2–p3]。

### 方法机制
1. **XIL 架构**：在 HIL 上新增动态因素（传感器采外部量 $e$）、随机分析与非线性求解三模块；无外部输入时仍可作支持随机/非线性的 HIL [pdf:p3 Fig. 1]。
2. **PCE-SGM 建模**：以多项式混沌展开（PCE，均匀分布配勒让德基、高斯配埃尔米特基，项数 $P+1=(N+O)!/(N!O!)$）分离随机性 [pdf:p3]；对非线性电感 $L(e,\xi)$ 先 $p$ 阶泰勒展开再施加随机伽辽金法（SGM），化为 $P+1$ 个耦合确定性谱电路 [pdf:p4 Fig. 2]。
3. **ITM 分区与两半步 IMEX**：非线性电感入非线性部（NP），其余元件（含开关函数+LUT 分段线性开关 [24]）入线性部（LP），经理想变压器模型（ITM）解耦 [pdf:p5 Fig. 3–4]。半步 $h/2$ 无迭代推进：前半步 NP 显式、LP 隐式至 $t_{n+1/2}$，后半步中点同推 LP/NP 至 $t_{n+1}$，整步消除解耦延迟并扩宽稳定域 [pdf:p5–p6 Fig. 5–6]。
4. **FPGA 多级并行**：谱间受控源半步延迟解耦、谱内 LP/NP 并行、矩阵乘拆为 $N$ 个并发点积（每单元 $m$ 路乘）；MATLAB 预处理存 Flash → (20, 48) 定点 C/C++ 验证 → Vivado 2021.1 HLS 转 VHDL [pdf:p6–p9 Fig. 7]。

### 精确边界条件
- **已验证范围**：350 kW 铁路动态 WPT（28 开关：TX 三电平全桥 8 开关+4 箝位管，两路 RX 各 4 整流管+2 斩波管+2 续流管），覆盖离线 4 阶段区间切换、静态随机启动、350 kW 样机实验、VC707 连 Zynq-7000 闭环及同板对标 OP5700；仅对磁耦合电感建非线性与随机模型（$P+1=2$，一维均匀分布）[pdf:p1]、[pdf:p6–p11]。
- **显式前置条件**：不确定量须服从预设分布且实时 PCE 阶数受限 [pdf:p3]；非线性电感仅依赖 $e$ 且可泰勒/广义正交闭合积分 [pdf:p4–p5]；谱并行引入半步延迟 [pdf:p6]；系统矩阵与参数目前人工生成 [pdf:p11]。
- **本文未涵盖或未报告**：案例未对开关/二极管/阻容启随机非线性建模 [pdf:p4]、[pdf:p7]；未验多维高阶 PCE，Table III 未报 XIL (with Sto) 误差（缺参考解）[pdf:p11]；Table II 未单列 $(N,m)$，未界定 (20, 48) 位宽定义 [pdf:p8–p9]；位置信号由信号源模拟而非实车传感器 [pdf:p7]；未说明 TR 超 DSP 上限后步长/误差测算口径及功耗、全求解器 BRAM/FF 明细 [pdf:p9]、[pdf:p11]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **PCE 与 SGM（(1)–(2), (5), (8)–(13)）** [pdf:p3–p4]：$v(t,\xi)\approx\sum_{k=0}^P v_k\varphi_k(\xi)$，$\langle\varphi_k,\varphi_j\rangle=\delta_{kj}$；随机电感 $u_m=\sum_{j=0}^P\tilde{L}_{mj}(e)\dot{i}_j$，$\tilde{L}_{mj}=\sum_{k=0}^P L_k\langle\varphi_k\varphi_j,\varphi_m\rangle$，$L(e,\xi)\approx\sum_{i=0}^p a_i(e)\xi^i$。
- **ITM 与两半步 IMEX（(15)–(26)）** [pdf:p5–p6]：$\dot{x}_L=A_k x_L+B_k^1 u_L+B_k^2 y_{NL}$，$\dot{x}_{NL}=f_{NL}(x_{NL},y_L,u_{NL})$；前半步 $x_{NL}^{n+1/2}=x_{NL}^n+\frac{h}{2}f_{NL}^n$、$x_L^{n+1/2}=x_L^n+\frac{h}{2}f_L(x_L^{n+1/2},y_{NL}^n)$；后半步 $x_{NL}^{n+1}=x_{NL}^n+hf_{NL}^{n+1/2}$、$x_L^{n+1}=x_L^n+hf_L^{n+1/2}$；稳定因子 $[(h\lambda_0+1)^2+1+h\lambda_1(h\lambda_0+1)]/(2-h\lambda_1)$。
- **WPT 随机电感与误差（(27)）** [pdf:p8]：$L(e)=L(\mu_0\psi_0(\xi)+\sigma_0\psi_1(\xi))$；$\mathrm{Error}=\|y_{\mathrm{sim}}-y_{\mathrm{ref}}\|_2/\|y_{\mathrm{ref}}\|_2$。

### 实验配置
- **WPT 参数（Table I）** [pdf:p6–p7]：气隙 54 mm（静态效率 95%），$L_p<28$ μH 启区间切换；$U_{in}/U_{out}$=1500/800 V，$C_{dc1,2}$=2750 μF，$R_{dc1,2}$=47 kΩ，$R_{b1,2}$=300 kΩ，$C_p$=442.8 nF，$C_{s1,2}$=62.34 nF，$C_{f1,2}$=400 μF，$L_{B11\text{–}22}$=1.1 mH，$f_{sw}$ 40/5 kHz（发射/接收）。
- **平台**：VC707（Virtex-7 485T）光纤连 Zynq-7000 ECU；AFG31022→ADS4449 采 $x,y$ 信号，DAC34H84 接示波器；同板同控对标 Opal-RT OP5700；离线基准 ODE23s；Vivado 2021.1 综合 [pdf:p7–p9 Fig. 8(e)]。

### 核心量化表
**Table II：FPGA 单步综合（定点 (20, 48)，200.0 MHz，GFLOPS=$N\cdot 2m\cdot f_{\max}$）** [pdf:p9]

| Case | Regs | LUT | RAM | DSP | GFLOPS |
|---|---|---|---|---|---|
| i | 3658 (0.60%) | 4779 (1.57%) | 55 (5.3%) | 143 (5.23%) | 19.20 |
| ii | 14304 (2.36%) | 14880 (4.90%) | 174 (16.9%) | 572 (20.94%) | 76.80 |
| iii | 48451 (7.89%) | 50946 (16.79%) | 640 (62.2%) | 2287 (81.68%) | 307.19 |

**Table III：350 kW WPT 求解器对比** [pdf:p11]

| Solver | DSP48s | LUTs | Step-size (ns) | Rel. Error |
|---|---|---|---|---|
| AB2 (Explicit) | 1589 (56.75%) | 19212 (6.33%) | 73.229 (<75) | Diverge |
| TR (Implicit) | >100% | 24231 (7.98%) | 22418.877 (>>75) | 0.022% |
| Commercial (OP5700) | 2604 (92.58%) | 105777 (34.86%) | 286.601 (>75) | 0.024% |
| XIL (without Sto) | 1145 (40.71%) | 21119 (6.96%) | 68.212 (<75) | 0.021% |
| XIL (with Sto) | 2287 (81.68%) | 50946 (16.79%) | 70.419 (<75) | - |

- **离线与实测**：离线对 ODE23s 得 $I_{out}$/$U_s$ 误差 1.32e-5/2.86e-6 [pdf:p8 Fig. 10]；FPGA 静态稳于 $L_p$=36.7 μH、$PI_{out}$=0.8 V、$I_{out}$=200 A，动态 $L_p$=25.5 μH 时商用无响应，XIL 捕得 $PI_{out}$=1.0 V 饱和与 $I_{out}$ 跌零恢复；随机监测 Sample #1 全在 $\pm 3\sigma$ 内，2× 参数 Sample #2 越界 [pdf:p9–p10 Fig. 14]。
- **原稿微差**：摘要称省半资源，Table III 实为无随机省半 DSP、含随机省半 LUT（DSP 81.68%），步长约 1/4 [pdf:p1]、[pdf:p11]；Fig. 2 图注 (b)(c) 互换且 $\tilde{L}$ 波浪号显方框 [pdf:p4]；p5–p6 求 $y_L,y_{NL}$ 误引 (16)(17)（实为 (17)(18)）[pdf:p5–p6]；p7 误印 $P+1$ 为 −2；Eq. (27) $\sigma_0$ 下文写 $\sigma_1$/variance（10 mm）、文本层 $\Psi_k$ 抽成 9k 并误引 Fig. 10(b) [pdf:p7–p8]；Fig. 11 色标文字与图例不符，p9 称 Table II 算力 doubling 实增 4×，静态误引 Figs. 13(b) and 14(a) [pdf:p8–p9]；Fig. 13 图注 (a) 仿真/(b) 实验与 (d) FFT 黑实验/红仿真及波形噪点有微差 [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 核心内容 | 直看场景 |
|---|---|---|---|
| [pdf:p1] | 题头/摘要/Sec. I | 题名、7 作者、出版期、DPES 定义 | 核对出处与 350 kW/28 开关宣称 |
| [pdf:p2] | Sec. I-A/II-A | 3 贡献、MC/RSS/PCE 及隐显综述、HIL 局限 | 回查文献定位与 HIL 瓶颈 |
| [pdf:p3] | Fig. 1/II-B/III-A1 | HIL vs XIL 框图；PCE (1)–(2) 及局限 | 核对 XIL 三模块与 PCE 前提 |
| [pdf:p4] | Fig. 2/III-A2 | 线/非线性电感随机电路；SGM (3)–(13) | 核对等效电路与 Fig. 2 微差 |
| [pdf:p5] | Fig. 3–5/III-B | ITM 分区、半桥开关、IMEX 流程、(14)–(22) | 核对 ITM、开关与前半步 |
| [pdf:p6] | Fig. 6/Table I/III-C | 稳定域、WPT 参数表（嵌图）、(23)–(26) | 直读 Table I 原像素与稳定域 |
| [pdf:p7] | Fig. 7–8/IV-A–B | FPGA 并行流；28 开关拓扑、耦合器与实拍 | 核对主拓扑、电感曲线与连线 |
| [pdf:p8] | Fig. 9–10/IV-B–C | HLS 四步；4 阶段互感；对 ODE23s；(27) | 核对离线误差与随机位移参数 |
| [pdf:p9] | Fig. 11/Table II/IV-D | 随机启动包络；并行综合表（嵌图）；OP5700 | 直读 Table II 原像素与图例 |
| [pdf:p10] | Fig. 12–14/IV-D–E | 350 kW 样机；仿真/实验与 FFT；示波器 8 图 | 核对 PI 饱和、$\pm 3\sigma$ 与 Fig. 13 |
| [pdf:p11] | Table III/IV-E/V | 5 求解器总表（嵌图）；结论与 Refs [1]–[17] | 直读 Table III 原像素与边界 |
| [pdf:p12] | Refs [18]–[33]/简历 | 后 16 文献（含 [9, 10, 23, 24, 26, 27, 33]）与简历 | 追踪开关 [24]/耦合器 [33] 引文 |
