# Variable Time-Stepping Modular Multilevel Converter Model for Fast and Parallel Transient Simulation of Multiterminal DC Grid

**作者**：Ning Lin, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, vol. 66, no. 9, pp. 6661–6670
**年份**：2019
**DOI**：10.1109/tie.2018.2880671
**Zotero key**：DTD3ZZTF
**卡片形态**：P1 事实与证据索引卡（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多端直流电网（MTDC）规模扩大并引入模块化多电平换流器（MMC）器件级开关模型时，传统固定步长（FTS）电磁暂态（EMT）仿真需极小步长（10 ns）与反复 Newton–Raphson（N-R）迭代，CPU 耗时极长且易发散 [pdf:p1 Sec. I]、[pdf:p5 Sec. III-C]；常见降阶模型（桥臂合并等效或平均值模型）在直流故障下忽略续流二极管或缺乏真实开关阻抗，难给故障电流、电热应力与结温 [pdf:p1 Sec. I]、[pdf:p7–p8 Sec. V-C]。

### 方法机制
1. **三类变步长（VTS）判据与混合同步**：事件关联判据按故障、开关触发的 $dv/dt$、$di/dt$ 调步长（非线性模型以栅射电容电压 $v_{Cge}$ 变化率指示开关） [pdf:p2 Sec. II-A]、[pdf:p5 Sec. III-C]；局部截断误差（LTE）判据比较隐式四阶 Adams–Moulton（AM）预测值 $\bar{y}_{n+1}$ 与单步法（后向欧拉/梯形法）节点解 $y_{n+1}$ 的相对误差 $\epsilon$ [pdf:p2 Sec. II-B]；N-R 迭代次数判据专用于非线性模型，稳态迭代少放大至上限、暂态迭代多缩小至下限 [pdf:p2 Sec. II-C]、[pdf:p5 Sec. III-C]。步长初始化取小值，按需倍增至上限或先退至次大值再逐级折半；直流线路与风场用全局 FTS（$\Delta T$），各 MMC 取全站子模块（SM）最小步长作局部 VTS，待所有 VTS 时刻超过 $T$ 后全局 FTS 才推进 [pdf:p2–p3 Sec. II-D]、[pdf:p3 Fig. 1]、[pdf:p5 Sec. III-C]。
2. **电路分割与两类开关模型**：用带 1 步延迟的电压-电流源耦合将三相 $(N+1)$ 电平 MMC 分为 $6N$ 个独立 SM 与 1 个 5 节点线性主电路（共 $6N+1$ 子系统），适配 GPU SIMT 并行 [pdf:p3 Sec. III]、[pdf:p3 Fig. 2]、[pdf:p4 Fig. 3]。开关模型含线性二态模型（TSSM，HBSM 2 节点，适用 LTE/事件判据）与非线性电热行为模型（NBM，5 节点 IGBT/二极管含沟道/拖尾电流、反向恢复与热阻网络；HBSM 8 节点、FBSM 13 节点） [pdf:p3–p5 Sec. III-A–C]、[pdf:p4 Fig. 4]。
3. **GPU 动态并行内核**：在 Tesla V100（计算能力 7.0）上由 CPU 经 PCIe 3.0 启动 `kernel0`，GPU 内部动态嵌套启动元件内核及 VTS 设备函数；SM 线程并行迭代并写回次数 $K_{NRi}$ 至全局内存，同步取最大值 $K_{NR}$ 映射下一步长 [pdf:p5–p6 Sec. IV]、[pdf:p5 Fig. 5]、[pdf:p6 Fig. 6]。

### 精确边界条件
- **已验证范围**：CPU 验证单相 5–33 电平 NBM-MMC（0.1 s，1 kHz，与 SaberRD 对标至 9 电平）及 51–401 电平 TSSM-HVDC（1 s）；CPU/GPU 验证 $\pm 100$ kV 四端 NBM-MTDC（含两座 100 台 DFIG 聚合风场、Bergeron 线路，51–401 电平 HBSM/FBSM，0.1 s 测速及 201 电平双极短路与风速斜坡，与 PSCAD/EMTDC 对标） [pdf:p6–p9 Sec. V]。
- **显式前置条件**：电压-电流源解耦假设相邻步长桥臂电流变化极小；整站 VTS 取全站 SM 最小步长，故电平升高、异步开关增多时 VTS 加速比下降 [pdf:p3 Sec. III]、[pdf:p9 Sec. V-C]；Table III 中 CPU FTS 耗时系由 10 ns 步长短时段运行推算 [pdf:p8 Sec. V-C]。
- **本文未涵盖或未报告**：未实现实时仿真（四端 0.1 s NBM 在 GPU 最快需 22.1–23.2 s）；未报告收敛阈值 $\zeta$、$dv/dt$ 阈值及 $K_{NR}\!\to\!\Delta t$ 映射表；未报告 GPU 线程块 $(a,b)$ 配置与 PCIe 开销占比；未报告热网络 $Z_{th}$ 阶数与参数；未涵盖交流侧、单极接地及 SM 内部故障 [pdf:p5–p10 Sec. IV–Appendix]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **四阶 AM 与 LTE**：$\bar{y}_{n+1}=y_n+\frac{\Delta\tilde{t}}{24}(9F_{n+1}+19F_n-5F_{n-1}+F_{n-2})$，$\epsilon=|(\bar{y}_{n+1}-y_{n+1})/\bar{y}_{n+1}|\times 100\%$；电容 $F_m=(G_C U_C-I_{Ceq})/C$，电感 $F_m=U_L/L$ [pdf:p2 Eq. (5)–(6)]、[pdf:p4 Eq. (10), Eq. (14)]。
- **N-R 迭代与收敛**：${}_n\mathbf{U}^k={}_n(\mathbf{G}^{-1})^k\cdot{}_n\mathbf{J}^k$，$\|({}_n\mathbf{U}^{k+1}-{}_n\mathbf{U}^k)/{}_n\mathbf{U}^{k+1}\|\le\zeta$ [pdf:p2 Eq. (7)–(8)]。
- **主电路与桥臂电流**：5 节点导纳阵 $\mathbf{G}=\mathbf{G}_{ext}+[2G_\Sigma\mathbf{I}_3,[-G_\Sigma]_{3\times 2};[-G_\Sigma]_{2\times 3},(3G_\Sigma+G_{C_C})\mathbf{I}_2]$；上/下桥臂电流 $I_{arm}=G_\Sigma(U_4-U_k)-J_{\Sigma u}$ 或 $G_\Sigma(U_k-U_5)-J_{\Sigma d}$ [pdf:p4 Eq. (11)–(13)]。
- **NBM 与联络线**：$i_{mos}$ 分截止、线性区 $a_2 v_d^z(1-\frac{b_2}{a_2}v_d)$、饱和区 $(v_{Cge}-V_t)^2/(a_1+b_1(v_{Cge}-V_t))$ 三段；$i_{tail}=(|\frac{v_{tail}}{r_{tail}}-i_{mos}|+(\frac{v_{tail}}{r_{tail}}-i_{mos}))\frac{i_{rat}}{2}$；$I_d=I_s(e^{V_j/(nV_T)}-1)$；$I_{exc}=2\frac{I_{dc1}-I_{dc2}}{Z_{TL}+4Z_L}Z_L$ [pdf:p4 Eq. (15)–(17)]、[pdf:p6 Eq. (20)]。
- **原稿印刷口径注记**：(a) [pdf:p3 Eq. (9)] 与 [pdf:p6 Fig. 6] 右侧导纳阵未印 $^{-1}$；(b) [pdf:p5 Eq. (19)] NBM-HBSM 电流向量第三项印为 $[0\;\mathbf{G}_{T1\times 4}]$（与第二项 $[\mathbf{J}_{T1\times 5}\;0]$ 符号不一）。

### 实验与仿真配置
- **硬件与对标**：Intel Xeon E5-2698 v4（2.2 GHz，192 GB RAM，Win10）与 NVIDIA Tesla V100（5120 CUDA 核，16 GB HBM2，900 GB/s，CUDA C）；器件级对标 SaberRD（内置 VTS 上限 500 ns），系统级对标 PSCAD/EMTDC（FTS 20 μs，默认导通电阻 0.4 mΩ） [pdf:p5 Sec. IV-A]、[pdf:p6 Sec. V-A]、[pdf:p7 Sec. V-C]。
- **系统与器件参数**：四端 $\pm 100$ kV MTDC（400 MW、交流 135 kV、201 电平、桥臂电感 50 mH、SM 电容 20 mF、平波电抗 100 mH/1 Ω）；直流线路 Bergeron 100 km（10 mΩ/km、0.1 mH/km、0.3 μF/km）；每风场聚合 100 台 DFIG；IGBT 为 BSM 300GA 160D（$V_t=6.3$ V、$C_{ge}=40$ nF、$r_g=5$ Ω 等）；步长为系统 FTS 20 μs + NBM VTS 10–500 ns（TSSM 1–30 μs，误差 <5%） [pdf:p6–p7 Sec. V-A–B]、[pdf:p9–p10 Appendix]。

### 核心量化结果表（据高清页图核录）

**表 2-1：单相 NBM-MMC（0.1 s，1 kHz，8 kV）CPU 耗时与加速比** [pdf:p7 Table I]

|电平|SaberRD(s)|FTS(s)|Event(s)|LTE(s)|N-R(s)|$Sp_1$|$Sp_2$|
|-|-|-|-|-|-|-|-|
|5-L|247|218|28.1|29.3|13.8|18|16|
|7-L|367|303|44.6|40.3|20.0|18|15|
|9-L|608|557|65.1|50.4|42.5|14|13|
|17-L|—|653|183.6|132.9|60.1|—|11|
|33-L|—|1102|555.2|305.3|142.6|—|8|

**表 2-2：TSSM-HVDC（1 s，LTE，1–30 μs）CPU 耗时与加速比** [pdf:p7 Table II]

|电平|HBSM FTS/VTS(s)|$Sp_3$|FBSM FTS/VTS(s)|$Sp_4$|
|-|-|-|-|-|
|51-L|23.2 / 0.91|25|80.3 / 2.80|29|
|101-L|41.6 / 1.53|27|155.3 / 5.50|28|
|201-L|77.1 / 3.67|21|310.2 / 10.63|29|
|401-L|149.4 / 5.33|28|628.7 / 21.03|29|

**表 2-3：四端 NBM-MTDC（0.1 s，200 Hz，FTS 10 ns，VTS 10–500 ns）CPU/GPU 耗时与加速比** [pdf:p9 Table III]

|电平|CPU HBSM FTS/VTS|$Sp_5$|GPU HBSM FTS/VTS|$Sp_6$|$Sp_7$|CPU FBSM FTS/VTS|$Sp_8$|GPU FBSM FTS/VTS|$Sp_9$|$Sp_{10}$|
|-|-|-|-|-|-|-|-|-|-|-|
|51-L|11539 / 349|33|554 / 23.2|24|497|25471 / 571|45|1181 / 79|15|322|
|101-L|24442 / 821|30|550 / 22.1|25|1106|51421 / 1138|45|1155 / 133|8.7|387|
|201-L|50484 / 1574|32|548 / 26.4|21|1912|94309 / 2201|43|1355 / 154|8.8|612|
|401-L|102084 / 3177|32|574 / 75.0|7.7|1361|186410 / 4409|42|1203 / 197|6.1|946|

注：表 2-1 中 $Sp_1=\text{SaberRD/N-R}$、$Sp_2=\text{FTS/N-R}$；表 2-3 耗时单位均为 s，$Sp_7,Sp_{10}$ 为 GPU VTS 相对 CPU FTS 总加速比。

- **故障与风速工况**：强电网双极 1 Ω 短路（$t=5$ s）时，HBSM 闭锁后残余线压 25 kV、直流电流 9.4 kA，下管结温 $T_{vj2}$ 急升（正文述超 140 °C，图 10(c) 纵轴标至 120 °C 且曲线溢出顶线）；FBSM 闭锁后归零 [pdf:p7–p8 Sec. V-C]、[pdf:p8 Fig. 10]。风场支撑 HBSM 短路时 MMC1 相压峰值由约 90 kV 跌至约 0，$I_{dc3}$ 升至约 10 kA [pdf:p8 Fig. 11]。风速斜坡（$t=12$ s，1 s 内 8→11 m/s 及反向）下单台 DFIG 由约 750 kW 升至 2.0 MW，$I_{exc}$ 吻合 Eq. (20) [pdf:p8–p9 Sec. V-C]、[pdf:p9 Fig. 12]。

## 3. 视觉与证据地图（逐页回查索引）

|页|章节与资产|内容摘要|建议直看场景|
|-|-|-|-|
|[pdf:p1 Sec. I]|题名、摘要、Sec. I|书目信息、动机与现有模型局限|核对出处、作者与立论|
|[pdf:p2 Sec. II]|Sec. I、II-A–D、Eq.(1)–(8)|三类 VTS 判据公式与步长律|复核 AM-LTE 与 N-R 判据|
|[pdf:p3 Fig. 1–2]|Sec. II-D、III、Fig.1–2、Eq.(9)|混合同步图、MMC 分割图与 TSSM|核查同步、$6N+1$ 分割与 Eq.(9)|
|[pdf:p4 Fig. 3–4]|Sec. III-B–C、Fig.3–4、Eq.(10)–(17)|5 节点主电路与电热 IGBT/二极管模型|核对矩阵与器件等效电路|
|[pdf:p5 Fig. 5]|Sec. III-C、IV-A–B、Fig.5、Eq.(18)–(19)|NBM 8×8 组装与 V100 动态并行图|核对 Eq.(19) 笔误与 GPU 架构|
|[pdf:p6 Fig. 6–7]|Sec. IV-B、V-A–B、Fig.6–7、Eq.(20)|SM 内核交互、四端风电 MTDC 与控制|核查同步、拓扑、PSC 与平台|
|[pdf:p7 Table I–II]|Sec. V-B–C、Fig.8–9、Table I–II|9 电平 VTS/器件波形、CPU 效率图片表|必看原图：核录 Table I–II（文本空白）|
|[pdf:p8 Fig. 10–11]|Sec. V-C、Fig.10–11|强电网/风场双极短路与结温对比|核对电阻敏感性与图 10(c) 纵轴|
|[pdf:p9 Table III]|Sec. V-C、VI、Appendix、Table III、Fig.12|四端 NBM 耗时图片表、风速动态与参数|必看原图：核录 Table III（文本空白）|
|[pdf:p10 Appendix]|Appendix、Ref.[1]–[22]、作者|IGBT/二极管电学参数与引文|核对器件参数与文献溯源|
