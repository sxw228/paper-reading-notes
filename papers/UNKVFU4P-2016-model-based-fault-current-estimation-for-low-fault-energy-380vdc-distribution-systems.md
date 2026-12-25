# Model-Based Fault Current Estimation for Low Fault-Energy 380VDC Distribution Systems

**作者**：Leopold Ott, Julian Kaiser, Kilian Gosses, Yunchao Han, Bernd Wunder, Martin März, Christian Strobl
**出处**：2016 IEEE International Telecommunications Energy Conference (INTELEC)
**年份**：2016
**DOI**：10.1109/intlec.2016.7749126
**Zotero key**：UNKVFU4P
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：8 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：380 VDC 数据中心/局站配电网改用无续流通路 DC/DC 接锂电，并经高频隔离 AC/DC 与全 DC/DC 互联源荷后，构成低故障能量（LFE）电网 [pdf:p1 Sec. I, Fig. 1]。短路电流完全受网侧总电容、源变换器控制限流及电缆阻抗支配，需建立预测模型以指导断路器选型与自保护整定 [pdf:p1 Abstract, Sec. I]。

**方法机制**：
1. **带滞环保护的线性化模型**：在下垂控制 Buck 小信号模型（$G_{PI}$、分段线性 $G_{droop}$、平均电感电流闭环 $G_{conv}$ 及 $Z_{Cout}//Z_{Grid}$）中嵌入滞环钳位电路 [pdf:p1–p2 Sec. II, Fig. 2]：（a）**OCP** 由平均电流估算峰值 $I_{L,peak}$ 触发滞环归零指令，分**硬关断**（不可达负下限，需人工复位）与**短时中断软 OCP（short-break）**（借死区延时切正下限自动重启并满流维持，给断路器留出选择性切除窗口，超时未恢复则永久闭锁）[pdf:p2–p3 Fig. 3–4]；（b）**FVP** 用过/欠压双滞环防振荡，经双或门与 OCP 联锁（负载输入 FVP 略去但模型计入）[pdf:p3 Fig. 5]。
2. **并联故障四区与保护配合**：按 $I^2t$ 分硬/软故障，按 $|Z_{Fault}|$ 划四区：I（$<|Z_{OCP}|$ 全源 OCP）、II（$|Z_{OCP}|$–$|Z_{Limit}|$ 全源限流、部分可 OCP）、III（$|Z_{Limit}|$–$|Z_{Nom}|$ 部分限流）、IV（$> |Z_{Nom}|$ 最难检测）[pdf:p4–p5 Fig. 8]。因电容放电远快于断路器，采用“源侧软 OCP + 极速瞬动磁式断路器”配合 [pdf:p5–p7 Sec. III–IV]。
3. **串联电弧频域预测**：将电弧近似为 $Z_{Arc}$ 串联高频扰动源 $V_{Arc}$，以线性模型求其余电网等效阻抗 $Z_{Grid,Eq}$ 频响预测谐振频率 [pdf:p7–p8 Fig. 15–18]。

**边界与未报告项**：已验证 5 馈线星型 380 VDC 微网（Load 2 末端，$l_{x1}=10$ m、$l_{x2}=0$ m）的 3 Ω 并/串联模型对比、300 mΩ/3 Ω 断路器分断及 13 A 电弧谐振 [pdf:p4–p8]。**假设**：集总 RLC 电缆（忽略行波），电弧电路另忽略极间电容；负载简化为恒流源（忽略 CPL 负增量阻抗）；3 Ω 并联对比禁用 FVP，实验旁路全部熔断器；未建 $Z_{Arc}$ 模型且电弧自感影响谐振频率 [pdf:p4–p8]。**未报告**：仿真工具/步长、变换器拓扑型号/开关频率/电感、传递函数参数、FVP 阈值、采样率、Fig. 11–12 定量误差、区域 III/IV 实测及电弧检测算法 [pdf:p2–p8]。

## 2. 关键公式、实验配置与核心量化表

**核心公式**：
1. 区域 II 稳态母线电压（全源限流未 OCP、禁用 FVP）[pdf:p5 Eq. (1)]：
   $$V_{Bus,Fault}=Z_{Fault}(\sum I_{Max,n}-\sum I_{Load,k})=3\,\Omega\cdot(60\text{ A}-16\text{ A})=132\text{ VDC}$$
   $\sum I_{Max,n}=60$ A 为三源正向限流和，$\sum I_{Load,k}=16$ A 为两负载幅值和（Table 1 流出母线记负）[pdf:p4 Table 1]。
2. 串联电弧等效电网阻抗（不含 $Z_{Arc}$，忽略极间电容）[pdf:p7 Eq. (2)]：
   $$Z_{Grid,Eq}=Z_{Bus}+Z_{Feeder}+Z_{Cable,lx1}+Z_{Cable,lx2}$$
   $Z_{Bus}$/$Z_{Feeder}$ 为母线与馈线侧总复阻抗，$Z_{Cable,lx1}$/$Z_{Cable,lx2}$ 为两侧电缆串联阻抗 [pdf:p7 Fig. 15]。Sec. II 传递函数未列显式式 [pdf:p2–p3]。

**实验配置**：5 台平均电感电流控制 DC/DC 接星点母线（AC Mains/Battery 双向、PV 单向、Load 1/2），各馈线等效 10 m、35 mm² 单芯电缆（$R'=1.7$ mΩ/m、$L'=0.75$ µH/m、$C'=0.04$ nF/m），实验以可调空心电感复现 [pdf:p4 Fig. 6]、[pdf:p6 Sec. IV]。Load 2 端口注故障：3 Ω 用刀闸开关投入；电弧用摇柄分离常闭铜触头产生；断路器用 E-T-A 8345 10 A 四极级联瞬动磁式断路器配 330 µs 软 OCP [pdf:p6–p7 Sec. IV]。

**表 1：LVDC 测试微网基准配置（Table 1；电弧测试时 Load 1/2 改为 13 A 约 5 kW）** [pdf:p4 Table 1]、[pdf:p7–p8]

|Emulated Device|Control Mode|Set-Point|Inductor Current Limit $I_{L,max,n}$ [A]|OCP Value [A]|Grid-Side Capacitance [µF]|
|---|---|---|---|---|---|
|AC Mains Interface|CV|380 VDC|±20|25|40|
|Battery Converter|CV|380 VDC|±20|25|40|
|PV Converter|CC|20 A|+20|25|40|
|Load 1 Coverter|CC|-8 A|`-`|`-`|40|
|Load 2 Coverter|CC|-8 A|`-`|`-`|40|

**表 2：故障仿真、分断实测与串联电弧核心量化结果** [pdf:p3–p8]

|场景|工况|原文明示量化结果|定位|
|---|---|---|---|
|软 OCP 示范|short-break|关断 330 µs 重启满流，切除后稳于低稳态|[pdf:p2–p3 Fig. 4]|
|四区边界|Load 2 末端，10 A|$|Z_{OCP}|=2.3$ Ω；$|Z_{Limit}|=8.1$ Ω；$|Z_{Nom}|=38$ Ω|[pdf:p5 Sec. III-A]|
|区域 I 仿真|300 mΩ，硬 OCP|放电约 250 µs，$I^2t=128.9$ A²s，$V_{Bus}\to 0$ VDC|[pdf:p5 Fig. 9]|
|并联验证|3 Ω，禁用 FVP|稳态 132 VDC；仿真-实测吻合（误差未报）|[pdf:p5–p6 Fig. 11]|
|串联验证|3 Ω，负载 -8 A|稳态不变、曲线吻合；典型电弧压降 30–50 VDC|[pdf:p6 Fig. 12]|
|300 mΩ 分断|330 µs 软 OCP + 8345|1 ms 触发 OCP；1.5–4 ms 满流；4 ms 起分断 3 ms（含燃弧复流）；母线恢复|[pdf:p7 Fig. 13]|
|3 Ω 分断|同上配置|未触发 OCP；4.5 ms 起分断 2.5 ms；馈线切除、母线恢复|[pdf:p7 Fig. 14]|
|串联电弧|铜触头，负载 13 A|预测 $Z_{Grid,Eq}$ 谐振近 9 kHz；3.471–3.472 s 放大周期 $T\approx 0.11$ ms|[pdf:p7–p8 Fig. 16–18]|

**原稿口径注记**：首页仅印 `TS11B.1` 与 `©2016 IEEE`，INTELEC 2016 由 DOI 核对 [pdf:p1]；Fig. 6 标 Load 1/2 为 `5 kW`，Table 1 设 `-8 A`（约 3.04 kW），电弧测试才调 `13 A` [pdf:p4]、[pdf:p7–p8]；3 Ω 并联属区 II，Fig. 11 称 `indirect parallel fault`，Fig. 14 称 `high-impedance parallel fault` [pdf:p5–p7]；Fig. 1 印 `fault low-energy` [pdf:p1]，Table 1 拼 `Coverter` [pdf:p4]，Fig. 15 标 $Z_{Cable,x1/x2}$ 而 Eq. (2) 写 $Z_{Cable,lx1/lx2}$ [pdf:p7]，Fig. 9/11–14 标 `-I_Feeder2` 而 Fig. 17–18 标 `I_Feeder2` [pdf:p5–p8]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1]|首页、Sec. I、Fig. 1|元数据、TS11B.1、©2016 IEEE；LFE 380 VDC 架构图|署名、LFE 定义与隔离结构|
|[pdf:p2]|Sec. II-A、Fig. 2–3|含 OCP 滞环小信号框图；硬 OCP 衰减振荡波形|控制环接点与硬关断负向回摆|
|[pdf:p3]|Sec. II-A/B、Fig. 4–5|330 µs 软 OCP 波形；双滞环 FVP 与双或门框图|短时中断轨迹与 FVP/OCP 联锁|
|[pdf:p4]|Sec. III、Fig. 6–8、Table 1|5 馈线微网图、Table 1、电缆 RLC、四区彩带|微网连接、原表与四区边界|
|[pdf:p5]|Sec. III-A/B、Fig. 9、Eq. (1)|四区边界值；300 mΩ 波形与 $I^2t$；Eq. (1)|250 µs 放电尖峰与 Eq. (1)|
|[pdf:p6]|Fig. 10–12、Sec. III-B/IV|串联故障图；空心电感实验台；3 Ω 仿真-实测叠图|评估模型与实测瞬态过冲残差|
|[pdf:p7]|Sec. IV、Fig. 13–15、Eq. (2)|300 mΩ/3 Ω 分断波形；电弧等效电路与 Eq. (2)|断路器燃弧复流与分断时序|
|[pdf:p8]|Sec. IV/V、Fig. 16–18、Refs [1]–[5]|13 A 下 $Z_{Grid,Eq}$ 波特图；电弧全程与放大图；文献|近 9 kHz 谐振谷与 $T\approx 0.11$ ms|
