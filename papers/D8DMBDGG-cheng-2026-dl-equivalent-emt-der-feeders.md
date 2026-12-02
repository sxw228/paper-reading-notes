# Deep Learning based Equivalent Electromagnetic Transient Model for Distribution Feeders with High Penetration of Distributed Energy Resources

**作者**：Zheyuan Cheng, Srinidhi Narayanan, Bin Wang, Bradley Marszalkowski, Slava Maslennikov, Mingguo Hong, Qiang Zhang, Juergen Holbach, Xiaochuan Luo, Tongxin Zheng
**出处**：2026 IEEE Power & Energy Society General Meeting (PESGM)
**年份**：2026
**DOI**：10.1109/PESGM58988.2026.11693161
**Zotero key**：D8DMBDGG

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：高比例逆变器型分布式能源（DER）接入配电网后，配电馈线在输电网故障下因各节点电压跌落不同、厂商黑盒控制策略差异及并网标准（IEEE 1547-2003 与 IEEE 1547-2018）不同，会出现不一致的低电压穿越（LVRT）与部分脱网行为，并通过输配（T&D）接口影响输电级动态特性 [pdf:p1 Sec. I]。作者指出，在商业 EMT 软件中同时对输电网、配电网及全部厂商黑盒逆变器做详细仿真的计算代价过高；而既有深度学习等效模型多局限于相量域准稳态，或仅针对单个光伏电站的稳态工况，缺少覆盖整条高渗透馈线稳态、短路暂态及部分脱网行为的时域 EMT 等效模型 [pdf:p1–p2 Sec. I]。

**两阶段物理引导 DNN 机制与集成流程**：模型以跟网型（grid-following）逆变器可等效为压控电流源为物理前提，在馈线首端（T&D 接口）采用串联两阶段循环神经网络 [pdf:p3 Sec. IV-A–IV-B, Fig. 2]：
- **Stage-1（GRU 脱网容量预测）**：以馈线首端正序电压幅值 $V_{1M}(t)$、负序电压幅值 $V_{2M}(t)$ 及故障持续时间 $\mathrm{FLT}_{\mathrm{Timer}}(t)$ 为输入，预测脱网 DER 容量 $\mathrm{TIRP}_{\mathrm{MVA}}(t)$（Fig. 2 标注为 `TripMVA(t)`）[pdf:p3 Sec. IV-B, Fig. 2]。作者说明，正序电压用于捕捉全部 DER 脱网，负序电压用于辅助识别单相 DER 脱网；此前直接输入三相瞬时余弦电压效果不理想，改用正/负序电压幅值后解决 [pdf:p3 Sec. IV-B]、[pdf:p4 Sec. IV-C.3]。
- **Stage-2（LSTM 三相电流预测）**：以馈线首端三相瞬时电压 $V_A(t),V_B(t),V_C(t)$、$\mathrm{FLT}_{\mathrm{Timer}}(t)$ 及 Stage-1 输出的 $\mathrm{TIRP}_{\mathrm{MVA}}(t)$ 为输入，预测三相瞬时电流 $I_A(t),I_B(t),I_C(t)$ [pdf:p3 Sec. IV-B, Fig. 2]。作者说明，在早期单阶段 LSTM（专利 [8]）基础上加入故障持续时间与脱网容量后，改善了部分脱网及此前故障后 MAPE $\ge 10\%$ 的问题 [pdf:p4 Sec. IV-C.3]。
- **训练数据筛选优化**：仅用正常工况训练时 $N-1$ 工况精度差，且孤立参数空间内部点出现 $\ge 20\%$ MAPE；通过纳入 $N-1$ 工况并挑选代表性故障母线（如 Bus 1, 5, 6, 9, 13）覆盖三维参数空间并缩减样本规模，重训后消除边缘误差 [pdf:p4 Sec. IV-C.3]、[pdf:p5 Fig. 6]。
- **PSCAD 联合仿真集成**：四步流程为（1）MATLAB Simulink 构建与训练 DNN；（2）MATLAB Embedded Coder 生成优化 C/C++ 代码；（3）封装外部应用；（4）PSCAD 配置原生共享内存联合仿真接口与压控电流源电气接口 [pdf:p4–p5 Sec. V]。共享内存通信开销典型值 $1\text{–}2\,\mu\text{s}$，可将 PSCAD 步长提至 $500\,\mu\text{s}$（对齐训练数据分辨率）[pdf:p5 Sec. V]。

**精确边界与未报告项**：
- **已验证前提**：明确仅适用于跟网型（grid-following）DER [pdf:p3 Sec. IV-A]；固定于单一 T&D 基准（IEEE 14-bus + IEEE 34-bus，含 SMA 与 ELECTRANIX 提供的黑盒逆变器模型）[pdf:p2 Sec. II, Fig. 1]、[pdf:p5 Acknowledgment]。
- **声称与统计口径差异**：作者称达“近实时（near real-time）”且提速约 30 倍（对照 96 核 PSCAD 并行约 $29\ \text{s}/\text{仿真秒}$ vs 联合仿真约 $1\ \text{s}/\text{仿真秒}$）[pdf:p1 Abstract]、[pdf:p3 Sec. III-B]、[pdf:p5 Sec. V]；摘要称误差通常低于 4% [pdf:p1 Abstract]，Sec. IV-C.2 报告 360/400 案例整体 MAPE $<4\%$、故障后中位 MAPE 比整体中位数略高 1% [pdf:p4 Sec. IV-C.2]，结论写作“average MAPE of 4%” [pdf:p5 Sec. VI]。
- **未报告项**：全文无编号数学公式；正文与 Fig. 2 均未披露 GRU/LSTM 的层数、隐藏单元数、激活函数、损失函数与训练超参数；未报告 Stage-2 训练时长、整体/故障后中位 MAPE 的精确绝对值、联合仿真宿主机 CPU 配置、外部 C/C++ 单步推理耗时、闭环稳定性分析，以及构网型（GFM）逆变器、馈线重构或光伏出力/负荷变化泛化测试 [pdf:p1–p5 全文]。

## 2. 关键公式、实验配置与核心量化表

**变量与误差定义**：全文无编号数学公式 [pdf:p1–p5 全文]。Stage-1 GRU 输入 $[V_{1M}(t),V_{2M}(t),\mathrm{FLT}_{\mathrm{Timer}}(t)]$（标幺值与秒），输出 $\mathrm{TIRP}_{\mathrm{MVA}}(t)$（MVA）；Stage-2 LSTM 输入 $[V_A,V_B,V_C,\mathrm{FLT}_{\mathrm{Timer}},\mathrm{TIRP}_{\mathrm{MVA}}]$，输出三相电流 $[I_A,I_B,I_C]$（标幺值）[pdf:p3 Sec. IV-B, Fig. 2]。Stage-1 MAPE 定义为逐点绝对误差除以总 DER 容量（MVA）后对整条时间序列取平均 [pdf:p3 Sec. IV-C.1]；Stage-2 MAPE 归一化分母未显式写出。

| 配置维度 | 精确参数与原文依据 |
| :--- | :--- |
| 基准拓扑与接口 | 输电网 IEEE 14-bus + 配电网 IEEE 34-bus；馈线首端（34-bus 的 BUS-1）接入 14-bus 的 BUS-13 作为附加负荷 [pdf:p2 Sec. II, Fig. 1] |
| DER 配置与标准 | 单相 DER：10 处，每处 3 台独立控制单相逆变器共 $50\ \text{kVA}$（总计 $500\ \text{kVA}$，均按 IEEE 1547-2003）；三相 DER：3 处，每处 2 台独立控制三相逆变器共 $1\ \text{MVA}$（总计 $3\ \text{MVA}$，每处 30% 按 1547-2003、70% 按 1547-2018）；全馈线总 DER 容量 $3.5\ \text{MVA}$ [pdf:p2 Sec. II, Fig. 1] |
| 场景与故障矩阵 | 共 1,200 场景（$13\ \text{GB}$）：正常 + 3 种近接口 $N-1$ 开断（Bus 12–13、6–13、13–14）各 300 场景；14 个故障母线；4 类故障（AG、BC、ABC、CAG）；随机起始角 $0^\circ$–$90^\circ$；10 种持续时间（5 cycles、0.25–2.5 s）[pdf:p2 Sec. III-A] |
| 详细仿真基线 | 96 核高性能机 PSCAD 解耦并行：主网单核 $50\,\mu\text{s}$，各黑盒逆变器分核按厂商要求为 $16.67\,\mu\text{s}$ 与 $20\,\mu\text{s}$；耗时约 $29\ \text{s}/\text{仿真秒}$ [pdf:p3 Sec. III-B] |
| 训练软硬件与划分 | MATLAB 2024a，NVIDIA RTX A5000 (24 GB)；800 训练（66.67%）/ 400 测试（33.33%）；数据分辨率 $500\,\mu\text{s}$ [pdf:p3 Sec. IV-C]、[pdf:p5 Sec. V] |

| 评估对象 / 指标 | 原文报告数值 | 来源定位 |
| :--- | :--- | :--- |
| Stage-1 GRU 训练耗时 | 1 小时 22 分钟 | [pdf:p3 Sec. IV-C.1] |
| Stage-1 GRU 测试集误差（400 案例） | 平均 MAPE 0.81%；360/400 案例 $<3\%$；最差约 7% | [pdf:p3 Sec. IV-C.1]、[pdf:p4 Fig. 3] |
| Stage-2 LSTM 整体与故障后误差（400 案例） | 360/400 案例整体 MAPE $<4\%$，少数边缘案例 5%–10%；故障后中位 MAPE 较整体中位数高约 1%（仅绘直方图，未报精确中位数值） | [pdf:p4 Sec. IV-C.2, Fig. 4] |
| Fig. 5 不对称 LVRT 单例累计 MAPE | 图中标题标示 Cumulative MAPE 2.78（%） | [pdf:p5 Fig. 5] |
| PSCAD 联合仿真速度与通信开销 | 共享内存开销 $1\text{–}2\,\mu\text{s}$；步长升至 $500\,\mu\text{s}$；约 $1\ \text{s}/\text{仿真秒}$（提速约 30 倍） | [pdf:p5 Sec. V]、[pdf:p1 Abstract] |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与图/表定位 | 页面核心内容 | 何时值得回查原页 |
| :---: | :--- | :--- | :--- |
| p1 | [pdf:p1 Abstract, Sec. I] 题名、单位、Abstract、Sec. I | 会议出处、DOI、研究动机、两阶段 DNN 摘要指标与相量域综述（[1]–[6]） | 核对 Quanta Technology / ISO New England 单位与摘要口径 |
| p2 | [pdf:p2 Sec. I–III-A, Fig. 1] 贡献、Sec. II、Fig. 1、Sec. III-A | 四项贡献、IEEE 14+34 拓扑与 DER 空间分布（Fig. 1）、1,200 场景故障矩阵 | 核对 10 处单相/3 处三相 DER 节点位置与容量配置 |
| p3 | [pdf:p3 Fig. 2, Sec. III-B–IV-C.1] Fig. 2、Sec. III-B–IV-C.1 | 两阶段 GRU+LSTM 框图（无层数细节）、96 核 $29\ \text{s}/\text{s}$ 基线、训练硬件与 Stage-1 结果 | 核对输入输出信号定义与 96 核并行多步长设置 |
| p4 | [pdf:p4 Fig. 3–4, Sec. IV-C–V] Fig. 3–4、Sec. IV-C.1–V | Stage-1 误差直方图与 3 例脱网轨迹（Fig. 3）、Stage-2 整体与故障后误差直方图（Fig. 4）、两项排障经验、Embedded Coder 集成前两步 | 核对 Fig. 3 阶跃与平滑脱网差异、Fig. 4 直方图分布与 Sec. IV-C.3 排障依据 |
| p5 | [pdf:p5 Fig. 5–6, Sec. V–VI] Fig. 5–6、Sec. V–VI、致谢、文献 | 不对称 LVRT 电压/电流/MAPE/脱网容量对比（Fig. 5）、三维参数空间采样覆盖散点图（Fig. 6）、$1\text{–}2\,\mu\text{s}$ 共享内存与 $500\,\mu\text{s}$ 提速、致谢 SMA/ELECTRANIX | 核对 Fig. 5 瞬时误差尖峰与累计 MAPE 2.78、Fig. 6 边缘点与黑盒厂商来源 |
