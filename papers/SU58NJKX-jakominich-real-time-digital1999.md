# Real Time Digital Power System Simulator Design Considerations and Relay Performance Evaluation

**作者**：D. Jakominich, R. Krebs, D. Retzmann, A. Kumar
**出处**：IEEE Transactions on Power Delivery, Vol. 14, No. 3, pp. 773–781, July 1999（96 SM 411-9 PWRD；1996 IEEE/PES Summer Meeting 录用）
**年份**：1999
**DOI**：10.1109/61.772314
**Zotero key**：SU58NJKX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
大电网互联及 HVDC、SVC、ASC、CSC 普及推动数字保护（numerical relays）应用[pdf:p1 Abstract, Sec. I]。数字保护靠离散采样、滤波与数学算法决策，短跳闸时间要求在暂态内判别，稳态测试仪难以考核；纯模拟 TNA 在复杂大系统下受规模与元件公差限制[pdf:p1 Sec. I–II] [pdf:p2 Table 2B]。本文论述研发与验收用模拟-数字混合实时仿真器的需求与架构，并以 EHV 数字线路保护为例评估性能[pdf:p1 Abstract, Sec. I]。

### 方法机制
1. **五层混合架构**：电源与数字顺序控制器、含正/零序元件的 AC/DC 网络、5 个模块化测试台（1–4 号 FACTS 与 5 号保护，可独立或组合运行）、双向数据采集/注入系统，及 NETOMAC、EMTP/EMTDC 软件[pdf:p3 Fig. 1, Sec. IV]。
2. **连续时间 TNA 闭环**：因换流器触发分辨率约几微秒，物理主体采用连续时间模拟元件避免时间与幅值阶跃，覆盖几 Hz（功率摇摆）至 >5 kHz（换流阀暂态）[pdf:p3 Sec. IV-A]。数字顺序控制器按周波与电角度设故障、开关、重合闸、通信与分闸延时，支持原装控制器与保护闭环交互[pdf:p2 Table 2B] [pdf:p3 Sec. IV-A]。
3. **离线数字仿真与回放**：对大电网、高 X/R 比与非线性工况，用 NETOMAC（或 EMTP）离线求解电流电压，经 D/A 与功放实时注入保护；也可将仿真录波调入 PC 离线优化保护算法[pdf:p2 Table 2A] [pdf:p3 Sec. IV-B] [pdf:p4 Sec. V-A]。
4. **12 类保护难题复现**：考核负荷选相与不对称串补闪络、双回线互感与假零序电流、过渡电阻与潮流耦合、电流反向闭锁、短线近区速动、无流无压合于故障、串补定值、CT 饱和、CVT 暂态、T 接线自适应、FACTS/HVDC 谐波及电阻变化率摇摆检测[pdf:p6–p7 Sec. VI]。

### 精确边界条件
- **已验证范围**：工程联调含美国 Mead Adelanto（2 台补偿器与 HVDC/串补联调，SIMADYN D 控制）、南非（3 台静止补偿器）、ASC 样机阻尼/SSR 抑制及保护台[pdf:p3 Sec. IV-A]；保护测试含 600 MW HVDC 涌流、SCR=1.5 弱网 7SA513 距离保护（兼及相比较与电流差动）、400 kV 与 230 kV WAPA Kayenta ASC 系统 1000 次测试[pdf:p5–p6 Sec. V]。
- **显式前置条件**：行波研究须 ≥10 个 π 节，双回线须建互感[pdf:p2 Sec. III-B]；400 kV 测试 CT 线性、PT 为含暂态 CVT，单相分闸 2 周波、远传延时 20 ms[pdf:p5 Sec. V-B1] [pdf:p7 Sec. VI-H]；离线数字模式无法与保护实时闭环[pdf:p2 Table 2A]。
- **本文未涵盖或未报告**：未报 1000 次测试的正确率、误/拒动数、跳闸时间分布与测距误差[pdf:p5 Sec. V-B2]；未报 TNA 总节点/π 节数、A/D 与 D/A 采样率与位宽、功放实测容量/带宽及 EMTP/NETOMAC 对比步长值[pdf:p2–p3 Sec. III–IV]；未报电缆、架空-电缆混联行波适配及仿真与实测故障录波定量对比（Discussion 提出四问，无 Closure）[pdf:p9 Discussion]。

## 2. 关键公式、实验配置与核心量化表

### 核心符号与实验配置
- **显式符号与算法**：全文无编号方程，行文给出短路比 SCR = SCC_ACsystem / S_n,HVDC（极弱网取 1.5）[pdf:p5 Fig. 4, Sec. V-A] 与接地零序补偿系数 Z_E / Z_L（不对称串补闪络致非切换距离保护各接地回路补偿失配）[pdf:p6 Sec. VI-A]。算法定性涉及微分/积分方程、DFT、FFT、相关、卷积；7SA513 用线路微分方程算法配带通滤波、健全相电压、电压记忆、负荷补偿及电阻变化率摇摆检测[pdf:p1 Sec. II] [pdf:p5 Sec. V-A] [pdf:p6–p7 Sec. VI]。
- **网架与保护配置**：Siemens 埃朗根 5 台混合仿真器配 SIMADYN D 及 NETOMAC/EMTP，录波兼容 IEEE COMTRADE[pdf:p3 Sec. IV] [pdf:p7 Sec. VII]。400 kV 线按三相及中性线分布 R、L、C 的 π 节建模，电源独立调频/幅/相角[pdf:p5 Sec. V-B1]；230 kV WAPA Kayenta ASC 连 Navajo Bus（Line 1）与 Shiprock Bus（Line 2），含三级 MOV/晶闸管串补[pdf:p6 Fig. 5]。两端保护投入 13 项功能（多段距离、方向零序比较、远传跳闸、弱馈、摇摆检测、过压、测距、单相选相、相间/接地过流后备、合于故障检定、单/三相重合闸、断路器失灵、PT 断线监视）[pdf:p5–p6 Sec. V-B3]。

### 核心量化指标汇总表

| 指标 / 配置项 | 原文数值或规格 | 条件 / 备注 | 物理页定位 |
|---|---|---|---|
| 物理 TNA 频带 | 几 Hz 至 >5 kHz | 功角摇摆至换流阀暂态 | [pdf:p3 Sec. IV-A] |
| HVDC 触发分辨率 | 约几微秒 | 连续时间模拟建模依据 | [pdf:p3 Sec. IV-A] |
| 行波线路最小分段 | ≥10 个 π 型元件 | 考虑行波效应下限 | [pdf:p2 Sec. III-B] |
| 模块化测试台 | 5 个（4 FACTS + 1 保护） | 独立或组合，双向采集/注入 | [pdf:p3 Fig. 1, Sec. IV-A] |
| EMTP(ATP) vs NETOMAC | EMTP 步长小 5 倍、耗时约 4 倍 | 文献 [19] HVDC 算例，步长未报 | [pdf:p3 Sec. IV-B] |
| HVDC 涌流算例 | 600 MW HVDC 系统 | 三相标幺电流，无时间刻度 | [pdf:p5 Fig. 3] |
| 极弱网距离测试 | SCR=1.5；1 周波内趋近实值 | 7SA513 单相接地，电抗 0–10 Ω | [pdf:p5 Fig. 4, Sec. V-A] |
| EHV 保护测试数 | 1000 次（模拟 800 + NETOMAC 200） | 10 类故障 + 5 类非故障；正确率未报 | [pdf:p5 Sec. V-B2] |
| 400 kV 线路与串补 | 400/300/100/12 km；400 km 串补 | 端/中点串补，间隙门槛 2.5 Irated | [pdf:p5 Sec. V-B1] |
| WAPA 230 kV ASC | Xc = 55 Ω、40 Ω、15 Ω（60 Hz） | 三级串补含 MOV，15 Ω 段晶闸管可控 | [pdf:p6 Fig. 5] |
| 分闸与通信延时 | 2 周波（40/33 ms）；通信 20 ms | 50/60 Hz 单相跳闸与远传延时 | [pdf:p5 Sec. V-B1] |
| 合于金属性故障目标 | <1 周波 | Line-Check 需求，实测分布未报 | [pdf:p7 Sec. VI-F] |

> **原稿口径微差注记**：(1) 题名写作 Real Time Digital Power System Simulator，正文主体实为连续时间模拟 TNA 配离线数字计算（NETOMAC/EMTP）的混合架构[pdf:p1 Title, Abstract] [pdf:p3 Sec. IV]；(2) Sec. V-B1 将串补间隙闪络电压门槛写作电流倍数 2.5 Irated[pdf:p5 Sec. V-B1]；(3) 首页署名顺序为 Jakominich, Krebs, Retzmann, Kumar，Sec. IX 传记为 Jakominich, Krebs, Kumar, Retzmann[pdf:p1] [pdf:p8 Sec. IX]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 原文资产（章节 / 图表） | 展示内容摘要 | 建议直看场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I–III-A | 题名、作者、1996 PES 脚注、动因与仿真器部件前 4 项 | 核实题名与混合口径差及发表沿革 |
| [pdf:p2] | Table 1, Sec. III-A 续–IV, Table 2A/2B | 仿真需求表；π 节下限；离线数字与模拟优缺点对照 | 查混合动因、优劣原文及 π、X/R 字形 |
| [pdf:p3] | Fig. 1, Sec. IV-A–IV-B | 5 层混合总图；5 台在役配置；EMTP/NETOMAC 对比 | 核双向流、>5 kHz 频带与微秒触发 |
| [pdf:p4] | Fig. 2, Sec. V-A, Table 3 | HVDC 机柜实拍；算法评估与涌流/弱网；10 类干扰表 | 看实物与 Table 3 三列（文本层错列） |
| [pdf:p5] | Fig. 3–4, Sec. V-A 续, Sec. V-B1–V-B3 | 600 MW 涌流；SCR=1.5 与 7SA513；400 kV 与 1000 次测试 | 看 Fig. 4 1 周波收敛与 SCR 定义式 |
| [pdf:p6] | Fig. 5–6, Sec. V-B3 续, Sec. VI-A–VI-E | WAPA 230 kV ASC 单线图与录波；功能余项及 5 专题 | 核 Fig. 5 的 55/40/15 Ω（OCR 缺）与 ZE/ZL |
| [pdf:p7] | Sec. VI-F–VI-L, Sec. VII, Sec. VIII [1]–[9] | 7 类保护专题（<1 周波、CVT、摇摆）；结论与前 9 文献 | 核保护细节与 COMTRADE/神经网络结论 |
| [pdf:p8] | Sec. VIII [10]–[27], Sec. IX Biography | 后 18 篇文献（含 [19]）及 4 位作者小传 | 追溯一手引文及作者单位与职务 |
| [pdf:p9] | Discussion | Norton Savage 针对电缆、混联行波、实测对比与复现 4 问 | 确认同行提出的边界及无 Closure 记录 |
