# Creating an Electromagnetic Transients Program in MATLAB: MatEMTP

**作者**：Jean Mahseredjian, Fernando Alvarado
**出处**：IEEE Transactions on Power Delivery, Vol. 12, No. 1, pp. 380–388（96 WM 098-4 PWRD，含 Discussion 与 Closure）
**年份**：1997
**DOI**：10.1109/61.568262
**Zotero key**：J2DWNXG9
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 核心问题
传统电磁暂态程序（如 FORTRAN-77 编写的 EMTP）采用封闭逐行编码，网络方程稀释在冗长代码中，单元件分散多处，制约模块化、扩展与新算法试验 `[pdf:p1 Sec. 1]`。本文基于 MATLAB 稀疏矩阵与免编译纯 M-file 构建独立仿真程序 MatEMTP（非耦合接口），以极少代码直接映射网络矩阵方程并放宽拓扑限制 `[pdf:p1 Sec. 1]` `[pdf:p3 Sec. 3.a]` `[pdf:p9 Closure]`。

### 方法机制
1. **增广稀疏 MNA 核心方程**：在改进节点法中显式并入电压源关联阵 $V_a$ 与开关矩阵 $S_a, S_0$，统一支撑频域稳态初始化与固定步长 $\Delta t$ 时域求解 `[pdf:p1–p2 Sec. 2.a–2.b]`。拓扑变位仅改开关子块免重建 $Y_n$；支持非接地电压源、浮空开关及支路间约束，自动求开关电流并凭 $S_a$ 线性相关性剔除冗余开关环路 `[pdf:p2 Sec. 2.b]`。
2. **向量化元件与无指针传输线**：默认梯形法，允许单元件按接口用后向欧拉处理间断或自定义初值启动；多相耦合元件以分块对角导纳 $Y_x$ 与关联阵 $M_a$ 批装配 `[pdf:p2 Sec. 2.c]`。无损分布参数线（`tlmod.m`）用二维稀疏历史阵与稀疏旋转矩阵 `Trotate` 替代指针管理延时历史波 `[pdf:p4 Sec. 3.b]`。
3. **多频初始化与条件 LU 复用**：`steadylin.m` 与 `steady1.m` 排序去重源频率，逐频求解复数增广系统并叠加 $t=0$ 初值 `[pdf:p6 Appendix A]`；`timeloop.m` 仅在 `reBuild` 置位（首步或开关变位）时重装并稀疏 LU 分解，其余步复用三角因子回代 `[pdf:p6–p7 Appendix B]`。
4. **数据驱动模块化与 GUI**：输入处理器解析标准 EMTP 语法生成 `case.m`、模型选择器（`mglobal.m` 及 `msource.m`、`mbranch.m`、`mswitch.m`）与 `organizer`（序贯调用 `matemtp.m`、`case.m`、`start.m`、`timeloop.m`），元件按请求码 `ido` 响应 `[pdf:p3–p4 Sec. 3.a–3.b, Fig. 2]`。启动面板基于 MATLAB GUI，原理图输入依托 SIMULINK 模块封装并转网表 `[pdf:p4–p5 Sec. 3.c, Fig. 4–5]`。

### 精确边界条件
- **已验证范围**：离线定步长仿真与多频线性稳态初始化，含 3 组与标准 EMTP 对照的线性算例：6 节点多频含开关 RLC 网络、三相 15 mile 230 kV 耦合 $\pi$ 节电缆合闸、1503 节点恒定分布参数线冲击波（另含 500 段单相裁剪） `[pdf:p5–p6 Sec. 4–5]`。
- **显式前置条件**：固定步长 $\Delta t$ `[pdf:p2 Sec. 2.a]`；依赖 MATLAB 稀疏矩阵与 SIMULINK（仅原理图 GUI） `[pdf:p1 Sec. 1]` `[pdf:p5 Sec. 3.c]`；Case 1 取得 $\text{eratio}\cong 0.25$ 须修改 EMTP [11] 关 7.95 s 前绘图存储 `[pdf:p6 Sec. 5]`；Case 3 须在 EMTP 断开电晕支路以匹配恒定参数线 `[pdf:p5 Sec. 4.c]`；SIMULINK 1.3c 缺电气节点概念（强制箭头与方框图），且作者经验称状态变量超 50 个即显著变慢 `[pdf:p5 Sec. 3.c]` `[pdf:p9 Closure]`。
- **本文未涵盖或未报告**：未含电晕模型 `[pdf:p5 Sec. 4.c]`；未验证非线性元件、变流器、电机、变压器、频变参数线及控制联仿实测（Closure 仅提 SIMULINK 控制联接构想） `[pdf:p5 Sec. 4]` `[pdf:p9 Closure]`；未报主机硬件、操作系统、MATLAB 版本、绝对秒数、内存与定量误差 `[pdf:p5–p6 Sec. 4–5]`；未报 Case 2 与 Case 3 步长 $\Delta t$ 及 Case 2 节点数 `[pdf:p5 Sec. 4.b–4.c]`；未实现 MEX-files 或自动编译器加速 `[pdf:p6 Sec. 5]`。

## 2. 关键公式、实验配置与核心量化表

### 核心公式与代码关系
- **增广稀疏网络方程** `[pdf:p2 Eq. (1)]`：
  $$\begin{bmatrix}\mathbf{Y}_n&\mathbf{V}_a^t&\mathbf{S}_a^t \\ \mathbf{V}_a&\mathbf{0}_{V_s}&\mathbf{0}_{V_s S} \\ \mathbf{S}_a&\mathbf{0}_{V_s S}^t&\mathbf{S}_0\end{bmatrix}\begin{bmatrix}\mathbf{V}_n \\ \mathbf{I}_{V_s} \\ \mathbf{I}_S\end{bmatrix}=\begin{bmatrix}\mathbf{I}_n \\ \mathbf{V}_s \\ \mathbf{0}\end{bmatrix}$$
  $Y_n$（$n\times n$）为不含开关节点导纳阵；$V_a$（$n_{V_s}\times n$）、$S_a$（$n_S\times n$）为电压源与闭合开关关联阵；$S_0$（$n_S\times n_S$）使断开开关电流置零（代码 `Sz=sparse(1:nS,1:nS,~Sactive)` `[pdf:p6–p7 Appendix A–B]`）；右端为已知注入电流 $I_n$ 与源电压 $V_s$。
- **多相耦合元件与装配律** `[pdf:p2 Eq. (2)–(4)]`：$I_x=Y_x V_{km}+I_{x_h}$，$Y_n^{\text{after}}=Y_n^{\text{before}}+M_a^t Y_x M_a$，$I_n^{\text{after}}=I_n^{\text{before}}-M_a^t I_{x_h}$。
- **无损线历史轮转（`tlmod.m`）** `[pdf:p4 Sec. 3.b]`：按插值权重 `Tinter` 取 `Tikhist(:,1:2)` 得 $i_{kh}$；更新 $i_k=v_k/Z_c-i_{kh}$、$i_{kh}^{\text{next}}=v_m/Z_c+i_m$ 后以 `Tikhist*Trotate+spconvert(...)` 移位存储。
- **耗时比定义** `[pdf:p6 Sec. 5]`：`eratio` 为 MatEMTP 总实耗时间与 EMTP 执行时间之比。

### 实验配置与核心量化表
基线为标准 EMTP（DCG-EPRI 与 IREQ UNIX 修改版 [11]），硬件与软件版本原文未报告 `[pdf:p6 Sec. 5]` `[pdf:p9 Closure]`。

| 算例与指标 | 配置与规模 | 与 EMTP 对比结论 | `eratio` 与量化值 | 证据定位 |
| --- | --- | --- | --- | --- |
| Case 1（含启动） | `test2iwh.m`：6 节点、8 RLC、60 Hz 源(56.34)、180 与 360 Hz 电流源(2.001 与 1.1，$t<0$ 接入)、2 开关(17 与 22 ms)，50 ms；EMTP 跑 8 s 并关 7.95 s 前存图 | 平移 7.95 s 叠加节点 4 电压波形不可区分 | $\cong 0.25$（MatEMTP 更快） | `[pdf:p4 Fig. 3]` `[pdf:p5 Fig. 6]` `[pdf:p6 Sec. 5]` `[pdf:p7 Appendix C]` |
| Case 1（去初始化） | 同上，测 $\Delta t=50\,\mu\text{s}$ 与 $10\,\mu\text{s}$ | MatEMTP CPU 时间几乎随步数线性增长 | 2.5（50 μs）；10（10 μs） | `[pdf:p6 Sec. 5]` |
| Case 1 CPU 占比 | Fig. 3 典型算例时间步循环 | 原文未报绝对秒数 | LU 与回代 <15%；右端项近 60%（一半约 30% 在 `msource.m`）；余为元件更新 | `[pdf:p6 Sec. 5]` |
| Case 2（`pi.m`） | 源自 [9]，三相 15 mile 230 kV，9 段两相 $\pi$ 节（54 维阵），护套每段接地，1 ms 合闸，0–20 ms；$\Delta t$ 未报 | 受端护套电压 S12A、S12B、S12C 完全一致 | $\cong 7$ | `[pdf:p5 Sec. 4.b, Fig. 7–8]` `[pdf:p6 Sec. 5]` `[pdf:p7 Appendix D]` |
| Case 3（三相线） | 源自 [10]，每相 500 段共 1500 段、1503 节点，EMTP 断电晕，a 相施冲击波；$\Delta t$ 未报 | 1–12.5 km 波形放大见微小 $\Delta t$ 延迟（EMTP-TACS 所致，作者称 MatEMTP 更准） | $\cong 6$ | `[pdf:p5 Sec. 4.c, Fig. 9]` `[pdf:p6 Sec. 5]` |
| Case 3（单相裁剪） | 删 b、c 相保留 500 段 | 稀疏矩阵致规模不敏感；波形未单列 | $\cong 5.7$ | `[pdf:p6 Sec. 5]` |
| 常规总体速度 | 排除多频初始化优势的常规算例 | 编译型 EMTP 速度优势 | 2.5:1（最佳）至 10:1（最差） | `[pdf:p6 Conclusions]` |
| SIMULINK 阈值 | 1.3c 版状态变量法仿真 | 讨论回复作者经验陈述，无测试表图 | 状态变量 >50 时显著变慢 | `[pdf:p9 Closure]` |

**原稿口径微差注记**：（1）`[pdf:p4 Fig. 3]` 节点 1 对地电容标 `0.8mF`（节点 2 为 `0.8µF`），而 `[pdf:p7 Appendix C]` 中 `RLCC=[0;0;8e-07; 8e-07;0;0;0;1e-06;]` 两处均为 $0.8\,\mu\text{F}$；（2）`[pdf:p4 Sec. 3.b]` 的 `rlcmod.m` 将 `RLCC` 置于分子项（`w*RLCL-RLCC/w` 与 `(Dt/2).*RLCC`），`[pdf:p7 Appendix C]` 则填法拉值，原文未列倒数转换；（3）`[pdf:p4 Fig. 3]` 示 $i_{S1}$ 接节点 1、$i_{S2}$ 接节点 2，`[pdf:p7 Appendix C]` 写 `Isineadj(1,2)=1; Isineadj(2,1)=1;`。

## 3. 视觉与证据地图（逐页回查索引）

| 源 PDF 页 | 章节与图表公式资产 | 展示内容摘要 | 建议直看场景 |
| --- | --- | --- | --- |
| `[pdf:p1]` | 题名、摘要、Sec. 1、脚注、Sec. 2 与 2.a（原刊 380） | 题名单位、96 WM 098-4 PWRD 日期、EMTP 痛点、MATLAB 引擎定位与定步长基础 | 核对真实题名（文本层 OCR 乱码） |
| `[pdf:p2]` | Sec. 2.b–2.c、Eq. (1)–(4)、Fig. 1、Sec. 3.a（原刊 381） | 增广稀疏 MNA 方程、矩阵维数定义、多相耦合元件图与装配公式 | 核查 Eq. (1) 原式（文本层缺失矩阵） |
| `[pdf:p3]` | Sec. 3.a 续、Fig. 2、模型选择器清单（原刊 382） | MATLAB 向量化规则、主架构图、`organizer` 序列及四组接口 M-file | 核对数据驱动软件架构与接口约定 |
| `[pdf:p4]` | Fig. 3、Sec. 3.b–3.c、Fig. 4–5（原刊 383） | Case 1 电路、`rlcmod.m` 与 `tlmod.m` 稀疏旋转代码、启动配置与 SIMULINK GUI | 核对 Fig. 3 电容标值微差、代码与 GUI |
| `[pdf:p5]` | Sec. 3.c 续、Sec. 4.a–4.c、Fig. 6–9（原刊 384） | Case 1 节点 4 波形、Case 2 电缆电路与护套波形、Case 3 冲击波传播波形 | 核对三算例波形、Fig. 7 参数与电晕说明 |
| `[pdf:p6]` | Sec. 5、Conclusions、Appendix A、Appendix B 上（原刊 385） | `eratio` 与 CPU 分解、MEX 设想、`steadylin.m`、`steady1.m` 与 `timeloop.m` 上半 | 核实定量口径与原图逻辑非 `~Sactive`、`~=` |
| `[pdf:p7]` | Appendix B 下、Appendix C–D、Ref. [1]–[10]（原刊 386） | `timeloop.m` 条件 LU 回代、`test2iwh.m` 清单、`pi.m` 54 维循环与文献 [1]–[10] | 核对 `reBuild` 逻辑、算例数据与微差 |
| `[pdf:p8]` | Ref. [10] 续及 [11]–[12]、Biographies（原刊 387） | EMTP UNIX 报告、MATLAB 外部接口文献及两位作者履历 | 核查作者背景与关键文献年代 |
| `[pdf:p9]` | Discussion 与 Closure（原刊 388） | Rajagopalan 等讨论 SIMULINK；作者澄清独立定位、对比状态变量法并报 50 变量阈值 | 核对作者对 SIMULINK 局限与定位的澄清 |
