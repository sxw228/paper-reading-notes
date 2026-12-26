# Efficient and Accurate Representation of Asynchronous Network Structure Changing Phenomena in Digital Real Time Simulators

**作者**：Kai Strunz, Luis Linares, José R. Marti, Olivier Huet, and Xavier Lombard
**出处**：IEEE Transactions on Power Systems, Vol. 15, No. 2, pp. 586–592, May 2000
**年份**：2000
**DOI**：10.1109/59.867145
**Zotero key**：ZKE3JAMD
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：7 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
外设测试用数字电磁暂态实时仿真器须以恒定步长 Δt 在等间隔时刻输出解 [pdf:p1 Abstract] [pdf:p2 Sec. III]。常规 EMTP（Fig. 1）步末轮询开关及分段线性元件，拓扑变化顺延至下一步生效，致本步变化点后区间失真 [pdf:p1–p2 Sec. II]。在 HVDC、FACTS 等电力电子电路中，一次换相常紧接触发另一次结构变化（如双二极管换向、GTO 强迫换相），该延迟导致开关控制失误、非物理电流尖峰或电感误开路 [pdf:p1–p2 Sec. II-B] [pdf:p4–p5 Sec. V]。既有方案受限于实时约束：缩小 Δt 受单步计算与 I/O 预算上限限制；SPICE 变步长 [8] 与 Kuffel 插值回溯法 [9] 需单步额外全网求解，超实时步长预算或被迫放大 Δt 降带宽；Kulicke 回溯法 [10] 输出非等间隔，不利于外设同步接口 [pdf:p2 Sec. III] [pdf:p3 Sec. IV-B]。

### 方法机制（CSSC：时钟同步结构变化）
基于 UBC OVNI 项目 [15] 思路，CSSC 结合后向插值、前向外推与后向欧拉法实现实时异步拓扑切换 [pdf:p2–p3 Sec. IV]：
1. **步进与轮询（Fig. 2）**：每步推进恒定 Δt，求节点电压后以**后向欧拉法**求状态变量（作下一步积分初值），再轮询可改拓扑元件，查找本步**首个**变化请求 [pdf:p2 Sec. IV-A] [pdf:p3 Fig. 2]。
2. **结构变化步（后向线性插值）**：按首个事件切换拓扑，用本步与上步解将**状态变量**、输出变量及仿真时间线性插值回溯至实际变化时刻并回拨时钟；下一步仍以恒定 Δt 自回拨点起步，暂偏离实时钟 [pdf:p2 Sec. IV-A] [pdf:p6 Sec. VI]。
3. **无变化步（前向线性外推重同步）**：若上步回拨且本步无变化，用简单线性外推将状态变量预测至实时钟时刻并重置时钟，下一步恢复等间隔同步 [pdf:p2–p3 Sec. IV-A] [pdf:p3 Fig. 2]。
4. **效率与积分法耦合**：单步最多执行插值**或**外推之一（互斥），零额外全网求解，代价远低于 [9] [pdf:p3 Sec. IV-B]。采用后向欧拉而非梯形法，因其兼具开关临界阻尼与高稳定性，且积分初值仅含切换时连续的状态变量；梯形法初值含切换跃变的非状态变量，无法准确外推 [pdf:p3 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：固定 Δt = 50 μs，以 MicroTran（EMTP）+ CDA [11] 为基线，验证全波双二极管整流、GTO 强迫换相与十二阀 HVDC（基于 [1] 模型）三类算例；仅靠局部变量即捕捉紧邻开关，无需人工全局开关逻辑 [pdf:p3–p6 Sec. V]。
- **显式前置条件**：须配仅含状态变量初值的后向欧拉法 [pdf:p3 Sec. IV-C]；单步仅响应首个变化，重同步须待后续无变化步触发 [pdf:p2–p3 Sec. IV-A]；元件沿用 EMTP 分段线性轮询框架 [pdf:p1 Sec. II-A]。
- **本文未涵盖或未报告**：全文无编号公式，未列插值/外推代数式、开关判据与矩阵更新算法 [pdf:p1–p7]；未报告实时硬件配置、单步实测耗时（μs）、硬件在环实测及 CSSC 软件名 [pdf:p3–p6 Sec. V–VI]；未报告 RMSE 等定量误差，仅作波形图对比 [pdf:p4–p6 Fig. 4–11]；未讨论连续多步开关致时钟持续滞后的偏移上限与对策 [pdf:p2–p3 Sec. IV-A]；未单列部分辅参数（算例 1 二极管内阻；算例 2 GTO 脉冲周期/脉宽/内阻；算例 3 Y-Δ 变比、x_sc 基准容量、阀缓冲参数及两标 L_s 分摊约定）[pdf:p4–p6 Sec. V]。

## 2. 关键公式、实验配置与核心量化表

### 关键符号、基线与单步开销对比
原文无编号方程；源图核实 t = 0 s 初始化、t = Δt 首步求解、全部测试 Δt = 50 μs [pdf:p1 Sec. II-A] [pdf:p3 Sec. V]；效率分析记第 k 步为 [t_(k-1), t_k]、下一步为 k+1 [pdf:p3 Sec. IV-B]；基线为 MicroTran [14] + CDA [11]，CSSC 用后向欧拉与局部判据 [pdf:p3 Sec. V]。

| 方案 | 变化步额外全网求解 | 单步插值/外推 | 与实时钟关系 |
| --- | --- | --- | --- |
| 基本 EMTP（Fig. 1）[pdf:p1–p2 Sec. II] | 0 次（延至下一步） | 无 | 等间隔同步，异步开关滞后失真 |
| 插值回溯法 [9] [pdf:p2–p3 Sec. III–IV] | ≥1 次（越过 t_k） | ≥2 次线性插值 | 等间隔同步，开销超实时 Δt |
| CSSC（Fig. 2）[pdf:p2–p3 Sec. IV] | 0 次 | 最多 1 次插值**或**外推 | 变化步暂偏离，下个无变化步重同步 |

### 三组验证算例参数（源图核实）与仿真结果

| 算例与定位 | 拓扑与报告参数（Δt = 50 μs） | MicroTran + CDA 结果 | CSSC（后向欧拉）结果 |
| --- | --- | --- | --- |
| 1. 双二极管整流 [pdf:p4 Fig. 3–5] | 两反相接地源经 D1, D2 供 RL：V_ac1 = V_ac2 = 200 V rms，arg V_ac1 = 0°，arg V_ac2 = 180°，f_ac1 = f_ac2 = 60 Hz，R = 50 Ω，L = 1 mH；0–0.04 s | Fig. 4：i_L 正确，i_D1, i_D2 换向现 ±500 A 级尖峰（第 k+1 步双管共导通短路） | Fig. 5：i_L, i_D1, i_D2 平滑无尖峰（0–6 A）；局部变量自动捕捉双管同步换态 |
| 2. 强迫换相电路 [pdf:p5 Fig. 6–8] | 交流源经 GTO 与续流管 D 接 L：V_ac = 100 kV rms，f_ac = 60 Hz，L = 100 mH；0–0.04 s；负脉冲关断 GTO | Fig. 7：GTO 关断后 D 延 1 步导通，L 误开路 1 步致 i_L 归零切断，电压尖峰因 CDA 未输出 | Fig. 8：无预设开关序，D 与 GTO 关断近同时导通，i_L 正常续流累积（0–10 kA 以上），v_L（0–150 kV）准确 |
| 3. 十二阀 HVDC [pdf:p5 Fig. 9] [pdf:p6 Fig. 10–11] | 对称源经 L_ac、Y-Y 与 Y-Δ 变压器接双 6 脉动桥，直流侧两标 L_s 与 R_dc 接 v_inv：V_ac = 162.63 kV（线对地 rms），V_inv = 484.00 kV，f_ac = 60 Hz，a = 1.12（Y-Y 网/阀匝比），x_sc = 0.1 p.u.，α = 15°，L_ac = 100 mH，L_s = 350 mH，R_dc = 5 Ω | Fig. 10：阀压 v（-300–100 kV）与阀流 i（纵轴印 `i/kA`、刻度 0–800）主体准确，但启 CDA 后换相仍现非物理尖峰 | Fig. 11：基于 [1] 模型叠加 CSSC，阀压/阀流主体同 EMTP，换相非物理电流尖峰消失 |

**原稿口径与印刷注记**：Fig. 10/11 阀流纵轴印 `i/kA`（刻度 0–800），正文未单列标称电流 [pdf:p6 Fig. 10–11]；Fig. 7/8 门极纵轴标 `Pulse length`（-1, 0, 1）[pdf:p5 Fig. 7–8]；第二作者题下作 `Luis Linares`，脚注与简介作 `Luis R. Linares` [pdf:p1] [pdf:p7]；排版瑕疵：右栏将 Δt 误印为 Δ/t 且 Fig. 1 拼作 `perform intializations` [pdf:p2]，结论将 "change of structure" 误印为 "charge of structure" [pdf:p6]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 印刷页与定位 | 展示内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| [pdf:p1] | p.586；题名、脚注、Sec. I–II | IEEE TPWRS 2000 正式版（EDF/UBC，收稿 1998-08-13、修订 1999-01-26）；EMTP 恒定步长与异步开关延迟 | 核对元数据与问题原话 |
| [pdf:p2] | p.587；Fig. 1、Sec. II-B–IV-A | 基本 EMTP 流程图（Fig. 1）；SPICE [8]、插值回溯 [9]、NETOMAC [10] 实时局限；CSSC 插值起段 | 对照 Fig. 1/2；查既有局限与 Δ/t 错印 |
| [pdf:p3] | p.588；Fig. 2、Sec. IV-A–C、V | CSSC 流程图（Fig. 2）；外推重同步；对比 [9] 开销；后向欧拉 vs. 梯形法；Δt = 50 μs 与 MicroTran+CDA | 直看 Fig. 2 分支与后向欧拉论证 |
| [pdf:p4] | p.589；Fig. 3–5、Sec. V-A–B | 算例 1 拓扑（Fig. 3）与参数（文本层缺失）；EMTP 尖峰（Fig. 4）vs. CSSC 无尖峰（Fig. 5）；算例 2 参数 | 核对算例 1 参数真值与 Fig. 4/5 尖峰 |
| [pdf:p5] | p.590；Fig. 6–9、Sec. V-B–C | 算例 2 拓扑（Fig. 6）、EMTP 断流（Fig. 7）vs. CSSC 续流（Fig. 8）；算例 3 拓扑（Fig. 9）与参数（文本层缺失） | 核对强迫换相波形与 HVDC 拓扑/参数 |
| [pdf:p6] | p.591；Fig. 10–11、Sec. V-C–VI、Refs. [1]–[14] | 算例 3 EMTP 尖峰（Fig. 10）vs. CSSC 消峰（Fig. 11）；结论；早期 EMTP/实时仿真引文 [1]–[14] | 直看 Fig. 10/11 消峰与 `i/kA` 轴标签 |
| [pdf:p7] | p.592；Refs. [15]–[16]、作者简介 | UBC OVNI 报告 [15] 与 EDF ARENE HVDC 报告 [16]；五位作者履历 | 追溯 CSSC 原型出处与作者背景 |
