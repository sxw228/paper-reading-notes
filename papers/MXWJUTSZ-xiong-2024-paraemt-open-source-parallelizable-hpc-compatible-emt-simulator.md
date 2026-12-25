# ParaEMT: An Open Source, Parallelizable, and HPC-Compatible EMT Simulator for Large-Scale IBR-Rich Power Grids

**作者**：Min Xiong, Bin Wang, Deepthi Vaidhynathan, Jonathan Maack, Matthew J. Reynolds, Andy Hoke, Kai Sun, and Jin Tan
**出处**：IEEE Transactions on Power Delivery, Vol. 39, No. 2, pp. 911–921
**年份**：2024
**DOI**：10.1109/TPWRD.2023.3342715
**Zotero key**：MXWJUTSZ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：11 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：高比例 IBR 电网三相瞬时 EMT 步长小（50–100 μs），大型系统串行稀疏 LU 占耗时 80%–97%，分布线延时解耦需人工划区且受线长限制 [pdf:p1–p2 Sec. I]，[pdf:p3–p4 Sec. III]。论文开源可并行 HPC 兼容 Python 仿真器 ParaEMT（`github.com/NREL/ParaEMT_public`）[pdf:p2 Sec. I]，[pdf:p9 Sec. VIII]。
- **方法机制**：
  1. **离散与阻尼**：梯形法将 R-L-C 支路化为伴随电路组实值节点方程；电感并联 Rp≈40L/(3Δt)、电容串联 Rs≈3Δt/(40C) 抑制振荡 [pdf:p2 Sec. II-A]。
  2. **元件与初始化**：同步机用 qd 模型与 Thevenin 预测接口（外推 ω, id, iq, λd, λq, efd），以 abc 平均常电阻接入免重分解 G [pdf:p3 Sec. II-B]。支持同步机、SEXS、TGOV1/GAST/HYGOV、IEEEST、REGC-A/REEC-B/REPC-A、二阶 PLL、集总 π 线、RL 负荷/两绕组变压器、并联电容 [pdf:p3 Table I]。读 PSS/E `.raw` 求 Newton-Raphson 正序潮流存 JSON，载 Excel 参数转三相平衡初值并按框图反推初态；结果存 pickle 导 Excel，支持降采样与 snapshot [pdf:p3 Sec. II-C–D]。
  3. **BBD+MPI+Numba 并行**：METIS 分区并作子区嵌套剖分，将 G 化为带边块对角（BBD）形式；循环前轮询分派子块至 MPI rank（mpi4py），用 SciPy SuperLU 并行求块 LU 与 Schur 补（可丢弃低于阈值小非零元），步进并行前代/回代，仅角块同步 [pdf:p4 Sec. III-A–B]。注入电流、状态控制与历史电流更新均分至各 rank，经 Numba JIT 编译，求解前同步 [pdf:p5 Sec. III-C]。
- **精确边界**：已验证 240-bus 对标 PSCAD 与并/串误差、加州 100% 振荡及 10,080-bus 扩展性 [pdf:p5–p9 Sec. IV–VI]。限制：仅平衡稳态初始化；不含 GFM、分布线、动态负荷与短路故障（仅切机与参考阶跃）[pdf:p2–p3 Sec. II-B–C]，[pdf:p9 Sec. VII]；中等系统 BBD 同步抵消加速，最优分区靠试跑定 [pdf:p4–p5 Sec. III-B]，[pdf:p7 Sec. IV-B]；汇至单 rank 写盘，未用 H5py 并行 I/O [pdf:p9 Sec. VI]。未报告：Eagle 节点/rank 排布、丢弃阈值与误差、Fig. 8 分区/rank 数、加州替换明细与切机时刻、10,080-bus 联络线参数及精度/写盘耗时 [pdf:p4 Sec. III-B]，[pdf:p7–p9 Sec. IV–VI]。

## 2. 关键公式、实验配置与核心量化表

- **核心公式**：伴随电路 `i(t)=v(t)/Req+ihist(t-Δt)`，`ihist(t-Δt)=a·i(t-Δt)+b·v(t-Δt)` [pdf:p2 Eq. (1)]；节点方程 `G·v(t)=i(t)+ihist(t-Δt)` [pdf:p2 Eq. (2)]；正序转三相 `va=Vmag·cos(Vang)`，`vb,c=Vmag·cos(Vang∓2π/3)`（电流同式）[pdf:p3 Eq. (3)]；BBD 矩阵（n=m+1）含对角块 `G11..Gmm`、边界块 `G1n..Gmn`/`Gn1..Gnm` 与角块 `Gnn` [pdf:p4 Eq. (4)]。

**Table IV 支路伴随参数**（记 `k=Δt/(2L)`，`g=1/Rp`）[pdf:p9 Table IV]：

|Branch|Req|a|b|
|---|---|---|---|
|L|2L/Δt|1|k|
|C|Δt/(2C)|-1|-2C/Δt|
|R-L|R+2L/Δt|(2L-ΔtR)/(2L+ΔtR)|Δt/(RΔt+2L)|
|R‖L|2LR/(ΔtR+2L)|1|(ΔtR-2L)/(2LR)|
|R-C|R+Δt/(2C)|(2CR-Δt)/(2CR+Δt)|-2C/(2CR+Δt)|
|R‖C|ΔtR/(Δt+2CR)|-1|(Δt-2CR)/(ΔtR)|
|R-(L‖Rp)|R+1/(k+g)|[1-R(k-g)]/[1+R(k+g)]|(k-g)/[1+R(k+g)]|

- **实验配置**：Python 3.7 推荐（NumPy/SciPy/Numba/mpi4py/METIS），Δt=50 μs [pdf:p3–p6 Sec. II-D, III–IV]。240-bus：负荷 139（142.67 GW）、同步机 104（220 GW）、调相机 5（0 GW）、SEXS 109、IEEEST 10、GAST 47、HYGOV 25、TGOV1 37、IBR 121（分布光伏 59/10 GW、集中光伏 45/28 GW、风电 17/21 GW；REGC-A/REEC-B/REPC-A 各 121）、Bus 243、Line 329、Transformer 122 [pdf:p6 Table II]。Windows 对标机配双 Xeon Platinum 8280（2.7 GHz, 512 GB RAM）；t=1 s 切 Palo Verde 核电 2.25 GW（15 s），PSCAD 按分布线拆 8 区（A–H）[pdf:p5–p6 Sec. IV, Fig. 4]。加州 100% 改版启 REPC-A（无功 PI 18/5，下垂 3%），切 Bus 1032 煤电 693 MW（10 s）[pdf:p7 Sec. V]。10,080-bus 由 6×7 副本加联络线拼接（30,240 节点），在 NREL Eagle（2,618 节点, 100-Gb/s EDR InfiniBand, Linux）扫 1–84 区 × 1–84 ranks [pdf:p7–p8 Sec. VI, Fig. 11]。

|算例与平台|配置/对照|核心结果|来源|
|---|---|---|---|
|240-bus（Win, 1 s）|PSCAD（1/8 核）|90 s / 15 s（手动 8 区解耦）|[pdf:p6 Table III]|
|240-bus（Win, 1 s）|ParaEMT（1/8 核）|29 s / 28 s（关 Numba 串行 752 s）|[pdf:p6 Table III]，[pdf:p7 Sec. IV-B]|
|240-bus（15 s）|ParaEMT vs. PSCAD|有功/频率/电压一致（未列误差）|[pdf:p5–p6 Sec. IV-A, Figs. 5–7]|
|240-bus（5 s）|并行 vs. 串行|三相电压最大绝对误差 <4×10^-12 pu|[pdf:p7 Sec. IV-C, Fig. 8]|
|加州 100%（10 s）|REPC-A, 切 693 MW|捕获 5.7 Hz 跨厂站振荡（扰动前激发）|[pdf:p7 Sec. V, Figs. 9–10]|
|10,080-bus（Eagle, 1 s）|1 / ≤84 ranks|串行 5,200 s；42 区 36×；25–45 区 25–35×；28–48 区 130–200 s|[pdf:p8 Sec. VI, Figs. 12–13]|
|10,080-bus 剖析|84 ranks / 42 区|网络求解占>60%、加速~20×饱和；>42 区角块拖慢|[pdf:p8–p9 Sec. VI, Figs. 14–16]|

- **原稿口径注记**：全文称 240-bus（720-node）且合成网按 42×240=10,080 计，但 Table II 实印 243 Bus [pdf:p1 Abstract]，[pdf:p6 Table II]，[pdf:p7 Sec. VI]；Abstract/Sec. VII 写加速 25–36×，Fig. 13 纵轴 200–5100 且图例未列 42 区 [pdf:p1 Abstract]，[pdf:p8 Fig. 13]，[pdf:p9 Sec. VII]；Eq. (1)–(2) 用 t, t-Δt 而 Fig. 1/3 用 t+Δt, t [pdf:p2 Eq. (1)–(2)]，[pdf:p3 Fig. 1]，[pdf:p4 Fig. 3]；Table I 原印 `Powe system device` [pdf:p3 Table I]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|Abstract, Sec. I|作者、DOI、许可、摘要与动因|核对元数据与摘要口径|
|[pdf:p2]|Sec. I–II-A, Eq. (1)–(2)|综述、梯形法、Rp/Rs 与节点方程|核对公式记号与定位|
|[pdf:p3]|Fig. 1, Table I, Eq. (3)|流程图、元件表、qd 接口、初值|核对元件与步序|
|[pdf:p4]|Fig. 2–3, Eq. (4)|BBD 稀疏图与 MPI 同步框图|核对 BBD 与同步点|
|[pdf:p5]|Fig. 4, Sec. III-C, IV-A|240-bus 8 区图与切机设定|核对 8 区分界与拓扑|
|[pdf:p6]|Table II–III, Figs. 5–7|元件表、PSCAD 波形与耗时表|核对元件、波形与计时|
|[pdf:p7]|Figs. 8–10, Sec. IV-C, V|并行误差与 5.7 Hz 振荡波形|核对误差与振荡形态|
|[pdf:p8]|Figs. 11–14, Sec. VI|6×7 网、3D 加速、耗时与占比|核对 42 区峰值与占比|
|[pdf:p9]|Figs. 15–16, Table IV|角块统计、子任务加速、附录表|核对角块骤降与表 IV|
|[pdf:p10–p11]|Refs [1]–[56], Bios|全部参考文献与 8 位作者履历|追溯 [13]、[33]–[35]|
