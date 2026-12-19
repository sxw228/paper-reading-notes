# Hardware-in-the-Loop Real-Time Transient Emulation of Large-Scale Renewable Energy Installations Based on Hybrid Machine Learning Modeling

**作者**：Ruogu Chen, Tianshi Cheng, Ning Lin, Tian Liang, and Venkata Dinavahi
**出处**：IEEE Journal of Emerging and Selected Topics in Industrial Electronics, Vol. 6, No. 2, pp. 468–478
**年份**：2025
**DOI**：10.1109/JESTIE.2024.3434364
**Zotero key**：WKJURDUK
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：大规模并网 IBRs（DFIG 风场、PV、BESS）具强非线性 EMT 特性且各机组环境输入不均，传统非线性方程迭代随规模扩大受算力瓶颈制约，难以在单 FPGA 支撑大电网实时仿真 [pdf:p1–p2 Sec. I]。
- **方法机制**：
  1. **混合 ANN 选型**：按时间依赖强弱分工——DFIG（6 台并联/组）与 Li-ion 电池（3×4 阵列）用 GRU，PV（4×4 面板）用 MLP；训练真值来自经 PSCAD/EMTDC 校核的 Simulink 与 C++ 传统模型 [pdf:p2–p6 Sec. I–II, Fig. 3]。
  2. **内部状态递推**：不可直测内部量（DFIG 的 Tm,ωr,P,Q；电池的 Ii,SOC）作递推特征同时置于输入输出端，每 50 μs 自反馈迭代 [pdf:p4–p5 Sec. II-B3–B4, Fig. 3]。
  3. **量化与 HLS 实现**：PyTorch float32 量化为 int8（`ap_int<8>`），GRU 动态量化、MLP 静态量化 [pdf:p7–p8 Sec. III-C1–C2]；转 Vitis HLS C++ 后，以 0.001 步长 LUT 替 sigmoid（[-10,10]）与 tanh（[-6,6]），循环全流水线 [pdf:p8 Sec. III-C2]。
  4. **EMT–TS 缓冲同步**：IEEE 118-bus 交流主网 5 ms TS 步长、ML IBR 50 μs EMT 步长（100:1）；10 ns 全局时钟控缓冲，主网算 1 步（30 μs）期间各 ML 算 100 步，等效延迟由风场定（100×15 μs = 1500 μs），整机 FTRT = 3.33；交换间隙母线输入恒定 [pdf:p2 Sec. I]；[pdf:p6–p8 Sec. III-A–D, Fig. 10]。
- **验证边界、未报告项与口径注记**：
  - **已验证工况**：离线含训练集外 80/200 ms 故障、风速阶跃、5–30 °C 电池与随机辐照 PV [pdf:p5–p6 Fig. 5–7]；FPGA 闭环仅示 Scenario 1（3 组风速阶跃）与 Scenario 2（PV S1/S16 遮阴）[pdf:p8–p9 Sec. IV-A–B]。
  - **局限与未报告项**：作者披露离群输入误差增大（遮阴 4%）且有误差累积风险，拟混入传统模型超阈值纠偏 [pdf:p9–p10 Sec. IV-B, V]。实拍含 VCU118–FMC DAC–示波器 [pdf:p7 Fig. 8(c)]，但未接外部实体控制器且无示波器屏显图 [pdf:p9 Fig. 11–12]；未报告总样本量、BESS 数据集与闭环波形、118-bus TS 方程、最高主频及 100:1 零阶保持误差 [pdf:p4–p9]。
  - **图表口径注记**：① Fig. 1(c) 标 Rsh、正文写 Rp [pdf:p3]；② Fig. 6(b) 图注写 charging、正文写 discharging 且曲线 SOC 100→0、电压 ~12→8 V [pdf:p5]；③ Fig. 7(b) PV MLP 图例标 `GRU` [pdf:p6]；④ Table I 报 Battery 10 μs（DSP 1.3%、FF 0.42%）与 PV 6 μs（DSP 2%、FF 0.37%）[pdf:p6]，而 Fig. 10 标 PV 1000 与 Battery 600 cycles [pdf:p8]，Fig. 13(b) Battery ML 标 2.0% 与 0.37%、Fig. 13(c) PV ML 标 1.3% 与 0.42%（纵轴至 7.0% 却标 38.64% 传统柱）[pdf:p10]；⑤ Fig. 9(a) 量化单 DFIG 标 DSP 0.17%、FF 0.36%，异于 Table I 的 1.3%、0.42% [pdf:p6–p7]。

## 2. 关键公式、实验配置与核心量化表

- **公式**：电池 V_Bat=E0+Epol+Eexp+Sc·Echg+(1−Sc)·Edsc，I_B,eq=V_Bat◦G_B [pdf:p3 Eq. (1)–(2)]；PV I_ph=(S_irr/S_irr*)I_ph*[1+αT(TK−TK*)] [pdf:p3 Eq. (3)]；GRU zt,rt=σ(Wih·xt+bih+Whh·h_{t-1}+bhh)、nt=tanh(·)、ht=(1−zt)◦nt+zt◦h_{t-1} [pdf:p3 Eq. (4)–(7)]；MLP zj=σ(Σwji·xi+bj)、yk=σ(Σvkj·zj+ck) [pdf:p4 Eq. (8)]；MSELoss=(1/n)Σ(ŷi−yi)² [pdf:p5 Eq. (9)]；量化 Q(x)=round(x/Δ)+Z [pdf:p7 Eq. (10)–(11)]。

### 模型与平台配置

| 对象 | 网络与特征（递推） | 训练与超参 | 微网与硬件 |
|---|---|---|---|
| DFIG（GRU）[pdf:p4–p6] | 1 层 h=30,seq=5；入 Vw,Tm,ωr,Vabc,P,Q；出 Iabc+递推 Tm,ωr,P,Q（6 台，9 MW） | Simulink；Vw~N(10,3²)；5% 含 100 ms、0.01 Ω 故障；ReLU, drop 0.2, Adam, lr 1e-3, bs 1000, 1000 ep | 30 组=180 台（270 MW）,50 μs |
| 电池（GRU）[pdf:p4–p6] | 1 层 h=20,seq=3；入 dQ/dT,dE/dT,Ta,Vt,Ii,SOC；出 Iout+递推 Ii,SOC（3×4） | 同 DFIG（样本量未单列）；100 ep MSE≈0.00078% | 1 组缩放 50 MW,50 μs |
| PV（MLP）[pdf:p4–p6] | 4×64 隐层；入 16 路 Irr 与 Vt；出 Iout（4×4，3.125 kW） | C++；Irr~N(1000,300²)；lr 1e-5→5e-6（~1600 ep） | 20 组（4 串×5 并）=320 板（62.5 kW）,50 μs |
| 平台 [pdf:p6–p8] | 微网经 25/138 kV 接 118-bus Bus 25（TS 5 ms） | PyTorch→int8→Vitis HLS；LUT 0.001；全流水 | VCU118（XCVU9P,10 ns）：BRAM 4320,DSP 6840,FF 2.36M,LUT 1.18M |

### 核心量化结果（Table I、精度与扩展性）

| 模块 / 评测项 | BRAM | DSP | FF | LUT | 延迟 / 误差 | FTRT / 对照 |
|---|---|---|---|---|---|---|
| 单模块 Wind、Battery、PV [pdf:p6 Table I] | — | 1.3%、1.3%、2% | 0.42%、0.42%、0.37% | 0.9%、0.9%、0.9% | 15、10、6 μs | FTRT 3.33、5、8.33 |
| 整机 Wind(30)、BESS、Solar(20) [pdf:p6 Table I] | — | 40%、1.3%、40% | 12.6%、0.42%、7.4% | 27%、0.9%、18% | 15、10、6 μs | 100 步 1500、1000、600 μs |
| 整机 IEEE 118 System [pdf:p6 Table I] | — | 12% | 4% | 15.4% | 30 μs | FTRT 166.67（5 ms） |
| **整机 Total** [pdf:p6 Table I]；[pdf:p8] | — | **93.3%** | **24.42%** | **61.3%** | 等效 **1500 μs** | **FTRT = 3.33** |
| 传统单模块 DFIG、电池、PV [pdf:p10 Fig. 13] | —、—、23.6% | 7.3%、10.53%、30.0% | 2.0%、1.9%、18.72% | 6.0%、6.77%、38.64% | VCU118 | 显著高于 ML |
| 误差 [pdf:p5 Fig. 4, 6]；[pdf:p7 Fig. 9]；[pdf:p9] | — | — | — | — | 量化 <0.01%；S1 <1%；S2 0.2%、4% | DFIG MSE 0.02%；电池 0.00078% |
| DFIG 扩展(1,10,10²,10³,10⁴)[pdf:p10 Fig. 13(d)] | — | — | — | — | ML: 15、18.3、23.1、40、55.7 μs | Trad.: 45.7、462.5、4464、46321、456400 μs（**>8193×**） |

## 3. 视觉与证据地图（逐页回查索引）

| PDF 页 | 定位与内容 | 回查场景 |
|---|---|---|
| [pdf:p1 Title–Sec. I] | 首页、作者、DOI、摘要、Nomenclature、Sec. I 开头 | 核作者、资助与缩写 |
| [pdf:p2 Sec. I–II-A2] | Sec. I 贡献（FTRT 3.33）、Sec. II-A1–A2 传统 DFIG/电池 | 核定位与文献综述 |
| [pdf:p3 Fig. 1–2, Eq. (1)–(7)] | 传统 IBR 电路与 Norton 等效（Rsh/Rp）、GRU 结构与公式 | 核基准电路与门控方程 |
| [pdf:p4 Fig. 3, Eq. (8)] | 三类 ANN 与阵列拓扑、递推框、MLP 公式、DFIG 数据集 | 核特征维度与聚合粒度 |
| [pdf:p5 Fig. 4–6, Eq. (9)] | DFIG 调参/故障/风速验证、电池变温曲线与 MSELoss | 核超参与 Fig. 6(b) 口径 |
| [pdf:p6 Fig. 7, Table I] | PV 验证（图例 GRU）、微网容量、Table I 全表 | 查精确 FPGA 资源延迟 |
| [pdf:p7 Fig. 8–9, Eq. (10)–(11)] | 一次接线、Bus 25、VCU118 实拍、动静态量化对比 | 查硬件链路与 Fig. 9(a) |
| [pdf:p8 Fig. 10, Sec. III-C2–IV-A] | HLS LUT/流水线、100:1 缓冲同步（PV/Battery 互换） | 查 HLS 与同步时序 |
| [pdf:p9 Fig. 11–12, Sec. IV-A–C] | S1 风速阶跃（<1%）、S2 PV 遮阴（0.2%、4%） | 查闭环波形与误差 |
| [pdf:p10 Fig. 13, Sec. V] | 资源柱图、扩展曲线（>8193×）、局限讨论、Ref. [1]–[16] | 查扩展原值与柱图互换 |
| [pdf:p11 Ref. & Biographies] | Ref. [17]–[30]、五位作者简介（团队前期 ML-EMT 脉络） | 追溯基准与前期工作 |
