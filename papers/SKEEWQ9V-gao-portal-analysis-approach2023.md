# Portal Analysis Approach Used for the Efficient Electromagnetic Transient (EMT) Simulation of Power Electronic Systems

**作者**：Chenxiang Gao, Jin Xu, Keyou Wang, Pan Wu, Zirun Li, Jianqi Zhou, and Ryuichi Yokoyama
**出处**：IEEE Transactions on Power Delivery, Vol. 38, No. 6, pp. 4213–4225
**年份**：2023
**DOI**：10.1109/tpwrd.2023.3305035
**Zotero key**：SKEEWQ9V
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：13 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
MMC、PET 等模块化级联电力电子（PE）系统在传统节点分析法（NA）软件中做微秒级 EMT 仿真时，需反复求解高阶时变节点导纳矩阵，耗时极长 [pdf:p1 Sec. I]。现有 NA 加速各有局限：电路等值法手工编程繁复且难改拓扑；TLM、LIM 与受控源解耦等延时分网易损精度或失稳；MATE、节点撕裂与稀疏 LU 仍立足“节点-支路”视图，忽视 PE 系统普遍的“端口”特性（单电流进出、跨端电压唯一），引发矩阵与支路更新冗余 [pdf:p1–p3 Sec. I–II]。

### 方法机制
1. **“端口-元件”建模与印章**：以“端口-元件”取代 NA 网表，分单端口（SP-C，`To Port=-1`，含 R、L、C、独立源、半全桥）与多端口（MP-C，含 Buck、Boost、H 桥、两电平 VSC、两及四绕组变压器）[pdf:p3 Sec. II-B–C]。动态元件按 Dommel 离散为诺顿等值，开关用受控二值电导，统一以 Y 参数端口方程描述 [pdf:p2–p4 Sec. II]。MP-C 参数可按端口短路直求或经关联矩阵 $M$ 由节点方程转换，含开关时变参数初始化预存；全局矩阵按元件印章（Table I）模块化组装与局部修改 [pdf:p4–p5 Sec. II-C–III-A] [pdf:p11–p12 App.]。
2. **串并联端口撕裂与 BBD**：串联撕裂引入共享电流 $i_{Ser}$ 与矩阵 $Q_r$，无延时构建 BBD 方程（Fig. 5 受控源仅示意）[pdf:p5 Sec. III-B]。并联撕裂引入逆混合参数（G 参数），借共享电压 $v_{Par}$ 将任意 $M$ 个并联子网新增边界变量恒定为 1 个 [pdf:p5–p6 Sec. III-C]，联合得全局 BBD 方程（式 (22)–(23)）[pdf:p6 Sec. III-C]。
3. **Diakoptics 与带状求解**：按 Diakoptics 聚合低阶子块 $G_{Pk}$ 求边界 $l_{SP}$（式 (24)–(25)），各子网 $p_{Pk}$ 并行回代 [pdf:p6–p7 Sec. IV-A]。CHB-DAB PET 每 PM 含 5 端口、6 元件，$G_{Pk}$ 为三对角阵（仅存向量 $a,b,c$），适用 $O(n)$ TDMA，且 $Q_k$ 仅 2 非零元 [pdf:p7 Sec. IV-B]。单步分改 $G_P$、并行求解、并行更新三阶段，在 VS2022 用 C++ OOP 实现 [pdf:p7 Sec. IV-C]。

### 精确边界条件
- **已验证范围**：① 缩比单移相 DAB 实验（30 V，20 kHz），稳态 $v_O$ 与 $i_L$ 峰值（4.5 A vs 4.38 A，误差 2.67%）[pdf:p7–p8 Sec. V-A]；② 三相 CHB-DAB PET（每相 3 PM）+ PV（P&O MPPT）+ BESS 微电网与 PSCAD DM 多工况对比（启动、LVDC 2 ms 短路切除、电压阶跃、并网、光照与储能阶跃），$v_{LVDC}$ MRE 1.57%，$v_{T2}$ 等 < 2% [pdf:p8–p9 Sec. V-A]；③ 9–45 PM 三相 PET（1 s，$1\ \mu$s）与 PSCAD DM、VS2022 NA 及 EHM [42] 耗时对比 [pdf:p9–p11 Sec. V-B]。
- **显式前置条件**：① 不对称三相端口无节点冗余，PA 无法降阶，大量三相端口会削弱加速 [pdf:p11 Sec. V-C]；② 面向 LTI 系统，磁饱和或分布参数线路须换用饱和变压器、Bergeron 或多节 T、π 模型 [pdf:p11 Sec. V-C]；③ 开关为受控二值电导，含开关 MP-C 需预存状态参数 [pdf:p3–p4 Sec. II-C]。
- **本文未涵盖或未报告**：未在 FPGA 或实时硬件平台实测，仅桌面 CPU 离线评测 [pdf:p9 Sec. V-B] [pdf:p11 Sec. VI]；未报告并行线程库与核数及自编 VS2022 NA 求解器细节 [pdf:p7 Sec. IV-C] [pdf:p9–p10 Sec. V-B]；未报告 DAB 步长与开关阻值，微电网未单列开关电导与短路电阻 [pdf:p8–p9 Sec. V-A]；效率表仅测纯 PET，未报告微电网耗时 [pdf:p9–p10 Sec. V-B]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **映射与组装** [pdf:p2–p5 Sec. II–III]：$Y_N v_N=i_N+j_N$，$Y_P v_P=i_P+j_P$，$M v_N=v_P$，$Y_N=M^T Y_P M$，$Y_P=(M Y_N^{-1} M^T)^{-1}$，$j_P=Y_P M Y_N^{-1} j_N$；$Y_{ij}=\sum(y_{ij})_k$，$J_i=\sum(j_i)_k$（式 (1)–(4),(8)–(10)）。
- **BBD 与 Diakoptics** [pdf:p6–p7 Sec. III–IV] [pdf:p9 Sec. V-A]：$G_P^r p_P^r=[0;v_{Px}]+s_{P\_eq}^r$，$G_{P\_block} p_P+Q l_{SP}=s_P$，$Q^T p_P=0$（$l_{SP}=[i_{Ser},v_{Par}]^T$）；$l_{SP}=(\sum Q_k^T G_{Pk}^{-1} Q_k)^{-1}(\sum Q_k^T G_{Pk}^{-1} s_k)$，$p_{Pk}=G_{Pk}^{-1}(s_{Pk}-Q_k l_{SP})$，$\mathrm{MRE}=\max(|x_{PA}-x_{PSCAD}|/x_{PSCAD})$（式 (18)–(19),(23)–(26)）。

### 实验与仿真配置
- **缩比 DAB** [pdf:p8 Table II]：$v_i=v_{ref}=30$ V，$C_1=700\ \mu$F，$C_2=198.9\ \mu$F，$R_S=60$ m$\Omega$，$L_S=51.4\ \mu$H，$f_{sw}=20$ kHz，$n=1$，$R_L=10.1\ \Omega$，$k_P=0.4$。
- **微电网** [pdf:p8–p9 Table III]：Gen-I PET 每相 3 PM；MVAC 7.2 kV、60 Hz、6.4 mH；CHB 1 kHz、DAB 10 kHz，变比 10:1、漏感 100 $\mu$H；中间与出口电容 3000 与 1000 $\mu$F；CHB 与 LVDC 参考 3.8 与 0.4 kV；独立负载 0.1 $\Omega$，并网 1.6 MW；PV 8 串×250 并（组件 36 串×4 并，1000→1200 $\text{W}\cdot\text{m}^{-2}$、25 °C）；BESS 初始 SOC 50%、200 V（0.3→0.2 MW）。
- **效率平台** [pdf:p9–p10 Sec. V-B]：i9-12900H 2.50 GHz、16 GB RAM；三相 PET（9–45 PM），1 s、$1\ \mu$s 步长；VS2022 C++ 实现 PA 与 NA，对照 PSCAD DM 与 EHM [42]。

### 核心量化表（Table IV–VII [pdf:p10 Table IV–VII]）

| PM | 阶数 (NA/PA) | 单元 (NA/PA) | DM (s) | NA-VS 总/解 (s) | EHM (s, 倍) | PA-VS 总/解 (s) | PA 加速 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 9 | 69/56 | 187/61 | 127.5 | 16.105/13.632 | 17.7 (7.2×) | 2.168/1.234 | 58.8× |
| 18 | 132/101 | 367/115 | 263.7 | 51.751/46.906 | 20.7 (12.7×) | 3.732/2.012 | 70.7× |
| 27 | 195/146 | 547/169 | 668.1 | 183.026/174.940 | 28.0 (23.8×) | 6.660/3.728 | 100.3× |
| 36 | 258/191 | 727/223 | 1232.1 | 317.088/306.417 | 35.5 (34.7×) | 8.954/4.956 | 137.6× |
| 45 | 321/236 | 907/277 | 2619.0 | 974.406/959.411 | 63.1 (41.5×) | 12.836/7.966 | 204.0× |

- **PA 分环节耗时** [pdf:p10 Fig. 15]：修改矩阵 0.266–1.402 s（13%）、信息更新 0.486–2.944 s（24%）、控制及其他 0.182–0.524 s（6%）、网络求解 57%。
- **原稿口径与印刷注记**：① 摘要写相对 NA 最大误差 < 2% [pdf:p1 Abstract]（微电网 $v_{LVDC}$ MRE 1.57% [pdf:p9 Sec. V-A]），DAB 实测峰值误差 2.67% [pdf:p8 Sec. V-A]；② Table VII 耗时舍入 1 位小数，加速比按未舍入 3 位小数计算 [pdf:p10 Table VII]；③ 印刷微差：式 (5) 印 $k\neq i$ [pdf:p4 Eq. (5)]；式 (18) 左上块印 $\det|Y_P^r|/Y_{P\_xx}^r$、式 (20)–(24) 个别下标重复 [pdf:p6 Eq. (18)–(24)]；式 (28) 第二式左侧印 $y_{12}$（实指 $y_{22}$）[pdf:p12 Eq. (28)]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页与资产 | 展示内容 | 建议直看场景 |
|---|---|---|
| [pdf:p1 Sec. I] | 题名、作者、DOI、摘要与 NA 加速综述 | 核对身份与动机 |
| [pdf:p2 Fig. 1–2] | PE 端口示意、二端口拓扑、贡献与式 (1) | 核对端口定义与参考方向 |
| [pdf:p3 Fig. 3–4] | NA/PA 网表对比、元件分类图、式 (2)–(4) | 核对网表与冗余推导 |
| [pdf:p4 Table I] | 嵌入 Table I 元件印章、式 (5)–(9) | 必看原图读 Table I（缺表乱码） |
| [pdf:p5 Fig. 5–6] | 串并联撕裂图、式 (10)–(16) | 核对切分与串联 BBD |
| [pdf:p6 Eq. 17–24] | 并联撕裂式 (17)–(23) 与 Diakoptics 式 (24) | 核对 G 参数变换与下标 |
| [pdf:p7 Fig. 7–8] | 三对角 $G_{Pk}$ 与稀疏 $Q_k$ 图、流程图、式 (25) | 核对带状稀疏与单步流程 |
| [pdf:p8 Table II] | DAB 原理实物照、嵌入 Table II、示波器波形、微电网图 | 必看原图读 Table II 与量程 |
| [pdf:p9 Table III] | 嵌入 Table III（19 项参数）、多工况与功率波形、式 (26) | 必看原图读 Table III 及波形 |
| [pdf:p10 Table IV–VII] | 4 张嵌入效率阶数表、曲线、饼图、27 PM 对比 | 必看高清原图核对全量基准数 |
| [pdf:p11 Fig. 17–18] | 耗时与加速比曲线、三相与 LTI 边界、结论、Boost 与式 (27) | 核对趋势、边界与 Boost 求参 |
| [pdf:p12 App. A–B] | Boost 推导式 (28)–(31) 与参考文献 [1]–[36] | 核对矩阵 $M$ 与式 (28) 下标 |
| [pdf:p13 Refs 37–44] | 参考文献 [37]–[44]（含 EHM [42]）与作者履历 | 追溯 EHM 文献与作者背景 |
