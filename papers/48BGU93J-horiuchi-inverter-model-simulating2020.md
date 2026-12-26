# An Inverter Model Simulating Accurate Harmonics With Low Computational Burden for Electromagnetic Transient Simulations

**作者**：Shuntaro Horiuchi, Kenichiro Sano, Taku Noda
**出处**：IEEE Transactions on Power Electronics, Vol. 36, No. 5, pp. 5389–5397（May 2021；在线首发 2020-09-25，会议前身 IEEE APEC 2020）
**年份**：2021
**DOI**：10.1109/tpel.2020.3026721
**Zotero key**：48BGU93J
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
含电力电子变流器的电力系统离线电磁暂态（EMT）仿真面临精度与算力矛盾：理想开关（SW）模型需极小步长（约开关周期 1/100）抑制电压积分面积误差，全网计算繁重 [pdf:p1–p2 I–II]；电路平均（CA）模型虽可用开关周期级大步长，但丢失开关纹波与高频谐波 [pdf:p1 I]、[pdf:p7–p8 V]；线性插值在多逆变器系统需多次插值，变/多步长法需频繁重构导纳矩阵 [pdf:p1 I]。原面向实时仿真的时间平均法（TAM）仅适配后向欧拉积分且依赖 FPGA 高速计数器过采样平均，不适用于通用 PC 上采用梯形积分法的离线 EMT 程序 [pdf:p1–p3 I–II]。

### 方法机制（Voltage Interpolation, VI）
1. **桥臂等效电路**：复用 TAM 桥臂模型（Fig. 2(b)），由受控电压源 $s^+V_{dc}$、$s^-V_{dc}$，受控电流源 $s^+i_{ac}^+$、$s^-i_{ac}^-$ 及两只理想二极管组成；开关间馈入 0/1，开关附近节点馈入 $0<\bar{s}<1$，两二极管按 $i_{ac}$ 极性模拟死区与闭锁期交流端电压 [pdf:p2 II-B]。
2. **闭式开关时刻识别**：针对数字控制同步采样三角载波 PWM（对称/非对称采样），利用半开关周期内调制波 $v^*$ 与载波斜率幅值 $h$ 恒定的几何关系，在离线仿真器控制模块内由式 (1)–(2) 解析求解 $t_{fall}$、$t_{rise}$，取代 FPGA 硬件计数器 [pdf:p3 III-A]。
3. **梯形法伏秒面积匹配**：针对梯形积分法（Fig. 5），令理论电压 $v_{ac\_ref}$ 在最邻近计算点为中心、宽 $T_s$ 区间的积分面积（式 (3)–(4)）等于插值电压 $v_{ac\_int}$ 的梯形阴影面积（式 (5)–(6)），导出下降/上升沿统一的闭式插值系数 $\bar{s}$ [pdf:p3–p4 III-B]。

### 精确边界条件
- **已验证范围**：离线 EMT 软件 XTAP（梯形法）下两个单相算例：① 300 V/20 kHz 双极性开环单相全桥 RL 负载逆变器（含 1 µs 死区）波形与谐波 [pdf:p4–p6 IV]；② 基于 IEEJ 标准模型修改的单相光伏并网系统，对比无谐振（$C_{line}=0$）与高频谐振（$C_{line}=0.211\ \mu\text{F}$）工况下的 SW、VI、CA 模型 [pdf:p6–p8 V]。
- **显式前置条件**：① 要求半开关周期内 $v^*$ 与 $h$ 恒定，不适用于连续信号的模拟控制器 [pdf:p4 III-C]；② 未研究过调制工况（留待电机驱动等后续研究） [pdf:p4 III-C]；③ 第 V 节步长均取开关周期整数分之一以消除 SW 异步误差波动（VI 误差不受同步/异步影响） [pdf:p6 V-B]；④ 大步长使单开关周期计算点稀疏、电流纹波峰值削圆，$f_{sw}$ 与 $2f_{sw}$ 谐波偏小，构成 VI 步长上限 [pdf:p5–p6 IV-B]。
- **未涵盖或未报告**：① 未验证三相桥、多逆变器或大规模电网（仅引 [21]、[24] 称桥臂模型可推广至半桥、全桥、三相桥及 Boost） [pdf:p2 II-B]；② 无硬件实测或实时仿真；③ PC 配置、XTAP 版本及光伏闭环控制框图/PI 参数未报告；④ 谐振工况下定量 MSE、频谱及单独耗时未报告。

## 2. 关键公式、实验配置与核心量化表

### 核心公式（按原图还原上划线 $\bar{s}$）
- **开关时刻** [pdf:p3 Eq.(1)–(2)]：$t_{fall} = t_{n-1} + \frac{v^* - v_{carrier}}{h}$，$\; t_{rise} = t_n - \frac{v^* - v_{carrier}}{h}$（$t_{n-1},t_n$ 为最近计算点，$h$ 为载波斜率幅值）。
- **梯形法面积与插值系数** [pdf:p4 Eq.(3)–(10)]：
  $$S_{fall\_ref}=V_{dc}\{\tfrac{T_s}{2}+(t_{fall}-t_{n-1})\},\; S_{rise\_ref}=V_{dc}\{\tfrac{T_s}{2}-(t_{rise}-t_n)\},\; S_{int}=\bar{s}V_{dc}T_s$$
  $$\bar{s}_{fall}=\tfrac{1}{2}+\tfrac{t_{fall}-t_{n-1}}{T_s}=\tfrac{1}{2}+\tfrac{v^*-v_{carrier}}{hT_s},\quad \bar{s}_{rise}=\tfrac{1}{2}-\tfrac{t_{rise}-t_n}{T_s}=\tfrac{1}{2}+\tfrac{v^*-v_{carrier}}{hT_s}$$
- **电流误差指标** [pdf:p6 Eq.(11)]：$\mathrm{MSE}(i_{grid}) = \sqrt{\frac{1}{N}\sum_{n=1}^{N}\{i_{grid\_sim}(n)-i_{grid\_ref}(n)\}^2}$（工频一周期 $N$ 点）。*原稿注记*：正文命名为 MSE，实按均方根（RMS）定义，单位 A/mA [pdf:p6–p7 V-B/C]。

### 实验配置（从原图 Table I–II 核验提取）
- **平台与基准**：CRIEPI XTAP 离线梯形法 [pdf:p4 IV-A]；参考真值均取 SW 模型 Ts=0.1 µs [pdf:p4 IV-A]、[pdf:p6 V-B]；PC 配置未报告。
- **算例 1（开环全桥，Fig. 6 & Table I）** [pdf:p4 Tab.I]：Vdc=300 V，fac=50 Hz，L=1 mH，R=10 Ω，fsw=20 kHz，Td=1 µs，M=0.9，双极性 PWM，Ts=5 µs。
- **算例 2（单相光伏并网，Fig. 10 & Table II）** [pdf:p6 Tab.II]：电网 Vgrid=200 V，fgrid=50 Hz，Lline=0.1 mH（双线各两段），Rline=0.05 Ω（双线各一段），Cline=0 µF（Fig.11–14）或 0.211 µF（Fig.15–16）；逆变器（Boost+全桥+滤波）Vpv=235 V，Vdc=400 V，Cpv=0.5 mF，Ldc=1 mH，Cdc=5 mF，Lfil=0.4 mH（双线各一），Cfil=5 µF，Rfil=12.8 Ω，fsw=20 kHz，Td=1 µs；双峰数字采样周期 25 µs；仅桥臂替换 SW/VI/CA [pdf:p6–p7 V-A/B]。

### 核心量化表（基于原文与原图 Table III 核验）

| 算例与工况 | 模型与步长 | 精度 / 谐波表现 | 5 s 耗时（Tab.III） | 加速比 | 证据页 |
|---|---|---|---|---|---|
| 算例 1：开环全桥 | SW（5 µs） | 仅 5 阶梯（1/(2fswTs)=5），电流呈阶梯状，全频段谐波偏高 | 未报告 | — | [pdf:p5 IV-B] |
| 算例 1：开环全桥 | VI（5 µs） | 复现死区 3/5/7 次谐波及开关纹波；fsw 与 2fsw 因削圆小约 10%（p6 称 <10%） | 未报告 | — | [pdf:p5–p6 IV-B] |
| 算例 2：无谐振（Cline=0） | SW（1 µs） | MSE(igrid)=197 mA；复现开关纹波 | 86 s | 1.00× | [pdf:p7 Tab.III] |
| 算例 2：无谐振（Cline=0） | VI（5 µs） | MSE(igrid)=144 mA；复现开关纹波（vPCC 包络略小系采样稀疏）；1/2.5/5 µs 误差低于 SW 0.2/0.5/1 µs（步长 5×） | 33 s | 实测 2.61×（原文约 3 倍） | [pdf:p7–p8 Tab.III] |
| 算例 2：无谐振（Cline=0） | CA（25 µs） | MSE(igrid)=839 mA；无法复现开关纹波 | 7 s | 实测 12.29×（原文约 12 倍） | [pdf:p7–p8 Tab.III] |
| 算例 2：谐振（0.211 µF） | SW/VI/CA | SW 与 VI 复现谐振电流增大与 vPCC 波动，CA 无法复现；定量 MSE 未报告 | 未报告 | — | [pdf:p8 V-E] |

*原稿微差与提取异常*：① Sec. V-A 误写 Cline 仅在 section D 接入 [pdf:p6 V-A]，实际谐振在 Sec. V-E [pdf:p8 V-E]（与 Table II 标 Fig.15–16 一致）；② Fig. 6 标电感电流 $i_L$ [pdf:p4 Fig.6]，正文与 Fig. 7–9 称 $i_{out}$ [pdf:p4–p5 IV]；③ 源 PDF 文本层完全丢失 Table I–III 且丢失 $\bar{s}$ 上划线，本卡均按高清页图还原。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 页面核心内容 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1 首页] | 题名、摘要、Sec.I | 题名、作者（东工大+CRIEPI）、TPEL 2021 卷期与 APEC 2020 脚注、SW/CA/TAM 综述 | 核对元数据与相关工作 |
| [pdf:p2 原理] | Fig.1–2、Sec.II | SW/VI 电压插值与积分误差对比（Fig.1）；双受控源+双二极管桥臂等效电路（Fig.2） | 核对桥臂拓扑与补偿原理 |
| [pdf:p3 推导] | Fig.3–5、式(1)–(2) | TAM 后向欧拉面积（Fig.3）；三角载波几何关系（Fig.4）；梯形法面积匹配（Fig.5） | 核对梯形法面积推导 |
| [pdf:p4 表I] | 式(3)–(10)、Fig.6、Tab.I | 完整插值推导（含 $\bar{s}$）；适用限制；开环全桥图 Fig.6 与文本层丢失的 Table I | 核对推导、边界与 Table I |
| [pdf:p5 算例1] | Fig.7–9、Sec.IV-B | 稳态电流（Fig.7，SW 5 阶梯）、频谱（Fig.8，3/5/7 次及 fsw/2fsw）与放大图（Fig.9） | 核对死区谐波与峰值削圆 |
| [pdf:p6 表II] | Fig.10–11、Tab.II、式(11) | 光伏并网拓扑 Fig.10；文本层丢失的 Table II；步长–MSE 散点 Fig.11；式(11) 定义 | 核对拓扑、Table II 与式(11) |
| [pdf:p7 表III] | Fig.12–13、Tab.III | 5× 步长误差柱状图 Fig.12；无谐振波形 Fig.13；文本层丢失的 Table III（86/33/7 s） | 核对 5× 步长与耗时数据 |
| [pdf:p8 谐振] | Fig.14–16、Sec.V-D/E | 无谐振放大 Fig.14；谐振工况（0.211 µF）全局/放大 Fig.15–16；耗时与谐振讨论 | 核对局部贴合度与高频谐振 |
| [pdf:p9 文献] | Sec.VI、Refs[1]–[28] | 结论、28 篇参考文献（TAM [20]–[21]、APEC [22]、XTAP [27]、IEEJ [28]）与作者履历 | 追引 TAM/XTAP/IEEJ 文献 |
