# Universal Equivalent Model for Real-Time CPU/FPGA Co-Simulation of Hybrid Cascaded Multilevel Converters

**作者**：Levi Bieber, Liwei Wang, Juri Jatskevich, and Wei Li
**出处**：IEEE Access, vol. 11, pp. 4228–4241
**年份**：2023
**DOI**：10.1109/ACCESS.2023.3235272
**Zotero key**：5EF8STIQ
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：14 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：针对混合级联多电平换流器（HCMC：慢速主换流器 MC+交流级联全桥子模块 FBSM）实时仿真中器件多与电容串行计算瓶颈，本文以五电平混合换流器（H5LC，N_MC=1 嵌套 T 型 MC）为载体，提出通用等效模型（UEM）及 CPU/FPGA 联合实时仿真架构 [pdf:p1–p3 Fig.1–2]。

**H5LC 拓扑与阻断**：每相含 8 组定向开关 DS（T1–T4 额定 VDC/2，T5–T8 额定 VDC/4）、上下飞跨电容 FC（VDC/4）、共享极电容 PC（各 VDC/2）及 N 个 FBSM [pdf:p3 Table 1,Fig.2]。MC 经 7 态输出五电平；配 Δ 变压器与三次谐波注入，在 V1h≤0.62VDC 下将 FBSM 总压限于 VDC/8，等效子模块数较 H3LC、MMC 减 50%、94% [pdf:p3–p4 Fig.3]。控制含 PQ 外环、(α1,α2,V3h) 查表、PI 型 PC 均压与 FBSM 能量平衡、滞环 FC 均压（±10% 容差，交替选 MH1/2 或 ML1/2）与 NLC [pdf:p4–p5 Fig.3–4]。直流短路时两相 FBSM 仅阻断 VDC/4（低于 1.07VDC 峰值线压），靠双向晶闸管阀 BTV 与快速机械开关 FMS 旁路换流（两相全额定 1.07VDC，第三相 BTV 仅 VDC/8、FMS 可选）；清除后经 ACB 并联 Rcharge 充 PC，再导通 T7/T8 预充 FC [pdf:p5 Sec.II-C]、[pdf:p7 Sec.III-B]。

**UEM 与 CPU/FPGA 架构**：任意 Fig.1(a) 型 HCMC 化简为 8 个受控源（vPC,u/l 及三相 EM 内 vnom,j、vblk,j）、18 个二极管、8 个理想开关（S/FMS/充电）和 3 个 BTV [pdf:p5–p6 Fig.5–6]、[pdf:p8]。由闭锁 b（S≡b̄）与预充 E 切换正常/闭锁/预充，电容按欧拉法更新；推广至 H3LC 等需改 EM 内故障支路及电流式 [pdf:p5–p8 Sec.III]。在 OP5700（2 CPU+Virtex-7 FPGA）上，CPU 1 跑控制与 PC 均压，仅回采 15 个 FBSM 电压（0.5V 分辨率）；CPU 2 解 UEM 主网、算含除法项 iFC^fault/iFC^SC 并预乘常系数 TFPGA/C 免 FPGA 乘除法；FPGA 并行算 3×64 FBSM（Q12.30，2^-30V）、6 FC、2 PC 及均压排序 [pdf:p7–p8 Fig.7]、[pdf:p10]。每相 64 FBSM 取高 21 位拼排除位 p（Q13.9，2^-9），8 组串行寻极值（8tFPGA）加 3 级并行归约（3tFPGA），仅输出极值索引（延迟 11tFPGA，第 12tFPGA 触发开关）；流水线压周期至 TFPGA=8tFPGA（示例 80ns），单步投切 1 个 FBSM，并在 Nins,j 与 ∑si,j 异号时单步全相翻转 si,j=-si,j 应对 8 处极性翻转 [pdf:p8–p10 Fig.8–10]。

**边界与微差**：验证限于单端 600kV H5LC 对离线单核 DEM 对比；未报硬件 HIL/RCP 及其他 HCMC 实测，未报完整电气/PI 参数、FPGA 主频、DSP/BRAM、PCIe 延迟与定量误差 [pdf:p5]、[pdf:p11–p13]。微差：(1) Fig.6(a) 印 vFB,j^charge（式(10)–(11)为 vFC,j^charge），Fig.7 标 iPC,u/l^meas 与 (8)/(9)（正文 iconv,u/l^meas 与 (9)–(10)）[pdf:p6–p8]；(2) Fig.8 串行排序画 15 步（正文 8 步），p12 称 20-bit 致 FC 偏移（p8–p9 为 Q12.30、排序 21 位）[pdf:p8–p9]、[pdf:p12]；(3) Fig.14(b) 图注误印 DC-side current（实为 ia），Table 3 中 256 FBSM LUT 为 60.37%（正文 60.36%）[pdf:p12–p13]；(4) Sec.III-B/IV-D/IV-E/V-B 引用偏移（实为 Fig.3(f)、(28)、PC(23)–(24)/FC(25)–(26)、Figs.13–14）[pdf:p4]、[pdf:p7]、[pdf:p9–p12]。

## 2. 关键公式、实验配置与核心量化表

| 公式 | 表达式与条件 | 页 |
| :--- | :--- | :--- |
| (1)–(4) | V1h=(cosα1+cosα2)vDC/π；vFB,a*=v5LC,a*-V1h sinθ-V3h sin3θ；vFB,a(α1,2)=vDC/8(V1h≤0.62VDC) | [pdf:p3–p4] |
| (5)–(7) | Nins,a=round(vFB,a*/Vc)；vFB,j=sj·vc,j；di_comm^max/dt≈(VDC/8)/Lcomm(600kV,1mH≤75A/µs) | [pdf:p4–p5] |
| (8)–(12) | v(t+Δt)=v+iΔt/C；vnom,j=b̄(v5LC,j-vFB,j)Ē；vblk,j=b·vFB,j+E·vFC,j^charge；vc,i,j:(b̄Ēij+b\|ij\|)Δt·si,j/CSM | [pdf:p5–p6] |
| (13)–(26) | iPC,u=iDC-iconv,u；iPC,l=iDC+iconv,l；含 iFC^fault/iFC^SC/iFC^charge 与 PC/FC 递推 | [pdf:p6–p7] |
| (27)–(28) | τ=TCPU/TFPGA；pi,j=\|si,j\|⊕(Nins,j>0)⊕(ij>0) | [pdf:p9] |

**配置与工况**：实时 OP5700（RT-LAB v2019.1+Simulink 2018a），离线单核 Simulink/Simscape 2020b（DEM 保留 24 IGBT、FBSM 合单源），步长 50µs [pdf:p8]、[pdf:p11–p12]。600kV H5LC（64 FBSM/相共 192，100km π 电缆；初值 PC 300kV、FC 150kV）：正常 0.1s +0.9GW、0.4s -0.9GW（稳态 0.22–0.30s）[pdf:p10–p12 Fig.11–12]；故障 1.0s 中点短路 200ms，清除后 ~110ms（1.31s）极压回 300kV，1.36s FC 预充，1.435s 恢复 0.9GW，BTV 旁路致功率摆动 -2.45 至 1.25GW、相电流峰 8kA [pdf:p11–p12 Fig.13–14]。

**离线 1s 与实时 CPU2 耗时（Table 2；CPU1 均 2.40µs，CPU2 与 FBSM 数无关）** [pdf:p12–p13]：

| FBSM/相 | 10 | 20 | 64 | 100 | 200 | 300 | 1000 | CPU2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| UEM | 9.36s | 9.75s | 11.4s | 12.02s | 16.99s | 23.61s | 149.15s | 8.92µs(-34.5%) |
| DEM | 11.65s | 12.05s | 13.08s | 13.71s | 18.52s | 25.63s | 151.77s | 13.61µs |
| 提速 | 19.66% | 19.09% | 12.84% | 12.33% | 8.26% | 7.88% | 1.73% | — |

**Virtex-7 FPGA 资源（Table 3；料号与 DSP/BRAM 未单列）** [pdf:p13]：

| 资源 | 64 FBSM/相 | 256 FBSM/相 | Available |
| :--- | :---: | :---: | :---: |
| LUTs | 78,877(25.98%) | 183,292(60.37%) | 303,600 |
| Regs | 104,066(17.14%) | 168,080(27.68%) | 607,200 |
| MUX | 1,912(0.84%) | 5,128(2.25%) | 227,700 |
| DSP/BRAM | 未单列 | 未单列 | 未单列 |

## 3. 视觉与证据地图（逐页回查索引）

| 页 | 定位 | 要点 |
| :-: | :--- | :--- |
| [pdf:p1] | 首页、Sec.I | DOI、2023-01-09、UBC/OPAL-RT |
| [pdf:p2] | Fig.1 | HCMC、4L-NNPC、T-5LC、N_MC 级 MC |
| [pdf:p3] | Table 1、Fig.2、(1) | H5LC 单相电路与 7 态开关/电流表 |
| [pdf:p4] | (2)–(6)、Fig.3 | 三次谐波限幅、9 子图控制（漏(i)） |
| [pdf:p5] | Fig.4–5、(7)–(8) | FC 决策树、BTV/FMS、75A/µs、UEM |
| [pdf:p6] | Fig.6、(9)–(14) | EM 双源、取反横杠、Fig.6(a) 微差 |
| [pdf:p7] | (15)–(26)、Fig.7 | 放电/预充式、CPU/FPGA 框图微差 |
| [pdf:p8] | Sec.IV、Fig.8–9 | OP5700、15 路 PCIe、Q12.30、排序 |
| [pdf:p9] | (27)–(28)、Fig.10 | pi,j、Q13.9、80ns 流水线、开关机 |
| [pdf:p10] | Sec.IV-D–E、Fig.11 | 4 类投切、单步反相、±0.9GW 波形 |
| [pdf:p11] | Sec.V、Fig.12–13 | 平台、50µs、稳态与短路功率/iDC |
| [pdf:p12] | Fig.14、Table 2 | 短路 va/ia/vFC/vPC(微差)、耗时表 |
| [pdf:p13] | Table 3、Sec.VI–VII | CPU1 2.40µs、提速 34.5%、FPGA 资源 |
| [pdf:p14] | Ref.[20]–[24]、简历 | [20] H3LC、[24] FPGA 均压与简介 |
