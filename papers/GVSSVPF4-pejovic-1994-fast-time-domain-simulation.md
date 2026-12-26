# A Method for Fast Time-Domain Simulation of Networks with Switches

**作者**：Predrag Pejović, Dragan Maksimović
**出处**：IEEE Transactions on Power Electronics, Vol. 9, No. 4, pp. 449–456
**年份**：1994
**DOI**：10.1109/63.318904
**Zotero key**：GVSSVPF4

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

### 核心问题
开关电力电子变换器时域仿真跨越纳秒级开关换相到秒级闭环启动/负载瞬态，长时仿真面临效率与收敛瓶颈 [pdf:p1 Sec. I]。现有两类路径各有局限：(1) 状态空间法需为 $n$ 个开关的至多 $2^n$ 种拓扑建立状态方程与转移矩阵，存在自动建方程困难、换相状态不连续或维数跳变、矩阵数指数增长及依赖工作模态先验知识的问题 [pdf:p1 Sec. I]；(2) 元件方程积分法（如 SPICE）用 $R_{\text{on}}/R_{\text{off}}$ 平滑过渡模拟开关，易致刚性方程收敛失败或明显误差，且换相需小步长与步内迭代 [pdf:p1 Sec. I] [pdf:p2 Sec. II-B]。本文提出一种恒定系统矩阵的离散时间近似开关模型，用于含开关分段线性网络的快速、通用、无收敛问题长时瞬态仿真 [pdf:p1 Abstract] [pdf:p2 Sec. I]。

### 方法机制
1. **恒定电导开关模型**：以恒定电导 $G_s$ 并联受控电流源 $j_s^{n+1}$ 近似理想单刀单掷开关 [pdf:p2 Fig. 1(b)]。在修正节点分析（MNA）中仅 $G_s$ 进入系统矩阵 $\mathbf{H}$，开关状态 $s^{n+1}\in\{0,1\}$ 仅通过右端向量 $\mathbf{b}^{n+1}$ 中的 $j_s^{n+1}$ 体现，全仿真仅求逆 $\mathbf{H}$ 一次、步内无迭代 [pdf:p2 Sec. II-B] [pdf:p6 Sec. V]。
2. **$L_s/C_s$ 物理诠释与 TLM 等价性**：导通等效为小电感 $L_s$、关断等效为小电容 $C_s$，施加恒定电导约束 $G_s=G_c=G_l$ 后可套用不同数值积分法（后向欧拉、梯形法、Gear 二阶法）导出 $G_s$ 与 $j_s^{n+1}$ [pdf:p3 Sec. III-A] [pdf:p3 Table I]。论文证明传输线建模（TLM）开关模型等价于对 $L_s/C_s$ 模型采用梯形法的特例 [pdf:p3 Sec. III-B]。
3. **稳定性筛选**：两开关直流源测试电路换相后等效为无阻尼 $L_{s2}\text{–}C_{s1}$ 谐振（$s$ 平面虚轴共轭极点）[pdf:p4 Fig. 2] [pdf:p4 Fig. 5]。梯形法极点在 $z$ 平面单位圆上致持续振荡；后向欧拉法绝对稳定域含虚轴且 $z$ 平面极点最靠近原点、瞬态衰减最快，故被选作开关积分法（储能元件仍可独立选用其他积分法）[pdf:p4 Sec. IV-A] [pdf:p4 Fig. 4] [pdf:p4 Fig. 6] [pdf:p6 Sec. V]。
4. **参数选取权衡**：作者不建议按真实器件寄生参数匹配 $L_s, C_s$（步长过小且全网开关同约束），而是权衡效率与误差：减小步长 $T$（增大状态步数 $k$）可降低周期平均误差；$G_s$ 增大降电压误差但增电流误差，典型方波变换器实验中 $G_s=I/E$ 稳态误差最低；时变激励下要求 $L_s$ 远小于通态割集电感、$C_s$ 远小于断态回路电容 [pdf:p4–p5 Sec. IV-B]。
5. **四步算法与开关状态判定**：离线求逆 $\mathbf{H}$ 后，每步依次执行：① 用仅依赖上一步电压/电流及控制函数 $c^{n+1}$ 的布尔式判定各开关状态 $s^{n+1}$（覆盖五类半导体开关）；② 更新开关与储能元件历史电流源及独立时变源组成 $\mathbf{b}^{n+1}$；③ 计算 $\mathbf{x}^{n+1}=\mathbf{H}^{-1}\mathbf{b}^{n+1}$；④ 循环至结束 [pdf:p6 Sec. V] [pdf:p6 Table II]。矩阵维数随开关数 $n$ 线性增长，无需枚举模态或先验模态切换条件 [pdf:p6 Sec. V] [pdf:p7 Sec. VII]。

### 精确边界条件
- **已验证范围**：两开关理想直流源换相测试电路的稳定性与瞬态误差分析（$E=1, I=1$，$G_s\in\{0.5,1.0,2.0\}$）[pdf:p4–p5 Sec. IV]；开环定频定占空比 Boost 变换器（1 外控开关 + 1 二极管）0–1.5 ms 启动瞬态仿真，自动经历 CCM 至 DCM 再至 CCM 稳态，IBM-PC 486-50 MHz 实测耗时 1.32 s，并称经 PSpice 验证 [pdf:p6–p7 Sec. VI]。
- **显式前置条件**：除开关外为分段线性网络 [pdf:p1 Abstract] [pdf:p7 Sec. VII]；误差收敛至零要求其余网络线性时不变、稳定且无时变源；平均误差式 Eq. (24)–(25) 假定理想 $I, E$ 恒定且 $k$ 足够大以使瞬态误差在下次换相前归零 [pdf:p2 Sec. II-B] [pdf:p5 Sec. IV-B]；全网共用固定步长 $T$，换相时刻精度限于 $T$（文中提及线性插值可提精度但算例未实现）[pdf:p5 Sec. IV-B]。
- **本文未涵盖或未报告**：纳秒级器件物理开关过渡、开关损耗与过冲分析（作者明确指出 $L_s/C_s$ 过于简化不适用）[pdf:p1 Sec. I] [pdf:p5 Sec. IV-B]；与 PSpice 对比的定量误差指标及 PSpice 耗时 [pdf:p7 Sec. VI]；多开关或闭环大型变换器基准、非开关非线性元件、仿真中自适应修正 $G_s/T$ 的具体算法，以及编程语言、稀疏求解或 LU 分解工程细节 [pdf:p5 Sec. IV-B] [pdf:p6–p7 Sec. V–VII]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
- **理想开关**：$s=0 \Leftrightarrow \text{off} \Leftrightarrow i_s=0$；$s=1 \Leftrightarrow \text{on} \Leftrightarrow v_s=0$ [pdf:p2 Eq. (1)–(2)]。
- **后向欧拉离散开关模型与瞬时误差**：端口 $i_s^{n+1}=G_s v_s^{n+1}-j_s^{n+1}$ [pdf:p2 Fig. 1(b)]；$j_s^{n+1}=-i_s^n$（$s^{n+1}=1$）或 $G_s v_s^n$（$s^{n+1}=0$）[pdf:p2 Eq. (3)]；通态压降 $v_s^{n+1}(s=1)=(i_s^{n+1}-i_s^n)/G_s$，断态漏流 $i_s^{n+1}(s=0)=G_s(v_s^{n+1}-v_s^n)$ [pdf:p2 Eq. (4)–(5)]；恒定电导约束 $G_s=G_c=G_l=C_s/T=T/L_s$ [pdf:p3 Eq. (10)]。
- **恒定 $E,I$ 换相瞬时与平均误差**（后向欧拉，$n\ge 1$，$e_v^0=E, e_i^0=I$，$f(n)=\sin(n\pi/4)/2^{n/2}$）[pdf:p5 Eq. (20)–(25)]：
  $e_v^n = E(f(n)-f(n-1)) - (I/G_s)f(n)$，$e_i^n = I(f(n)-f(n-1)) + G_s E f(n)$；周期平均误差 $|E_v|=|1-V_s/V_s^*|\approx \frac{2I}{G_s E k}$，$|E_i|=|1-I_s/I_s^*|\approx \frac{2G_s E}{I k}$。
- **线性时变导通电流压降**：$i_s(t)=At\ (t\ge 0)$ 时，$v_s^n=AT/G_s=L_s A$（$n\ge 1, v_s^0=0$）[pdf:p5 Eq. (26)]。
- **系统方程**：$\mathbf{H}\mathbf{x}^{n+1}=\mathbf{b}^{n+1}$，$\mathbf{x}^{n+1}=\mathbf{H}^{-1}\mathbf{b}^{n+1}$ [pdf:p6 Eq. (27)–(28)]。

### 三种数值积分法的开关模型汇总（复核自 Table I）[pdf:p3 Table I]
| 积分算法 | 恒定电导 $G_s$ | 关断电流源 $j_s^{n+1}\ (s=0)$ | 导通电流源 $j_s^{n+1}\ (s=1)$ | $z$ 平面稳定性表现（测试电路） |
|---|---|---|---|---|
| Backward Euler | $C_s/T = T/L_s$ | $G_s v_s^n$ | $-i_s^n$ | 极点最靠近原点，瞬态衰减最快 [pdf:p4 Fig. 6] |
| Trapezoidal（等价于 TLM） | $2C_s/T = T/(2L_s)$ | $i_s^n + G_s v_s^n$ | $-i_s^n - G_s v_s^n$ | 极点位于单位圆上，产生持续振荡 [pdf:p3 Sec. III-B] [pdf:p4 Fig. 4] [pdf:p4 Fig. 6] |
| Gear's 2nd Order | $3C_s/(2T) = 2T/(3L_s)$ | $G_s(4v_s^n - v_s^{n-1})/3$ | $-(4i_s^n - i_s^{n-1})/3$ | 极点在单位圆内，共轭极点较后向欧拉更靠外 [pdf:p4 Fig. 6] |

### 五类半导体开关状态布尔判定式（复核自 Table II）[pdf:p6 Table II]
| 器件类型 | 下一拍状态 $s^{n+1}$（$\bar{s}$ 为 $s$ 的逻辑非） |
|---|---|
| 全控双向开关（控制信号 $c$） | $c^{n+1}$ |
| 二极管 | $s^n(i^n \ge 0) + \bar{s}^n(v^n \ge 0)$ |
| 可控开关串联二极管 | $c^{n+1}[s^n(i^n \ge 0) + \bar{s}^n(v^n \ge 0)]$ |
| 可控开关反并联二极管 | $c^{n+1} + s^n(i^n \le 0) + \bar{s}^n(v^n < 0)$ |
| 晶闸管（SCR） | $c^{n+1}(v^n \ge 0) + s^n(i^n > 0)$ |

### 实验算例配置与核心量化结果
| 算例或对比项 | 电路与模型参数 | 仿真设置与平台 | 核心定量结果与现象 |
|---|---|---|---|
| 两开关换相测试电路 [pdf:p4–p5 Sec. IV] | $E=1$，$I=1$；图 4 取 $G_s=1$，图 7 取 $G_s \in \{0.5, 1.0, 2.0\}$；4×4 恒定矩阵 $\mathbf{H}$ | $t=0$ 时 $S_1$ 关断、$S_2$ 导通；初值 $v_2^0=E, i_1^0=I$；观察 0–30 步（图 4）及 0–15 步（图 7） | 后向欧拉下 $v_2$ 迅速衰减至 0；梯形法下 $v_2$ 在 $\pm 1.0$ 间等幅振荡；提高 $G_s$ 降低瞬时电压误差但增大电流误差 [pdf:p4 Fig. 4] [pdf:p5 Fig. 7] |
| 真实寄生参数匹配反例 [pdf:p4 Sec. IV-B] | 功率 MOSFET 估计寄生参数：$C_s = 200\text{ pF}$，$L_s = 20\text{ nH}$ | 按 $G_s = \sqrt{C_s/L_s}$、$T = \sqrt{L_s C_s}$ 反推 | 需取 $G_s = 0.1\ \mho$（$0.1\text{ S}$）、$T = 2\text{ ns}$，步长极短导致长时仿真效率丧失 [pdf:p4 Sec. IV-B] |
| Boost 变换器启动瞬态 [pdf:p6–p7 Sec. VI] | $E = 10\text{ V}$，$L = 50\ \mu\text{H}$，$C = 50\ \mu\text{F}$，$R = 7\ \Omega$；$T_s = 50\ \mu\text{s}$，$D = 0.33$；$G_s = 0.2\ \mho$；7×7 恒定矩阵 $\mathbf{H}$ | 后向欧拉法；$T = 100\text{ ns}$，输出采样间隔 $0.5\ \mu\text{s}$，时长 1.5 ms（图 10 横轴）；IBM-PC 486-50 MHz | $L_s = 0.5\ \mu\text{H} \ll L$，$C_s = 20\text{ nF} \ll C$；总仿真时间（不含输出例程）**1.32 s**；自动捕捉启动 CCM 经 DCM 再至 CCM 稳态过程；经 PSpice [11] 验证（定量偏差与 PSpice 耗时原文未报告）[pdf:p7 Sec. VI] [pdf:p7 Fig. 10] |

> **原稿印刷微差注记**：(1) 第 4 页左栏表述换相后状态时印作“$S_1$ is off and $S_1$ is on for $t > 0$”，结合同页 Fig. 5 图注“$S_1$ is off, $S_2$ is on”及前文可知第二处实指 $S_2$ [pdf:p4 Sec. IV-A] [pdf:p4 Fig. 5]；(2) 第 7 页左栏描述二极管 $S_2$ 导通条件时印作“$v_2 - v_4$ becomes greater than zero”，结合 Fig. 9 与 Eq. (30) 可知节点仅有 $v_1, v_2, v_3$，二极管两端电压为 $v_2 - v_3$ [pdf:p6 Fig. 9] [pdf:p7 Sec. VI]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 印刷页 | 主要资产编号与章节 | 展示内容与核心事实 | 建议直看原页场景 |
|---|---|---|---|---|
| [pdf:p1] | 449 | Title, Abstract, Sec. I | 题名、作者、出处、摘要；长时仿真痛点与状态空间、SPICE、TLM 等路线评述 | 核对元数据与背景分类口径 |
| [pdf:p2] | 450 | Fig. 1, Sec. II, Eq. (1)–(5), Sec. III | 理想开关与 $G_s\parallel j_s^{n+1}$ 离散模型图；布尔定义、后向欧拉式与误差式 | 核对端口方向与 Eq. (3)–(5)（OCR 丢失） |
| [pdf:p3] | 451 | Table I, Sec. III-A–B, Eq. (6)–(17) | 三种积分法 $G_s$ 与 $j_s^{n+1}$ 汇总表；$L_s/C_s$ 诠释与 TLM 等价推导 | 引用 Table I 或 TLM 推导（OCR 丢失表公式） |
| [pdf:p4] | 452 | Fig. 2–6, Sec. IV-A–B, Eq. (18) | 测试电路与 4×4 MNA 方程、欧拉/梯形对比波形、$z$ 平面极点图、MOSFET 寄生反例 | 核对稳定性机理、极点分布与 Eq. (18) |
| [pdf:p5] | 453 | Fig. 7, Sec. IV-B, Eq. (19)–(26) | 三组 $G_s$ 瞬态误差波形；瞬时与平均误差解析式、$G_s=I/E$ 与时变压降准则 | 核对误差推导、$G_s$ 权衡曲线与步长准则 |
| [pdf:p6] | 454 | Table II, Sec. V–VI, Eq. (27)–(28), Fig. 8–9 | 五类器件布尔判定表；四步仿真算法；Boost 变换器及离散等效电路图 | 核对 Table II（OCR 全失）与 Boost 节点编号 |
| [pdf:p7] | 455 | Fig. 10, Sec. VI–VII, Eq. (29)–(30), Ref. [1] | Boost 三通道启动波形、7×7 矩阵 $\mathbf{H}$ 与 $j_s$ 式、1.32 s 耗时、结论与未来工作 | 核对 MNA 矩阵、模态切换波形与耗时口径 |
| [pdf:p8] | 456 | Ref. [2]–[13], 作者简介 | 参考文献 [2]–[13] 及两位作者传记与肖像 | 追踪引文来源或核对作者背景 |
