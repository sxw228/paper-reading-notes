# An Event-Driven Real-Time Simulation for Power Electronics Systems Based on Discrete Hybrid Time-Step Algorithm

**作者**：Jialin Zheng, Zhengming Zhao, Yangbin Zeng, Bochen Shi, and Zhujun Yu
**出处**：IEEE Transactions on Industrial Electronics, vol. 70, no. 5, pp. 4809–4819, May 2023（早期在线发表 2022-07-07）
**年份**：2023
**DOI**：10.1109/tie.2022.3187594
**Zotero key**：9JJGN3GT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高频开关电力电子系统（PES）的传统 RT-HIL 受两项制约 [pdf:p1]：高频被动采样与控制周期不同步，引入一周期延迟及多开关事件误差，要求步长低于控制周期 1/10（20 kHz 下 <5 μs），迫使采用高成本难开发的 FPGA [pdf:p1] [pdf:p3]；小步长常用 L/C-ADC 模型维持恒定矩阵，但会产生虚拟开关尖峰与损耗 [pdf:p1] [pdf:p6]。论文提出通用 CPU 端事件驱动实时（EDRT）框架，无需计算用 FPGA [pdf:p1] [pdf:p10]。

### 方法机制
- **SCED 同步周期事件检测采样** [pdf:p2–p3 Fig. 1–2]：对齐仿真与控制周期 $T_{CTL}$（亦作 $T_c$），周期初数字读取控制器参考波并与计算载波代数比较，预判全周期可控开关时刻与状态，将有效步长由开关周期 1/20–1/100 展至整周期，消除高频采样延迟 [pdf:p3]。
- **DHT 离散混合步长算法** [pdf:p4 Fig. 3] [pdf:p5 Fig. 4]：外层 LFTS 以大定步长 $T_c$ 每周期单次“输入—仿真—输出”交互；内层 EDVS 在分段 LTI 状态空间按最近开关事件设步长 $\Delta t_k$，用变步长变阶数（VSVO）Taylor 级数递推求导，以第 $(i+1)$ 阶增量同步评估精度并动态调阶调步长 [pdf:p4–p5]。
- **理想开关模型** [pdf:p2] [pdf:p6]：借助 SCED 周期窗口与 DHT 减点，实时采用理想开关模型（[pdf:p6] 并称双电阻模型）替代 L/C-ADC，消除虚拟尖峰与损耗 [pdf:p6]。

### 精确边界条件
- **已验证范围**：50-kVA 三级 24 开关 PET（整流 4 kHz、DAB 20 kHz、逆变 8 kHz） [pdf:p6 Table I] [pdf:p7 Fig. 6]；5 s 动态效率对比 [pdf:p8 Table III] 与 LVRT（0.18 s 跌至 0.7$E_n$ 持 0.62 s 后斜坡恢复）闭环 HIL 及物理样机对比 [pdf:p7 Fig. 8] [pdf:p8 Fig. 9–10]；RT-Ubuntu 18.04 PC（i7-10700）经 PCIe 直连 Xilinx Zynq 控制器 [pdf:p6 Fig. 5] [pdf:p10 Fig. 14(a)]。
- **显式前置条件**：控制器采用规则/非对称采样等可在周期初代数预判开关事件的 PWM [pdf:p3–p4]；激励 $u(t)$ 为显式时间函数（直流/正弦） [pdf:p5]；PCIe 延迟 ≥10 μs 致通信步长限约 20 μs，限定最高开关频率 50 kHz [pdf:p9]；全数字交互无法直测控制器硬件采样电路，需在仿真中人为加采样延迟 [pdf:p9 Fig. 12]；对接通用 DSP（TMS320C6652）须增配 Spartan-6 LX45T 光纤转接卡 [pdf:p10 Fig. 14(b)]。
- **本文未涵盖或未报告**：二极管续流/DCM 等非可控自然换流及死区/故障异步事件；矩阵 $A_k,B_k,C_k,D_k$ 切换与存储开销（仅引 [23]） [pdf:p5]；$q_{\max}$、误差容限、步长缩放公式与 Table III 相对误差真值定义 [pdf:p5] [pdf:p8]；>50 kHz 或 >24 开关、多核并行及 DSP+Spartan-6 实测数据；商业 RT 具体型号 [pdf:p7] [pdf:p10]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（[pdf:p5]）
无切换子区间 $t_k<t\le t_{k+1}$（状态/激励/输出维数 $n,m,l$）：
- 状态/输出：$\dot{x}=A_k x+B_k u$（Eq. (1)）；$y=C_k x+D_k u$（Eq. (2)）。
- 展开与递推：$x_{k+1}=x_k+\sum_{i=1}^{p}\frac{x_k^{(i)}}{i!}\Delta t_k^i+R_n$（Eq. (3)，原稿下文误印 $\Delta t_k^i=t_{k+1}-t_k$）；$x^{(i)}=A_k x^{(i-1)}+B_k u^{(i-1)},\ i\ge 1$（Eq. (4)）。
- 误差与增量：$\varepsilon_k\approx\frac{x_k^{(p+1)}}{(p+1)!}\Delta t_k^{p+1}$（Eq. (5)）；$\Delta_i x_k=\frac{x_k^{(i)}}{i!}\Delta t_k^i$（Eq. (6)），受 $q_{\max}$ 约束 [pdf:p5 Fig. 4]；DAB 算例阶次在 2–6 阶动态切换 [pdf:p9 Fig. 11]。

### 实验配置与参数
- **50-kVA PET（[pdf:p6 Table I] 图，[pdf:p7 Fig. 6(a)]）**：整流器 $e_a,e_b,e_c$=380 V、$V_{CH1}+V_{CH2}$=700 V、$L_g$=2 mH、$C_{H1},C_{H2}$=13.6 mF、$f_{REC}$=4 kHz（PLL+dq 双环+SVPWM）；DAB $V_{CL}$=350 V、$C_L$=9.4 mF、$n$=2、$L_k$=34.04 μH、$L_m$=50 mH、$f_{DAB}$=20 kHz（双移相+电压环）；逆变器 $u_o$=220 V、$C_o$=74 μF、$L_o$=1.5 mH、$f_{INV}$=8 kHz（双环+SPWM）。
- **对比平台** [pdf:p6 Fig. 5] [pdf:p8 Table III 注]：EDRT 用 C/C++ 在 RT-Ubuntu 18.04 单 CPU 上建模计算；EDRT、PLECS（DOPRI 变步长定阶+理想模型）与 Comm. RT(CPU) 同跑于 i7-10700，Comm. RT(FPGA) 跑于 Xilinx Virtex-7 485T。

### 核心量化表

**硬件平台与成本（[pdf:p7 Table II] 图）**

| 维度 | EDRT | 商业 RT |
|---|---|---|
| CPU / FPGA | Intel Core 10 cores 4.8 GHz / 无 | Xeon 16 cores 3.3 GHz / Virtex7 485T |
| 硬件费（CPU/FPGA） | $323.00 / 无 | $1,160.00 / $5,244.00 |
| OS 及费 / 软件费 | RT-Ubuntu 18.04（免费）/ 无 | Win+RT-RedHat（$349/年）/ MATLAB（$1,250–$1,400） |

**5 s 动态工况计算效率（[pdf:p8 Table III] 图）**

| 指标 | EDRT (CPU) | PLECS (CPU) | Comm. RT (CPU) | Comm. RT (FPGA) |
|---|---|---|---|---|
| 算法/步长/阶次 | DAS/变/变 | DOPRI/变/定 | Euler/定/定 | Euler/定/定 |
| 模型 / 相对误差 | ideal / 3.49×10⁻⁷ | ideal / 4.64×10⁻⁷ | ideal / 5×10⁻³ | L/C-ADC / 5×10⁻³ |
| 点数 | 1.32×10⁶ | 1.63×10⁶ | 1×10⁷ | 1×10⁷ |
| 总耗时 / 单步 | 2.36 s / 1.8×10⁻⁶ s | 24.83 s / 1.52×10⁻⁵ s | 571.27 s / 5.71×10⁻⁵ s | 4.9 s / 4.9×10⁻⁷ s |

- **50 μs 周期耗时** [pdf:p9]：正文报 SCED 1–2 μs、DHT 23–29 μs，合计 24–31 μs。
- **原稿口径微差注记**：① 摘要 [pdf:p1] 与正文 [pdf:p8] 称较 PLECS 点数减 33%、耗时 1/36，Table III 实列 1.32×10⁶ vs. 1.63×10⁶（约减 19.0%）、2.36 s vs. 24.83 s（约 1/10.5）；② 正文 [pdf:p6] [pdf:p8] 称商业 RT 步长 1 μs（并提 ode1/ode4），Table III 5 s 工况列 Euler 与 1×10⁷ 点（均步长 0.5 μs）、FPGA 4.9 s；③ 正文 [pdf:p9] 报 DHT 23–29 μs，Fig. 13 最高刻度 25（上限 <27 μs），曲线约 23–25.5 μs；④ 型号简称并列：CPU 标 i7-10700 [pdf:p6] [pdf:p8] [pdf:p10] 与 10 cores 4.8 GHz [pdf:p7]，控制器标 Zynq Ultrascale [pdf:p6] 与 Zynq Ultrascales-7000 [pdf:p10]，算法标 ADS [pdf:p6] 与 DAS [pdf:p8]；[pdf:p3] 末段误引 Section VI，实见 Section V-A [pdf:p9]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产 | 内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 题名/摘要/Sec. I | 元数据、发表日期；高频采样与 L/C-ADC 背景 | 核元数据与背景 |
| [pdf:p2] | Sec. I 续/II-A/B | 高频采样三缺陷、EDRT 三贡献、同步采样 | 查同步采样定义 |
| [pdf:p3] | Fig. 1–2 | 真实/传统 HIL/EDRT 时序；SCED 与高频采样 | 核 SCED 消延迟 |
| [pdf:p4] | Fig. 3, Sec. III | 非对称 PWM、LFTS 三步、EDVS/SFTS 对比 | 查单周期交互 |
| [pdf:p5] | Eq. (1)–(6), Fig. 4 | 状态方程、Taylor 递推、误差增量、DHT 流程 | 核公式与定阶流程 |
| [pdf:p6] | Fig. 5, Table I（图） | RT-Linux+PCIe+Zynq 架构；PET 全参数 | 查架构与 Table I |
| [pdf:p7] | Fig. 6–8, Table II（图） | 24 开关拓扑/实物；DAB 尖峰；成本表；LVRT | 核接线与 Table II |
| [pdf:p8] | Fig. 9–10, Table III（图） | LVRT 对比波；$u_o$ 叠加；5 s 效率误差表 | 核实验波与 Table III |
| [pdf:p9] | Fig. 11–13, Sec. V-A | 电流点数与 2–6 阶；延迟对比；耗时与 50 kHz | 查变阶与 Fig. 13 |
| [pdf:p10] | Fig. 14, Sec. V-B/VI, Ref. [1]–[15] | Zynq PCIe 与 DSP+Spartan-6 框图；结论引文 | 查 DSP 方案与结论 |
| [pdf:p11] | Ref. [16]–[23], 作者简介 | 后半引文（含 DSED [21]–[23]）与作者简历 | 追引团队前期文献 |
