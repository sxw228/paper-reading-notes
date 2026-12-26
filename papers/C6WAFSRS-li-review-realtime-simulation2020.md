# Review of Real-time Simulation of Power Electronics

**作者**：Fei Li, Yichao Wang, Fan Wu, Yao Huang, Yang Liu, Xing Zhang, and Mingyao Ma
**出处**：Journal of Modern Power Systems and Clean Energy, Vol. 8, No. 4, pp. 796–808, July 2020
**年份**：2020
**DOI**：10.35833/mpce.2018.000560
**Zotero key**：C6WAFSRS
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
综述电力电子实时仿真技术，围绕大规模新能源与电力电子并网下的四类瓶颈（建模精度与算力矛盾、带宽与稳定性、通信/功率接口局限、平台成本）归纳方案并展望后续方向 [pdf:p1] [pdf:p11]。

### 方法机制
沿半实物实时仿真流程分五维度梳理既有方法：
1. **三级建模**：分物理、数学与数学物理混合模型（CHIL/PHIL）[pdf:p2 Fig. 1, Table I]。数学模型含解析建模（无拟合常数，含开关函数、状态空间平均、L/C 等效开关状态及准线性/多模型；详细器件模型因参数未公开且慢不适于实时仿真）与黑箱建模（辨识 G 参数、Wiener/Hammerstein 与多胞模型）[pdf:p2]。
2. **采样与校正**：针对 CHIL 中 PWM 与固定步长异步诱发的开关延迟 $\Delta t$ 与单步多开关（致非特征谐波与数值振荡），对比同步低速采样（需同步/PLL、变频易失稳）与异步过采样，提及压缩感知 [pdf:p3 Fig. 2]；归纳 DIM/IEM/IVTS/PCM/TAM 五类校正法 [pdf:p4 Fig. 3, Table II]。
3. **PHIL 接口**：对比 CHIL/PHIL 链路，分析功放、传感器与 ADC/DAC 延时噪声引发的发散风险，在 $s$ 域推导 ITM/TFA/TLM/PCD/DIM 五种接口算法并述阻抗重塑 [pdf:p5–p7 Fig. 4–9, Table III]。
4. **数值求解**：针对固定步长与刚性方程，对比显/隐式 Euler、梯形、RK 与线性多步法（Adams-Bashforth/Moulton、BDF/Gear），指出恒功率并网在 PCC 引入微分负阻抗易致振荡；给出开关状态方程 Jacobi/Gauss-Seidel 迭代及 CPU 离散+FPGA 迭代分工 [pdf:p7–p8 Table IV]。
5. **平台与演进**：对比 CMP、PC-cluster、FPGA、GPU 及 ADPSS/dSPACE/RT-LAB/Typhoon HIL/RTDS/RT-BOX/MT，认为 CMP+FPGA 综合最优；评述阻抗分析、ADC 缓冲、电热模型、Vivado HLS、小波分析、纯 FPGA 及 6 项研究方向 [pdf:p8–p11 Table V]。

### 精确边界条件
- **已验证范围**：纯综述（引 90 篇），汇总既有建模、校正、接口传函、数值法与平台特性，无独立实验或仿真 [pdf:p1–p13]。
- **显式前置条件**：步长建议 $<5\%$–$10\%$ 最小时间常数；异步过采样比 $\ge 10$ 近似准连续（20 kHz 需 $<5$ μs）[pdf:p3]；接口传函为 $s$ 域推导，TFA 假定一阶线性 RL/RC，阻尼阻抗法 DIM 当 $Z^*\to\infty$ 退化为 ITM、$Z^*\to 0$ 退化为 PCD、$Z^*=Z_b$ 时传函为零 [pdf:p5–p6]。
- **本文未涵盖或未报告**：无自建基准拓扑与波形；未报告统一误差（THD/RMSE）、执行耗时、FPGA 资源（LUT/FF/DSP/BRAM）与造价；RT-BOX、MT 仅作名称与文献提及 [pdf:p1–p11]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **ITM**（含延时乘 $e^{-s\Delta t}$）：$G_{ITM,V}=-Z_a/Z_b$，$G_{ITM,I}=-Z_b/Z_a$ [pdf:p5 Eq. (1)–(2)]。
- **TFA**（RL 等效 $R_b+sL_b$，延时 $T$）：$G_{TFA}=-[Z_a/(R_b+sL_b)](1-sT/2)$ [pdf:p5 Eq. (3)]。
- **TLM**（电感链 $Z_L=L/T$，电容链 $Z_L=T/C$，照录原式）：$G_{TLM}=\frac{1-\alpha Z_a e^{-2s\Delta t}}{1+\alpha Z_a e^{-2s\Delta t}}\frac{Z_a}{Z_L}$，$\alpha=(Z_b-Z_L)/(Z_b+Z_L)$ [pdf:p6 Eq. (4)]。
- **PCD 与阻尼阻抗法 DIM**：$G_{PCD}=\frac{Z_a Z_b}{(Z_a+Z_{ab})(Z_{ab}+Z_b)}e^{-s\Delta t}$，$G_{DIM}=\frac{Z_a(Z_b-Z^*)}{(Z_a+Z_{ab}+Z^*)(Z_{ab}+Z_b)}e^{-s\Delta t}$ [pdf:p6 Eq. (5)–(6)]。
- **数值积分**：Euler $y_{n+1}=y_n+hF_n+O(h^2)$；梯形 $y_{n+1}=y_n+\frac{h}{2}(F_n+F_{n+1})+O(h^3)$；RK4 $y_{n+1}=y_n+\frac{h}{6}(k_1+k_2+k_3+k_4)+O(h^5)$；BDF $y_{n+k}=\sum_{i=0}^{k-1}\alpha_i y_{n+i}+h\beta_k f_{n+k}$ [pdf:p7 Eq. (7)–(10)]。
- **线性迭代**（$A=L+U+D$）：Jacobi $x^{(k+1)}=-D^{-1}(L+U)x^{(k)}+D^{-1}b$；Gauss-Seidel $x^{(k+1)}=-(D+L)^{-1}Ux^{k}+(D+L)^{-1}b$ [pdf:p8 Eq. (11)–(14)]。

### 实验配置
纯综述，无自建实验台或仿真算例；定量数据均源自综述举例及所引商业平台/文献公开口径 [pdf:p1–p11]。

### 核心量化与定性对照表

| 类别 | 对象 | 定量口径与优势 | 局限与边界 | 依据 |
| :--- | :--- | :--- | :--- | :--- |
| 采样 | 步长/过采样 | $<5\%$–$10\%$ 最小时间常数；采样比 $\ge 10$；20 kHz 需 $<5$ μs | 过采样代价高；同步低速至少 1 拍延时 | [pdf:p3] |
| 校正 | DIM/IEM/IVTS | DIM 双插值最准；IEM 省插值；IVTS 步长 $T_s+\Delta t$ 省外推 | DIM 慢且多开关拖实时性；IEM 略 $X_2$ 生谐波；IVTS 重构导纳阵 | [pdf:p4 Table II] |
| 校正 | PCM/TAM | PCM 补归一化门极面积；TAM 无延时解单步多开关 | PCM 误差累积；TAM 重算状态阵且滤波损高频 | [pdf:p4 Table II] |
| PHIL | ITM/TFA/TLM/PCD/DIM | ITM 最简高精度；TFA 历史补延时；TLM 离散域略延时；PCD 拆子系统；DIM 兼取 ITM/PCD | ITM 难稳；TFA 高频失稳怕噪限构型；TLM $Z_L$ 难调低于 TFA；PCD 需大 $Z_{ab}$ 难多迭代；DIM 依赖 $Z^*$ | [pdf:p5–p7 Table III] |
| 求解 | 积分与 RT-LAB | 梯形二阶隐式误差最小；隐式 RK 适刚性；RT-LAB 后向 Euler 20 μs（$2.0\times 10^{-5}$ s），CPU+FPGA 迭代 $<1$ μs | 显式 Euler/RK 精度或稳性差、显式 RK 不适刚性；未报规模与 FPGA 型号 | [pdf:p7–p8 Table IV] |
| 平台 | CMP/PC-cluster/FPGA/GPU | CMP（~3 GHz，廉价）：μs；PC-cluster（ADPSS）：μs；FPGA（并行/MIMO）：ns；GPU（浮点强）：μs | CMP 规模受限；PC-cluster/GPU 受通信延时限制不适小步长；FPGA 贵且 HDL/HLS 难建模 | [pdf:p9–p10 Table V] |

**原稿口径微差与印刷注记**：
- 缩写复用：`DIM` 在 III.B 指双插值法 [pdf:p4]，在 III.C 指阻尼阻抗法 [pdf:p6–p7]。
- Gear/BDF 微差：p8 正文称 BDF 亦称 Gear 法、5/6 阶振荡稳性差、超 6 阶难稳；Table IV 将 Gear（>2 阶不稳 [57]）与 BDF（步长快变较 Gear 稳、>6 阶失稳 [56]）分列 [pdf:p8]。
- 笔误：p6/p10 将 `ITM` 印作 `TIM`；Table II 将 `IEM` 印作 `EIM`；Table IV 将 `Adams-Moulton` 印作 `Adams-Morton`；Eq. (13)–(14) 右侧 $x^k$ 省上标括号 [pdf:p4] [pdf:p6] [pdf:p8] [pdf:p10]。

## 3. 视觉与证据地图（逐页回查索引）

| 页码 | 资产 | 核心证据 | 直看场景 |
| :---: | :--- | :--- | :--- |
| [pdf:p1] | 题名/I/II | 题名、7 作者、MPCE 2020、DOI | 核题录主线 |
| [pdf:p2] | Fig. 1, Tab. I | 三级建模框图、表 I、解析/黑箱 | 查建模分类 |
| [pdf:p3] | Fig. 2, III.A | $T_s/T_{sw}/\Delta t$ 延迟图与过采样 | 核 20 kHz/$<5$ μs |
| [pdf:p4] | Fig. 3, Tab. II | DIM 双插值图、五校正法与表 II | 核双插值与表 II |
| [pdf:p5] | Fig. 4–6, Eq. 1–3 | CHIL/PHIL、ITM/TFA 电路传函 | 核 ITM/TFA 拓扑 |
| [pdf:p6] | Fig. 7–9, Eq. 4–6 | TLM/PCD/DIM 电路传函、阻抗重塑 | 核 Eq. 4 与 `TIM` |
| [pdf:p7] | Tab. III, Eq. 7–10 | 接口表、PCC 负阻抗、积分式、20 μs | 核表 III/积分式 |
| [pdf:p8] | Tab. IV, Eq. 11–14 | 积分表、迭代式、FPGA $<1$ μs | 核 Gear/BDF 微差 |
| [pdf:p9] | V.A–D, VI | 四类硬件及 ADPSS/RT-LAB/Typhoon 等 | 查商业平台定位 |
| [pdf:p10] | Tab. V, VI.A–B | 平台步长（μs/ns）、ADC/HLS/小波 | 核表 V 与瓶颈 |
| [pdf:p11] | VI.B, VII, [1]–[34] | 低延时通信、结论及引文 [1]–[34] | 查建模插值引文 |
| [pdf:p12] | Ref. [35]–[62] | 校正、接口、数值法与集群引文 | 查接口数值引文 |
| [pdf:p13] | Ref. [63]–[90], 简介 | FPGA/GPU/电网引文与作者简介（808） | 查 FPGA/HLS 引文 |
