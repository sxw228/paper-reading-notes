# An Efficient Hierarchical Zonal Method for Large-Scale Circuit Simulation and Its Real-Time Application on More Electric Aircraft Microgrid

**作者**：Zhen Huang, Venkata Dinavahi
**出处**：IEEE Transactions on Industrial Electronics, Vol. 66, No. 7, pp. 5778–5786
**年份**：2019
**DOI**：10.1109/tie.2018.2870366
**Zotero key**：BB9CSDWX
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
节点分析法（PSCAD/EMTDC，求逆 $O(N^3)$、消元 $O(N^3/3)$）与状态空间法（MATLAB/Simulink，显式 $O(N^2)$ 但前向欧拉易失稳，隐式后向欧拉/梯形法为 $O(N^3)$）均混合拓扑与元件矩阵，大规模仿真低效 [pdf:p1–p2 Sec. I]。LIM/TLM 解耦法虚拟延迟缺乏标准公式、需试错，且 LIM 改动原电路 [pdf:p1–p2 Sec. I]。本文扩展前作 [20] 提出增强型甄氏法（EZM），解耦拓扑与元件动态并在波音 787 多电飞机（MEA）微电网 FPGA 实时平台验证 [pdf:p1–p2 Sec. I]。

### 方法机制
- **引理 1 与反对称阵 $T$**：$n$ 节点 $b$ 支路电路存在 $n-1$ 条独立支路电压，其余 $b-n+1$ 条电压可表为其纯加减组合，且该 $n-1$ 条电流可表为其余电流的纯加减组合；$b\times b$ 阵 $T$ 反对称（重排 $\bar{T}=-\bar{T}'$）[pdf:p2–p4 Sec. II]。
- **四步建模**：写关联阵 $A$（元素 $0,\pm1$）；删一行（宜连电压源）按 $n-1$ 电压源、$b-n+1$ 电流源拆为 $A_1,A_2$；由 $A_2'(A_1')^{-1}$ 求电压关系（$A_1'$ 稀疏，每行至多两非零元且至少一行单非零元）；按反对称补全电流关系得 $T$，免图论树与回路阵 [pdf:p2–p4 Sec. II]。
- **显式交替推进**：电压源输电压收电流，电流源输电流收电压 [pdf:p4 Fig. 2]；每步交替更新元件状态与 $T$ 加减，组件在 $t_n$ 用 $t_{n-1}$ 反馈而免每步求逆。拓扑不变时 $T$ 仅建一次，忽略构造串行 $O(N)$、全并行 $O(1)$ [pdf:p4 Sec. II]。支持分层分区嵌套（下层可用传统法）与按行多速率；无中线三相源按两独立源等效 [pdf:p4–p5 Sec. II]。
- **稳定性**：5 支路 RLC 解析表明前向欧拉 EZM 与状态空间稳定域一致；MEA 算例用 4 阶显式 RK4、$\Delta t=1\,\mu$s [pdf:p5–p6 Sec. III–IV]。

### 精确边界条件
- **已验证范围**：6 节点 9 支路单相 NPC 半桥单导通模态 $T$ 推导 [pdf:p2–p3 Fig. 1]；5 支路 RLC 稳定解析 [pdf:p5–p6 Fig. 4]；波音 787 MEA 在 VCU118-ES1 FPGA 上 $1\,\mu$s RK4 实时仿真与 PSCAD/EMTDC 四工况波形对比 [pdf:p6–p8 Sec. IV]。
- **显式前置条件**：须合法划分 $n-1$ 电压源与 $b-n+1$ 电流源并合并并联电容/串联电感 [pdf:p5 Sec. II]；电阻按并电压源作电流源、串电流源作电压源定类，**不适用纯电阻网络**（瞬态频率无穷大，须合并串并联电阻并入储能元件）[pdf:p5 Sec. II]；显式法仅**条件稳定**，需小步长或高阶显式法 [pdf:p4 Sec. II] [pdf:p6 Sec. III]；开关变拓扑须对新 $A_1'$ 求逆更新 $T$ [pdf:p4 Sec. II]。
- **未涵盖或未报告**：FPGA 资源（LUT/FF/DSP/BRAM）、主频、延迟周期、字长、综合工具及多开关片上 $T$ 切换 [pdf:p6–p8 Sec. IV]；MEA 节点/支路数、分层多速率细案、电气参数、开关频率及 PSCAD 步长 [pdf:p6–p8 Sec. IV]；量化误差（RMSE/最大误差）与加速比 [pdf:p7–p8 Sec. IV]；器件级开关暂态（篇幅略去）[pdf:p9 Sec. IV]；PC 控制器清单、通信延迟与 DAC 位数/采样率 [pdf:p6–p7 Sec. IV]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
- **拓扑阵与证明**（Eq. (1)–(12) [pdf:p2–p4 Sec. II]）：$u_{\rm dep}=A_2'(A_1')^{-1}u_{\rm ind}$，扩为蓝/红反对称阵 Eq. (4)。令全支路并联 $R_{bx}=1$ 与伴随源 $I_{bx}$，由 $u_b=M_1 I_b$、$i_b=(M_1+I)I_b$ 及对称阵 $M$ 得 $I_b=M^{-1}[u_{b(n-1)}',i_{b(b-n+1)}']'$，结合 $I_{bx}=i_{bx}-u_{bx}$、$M_{12}^{-1}=(M_{21}^{-1})'$ 证 $\bar{T}=-\bar{T}'$。
- **三相线量 $abc/dq$**（Eq. (13) [pdf:p5 Eq. (13)]）：$[x_{ab},x_{bc},x_{ca}]'$（$x_{ca}=-x_{ab}-x_{bc}$）乘 $2/(3\sqrt{3})$，$d/q$ 行对 $\theta+\pi/6,\theta-\pi/2,\theta+5\pi/6$ 取 $\cos$、$-\sin$，$o$ 行全为 $1/2$。
- **RLC 稳定判据**（Eq. (14)–(20) [pdf:p5–p6 Sec. III]）：Eq. (16)–(17) 等价 Eq. (15)，特征式 $[z-(1-\frac{\Delta t}{R_1C})][z-(1-\frac{R_2\Delta t}{L})]+\frac{\Delta t^2}{LC}=0$，判据 $(1-\frac{\Delta t}{R_1C})(1-\frac{R_2\Delta t}{L})+\frac{\Delta t^2}{LC}<1$。

### 实验配置
- **台架与算法**：Xilinx Virtex UltraScale+ VCU118-ES1 FPGA、Xilinx FMC-DAC 卡、Texas Instrument DAC34H8 板、SMA 线、Tektronix DPO 7054 示波器，光纤/USB 连台式机支持 HIL [pdf:p6–p7 Fig. 6]；算法 EZM+RK4（$\Delta t=1\,\mu$s），对比 PSCAD/EMTDC（步长未报，引 [13] v4.2.0）[pdf:p6–p7 Sec. IV] [pdf:p9 Ref. 13]。
- **波音 787 MEA**：4×250 kVA SG、2×225 kVA APU、1×RAT，经 CB 与功率管理中心接 4 条 230 V 变频 AC 母线（320–800 Hz）及 AC ESS 母线；4 负荷区含 WIPS、ATRU、$\pm270$ V DC、阻性负荷与全桥逆变器驱动 PMSM（ECS）；重要负荷区含 115/230 V AC、ATRU、28 V 航电母线及 Buck/Boost 电池补偿 [pdf:p7–p8 Fig. 5]。

### 核心量化表

**表 A：元件分类约定（复现 Table I [pdf:p5 Table I] 原图，文本层缺失）**

| 类型 | Table I 原文元件 | 规则 |
|---|---|---|
| Voltage-source-like | Resistors, Capacitors, Batteries, Generators, Switches (turn-on/on) | 合并并联电容；串电流源电阻 |
| Current-source-like | Resistors, Inductors, PV panels, Motors, Switches (turn-off/off) | 合并串联电感；并电压源电阻；忌纯电阻网 |

**表 B：复杂度、波音 787 MEA 四工况与硬件指标（四工况仅波形对比，误差未报）**

| 工况/维度 | 条件、观测变量与每格标尺 | 现象与未报告项 | 证据 |
|---|---|---|---|
| 复杂度 | 节点 $O(N^3)$(消元 $N^3/3$)/状态空间显式 $O(N^2)$ 隐式 $O(N^3)$/EZM $O(N)$ 并行 $O(1)$ | 无耗时与加速比实测 | [pdf:p1 Sec. I] [pdf:p4 Sec. II] |
| WIPS 突变 | Bus 1 0.1 s 33.12→63.96 kW、0.12 s 切回；$i_{\rm SG}$ 28 A、$u_{\rm SG}$ 200 V(150 μs 放大 99.24–100.74/119.18–120.68 ms)、$u_{\rm DC}$ 10 V(偏 550)、6 ms | 交直流暂态吻合 | [pdf:p7 Fig. 7] |
| PMSM 调速 | 负载 0.5 p.u.，5 s $\omega_{\rm ref}$ 1→0.6、6.5 s 回 1；$\omega$ 0.08(偏 0.84)、$T_e$ 0.4(偏 0.5)、$i_M$ 80 A、$u_{\rm DC}$ 10 V(偏 550)、400 ms | 约 1.5 s 稳态，直流含高频纹波 | [pdf:p7–p8 Fig. 8] |
| AC 短路 | A–B 短路 0.2–0.22 s；$u_{\rm AC}$ 150 V、$i_{\rm AC}$ 1000 A、$u_{\rm DC}$ 30 V(偏 450)、8 ms(0.19–0.27 s) | 交流不对称、直流跌落，切除恢复 | [pdf:p8 Fig. 9] |
| SG3 失电 | 0.25 s 脱 Bus 3、0.28 s 区 3 切 Bus 4；$u_{\rm AC3}$ 150 V、$u_{\rm DC3}$ 75 V(偏 375)、$u_{\rm DC4}$ 10 V(偏 550)、$u_{\rm DC28V}$ 1 V(偏 25)、6 ms | $u_{\rm DC3}$ 跌零恢复，$u_{\rm DC28V}$ 电池稳压未跌零 | [pdf:p8–p9 Fig. 10] |
| FPGA 指标 | VCU118-ES1，RK4，1 μs；LUT/FF/DSP/BRAM、主频、延迟、字长 | 原文未报告 | [pdf:p6–p7 Sec. IV] |

> **原稿微差**：4.A.1 拼 `Wind ice protection system`，Fig. 5 为 `Wing Ice Protection System` [pdf:p7 Fig. 5]；Fig. 7(e) 印 `i-offset: 550 V`，余图印 `y-offset: 550 V` [pdf:p7 Fig. 7]；Fig. 10 题注写 `(e) and (f)`，右列实标 `(e)`–`(h)` [pdf:p8 Fig. 10]；Eq. (10)–(11) 下标多右括号 $u_{b(n-1))}$ [pdf:p3 Eq. (10)–(11)]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页(印刷页) | 核心资产 | 内容要点与直看场景 |
|---|---|---|
| [pdf:p1 首页] (5778) | 题录、摘要、Sec. I | 出版元数据、DOI、复杂度与 LIM/TLM 综述（核题录与立题） |
| [pdf:p2 Sec. II] (5779) | Fig. 1、Lemma 1、Eq. (1) | NPC 6 节点 9 支路拓扑与等效图、关联阵 $A$（核支路方向/符号） |
| [pdf:p3 Eq. (4)] (5780) | Eq. (2)–(12)、**Eq. (4) 图** | $A_1,A_2$、$9\times9$ 蓝/红反对称阵与证明（**必看**：Eq. (4) 无文本层） |
| [pdf:p4 Fig. 2] (5781) | Fig. 2(a)(b) | 证明收尾、EZM 时空交替框图与 6 项特性（核 $t_{n-1}\to t_n$ 交互） |
| [pdf:p5 Table I] (5782) | **Table I 图**、Fig. 3–4、Eq. (13)–(15) | 多速率、元件表与电阻禁区、三相变换、RLC（**必看**：Table I 无文本层） |
| [pdf:p6 Sec. III–IV] (5783) | Eq. (16)–(20)、Sec. IV | RLC 阵与稳定判据、显/隐式与 RK4/$1\,\mu$s（复核稳定式与步长） |
| [pdf:p7 Fig. 5–7] (5784) | **Fig. 5–6**、**Fig. 7(a)–(j)** | 波音 787 架构、VCU118+DAC34H8+DPO 7054 实拍、WIPS 波形（**必看**） |
| [pdf:p8 Fig. 8–10] (5785) | **Fig. 8–10** 对比波形 | PMSM、AC 短路、SG3 失电 EZM/PSCAD 对比（**必看**，核 Fig. 10 题注） |
| [pdf:p9 Sec. V] (5786) | Sec. V、Ref. [1]–[28]、简介 | MIL-STD-704F、略去开关暂态声明与前作 [20]（核引文与边界） |
