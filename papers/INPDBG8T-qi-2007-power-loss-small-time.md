# Study of Power Loss of Small Time-Step VSC Model in RTDS

**作者**：Li Qi, Stephen Woodruff, and Michael Steurer
**出处**：IEEE PES General Meeting（首页页脚版权行 1-4244-1298-6/07/$25.00 ©2007 IEEE）
**年份**：2007
**DOI**：10.1109/pes.2007.386240
**Zotero key**：INPDBG8T
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
在 RTDS 小步长（1.4–2.5 µs）VSC 子网仿真中，电力电子开关会产生与真实损耗缩放规律不同的人为损耗 [pdf:p1 Section I]。FSU CAPS 团队在全电舰船综合电力系统（IPS，含电力推进与直流区域配电系统 DC ZEDS）仿真中发现，开关损耗可达额定功率的 10%–20%，远高于预期 [pdf:p1 Section I]。本文剖析 RTDS 小步长开关模型过高损耗的成因，对比传输线建模（TLM）与 PSIM 仿真结果，并量化开关与接口变压器参数对损耗及总谐波畸变率（THD）的敏感度 [pdf:p1 Abstract] [pdf:p1 Section I]。

### 方法机制
1. **恒定阻抗建模与 TLM 对比**：为在 2 µs 内完成实时仿真并避免矩阵求逆，RTDS 将开关导通态建模为电感 $L$，关断态建模为串联 $R$-$C$ 支路 [pdf:p1 Section I] [pdf:p2 Section II]。与 TLM（导通态为电感、关断态为纯电容，另串独立小电阻表征通态损耗并阻尼梯形法振荡）不同，RTDS 将关断态电阻 $R$ 纳入恒定系统矩阵，由用户设定的开关电压 $V$、开关电流 $I$ 与阻尼因子 $\delta$ 直接决定 [pdf:p2 Section II]。
2. **一阶解析损耗模型**：基于单开关无缓冲阻性 DC-DC 回路（Fig. 1），按一阶串联 RL/RC 暂态推导开通损耗 $P_{on}$、关断损耗 $P_{off}$ 及导通态损耗 $P_{ON}$ 解析式 [pdf:p2 Section II]。式 (1)–(3) 表明 $L$、$C$ 正比于步长 $\Delta T$ 而 $R$ 与 $\Delta T$ 无关；减小 $\Delta T$ 或在数值稳定范围内减小 $R$ 可缩短暂态时间常数并显著降损 [pdf:p2 Section II] [pdf:p3 Section II]。
3. **RTDS 与 PSIM 双基准对比**：在 Buck 变换器（Fig. 3）中对比 RTDS 与两种 PSIM 模型——理想开关模型 `PSIM (Ideal)` 与按 RTDS 开关结构搭建的 RLC 等效模型 `PSIM (Circuit)` [pdf:p3 Section III]。时域二阶 RLC 暂态及 1–2.5 kHz FFT 频谱表明，RTDS 定点运算误差导致更高噪声底，同时反映更高开关损耗 [pdf:p4 Section III]。
4. **单参数敏感度分析**：在纯小步长 Buck 回路（Fig. 3）及主网（50 µs）经接口变压器联接小步长推进电机驱动系统（Fig. 8）中，独立扫描开关参数（$V$、$I$、$\delta$）与接口变压器参数（漏抗、绕组电阻） [pdf:p5 Section IV] [pdf:p6 Section IV]。漏抗过小时，RTDS 端口补偿电导增大导致大电流流过，使主要损耗由电机驱动转移至接口变压器 [pdf:p6 Section IV-A]。

### 精确边界条件
- **已验证范围**：单开关阻性 DC-DC 回路解析与 RTDS 验证 [pdf:p2 Section II] [pdf:p3 Section II]；Buck 变换器 RTDS/PSIM 对比及损耗与 THD 敏感度 [pdf:p3 Section III] [pdf:p4 Section III] [pdf:p5 Section IV-A] [pdf:p6 Section IV-B]；60 Hz 理想电源—接口变压器—六开关有源整流/逆变 PWM 驱动—36.5 MVA/4.16 kV 感应推进电机（负载转矩 0.81 pu，频率 30 Hz）联合仿真 [pdf:p5 Section IV] [pdf:p6 Section IV-A]。
- **显式前置条件**：RTDS 小步长信号经固定刷新率 1 MHz 的高速 D/A 卡送至 2 MHz 采样率的 NI 采集系统测得 [pdf:p2 Section II] [pdf:p3 Section II]；因小步长触发脉冲不可测，PSIM 与 RTDS 波形时间轴未对齐 [pdf:p3 Section III]；Buck 回路中开关与二极管同步改参，推进电机系统中开关与变压器参数独立扫描，变压器绕组电阻有效上限为 0.15 pu [pdf:p5 Section IV-A] [pdf:p6 Section IV-A]；RTDS 框架下无法完全消除关断电阻，仅可在数值稳定限度内取小 [pdf:p3 Section II]。
- **本文未涵盖或未报告**：未报告 RTDS 硬件板卡型号、处理器数量及推进电机算例的具体小步长值（仅 Fig. 1 给出 1.47 µs，Buck 示例称 1.5 µs） [pdf:p2 Section II] [pdf:p3 Section III] [pdf:p5 Section IV]；未报告推进电机驱动器 PWM 开关频率及直流母线参数 [pdf:p5 Section IV]；利用模型参数反演真实换流器损耗仅列为未来工作 [pdf:p7 Section V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **RTDS 小步长开关等效参数（导通电感 $L$、关断电容 $C$ 与关断电阻 $R$）** [pdf:p2 Eq. (1)–(3)]：
   $$L = \frac{\sqrt{2}}{2}\Delta T\left(\sqrt{\delta^2 + 1} + \delta\right)\frac{V}{I}, \quad C = \frac{1}{2\sqrt{2}}\frac{\Delta T\left(\sqrt{\delta^2 + 1} + \delta\right)}{V/I}, \quad R = \frac{2L}{\Delta T} - \frac{\Delta T}{2C} = 2\sqrt{2}\delta\frac{V}{I}$$
2. **TLM 开关阻抗与 $L$-$C$ 约束关系** [pdf:p2 Eq. (4)–(5)]：
   $$Z_L = \frac{\Delta T}{2L}, \quad Z_C = \frac{2C}{\Delta T}, \quad LC = \frac{\Delta T^2}{4}$$
   注：原稿 Eq. (4) 记作 $Z_L$、$Z_C$ 而表达式为导纳量纲形式，此处按原稿符号忠实照录 [pdf:p2 Eq. (4)]。
3. **单开关阻性 DC-DC 回路暂态电压电流及损耗解析式** [pdf:p2 Eq. (6)–(10)]：
   $$v_{on} = -V e^{-t/t_{on}}, \quad i_{on} = -I + I e^{-t/t_{on}}; \qquad v_{off} = -V + V e^{-t/t_{off}}, \quad i_{off} = -I e^{-t/t_{off}}$$
   $$P_{on} = f_s V I t_{on}\left(0.5 - e^{-t/t_{on}} + 0.5 e^{-2t/t_{on}}\right), \quad P_{off} = f_s V I t_{off}\left(0.5 - e^{-t/t_{off}} + 0.5 e^{-2t/t_{off}}\right)$$
   $$P_{ON} = f_s V e^{-t/t_{on}} I \left(1/f_s - t_{on}\right), \quad t_{on} = \frac{L}{R_L}, \quad t_{off} = (R + R_L)C$$
   原稿印刷注记：Eq. (7) 左侧原稿误印为 $v_{on}, i_{on}$（右端时间常数为 $t_{off}$ 且对应关断暂态及 Eq. (9) 中的 $v_{off}, i_{off}$）；Eq. (8)–(9) 中间项原稿写作 $f_s v_{on} i_{on}$ 与 $f_s v_{off} i_{off}$（省去积分符号） [pdf:p2 Eq. (7)–(9)]。
4. **总谐波畸变率（THD）定义** [pdf:p6 Eq. (11)]：
   $$\%THD_y = \sqrt{\sum_{k \neq 1}^{K}\left(\frac{y_k}{y_1}\right)^2} \times 100$$
   注：原稿 p006 像素中 Eq. (11) 的求和号与分式、平方号排版重叠，文本层丢失根号与平方，已按原图视觉核对还原 [pdf:p6 Eq. (11)]。

### 实验与仿真配置
- **测量与计算**：经 RTDS 高速 D/A 卡（1 MHz）至 NI 采集系统（2 MHz）测波形；敏感度损耗百分比由 RTDS 内置功率函数除以电源输入总功率得出 [pdf:p3 Section II] [pdf:p5 Section IV-A] [pdf:p6 Section IV-A]。
- **PSIM 模型**：`PSIM (Ideal)` 用理想开关与 RTDS 同等步长（示例 1.5 µs）；`PSIM (Circuit)` 用更小步长（示例 0.1 µs）以理想开关切换 $L$ 与串联 $RC$ 复现 RTDS 模型 [pdf:p3 Section III]。
- **推进电机（Table 1）**：$V_{LL}=4.16\text{ kV}$，$S=36.5\text{ MVA}$，$H=5\text{ s}$，$X_M=1.584\text{ pu}$，$R_1=0.0086\text{ pu}$，$X_1=0.0716\text{ pu}$，$R_2=0.009\text{ pu}$，$X_2=0.0486\text{ pu}$ [pdf:p5 Table 1]。

### 核心量化表

| 算例 / 场景 | 标称参数与步长条件 | 关键量化指标 / 变化规律 | 证据出处 |
| :--- | :--- | :--- | :--- |
| 单开关阻性 DC-DC（解析 vs RTDS） | $V_{DC}=1\text{ kV}$，$I=1\text{ kA}$，$R_L=1\ \Omega$，$\delta=0.9$，$\Delta T=1.47\text{ }\mu\text{s}$，$f_s=1\text{ kHz}$，占空比 50%；稳态判据 $7t_{on}/7t_{off}$ | $L=2.33\text{ }\mu\text{H}$，$R=2.55\ \Omega$，$C=1.17\text{ }\mu\text{F}$；解析暂态损耗 $3.11\text{ kW}$，通态 $0.45\text{ kW}$，总估 $3.55\text{ kW}$（原稿四舍五入值）；RTDS 实算 $3.45\text{ kW}$ | [pdf:p2 Section II] [pdf:p3 Section II] |
| 单开关 DC-DC（步长缩减 10 倍） | $\Delta T$ 降至 $0.147\text{ }\mu\text{s}$ | $L$、$C$ 与开关暂态损耗均降为 $1/10$（暂态 $0.31\text{ kW}$），$R$ 不变；总损耗降 $78.5\%$ 至 $0.77\text{ kW}$ | [pdf:p2 Section II] [pdf:p3 Section II] |
| 单开关 DC-DC（TLM 去关断电阻） | $\Delta T=1.47\text{ }\mu\text{s}$，$L=2.33\text{ }\mu\text{H}$，按 Eq. (5) 取纯电容 | $C$ 由 $1.17\text{ }\mu\text{F}$ 降至 $0.23\text{ }\mu\text{F}$（$-80\%$）；关断暂态损耗随之降 $80\%$ | [pdf:p3 Section II] |
| Buck 损耗敏感度（Fig. 3/9） | $V_{DC}=2\text{ kV}$，$R=1\ \Omega$，$L=0.1\text{ H}$，$f_s=1\text{ kHz}$；标称 $V=2\text{ kV}$，$I=1\text{ kA}$，$\delta=0.9$（典型 $\delta\in[0.85,1.33]$） | 损耗随 $\delta$ 增大而上升；随 $V$ 或 $I$ 呈谷形，偏离标称 $V/I=2.0$ 时损耗均增大 | [pdf:p3 Section III] [pdf:p4 Section III] [pdf:p5 Section IV-A] |
| Buck 谐波敏感度（Fig. 12） | 扫描 $V\in(0,6]\text{ kV}$、$I\in(0,3]\text{ kA}$、$\delta\in[0.85,1.35]$ | 开关电压 1 kHz 分量变化约 $5\%$；THD 随 $V/I$ 增大而上升，随 $\delta$ 变化在 $1\%$ 内 | [pdf:p6 Section IV-B] [pdf:p7 Fig. 12] |
| 推进电机系统（Fig. 8/10/11） | 主网 50 µs；标称 $V=4.3\text{ kV}$，$I=5\text{ kA}$，$\delta=0.9$；变压器漏抗 $0.125\text{ pu}$、电阻 $0.04\text{ pu}$（上限 $0.15\text{ pu}$） | 标称值附近电机驱动损耗最小且为主项；绕组电阻增大或漏抗减小时，主损耗转移至接口变压器 | [pdf:p5 Section IV] [pdf:p6 Section IV-A] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 物理页 | 主要图表 / 公式资产 | 展示内容与关键事实 | 建议直看原页场景 |
| :--- | :--- | :--- | :--- |
| [pdf:p1] | 题头、Abstract、Section I | 题名、FSU CAPS 作者与 2007 版权行、RTDS 主网 50 µs / 小步长 1.4–2.5 µs 及 IPS 10%–20% 开关损耗动机 | 核对真实身份、资助编号与 IPS 背景原文 |
| [pdf:p2] | Eq. (1)–(10)、Fig. 1 | RTDS 恒定阻抗与 TLM 公式、单开关 DC-DC 回路（Fig. 1）及一阶 RL/RC 损耗解析与算例 | **必看原图**：文本层公式散架，且 Eq. (7) 存在下标误印 |
| [pdf:p3] | Fig. 2、Fig. 3、Section III | Fig. 1 回路 RTDS 波形（Fig. 2，标 $V_{GTO}/I_{GTO}$）、步长/电阻降损量化、Buck 拓扑（Fig. 3）与 PSIM 双模型 | 核对 Fig. 2 波形、Buck 电路与 PSIM 对比口径 |
| [pdf:p4] | Fig. 4–7 | 三组二极管波形（Fig. 4）、1–2.5 kHz 频谱对数图（Fig. 5）及开关开通/关断细节对比（Fig. 6–7） | 对比 RTDS 噪声底、偶次谐波与二阶 RLC 过冲 |
| [pdf:p5] | Section IV、Fig. 8、Table 1、Fig. 9 | 主网-接口变压器-推进电机框图（Fig. 8）、电机参数（Table 1）与 Buck 损耗敏感度曲线（Fig. 9） | 查阅电机参数与 Buck 损耗谷形曲线 |
| [pdf:p6] | Fig. 10–11、Eq. (11) | 推进电机系统对开关（Fig. 10）与变压器参数（Fig. 11）敏感度、补偿电导损耗转移机理与 Eq. (11) | **必看原图**：查损耗转移曲线及 Eq. (11) 符号重叠排版 |
| [pdf:p7] | Fig. 12(a)–(b)、Section V–VIII | Buck 电压 1 kHz 分量（Fig. 12(a)，纵轴误标 `THD (%)`）与 THD 曲线（Fig. 12(b)）、结论与 11 篇文献 | 核对 Fig. 12(a) 纵轴误标、THD 趋势与参考文献 |
