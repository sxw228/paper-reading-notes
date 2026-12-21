# Hybrid Parallel-in-Time-and-Space Transient Stability Simulation of Large-Scale AC/DC Grids

**作者**：Tianshi Cheng, Ning Lin, Venkata Dinavahi
**出处**：IEEE Transactions on Power Systems, Vol. 37, No. 6, pp. 4709–4719
**年份**：2022
**DOI**：10.1109/tpwrs.2022.3153450
**Zotero key**：HR69NSK4

> **使用边界声明**：本卡仅索引论文事实与证据。课题对比与审稿判断另写研究线笔记，并回查源 PDF。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大型交直流混联电网需采用机电暂态稳定（TS）与电磁暂态（EMT）联合仿真以兼顾全网动态与变流器微秒级暂态，但现有异构加速主要依赖空间并行（PiS），而纯时间并行（PiT，如 Parareal）受收敛迭代数制约、并行效率普遍低于 20%–50%，难以充分榨干多核 CPU 与众核 GPU 算力 [pdf:p1–p2 Sec. I]、[pdf:p5 Sec. II-D]。
- **机电-电磁建模**：交流网 TS 侧采用 17 阶同步机模型（IEEE Std 1110-2019 Model 2.2 电磁绕组 4 阶 + 5 质量块扭振轴系 10 阶 + ST1A 励磁/AVR/PSS 3 阶），以隐式梯形法与分区迭代法求解 DAE [pdf:p2–p3 Sec. II-A, Fig. 1–3]。直流网 EMT 侧采用等效电路型 201 电平半桥 MMC 模型，在子模块与主电路间引入人工延迟以将各子模块解耦为独立 $2\times 2$ 矩阵（缓存逆导纳矩阵），配合最近电平调制（NLM）与排序均压，主电路经诺顿化简后由 KLU 稀疏求解 [pdf:p3–p4 Sec. II-B, Fig. 4]。
- **PiT+PiS 混合并行与 CPU-GPU 异步多流架构**：基于 Parareal 预测-校正框架将时间窗划分为 $N$ 个子区间，粗网格算子 $G$（大步长梯形法）与细网格算子 $F$（小步长梯形法）共用积分格式，由理论分析证明 $S_{\text{pit+pis}}(p_1,p_2)=S_{\text{pis}}(p_1)S_{\text{pit}}(p_2)$ 可突破单一 PiS 饱和或 PiT 效率上限 [pdf:p4–p6 Sec. II-C/D, Fig. 5–6]。为避免纯 GPU 动态并行锁死资源与控制流低效，作者在 CPU 端执行 Parareal 调度并基于 Thrust 向量库管理内存，将粗网格（`G stream`）与多个细网格（`F streams`）内核异步发射至 GPU 并发执行，状态校正 $U$ 嵌入循环以与细网格重叠，每轮仅同步 `G stream` 并在末尾执行一次 `cudaDeviceSynchronize()` [pdf:p6–p7 Sec. III-A, Fig. 7, Fig. 9]、[pdf:p10 Appendix B]。
- **CPU 异步 EMT 求解与统一内存接口**：CPU 多核（OpenMP）以系统级粒度并行运行 HVDC EMT 仿真，子系统间经 Bergeron 传输线模型（TLM）与 ZeroMQ `req/rep` 消息总线解耦交互 [pdf:p7 Sec. III-B, Fig. 7(b)/(d)]。TS 与 EMT 以窗口采样波形交换接口量（TS 视 EMT 为功率源 $P,Q$，EMT 视 TS 为瞬时三相电压源 $V\angle\theta$），数据存于 CUDA Unified Memory 并借助 `cudaMemPrefetchAsync` 异步预取；因 CPU 端 EMT 与 GPU 端 TS 异步并发，作者称 EMT 几乎不增加额外耗时 [pdf:p7–p8 Sec. III-C, Fig. 9(c)]。
- **验证范围与未报告边界**：精度验证仅在 Scale 1x（4 个 IEEE 118 节点网 + 1 个 4 端 CIGRÉ DCS2，共 472 TS 节点、216 台发电机、4 台 201 电平 MMC）完成——Case 1（Bus 23 200 ms、$1\,\Omega$ 短路）对标 DSATools/TSAT，正文称相对误差 $<1\%$（图注标 `<0.1%`）；Case 2（Net-1 600 MW 过载与 MTDC 功率支援）展示波形但未提供商业软件对标曲线 [pdf:p8–p9 Sec. IV-A, Fig. 10–12]。Scale 2x–12x 仅用于测速，未报告对应仿真总物理时长（仅 Appendix B 伪代码示 `len=10000`）与 CPU 串行绝对耗时，亦未报告单步最坏延迟或硬实时达标性；双 GPU 实现因仅将粗网格置于 GPU-1、细网格全置于 GPU-2，在 Scale 3x–12x 出现负载严重不均，加速比退化至 0.99x–1.10x [pdf:p9–p10 Sec. IV-B, Fig. 13–14]。

## 2. 关键公式、实验配置与核心量化表

### 关键公式与参数
- **Parareal 预测-校正与理论加速比**：$U_j^{(k)} = F(T_j, T_{j-1}, U_{j-1}^{(k-1)}) + G(T_j, T_{j-1}, U_{j-1}^{(k)}) - G(T_j, T_{j-1}, U_{j-1}^{(k-1)})$ [pdf:p5 Eq. (18)]；PiT 加速比 $S_{\text{pit}}(p)=1/((I+1)/m + I/p)$、并行效率 $E_{\text{pit}}(p)<1/I\le 50\%$（$I\ge 2$）；复合加速比 $S_{\text{pit+pis}}(p_1,p_2)=S_{\text{pis}}(p_1)S_{\text{pit}}(p_2)$ [pdf:p5 Eq. (19)–(22)]。
- **MMC 子模块解耦方程与 NLM**：单个 HBSM 求解 $2\times 2$ 矩阵方程 $[g_{\text{sw1}}+g_{\text{sw2}}, -g_{\text{sw1}}; -g_{\text{sw1}}, g_{\text{sw2}}][v_c(n), v_{\text{sm}}(n)]^T = [i_{\text{ceq}}(n), i_{\text{arm}}(n-1)]^T$，投入子模块数 $n_{\text{ins}}=\text{round}((n_{\text{sm}}v_{\text{ref}}+n_{\text{sm}})/2)$ [pdf:p4 Eq. (9)–(11)]。

### 实验平台与步长配置
- **软硬件环境**：Compute Canada Cedar 集群节点，双路 Intel Xeon Silver 4216（16 核，基频 2.1 GHz、睿频 3.2 GHz）、1 或 2 块 NVIDIA Tesla V100 GPU；CentOS 7.7、CUDA 11.0、GCC/G++ 9.3、OpenMP 4.5 [pdf:p10 Sec. IV-B, Appendix A]。
- **步长与窗口参数**：TS 细网格步长 $100\,\mu\text{s}$、粗网格步长 $10\,\text{ms}$，Parareal 子区间数 $p=10$（时间窗 $0.1\,\text{s}$），收敛容差 `tol=1e-4`、`maxit=10`；EMT 步长 $10\,\mu\text{s}$ [pdf:p5 Sec. II-D]、[pdf:p8 Sec. IV]、[pdf:p10 Appendix B]。

### 核心定量测速表（摘自 Fig. 13 与 Fig. 14 标注值）

| 系统规模（IEEE-118 数 / 201 电平 MMC 数） | 单 V100 PiT+PiS 耗时 (s) | 单 V100 PiS 耗时 (s) | PiT+PiS 相对串行加速比 | PiS 相对串行加速比 | 双 V100 PiT+PiS 耗时 (s) | 双 V100 相对单卡加速比 | 来源 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Scale 1x（4 / 4） | 5.0 | 5.1 | 5.7x | 5.6x | 4.07 | 1.24x | [pdf:p9 Fig. 13–14] |
| Scale 2x（8 / 8） | 9.6 | 10.1 | 9.1x | 8.6x | 5.09 | 1.89x | [pdf:p9 Fig. 13–14] |
| Scale 4x（16 / 16） | 12.5 | 20.3 | 28.9x | 17.8x | 11.49 | 1.09x | [pdf:p9 Fig. 13–14] |
| Scale 6x（24 / 24） | 17.8 | 30.5 | 55.1x | 32.2x | 17.30 | 1.03x | [pdf:p9 Fig. 13–14] |
| Scale 8x（32 / 32） | 21.6 | 46.6 | 96.6x | 44.8x | 19.54 | 1.10x | [pdf:p9 Fig. 13–14] |
| Scale 10x（40 / 40） | 26.5 | 54.9 | 141.9x | 68.5x | 24.10 | 1.10x | [pdf:p9 Fig. 13–14] |
| Scale 12x（48 / 192*） | 36.7 | 61.5 | 165.6x | 98.8x（正文 98.7x） | 36.66 | 1.00x | [pdf:p9 Fig. 13–14]、[pdf:p10 Sec. IV-B] |

注：摘要称 12x 含 48 个 IEEE-118 系统与 192 台 201 电平 MMC，按 Scale 1x=4 台 MMC 线性外推 12x 应为 48 台（原文摘要写 192、Fig. 10 网格按行×列扩展，引用时需以原文表述为准）[pdf:p1 Abstract]、[pdf:p8 Fig. 10]。在 12x 规模下，单卡 PiT+PiS 较 GPU PiS 快 1.67x [pdf:p10 Sec. IV-B]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 章节与核心元素定位 | 主要内容与何时值得回查 |
| :---: | :--- | :--- |
| [pdf:p1] | 摘要、Nomenclature、Sec. I 引言 | 论文身份、165x 加速声明与 TS-EMT 背景；核对术语缩写与发表信息时回查。 |
| [pdf:p2] | Sec. I 续、Sec. II-A、Fig. 1–2、Eq. (1)–(2) | PiT 文献综述、四点贡献、Model 2.2 同步机与 5 质量块扭振轴系图；查发电机建模时回查。 |
| [pdf:p3] | Fig. 3–4、Eq. (3)–(8)、Sec. II-B | ST1A 励磁方程、分区迭代流程图、MMC 桥臂等效与化简电路图；查 DAE 求解与 MMC 化简时回查。 |
| [pdf:p4] | Eq. (9)–(17)、Sec. II-B 续、Sec. II-C | HBSM $2\times 2$ 矩阵、NLM、KLU 求解与 Parareal 拟牛顿推导；核对公式与积分格式时回查。 |
| [pdf:p5] | Fig. 5、Eq. (18)–(22)、Sec. II-D | Parareal 四步流程图与 PiT/PiT+PiS 理论加速比及效率上界推导；查理论瓶颈分析必看。 |
| [pdf:p6] | Fig. 6–8、Eq. (23)、Sec. III/III-A | 理论加速曲线、TS-EMT 软件层级与 ZeroMQ 架构、Volta GPU 架构图；查软件栈设计必看。 |
| [pdf:p7] | Fig. 9、Sec. III-A/B/C | GPU 多流发射与双卡甘特图、CPU-GPU 统一内存异步交互图、OpenMP/TLM/ZeroMQ 细节；查调度机制必看。 |
| [pdf:p8] | Fig. 10–11、Sec. III-C 续、Sec. IV/IV-A | 合成交直流测试系统拓扑与扩展方式、Case 1 短路对标 TSAT 波形（含 Bus 23/24 极值标注）；查系统规模与精度必看。 |
| [pdf:p9] | Fig. 12–14、Sec. IV-A 续、Sec. IV-B | Case 2 过载与 MTDC 功率支援波形、单卡 PiT+PiS vs PiS（Scale 1x–12x）及双卡测速柱线图；查全部测速数值必看。 |
| [pdf:p10] | Sec. IV-B 续、Sec. V 结论、Appendix A–B | 双卡负载不均根因分析、硬件与软件环境、顶层 CPU-GPU 异步伪代码（含同步与预取原语）；查复现细节必看。 |
| [pdf:p11] | 文献 [1]–[34]、作者简介 | 参考文献与作者履历；追踪 Parareal 与 Dinavahi 组前置工作时回查。 |
