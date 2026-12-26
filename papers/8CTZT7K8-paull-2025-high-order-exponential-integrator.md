# High-Order Exponential Integrator Algorithm for Real-Time Simulation of Power Electronic Systems

**作者**：Jared Paull, Hengyu Li, Liwei Wang, and Wei Li
**出处**：IEEE Journal of Emerging and Selected Topics in Industrial Electronics, Vol. 6, No. 3, pp. 948–959
**年份**：2025
**DOI**：10.1109/jestie.2025.3555499
**Zotero key**：8CTZT7K8
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
电力电子控制器硬件在环（CHIL）实时电磁暂态（RT-EMT）仿真面临高频开关快暂态与高数值刚性难题 [pdf:p1 Sec. I]。传统小步长定步长求解器（FSFO，如 TR-BE）易引入采样延迟、开关移位低次谐波/电流截断或 CPU 超时 [pdf:p1–p2 Sec. I]；面向零阶保持（ZOH）数字控制器的事件驱动实时（EDRT）框架下既有离散混合步长（DHT）算法 [13] 基于泰勒展开，稳定域有界，高刚性下须频繁缩步导致效率骤降乃至超时 [pdf:p2 Sec. I]。

### 方法机制
提出面向 ZOH 数字控制器 CHIL 的变步长、固定高阶、变激励项数实时指数积分器（RTEI）[pdf:p5 Sec. III-B]：
1. **事件驱动同步与变步长**：在同步周期 $T_{\text{synch}}$（由最高开关频率决定）起点与外部 ZOH 控制器同步，按载波解析预测周期内全部主动开关时刻，仅在开关点（前后各算两点保留跳变）和同步点更新状态 [pdf:p4 Sec. III-A]。
2. **增广矩阵 $\varphi$-函数预计算与查表**：基于分段线性状态空间模型 [pdf:p2 Sec. II-A]，避开递归法（$\det(A_k)\to 0$ 失效）与泰勒法（$\det(A_k)$ 过大失效）[pdf:p3 Sec. II-A]，对增广阵求单次矩阵指数 $e^{hH}$ [16] 并用自适应 Padé 缩放平方法 [17]–[18]（IEEE 双精度 $u=2^{-53}$），离线遍历所有合法拓扑 $A_k$ 与整数倍最小步长 $T_{s,\min}$ 预计算 $e^{A_k h}$ 及 $\varphi_j(A_k h)$ 存表，运行时按开关二进制编码与步长索引查表 [pdf:p5–p6 Sec. III-C]。
3. **自适应激励项数与误差控制**：刚性由高阶齐次矩阵指数吸收，截断误差由第 $p+1$ 激励项估计（LTE）；超限时累加该项，达上限 $q_{\max}$ 仍超限则折半步长重算 [pdf:p5–p6 Fig. 3]。纯直流源仅需 1 项激励，50/60 Hz 交流源亦只需少量项 [pdf:p8–p9 Sec. IV-B]。
4. **L-稳定性**：对 $\dot{x}=\lambda x$ 稳定域覆盖整个左半复平面且随 $\text{Re}(\lambda)\to-\infty$ 加速衰减，大步长跨越刚性暂态无梯形法类数值振荡 [pdf:p3–p4 Sec. II-B]。
5. **被动器件事件插值**：经输出方程检出二极管电流过零（关断）或电压越阈（导通），以线性（或高阶多项式）插值求 $t_{\text{interp}}$，舍弃越界点并重算至 $t_{\text{interp}}$ 后再步进至下一主动事件 [pdf:p6–p7 Sec. III-D]。

### 精确边界条件
- **已验证范围**：① 交错 Boost (10 kHz)+2L 逆变 (1 kHz) CHIL 硬件对比与效率基准 [pdf:p7–p9 Sec. IV-A–B]；② 含交流源 FB-DAB (2 kHz) 低压侧 0.01 s 短路与 4 s 充电电阻切换 CHIL 对比 [pdf:p9–p10 Fig. 9–11]；③ 算例 1 加杂散 $RC_{\text{CM}}$ 与交流源、Boost 提频至 25 kHz 的刚性实时与离线测试 [pdf:p10–p11 Table III–IV]；④ 六脉波二极管桥 (50 Hz)+2L 逆变 (1 kHz) 换流验证 [pdf:p11 Fig. 14–15]。
- **显式前置条件**：① 依赖 ZOH 数字控制器与可预测载波，模拟控制器更适配定步长 [pdf:p4 Sec. III-A]；② 开关时刻舍入至 $T_{s,\min}$ 精度（减小 $T_{s,\min}$ 降谐波且不降速，但增内存）[pdf:p6 Sec. III-C]；③ 线性插值须限最大步长 [pdf:p7 Sec. III-D]；④ 极高开关频率或多变换器密集开关下当前 CPU 实现可能难保实时，需转向 FPGA [pdf:p11–p12 Sec. IV-C]。
- **本文未涵盖或未报告**：① 四算例具体电路元件数值参数表与开关导通电阻取值（仅称算例 1 按实物测量配置）[pdf:p7–p11 Sec. IV]；② $T_{s,\min}$、$q_{\max}$ 取值、预计算表内存占用、离线预计算耗时及多核分工 [pdf:p5–p11 Sec. III–IV]；③ NRMSE/MAE 等定量误差值（仅波形叠加对比）[pdf:p7–p11 Fig. 7–15]；④ FPGA 实现及二极管迭代求根实时可行性（留待后续）[pdf:p6 Sec. III-D]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- 状态空间与 $\varphi$-函数显式解（式 (1)–(4)）[pdf:p2–p3 Sec. II-A]：$\dot{x}=A_k x+B_k u$，$y=C_k x+D_k u$；$x_{n+1}=e^{A_k h}x_n+\sum_{j=1}^{\infty}\varphi_j(A_k h)h^j B_k\frac{d^{(j-1)}u_n}{dt^{(j-1)}}$，$\varphi_j(z)=\frac{1}{(j-1)!}\int_0^1 e^{(1-\theta)z}\theta^{j-1}d\theta\ (j\ge 1)$。
- LTE 与增广阵预计算（式 (8)–(10)）[pdf:p5 Sec. III-B–C]：$\varepsilon\approx \varphi_{p+1}(A_k h)h^{p+1}B_k\frac{d^{(p)}u_n}{dt^{(p)}}$；对由 $A_k$ 与单位阵 $I$ 构成的上移分块阵 $H$ 算 $e^{hH}$，首行块为 $[e^{A_k h},h\varphi_1(A_k h),\dots,h^{q_{\max}}\varphi_{q_{\max}}(A_k h)]$。
- 查表索引与插值（式 (11)–(13)）[pdf:p6 Sec. III-C–D]：$\text{topology\_index}=\sum_{m=1}^{\ell}2^{m-1}S_m$，$\text{step\_index}=h/T_{s,\min}$，$t_{\text{interp}}=t_1-i_1\frac{t_2-t_1}{i_2^*-i_1}$。

### 实验配置
实时 CHIL 基于 OPAL-RT OP5700（Xeon E5-2667 8 核 CPU，数字 I/O 互联）；RTEI/DHT 用 RT-LAB Simulink MATLAB Function 编译 C 代码运行，容差 $10^{-4}$；TR-BE 用 SPS，ART5 用 ARTEMIS；CPU 利用率仅测求解器封装子系统 [pdf:p7–p8 Sec. IV-A–B]。算例 1 硬件为 TI LAUNCHXL-F280025C 控制器 + 两套 DRV8316REVM [pdf:p7 Sec. IV-A]；算例 3、4 离线参考为 Simulink `ode8`（$0.1\ \mu\text{s}$）[pdf:p10–p11 Sec. IV-B]；算例 3 离线耗时测于 Intel i7-14700F（0.35 s 仿真）[pdf:p11 Sec. IV-B]。

### 核心量化表

**表 2-1：每计算点浮点运算量 [pdf:p6 Table I]**（$n$：状态数；$l$：输入数；$p$：RTEI 项数；$q$：DHT 阶数）

| 求解器 | 乘法次数 | 加法次数 |
| --- | --- | --- |
| RTEI | $(p+1)n^2 + pnl$ | $(p+1)n(n-1) + pnl$ |
| DHT | $qn^2 + qnl + q$ | $qn(n-1) + qnl + qn$ |

**表 2-2：四组算例性能汇总（Table II–IV 及正文）[pdf:p8–p11 Sec. IV-B]**

| 算例与平台 | 求解器 | 步长 | CPU 利用率 / 耗时 | 超时 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 算例 1：Boost (10 kHz)+2L 逆变 (1 kHz)，OP5700（$T_{\text{synch}}=100\ \mu\text{s}$） | RTEI / DHT | 变步长 | 2.13% / 4.55% | No / No | [pdf:p8 Table II] |
| 同上 | TR-BE | $5\ \mu\text{s}$ / $10\ \mu\text{s}$ | 未报(作废) / 21.18% | Yes / No | $10\ \mu\text{s}$ 失真作参照；$1\ \mu\text{s}$ 超时 [pdf:p8 Table II] |
| 同上 | ART5 | $5\ \mu\text{s}$ | 41.60% | No | 精度良好 [pdf:p8 Table II] |
| 算例 2：FB-DAB (2 kHz，0.01 s 短路)，OP5700（$T_{\text{synch}}=500\ \mu\text{s}$） | RTEI vs. DHT | 变步长 | 仅曲线（无表值） | No / No | 稳态 RTEI 快逾 2×；故障期 DHT 升 4.5×，RTEI 访存波动 1.5× [pdf:p9 Fig. 10] |
| 算例 3：算例 1+杂散 $RC_{\text{CM}}$+交流源 (25 kHz)，OP5700 | RTEI / DHT | 变步长 | 28.01% / Over 100% | No / Yes | [pdf:p10 Table III] |
| 算例 3，i7-14700F 离线 0.35 s | RTEI / DHT / TR-BE | 变 / 变 / $100\ \text{ns}$ | 0.562 s / 37.406 s / 145.89 s | — | [pdf:p11 Table IV] |
| 算例 4：六脉波二极管桥 (50 Hz)+2L 逆变 (1 kHz)，OP5700 | RTEI（线性插值） | 变步长 | 1.27% | No | 无其他求解器对比 [pdf:p11 Sec. IV-B] |

> **原稿口径注记**：Table II 比值为 TR-BE $10\ \mu\text{s}$/RTEI $\approx 9.94\times$（正文称 over 10-fold [pdf:p1 Abstract]）、ART5/RTEI $\approx 19.53\times$（正文 19-fold）、DHT/RTEI $\approx 2.14\times$（正文 over twice）[pdf:p8 Sec. IV-B]；Table III `28.01%` 正文简称 `28%` [pdf:p10 Sec. IV-B]；Table IV 比值 $66.56\times / 259.59\times$ 正文取整 66×/259× [pdf:p11 Sec. IV-B]；算例 2 Fig. 10 标故障期 DHT 升 4.5×、RTEI 波动 1.5× [pdf:p9 Fig. 10]，p11 小结综称故障期快逾 6-fold [pdf:p11 Sec. IV-B]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容与建议直看场景 |
| --- | --- | --- |
| [pdf:p1 首页] | 题名/作者/DOI/Sec. I | 刊载信息（IEEE JESTIE Vol. 6, No. 3, July 2025）、UBC/OPAL-RT 署名与动机 |
| [pdf:p2 Sec. I–II] | Sec. I 续/Sec. II-A/式 (1) | VS 与 EDRT/DHT 局限、三大贡献与状态空间方程 |
| [pdf:p3 Sec. II] | Sec. II-A–B/式 (2)–(7) | $\varphi$-函数定义、递归/泰勒失效、Padé（原稿印 Padé (11)）、A/L-稳定与 $u=2^{-53}$ |
| [pdf:p4 Fig. 1–2] | **Fig. 1–2**/Sec. III-A–B | Fig. 1 稳定域对比；Fig. 2 同步与变步长时序（原图两路均印 PWM 2） |
| [pdf:p5 Sec. III] | Sec. III-B–C/式 (8)–(10) | LTE 估计式 (8)、增广矩阵 $e^{hH}$ 预计算式 (9)–(10) 与嵌套循环 |
| [pdf:p6 Fig. 3] | **Fig. 3**/**Table I**/式 (11)–(13) | Fig. 3 流程图；Table I（文本层缺失，**必看原图**）乘加复杂度；索引与插值式 |
| [pdf:p7 Fig. 4–6] | **Fig. 4–6**/Sec. IV-A | Fig. 4 二极管插值；Fig. 5 算例 1 拓扑；Fig. 6 CHIL/实物平台照片 |
| [pdf:p8 Table II] | **Fig. 7**/**Table II**/Sec. IV-B | Fig. 7 硬件实测 vs. RTEI 波形；Table II（文本层缺失，**必看原图**含脚注 a） |
| [pdf:p9 Fig. 8–10] | **Fig. 8–10**/Sec. IV-B 续 | Fig. 8 波形（TR-BE $10\ \mu\text{s}$ 失真）；Fig. 9 FB-DAB 拓扑；Fig. 10 故障耗时（4.5×/1.5×） |
| [pdf:p10 Table III] | **Fig. 11–13**/**Table III** | Fig. 11 FB-DAB 放大波形；Fig. 12 杂散拓扑；Fig. 13 刚性波形；Table III（文本层缺失，**必看原图**） |
| [pdf:p11 Table IV] | **Table IV**/**Fig. 14–15**/Sec. IV-C | Table IV（文本层缺失，**必看原图**）离线耗时；Fig. 14–15 二极管拓扑波形；CPU 上限讨论 |
| [pdf:p12 Sec. V] | Sec. IV-C 续/Sec. V/Ref. [1]–[27] | 高频需 FPGA 讨论、结论与 27 篇引文（DHT [13]、$\varphi$-函数 [16]、Padé [17]–[18]、ART5 [25]） |
