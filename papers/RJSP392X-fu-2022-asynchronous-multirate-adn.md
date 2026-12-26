# Asynchronous multi-rate method of real-time simulation for active distribution networks

**作者**：Hao Fu, Peng Li, Xiaopeng Fu, Zhiying Wang, Jinyue Yan, Jianzhong Wu, Chengshan Wang
**出处**：IET Renewable Power Generation（Vol. 17, pp. 150–161）
**年份**：2023
**DOI**：10.1049/rpg2.12500
**Zotero key**：RJSP392X
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大规模有源配电网（ADN）接入大量分布式电源（DG）与储能后，系统规模扩大且动态时间尺度跨度变宽，微秒级实时电磁暂态（EMT）仿真面临计算负担与实时性的冲突 [pdf:p1 Sec. 1]。现有同步多速率（SMR）算法要求解耦子系统步长成正整数倍，并在主/子同步时刻联立求解，在有限硬件资源下难以兼顾各子系统最优精度步长、步长整数倍协调及多板灵活扩展 [pdf:p1–p3 Sec. 1–2.1]。

### 方法机制
1. **基于 Bergeron 线路模型（BLM）的异步多速率（AMR）解耦**：利用无源稳定的 BLM 将 ADN 解耦为 $M$ 个完全分布式自更新子系统，步长比满足任意正实数关系（$\Delta t_m/\Delta t_n \in \mathbb{R}^+$），无需在同步点全网联立求解 [pdf:p2–p4 Sec. 2.1–2.2]。若接口线路长度与传播延迟 $\tau_{mn}$ 不匹配，则对长线插入分割节点或调整短线电容以匹配长度 $d_{mn}$ [pdf:p3 Sec. 2.2]。BLM 历史电流源拆为无交互本地项 $i'_m$ 与跨子系统交互项 $i''_m$ [pdf:p3–p4 Eq. (4)–(6)]。
2. **考虑传播延迟裕度（PDM）的线性插值接口**：对快慢双向接口变量均采用线性插值估算时延值，同时发挥低通滤波作用以抑制采样率转换混叠误差 [pdf:p4 Sec. 2.3]。为满足实时性，提出 PDM > 0 不等式约束 Eq. (8)，确保插值所需相邻步长数据在邻接子系统调用前已求解，并取最小满足延迟以兼顾精度与稳定性 [pdf:p4 Fig. 3] [pdf:p4 Eq. (8)]。数据接收与插值模块采用同步更新策略，依据步长编号 $p_{mn}$ 与插值系数 $c_m$ 在线预测并缓存插值点 [pdf:p5 Fig. 5] [pdf:p5 Eq. (9)–(10)]。
3. **多 FPGA 硬件架构、时钟同步与通道复用通信**：基于 3 块 Intel Stratix V FPGA 与上位机搭建实时平台，每板独立运行一子系统（含全局控制、电气系统、控制系统及 I/O 适配器），经 2.5 Gbps 全双工光纤互联 [pdf:p5–p7 Sec. 3.1] [pdf:p6 Fig. 6] [pdf:p7 Fig. 7]。AMR 接口以流水线方式集成于电气系统模块，配延时链对齐电压与系数 ROM 读出，经 RAM/FIFO 与插值单元计算历史电流 [pdf:p6 Sec. 3.2] [pdf:p7 Fig. 7]。为消除多板独立晶振漂移，由主 FPGA 按间隔 $\Delta t_{\min}$（通常为各步长最大公约数）发送同步信号 `sync_sig` 与启动信号 `sta_sync_sig`，并对主板及桥接板施加传输延迟补偿以保证同时启动 [pdf:p6–p7 Sec. 3.3] [pdf:p7 Fig. 8]。通信层实现仿真与通信并行，并以时间窗时分复用使同步信号与接口变量共享收发通道；数据包头附专用消息以触发异步数据接收 [pdf:p7–p8 Sec. 3.4] [pdf:p7 Fig. 8]。

### 精确边界条件
- **已验证范围**：在 3 块 Stratix V FPGA 平台上验证改进 IEEE 123 节点 ADN 的两个配置（Case I：1 台 PV + 1 台永磁直驱风机 PMSG-WECS；Case II：2 台 PV + 1 台 PMSG-WECS），涵盖 PV 出口单相接地故障（Case I）、PV 上游馈线两相短路故障（Case II）及风速 12 m/s 降至 10 m/s 暂态 [pdf:p8 Sec. 4.1] [pdf:p9 Fig. 10]；对照同平台 SMR（24/8/4 µs）与离线 PSCAD/EMTDC（单步长 3 µs） [pdf:p8 Sec. 4.2–4.3]。
- **显式前置条件**：依赖具备足够传播延迟的 BLM 线路解耦（长线插分节点或短线调电容），且 $\tau_{mn}$ 须满足 Eq. (8)（PDM > 0） [pdf:p3–p4 Sec. 2.2–2.3]；异步运行仍需主从时钟同步信号 `sync_sig` 基准化，且数据包须在时间窗内发完，否则顺延至下一窗口 [pdf:p6–p7 Sec. 3.3–3.4]。
- **本文未涵盖或未报告**：
  - 理论数值稳定性分析：结论明确将其列为未来研究方向 [pdf:p10 Sec. 5]。
  - 硬件时序细项：原文未报告 FPGA 系统时钟频率、光纤单跳实测延时、同步延迟补偿纳秒值及多跳桥接同步实测 [pdf:p6–p8 Sec. 3–4]。
  - 建模与工况边界：PV 采用伴随离散电路（ADC）模型、WECS 背靠背变流器采用开关函数（SF）模型，且 PV 与 PMSG 用单精度浮点，而 PSCAD/EMTDC 开关采用二值电阻模型 [pdf:p8 Sec. 4.1] [pdf:p10 Sec. 4.3]；原文未报告开关频率及慢/快步长比大于 8 时的误差扫描 [pdf:p10 Sec. 5]。
  - 扩展实测：虽提出即插即用（PnP）与桥接扩展构想，但实验仅限 3 块 FPGA，未报告 4 板及以上级联或热插拔实测 [pdf:p6 Sec. 3.1] [pdf:p8 Sec. 4.1]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量定义
| 编号 | 数学表达式 | 物理含义与关键变量 | 源页 |
|---|---|---|---|
| Eq. (1)–(2) | $G_{\rm ADN}v_{\rm ADN}(t) = i_{\rm ADN}(t) - \hat{i}_{\rm ADN}(t-\Delta t_{\rm ADN})$；$d_{mn} = \tau_{mn}/\sqrt{L'_{mn}C'_{mn}}$ | ADN 离散节点方程及 BLM 传播延迟 $\tau_{mn}$ 对应的线路匹配长度 $d_{mn}$ | [pdf:p3 Eq. (1)–(2)] |
| Eq. (3)–(6) | $G_m v_m(t) = i_m(t) - \hat{i}_m(t-\Delta t_m) - i'_m(t-\tau_m) - i''_m(t-\tau_m)$；$\hat{i}_{{\rm BLM},m} = i'_m + i''_m$ | 子系统 $m$ 解耦节点方程；$i'_m$ 为本侧无交互项（系数 $D_t^1, D_t^3$），$i''_m$ 为邻侧交互项（系数 $D_t^2, D_t^4$，见文献 19） | [pdf:p3–p4 Eq. (3)–(6)] |
| Eq. (7) | $i''_m(t-\tau_{mn}) = i''_m(t-\hat{t}') + \frac{i''_m(t-\hat{t}'')-i''_m(t-\hat{t}')}{\Delta t_m}(\hat{t}'-\tau_{mn})$（$i''_n$ 同理） | 接口变量线性插值；核对页图：$\hat{t}'=\lceil \tau_{mn}/\Delta t_m \rceil \Delta t_m$，$\hat{t}''=\lfloor \tau_{mn}/\Delta t_m \rfloor \Delta t_m$，$t', t''$ 对 $\Delta t_n$ 同理 | [pdf:p4 Eq. (7)] |
| Eq. (8) | $(k_n-1)\Delta t_n > \lceil (k_n\Delta t_n-\tau_{mn})/\Delta t_m \rceil \Delta t_m$（$\forall k_n=2..J$）；对 $k_m=2..H$ 对称成立 | 实时传播延迟约束（PDM > 0）；$J, H$ 为 $\Delta t_n, \Delta t_m$ 最小公倍数内各自步数（文本提取漏 $\Delta$，以页图为准） | [pdf:p4 Eq. (8)] |
| Eq. (9)–(10) | $p_{mn} = \lceil (k_m\Delta t_m-\tau_{mn})/\Delta t_n \rceil$；$c_m = \bmod((k_m\Delta t_m-\tau_{mn})/\Delta t_n)/\Delta t_n$ | 数据接收与插值模块的在线索引步数 $p_{mn}$ 与插值系数 $c_m$ | [pdf:p5 Eq. (9)–(10)] |

### 实验配置与算例参数
- **硬件平台**：上位机 + 3 块 Intel Stratix V 5SGSMD5K2F40C2N 开发板（每板 4 路 2.5 Gbps 全双工光纤） + QSFP-SFP 适配器 + DA 转换器 + Tektronix 示波器 [pdf:p6 Sec. 3.1] [pdf:p6 Fig. 6] [pdf:p9 Fig. 10]。
- **测试系统与工况**：改进 IEEE 123 节点系统解耦为配网主网、WTG（Line 67–97 解耦）与 PV（Line 76–77 解耦）3 个子系统，各占 1 块 FPGA [pdf:p8 Sec. 4.1] [pdf:p8 Fig. 9]。Case I（节点 82 接 1 台 PV + WECS）3.0 s 发生 PV 并网点 A 相接地故障；Case II（节点 79、82 各 1 台 PV + WECS）3.0 s 发生 PV 上游馈线 A-B 相间故障，均于 0.3 s 后切除；两算例 4.2 s 风速均由 12 m/s 降至 10 m/s [pdf:p8 Sec. 4.1]。
- **步长与延迟**：AMR 主网/WTG/PV 步长 22/7/3 µs，传播延迟主网-WTG 29 µs、主网-PV 26 µs；SMR 对照步长 24/8/4 µs，传播延迟 24 µs；离线基准 PSCAD/EMTDC 单步长 3 µs [pdf:p8 Sec. 4.2–4.3]。
- **口径微差注记**：Fig. 7 的 AMR 接口标 `64 bits` [pdf:p7 Fig. 7]，而 Sec. 4.3 说明 PV 与 PMSG 建模采用单精度浮点 [pdf:p10 Sec. 4.3]；Fig. 8 步长/同步间隔比记小写 $k_m, k_n$ [pdf:p7 Fig. 8]，Nomenclature 记大写 $K_m, K_n$ [pdf:p11 Nomenclature]。

### 核心量化结果（Table 1 及 Sec. 4.3–5）
| 子系统 / 指标项 | ALMs（172,600） | DSP（1,590） | RAM（39 Mbits） | 步长（AMR / SMR） | 备注与来源 |
|---|---|---|---|---|---|
| Network（Cases I & II） | 95% | 24% | 82% | 22 µs / 24 µs | 受单板 ALM 限制无法继续并行缩步长 [pdf:p8 Sec. 4.2] [pdf:p10 Table 1] |
| WTG（Cases I & II） | 98% | 17% | 33% | 7 µs / 8 µs | 含 PMSG 及 SF 变流器与控制器 [pdf:p8 Sec. 4.1] [pdf:p10 Table 1] |
| PV（Case I，1 台） | 92% | 14% | 15% | 3 µs / 4 µs | 含 ADC 变流器模型与控制器 [pdf:p8 Sec. 4.1] [pdf:p10 Table 1] |
| PV（Case II，2 台） | 93% | 32% | 47% | 3 µs / 4 µs | 时空并行架构使 ALM 与 Case I 持平，DSP 与 RAM 显著上升 [pdf:p10 Sec. 4.4] [pdf:p10 Table 1] |
| 暂态响应与精度（对 PSCAD 3 µs） | — | — | — | 慢/快比 < 8 | 故障时 Line 149-1 电流达额定 3–5 倍；降风速后 WECS 电流峰值 2.20 kA 降至 1.33 kA；作者报告节点 82 PV A 相电流相对误差 AMR 小于 SMR，且慢/快步长比 < 8 时两者均 < 0.6%（见 Fig. 10e、10j） [pdf:p8–p10 Sec. 4.3–5] [pdf:p9 Fig. 10] |

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 印刷页 | 原文资产定位 | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|---|
| [pdf:p1] | 150 | 题名、作者、Abstract、Sec. 1 | 元信息、研究动机、ADN 实时仿真挑战与 SMR 背景 | 核对作者机构、基金、卷页与立论背景 |
| [pdf:p2] | 151 | Sec. 1（续）、Sec. 2.1 | SMR 双重协调瓶颈、AMR 两大特征与贡献、步长集合定义 | 核对贡献表述与 SMR/AMR 步长关系定义 |
| [pdf:p3] | 152 | Fig. 1、Fig. 2、Sec. 2.2、Eq. (1)–(5) | SMR/AMR 时间轴对比图、BLM 等效电路图、节点方程与历史电流分解 | 核对 BLM 电路符号（$Z_{mn}, R_{mn}/4$）与 Eq. (1)–(5) |
| [pdf:p4] | 153 | Eq. (6)–(8)、Sec. 2.3、Fig. 3、Sec. 2.4 | 线性插值公式、AMR 接口与 PDM 示意图、最小延迟不等式约束 | 核对 Eq. (7)–(8) 精确符号（文本提取漏 $\Delta$）与 PDM 几何定义 |
| [pdf:p5] | 154 | Fig. 4、Fig. 5、Eq. (9)–(10)、Sec. 3.1 | AMR 总体流程框图、数据接收与插值流程图、$p_{mn}, c_m$ 公式 | 核对异步迭代调度与插值信息在线更新逻辑 |
| [pdf:p6] | 155 | Fig. 6、Sec. 3.1–3.3 | 3-FPGA 实物平台照片、接口硬件流水线流程与时钟同步原理 | 核对硬件平台实物、FPGA 型号与时钟同步延迟补偿 |
| [pdf:p7] | 156 | Fig. 7、Fig. 8、Sec. 3.4 | 平台功能架构与 AMR 接口框图（标 64 bits）、同步与时间窗通信时序 | 核对 FPGA 模块划分、ROM/RAM/FIFO 流水线与时间窗规则 |
| [pdf:p8] | 157 | Fig. 9、Sec. 4.1–4.3 | 改进 IEEE 123 节点分区图（标 Case I/II 光伏与故障点）、步长与延迟配置 | 核对解耦线路（Lines 67–97、76–77）、故障设置与步长对照 |
| [pdf:p9] | 158 | Fig. 10 (a)–(j) | Case I（a–e）与 Case II（f–j）全套波形，含示波器实拍（a）与误差曲线（e, j） | 核对示波器屏显参数、波形局部放大与误差曲线尖峰形态 |
| [pdf:p10] | 159 | Table 1、Sec. 4.3–5、Nomenclature | 3-FPGA 资源表、三点误差归因、时空并行说明、结论与变量符号表 | 核对 Table 1 原始数据、误差分析与结论口径 |
| [pdf:p11] | 160 | Nomenclature、声明、ORCID、Refs [1–24] | 参数符号表、利益冲突与数据声明、参考文献 1–24 | 核对参数符号（$\Delta t_{\rm ADN}, K_m, K_n$）与前人文献 |
| [pdf:p12] | 161 | Refs [25–30]、How to cite | 参考文献 25–30（硬件、IEEE 123 节点、ADC/SF 模型出处）与引文格式 | 核对算例与变流器建模所引用的原始文献 |
