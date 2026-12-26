# Passivity-Based Design of a Fractional-Order Virtual Capacitor for Active Damping of Multiparalleled Grid-Connected Current-Source Inverters

**作者**：M. Ali Azghandi, S. Masoud Barakati, and Amirnaser Yazdani
**出处**：IEEE Transactions on Power Electronics, Vol. 37, No. 7, pp. 7809–7818
**年份**：2022
**DOI**：10.1109/tpel.2022.3148242
**Zotero key**：48CPC5RW
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
低开关频率并网电流源逆变器（CSI）的 CL 滤波器阻尼不足，易引发低次谐波谐振 [pdf:p1 Sec. I]。多台 CSI 并联接入弱电网时，台间耦合使等效电网阻抗放大 $N$ 倍，激发三类谐振模态（自电流内部谐振、他机电流并联谐振、电网电压串联谐振）；数字控制延迟（$1.5 T_s$）又使传统虚拟电阻出现负阻尼并缩窄有效阻尼频段 [pdf:p1 Sec. I] [pdf:p3–p5 Sec. III–IV]。

### 方法机制
1. **多机 Norton 等效建模**：在同步 $dq$ 坐标系下建立单机状态空间与交流电流 PI 环模型，构建 $N$ 台并联 CSI 的 Norton 等效电路，推导单机入网电流 $i_{s1}$ 与总入网电流 $i_s$ 传递函数，揭示固定高频自然频率 $\omega_{n,h}$ 与随 $N$ 下移的低频自然频率 $\omega_{n,l}$ [pdf:p2–p4 Sec. II–III]。
2. **分数阶虚拟电容（FOVC）**：仅采样滤波电容电压 $v_s$，经分数阶微分控制器 $C_v s^\mu$ 负反馈至 PWM 电流参考通道，在滤波电容两端等效并联无损虚拟导纳 $Y_v(s) = C_v e^{-1.5 T_s s} s^\mu$，无需附加传感器 [pdf:p2 Sec. I] [pdf:p5 Sec. IV]。
3. **计及延迟的无源性整定**：以串联阻抗 $Z_s(s)$ 与并联导纳 $Y_p(s) = s C_f + Y_v(s)$ 构成阻抗环路；要求 $\Re[Y_v(j\omega)] > 0$ 得临界频率 $\omega_v = \omega_s (1 + \mu) / 6$（由纯比例 $\mu = 0$ 的 $\omega_s / 6$ 拓宽至 $\mu = 1$ 上限 $\omega_s / 3$）。在最坏条件 $R_{\mathrm{ac}} = 0$ 下，按期望 $\omega_n^*$ 与 $\zeta^*$ 解析求取 $\mu$ 与 $C_v$ [pdf:p5–p6 Sec. IV-A]。
4. **有理近似与数字实现**：用改进 Oustaloup 递归滤波器（阶次 $2n+1$，频段 $\omega_b < \omega < \omega_h$）近似 $s^\mu$；三阶近似即可获得满意阻尼，并在 TMS320F2812 DSP 上实现 [pdf:p6–p8 Sec. IV-B–V]。

### 精确边界条件
- **已验证范围**：MATLAB 与 Simulink 仿真（380 V、50 Hz、2500 Hz 开关频率、$T_s = 200\ \mu\text{s}$）验证单机 200 A 至 250 A 阶跃、10 机并联分步投阻尼及 2 机二/三阶 FOVC 对比 [pdf:p6–p8 Sec. V-A]；硬件实验在 190 V 弱电网模拟下测单机样机，$L_{\mathrm{ac}} = 1.25\text{ mH}$（$L_f + L_g$）与 $3.5\text{ mH}$（等效 $L_f + 10 L_g$，谐振由约 11 次降至约 7 次）[pdf:p7–p9 Sec. V-B]。
- **显式前置条件**：三相平衡系统；直流侧维持恒流（仿真用理想恒流源，实验用恒流模式直流电源）；多机解析式 Eq. (25)–(33) 假设 $N$ 台 CSI 参数完全一致；整定式 Eq. (40)–(41) 基于 $R_{\mathrm{ac}} = 0$ 且满足 $\omega_{n,h} < \omega_s(1+\mu)/6$；电容电压采用同步采样以抑制混叠与开关噪声 [pdf:p2 Sec. I–II] [pdf:p4–p8 Sec. III–V]。
- **本文未涵盖或未报告**：实验仅测单机缩比样机并靠增大 $L_{\mathrm{ac}}$ 等效 10 机低频谐振下移，未搭建物理多机并联硬件 [pdf:p8 Sec. V-B]；未报告 PI 比例增益 $K_p$、Oustaloup 频段 $(\omega_b, \omega_h)$、离散化方法、设计目标 $(\omega_n^*, \zeta^*)$ 具体取值、样机功率与器件型号、直流侧动态耦合、DSP 计算耗时、THD 及实测谐波数值表 [pdf:p6–p9 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **数字控制延迟与单机无延迟闭环稳定条件** [pdf:p3 Eq. (7), (11)]：
  $$G_d(s) = e^{-1.5 T_s s}, \qquad K_i < \frac{R_{\mathrm{ac}}}{L_{\mathrm{ac}}}(1 + K_p)$$
  其中 $T_s$ 为采样周期，$R_{\mathrm{ac}} = R_f + R_g$，$L_{\mathrm{ac}} = L_f + L_g$，$K_p$、$K_i$ 为交流电流 PI 控制器比例与积分增益。
- **同参数 $N$ 台并联 CSI 的双自然频率** [pdf:p4 Eq. (25)–(26)]：
  $$\omega_{n,h} = \frac{1}{\sqrt{L_f C_f}}, \qquad \omega_{n,l} = \frac{1}{\sqrt{(L_f + N L_g) C_f}}$$
  注记：原文 Eq. (28)–(29) 中多机总电流传递函数分母印作 $s^2(L_f + N L_g)C_f + (R_f + N R_g)C_f + 1$，一次项缺少算子 $s$（对照单机 Eq. (12)–(13) 为 $s R_{\mathrm{ac}} C_f$）[pdf:p3 Eq. (12)–(13)] [pdf:p4 Eq. (28)–(29)]。
- **FOVC 等效虚拟导纳与无源阻尼临界频率约束** [pdf:p5 Eq. (30), (34)–(37)]：
  $$Y_v(s) = C_v e^{-1.5 T_s s} s^\mu, \qquad \frac{\omega_v}{\omega_s} = \frac{1}{6}(1 + \mu), \qquad \omega_{n,h} = \sqrt{1 + \frac{N L_g}{L_f}}\,\omega_{n,l} < \frac{\omega_s}{6}(1 + \mu)$$
- **无源性解析整定公式（$R_{\mathrm{ac}} = 0$）** [pdf:p6 Eq. (40)–(41)]：
  $$\mu = \frac{2}{\pi}\left[\tan^{-1}\!\left(\frac{1 - (L_f + N L_g)C_f \omega_n^{*2}}{2\zeta^*}\right) + 1.5 T_s \omega_n^*\right]$$
  $$C_v = \frac{\sqrt{\left(1 - (L_f + N L_g)C_f \omega_n^{*2}\right)^2 + 4\zeta^{*2}}}{(L_f + N L_g)\,\omega_n^{*(1+\mu)}}$$
- **改进 Oustaloup 分数阶微分有理近似** [pdf:p6 Eq. (42)–(44)]：
  $$s^\mu \approx \left(\frac{\omega_h}{\omega_b}\right)^{-\mu/2} \prod_{k=-n}^{n} \frac{\omega_k}{\omega'_k} \prod_{k=-n}^{n} \frac{s + \omega'_k}{s + \omega_k}$$
  其中 $\omega_k = \omega_b (\omega_h / \omega_b)^{[k + n + 0.5(1+\mu)] / (2n+1)}$，$\omega'_k = \omega_b (\omega_h / \omega_b)^{[k + n + 0.5(1-\mu)] / (2n+1)}$。

### 系统与实验配置（Table I 核验自页图）[pdf:p7 Table I]
注记：源 PDF 文本层缺失 Table I–IV 表体数字，下述数值均直接核验自页图 [pdf:p7] [pdf:p8]。

| 参数 | 仿真 | 实验 | 参数 | 仿真 | 实验 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $V_g$（电网电压） | 380 V | 190 V | $f$（电网频率） | 50 Hz | 50 Hz |
| $L_g,\ R_g$（网侧） | 0.25 mH，0.01 Ω | 0.25 mH，0.01 Ω | $C_f,\ L_f,\ R_f$ | 60 μF，1 mH，0.25 Ω | 60 μF，1 mH，0.25 Ω |
| $f_{\mathrm{sw}},\ T_s$ | 2500 Hz，200 μs | 2500 Hz，200 μs | $K_i$（PI 积分增益） | 500 | 500 |
| $C_v$（伪电容） | $10^{-4}$ | $10^{-4}$ | $\mu$（微分阶次） | 0.38 | 0.38 |

- 实验平台：电网模拟器、直流恒流电源、CSI 样机、CL 滤波器、电压与电流传感器、TMS320F2812 DSP 控制板、计算机与示波器 [pdf:p6 Sec. V] [pdf:p7 Fig. 11]。

### 核心量化结果（仿真低次电流谐波幅值，核验自 Table II–IV 页图）

| 工况与对象 | 阻尼配置 | 5th | 7th | 11th | 13th | 17th | 19th | 证据 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 单机 $i_s$ | 无阻尼 | 1% | 2% | 40% | 4% | 1% | 0.5% | [pdf:p7 Table II] |
| 单机 $i_s$ | 所提 FOVC | 0.3% | 0.4% | 1% | 0.5% | 0.4% | 0.2% | [pdf:p7 Table II] |
| 10 机 $i_{s1}$ | 无阻尼 | 2% | 5% | 3% | 30% | 2% | 1% | [pdf:p8 Table III] |
| 10 机 $i_{s1}$ | 仅 CSI-1 投 | 1% | 3% | 2% | 10% | 1.5% | 0.5% | [pdf:p8 Table III] |
| 10 机 $i_{s1}$ | 10 机全投 | 0.5% | 2% | 1% | 1.5% | 1% | 0.5% | [pdf:p8 Table III] |
| 10 机 $i_s$ | 无阻尼 | 1% | 25% | 1% | 3% | 2% | 1% | [pdf:p8 Table III] |
| 10 机 $i_s$ | 仅 CSI-1 投 | 0.5% | 3% | 0.5% | 1% | 0.5% | 0.5% | [pdf:p8 Table III] |
| 10 机 $i_s$ | 10 机全投 | 0.5% | 1.5% | 0.2% | 1% | 0.5% | 0.2% | [pdf:p8 Table III] |
| 2 机 $i_s$（CSI-1） | 二阶 FOVC | 0.5% | 2% | 10% | 3% | 1% | 0.5% | [pdf:p8 Table IV] |
| 2 机 $i_s$（CSI-1） | 三阶 FOVC | 0.3% | 0.5% | 4% | 1% | 0.4% | 0.2% | [pdf:p8 Table IV] |
| 2 机 $i_s$（2 机） | 二阶 FOVC | 0.4% | 1% | 6% | 2% | 1% | 0.5% | [pdf:p8 Table IV] |
| 2 机 $i_s$（2 机） | 三阶 FOVC | 0.2% | 0.3% | 2% | 0.5% | 0.4% | 0.2% | [pdf:p8 Table IV] |

- 实验核验：$L_{\mathrm{ac}} = 1.25\text{ mH}$ 与 $3.5\text{ mH}$ 下投入 FOVC 后，实测并网电流由谐振畸变恢复正弦（每格 10 ms、每格 1 A），FFT 频谱（每格 250 Hz、每格 0.3 A）低次谐振峰显著压低；原文未列实测谐波数值表 [pdf:p8 Fig. 15–16] [pdf:p9 Fig. 17]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 章节与核心资产 | 展示内容摘要 | 建议直看场景 |
| :--- | :--- | :--- | :--- |
| 1 | 标题、摘要、Sec. I | 论文元数据、CSI 低开关频率 CL 谐振背景、现有有源阻尼与多机并联研究缺口 [pdf:p1] | 核对出处、收稿日期与引言文献脉络 |
| 2 | Sec. I 续、Sec. II、Fig. 1、Eq. (1)–(6) | 三相并网 CSI 主电路（含 $L_{dc}$、6 管串联二极管桥、CL 滤波器与电网阻抗）及 $dq$ 状态空间方程 [pdf:p2] | 核对主拓扑变量定义与双环带宽解耦原则 |
| 3 | Sec. II 续、Sec. III、Fig. 2、Eq. (7)–(21) | 交流电流 $dq$ 解耦 PI 控制框图、延迟模型、Routh 稳定判据、单机传递函数及多机 Norton 单支路式 [pdf:p3] | 核对控制框图信号流向、解耦项与 Eq. (10)–(18) |
| 4 | Sec. III 续、Fig. 3–4、Eq. (22)–(29) | $N$ 机并联电路与 Norton 等效模型；1、2、10 机下 $G_{1,1}$、$G_{2,1}$、$G_{v,1}$ 伯德图及双自然频率公式 [pdf:p4] | 核对三类谐振模态曲线与 Eq. (28)–(29) 漏印 $s$ 处 |
| 5 | Sec. IV、Sec. IV-A、Fig. 5–7、Eq. (30)–(37) | 含 FOVC 的电流控制框图、等效电路与延迟框图、阻抗稳定性框图及无源临界频率推导 [pdf:p5] | 核对 FOVC 反馈接入点与延迟相位补偿推导 |
| 6 | Sec. IV-A 续、Sec. IV-B、Sec. V、Fig. 8–9、Eq. (38)–(44) | $\mu$ 与 $C_v$ 解析整定式、改进 Oustaloup 近似、RC 梯形等效电路、单机无阻尼与二/三阶 FOVC 伯德图 [pdf:p6] | 复现参数整定公式与对比二/三阶频域衰减 |
| 7 | Sec. V-A、Fig. 10–12、Table I–II | 10 机并联分步投 FOVC 伯德图、硬件实验台照片、系统参数表 Table I、单机仿真波形与谐波表 Table II [pdf:p7] | 必看原图核对 Table I–II（文本层空白）与样机照片 |
| 8 | Sec. V-A 续、Sec. V-B、Fig. 13–16、Table III–IV | 10 机仿真波形与 Table III、2 机二/三阶对比波形与 Table IV、两种 $L_{\mathrm{ac}}$ 下实测并网电流波形 [pdf:p8] | 必看原图核对 Table III–IV（文本层空白）与实测波形 |
| 9 | Sec. V-B 续、Sec. VI、Fig. 17、Ref. [1]–[15] | 两种 $L_{\mathrm{ac}}$ 下无/有 FOVC 的实测电流 FFT 频谱对比、全文结论与前 15 条参考文献 [pdf:p9] | 核对实测谐波抑制频谱与作者结论口径 |
| 10 | Ref. [16]–[25]、作者简介 | 后 10 条参考文献及三位作者学术履历 [pdf:p10] | 追查无源性与分数阶控制关键引文 |
