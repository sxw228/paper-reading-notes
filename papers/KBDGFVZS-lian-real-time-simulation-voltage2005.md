# Real-Time Simulation of Voltage Source Converters Based on Time Average Method

**作者**：K. L. Lian, P. W. Lehn
**出处**：IEEE Transactions on Power Systems, Vol. 20, No. 1, pp. 110–118, February 2005
**年份**：2005
**DOI**：10.1109/tpwrs.2004.831254
**Zotero key**：KBDGFVZS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
固定步长实时数字仿真器（RTDTNA）与外部控制器做 HIL 联调时，PWM 脉冲常与步长 Δt 异步；仅步末响应将引起功率流误差、开关抖动、数值振荡及直流偏置 [pdf:p1 Sec. II]。面向数千赫兹大功率 VSC，现有方法各有局限：双插值法（DIM）需回溯时刻并重对齐网格，拖慢速度；插值+外推法（IEM）步末状态 x₂ 含误差且大区间外推失真；后校正法（PCM）在下一步修正脉冲面积 [pdf:p1–p2 Sec. II]。单步多次开关时插值法增延并限次数；步长相对开关周期较大时，DIM 与 PCM 均生低频非特征人工谐波 [pdf:p2 Sec. II-D]、[pdf:p5–p6 Sec. VI-A]。

### 方法机制
1. **单步长时间平均（TAM）**：开关周期 T_sw 平均将带宽限至 f_sw/2 并滤除开关谐波 [pdf:p2–p3 Sec. III]。鉴于实时仿真频率远高于大功率 IGBT 开关频率，本文在单步 Δt 内对开关函数 S(t) 求平均得占空比 D(kΔt)，免去回溯，自然计入单步多开关与窄脉冲且无额外延迟 [pdf:p3 Sec. III]。
2. **交直流解耦与离线导纳**：建 D-STATCOM 三相 VSC 耦合方程 Eq. (2)–(4)；由“小纹波假设”设 V_dc 步内恒定，解耦交直流并按 Dommel 法 [18] 离散，使导纳矩阵不含开关函数从而离线预计算 [pdf:p3–p4 Sec. IV]。
3. **FPGA 积分与延迟补偿**：FPGA #1 的开关函数积分器（SFI，边沿检测 + 16 位计数器）对异步门极计数积分，步末送 DSP #1 求解 [pdf:p4–p5 Sec. V]。无论步内开关几次，TAM 恒增 Δt/2 延迟，与计算及 DAC 延迟合并由控制器按“传感器延迟补偿”抵消 [pdf:p5 Sec. V]、[pdf:p9 Sec. VII]。

### 精确边界条件
- **已验证范围**：60 Hz IEEE D-STATCOM 基准系统 [17] 的 DSP+FPGA HIL 测试，对比实物与 PSCAD；含稳态电流谐波（TAM/PCM/DIM）及 i_tq、V_dc、V_rms 三类阶跃（TAM/PCM）[pdf:p5–p9 Sec. VI]。
- **显式前置条件**：(1) V_dc 满足单步小纹波假设 [pdf:p4 Sec. IV]；(2) 有效频带受 SFI 带宽 f_sim/2.25 限制，高频开关谐波会衰减 [pdf:p6 Sec. VI-A]、[pdf:p9 Sec. VI-D]；(3) 控制器须补偿仿真器总相移以防失稳 [pdf:p5 Sec. V]。
- **本文未涵盖或未报告**：(1) 虽称适用于 CSC 与直流斩波器，仅验证两电平三相 VSC [pdf:p3–p4]；(2) 未列电路元件值、控制器增益及开关频率（均同 [17]）[pdf:p5]；(3) 未报告 IEM 波形、动态 DIM 曲线、实验/PSCAD/TAM 的 THD 及定量误差 [pdf:p5–p9]；(4) 未建模非理想器件、寄生效应与母线不平衡，未报 FPGA 资源与 DSP 耗时细项 [pdf:p4]、[pdf:p9]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **占空比平均（Eq. (1)）**[pdf:p3]：`D(kΔt) = [∫_{(k-1)Δt}^{kΔt} S(t)dt] / [∫_{(k-1)Δt}^{kΔt} 1dt]`。
- **VSC 方程（Eq. (2)–(4)）**[pdf:p3–p4]：交流侧 `di_a/dt = -(R/L)i_a + E_sa/L + [(-2S_a+S_b+S_c)/(3L)]V_dc`（b、c 轮换；R=R_s+R_f，L=L_s+L_f）；直流侧 `dV_dc/dt = (S_a i_a+S_b i_b+S_c i_c)/C_dc - V_dc/(R_dc C_dc)`；联立得 Eq. (4) 后解耦离散。
- **SFI 积分（Eq. (5)–(6)）**[pdf:p5]：`In_S_i = C∫_{kt}^{kt+Δt} S_i dt`（i=a,b,c）；Marker I：`D(4t)=830/2160=0.384`。
- **低通频响（Eq. (7)–(8)）**[pdf:p6]：正弦输入经单步积分衰减因子为 `[2/(ωΔt)]|sin(ωΔt/2)|`，相位项 `ω[t+Δt/2]+φ`，-3 dB 带宽 `f_sim/2.25`。

### 实验与 HIL 配置
- **仿真器侧**：PC #1 + 32 位浮点 C40 DSP #1（Δt=108 μs）+ ALTERA FPGA #1（20 MHz、16 位 SFI、双向总线、DAC 接口）+ D/A（约 10 μs）[pdf:p4 Fig. 7–9]、[pdf:p5 Sec. V]。
- **控制器侧**：PC #2 + 32 位浮点 DSP #2（IEEE D-STATCOM 控制：PLL、V_rms/pf/V_dc 外环与 dq 内环）+ FPGA #2（锯齿波 PWM）+ A/D（回传 V_sab, V_sbc, V_rms, V_dc, i_la/b/c 及 2 ms LPF 后 i_ta/b/c）；双 DSP 异步独立 [pdf:p4 Fig. 7]、[pdf:p6 Fig. 11]。
- **基线**：实物 D-STATCOM、PSCAD（Δt=8 μs）及同平台 HIL 的 PCM、DIM [pdf:p5–p6 Sec. VI-A]。

### 核心量化指标汇总表

| 类别 / 工况 | 设定与对象 | 原文报告数值 / 事实 | 定位 |
|---|---|---|---|
| 典型频率 | RTDTNA / IGBT | 仿真 25–30 kHz；开关 2–4 kHz；带宽较开关周期平均拓宽约 10 倍 | [pdf:p3] |
| SFI 计数 | 20 MHz / 16-bit | Δt=108 μs 满计 2160；Marker I=830（D=0.384）、Marker II=890 | [pdf:p4–p5] |
| 链路延迟 | 4 项分解（60 Hz） | 平均 Δt/2 + 计算 Δt + DAC 保持 Δt/2 + D/A 约 10 μs = 226 μs（4.88°） | [pdf:p5] |
| 频域特性 | Nyquist / 带宽 / 衰减 | 有效谐波至 77 次；带宽 f_sim/2.25=4120 Hz；53/55 次衰减约 25% | [pdf:p5–p6] |
| 稳态（A） | V_dc=230 V, i_tqref=25 A | PCM THD 31.7%、DIM THD 29.8%（显著人工谐波）；TAM 几无人工谐波且贴合 PSCAD/实验（其余 THD 未报告） | [pdf:p5–p7] |
| i_tq 阶跃（B-1） | V_dc=230 V, 0→30 A | TAM 贴合实验，PCM 振荡更明显（超调与调节时间未报告） | [pdf:p6]、[pdf:p8] |
| V_dc 阶跃（B-2） | i_tqref=0 A, 220→240 V | V_dc 超调 8 V 稳于 240 V；i_td 升至 6 A 充电后回落原稳态 | [pdf:p6–p8] |
| V_rms 阶跃（B-3） | V_dc=230 V, 110→112 V | 初始 i_tq=-50 A；V_rms 1 周波内无明显超调至 112 V；i_tq 超调约 7 A 后约 1 周波稳于 -20 A | [pdf:p7–p9] |

### 原稿符号与口径微差注记
- Eq. (1) 积分限 [(k-1)Δt, kΔt]，Eq. (5)–(6) 写 [kt, kt+Δt] 且以 t 代 Δt；Fig. 1、2、9、10 多处漏印 Δ [pdf:p2–p5]。
- Eq. (7) 前向积分 [t, t+Δt] 致 Eq. (8) 现超前项 t+Δt/2，正文结论写半步延迟 Δt/2；第 5、9 页亦将 Δt/2 延迟称作“phase shift/delay”[pdf:p5–p6]、[pdf:p9]。
- Sec. II-C 中 PCM 关断式印作 `1-A_1=1-(t_2-t_e/t_2-t_1)`（缺分母括号），导通式为 `A_2=(t_1-t_e)/(t_1-t_0)` [pdf:p2]。
- Fig. 21 下图标题误印 `Response of itd to a Step Change in Vrmsref.`，纵轴、正文及 Fig. 22 均为 i_tq [pdf:p7–p9]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节 / 资产编号 | 核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | 首页、Sec. I、II-A | 题名、多伦多大学、DOI、收稿日（2003-11-18）；异步 4 误差；DIM | 元数据与异步误差 |
| [pdf:p2] | Sec. II-B–D、III、Fig. 1–4 | Fig. 1–2（DIM/IEM）、Fig. 3–4（PCM）；多开关与人工谐波局限 | 时序与 PCM 公式 |
| [pdf:p3] | Sec. III–IV、Fig. 5–6、Eq. (1)–(3) | Fig. 5（单步平均/Marker I）；Fig. 6（VSC 拓扑）；Eq. (1)–(3) | Eq. (1)–(3) 与符号 |
| [pdf:p4] | Sec. IV–V、Eq. (4)、Fig. 7–9 | Eq. (4) 解耦；Fig. 7（HIL）；Fig. 8（C40/ALTERA）；Fig. 9（SFI） | 硬件型号与 SFI 框图 |
| [pdf:p5] | Sec. V、VI-A、Fig. 10、Eq. (5)–(6) | Fig. 10（计数 830/2160/890）；Eq. (5)–(6)；226 μs 延迟；77 次上限 | 计数例与 4 项延迟 |
| [pdf:p6] | Sec. VI-A–B、Fig. 11、Eq. (7)–(8) | Fig. 11（控制框图）；Eq. (7)–(8)、4120 Hz 带宽、53/55 次衰减；THD | 控制环与频响原式 |
| [pdf:p7] | Sec. VI-B–C、Fig. 12–15 | Fig. 12（五组稳态电流与谱）；Fig. 13–14（对数谱）；Fig. 15；B-2/B-3 | 稳态失真与对数谱 |
| [pdf:p8] | Sec. VI-C、Fig. 16–21 | Fig. 16（低通曲线）；Fig. 17–21（三类阶跃对比）；低频谐波危害 | 动态振荡与 Fig. 21 笔误 |
| [pdf:p9] | Sec. VI-D、VII、Fig. 22、Refs [1]–[20] | Fig. 22（V_rms PCM）；偏差 4 来源与 TAM 两局限；结论与 20 文献 | Fig. 22 与 TAM 局限 |
