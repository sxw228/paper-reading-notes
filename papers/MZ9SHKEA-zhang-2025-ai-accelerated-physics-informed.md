# AI-accelerated physics-informed transient real-time digital-twin of SMR-based multi-domain submarine power distribution

**作者**：Songyang Zhang, Weiran Chen, Yuzhong Zhang, Venkata Dinavahi
**出处**：Energy, Vol. 338, 138753
**年份**：2025
**DOI**：10.1016/j.energy.2025.138753
**Zotero key**：MZ9SHKEA
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **目标与系统**：面向小型模块化反应堆（SMR，20–300 MWe）核潜艇多物理场配电系统的实时数字孪生（RTDT），缓解数值积分（FE、RK4、IRK、TZR）在非线性多域耦合下的高延迟与调参开销 [pdf:p1–p2]。系统含核电侧（中子动力学、热工水力、稳压器压温、高低压汽轮机与 PI 调速）及配电侧（MVDC、IDCDC、LVDC、ESS、直流负载与代表电域的推进 PMSM）[pdf:p4–p6 Fig. 3–4]。
- **PIML 机制与物理约束**：PIFNN 与 PIRNN 逼近方程右端导数 du/dt 嵌入时间步进（区别于拟合连续解的常规 PINN）；另提出预求解连续时间 PSCT-PIFNN 拟合无外激励轨迹 [pdf:p3–p4 Fig. 1]。相比传统 14 维状态空间加非线性项嵌套两步 TZR [pdf:p6–p7 Fig. 5, Table 2]，PIML 保留中子动力学与 PI 控制解析方程，以单隐层 ReLU PIFNN 替代 3 个弱时序热压子系统，以对应两步 TZR 的 2 步 PIRNN 替代强非线性汽轮机 [pdf:p3–p4 Fig. 2]、[pdf:p6–p8 Fig. 6]。软约束将两步 RNN 增量与 Eq. (24)–(26) 显式增量的 6 项残差 MSE 和（ΣL_interior）同数据损失（L_prediction）联合训练；硬约束以确定性梯形平均重构下拍状态 [pdf:p3 Eq. (12)]、[pdf:p8 Fig. 7]。硬件以两周期 ReLU 避免占 BRAM，浮点流水线化，32 位定点（Q10.22）PIRNN 采用因子 10 循环展开 [pdf:p8–p10]。
- **验证边界、原文差异与未报告项**：
  - 在训练内基准（IC1）与训练外初值加大负荷阶跃（IC2）下对照 MATLAB 及 PSCAD/EMTDC 仿真 [pdf:p6]、[pdf:p10–p13]。
  - **原文差异**：Table 5 中 PIML SMR 延迟印 122 cycles，正文 Sec. 6.2 与 Sec. 7 写 112 cycles（1.12 μs，降约 60%）[pdf:p10 Table 5]、[pdf:p11–p12]；Table 4 六模块和 217 cycles 而总行印 312 cycles（3.12 μs），差值未单列 [pdf:p10 Table 4]；压力 Ps 正文与 Fig. 13 均标 MW（17.8–18.6 MW）[pdf:p11–p12 Fig. 13]；PMSM 正文称峰值 PAE <5%，但 Fig. 15(c)(d) 转矩与转速 PAE 标尺达 0–50%（2.5 s 峰约 40%）与 0–10%（3.6 s 峰约 6%）[pdf:p12–p13 Fig. 15]。
  - **未报告项**：Eq. (13)–(33) 物理参数表；PMSM 及 MVDC、IDCDC、ESS 变换网络维度与 FPGA 资源；示波器实测波形及物理控制器闭环 HIL（Sec. 7 留待后续）[pdf:p9 Fig. 10]、[pdf:p12]；Vivado HLS 版本、训练算力耗时与 PSCT-PIFNN 实测。

## 2. 关键公式、实验配置与核心量化表

- **方程与指标**：基线含 FE、RK4、IRK、TZR（Eq. 1–11）[pdf:p2–p3]；PIRNN 更新 X(t+Δt)=X(t)+(ΔX_t^NN+ΔX_{t+Δt}^NN)/2 [pdf:p3 Eq. (12)]。SMR 含 6 组缓发中子与温度反馈（Eq. 13–15）、热工压温（Eq. 16–23）、汽轮机与饱和 PI（Eq. 24–29）[pdf:p5–p6]；PMSM 含 d,q 轴短路绕组磁链电压、转矩与运动方程（Eq. 30–33）[pdf:p6]；指标为 MPAE、MSE、PAE（Eq. 34–36）[pdf:p9]。
- **网络、训练与平台**：单隐层 ReLU（由 Fig. 6 补提）：燃料冷却剂 5-10-3（Wh 10×5, Wo 3×10）、热管段入口 4-8-2（Wh 8×4, Wo 2×8）、压温 5-10-3（Wh 10×5, Wo 3×10）、汽轮机 PIRNN 序列长 2 且 5-10-3（Wx 10×5, Wh 10×10, Wo 3×10）[pdf:p7–p8 Fig. 6]。数据含 20,000–50,000 随机采样（加小高斯扰动）与 20:1 降采样仿真 25,000–50,000 点（70% 训练与 30% 测试，Z-score 与 min-max 归一化），Adam（lr=0.001，100 epochs，MSE≈10^-4，PIRNN 示例测试 MPAE <0.1%）[pdf:p8 Fig. 8]。平台：Xilinx VCU118（XCVU9P：4,320 K BRAM、6,840 DSP、2,364,480 FF、1,182,240 LUT，100 MHz，Vivado HLS，零 BRAM 占用）+ TI DAC（SMA 线）+ Tektronix DPO 7054 示波器 [pdf:p9–p10 Fig. 10]。SMR 步长 100 μs（MATLAB 串行时间比 10:1），电系统步长 2 μs [pdf:p11]。Table 6：IC1 于 0.5、1.51、2.52、3.53、4.54 s 切 Pref 至 0.9、0.7、0.8、0.9、1 p.u.；IC2 于 0.5、2、3.5 s 切至 0.1、1.9、0.7 p.u. [pdf:p10 Table 6]。

**表 2-1：XCVU9P（100 MHz）资源与延迟对比（Table 4–5、Sec. 5.3 与 6.2）** [pdf:p9–p11 Table 4–5]

| 配置 | 精度与优化 | DSP | FF | LUT | 周期 | 注记 |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| Neutron kinetics (T4) | TZR | 136 | 20,553 | 14,418 | 122 | PIML 保留 |
| 其余 5 模块和 (T4) | TZR | 71 | 5,577 | 5,831 | 14–26 | DSP: 13,7,18,28,5 |
| **Conventional SMR (T4)** | 传统并行 | **207** | **26,130** | **20,249** | **312** | 3.12 μs（1:32） |
| PIFNN-NoOpt / Opt-double | float / double | 50 / 70 | 6,062 / 6,086 | 4,469 / 5,555 | 96 / 52 | double 基准 |
| PIFNN-Opt (T5) | float / 定点 | 25 / 30 | 3,085 / 1,217 | 2,244 / 1,818 | 52 / 24 | float <0.05%；定点 <0.1% |
| PIRNN-NoOpt / Opt-double | float / double | 77 / 115 | 8,859 / 9,870 | 7,266 / 13,800 | 296 / 141 | double 基准 |
| PIRNN-Opt (T5) | float / 定点展开 | 42 / 164 | 4,847 / 6,450 | 6,762 / 13,124 | 112 / 22 | 定点 <0.1% |
| **PIML SMR (T5)** | 整套 PIML | **258** | **35,122** | **28,835** | **122** | 正文写 112（1.12 μs，1:90） |

- **各域精度（总体 MPAE <1%）**：燃料冷却剂（IC1 PAE 10^-5%–10^-4%，IC2 10^-2%，Tf 825→811 °C）[pdf:p10–p11 Fig. 11]；热管段入口（约 10^-5%，THL 313.5→308.5 °C）[pdf:p11 Fig. 12]；混温压力（IC1 10^-3%，IC2 10^-1%，Ps <17.9 MW）[pdf:p11–p12 Fig. 13]；汽轮机（IC2 2.5 s 处 PHP 2.4→10.8 MW、PLP 0→2.6 MW，尖峰后收敛）[pdf:p11–p12 Fig. 14]；PMSM（电流 ±0.40 kA 吻合 FE，PAE 见 Sec. 1）[pdf:p12–p13 Fig. 15]。

## 3. 视觉与证据地图（逐页回查索引）

| PDF 物理页 | 资产编号 | 建议直看原页图场景 |
| :--- | :--- | :--- |
| [pdf:p1–p3] | 题录、贡献、Eq. (1)–(12) | 核对作者、DOI、SMR 背景、数值基线与 PIFNN、PIRNN 定义 |
| [pdf:p4] | Fig. 1–2、Table 1 | 必看：PIFNN 与 PSCT 框图、TZR vs PIRNN、8 方法对比表 |
| [pdf:p5] | Fig. 3–4、Eq. (13)–(23) | 必看：潜艇热机剖面、MVDC 与 PMSM 拓扑及核热压方程 |
| [pdf:p6] | Eq. (24)–(33) | 核对汽轮机、PI 调速与 PSCAD/EMTDC PMSM 方程 |
| [pdf:p7] | Fig. 5–6、Table 2 | 必看：14 维状态空间、PIML 架构与文本缺失的矩阵维度 |
| [pdf:p8] | Table 3、Fig. 7–8 | 必看：复杂度表、PIRNN 6 项软约束与硬重构图、MSE 曲线 |
| [pdf:p9] | Fig. 9–10、Eq. (34)–(36) | 必看：样本量 3D 曲面、VCU118 + TI DAC + DPO 7054 实拍 |
| [pdf:p10] | Table 4–6、Fig. 11 | 必看：XCVU9P 资源延迟表、IC1 与 IC2 参数表、热工波形 |
| [pdf:p11] | Fig. 12 | 核对 10:1、1:32、1:90 加速比与热管段入口波形 |
| [pdf:p12] | Fig. 13–14、Sec. 7 | 必看：Ps MW 标注、IC2 汽轮机 PAE 尖峰与局限声明 |
| [pdf:p13–p14] | Fig. 15、文献 [1]–[40] | 必看：PMSM 电流放大与 PAE 标尺；追溯先导 [16, 20–23] 与堆文献 [37–39] |
