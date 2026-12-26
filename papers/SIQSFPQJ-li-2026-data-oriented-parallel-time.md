# Data-Oriented Parallel-in-Time Electromagnetic Transient Simulation of AC–DC Grid

**作者**：Yang Li, Tianshi Cheng, Ning Lin, Venkata Dinavahi
**出处**：IEEE Open Access Journal of Power and Energy, Vol. 13, pp. 297–308
**年份**：2026
**DOI**：10.1109/oajpe.2026.3684873
**Zotero key**：SIQSFPQJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
高比例换流器交直流电网具宽频开关动态与强耦合，空间并行（PiS）扩展受限；离线时间并行（PiT / Parareal）则受制于 DAE 刚性收敛难、Bergeron 行波线跨段延迟依赖，以及面向对象（AoS、虚函数派发）架构导致的缓存与带宽瓶颈 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **ECS 架构（Rust / Bevy）**：物理元件建为 Entity，导纳/节点/历史状态存为 Component，同构实体按 Archetype 以 SoA 连续排布利 SIMD 与缓存局部性；System 经 Query 批算伴随等效电流源（AECS）并更新历史项；步长 $(\delta t,\Delta t)$、界面 $U_i$ 与线路缓冲为全局 Resource [pdf:p3 Sec. I]、[pdf:p6 Sec. III-B]。
2. **ECS–Parareal 流水线**：主 World 串行跑粗传播器 $G$（$\Delta t$）生成初始预测，经并发调度分派至独立 Sub-world 并行跑细传播器 $F$（$\delta t$），归约后按拟牛顿粗细校正更新界面并检相对误差；$F,G$ 均用隐式梯形法则 [pdf:p5–p7 Sec. III-A/C]。
3. **行波线延迟一致分段与两级缓冲**：取全网最小延迟 $\tau_{\min}$，强制宏段宽 $T_{\text{seg}}$ 为 $\Delta t$ 整数倍且 $T_{\text{seg}}<\tau_{\min}$，消除细步并行跨段依赖 [pdf:p6–p7 Sec. III-D/E]。Sub-world 维护局部缓冲（Local Hash map，存 $\{v_k,v_m,i_{km},i_{mk}\}$），段末归并至容量 $\lfloor\tau/\delta t\rfloor$ 的主 World 环形缓冲（Segment Hash map）供下段初始化；粗细传播器共用细步历史与插值路径，防粗细失配 [pdf:p7–p8 Sec. III-E]。

### 精确边界条件
- **已验证范围**：Core Ultra 7 265K（20 核/20 线程，64 GB DDR5-5600，Windows 11，Rust/Bevy）上改型 IEEE 118 节点交直流网（含行波线与 Bus 72 MMC）300 ms 离线暂态；Case 1–3 对标 PSCAD/EMTDC，Case 4 测 MMC 直流电压阶跃；性能覆盖 $\delta t\in\{1,5\}\ \mu$s、$\Delta t\in\{10,20,25,30,40,80\}\ \mu$s [pdf:p8–p10 Sec. IV]。
- **显式前置条件**：(1) $T_{\text{seg}}<\tau_{\min}$ 且为 $\Delta t$ 整数倍 [pdf:p6–p7 Sec. III-D/E]；(2) 沿用前作 [23] 经验边界：时间窗 $\le 200$–$240\ \mu$s、粗细步比约 1:40 [pdf:p11 Sec. IV-F]；(3) MMC 采用电容均压假设下平均值模型（AVM）[pdf:p4 Sec. II-D]；(4) 短线路压缩 $\tau_{\min}$，原文建议改用集总模型 [pdf:p10–p11 Sec. IV-E]。
- **本文未涵盖或未报告**：无非线性刚性系统收敛/稳定性形式证明（明确超出范围）；未实现自适应分段、负载调度与 CPU–GPU 异构部署（列为未来工作）；无实时运行 [pdf:p11 Sec. IV-F/V]。未报告行波线条数/长度/$\tau_{\min}$、实际 $T_{\text{seg}}$ 与段数 $N$、容差 tol、各步长迭代次数（仅述 Case 4 首轮收敛）、MMC 子模块数/控制参数、Case 4 的 PSCAD 对照与耗时、串行耗时 $T_{\text{seq}}$、线性求解器类型与精度、线程扩展曲线，及与 PSCAD/面向对象 PiT 的耗时对比 [pdf:p8–p11 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与原稿微差注记
- **Dommel 与变压器**（式 (1)–(6)）[pdf:p3–p4 Sec. II-A/B]：$i_{n+1}=G_{eq}v_{n+1}+i_{n+1}^{hist}$，$i_{n+1}^{hist}=i_n+G_{eq}v_n$；变压器 $G_t=(2L_t/\Delta t+R_t)^{-1}$，$i_{eq}^{n+1}=G_t v^n+G_t(2L_t/\Delta t-R_t)i^n$。（注：式 (2)–(3) 将电感/电容电导印作 $G_{eq}^L=2L/\Delta t$、$G_{eq}^C=\Delta t/(2C)$，细步以 $\delta t$ 代 $\Delta t$ [pdf:p3 Eq. (2)–(3)]。）
- **Bergeron 线路与插值**（式 (7)–(8), III-D）[pdf:p4 Sec. II-C]、[pdf:p6 Sec. III-D]：$I_k(t-\tau)$ 按特征阻抗 $Z=\sqrt{L/C}$ 与集中电阻 $R/4$ 由延迟量 $\{v_k,v_m,i_{km},i_{mk}\}$ 线性组合；$T_{\text{seg}}<\tau$，$x(t-\tau)=(1-\alpha)x_{last}+\alpha x_{new}$，$\alpha=1-\text{frac}(\tau/\delta t)$。（注：式 (8) 印作 $\alpha x_{last}+(1-\alpha)x_{new}$，两处权系数互换 [pdf:p4 Eq. (8)]、[pdf:p6 Sec. III-D]。）
- **MMC AVM**（式 (9)–(12)）[pdf:p4–p5 Sec. II-D]：$v_{arm}=L_{arm}(di_{arm}/dt)+(U_{dc}/N)\sum S_i$，$U_{ac}=(U_{dc}/N)(\sum S_{upper,i}-\sum S_{lower,i})$，离散为 $i_{arm}^{n+1}=G_{arm}v_{arm}^{n+1}+i_{eq,arm}^{n+1}$。
- **Parareal 与判据**（式 (17)–(19), Fig. 4(e)）[pdf:p5–p6 Sec. III-A]：$U_i^{(k)}=F(T_i,T_{i-1},U_{i-1}^{(k-1)})+G(T_i,T_{i-1},U_{i-1}^{(k)})-G(T_i,T_{i-1},U_{i-1}^{(k-1)})$；粗细均按梯形法则 $x_{n+1}=x_n+(h/2)[f_n+f_{n+1}]$ 推进；判据 $\text{Error}=\sum_{j=k}^{N-1}\|U_j^{(k)}-U_j^{(k-1)}\|/\|U_j^{(k-1)}\|<\text{tol}$ [pdf:p5 Fig. 4(e)]。
- **ECS 更新**（式 (20)–(21)）[pdf:p6 Sec. III-B]：$\text{AECS}=i_{hist}+Yu_{hist}$，$i_{hist}=\text{AECS}+Yu_{cur}$。（注：同页 Fig. 5 Systems 框第二行印作 $u_{history}$ [pdf:p6 Fig. 5]。）

### 实验配置与图文微差
- **工况**：精度默认 $\delta t=5\ \mu$s、$\Delta t=40\ \mu$s（另测 $\Delta t\in\{80,30,10\}\ \mu$s、$\delta t\in\{1,5\}\ \mu$s），性能测 300 ms 对标同 $\delta t$ 串行 ECS–EMT [pdf:p8 Sec. IV]、[pdf:p10 Sec. IV-E]。Case 1：Bus 75 发电机 0.05 s 斜坡（最大偏差 $<0.7\%$）[pdf:p8–p9 Sec. IV-A]；Case 2：Bus 23 于 0.12 s 三相短路、0.025 s 切除（观 Bus 24）[pdf:p8–p9 Sec. IV-B]；Case 3：Bus 75 于 0.0001 s 合闸（含粗细对比）[pdf:p8–p9 Sec. IV-C]；Case 4：Bus 72 MMC 直流阶跃（稳态约 200 kV，放大窗 199.4–199.6 kV，首轮收敛）[pdf:p10 Sec. IV-D]。
- **原稿微差**：Fig. 8 图例将 Case 1–4 标为 Bus 23/24 短路、Bus 75/82 合闸、Bus 73 电容投切、Bus 28–72 双 MMC 初始化 [pdf:p7 Fig. 8]，与正文及 Fig. 9 不符 [pdf:p8–p10 Sec. IV]；Fig. 9(h) 标题称“合闸瞬间”但横轴为 0.014–0.017 s [pdf:p9 Fig. 9(h)]；导言提及 Sec. V 基准、Sec. VI 结论 [pdf:p3 Sec. I]，正文实为 Sec. IV-E 与 Sec. V [pdf:p10–p11 Sec. IV-E/V]。

### 核心量化表（Table 1，300 ms，20 线程，核验自 p10 原图）[pdf:p10 Table 1]
注：摘要称 44.1% 为 runtime reduction、38.5% 为 gain [pdf:p1 Abstract]，Table 1 称相对同 $\delta t$ 串行的 parallel efficiency $E$（%），未列 $E$ 定义式及 $T_{\text{seq}}$ [pdf:p10 Table 1]。

|δt|Δt(μs)|C1 T(s)|C1 E(%)|C2 T(s)|C2 E(%)|C3 T(s)|C3 E(%)|
|---|---:|---:|---:|---:|---:|---:|---:|
|1μs|80|405.2|33.3|400.2|34.4|430.7|31.2|
|1μs|40|433.6|28.6|439.7|28.0|453.4|27.6|
|1μs|30|379.4|37.6|389.4|36.2|391.1|37.5|
|1μs|25|382.9|37.0|**375.5**|**38.5**|403.5|35.5|
|1μs|20|429.0|29.4|430.0|29.6|440.5|29.6|
|1μs|10|647.0|−6.5|608.5|0.3|640.4|−2.3|
|5μs|80|**136.8**|**44.1**|140.3|43.0|142.9|43.5|
|5μs|40|183.4|25.0|180.1|26.8|194.6|23.0|
|5μs|30|182.1|25.6|179.2|27.1|190.5|24.6|
|5μs|25|192.3|21.4|192.6|21.7|199.4|21.1|
|5μs|20|233.5|4.6|231.5|5.9|241.4|4.5|
|5μs|10|246.2|−0.6|242.4|1.4|255.8|−1.2|

## 3. 视觉与证据地图（逐页回查索引）

|页|资产与定位|展示内容|建议直看场景|
|---:|---|---|---|
|1|[pdf:p1 题名/摘要]|OAJPE 刊版元数据、DOI、44.1%/38.5% 摘要指标|核对版本、作者与摘要口径|
|2|[pdf:p2 Sec. I]|RTDS/HYPERSIM/PSCAD/KLU/GPU 综述与 AoS/SoA 瓶颈|查证工具定位与架构动机|
|3|[pdf:p3 Fig. 1–2]|变压器/行波线电路、Dommel 式 (1)–(3)、贡献清单|核对电路与式 (2)–(3) 印法|
|4|[pdf:p4 Fig. 3]|变压器 Norton、Bergeron 式 (7)–(8)、MMC 拓扑与 AVM|核对 MMC 假设与式 (8) 权重|
|5|[pdf:p5 Fig. 4]|Parareal 流程（含图内误差公式）与拟牛顿推导|复核文本层缺失误差式与 `‹t`|
|6|[pdf:p6 Fig. 5]|梯形推进、ECS Archetype/SoA 架构、AECS 与插值|核对 ECS 布局与 Fig. 5 微差|
|7|[pdf:p7 Fig. 6–8]|ECS–PiT 流水线、两级 Hash map、IEEE 118 改型拓扑|核对缓冲结构与 Fig. 8 图例差|
|8|[pdf:p8 Sec. IV]|265K 软硬件配置、步长、Case 1–3 工况与 $<0.7\%$ 误差|查证实验平台与故障参数|
|9|[pdf:p9 Fig. 9]|Case 1–3 PSCAD 对比波形及放大、Case 3 粗细对比|查验高频振荡与 9(h) 时间轴|
|10|[pdf:p10 Table 1]|MMC 直流单曲线（Fig. 10）、嵌入图片表 Table 1|**必看**：Table 1 原图数据|
|11|[pdf:p11 Sec. IV-F/V]|200–240 μs 窗与 1:40 准则、结论与未来工作|核对稳定性边界与结论汇总|
|12|[pdf:p12 Refs/Bios]|参考文献（含前作 [17,18,23,32]）与四位作者简介|追溯前作脉络与引用出处|
