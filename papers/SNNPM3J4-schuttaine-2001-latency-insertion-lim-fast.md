# Latency Insertion Method (LIM) for the Fast Transient Simulation of Large Networks

**作者**：José E. Schutt-Ainé
**出处**：IEEE Transactions on Circuits and Systems—I: Fundamental Theory and Applications, vol. 48, no. 1, pp. 81–89, Jan. 2001
**年份**：2001
**DOI**：10.1109/81.903190
**Zotero key**：SNNPM3J4
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：9 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

### 1.1 问题与定位
高密度封装、板级与片上多层互连形成大型三维网络；MNA/SPICE 矩阵瞬态仿真可耗时数天，AWE、CFH、Krylov 及无源降阶法主要面向线性系统 [pdf:p1 Sec. I]。本文提出时域延迟插入法（LIM），利用或插入电抗延迟构造显式蛙跳算法，以线性复杂度仿真大型线性与非线性网络 [pdf:p1 Abstract, Sec. I]，并定位为电路版多维非均匀 FDTD（Yee 算法），适合高频快瞬态仿真 [pdf:p8 Sec. VIII]。

### 1.2 核心机制
1. **拓扑前提**：每条非地支路须串电感、每节点须有对地电容，缺失则插入小电抗 [pdf:p1 Sec. II]；经戴维南/诺顿变换，支路归约为 $E_{ij}, R_{ij}, L_{ij}$ 串联，节点对地归约为 $H_i, G_i, C_i$ 并联 [pdf:p1–p2 Sec. II] [pdf:p2 Fig. 3–4]。
2. **蛙跳更新**：电压置半整数步 $V^{n\pm 1/2}$、电流置整数步 $I^n, I^{n+1}$；每步先遍历 $N_b$ 支路再遍历 $N_n$ 节点，$N_t$ 步共 $N_t(N_n+N_b)$ 次运算 [pdf:p2–p3 Sec. II]。
3. **稳定性**：由多方向离散电报方程与离散振荡器法导出类 CFL 准则 $\Delta t < \sqrt{L_k C_k}$（单单元），$R_k, G_k$ 非零时仍成立 [pdf:p3 Sec. III]。
4. **特殊元件与非线性**：互感转为历史电流源 $J_1, J_2$，支路电容建后向欧拉伴随模型（$\Delta t/C$ 串压源 $E$）再串小电感 $L_p$ [pdf:p3 Fig. 6–7] [pdf:p4 Sec. IV]；两端非线性元件 $i=f(v)$ 仅在所属单支路或单节点执行标量 Newton–Raphson 迭代，无需全网矩阵迭代 [pdf:p4–p6 Sec. V]。

### 1.3 边界限制与未报告项
- **低延迟代价**：低/零延迟网络需插极小电抗逼近原响应，受 $\Delta t < \sqrt{L_k C_k}$ 约束步长缩小，精度—速度权衡依赖激励 [pdf:p3 Sec. III] [pdf:p7 Sec. VI]。
- **器件范围**：仅验证无源互连、纯阻网与二极管；受控源与接地电感仅文字提及可转换而无公式/算例 [pdf:p3–p4 Sec. IV]；MOSFET/BJT 及无解析逆函数线性化方案明言超出本文范围 [pdf:p6 Sec. V]。
- **原文未报告项**：步长 $\Delta t$、人工电感 $L_p$、波形定量误差、二极管低偏置阈值、NR 容差/迭代数、大网缩短脉宽与精度核对，以及 SPICE 版本、CPU/内存与实现细节 [pdf:p4–p8 Sec. IV–VII]。

## 2. 关键公式、实验配置与核心量化表

### 2.1 核心公式（核自原页公式图）
- **线性更新 [pdf:p2 Eq. (1)–(4)]**（$I_{ij}$ 自 $i$ 至 $j$，$M_i$ 为节点 $i$ 非地支路数，支路阻项取 $I_{ij}^n$）：
  $I_{ij}^{n+1} = I_{ij}^n + (\Delta t/L_{ij})(V_i^{n+1/2}-V_j^{n+1/2}-R_{ij}I_{ij}^n+E_{ij}^{n+1/2})$；
  $V_i^{n+1/2} = [(C_i/\Delta t)V_i^{n-1/2}+H_i^n-\sum_{k=1}^{M_i}I_{ik}^n]/(C_i/\Delta t+G_i)$。
- **稳定性 [pdf:p3 Eq. (5a)–(7)]**：$\Delta z_k > \Delta t/\sqrt{L_k C_k}$，单单元 $\Delta t < \sqrt{L_k C_k}$。
- **互感等效 [pdf:p4 Eq. (14a)–(15b)]**：前向欧拉离散得 $I_1^{n+1}=I_1^n+[g_{11}(V_1^{n+1/2}-V_a^{n+1/2})+g_{12}(V_2^{n+1/2}-V_b^{n+1/2})]\Delta t=J_1$（$I_2^{n+1}=J_2$ 对称），$[g_{ij}]=\mathbf{L}^{-1}$。
- **非线性支路 [pdf:p4 Eq. (16)–(17)] [pdf:p5 Sec. V]**：阻项取 $R_{ij}I_{ij}^{n+1}$；$X=I_{ij}^{n+1}, V=f^{-1}(X), H=V_j^{n+1/2}-V_i^{n+1/2}-E_{ij}^{n+1/2}$，$X^{(k+1)}=X^{(k)}-[(L_{ij}/\Delta t)(X^{(k)}-I_{ij}^n)+R_{ij}X^{(k)}+H+V]/(L_{ij}/\Delta t+R_{ij}+\partial V/\partial X)$。
- **非线性节点 [pdf:p5 Eq. (18)–(19)]**：$C_i(V_i^{n+1/2}-V_i^{n-1/2})/\Delta t+G_i V_i^{n+1/2}-H_i^n+f(V_i^{n+1/2})=-\sum_{k=1}^{M_i}I_{ik}^n$；$X=V_i^{n+1/2}, I=f(X)$，$X^{(k+1)}=X^{(k)}-[X^{(k)}(C_i/\Delta t+G_i)-H_i+\sum_{k=1}^{M_i}I_{ik}^n+I]/(C_i/\Delta t+G_i+\partial I/\partial X)$（原文 Eq. (19) 分子漏写 $-(C_i/\Delta t)V_i^{n-1/2}$）。
- **二极管模型 [pdf:p7 Table I, Eq. (20)] [pdf:p8 Eq. (21)]**：$I_D=I_S(e^{V_D/V_T}-1)$，$V_D=V_T\ln(I_D/I_S+1)$，$I_S=10^{-15}$ A，$V_T=0.026$ V，低偏置切换线性模型。

### 2.2 四组实验与仿真配置
1. **耦合微带线实测 [pdf:p4 Fig. 8] [pdf:p5 Fig. 9]**：长 14 in，$L_s=455$ nH/m、$C_s=77$ pF/m、$L_m=147$ nH/m、$C_m=22$ pF/m；近端 50 Ω，远端 50 pF 接地；$N=50$ 节（$R_{sc}=0$ Ω）。Fig. 9 脉冲 4 V（Fig. 8 标 1 V）、宽 12 ns、边沿 1 ns；示波器 5 ns/div、20 mV/div，探头衰减 40×/10×，0–40 ns 波形吻合。
2. **零延迟纯阻网缩放 [pdf:p6 Fig. 13–14] [pdf:p7 Sec. VI]**：4 节点纯阻网（接地 50 Ω、10 MΩ，支路 5.3–47.3 Ω），基准电感 21.2–43.2 nH、电容 2–20 pF；脉冲宽 4 ns、边沿 1 ns，基准电抗除以 `1、5、10、100`，观测节点 1 与 4 响应收敛。
3. **二极管单元精度 [pdf:p7 Fig. 15, Table I] [pdf:p8 Fig. 16]**：10 内部节点含 17 电感（0.25–209 nH）、10 电容（0.1–17.8 pF）、16 电阻（2–100 Ω）及 6 二极管；$V_s$ 幅值 1 V、宽 4 ns、边沿 1 ns，0–15 ns 的 $V_1, V_2, V_3$ 与 SPICE 吻合。
4. **级联大网速度 [pdf:p8 Fig. 17, Table II, Sec. VII]**：级联 $n$ 节单元至 1,000–30,000 节点，施更短脉冲，SPICE 与 LIM 均仿真 **100 步**。

### 2.3 运行时间对比 [pdf:p8 Table II]
| 节点数 | SPICE (s) | LIM (s) |
|---:|---:|---:|
| 1,000 | 9 | 0.25 |
| 10,000 | 334 | 4 |
| 15,000 | 701 | 6 |
| 20,000 | 1224 | 9 |
| 25,000 | 1892 | 11 |
| 30,000 | 2935 | 13 |

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 章节与资产 | 核心内容 | 直看原页图场景 |
|---|---|---|---|
| [pdf:p1] | Abstract、Sec. I–II 前半 | 题录（印刷页 81）、背景、LIM 双条拓扑前提 | 核实题录与收稿日期 |
| [pdf:p2] | Sec. II.A–B；Fig. 1–4；Eq. (1)–(4) | 互连拓扑、方向定义、线性蛙跳式与伪代码 | 核对方向与 Eq. (1)–(4)（缺公式文本） |
| [pdf:p3] | Sec. III–IV 前半；Fig. 5–7；Eq. (5a)–(12) | 离散电报方程、CFL 判据、互感/支路电容模型 | 核对 Fig. 6–7 与 Eq. (5a)–(12) |
| [pdf:p4] | Sec. IV 后半–V 前半；Fig. 8；Eq. (13a)–(17) | 互感系数、耦合微带 50 节电路、非线性支路式 | 核对 Fig. 8 标注与 Eq. (13a)–(17) |
| [pdf:p5] | Sec. V 后半；Fig. 9–12；Eq. (18)–(19) | 耦合微带实测对比、非线性节点迭代式 | 查验实拍波形、衰减及 Eq. (19) 细节 |
| [pdf:p6] | 非线性伪代码；Fig. 13–14 | 纯阻网及增补电抗图、缩放波形、晶体管边界 | 核对 Fig. 13(b) 基准值与 Fig. 14 |
| [pdf:p7] | Sec. VI–VII 前半；Fig. 15；Table I；Eq. (20) | 10 节点二极管单元、Table I、二极管式 | 查取 Table I 全部元件值（缺表文本） |
| [pdf:p8] | Sec. VII 后半–IX；Fig. 16–17；Table II；Eq. (21) | SPICE/LIM 波形、级联图、Table II、FDTD 类比 | 核对 Fig. 16 与 Table II（缺表文本） |
| [pdf:p9] | Acknowledgment、Refs [1]–[17]、简历 | 17 篇文献（AWE、PRIMA、CFL、FDTD） | 追溯引文与方法谱系 |
