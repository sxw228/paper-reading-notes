# A Widely Applicable Modeling and Efficient Simulation Method for Power Electronics Grids Based on Unit Switching Circuits

**作者**：Qihang Wang, Shuqing Zhang, Yingdong Wei, Shaopu Tang, Xiaorong Xie, Siqi Yu
**出处**：IEEE Transactions on Smart Grid, Vol. 14, No. 6, pp. 4194–4203
**年份**：2023
**DOI**：10.1109/tsg.2023.3261440
**Zotero key**：ENTJJJZG
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：10 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
多变流器电网 EMT 仿真在精度与效率间存在矛盾：传统二值电阻模型频繁修改导纳矩阵并触发 $O(n^3)$ 级 LU 分解，预存状态矩阵呈 $b^c$ 指数级内存膨胀，而平均化、关联离散电路（ADC）与常规解耦分别面临高频缺失、虚假损耗/振荡及收敛受限问题 [pdf:p1 Sec. I]。既有脉冲源对 VSC 模型难以推广至复杂拓扑，且缺乏对触发死区（数微秒级，可致工频电压降达 5% 并引入谐波）、步长内开关动作及闭锁/空载零电流状态的统一处理 [pdf:p1–p2 Sec. I]。

### 方法机制
1. **单元开关电路（USC）模块化等效**：将变流器拆分为微元 USC（文中给出半桥、H 桥、Buck 型 T-D-L-C 并联外电路三类常见 USC 及其脉冲源对等效），并可组合成串联、串并联与级联 H 桥等拓扑 [pdf:p2 Sec. II-A] [pdf:p2 Fig. 2–3]。
2. **端口转换矩阵与内节点消去**：对含 $n$ 节点、$m$ 个 USC 的变流器建立开关转换矩阵 $\mathbf{T}_i$ 与关联矩阵 $\mathbf{M}_{i,\text{left}}, \mathbf{M}_{i,\text{right}}$；步长内开关动作按导通占比 $d = t_{\text{open}}/\Delta t$ 加权 [pdf:p2–p3 Sec. II-B]。汇总方程 $\mathbf{TM}\mathbf{v}=\mathbf{0}$；当 $\mathbf{TM}$ 秩等于内节点数 $k$ 时抽取满秩块 $\mathbf{N}$ 消去 $\mathbf{v}_{\text{inner}}$，得到端口关系 $\mathbf{T}_{\text{converter}}$ 与 $\mathbf{i}_{\text{left}} = -(\mathbf{T}_{\text{converter}})^T\mathbf{i}_{\text{right}}$ [pdf:p3 Eq. (3)–(8)]。
3. **常导纳子网解耦与并行求解**：脉冲源对将电网解耦为多个子网，各子网导纳矩阵 $\mathbf{G}_i$ 恒定（节点按电压源端口、电流源端口、内部节点排序） [pdf:p4 Sec. II-C]。第 $t$ 步用第 $t-1$ 步相邻子网端口量计算注入源，各子网可并行独立求解，再输出给控制器生成下拍触发信号 [pdf:p4 Sec. II-D]。
4. **零电流与死区处理**：
   - **节点电压转移法（零电流/闭锁态）**：在 EMTP 诺顿支路中令脉冲电压源等于外端电压（$U_{n1}=U_{n2}$）、$I_{\text{eq}}=0$ 且电流源侧注流为 0，在不改变导纳矩阵的前提下实现端口零电流 [pdf:p4–p5 Sec. III-A]。
   - **状态机遍历法（IGBT 死区）**：结合触发信号与端口电流方向遍历单 USC 全部导通路径（计及 IGBT/二极管压降 $U_T, U_D$）以修正 $\mathbf{T}_{\text{converter}}$；文中以 H 桥列出 9 组完整逻辑状态与端口关系 [pdf:p5 Sec. III-B] [pdf:p5 Table I]。
5. **单步延时误差与数值特征**：以直流电容、交流 RL 支路及界面一步延时 $\tau$ 构成最小系统，对比解析解与隐式欧拉解，将误差分解为初值电压/电流系数 $B_1, B_2$ [pdf:p5–p6 Sec. IV-A]。交互延时缩小了稳定域，但当步长与最小响应时间常数之比 $x=RT/L, y=T/RC \le 0.01$ 时，单步误差系数处于 $10^{-5}$ 量级，数十至数百步累积误差 $<10^{-3}$，且在复数、重实及刚性两实特征值工况下随暂态结束趋于零 [pdf:p6–p7 Sec. IV-B–D]。

### 精确边界条件
- **已验证范围**：① 16 单元级联 H 桥（5 μs 步长，死区 0/10/15/20/30 μs，含外环电压开环控制）；② 双端 20 SM/桥臂 MMC-HVDC（100 μs 步长，6 s 含 4.0–4.2 s 单相故障）；③ 铁路贯通同相供电系统（单台 SPC 含 32 个 H 桥、16 台级联单相变压器与 16 个直流子网，10 μs 步长，含 $t<0.1\text{ s}$ 闭锁启动与 0.5–0.7 s 单相短路，闭环控制），均以 PSCAD 详细模型为基准并在 i7-1065G7 CPU 对比耗时 [pdf:p7–p9 Sec. V]。
- **显式前置条件**：非闭锁态要求 $\mathbf{TM}$ 秩 $\ge k$；精度与收敛要求 $x, y \le 0.01$（收敛底线为步长小于电路响应时间常数）；子网间与控-主电路间均存在一步解耦延时 [pdf:p3 Sec. II-B] [pdf:p5–p7 Sec. IV] [pdf:p8 Sec. V-C]。
- **未涵盖或未报告**：文中提及在 ZCU102 FPGA 上完成贯通同相供电项目 HIL 实时仿真，但未报告 FPGA 步长、资源占用、时钟频率或实测波形 [pdf:p9 Sec. V-C]；未报告级联 H 桥加速比、多核并行实测加速及器件微观开关暂态。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与变量
- **开关占比与端口关系** [pdf:p2–p3 Eq. (1)–(2)] [pdf:p3 Eq. (7)–(8)]：$d = t_{\text{open}}/\Delta t$；$\mathbf{T}_{i[f\times e]}\mathbf{v}_{i,\text{left}} = \mathbf{v}_{i,\text{right}}$；$\mathbf{v}_{\text{right}} = \mathbf{T}_{\text{converter}}\mathbf{v}_{\text{left}}$，$\mathbf{i}_{\text{left}} = -(\mathbf{T}_{\text{converter}})^T\mathbf{i}_{\text{right}}$。两电平三相 VSC 的 $\mathbf{T}_{\text{VSC}} = [d_a\ d_{\bar{a}};\ d_b\ d_{\bar{b}};\ d_c\ d_{\bar{c}}]$ [pdf:p3 Eq. (11)–(13)]。
- **常导纳子网方程与交互注入** [pdf:p4 Eq. (14)–(16)]：$\mathbf{G}_1 \mathbf{v}_1^t = \mathbf{i}_1^t - \mathbf{hist}_1^t$，其中电压源端口 $\mathbf{v}_{1-\text{port1}}^t$ 与电流源端口 $\mathbf{i}_{1-\text{port2}}^t$ 分别由上一拍相邻子网端口电压 $\mathbf{v}_2^{t-1}$ 与电流 $\mathbf{i}_1^{t-1}$ 经关联矩阵 $\mathbf{A}_{l,j}$ 和 $\mathbf{T}_{\text{converter},j}$ 线性映射得到。
- **最小系统延时误差分解** [pdf:p5–p6 Eq. (17)–(23)]：$x = RT/L$，$y = T/RC$，$\alpha = \sqrt{x^2-4xy}$，$\beta = \sqrt{x^2-4xy-4x^2y}$；暂态电容电压误差 $\Delta U = U(n) - u(nT) = B_1 U_0 + B_2 I_0 R$。
- **误差统计指标** [pdf:p7 Eq. (24)–(25)] [pdf:p9 Eq. (26)–(28)]：$E = \frac{1}{N}\sum|s_i-a_i|$，$E_{\text{increment}} = E - E_{\text{inherent}}$；$\text{Error}_{\text{ave}} = \frac{1}{n}\sum|x_i-y_i|$，$\text{Error}_{\text{max}} = \max|x_i-y_i|$，$\text{Error}_{\text{rel}} = \|x-y\|_2 / \|y\|_2$。

### 实验配置与核心量化结果
- **离线仿真平台与基准**：PSCAD 商业 EMT 软件作为基准与运行环境，CPU 为 Intel i7-1065G7 [pdf:p8 Sec. V-B] [pdf:p9 Sec. V-C]；HIL 平台仅提及 FPGA（ZCU102），未报告硬件配置与实测指标 [pdf:p9 Sec. V-C]。
- **表 A：级联 H 桥死区误差增量对比（5 μs 步长，对比 PSCAD）[pdf:p8 Table IV] [pdf:p9 Table V]**

| 波形测点 | 固有误差（0 μs） | 10 μs 改进前 / 改进后 | 20 μs 改进前 / 改进后 | 30 μs 改进前 / 改进后 | 15 μs 局部窗均值误差（改进前 / 改进后） |
|---|---:|---:|---:|---:|---:|
| $\text{IHE}_2$ (kA) | 0.000545 | 0.000085 / 0.000029 | 0.000191 / 0.000052 | 0.000288 / 0.000088 | 0.0019 / 0.000321（0.4975–0.498 s） |
| $\text{UG}_3$ (kV) | 0.397615 | 0.276787 / 0.018701 | 0.526507 / 0.034861 | 0.751842 / 0.007043 | 原文未单列 |
| $\text{UDsum}$ (kV) | 0.000927 | 0.000646 / 0.000035 | 0.001349 / 0.000082 | 0.001962 / 0.000027 | 0.00134 / 0.000196（0.4116–0.4134 s） |

> 注：30 μs 死区下，$\text{UG}_3$ 与 $\text{UDsum}$ 电压误差增量均降低超过 98% [pdf:p7–p8 Sec. V-A] [pdf:p9 Table V]。

- **表 B：MMC-HVDC 与铁路贯通同相供电系统（SPC）精度及耗时对比（i7-1065G7, PSCAD）[pdf:p8 Sec. V-B–C] [pdf:p9 Table VIII] [pdf:p10 Sec. VI]**

| 测试算例 | 仿真步长与时长 | 传统详细模型耗时 | USC 方法耗时 | 加速比 | 精度量化（对比 PSCAD） |
|---|---|---:|---:|---:|---|
| 双端 20 SM/桥臂 MMC-HVDC | 100 μs / 6 s | 330 s | 25 s | 13.2×（正文称 13×） | 仅给出 $I_a, U_a, E_{aP}$ 波形对比，未报误差数值 [pdf:p9 Table VI] |
| 贯通同相供电系统（单台 SPC） | 10 μs / 1 s | 70 s | 9 s | 7.78×（正文称近 8×） | $\text{IG}_1$: $\text{Error}_{\text{ave}}=0.0148\text{ kA}$, $\text{Error}_{\text{max}}=0.0658\text{ kA}$, $\text{Error}_{\text{rel}}=0.16\%$；$\text{UG0}$: $0.0425\text{ kV}$, $7.5035\text{ kA}$(原表单位), $0.0006\%$；$\text{UD}_1$: $0.0071\text{ kV}$, $0.0252\text{ kV}$, $0.0015\%$ [pdf:p9 Table VIII] |

### 原稿口径微差注记（中性记录）
- p6 正文称对 `Fig. 8(b)` 列写隐式欧拉方程 (20)–(21)，实际延时仿真电路为 p5 `Fig. 7(b)` [pdf:p5 Fig. 7] [pdf:p6 Sec. IV-A]。
- p7 正文称第 3 组参数对应刚性特征值 −16.9 与 −1183，但 p7 `Table III` 中 `No. 3` 为重根条件 $L=R^2C/4$，`No. 4`（$R=6, L=0.005, C=0.01$）才对应两相异实特征值 [pdf:p7 Sec. IV-D] [pdf:p7 Table III]。
- p8 Sec. V-C 将 `Fig. 10` 与 `Fig. 11` 所指互换：实际 `Fig. 10`（p8）为单台 SPC 拓扑，`Fig. 11`（p10）为贯通同相供电全网结构 [pdf:p8 Fig. 10] [pdf:p10 Fig. 11]。
- p9 `Table VI` 题注将电压 `EaP` 印为 `EAP CURRENT`；p8 正文及 p9 `Table VII/VIII` 题注写 `IG1, UD1, IHA1` 且称误差按 `(22)–(24)` 算，而表内实际为 `IG1, UG0, UD1` 且公式实为 `(26)–(28)`，`Table VIII` 中 `UG0` 的 `Error_max` 单位印为 `kA` [pdf:p8 Sec. V-C] [pdf:p9 Table VI–VIII]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 资产与章节 | 核心内容 | 建议直看场景 |
|---:|---|---|---|
| `[pdf:p1]` | 首页元信息、Sec. I | 题名、作者、DOI、摘要及四类 EMT 加速路线综述 | 核对元信息与既有路线分类口径 |
| `[pdf:p2]` | Fig. 1–3、Sec. I–II-B、Eq. (1) | VSC 脉冲源对、三类 USC 与组合变流器等效、Eq. (1) | 核对 USC 模块化定义与端口画法 |
| `[pdf:p3]` | Fig. 4、Sec. II-B、Eq. (2)–(12) | 子网解耦框图、关联矩阵、内节点消元与 VSC 示例 | 核对 $\mathbf{TM}$ 消元条件与 VSC 矩阵 |
| `[pdf:p4]` | Fig. 5–6、Sec. II-C–III-A、Eq. (13)–(16) | 诺顿支路、端口等值、常导纳迭代流程与零电流法 | 核对一步延时公式与端口排序 |
| `[pdf:p5]` | Table I、Fig. 7、Sec. III–IV-A、Eq. (17)–(19) | H 桥 9 态路径表（图）、最小系统电路及解析解 | 必看高清原图核对 Table I 全部开关逻辑 |
| `[pdf:p6]` | Table II、Fig. 8、Sec. IV-A–C、Eq. (20)–(23) | $B_1, B_2$ 曲面与等值线、16-HB 算例图与隐式欧拉解 | 核对误差系数曲面与级联 H 桥接线 |
| `[pdf:p7]` | Table III、Sec. IV-D、V-A、Eq. (24)–(25) | 4 组参数下 $|B_1|, |B_2|$ 演化曲线与死区试验设置 | 核对特征值收敛曲线及 $x=y=1$ 边界 |
| `[pdf:p8]` | Table IV、Fig. 9–10、Sec. V-A–C | 15 μs 死区局部波形误差、MMC 与单台 SPC 拓扑 | 核对死区局部波形与 MMC/SPC 接线 |
| `[pdf:p9]` | Table V–VIII、Sec. V-C、Eq. (26)–(28) | 死区误差增量表、MMC/SPC 波形与误差表、ZCU102 | 必看高清原图核对 Table V/VIII 数字与单位 |
| `[pdf:p10]` | Fig. 11、Sec. VI、References | 贯通同相供电全网图（含故障点）、结论与 14 篇文献 | 核对工程算例测点位置与结论加速比 |
