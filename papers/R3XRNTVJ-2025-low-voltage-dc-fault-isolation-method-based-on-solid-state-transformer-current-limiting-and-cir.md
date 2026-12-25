# Low-Voltage DC Fault Isolation Method Based on Solid-State Transformer Current Limiting and Circuit Breaker Characteristics

**作者**：Yuan Gao, Xiaoyong Cao, Chenghui Lin, Dong Liu, Dan Gan
**出处**：2025 World Symposium on Electrical Systems (WSES), pp. 88–91
**年份**：2025
**DOI**：10.1109/WSES66254.2025.11342212
**Zotero key**：R3XRNTVJ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：4 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

- **核心问题**：低压直流（LVDC）配网双极短路或单极接地故障电流上升极快、检测与隔离困难 [pdf:p1 Sec. I]。单一虚拟限流易致电压跌落、功率倒送与开关过载且受通流能力限制；单一物理限流体积大、经济性差 [pdf:p1–p2 Sec. I]。本文针对 ±10 kV 至 ±375 V 直流配网，提出直流变压器（DCT，题名称 SST）主动限流控制（ACLC）与直流断路器（DCCB）协同隔离方法 [pdf:p1 Abstract] [pdf:p2 Sec. II]。
- **方法机制**：
  1. **系统与设备**：含 MMC、ISOP 型 DCT（DAB 级，稳态 SPS 控制）、DCCB、CLM 及低压侧 PV、ESS、负荷 [pdf:p2 Sec. II-A, II-B]。DCCB 三支路并联：主支路机械开关 UFD；转移支路晶闸管 S、旁路开关 K 与预充电谐振支路（$L_{com}$、$C_{com}$）；吸能支路避雷器 MOA [pdf:p2 Sec. II-C, Fig. 1]。
  2. **启动与限流**：低电压与过电流“与”逻辑启动限流，延时 2 ms [pdf:p2 Sec. III-A]。故障后低压端电压跌落，DAB 副边 H 桥不控整流；调节原边移相角 $\Delta\theta\in[0,\pi]$ 改变电压 $u_1$ 占空比以降压限流，内外环用 PI 控制器 [pdf:p3 Sec. III-B, Fig. 2]。
  3. **隔离时序**：DCT 经正常运行、电感限流、主动限流至故障隔离 [pdf:p3 Fig. 4]。故障后 UFD 分闸起弧，触头达耐压开距后触发晶闸管，LC 振荡迫使主支路电流过零灭弧，电流转入谐振支路充电至避雷器动作值后由 MOA 耗能隔离 [pdf:p2 Sec. II-C] [pdf:p4 Sec. V]。
- **精确边界条件**：
  - **已验证范围**：仅 PSCAD/EMTDC 离线仿真验证单回 LVDC 馈线短路下无控与 ACLC 工况及 DCCB 三支路电流 [pdf:p3–p4 Sec. V]。
  - **显式前置条件**：故障时 DAB 副边不控整流 [pdf:p3 Sec. III-B]；解析故障模型取极间过渡电阻 $R_f\approx 0$ [pdf:p3 Sec. IV]；谐振电容需预充反压且待 UFD 达耐压开距后触发晶闸管 [pdf:p2 Sec. II-C]。
  - **原文未报告项**：未报告变比 $N:1$、开关频率、$C_1$、$C_2$、$L_s$、$L_{line}$、$R_{line}$、$L_{com}$、$C_{com}$、MOA 钳位电压、CLM 与源荷参数、PI 框图与增益、仿真步长；未含单极接地、高阻故障、多馈线配合、样机/在环测试及隔离后电压恢复波形 [pdf:p2–p4 Sec. II–V]。

## 2. 关键公式、实验配置与核心量化表

### 核心公式
1. **启动判据** [pdf:p2 Eq. (1)]：$|U_{pos}-U_{neg}|<U_{set}\ \&\ I_{dc}>I_{set}$，$U_{pos}$、$U_{neg}$ 为正、负极对地电压，$I_{dc}$ 为直流电流，$U_{set}=k_{setU}U_{DCbase}$，$I_{set}=k_{setI}I_{DCbase}$ [pdf:p2 Sec. III-A]。
2. **DAB 原边电压基波** [pdf:p3 Eq. (2)]：$u_1(t)=\frac{4U_{dc}}{\pi}\sin(\frac{\Delta\theta}{2})\cos(\omega t+\frac{\Delta\theta}{2})$，$\Delta\theta\in[0,\pi]$，有效值与 $\sin(\Delta\theta/2)$ 单调相关 [pdf:p3 Sec. III-B]。
3. **馈线短路解析式** [pdf:p3 Eq. (3), Eq. (4)]：
   $i_{dc}(t)=e^{-t/\tau}\left[\frac{U_C(0)}{\omega L}\sin\omega t-\frac{I_L(0)\omega_0}{\omega}\sin(\omega t-\beta)\right]$
   $U_{dc}(t)=e^{-t/\tau}\left[\frac{U_C(0)\omega_0}{\omega}\sin(\omega t+\beta)-\frac{I_L(0)}{\omega C_{eq}}\sin\omega t\right]$
   $U_C(0)$、$I_L(0)$ 为故障初瞬桥臂电容电压与直流电流；$R_f\approx 0$ 下 $R=2R_{dc}$，$L=2L_{dc}+2L_{arm}/3$，$C_{eq}=3C/N$，$\tau=2L/R$，$\beta=\arctan(\omega\tau)$，$\omega=\sqrt{1/(LC_{eq})-(1/\tau)^2}$，$\omega_0=\sqrt{1/(LC_{eq})}$ [pdf:p3 Sec. IV]。

### 仿真配置与目视拓扑
PSCAD/EMTDC 建 Fig. 1 模型（步长未报告），$t=1$ s 触发短路，观测窗 0.995–1.01 s，对照无 ACLC 与启用 ACLC [pdf:p3 Sec. V] [pdf:p4 Fig. 5, Fig. 6]。目视拓扑：Fig. 1 主链自左至右为 AC—MMC—±10 kV—DCT—DCCB—CLM—Fault—±375 V（PV、ESS、Load）；DCT 含 $C_1$、原边全桥 $VD_1$–$VD_4$、$L_s$、$T$（$N:1$）、副边全桥（同标 $VD_1$–$VD_4$）与 $C_2$ [pdf:p2 Fig. 1]；Fig. 3 输出端串 $L_{line}$、$R_{line}$ 接 Load 与极间 Fault [pdf:p3 Fig. 3]。

### 核心量化参数与仿真结果表

| 类别 | 参数 / 指标 | 原文数值 | 单位 | 来源 |
|---|---|---|---|---|
| 系统等级 | 中压 / 低压直流电压 | ±10 / ±375 | kV / V | [pdf:p2 Sec. II-A] |
| 启动判据 | $U_{DCbase}$、$I_{DCbase}$、$k_{setU}$、$k_{setI}$、延时 | 375、0.2、0.75、3、2 | V、kA、—、—、ms | [pdf:p2 Sec. III-A] |
| 无 ACLC | 故障时刻 / 稳态电流 / 隔离时刻 | 1 / 约 0.2 / 约 1.005 | s / kA / s | [pdf:p3 Sec. V] |
| 无 ACLC | DCT 闭锁电流 / 峰值电流 | 接近 0.45 / 0.48 | kA | [pdf:p3 Sec. V] |
| 启用 ACLC | 电流峰值 / 闭锁状态 | 0.4（2 倍稳态）/ 避免闭锁 | kA / — | [pdf:p3 Sec. V] |
| DCCB 支路 | $I_{main}$、$I_{trans}$、$I_{abs}$ 数值 | 原文未单列（仅曲线） | kA / ms | [pdf:p4 Fig. 7] |

### 原稿客观口径微差注记
1. **DCCB/CLM 位置**：Sec. II-A 归入中压侧（±10 kV），Fig. 1 绘于 DCT 右侧低压侧（±375 V）馈线 [pdf:p2 Sec. II-A, Fig. 1]。
2. **图号与验证措辞**：Sec. V 将无控波形误引为 `Fig. 1`（实为 `Fig. 5`）；Sec. V 仅作仿真，Sec. VI 写为 `Experimental validation` [pdf:p3 Sec. V] [pdf:p4 Fig. 5, Sec. VI]。
3. **阈值基准与仿真量纲**：Sec. III-A 给 $U_{DCbase}=375$ V、$k_{setU}=0.75$ 与 $I_{DCbase}=0.2$ kA、$k_{setI}=3$（合 0.6 kA），而 Fig. 5(b)、Fig. 6(b) 稳态电压高于 0.75 kV，Sec. V 电流峰值仅 0.48 kA 与 0.4 kA [pdf:p2 Sec. III-A] [pdf:p4 Fig. 5, Fig. 6]。
4. **等效式与 Fig. 7 工况**：Eq. (3)–(4) 沿用含 $L_{arm}$、$C$、$N$ 等效式；Fig. 7 未明示有/无 ACLC 工况 [pdf:p3 Sec. IV] [pdf:p4 Fig. 7]。
5. **隔离时刻与电压自恢复**：Sec. V 称约 1.005 s 隔离，Fig. 5(a)、Fig. 6(a)、Fig. 7 归零点介于 1 与 1.005 刻度间；摘要与结论称具电压自恢复，Fig. 6(b) 截至 1.01 s 仅见电压下降 [pdf:p1 Abstract] [pdf:p4 Fig. 5–Fig. 7]。

## 3. 视觉与证据地图（逐页回查索引）

| 物理页 | 资产编号 | 展示内容 | 建议直看原页图的场景 |
|---|---|---|---|
| [pdf:p1] | Title, Abstract, Sec. I | 题名、5 位作者单位、项目 `GZKJXM20232507`、WSES 2025 与 DOI、背景 | 核对署名单位、虚拟/物理限流原话 |
| [pdf:p2] | Sec. I–III-A, Fig. 1, Eq. (1) | 配网架构与 DCT/DCCB 电路、DAB/DCCB 机理、启动判据 | 核对 Fig. 1 中 DCCB/CLM 位置、标号及 Eq. (1) |
| [pdf:p3] | Sec. III-B–V, Eq. (2)–(4), Fig. 2–4 | DAB 移相波形、短路回路与解析式、DCT 时序、仿真正文 | 核对 Fig. 2 移相、Eq. (2)–(4) 符号、Fig. 3–4 |
| [pdf:p4] | Fig. 5–7, Sec. V–VI, Refs [1]–[7] | 无控与 ACLC 波形、DCCB 支路电流、结论与 7 篇文献 | 对比 Fig. 5(b)/Fig. 6(b) 刻度趋势、削峰及 Fig. 7 |
