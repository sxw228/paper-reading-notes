# Fault Current Limiting Control of Solid-State Circuit Breakers for Protection Coordination in DC Distribution

**作者**：Zhou Dong, Govind Chavan, Chunmeng Xu, Abhinav Patni, Pietro Cairoli
**出处**：2025 IEEE Energy Conversion Conference Congress and Exposition (ECCE)
**年份**：2025
**DOI**：10.1109/ECCE58356.2025.11260405
**Zotero key**：6JIN636Z
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：6 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：直流配电选择性保护要求仅隔离故障区段，固态断路器（SSCB）故障限流（FCL）可为下游保护留出动作时间并抑制浪涌误跳闸 `[pdf:p1 Sec. I]`。无串联电抗器的固态 FCL 中，栅压饱和区限流受热极限约束多 `< 100 µs`，TVS、MOV 或电容吸能方案仅略超 `100 µs`，难满足与机械断路器配合所需的数毫秒耐受时长；开关斩波 FCL 曾在交流系统达 `0.8 s`，但未针对低阻抗直流设计 `[pdf:p1 Sec. I]`。800 V 级直流系统电感极低致高 $di/dt$（例：800 V、4 µH 达 `200 A/µs`）；传统控制器重度滤波延时（示例 `~2 µs`）叠加传感（`~500 ns`）和关断（`~600 ns`）总延时约 `3 µs`，在 `200 A/µs` 下产生 `600 A` 峰值过冲 `[pdf:p2 Sec. II, Fig. 1–Fig. 2, Eq. (1)]`。
- **方法机制**：沿用原 SSCB 拓扑（$S_1$ 并 MOV）与原控制器主体，将未滤波（或轻滤波）传感信号引入独立滞回比较器支路（正反馈 $R_1, R_2$ 与 $V_{ref}$），凭滞回带抗噪替代重度滤波；比较器输出 $V_{out}$ 与原信号 `G1_org` 经与门生成 `G1_out` 驱动 $S_1$，拉低比较器输入或拉高输出可旁路禁用 FCL `[pdf:p2 Sec. III, Fig. 3]`。电流升至 $I_{fcl\_u}$（`IN(-)` 达 $V_{IH}$）关断 $S_1$，经 MOV 泄能降至 $I_{fcl\_l}$（正文亦记 $I_L$）重开，形成斩波限流 `[pdf:p2–p3 Sec. III-A, Fig. 4]`。比较器与与门延时仅数 ns，配合 SiC 模块与小关断电阻将总延时由 `> 3 µs` 压至 `< 2 µs`，并按延时与 $di/dt$ 预补偿滞回边界 `[pdf:p3 Sec. III-B–C, Eq. (2)–(4)]`。原 MCU 管定时与热记忆：$I_{load} > I_{th\_l}$ 时置 `CL_flag=1`、累加 `CL_count` 并清零 `CL_clear_count`，超 $T_{th\_FCL}$ 令 `G1_org=0` 分断；故障清除后累加 `CL_clear_count`，持续超 $T_{th\_clr}$ 才重置记忆，否则重复故障沿用前次计数 `[pdf:p3–p4 Sec. III-D, Fig. 6]`。
- **精确边界**：
  - **已验证范围**：两只并联 `CAB450M12XM3`（1200 V、2.6 mΩ）SiC 模块加单管并联 MOV 样机与可控 IGBT 短路源 `[pdf:p4 Sec. IV-A, Fig. 7]`；覆盖低电感（`5.3 µH`，`400 V` 与 `800 V` 或 `825 V`，`134 µs` 自清除）及高电感（`1 mH`，`413 V`，`5 ms` 自清除与超时跳闸）`[pdf:p4–p5 Sec. IV-B–C, Fig. 8–Fig. 11]`。
  - **显式前提与局限**：固定滞回阈值下实际限流带随 $L$ 与 $V_{in}$ 漂移；关断电阻受电压尖峰约束；作者明示 FCL 支路尚未实现 $di/dt$ 延时补偿器 `[pdf:p3 Sec. III-B]`、`[pdf:p5 Sec. V]`。
  - **未涵盖或未报告**：比较器、与门、MCU、传感器、MOV 具体型号参数，$R_1, R_2, V_{ref}$ 值，$T_{sample}$、$T_{th\_clr}$ 及并联样机关断电阻 `[pdf:p3–p4 Sec. III–IV]`；多断路器级联联调、重复故障热记忆实测、结温及 MOV 温升、`5.3 µH` 超时跳闸与 `1 mH` `800 V` 工况 `[pdf:p4–p5 Sec. IV]`。

## 2. 关键公式、实验配置与核心量化表

- **关键公式**：① 峰值过冲 $I_{pk\_act}=I_{pk\_exp}+\frac{di}{dt}t_d$ `[pdf:p2 Eq. (1)]`；② 滞回宽 $\Delta V_I=\frac{(V_{OH}-V_{OL})R_1}{R_1+R_2}$ `[pdf:p3 Eq. (2)]`；③ 边界预补偿 $I'_{fcl\_u}=I_{pk\_allow}-\frac{di}{dt}t_d$、$I'_{fcl\_l}=I_{vl\_allow}+\frac{di}{dt}t_d$ `[pdf:p3 Eq. (3)–(4)]`；④ MCU 判据：触发 $I_{load}>I_{th\_l}$、分断 $\mathrm{CL\_count}\cdot T_{sample}>T_{th\_FCL}$、清记忆 $\mathrm{CL\_clear\_count}\cdot T_{sample}>T_{th\_clr}$ `[pdf:p4 Fig. 6]`。
- **实验配置（目视核对）**：直流源经可调电感串接 DUT（FCL SSCB），负载端并“短路 IGBT（并 MOV）”与串联保护开关 `[pdf:p4 Fig. 7]`。单只 `CAB450M12XM3` 配 `6 Ω` 关断电阻在 `416 A` 测得驱动延时 `493 ns`、尖峰 `1216 V`（$v_{ds}$ 200 V/div、$v_{gs}$ 5 V/div、电流 100 A/div、时基 200 ns/div）`[pdf:p3 Fig. 5]`。限流目标均值 `~450 A`、峰值 `< 800 A`，滞回设定 `335 A` 与 `575 A` `[pdf:p4 Sec. IV-A]`。

| 工况与出处 | $L$ | $V_{in}$ | $di/dt$ | 实测范围（下–上） | 均值；波动 | 时长 | 等效频（周期） | 结局 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 单管关断 `[pdf:p3 Fig. 5]` | 未单列 | 未单列 | 未单列 | 峰 416 A（1216 V） | — | 493 ns | — | $R_{g,\text{off}}=6\ \Omega$ |
| 场景 1-a `[pdf:p4 Fig. 8]` | 5.3 µH | 400 V | 74 A/µs | 文 289–634 A；图 289–633 A | ~462 A；±173 A | 134 µs | 130 kHz（7.7 µs） | 自清除，$v_{gs}$ 保持高 |
| 场景 1-b `[pdf:p4–p5 Fig. 9]` | 5.3 µH | 文 800 V；图 825 V | 150 A/µs | 328–791 A | ~560 A；±231 A | 134 µs | 45 kHz（22.2 µs） | 自清除，$v_{gs}$ 保持高 |
| 场景 2-a `[pdf:p5 Fig. 10]` | 1 mH | 413 V | 0.4 A/µs | 文 344–576 A；图 334–576 A | ~460 A；±121 A | 5 ms | 未单列 | 跳闸前自清除 |
| 场景 2-b `[pdf:p5 Fig. 11]` | 1 mH | 413 V | 0.4 A/µs | 文 344–576 A；图 334–576 A | ~460 A；±121 A | 5 ms | 未单列 | 超时跳闸关断 |

- **原稿口径微差**：① 场景 1-a 上限正文 `634 A` vs Fig. 8 图标 `633 A` `[pdf:p4 Sec. IV-B, Fig. 8]`；② 场景 1-b 电压正文 `800 V` vs Fig. 9 图注 `825 V` `[pdf:p4 Sec. IV-B]`、`[pdf:p5 Fig. 9]`；③ 场景 2 下限正文 `344 A` vs Fig. 10–11 图标 `334 A`（`±121 A` 合 334–576 A 半差，`460 A` 合 344–576 A 均值）`[pdf:p5 Sec. IV-C, Fig. 10–Fig. 11]`；④ Sec. IV-A 将 $I'_{fcl\_u}, I'_{fcl\_l}$ 反写作 `335 A and 575 A respectively`，且正文与图混用 $I_{fcl\_l}, I_L, I_{th\_l}$ `[pdf:p3 Fig. 4]`、`[pdf:p4 Sec. IV-A, Fig. 6]`。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
| :--- | :--- | :--- | :--- |
| `[pdf:p1]` | Title, Abstract, Sec. I | 题录、ECCE 2025 页眉 DOI、直流配合背景与三类 FCL 时长综述 | 核对元数据与三类 FCL 时长原文 |
| `[pdf:p2]` | Sec. II–III-A, Fig. 1–3, Eq. (1) | 传统 SSCB 框图、延时过冲图、滞回比较器加与门 FCL 架构 | 核对新增支路接线、$R_1, R_2, V_{ref}$ 与延时分段 |
| `[pdf:p3]` | Sec. III-A–D, Fig. 4–5, Eq. (2)–(4) | 斩波时序、`CAB450M12XM3` 关断波形与滞回预补偿公式 | 核对 Eq. (2)–(4) 与 Fig. 5 示波器 493 ns、1216 V 读数 |
| `[pdf:p4]` | Sec. III-D–IV-B, Fig. 6–8 | MCU 流程图、测试电路与实物台架、5.3 µH 400 V 波形 | 核对 Fig. 6 分支、Fig. 7 接线及 Fig. 8 633 A 标注 |
| `[pdf:p5]` | Sec. IV-B–V, Fig. 9–11, Refs `[1]`–`[2]` | 5.3 µH 825 V 波形、1 mH 两工况波形及结论展望 | 核对 MOV 钳位波形、5 ms 斩波周期及图注微差 |
| `[pdf:p6]` | Refs `[3]`–`[14]` | 参考文献 `[3]`–`[14]`（含 VDE SPEC 90037、Current/OS 2.1.0） | 追溯标准文档与同团队前期 SSCB 文献 |
