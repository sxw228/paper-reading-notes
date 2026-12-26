# A Review on the Device-Level Real-Time Simulation of Power Electronic Converters: Motivations for Improving Performance

**作者**：Hao Bai, Chen Liu, Elena Breaz, Kamal Al-Haddad, and Fei Gao
**出处**：IEEE Industrial Electronics Magazine（March 2021，综述）
**年份**：2021
**DOI**：10.1109/mie.2020.2989834
**Zotero key**：TN8II5N7
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：16 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：综述电力电子器件级实时仿真（DLRTS）中非线性开关计算量与 ns 级暂态步长的矛盾，梳理开关模型、网络求解器与应用性能 [pdf:p1–p3]。CPU 受 PCIe 限制步长 >1 µs，FPGA 与 MPSoC 凭直连 I/O 及并行流水为主流；物理模型（Hefner、Kraus）因方程复杂且参数难辨识鲜用，现有 DLRTS 采用四类行为模型与三类求解器 [pdf:p2–p3]、[pdf:p7]、[pdf:p13]。

**四类开关模型** [pdf:p3–p8 Fig. 2]、[pdf:p8 Table 1]：
- **NBM**：按灵敏度将 IGBT 拆为阈值源、拖尾与 MOSFET 单元，仅后者经 N-R 迭代并叠加压降与拖尾修正；二极管用 Lauritzen 模型 [pdf:p3–p4 Fig. 3]。精度等同离线，迭代致 µs 延迟（1 µs/次、3 次共 3 µs；全桥 3.9–9.1 µs）及收敛风险 [pdf:p3]。
- **PLTM**：半桥解耦后按 IGBT 三区与二极管通断分 4 阶段线性化，状态机免迭代切换；计寄生、步长 50 ns，须解耦且资源高 [pdf:p3–p5 Fig. 4]。
- **CFM**：离线波形标幺化存 LUT，按稳态值缩放（可用多项式据门极电阻、电流与结温修时间）[pdf:p4]、[pdf:p6 Fig. 5]。简捷低资源、至 12.5 ns，非测点有误差、通用性弱且测量繁琐。
- **QTM**：系统层 µs 解网，器件层据稳态值 ns 生成暂态不反哺网解 [pdf:p4–p7 Fig. 6]。含 DDM（手册折线与损耗反推，10 ns，缺拖尾寄生）、HRQTM（线性指数分段流水，5 ns，适 <20 ns，略杂散电感并加重系统层）、改进 HCM（静态块+一阶 RC，100 ns，不适 <200 ns）[pdf:p5–p6]。

**三类求解器** [pdf:p7–p14 Fig. 7]、[pdf:p14 Table 2]：
- **等效分块（NTT、SSN）**：子电路戴维南聚合降阶，全局隐式同步求解后回代，保精度稳定，不缩开关单元且不解暂态 [pdf:p7–p9 Fig. 8]。
- **延时解耦（TLM、VIC、EIM、MRM）**：借延时化状态量为独立源并行求解，适 <100 ns，需定制且有失稳风险 [pdf:p8]。含 TLM（stub 离散、串 ΔL 构 link）、VIC（上步 V-I 互馈）、EIM（前向欧拉或 2·Δt 并行）、MRM（分速率离散并做极点校核）[pdf:p8–p12 Fig. 9–11]。
- **预测求解器**：借 CFM 预测值以单位电阻诺顿等效构建恒定导纳全局方程，免解耦迭代且稳定，限 CFM、延迟随开关数陡增且资源高于延时解耦 [pdf:p4]、[pdf:p12–p13 Fig. 12]。

**精确边界**：引 50 篇文献，Table 3 汇 15 篇 18 组案例 [pdf:p13–p16]。前置条件：NBM 限 µs 小电路 [pdf:p3]；QTM 需稳态时间常数远大于暂态且不改网解精度 [pdf:p6]；多片扩展需高速板间通信 [pdf:p13]。未报告项：无原创实验；Table 3 未报芯片型号、资源占比、主频、字长及误差，[6] 未报 LUT 与 FF、[45] 未报 No.N [pdf:p14 Table 3]；宽禁带（SiC、GaN）、多物理域及退化故障仅展望 [pdf:p15]。

## 2. 关键公式、实验配置与核心量化表

**核心公式（内嵌框图）**：NBM [pdf:p4 Fig. 3]：G_C=C/Δt，I_CeqC=G_Cv_C^(t-Δt)，g_vge=∂i_mos/∂v_ge，g_vc'e=∂i_mos/∂v_c'e，I_moseq=i_mos-g_vgev_ge-g_vc'ev_c'e，G_(N×N)^(k)v_N^(k+1)=I_eq^(k)(N=2)，v_ce=v_c'e+V_on，i_c=i_mos+i_cg+i_tail。PLTM [pdf:p5 Fig. 4]：P1–2 V_d≈R_on^DI_L+V_on^D，P3–4 I_d=KV_Lrr，放大区 i_mos=k(v_ge-V_th)，饱和区 V_on^I、R_on^I。NTT [pdf:p9 Fig. 8]：R_Csm=Δt/C_sm，V_a(eq)^Ap=ΣV_sm(eq)^Ap，R_a^Ap=ΣR_sm^Ap。TLM、CFM [pdf:p10 Fig. 9]：Z_L=2L/Δt，v_L^i(t)=-v_L^r(t-Δt)，Z_C=Δt/(2C)，v_A^i(t)=v_B^r(t-Δt)，v_B^i(t)=v_A^r(t-Δt)，Z_lk(L)=L/Δt，i_c1,c2=LUT(p.u.)·i_arm。EIM [pdf:p12 Fig. 11]：i_L(t)=i_L(t-Δt)+(Δt/L)v_L(t-Δt)，v_C(t)=v_C(t-Δt)+(Δt/C)i_C(t-Δt)，i_Cp=i_dc-i_S1-i_S3-i_S5，i_Cn=i_dc-i_S4-i_S6-i_S2，v_LA=v_4-v_7。预测求解器 [pdf:p13 Fig. 12]：R_eq^nli=1，通 i_c=v_ce+I_com^nli、断 v_ce=i_c-I_com^nli，x_unk=Mx_pre+NI_com^nli=PI_com^li+QI_com^nli。

**原稿微差（无原创实验）**：QTM 文记 R_S、V_S [pdf:p5] 而 Fig. 6(b) 记 R_on、V_on，Fig. 6(c) HCM On 绘 G_off、I_off，Off 绘 G_on、I_on [pdf:p7]；Fig. 3 图标 RCD Snubber 而注释断路器 [pdf:p4]；Fig. 9(a) 电容 Stub 印 v_L^i(t)=v_L^r(t-Δt)，Fig. 9(b) 印 Z_lk(C)=C/Δt [pdf:p10]；Fig. 12 蓝框印 (Q-N)I_com^nli=Mx_pre-PI_com^nli（文末项 I_com^li），绿框印 Nodal Volatge [pdf:p13]。

**核心量化表（Table 3 [pdf:p14]；N、S 为节点、开关数；F=FPGA，MP=MPSoC，F-MP=FPGA-MPSoC，Pr=Predictive；*合并变步长；原图核准）**：

|文|变换器|模型|硬件|求解器|N;S|网;暂步长|LUT;FF;DSP|
|---|---|---|---|---|---|---|---|
|[25]|HVdc断路器|NBM|F|VIC|4;1|3µs;3µs|14,471;6,502;106|
|[26]|二极管全桥|NBM|F|Nodal|5;4|3.9–9.1µs*|51,043;32,678;344|
|[23]|Boost+2L|PLTM|F|EIM|12;8|50ns;50ns|63,556;47,284;330|
|[6]|NPC-IM|CFM|F|MRM|13;12|10µs;12.5ns|—;—;40|
|[28]|3φ 5L MMC|CFM|F|TLM|54;48|500ns;500ns|233,238;134,064;966|
|[29]|1φ 55L MMC|CFM|F|NTT+VIC|220;1|15µs;500ns|51,533;41,889;458|
|[30]|NPC PMSM|CFM|F|Pr|13;12|200ns;200ns|125,418;98,601;998|
|[30]|3φ 5L MMC|CFM|F|Pr|54;48|500ns;500ns|582,115;211,466;2,140|
|[45]|3 MMCs|CFM|F-MP|MRM|—;2|20µs;200ns|253,798;452,780;2,490|
|[22]|3φ 5L MMC|DDM|F|NTT|54;48|10µs;10ns|180,447;157,735;130|
|[22]|3φ 9L MMC|DDM|F|NTT|102;96|10µs;10ns|315,931;294,554;236|
|[32]|17L CSDM|DDM|MP|NTT|246;240|3.9µs;10ns|212,960;160,610;970|
|[31]|3φ 65L MMC|DDM|F-MP|NTT+TLM|774;768|3.36µs;10ns|596,000;543,000;3,824|
|[33]|FIBC|HRQTM|F|EIM|8;4|500ns;5ns|62,737;56,539;162|
|[33]|3φ 5L MMC|HRQTM|F|EIM|54;8|1µs;5ns|104,574;92,600;388|
|[34]|FCEV总成|HRQTM|F|EIM|12;11|685ns;5ns|91,698;102,556;704|
|[35]|电磁轨道炮|HCM|SoC|TLM|21;11|2.5µs;100ns|123,404;55,698;237|
|[36]|3φ+1φ 17L|HCM|MP|NTT+TLM|295;20|25µs;100ns|200,167;180,895;908|

## 3. 视觉与证据地图（逐页回查索引）

|页|资产与章节|核心内容与直看场景|
|---|---|---|
|[pdf:p1]|题名、导言|原题、作者、DOI、2020-12-14|
|[pdf:p2]|Acronyms、Fig. 1|23缩写、CPU>1µs与开关宏模型|
|[pdf:p3]|Fig. 2、NBM、PLTM|模型树、NBM(1、3µs；3.9–9.1µs)、PLTM(50ns)|
|[pdf:p4]|Fig. 3、CFM、QTM|NBM拆分、离散线性化与N-R(N=2)|
|[pdf:p5]|Fig. 4、DDM|PLTM解耦、4阶段波形与电路|
|[pdf:p6]|Fig. 5、HRQTM、HCM|开关时间、CFM流、HRQTM(5ns)、HCM(100ns)|
|[pdf:p7]|Fig. 6、NTT|QTM双层与三子型、符号微差|
|[pdf:p8]|Table 1、Fig. 7|6模型优缺点、求解器树与TLM|
|[pdf:p9]|Fig. 8、TLM、VIC|MMC NTT 5步流程、ΔL解耦、VIC|
|[pdf:p10]|Fig. 9(a)–(d)|TLM Stub、Link式及MMC实例|
|[pdf:p11]|Fig. 10、EIM、MRM|VIC框图、MMC解耦与2·Δt并行|
|[pdf:p12]|Fig. 11、MRM、Pred|EIM前向欧拉与逆变器接口式|
|[pdf:p13]|Fig. 12、App|预测求解器消元(微差)、平台权衡|
|[pdf:p14]|Table 2、Table 3|求解器优缺点、18组指标(核页图)|
|[pdf:p15]|Conclusion、Bio|高功率与SiC、GaN驱动及展望|
|[pdf:p16]|Ref [6]–[50]|参考文献题录与DOI|
