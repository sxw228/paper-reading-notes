# Synthesis of IBR Models Through Systematic Analysis of OEM Black-Box Representations

**作者**：Zahra Bagheri, Vijay Vittal, Raja Ayyanar, Mojdeh Khorsand, Matthew Rhodes
**出处**：IEEE Transactions on Power Systems（Accepted / Early Access）
**年份**：2026
**DOI**：10.1109/tpwrs.2026.3748408
**Zotero key**：YCQTQETU

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

**核心问题**：设备制造商（OEM）提供的逆变器资源（IBR）电磁暂态（EMT）模型通常为加密黑盒，遮蔽内部控制与保护逻辑，在厂商支持缺席或需跨 EMT 仿真软件（例如从 PSCAD 迁移至仅存详细网架的 DIgSILENT PowerFactory）时，阻碍误动根因分析、参数灵敏度研究（如弱电网下 PLL 增益诱发 SSCI）与独立设计研究 [pdf:p1 Sec. I]；[pdf:p7 Sec. IV]。此外，时域波形吻合是否足以保证频域控制交互等效性尚待检验 [pdf:p1–p2 Sec. I]。

**方法机制**：
- **三阶段黑盒透明化合成框架**：(i) 结构引导参数整定：结合标准逆变器控制理论与 OEM 界面可见的可配置选项（如控制模式、电压/频率调差、有功/无功电流优先、PPC 配置），选定候选结构并以稳态与基线响应初始化参数；(ii) 行为导向逆向工程：设计 6 类定向扰动测试（有功/无功指令阶跃、电网电压变化、电网频率变化、ROCOF、电压相角跳变、对称/不对称故障）激发隐藏控制与保护功能，迭代辨识未知参数、阈值与触发判据，并强制使用单一参数集同时复现全部工况以防过拟合；(iii) 双层验证：对比 OEM 黑盒仿真与现场实测扰动录波 [pdf:p2–p3 Sec. II, Table I]。
- **透明 GFL-IBR 与 PPC 模型构建**：针对交流耦合光伏+储能混合场站（PV+BESS），构建平均化 DC/AC 变流器、LCL 滤波器与 DYn 升压变模型 [pdf:p3 Sec. III-A–III-B, Fig. 1]。控制链路包含正/负序参考电流生成（负序无功按 VDE-AR-N 4130 的 $k$-factor 法，超前负序电压 90°）、带迟滞的 LVRT/HVRT 逻辑、兼顾幅值与相角的两阶段相电流限幅（确保至少一相达到最大电流 $i_{max}$ 以最大化电网支撑）、带电容支路阻尼 $k_d$ 的双序 PI 电流环，以及支持开/闭环、调差、功率因数、圆形 P-Q 边界、主变损耗补偿与穿越冻结的场站控制器（PPC）及多类保护函数 [pdf:p4–p7 Sec. III-B–III-H, Fig. 2–Fig. 7]。
- **频域正序阻抗扫频检验**：在 POI 注入 1%–5% 额定电压幅值的正/负序小扰动（$s\pm j\omega_1$，$f_1=60\text{ Hz}$，最大频偏 $\Delta f=1000\text{ Hz}$），经 FFT 提取直耦与耦合阻抗，比较合成模型与 OEM 2 在次/超同步频段的正序阻抗 $Z_p(s)$ [pdf:p10–p11 Sec. IV-C, Fig. 15]。

**验证边界与未报告项**：
- 已验证范围：在 DIgSILENT PowerFactory 中合成两套电网跟随型（GFL）透明模型，对比 PSCAD 中的两套商业场站 OEM 黑盒模型——OEM 1（PV+BESS 混合场站，闭环调差）与 OEM 2（独立 BESS，PPC 开环旁路，限幅 1.2 pu，且该 OEM 不满足 IEEE Std. 2800 不对称故障正序增量不低于负序增量的要求，合成模型据此调整以复现原厂行为），并复现了 OEM 1 现场因 BESS 充放电切换反馈表计（充电取 BESS 表、放电切至含 PV 的 POI 表）引发振荡跳闸的实测录波 [pdf:p7–p11 Sec. IV-A–IV-B]。
- 作者明示局限：本工作仅验证了 GFL 结构（GFM 与混合 GFM–GFL 需另建电压源结构与测试）；采用平均化变流器模型而非开关级模型；正序阻抗在低频段（约 5–100 Hz）存在不可忽视偏差，说明面向故障穿越/保护整定的单一参数集不能未经低频校准直接用于次同步振荡研究；隐藏专有逻辑、整定范围外泛化不足以及跨厂商不可迁移性是固有瓶颈 [pdf:p2 Sec. II]；[pdf:p6 Sec. III-F]；[pdf:p11 Sec. IV-C–IV-D]。
- **未报告项**：因与电力公司签署 NDA，两套 OEM 模型的具体控制器增益、时间常数、延时、穿越阈值与场站容量均未公开；现场振荡录波对比（Fig. 14）与正序阻抗对比（Fig. 15）未给出定量误差指标；EMT 仿真步长与计算耗时未报告 [pdf:p8 Sec. IV-A]；[pdf:p10–p11 Sec. IV-B–IV-C]。

## 2. 关键公式、实验配置与核心量化表

**关键公式**：
- 序功率与正序参考电流：$P_0=v_{d1}i_{d1}+v_{q1}i_{q1}+v_{d2}i_{d2}+v_{q2}i_{q2}$，$Q_0=v_{q1}i_{d1}-v_{d1}i_{q1}+v_{d2}i_{q2}-v_{q2}i_{d2}$；正序参考电流由 $P_{cmd}, Q_{cmd}$ 与 $(v_{d1},v_{q1})$ 联立反解 [pdf:p4 Eq. (1a)–(2b)]。
- 负序 $k$-factor 无功注入（$k\in[2,6]$，超前 90°）：$|i_{R2}|=k|v_2|$，$Q_2=-k|v_2|^2$，$P_2=0$，得 $i_{s,d2}^{ref}=k v_{q2}$，$i_{s,q2}^{ref}=-k v_{d2}$ [pdf:p4–p5 Eq. (3)–(6b)]。
- LVRT/HVRT 判据与修正：LVRT 在 $|v_1|<V_{th,lvrt}$ 激活、$|v_1|>V_{th,lvrt}+M_{lvrt}$ 退出，$i_{lv,q1}^{ref}=i_{s,q1}^{ref}-K_{lvrt}\Delta V$；HVRT 在 $|v_1|>V_{th,hvrt}$ 激活、$|v_1|<V_{th,hvrt}-M_{hvrt}$ 退出，$i_{hv,q1}^{ref}=i_{s,q1}^{ref}-K_{hvrt}\Delta V$ [pdf:p5 Eq. (7a)–(10)]。
- 相电流限幅约束：$|i_\phi|^2=(|i_{R1}|+|i_{R2}|\cos(\gamma+\varphi))^2+(|i_{A1}|+|i_{R2}|\sin(\gamma+\varphi))^2\le i_{max}^2$（$\gamma=\pi+\theta_{v2}-\theta_{v1}$，$\varphi\in\{0,-2\pi/3,+2\pi/3\}$）[pdf:p5–p6 Eq. (11)–(12)]。
- 时域定量误差：$\mathrm{RMSE}=\sqrt{\frac{1}{N}\sum_{k=1}^N (x_{\mathrm{syn}}(k)-x_{\mathrm{OEM}}(k))^2}$ [pdf:p9 Eq. (13)]。

**测试工况配置**：
- 对比平台：OEM 黑盒在 PSCAD 运行，合成透明模型在 DIgSILENT PowerFactory 运行，对齐网侧等效阻抗、测量点、滤波器与采样保持延时 [pdf:p7 Sec. IV-A]。
- OEM 1：POI 两相接地故障（2L–G，$t=15\text{ s}$ 触发、持续 1 s，PV 有功 1 pu、BESS 有功 0 pu、无功均 0 pu）；ROCOF 测试（POM 频率以 0.5 Hz/s 由 60 Hz 降至 59.5 Hz 再回升，PV 设定 0.5 pu）；现场事件（$t=1\text{ s}$ 下发 BESS 放电指令引发反馈表计切换振荡）[pdf:p8–p10 Sec. IV-A–IV-B]。
- OEM 2：POI 三相平衡故障（3L）与两相相间故障（L–L），均在 $t=3\text{ s}$ 触发、0.15 s 清除，PPC 开环旁路，相电流限幅 1.2 pu；阻抗扫频注入 1%–5% 电压扰动，物理频率范围覆盖正序 5–1000 Hz 图示区间 [pdf:p9–p11 Sec. IV-A, Sec. IV-C, Fig. 15]。

**核心量化表（合成模型 vs. OEM 模型标幺值 RMSE）** [pdf:p10 Table II]：

| 模型 | 测试工况 | 信号 | PV RMSE [pu] | BESS RMSE [pu] |
|---|---|---|---|---|
| OEM 1 | 2L–G 故障 | $i_{A1}$ / $i_{R1}$ / $i_{A2}$ / $i_{R2}$ / $Q_{cmd}$ | 0.044 / 0.061 / 0.006 / 0.011 / 0.067 | 0.030 / 0.052 / 0.022 / 0.031 / 0.018 |
| OEM 1 | ROCOF | $P$ | 0.003 | 0.002 |
| OEM 2 | 3L 故障 | $i_{A1}$ / $i_{R1}$ / $i_{A2}$ / $i_{R2}$ / $f_{POM}$ | – | 0.006 / 0.014 / 0.015 / 0.013 / 0.0001 |
| OEM 2 | L–L 故障 | $i_{A1}$ / $i_{R1}$ / $i_{A2}$ / $i_{R2}$ / $f_{POM}$ | – | 0.024 / 0.016 / 0.013 / 0.018 / 0.0004 |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位 | 核心内容 | 何时回查 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、作者、DOI、资助与 OEM 黑盒局限及数据驱动/参数辨识综述 | 核对元数据与研究动机 |
| [pdf:p2] | Sec. I–II | 四项贡献、三阶段合成流程、单参数集约束与 GFL 验证范围声明 | 查证方法框架与 GFM 边界 |
| [pdf:p3] | Table I, Fig. 1, Sec. III-A–III-B | 6 类定向扰动辨识表、PV+BESS 交流耦合场站结构图、IBR 单元构成 | 核对扰动测试矩阵与测量点 |
| [pdf:p4] | Fig. 2, Eq. (1a)–(5b), Sec. III-B | 逆变器控制总框图、序功率分解、正序电流与负序 $k$-factor 推导 | 核对控制信号流与参考电流公式 |
| [pdf:p5] | Eq. (6a)–(11), Sec. III-C–III-E | 负序 dq 电流、LVRT/HVRT 迟滞逻辑、两阶段相电流限幅幅值公式 | 核对穿越逻辑与限幅公式 |
| [pdf:p6] | Fig. 3–4, Eq. (12), Sec. III-F–III-G | 双序电流环结构图、PPC 有功路径图、平均化模型适用范围说明 | 核对电流环阻尼与 PPC 有功结构 |
| [pdf:p7] | Fig. 5, Sec. III-G–IV-A | PPC 有功限幅逻辑、无功限幅与损耗补偿、保护功能与基准对齐 | 核对 PPC 限幅、保护与跨平台设置 |
| [pdf:p8] | Fig. 6–7, Sec. IV-A | PPC 无功路径与无功限幅图、NDA 保密说明、OEM 1/2 场站配置 | 核对 PPC 无功结构与 OEM 工况 |
| [pdf:p9] | Fig. 8–10, Eq. (13), Sec. IV-A–IV-B | OEM 1 2L–G 序电流/无功指令与 ROCOF 对比波形、RMSE 定义 | 核对 OEM 1 时域波形与 IEEE 2800 差异 |
| [pdf:p10] | Fig. 11–12, Table II, Sec. IV-B–IV-C | OEM 2 3L/L–L 故障波形、全工况 RMSE 主表 Table II、现场振荡机理与扫频法 | 查证精确 RMSE 表与阻抗扫频原理 |
| [pdf:p11] | Fig. 13–15, Sec. IV-C–V | 现场表计切换振荡框图与录波对比、OEM 2 正序阻抗实虚部图、三大局限 | 核对低频阻抗失配与局限分析 |
| [pdf:p12] | Sec. V, Ref. [1]–[46] | 结论与 46 篇参考文献 | 追踪引文 [28]–[31][39]–[43] |
