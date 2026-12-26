# Determination of Optimal Shift Frequency for Shifted Frequency-Based Simulation

**作者**：Shilin Gao, Ying Chen, Yankan Song, Yue Xia, and Zhendong Tan
**出处**：IEEE Transactions on Power Systems, Vol. 36, No. 5, pp. 4824–4827, September 2021（Letter）
**年份**：2021
**DOI**：10.1109/tpwrs.2021.3076829
**Zotero key**：G4HJD7JE
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
EMTP 仿真交流电力系统需数十微秒级小步长，计算效率低；移频仿真（SF-based simulation）通过频谱平移消除交流载波，在稳态和低频/次同步振荡下可采用大步长 [pdf:p1 Sec. I]。但现有移频仿真均固定取工频 50/60 Hz 作为移频频率，在含谐波或振荡等多频率分量场景下仍存在较大误差 [pdf:p1 Sec. I]。本文定量分析移频仿真误差机理，证明最优移频频率（OSF）存在性并给出计算方法与步长无关性结论 [pdf:p1 Abstract, Sec. I]。

### 方法机制
1. **移频建模与离散**：实信号 $x(t)$ 经希尔伯特变换构造解析信号 $x_{\mathrm{s}}(t)$，乘以 $e^{-\mathrm{j}\omega_{\mathrm{s}} t}$ 得解析包络 $x_{\mathrm{e}}(t)$；元件动态方程转入移频域后用梯形法离散，再乘回 $e^{\mathrm{j}\omega_{\mathrm{s}} t}$ 得离散解析信号递推式 $x_{\mathrm{st}}(t)$ [pdf:p1–p2 Eq. (1)–(5)]。
2. **LTI 误差建模与简化**：针对一阶积分型 LTI 系统 $\mathrm{d}o/\mathrm{d}t = K_{\mathrm{I}} u(t)$，基于叠加原理先求单频余弦输入的移频解析解与 2-范数误差平方 $\varepsilon_{\mathrm{sqn}}$ [pdf:p2 Eq. (6)–(15)]。在 $\pi|f-f_{\mathrm{s}}|\Delta t \ll 1$ 下对 $\tan(\pi(f-f_{\mathrm{s}})\Delta t)$ 做三阶泰勒展开得一般近似式 [pdf:p2 Eq. (16)–(18)]；窄带场景再结合 $|f-f_{\mathrm{s}}|<f$ 略去分母三次项，得 $m$ 分量窄带误差表达式 [pdf:p2 Eq. (19)–(20)]。
3. **窄带 OSF 唯一性与求解**：窄带 $\varepsilon_{\mathrm{sqn}}(f_{\mathrm{s}})$ 的二阶导数恒正（因 $c_i>0$），一阶导数单调递增且在 $[f_1, f_m]$ 端点异号，故唯一极小值点 $f_{\mathrm{s}}^*$ 必在 $[f_1, f_m]$ 内 [pdf:p2–p3 Eq. (21)–(23)]。双频输入有五次方根闭式解，多频输入用牛顿法求解五次方程 $\varepsilon'_{\mathrm{sqn}}(f_{\mathrm{s}})=0$ [pdf:p3 Eq. (24), Sec. III-B1]。
4. **步长无关性与宽带扩展**：当 $T_{\mathrm{s}} \gg \Delta t$（$n \gg 0$）时 $c_i \approx A_i^2 n/2$，各分量系数的 $\Delta t$ 缩放因子相同而在一阶条件中消去，故 OSF 与步长 $\Delta t$ 无关；给定误差容限时可反向由 Eq. (20) 选最大有利步长 [pdf:p3 Eq. (25)–(26)]。宽带（如谐波）场景保留分母三次项直接最小化 $\varepsilon_{\mathrm{sqn}}$，步长同样不影响 OSF [pdf:p3 Eq. (27)–(28)]。该方法对频率分量个数和频率值无限制，可嵌入频率自适应暂态仿真与 MATE 框架 [pdf:p3 Sec. III-D]。

### 精确边界条件
- **已验证范围**：一阶积分型 LTI 系统与梯形法理论推导；3 机 PMSG 并网风电场（50 Hz，次同步振荡）线 1-2 A 相电流（18.4、50、81.6 Hz）在 $\Delta t=0.2\text{ ms}$ 下的扫频与波形验证，以及 $\Delta t \in \{0.02, 0.05, 0.1, 0.2, 0.4\}\text{ ms}$ 五组步长 OSF 恒定性验证 [pdf:p2–p4 Sec. II–IV]。
- **显式前置条件**：平稳多频叠加输入与 LTI 线性叠加假设；$\pi|f-f_{\mathrm{s}}|\Delta t \ll 1$（窄带另需 $|f-f_{\mathrm{s}}|<f$）；步长无关性依赖 $T_{\mathrm{s}}\gg\Delta t$；推导基于梯形法，换用欧拉法等其他积分法时误差式与 OSF 均改变 [pdf:p2–p3 Sec. II-B, III-A/B2]。
- **本文未涵盖或未报告**：无宽带/高次谐波数值算例，无嵌入频率自适应仿真或 MATE 的联合验证；未报告在线提取 $f_i, A_i$ 的算法、计算耗时、加速比及仿真软件/硬件平台；未分析非线性元件或暂态突变时动态切换 $f_{\mathrm{s}}$ 的过渡误差；Sec. IV-C 五组步长仅给文字结论，未单列各步长误差数据 [pdf:p3–p4 Sec. III–IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **移频域动态方程** [pdf:p1 Eq. (1), (3)]：$x_{\mathrm{e}}(t)=x_{\mathrm{s}}(t)e^{-\mathrm{j}\omega_{\mathrm{s}}t}$，$\mathrm{d}x_{\mathrm{e}}/\mathrm{d}t=F(x_{\mathrm{e}},t)-\mathrm{j}\omega_{\mathrm{s}}x_{\mathrm{e}}$（$\omega_{\mathrm{s}}=2\pi f_{\mathrm{s}}$），梯形法离散后乘 $e^{\mathrm{j}\omega_{\mathrm{s}}t}$ 得 $x_{\mathrm{st}}(t)$ [pdf:p2 Eq. (5)]。
- **LTI 单频精确 2-范数误差平方** [pdf:p2 Eq. (14)–(15)]：
  $$\varepsilon_{\mathrm{sqn}}=c\left(\frac{K_{\mathrm{I}}}{2\pi f}\frac{\pi(f_{\mathrm{s}}-f)\Delta t+\tan(\pi(f-f_{\mathrm{s}})\Delta t)}{\pi f_{\mathrm{s}}\Delta t+\tan(\pi(f-f_{\mathrm{s}})\Delta t)}\right)^2,\quad c=\sum_{k=0}^{n}A^2\frac{1-\cos(4\pi fk\Delta t)}{2},\ n=\frac{T_{\mathrm{s}}}{\Delta t}$$
- **窄带 $m$ 分量误差与五次方程条件** [pdf:p2–p3 Eq. (20), (25)–(26)]：
  $$\varepsilon_{\mathrm{sqn}}=K_{\mathrm{I}}^2\frac{\pi^2\Delta t^4}{36}\sum_{i=1}^{m}c_i\frac{(f_i-f_{\mathrm{s}})^6}{f_i^4},\quad \sum_{i=1}^{m}c_i\frac{(f_i-f_{\mathrm{s}})^5}{f_i^4}=0,\quad c_i\approx\frac{A_i^2 n}{2}$$
- **双频闭式 OSF** [pdf:p3 Eq. (24)]：$f_{\mathrm{s}}^*=\frac{\sqrt[5]{c_1 f_2^4}\,f_1+\sqrt[5]{c_2 f_1^4}\,f_2}{\sqrt[5]{c_1 f_2^4}+\sqrt[5]{c_2 f_1^4}}$。
- **宽带 $m$ 分量误差与优化** [pdf:p3 Eq. (27)–(28)]：
  $$\varepsilon_{\mathrm{sqn}}=\sum_{i=1}^{m}c_i\frac{\pi^2 K_{\mathrm{I}}^2}{36}\left(\frac{(\pi(f_i-f_{\mathrm{s}})\Delta t)^3}{\pi f_i^2\Delta t+\frac{1}{3}f_i(\pi(f_i-f_{\mathrm{s}})\Delta t)^3}\right)^2,\quad \min_{f_{\mathrm{s}}}\varepsilon_{\mathrm{sqn}}$$
  （注：按 Eq. (18) 系数化简平方应为 $K_{\mathrm{I}}^2/(36\pi^2)$，原稿 Eq. (27) 印作 $\pi^2 K_{\mathrm{I}}^2/36$，为常数缩放因子。）

### 实验配置与核心量化表
测试系统为 3 台 PMSG 经背靠背变流器、RL 滤波器、三相两绕组变压器及 3 条输电线（1-2、1-4、1-6）汇接母线 1 并入 50 Hz 电网 [pdf:p3 Fig. 1, Sec. IV-A]。参考基准为 $\Delta t=1\ \mu\text{s}$ 的 EMTP 仿真；主对比步长 $\Delta t=0.2\text{ ms}$，步长测试集为 $\{0.02,0.05,0.1,0.2,0.4\}\text{ ms}$ [pdf:p4 Sec. IV-B/C]。总时长 $T_{\mathrm{s}}$ 未单列（Fig. 2(a) 示 1–4 s，Fig. 4(a) 示 3–3.2 s）[pdf:p4 Fig. 2, Fig. 4]。

| 类别 | 参数/指标 | 原文数值 / 详情 | 证据页 |
|---|---|---|---|
| PMSG 主电路 | $C_{\mathrm{dc}}$ / $R_{\mathrm{f}}$ / $L_{\mathrm{f}}$ | $90000\ \mu\text{F}$ / $0.02\ \Omega$ / $0.3\text{ mH}$ | [pdf:p3 Table I] |
| PMSG 额定电压 | $U_{\mathrm{dc}}$ / $U_{\mathrm{n}}$ | $1.1\text{ kV}$ / $0.62\text{ kV}$ | [pdf:p3 Table I] |
| PMSG 控制 PI | PLL $(K_{\mathrm{p}},K_{\mathrm{i}})$ / 电压外环 $(K_{\mathrm{pv}},K_{\mathrm{iv}})$ | $(50,900)$ / $(1,5000)$ | [pdf:p3 Table I] |
| PMSG 电流内环 | d 轴 $(K_{\mathrm{pd}},K_{\mathrm{id}})$ / q 轴 $(K_{\mathrm{pq}},K_{\mathrm{iq}})$ | $(0.5,50)$ / $(0.5,50)$ | [pdf:p3 Table I] |
| 变压器与线路 | 变比与漏抗；线路 $R$ / $L$ | $0.62/35\text{ kV}$，0.066 p.u.；$1.0\ \Omega$ / $0.02\text{ H}$ | [pdf:p3 Sec. IV-A] |
| 线 1-2 频谱分量 | 电感电压频率 / 幅值 | 18.4、50、81.6 Hz；幅值 3.2、23.4、17.5（原文单位印作 A，与 Fig. 2 电压轴单位 V 存在印制差异） | [pdf:p4 Sec. IV-B, Fig. 2] |
| 扫频与理论 OSF | 0.2 ms 扫频 vs. Eq. (23) 计算 | 两者均为 42.1 Hz（相对 1 $\mu$s EMTP 基准） | [pdf:p4 Sec. IV-B, Fig. 3(b)] |
| 时域波形对比 | $f_{\mathrm{s}}\in\{0,18,42,50,82\}\text{ Hz}$ | 42 Hz 曲线最贴近 1 $\mu$s EMTP 基准 | [pdf:p4 Sec. IV-B, Fig. 4] |
| 步长无关性测试 | $\Delta t\in\{0.02,0.05,0.1,0.2,0.4\}\text{ ms}$ | OSF 保持恒定（未单列各步长误差表） | [pdf:p4 Sec. IV-C] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节 / 资产编号 | 展示内容与关键证据 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I–II-A, Eq. (1)–(4) | 题名、5 位作者与 Letter 出处（Vol. 36, No. 5, Sept. 2021）；研究动机及移频域梯形法离散公式 | 核对题录身份、问题提出与移频基础式 |
| [pdf:p2] | Sec. II-A/B, Sec. III-A/B1, Eq. (5)–(23) | 离散解析信号 Eq. (5)；LTI 单频 2-范数误差 Eq. (10)–(15)；泰勒展开前提与窄带简化 Eq. (16)–(20)；凸性与唯一 OSF 证明 Eq. (21)–(23) | 复现 LTI 移频误差推导与近似前提核对 |
| [pdf:p3] | Sec. III-B1/B2/C/D, Sec. IV-A, Eq. (24)–(28), Fig. 1, Table I | 双频闭式 OSF Eq. (24)、步长无关性 Eq. (25)–(26)、宽带优化 Eq. (27)–(28)；3 机 PMSG 风电场图 Fig. 1 与参数表 Table I（注：文本提取层中 Table I 空白、Eq. (24) 缺根号，须看原图） | 核对 Fig. 1 拓扑、Table I 全部 9 项参数及 Eq. (24)/(27) 原式 |
| [pdf:p4] | Sec. IV-A/B/C, Sec. V, Fig. 2–4, Refs [1]–[10] | 线 1-2 次同步振荡波形 Fig. 2；扫频 2-范数误差及 42.1 Hz 谷底放大 Fig. 3；5 组移频波形峰值放大对比 Fig. 4；步长无关性结论与 10 篇参考文献 | 查看 42.1 Hz 谷底与 42 Hz 波形局部放大、核对电感电压幅值单位印制情况 |
