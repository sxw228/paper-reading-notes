# Waveform-Feature-Driven Diagnosis and Physics-Constrained Self-Correction of Representative EMT Component Implementation Faults: A Multi-Agent Feasibility Study

**作者**：Jieran Zhang, Jie Zhang, Pan Wu, Jin Xu, Keyou Wang
**出处**：Sensors (MDPI), Vol. 26, Issue 18, Art. 5789
**年份**：2026
**DOI**：10.3390/s26185789
**Zotero key**：YWMCDQ3P

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

论文针对白盒电磁暂态（EMT）自定义元件实现与黑盒厂商参考元件之间的行为不一致（初始化、开关事件逻辑、历史状态更新缺陷），将参考模型验证建模为闭集波形引导诊断与受约束源码修复问题，而非逆向重建黑盒专有模型 [pdf:p1–p4 Sec. 1–2.1]。方法结合全局、局部窗口与事件级波形特征及源码审查，从预定义假设集 $H=\{h_{\text{none}}, h_{\text{init}}, h_{\text{event}}, h_{\text{history}}, h_{\text{expert}}\}$ 选择机理，证据不足时弃权转人工专家审查 [pdf:p3 Sec. 2.1]（动作映射见 [pdf:p8 Table 3]）。

系统以多智能体双闭环架构实现可追溯闭环（图 1、图 2）：Observer 对齐波形并提取 FSV 启发式特征与事件指标；Reasoner 推理故障机理并生成源码补丁；Executor 执行编译与仿真；确定性规则评估模块实施三重门禁——编译可行性 $\Gamma(C)=1$、案例行为一致性 $\Gamma_{\text{beh}}(C)=1$ 与适用性感知静态审计 $A(C)=\text{Pass}$ [pdf:p4–p5 Sec. 2.2–3.2]。内环消解编译错误，外环用波形特征与 6 条静态审计规则 R1–R6（状态连续性、离散化与快照一致性、事件一致性、捷径抑制、初始化闭合、声明约束一致性）筛除可编译但违背物理/离散化契约的补丁 [pdf:p5 Sec. 3.2]（规则详见 [pdf:p7 Table 1]）。

精确边界与未报告项：
- **证据范围**：3 个工程案例（InvSqrt、单相断路器、VARRL）、VARRL 案例内变体扩展及 10 候选离线审计挑战集仅提供机理级可行性与初步规则覆盖证据，不构成行业故障频率、独立分类准确率、通用规则充分性或形式化验证 [pdf:p1 Abstract]（亦见 [pdf:p18 Sec. 5.4] 与 [pdf:p20 Sec. 7]）。
- **半自动执行**：归档轨迹中的 RTDS 编译、仿真与波形导出均为人工辅助，未验证全自动 GUI 控制可靠性 [pdf:p4 Sec. 2.3]（复现说明见 [pdf:p9 Sec. 4.1]）。
- **能力边界**：VARRL 耦合滤波、速率限幅、诺顿电导与历史电流更新，当前修复仅达工程可用缓解（残余 RMS 相对差约 0.1%）；单条件测试会漏检休眠缺陷，且低参考波形误差可能源于误差偶然抵消（X1 在 R+L 阶跃下 GDM 更低但违反 R2 被拒） [pdf:p16 Sec. 5.3.2]（讨论见 [pdf:p19 Sec. 6.4–6.5]）。
- **未报告项**：未系统归档失败轨迹，无修复成功率、多种子 LLM 统计、单智能体基线对比、跨平台验证及认证 IEEE Std 1597.1 FSV 工具结果；挑战集中新候选仅通过编译检查，未在 RTDS 动态运行 [pdf:p10–p11 Sec. 4.3–4.4]（局限汇总见 [pdf:p19 Sec. 6.6]）。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：诊断映射 $D:(\Phi^{(j)}, C, u_j)\to h\in H$，受约束修复目标为 $C^*=\arg\min_{C\in\mathcal{C}}\mathcal{L}_{\text{wave}}(S_{\text{ref}}, S_{\text{sim}}(C))$，满足 $\Gamma(C)=1,\ \Gamma_{\text{beh}}(C)=1,\ A(C)=\text{Pass}$ [pdf:p3–p4 Eq. (1)–(3)]。FSV 启发式分解采用 21 点中心滑窗 $x_{\text{low}}(k)=\text{MA}_{21}\{x(k)\}$、$x_{\text{high}}(k)=x(k)-x_{\text{low}}(k)$，归一化尺度 $s=\max(\sqrt{\frac{1}{N}\sum_{k=1}^{N} r^2(k)}, 10^{-12})$，定义 $\text{ADM}=\frac{\sqrt{\frac{1}{N}\sum(r_{\text{low}}-c_{\text{low}})^2}}{s}$、$\text{FDM}=\frac{\sqrt{\frac{1}{N}\sum(r_{\text{high}}-c_{\text{high}})^2}}{s}$、$\text{GDM}=\sqrt{\text{ADM}^2+\text{FDM}^2}$，事件级指标 $E_{\max}=\max_k|r(k)-c(k)|$ [pdf:p6 Eq. (4)–(9)]。6 条规则输出 $A_i(C)\in\{\text{Pass},\text{Reject},\text{N/A},\text{Unresolved}\}$：任一 Reject 则拒，无 Reject 且有 Unresolved 则转 Expert review，否则 Pass [pdf:p7 Eq. (10)–(11)]。VARRL 梯形离散化诺顿等效为 $i^{(k)}=G^{(k)}v^{(k)}+I_{\text{hist}}^{(k)}$，$G^{(k)}=\frac{1}{R_{\text{f}}^{(k)}+2L_{\text{f}}^{(k)}/\Delta t}$，$I_{\text{hist}}^{(k)}=G^{(k)}[v^{(k-1)}+(\frac{2L_{\text{f}}^{(k)}}{\Delta t}-R_{\text{f}}^{(k)})i^{(k-1)}]$，一阶滤波 $y^{(k)}=\frac{(1-\alpha)y^{(k-1)}+\alpha(x^{(k)}+x^{(k-1)})}{1+\alpha}$（$\alpha=\frac{\Delta t}{2T}$），速率限幅 $|L_{\text{f}}^{(k)}-L_{\text{f}}^{(k-1)}|\le dL\Delta t$ [pdf:p13–p14 Eq. (12)–(18)]。

**实验配置**：RTDS NovaCor 与 RSCAD FX 2.3 CBuilder；步长 $\Delta t=50\,\mu\text{s}$；DeepSeek-V3.2-Reasoner API（temperature=0.0，max tokens=8192）与 mini-sweagent 1.17.4 [pdf:p8 Sec. 4]（工具链版本见 [pdf:p10 Sec. 4.2–4.3]）。InvSqrt 为 4000 点（0.2 s）；断路器 230.0 kV、$r_{\text{off}}=10^6\,\Omega$、$r_{\text{on}}=0.1\,\Omega$、$\text{holdi}=0\,\text{kA}$、20,000 点；VARRL 230.0 kV、$R_{\text{init}}=1.0\,\Omega$（0.01–100 $\Omega$）、$L_{\text{init}}=0.05\,\text{H}$（0.01–0.1 H）、$dL=0.5\,\text{H/s}$ [pdf:p11–p13 Sec. 5.1–5.3]。VARRL 扩展实验含 5 条支路（REF、C0、X1 混合电感快照、X2 参数滞后一步、X3 旁路 $dL$ 限幅），测恒定参数（0.2 s/4000 点）与 $t=2.0\,\text{s}$ 阶跃（R、L、R+L，2.5 s/50,000 点，窗口 $t\in[2.0,2.2]\,\text{s}$ 共 4001 点） [pdf:p9–p10 Sec. 4.2]。

| 案例 / 集合 | 缺陷或变体 | 核心量化结果 | 审计 / 状态 |
| :--- | :--- | :--- | :--- |
| InvSqrt | $t=0$ 首步初始化失配 | GDM 0.023705→0；$E_{\max}$ 0.5→0（仅首点非零） [pdf:p9 Table 4]（详见 [pdf:p11 Sec. 5.1]） | 已修复 |
| 单相断路器 | 过零开断历史值错位 | $E_{\max}$ 0.950469 A（$t=0.50075\,\text{s}$）→0；全局 GDM 0.000423→0；局部 101 点窗 FDM 0.005180（12.6 倍） [pdf:p9 Table 4]（详见 [pdf:p12–p13 Table 5]） | 已修复（20,000 点仅 2 点非零） |
| VARRL | 耦合滤波/限幅/历史更新 | 三相 RMS 相对差 8.762%/18.522%/16.858%→0.098%/0.099%/0.099%；残余 GDM 0.000979（FDM 0.000007） [pdf:p9 Table 4]（详见 [pdf:p16 Sec. 5.3.1]） | 工程可用缓解 |
| VARRL X1 | 混合电感快照 | R 阶跃休眠；L 阶跃 RMS 0.02749%；R+L 阶跃 GDM 0.011782 < C0（0.012893，比值 0.9138） [pdf:p16 Table 6] | Reject（违反 R2） [pdf:p17 Table 7] |
| VARRL X2 | 诺顿参数滞后一步 | R 阶跃 RMS 0.01831%（比值 1.0175）；L 阶跃 0.000551%（比值 0.9998，不可分） [pdf:p16 Table 6] | Unresolved→Expert review [pdf:p17 Table 7] |
| VARRL X3 | 旁路电感速率限幅 | R 阶跃休眠；L 阶跃 RMS 0.89515%（比值 6.4508）；R+L 阶跃 12.82109%（比值 10.0591） [pdf:p16 Table 6] | Reject（违反 R6） [pdf:p17 Table 7] |
| 10 候选挑战集 | 3 重构 + 6 违规 + 1 欠定义 | 10/10 通过 CBuilder 编译；60 项评估全解析；重复运行字节一致 [pdf:p17–p18 Table 8] | 3 Pass / 6 Reject（R1–R6）/ 1 Expert review |

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 定位（章节 / 公式 / 图表） | 回查价值 |
| :--- | :--- | :--- |
| p1 | 题名、作者单位、元数据、摘要、Sec. 1 [pdf:p1 Abstract] | 核对作者、DOI 与摘要数据 |
| p2 | Sec. 1 行业背景（NERC/CIGRE）与研究缺口 [pdf:p2 Sec. 1] | 核对研究定位与相关工作 |
| p3 | Sec. 1 贡献；Sec. 2.1 Eq. (1)–(2) [pdf:p3 Sec. 2.1] | 核对假设集 $H$ 与诊断映射 |
| p4 | Sec. 2.1 Eq. (3)；Sec. 2.2–2.4，Fig. 1 系统架构 [pdf:p4 Fig. 1] | 回查优化目标与四智能体框图 |
| p5 | Sec. 3.1–3.2 平台与双闭环，Fig. 2 流程图 [pdf:p5 Fig. 2] | 回查编译内环与审计外环流程 |
| p6 | Sec. 3.3 Eq. (4)–(9) FSV 启发式与事件指标 [pdf:p6 Sec. 3.3] | 核对 21 点滑窗 ADM/FDM/GDM 公式 |
| p7 | Sec. 3.4 Eq. (10)–(11)，Table 1–2 规则与适用矩阵 [pdf:p7 Table 1] | 回查 R1–R6 契约与元件适用性 |
| p8 | Sec. 3.5 Table 3 诊断动作表；Sec. 4 实验配置 [pdf:p8 Table 3] | 核对 LLM 配置与机理动作映射 |
| p9 | Sec. 4.1 复现边界，Table 4 三案例汇总；Sec. 4.2 [pdf:p9 Table 4] | 核对三案例指标与人机边界 |
| p10 | Sec. 4.2 节点映射；Sec. 4.3 挑战集；Sec. 4.4 轨迹 [pdf:p10 Sec. 4.2] | 核对 N1–N15 映射与 API 调用数 |
| p11 | Sec. 5.1 InvSqrt，Fig. 3 拓扑，Fig. 4(A) 修复前波形 [pdf:p11 Fig. 3] | 核对 InvSqrt 拓扑与 $t=0$ 脉冲 |
| p12 | Fig. 4(B) 修复后波形；Sec. 5.2 断路器，Fig. 5 拓扑 [pdf:p12 Fig. 5] | 核对断路器拓扑参数与 2 点误差 |
| p13 | Fig. 6 断路器波形，Table 5 局部窗；Sec. 5.3 Eq. (12)–(13) [pdf:p13 Table 5] | 核对局部 FDM 放大与 VARRL 方程 |
| p14 | Sec. 5.3.1 Eq. (14)–(18) 离散化，Fig. 7 VARRL 拓扑 [pdf:p14 Fig. 7] | 核对诺顿/滤波/限幅公式与拓扑 |
| p15 | Sec. 5.3.1 死区捷径拒绝；Fig. 8 三相电压波形 [pdf:p15 Fig. 8] | 回查死区拒绝原因与三相放大图 |
| p16 | Sec. 5.3.1 残余误差；Sec. 5.3.2 Table 6 变体对比 [pdf:p16 Table 6] | 核对 X1–X3 激活与可分性精确值 |
| p17 | Sec. 5.3.2 REF–C0 基线，Table 7 VARRL 审计结果 [pdf:p17 Table 7] | 核对工况依赖基线与审计依据 |
| p18 | Sec. 5.4 Table 8 挑战集；Sec. 5.5 敏感性；Sec. 6.1–6.2 [pdf:p18 Table 8] | 核对 10 候选名称与编译/审计结论 |
| p19 | Sec. 6.3–6.6 讨论、行为预言机不足、边界与局限 [pdf:p19 Sec. 6.6] | 核对作者自述局限与未验证项 |
| p20 | Sec. 6.6 未来工作；Sec. 7 结论；资助与数据声明 [pdf:p20 Sec. 7] | 核对结论、资助编号与开源边界 |
| p21 | 利益冲突；References [1]–[18] [pdf:p21 References] | 查证 EMT、NERC 与 APR 文献 |
| p22 | References [19]–[27] 与免责声明 [pdf:p22 References] | 查证 FSV、IEEE 1597.1 与 CBuilder 文献 |
