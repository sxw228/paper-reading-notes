# Physics-Embedded Neural ODEs for Sim-to-Real Edge Digital Twins of Hybrid Power Electronics Systems

**作者**：Jialin Zheng, Haoyu Wang, Yangbin Zeng, Di Mou, Xin Zhang, Hong Li, Sergio Vazquez, and Leopoldo G. Franquelo
**出处**：IEEE Transactions on Industrial Electronics (Early Access)
**年份**：2026
**DOI**：10.1109/TIE.2025.3645414
**Zotero key**：NVRUXU44
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：12 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：面向边缘数字孪生（EDT）上的电力电子系统（PES）Sim-to-Real 建模，针对三层瓶颈 [pdf:p1–p2 Sec. I]：① 架构层：高频开关产生连续 ODE 与离散跳变混合动态，纯物理模型因寄生/死区/老化失真，单模态黑盒网存在跨模态梯度干扰 [pdf:p1–p3 Sec. I–II]；② 方法层：RNN/LSTM 受固定步长制约，PINN 仅损失软约束，PRNN 两阶段难协同 [pdf:p2 Sec. I]、[pdf:p10 Table V]；③ 硬件层：云端浮点网难满足 FPGA/Zynq 微秒级推理约束 [pdf:p2 Sec. I]。
- **方法机制**：
  1. **事件自动机（EA）**：以状态 x、模态 z、事件 g(t_k,x)=0 与转移 Δ 建模混合动态，跳变瞬间状态连续 [pdf:p3 Sec. II-A, Fig. 2]。训练时对控制信号 one-hot 编码聚类轨迹；推理时按 PWM 载波与参考交点预测最早事件，驱动变步长或事件驱动求解器按 [t_k, t_{k+1}) 积分 [pdf:p3–p4 Sec. II-B, Fig. 3]。
  2. **物理嵌入神经动力学（PENODE）**：单模态拆为线性物理项 f_phy=Ax+Bu（θ_phy 如 L,C,R）与 MLP 残差 f_NN，零填充兼容白/灰/黑盒 [pdf:p4–p6 Sec. III, Fig. 4–5]。前向以仿真值初始化 θ_phy、He 隐层与高斯(0, 0.01)输出层并经 RK45 积分；反向对小波去噪实测建 MSE 损失，经伴随法或自动微分加 Adam 联合更新 Θ={θ_phy,θ_NN} [pdf:p5 Sec. III-C, Fig. 5]。
  3. **云—边部署**：云端 PyTorch 按 Alg. 1 做对齐去噪、开关聚类、物理预训练、贝叶斯搜索、联合训练与迭代细化 [pdf:p6 Sec. IV-A–B, Alg. 1]。部署用 Brevitas 剪枝量化：正文写矩阵 A,B 由 FP64 映射 32 位定点，残差网激活/权重 INT8，输出 FP16（Fig. 7 顶框标物理矩阵 DP64→INT16）[pdf:p6–p7 Sec. IV-C, Fig. 7]。经 HLS4ML 与 Vivado HLS 综合 IP 核，以 P 路并行 MVM、多阈值 MVTU 及 LUT 自动机推理 [pdf:p7 Sec. IV-C, Fig. 7]。
- **验证边界与未报告项**：实测 600 W 两级 DC–DC（25 kHz DAB + 4×200 kHz Buck，TMS320F28069 控制），云端 i7-12700 + GTX 4070 Super，边缘 XCZU5EV；覆盖三重移相 DAB 效率、白/灰/黑盒迁移及 PI/MPC 闭环 [pdf:p6 Sec. IV-A]、[pdf:p7–p11 Sec. V]。前提为调制规则已知、物理先验局部线性及云端离线训练；复杂拓扑、模块化、在线老化自适应与故障预测属未来工作 [pdf:p3–p5 Sec. II–III]、[pdf:p12 Sec. VI]。**未报告**：FPGA 主频（MHz）、稀疏率、定点小数位宽、EDS 8 步划分与单步延迟、ADC 采样率、Table IV `A-` 公式、Table III `G1/G2`、Fig. 12 `EAS/NSS` 及训练小时数 [pdf:p6–p11 Sec. IV–V]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：混合系统 x∈R^{n_x}, z∈{1..Z}，dx/dt=F_z，g(t_k,x)=0，z_{k+1}=Δ [pdf:p3 Eq. (1)–(5)]；锯齿波 c(t)=2A_c·mod(t/T_c,1)-A_c、g=c-r=0、t_{k+1}=t_k+min τ^k_{z→z'} [pdf:p3 Eq. (6)–(8)]；线性物理 dx/dt=Ax+Bu 与 NODE 积分 [pdf:p4 Eq. (10)–(13)]；dx/dt=f_phy(x,u,θ_phy)+f_NN(x,θ_NN)、零填充扩展及 A=F_A, B=F_B [pdf:p5 Eq. (14)–(18)]；MSE 损失 L、伴随 da_x/dt=-a_x^T(∂f_phy/∂x+∂f_NN/∂x)、梯度 ∂L/∂θ 与 Adam 更新 [pdf:p5 Eq. (19)–(22)]。
- **硬件与超参**：变换器 [pdf:p6 Fig. 6, Table I]：V_in,1=16–50 V（图标 28 V、变比 2:1、母线 16 V），V_out=5 V；输入 600 W、单口 150 W；DAB 25 kHz / L_lk=2 μH / C_d=1.76 mF；4×Buck 200 kHz / L_b=10 μH / C_o1=94 μF。数据与超参 [pdf:p7–p8 Table II–III]：1200 轨迹（12 电压 12–24 V × 20 负载斜坡 10%–110%–10% × 5 扰动），70/20/10% 划分（840/240/120），每比例 10 试；域内 V_in∈[10,40] V, V_out,1=16 V；域外 V_in∈[40,50] V, V_out,1=24 V。Adam、ReLU、He [-0.05,0.05]、1500 iter、100 epochs（patience 15；EA 50 epochs）；贝叶斯空间 LR (10^-5,10^-2)、Batch {16,256}、1–4 层、16–256 神经元（Sim2Real 限 64）、正则 (10^-6,10^-3)。
- **EA 效率**（50% 数据，DAB 黑盒）[pdf:p8 Fig. 8]：PENODE 提前约 40 epochs 达同等损失；Fig. 8(f) 神经元降幅：RNN ↓30%、LSTM ↓33%、NODE ↓75%（正文称 over 75%）。
- **Sim2Real 消融**（Table IV，白盒/灰盒）[pdf:p9]：

|模型|f_phy|f_NN|A-MSE|A-MAPE%|A-MAE|A-RMSE|R²|
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|A: Physics|✓|—|1.60/7.20|1.90/8.45|3.10/9.87|2.42/11.70|0.9300/0.6800|
|B: LSTM|—|✓|2.80/3.10|4.10/4.50|4.50/4.90|5.30/5.60|0.8100/0.7800|
|C: NODE|—|✓|2.20/2.50|3.50/3.80|4.00/4.30|4.70/5.00|0.8400/0.8200|
|D: PRNN|✓|✓|0.45/0.64|0.54/1.52|0.84/2.28|0.75/1.99|0.9500/0.9088|
|**E: PENODE**|✓|✓|**0.02/0.12**|**0.13/0.64**|**0.14/0.73**|**0.17/0.51**|**0.9900/0.9700**|

- **FPGA 性能与资源**（Table VI，XCZU5EV：256K LUTs/1248 DSPs/26.6 Mb BRAM，单周期延时）[pdf:p10–p11]：

|方法|求解器|步长|延时|DSP48%|BRAM%|LUT%|
|---|---|---|:-:|:-:|:-:|:-:|
|PRNN|N/A|Fixed(200ns)|43.6 μs|31.7|17.0|25.4|
|PINN|N/A|Fixed(200ns)|59.4 μs|59.1|31.6|47.3|
|PENODE-ODE1|Euler|Fixed(200ns)|32.7 μs|21.1|11.3|16.9|
|**PENODE-EDS**|**EDS**|**Var(8 steps)**|**12.6 μs**|**19.2**|**7.86**|**6.79**|

- PENODE-ODE1 省 2.8× DSP，PENODE-EDS 延时提速 4.7×（均比 PINN）[pdf:p10 Sec. V-D]。实机 I_BUCK 15→30 A 阶跃（200 μs/div）[pdf:p10–p11 Fig. 13]：PI 跟踪 7 cycles；MPC+Sim2Sim 3 cycles 伴超调（`3 cycles with overlap`）；MPC+Sim2Real 1 cycle 无超调（`1 cycles without overlap`）。

## 3. 视觉与证据地图（逐页回查索引）

|页|资产|核心内容|建议直看场景|
|:-:|---|---|---|
|[pdf:p1]|题名、作者、Abstract、Sec. I|元数据、DOI、动机|核署名与版权年份|
|[pdf:p2]|Sec. I–II|三层瓶颈与贡献|查既有方法定位|
|[pdf:p3]|Sec. II-A–B、Fig. 1–2、Eq. (1)–(8)|双模态与事件公式|核拓扑与模块符号|
|[pdf:p4]|Sec. II–III、Fig. 3–4、Eq. (9)–(13)|EA 链路与 NODE|查 Fig. 3 载波预测|
|[pdf:p5]|Sec. III、Fig. 5、Eq. (14)–(22)|PENODE 与伴随法|核 Fig. 5 与 Eq. (16)|
|[pdf:p6]|Sec. IV、Fig. 6、Table I、Alg. 1|硬件平台、参数、伪代码|查 Fig. 6 变比接线|
|[pdf:p7]|Sec. IV–V、Fig. 7、Table II|部署流、MVM/MVTU|核 Fig. 7(INT16)差异|
|[pdf:p8]|Sec. V、Table III、Fig. 8|场景表、EA 波形降幅|查开关波形与降幅|
|[pdf:p9]|Sec. V、Fig. 9–11、Table IV|白/灰/黑盒与消融|看 Fig. 9 残差幅值|
|[pdf:p10]|Sec. V、Table V、Fig. 12|机制表与多求解器|查 Fig. 12 误差耗时|
|[pdf:p11]|Sec. V、Table VI–VII、Fig. 13|FPGA/SOTA 表与实测|看 Fig. 13 示波器|
|[pdf:p12]|Sec. V–VI、Refs [1]–[32]|结论、未来与引文|追 [15]–[17] 与 [29]|
