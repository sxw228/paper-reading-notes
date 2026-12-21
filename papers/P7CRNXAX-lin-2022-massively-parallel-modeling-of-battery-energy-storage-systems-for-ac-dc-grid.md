# Massively Parallel Modeling of Battery Energy Storage Systems for AC/DC Grid High-Performance Transient Simulation

**作者**：Ning Lin, Shiqi Cao, Venkata Dinavahi
**出处**：IEEE Transactions on Power Systems, Vol. 38, No. 3, pp. 2736–2747
**年份**：2023
**DOI**：10.1109/tpwrs.2022.3196286
**Zotero key**：P7CRNXAX

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大规模电网接入海量电池储能系统（BESS）后，纯机电暂态稳定（TS）仿真采用毫秒级步长且集总/简化变流器模型，无法捕捉微秒级电力电子暂态与单台装置实际控制行为；而纯商业电磁暂态（EMT）软件以串行计算为主，面对大规模网络与海量独立建模的 BESS 单元时计算量难以承受 [pdf:p1 Sec. I]。
- **器件级 BESS 向量化与可扩展并行 EMT 建模**：将锂离子、铅酸、镍镉三类电池的戴维南等效受控电压源 $V_{\text{Bat}}$ 及充放电动态按元素级向量化组织，指数区电压经拉普拉斯逆变换与后向欧拉离散化，并转为诺顿等效（$G_B, I_{\text{Beq}}$）以适配节点电压方程 [pdf:p2–p3 Sec. II-A]。针对 $N_p \times N_s$ 电池阵列提出可扩展模型，通过调节 $N_{p1}$ 与 $N_{sj}$ 在全微元建模与集总等效间切换；在大规模电网研究中采用集总电池阵列模型 [pdf:p3 Fig. 1, Sec. II-A]。
- **通用 TLL-状态空间变流器建模与解耦**：覆盖单级三相 VSC（Type 1）与双向 DC-DC 级联 VSC（Type 2）两类并网拓扑 [pdf:p3 Fig. 2(a)]。VSC 侧给出 11 节点含变压器诺顿方程，在已知 PCC 电压 $U_{4\text{--}6}$ 时可降维为 $5\times 5$ 矩阵直接求解 $U_{7\text{--}11}$；支持含 IGBT/反并联二极管非线性静态 $I\text{--}V$ 特性的器件级模型（需 Newton-Raphson 迭代）与二态开关模型（TSSM，免迭代）[pdf:p4 Fig. 3, Sec. II-B1]。对 Type 2 的高频双向 DC-DC 变流器采用占空比平均状态空间与梯形法离散化，并借助直流母线传输线连接（TLL）模型与 VSC 解耦，使两类 BESS 的 VSC 直流侧统一呈现诺顿等效，从而共用相同的 VSC 与控制内核 [pdf:p4–p5 Sec. II-B2]、[pdf:p7 Sec. IV-A]。
- **多速率 TS-EMT 联合仿真与异构 CPU-GPU 多流架构**：按同质性程度分配算力——同质性不足的 IEEE 118 节点交流网（6 阶同步机+3 阶励磁/PSS，TS 步长 5 ms）及 4 端 MMC-HVDC 直流网（含风电/光伏与平均值 MMC 模型）在 CPU 上串行求解；海量同质 BESS 器件级 EMT 模型（步长 20 μs）在 GPU 上以 CUDA C++ 模块化内核（Battery、DC-DC Conv/Ctrl、VSC/Ctrl）及 IGBT 设备函数并行执行 [pdf:p5–p7 Sec. III, Sec. IV]。GPU 侧进一步采用 3 条 CUDA 流（Stream 1: Battery；Stream 2: DC-DC Conv→Ctrl；Stream 3: VSC→Ctrl）异步流水并行，末尾流同步后与 CPU 交互 [pdf:p7 Fig. 7, Sec. IV-B]。
- **验证范围与未报告边界**：精度验证采用分步对标而非一体化全网商业对标——单台/多参数电池与 Type 1 BESS 功率阶跃对标 MATLAB/Simulink，交流主网及 5 组 BESS 过载恢复对标 DSATools/TSAT（将 EMT 输出按 TS 步长平均后注入）[pdf:p8–p10 Sec. V]。未报告量化误差统计值（如 RMSE/最大相对误差）、CPU 并行线程数配置（仅说明服务器含 20 核 Xeon）、PCIe 通信开销拆分及 GPU 显存/SM 占用率；所有算例为离线仿真（20 s 仿真耗时约 20 s–27 s），未声称硬实时运行 [pdf:p7–p8 Sec. IV-B]、[pdf:p11 Sec. VI]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与变量
- **向量化电池等效与诺顿转换**：$V_{\text{Bat}} = E_0 + E_{\text{pol}} + E_{\text{exp}} + S_{\text{ch}} \circ E_{\text{chg}} + (I - S_{\text{ch}}) \circ E_{\text{dsc}}$，$I_{\text{Beq}} = V_{\text{Bat}} \circ G_B$；铅酸与镍镉指数区电压离散更新 $E_{\text{exp}}(t) = (1 - |i(t)|B\Delta t)E_{\text{exp}}(t-\Delta t) + B|i(t)|S_{\text{ch}}A\Delta t$ [pdf:p2–p3 Eq. (1), (6), (9)–(10)]。
- **VSC 降维节点方程与 TLL-状态空间离散化**：已知 $U_{4\text{--}6}$ 时 $U_{7\text{--}11} = A_{22}^{-1}(J_2 - A_{21}U_{4\text{--}6})$（$A_{22} = Y_{5\times 5}$）[pdf:p4 Eq. (15)–(17)]；DC-DC 平均状态空间 $\dot{x}=Ax+Bu+E$（$x=[i_L,v_o]^T, u=[v_{\text{Bat}}, v_C^i]^T$）梯形离散化得 $x_n$，TLL 反射波更新 $v_C^r(t+\Delta t)=v_o(t)-v_C^i(t)$ [pdf:p5 Eq. (20)–(23)]。
- **交流网 TS 方程与电池内核线程数**：同步机 6 阶机械/磁链方程配 3 阶 AVR/PSS 经线性化求解，网络代数方程 $V(t)=Y_N^{-1}I(x(t))$ [pdf:p5–p6 Eq. (24)–(35)]；混合接入时电池内核总线程数 $N_{\text{bat}} = N_{\text{VSC}} - N_{\text{DC}}/N_{\text{pl}} + N_{\text{DC}}$ [pdf:p7 Eq. (41)]。

### 实验平台与测试系统配置
- **硬件与仿真步长**：20 核 Intel Xeon E5-2698 CPU、192 GB RAM、NVIDIA Tesla V100 GPU；BESS 变流器 EMT 步长 20 μs，交流主网 TS 步长 5 ms；表 I/II 测速对应 20 s 仿真时长 [pdf:p7 Sec. IV-B]。
- **测试网与工况**：3 分区 IEEE 118 节点交流网（同步机总出力 4.4 GW）经 4 端 MMC-HVDC 接入 800 MW 风电与光伏；在母线 56、63、43、33、83 部署 5 组共 500 台 2.0 MVA BESS [pdf:p5 Fig. 4]、[pdf:p9 Sec. V-B]。测得 AC/DC 主网本身 20 s 仿真仅需 1.5 s；全网 500 台 BESS 含主网总耗时约 20 s（全 Type 1）或 27 s（全 Type 2）[pdf:p8 Sec. IV-B]。

### 核心定量测速表（20 s 仿真时长，单位：s；SP 为多流 GPU 相对 CPU 加速比）

| 构型与规模 | Nonlinear IGBT $t_{\text{CPU}}$ | Nonlinear IGBT $t_{\text{GPU}}$ | Nonlinear IGBT $t_{\text{MS-GPU}}$ | Nonlinear IGBT SP | TSSM $t_{\text{CPU}}$ | TSSM $t_{\text{GPU}}$ | TSSM $t_{\text{MS-GPU}}$ | TSSM SP | 来源 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Type 1: 1 | 0.6 | 25 | 22 | 0.03 | 0.32 | 20 | 17 | 0.02 | [pdf:p8 Table I] |
| Type 1: 100 | 42 | 27 | 23 | 1.8 | 27 | 22 | 18 | 1.5 | [pdf:p8 Table I] |
| Type 1: 1K | 422 | 27 | 23 | 18 | 284 | 22 | 18 | 16 | [pdf:p8 Table I] |
| Type 1: 10K | 4230 | 34 | 30 | 141 | 2880 | 27 | 22 | 131 | [pdf:p8 Table I] |
| Type 1: 30K | 12800 | 69 | 60 | 213 | 9980 | 51 | 41 | 243 | [pdf:p8 Table I] |
| Type 1: 50K | 21200 | 108 | 93 | 228 | 14100 | 74 | 60 | 235 | [pdf:p8 Table I] |
| Type 2 (VSC:DC): 1:20 | 1.4 | 29 | 26 | 0.05 | 1.2 | 24 | 22 | 0.05 | [pdf:p8 Table II] |
| Type 2 (VSC:DC): 100:2K | 117 | 31 | 28 | 4.2 | 103 | 27 | 24 | 4.3 | [pdf:p8 Table II] |
| Type 2 (VSC:DC): 1K:20K | 1100 | 34 | 29 | 38 | 1000 | 29 | 25 | 40 | [pdf:p8 Table II] |
| Type 2 (VSC:DC): 5K:100K | 5400 | 68 | 64 | 84 | 4800 | 62 | 59 | 81 | [pdf:p8 Table II] |
| Type 2 (VSC:DC): 10K:200K | 18000 | 108 | 101 | 178 | 16300 | 103 | 100 | 163 | [pdf:p8 Table II] |

- **多流增益与失稳恢复现象**：多流模式相比默认单流 GPU 约带来额外 10% 加速 [pdf:p8 Sec. IV-B]。过载工况（Bus 59 突增 500 MW）下 5 组 BESS 依次投运可使频率稳定于 59.92 Hz，末组单机出力约 0.4 MW [pdf:p8–p9 Fig. 11]；风速 15–20 s 由 11 m/s 降至 6 m/s 时两逆变站各损失超 150 MW，3 组 BESS 介入可将频率恢复至 59.95 Hz 且 $\Delta V=0\text{ pu}$ [pdf:p10 Fig. 13]；Bus 33/30/23 并发故障引发解列风险时，3 组 BESS 可将频率限制在 $\pm 0.03\text{ Hz}$ 内、最大功角差约 $214^\circ$ [pdf:p10–p11 Fig. 14–15]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 主要内容与何时值得回查 |
| :---: | :--- | :--- |
| [pdf:p1] | 摘要、Sec. I 引言、页脚元数据 | 论文身份、TS 与 EMT 局限及 GPU 异构动机；核对发表日期与作者单位时回查。 |
| [pdf:p2] | Sec. I 续、Sec. II-A、Eq. (1)–(8) | 三类电池向量化公式、指数区电压离散化与 SOC 积分；核对电池方程符号时回查。 |
| [pdf:p3] | Fig. 1–2、Eq. (9)–(13)、Sec. II-B | 可扩展电池阵列诺顿等效、Type 1/2 拓扑与 d-q 控制框图；查控制与阵列缩并公式时回查。 |
| [pdf:p4] | Fig. 3、Eq. (14)–(18)、Sec. II-B1/B2 | 通用 TLL-状态空间电路与 IGBT/二极管非线性等效、VSC 节点方程降维；核对矩阵分块时回查。 |
| [pdf:p5] | Fig. 4、Eq. (19)–(28)、Sec. III/III-A | DC-DC 梯形离散化与 TLL 反射公式、IEEE 118 节点+4 端 DC+BESS 拓扑图、TS 方程；查系统接线时回查。 |
| [pdf:p6] | Fig. 5、Eq. (29)–(40)、Sec. III-B、Sec. IV-A | 同步机磁链/AVR/PSS 方程、MMC 平均值电路与调制/PCC 电流公式；查 HVDC 模型时回查。 |
| [pdf:p7] | Fig. 6–7、Eq. (41)、Sec. IV-A/B | CUDA 内核模块化信号流、主机/设备内存映射、多速率多流 CPU-GPU 流程图与硬件配置；查并行调度必看。 |
| [pdf:p8] | Table I–II、Fig. 8、Sec. IV-B、Sec. V/V-A | Type 1/2 全规模 CPU/GPU/MS-GPU 耗时与加速比完整数据、阵列规模测速柱图；核对加速比必看。 |
| [pdf:p9] | Fig. 9–11、Sec. V-B | 铅酸电池 1350 Ah 充放电与 1 MW 阶跃对标 Simulink、单点注入对标 TSAT、5 组过载恢复波形；查精度对标时回查。 |
| [pdf:p10] | Fig. 12–14、Sec. V-B 续 | 过载工况 TSAT 验证、风电出力骤降 3 组 BESS 恢复波形、并发故障解列前后频率/功角/电压对比；查工况细节时回查。 |
| [pdf:p11] | Fig. 15、Sec. VI 结论、文献 [1]–[15] | 解列工况下 BESS 与直流网变流器暂态波形、全文结论；查解列暂态有功/无功数值时回查。 |
| [pdf:p12] | 文献 [16]–[29]、作者简介 | 参考文献完整列表（含 Dinavahi 组前期 GPU/MTDC 工作）与作者履历；追踪引文时回查。 |
