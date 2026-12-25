# A Generalized High-Order Nodal Formulation for Accelerated Electromagnetic Transient Simulation

**作者**：Kaiyang Huang, Min Xiong, Yang Liu, Kai Sun, and Feng Qiu
**出处**：IEEE Open Access Journal of Power and Energy
**年份**：2026
**DOI**：10.1109/oajpe.2026.3652419
**Zotero key**：EWAR4WII
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：传统 EMT 节点法多用梯形法（TR）或向后欧拉法（BE）。TR 为 2 阶 A-稳定而非 L-稳定，快暂态/开关突变下易振荡且需小步长；既有 2 级 DIRK 节点法（XTAP）固定 2 级，缺乏推广至任意高阶并复用步内分解的统一框架 [pdf:p1–p2 Sec. I] [pdf:p3 Sec. II-B]。
- **方法机制**：针对刚性 ODE $\dot{x}=f(x,t)$，用下三角 L-稳定 DIRK 顺序求各中间级 [pdf:p2–p3 Sec. II-A–B]，施加两条件：① 刚性精确 $c_s=1, b_i=a_{si}$，使 $x_{n+1}=x_n^s$，省末步组合；② 单对角 $a_{11}=\dots=a_{ss}$（SDIRK），使步内 $s$ 级共用同一电导矩阵 $G$ [pdf:p4 Eq. (8)]。据此在 $abc$ 相域导出 $\Pi$ 型串联 $R$-$L$ 与并联 $C$ 的高阶伴随电路 [pdf:p4–p5 Figs. 2–4]。Algorithm 1 仅在初始或拓扑改变时装配并稀疏分解 $G$，步内 $s$ 级递推更新历史电流与右端项，复用分解求电压 [pdf:p5–p6 Algorithm 1]。文末给出 DIRK2（2 级，$a_{ii}=1-\sqrt{2}/2$）、DIRK3（3 级，$a_{ii}=0.4358665215$）、DIRK4（5 级，$a_{ii}=1/4$）及引自 [43] 的 DIRK5（显式首级 ESDIRK，6 行中首行全零省略，实际隐式 5 级，$a_{ii}=3282482714977/11805205429139$）[pdf:p7 Table 4] [pdf:p8 Sec. III-A] [pdf:p10 Table 8] [pdf:p11 Eqs. (16)–(18)]。
- **边界与未报告项**：已验 4 节点故障、100 kHz Buck 切换与 1170 节点故障/振荡/非线性负荷 [pdf:p6 Sec. III-A] [pdf:p8–p9 Sec. III-B–C]。作者指出：① 开关或拓扑改变须重建并重分解 $G$ [pdf:p5 Sec. II-C]；② 高频密集开关削弱复用收益，DIRK5 劣于 DIRK3，此时宜用低阶（如 DIRK3），稀疏开关或严容限时 DIRK5 占优 [pdf:p6 Sec. II-D] [pdf:p8–p9 Sec. III-B]；③ L-稳定不保证不稳定系统稳定 [pdf:p3–p4 Sec. II-B]。未报告：4 节点元件值与 1170 节点拓扑细节（仅引 [49]）[pdf:p6 Sec. III-A] [pdf:p9 Sec. III-C]；电机、分布/频变线路、闭环控制及开关插值定位；虽提及兼容 SuperLU 与 ParaEMT 的 BBD 并行，但无并行、GPU 或实时硬件实测 [pdf:p5–p6 Sec. II-D]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：$R$-$L$ 支路 $i_n^k=i_{hist}^k+G_{eq}^{RL}v_n^k$，$G_{eq}^{RL}=\Delta t a_{ss}/(L+\Delta t a_{ss}R)$，$i_{hist}^k=(G_{eq}^{RL}/a_{ss})[(L/\Delta t)i_n+\sum_{j=1}^{k-1}a_{kj}(v_n^j-Ri_n^j)]$ [pdf:p4 Eqs. (9)–(10)]；电容 $i_n^k=i_{hist}^k+G_{eq}^Cv_n^k$，$G_{eq}^C=C/(\Delta t a_{ss})$，$i_{hist}^k=-G_{eq}^Cv_n-\sum_{j=1}^{k-1}(a_{kj}/a_{ss})i_n^j$ [pdf:p5 Eqs. (12)–(13)]；节点方程 $Gv_{bus}^{(i)}=i_s(t_n+c_i\Delta t)+i_{hist}^{(i)}$ [pdf:p5 Eq. (14)]；效率 $\text{Eff}=\Delta t_{\text{step}}/(n_{\text{stage}}\Delta t_{\text{trap}})$ [pdf:p7 Eq. (15)]。
- **算例配置**：① **4 节点**：3 $\Pi$ 线、2 电流源、2 $R$-$L$ 负荷；0.5 s Bus 2 三相故障、0.6 s 清除；基准 TR（0.5 µs）[pdf:p6 Fig. 5, Sec. III-A]。② **Buck**：8 V、5 µH、100 µF、10 Ω、100 kHz、占空比 0.5；零初态 1100 周期，每周期 ON/OFF 重建 $G$；基准步长未报告 [pdf:p8 Fig. 13, Table 5]。③ **1170 节点**：i7-13700K/32 GB RAM，MATLAB 2023 转 C/MEX；网络见 [49]，0.1 s Bus 10 三相故障持续 0.2 s，Bus 30 A 相注 1 Hz $0.32\sin(2\pi t)$ p.u. 振荡，Bus 39 设 4.59%（3000 MW）开关并联电感非线性负荷，仿至 0.35 s；基准 TR（0.5 µs），统计故障后（0.30–0.35 s）耗时与归一化最大误差 [pdf:p9 Sec. III-C]。

**表 A：4 节点最大电压误差（p.u.）与同容限步长** [pdf:p6 Table 1] [pdf:p7 Tables 2–4]
|方法|级|Pre(50/100µs)|Fault(50/100µs)|Post(50/100µs)|最大误差步长(Tol1/2)|平均误差步长(Tol1/2)|
|---|---|---|---|---|---|---|
|TR|1|1.7e-5/7.1e-5|0.33/0.91|0.33/0.74|50/100 µs|50/100 µs|
|DIRK2|2|2.5e-5/1.0e-4|0.16/0.54|0.17/0.49|75/175 µs|80/200 µs|
|DIRK3|3|4.0e-6/2.7e-5|0.03/0.19|0.04/0.19|130/500 µs|200/450 µs|
|DIRK4|5|6.0e-9/1.4e-7|4.1e-4/6.5e-3|6.2e-4/9.5e-3|250/600 µs|未单列|
|DIRK5|5|6.9e-11/2.6e-9|8.6e-5/2.6e-3|1.5e-4/4.5e-3|350/800 µs|400/1000 µs|

*注：Tol1/2 为 TR 50/100 µs 参考误差；DIRK5 与 DIRK4 同级占优，Table 3 略 DIRK4 [pdf:p7–p8 Sec. III-A]。*

**表 B：Buck（1100 周期）** [pdf:p8 Sec. III-B] [pdf:p9 Table 6]
|方法|步长(µs)|CPU(s)|电压最大误差|备注|
|---|---|---|---|---|
|DIRK3|0.5|0.41|4.85e-6|高频开关综合最优|
|DIRK5|0.5|0.63|5.74e-9|精度最高，重分解增耗时|
|TR|0.1|0.49|2.79e-5|达 DIRK3 精度需 0.05 µs/0.84 s|

**表 C：1170 节点故障后（0.30–0.35 s）** [pdf:p10 Table 7]
|方法|阶/级|步长(µs)|误差(%)|≤5%|CPU(s)|加速比|
|---|---|---|---|---|---|---|
|DIRK5|5/5|25.0|0.73|Yes|19.32|1.76|
|DIRK5|5/5|50.0|2.11|No*|9.93|3.42|
|TR|2/1|2.5|1.91|Yes|33.99|1.00|
|TR|2/1|5.0/7.5|7.86/17.54|No|17.22/11.36|—|
|TR|2/1|10.0/25.0|30.20/74.85|No|8.89/3.47|—|
|BE|1/1|1.0/5.0|44.87/84.16|No|89.35/19.04|—|

*注：加速比基准 TR@2.5 µs；DIRK5@50 µs 误差 2.11% 但表印 `No`，Sec. IV 按 ≤5% 计（约 3.4×）[pdf:p10 Table 7, Sec. IV]。*

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 资产 | 内容与回查场景 |
|---|---|---|
| [pdf:p1] | Abstract、Sec. I | 题录、作者、DOI、资助与背景 |
| [pdf:p2] | Sec. I–II-A、Eq. (1) | 节点法/XTAP 综述与 ODE |
| [pdf:p3] | Fig. 1、Eqs. (2)–(4)、Sec. II-B | RK/DIRK 系数表与 L-稳定 |
| [pdf:p4] | Figs. 2–3、Sec. II-C、Eqs. (5)–(11) | 串联 $R$-$L$ 伴随电路推导 |
| [pdf:p5] | Fig. 4、Alg. 1、Eqs. (12)–(14) | 电容伴随电路、分解复用伪代码 |
| [pdf:p6] | Sec. II-D、III-A、Tab. 1、Figs. 5–6 | BBD、4 节点图、Tab. 1（图） |
| [pdf:p7] | Figs. 7–11、Tabs. 2–4、Eq. (15) | 波形放大、步长/级数表（图） |
| [pdf:p8] | Figs. 12–14、Sec. III-B、Tab. 5 | 效率图、Buck 电路与 Tab. 5（图） |
| [pdf:p9] | Fig. 15、Tab. 6、Sec. III-C | Buck 放大与 Tab. 6（图）、大网设置 |
| [pdf:p10] | Tabs. 7–8、Figs. 16–17、Sec. IV | 大网/DIRK5 表（图）、波形与结论 |
| [pdf:p11] | Eqs. (16)–(18)、Ref. [1]–[35] | DIRK2/3/4 表（误标 (17) 为 (16)） |
| [pdf:p12] | Ref. [36]–[50]、作者简介 | 文献 [43][44][45][49] 与履历 |
