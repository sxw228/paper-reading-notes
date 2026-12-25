# Toward Next-Generation AI Data Centers: Power Delivery Architecture Shifts, Emerging Technologies, and Challenges

**作者**：Sangwhee Lee, Rafal P. Wojda, Cheol-Hee Jo, Shuntaro Inoue, Pedro Ribeiro, Gui-Jia Su, Mostak Mohammad, Himel Barua, Nishanth Gadiyar, Praveen Kumar, Spencer Cochran, Subho Mukherjee, Whit Vinson, Vandana Rallabandi, Shajjad Chowdhury, Burak Ozpineci
**出处**：arXiv 预印本（arXiv:2606.25095v1 [eess.SY]，已投稿 IEEE）
**年份**：2026
**DOI**：10.48550/arxiv.2606.25095
**Zotero key**：SX3SWVWT
**卡片形态**：`P1 事实与证据索引卡`（源 PDF 物理页数：36 页）

> **使用边界声明**：本卡仅作真相索引，不包含对标评价或审稿批判；涉及版面说服力、立论评估或课题对标时，须回查下表对应源 PDF 页并另建研究线笔记。

## 1. 核心问题、方法机制与精确边界

**核心问题**：AI 训练与 Dennard scaling 终结预计使美数据中心用电增 ~3 倍（占全美~12%[5]），GPU 阶段切换引高 $di/dt$ [pdf:p1]。传统 48 V 机柜、480/400 V AC 及 LFT 受大电流与多级损耗制约 [pdf:p1–p3]。

**演进与模块**（IEC 60364：ELV≤50 V AC/120 V DC，LV≤1,000 V AC/1,500 V DC，MV>1,000 V AC/1,500 V DC [pdf:p2]）：
1. **Shift 1（机柜升压）→ LV-PDN/IBC**：PSU/BBU 解耦为 Sidecar 供 800 V 或 ±400 V DC [pdf:p3–p4]。LV-PDN 分三级（复用 48 V）、两级（LV-IBC 至 $V_{IB}$+VR；24–1.8 V，最优未定）及单级（LV-VR 直降亚 1 V，低占空比高损耗）[pdf:p6–p7]。高降压拓扑含 Buck 衍生（抽头/耦合电感、$L_{\text{comp}}$ 拓宽带宽的 TLVR、串联电容 Buck）[pdf:p8–p9]、Hybrid SC（级联、端接电感、Switch Tank；存电荷共享损耗与自启动难）[pdf:p9–p10] 与隔离类（正激、半/全桥、LLC、Sigma、DAB、NPC-DAB，配 ISOP、共芯耦合或磁解耦矩阵变压器与集成磁件）[pdf:p10–p13]，建议跨类混合 [pdf:p13–p14]。
2. **Shift 2（厂级 LV DC）**：集中 AFE 建 800 V、±400 V 或 ±750 V（线间 1,500 V）母线并直连 BESS，省 Sidecar 与 UPS 双级变换 [pdf:p4–p5]、[pdf:p14]。对比单双极（分裂副边 LFT 级联或均压器）[pdf:p14–p15] 及 IEC 60364-1 五接地（TT、TN-S、TN-C、TN-C-S、IT：TN-S 兼顾 EMC/安全；IT 容错首接地且兼容各 AC 接地，二次难测）[pdf:p14–p17]；瓶颈为断弧、SSCB 代价及标准空白 [pdf:p17]。
3. **Shift 3（中压直连）→ MV-SST**：MFT 替 LFT 直连 MV AC [pdf:p4–p5]、[pdf:p17–p18]。分非模块化（串联/Super-cascode 需均压与 SCFM——硅压接成熟而 SiC/UWBG 难复现；或 10–20 kV SiC）[pdf:p18–p19] 与模块化（CHB-ISOP 及 MMC 三构型：MV DC 级联、隔离 SM、全桥单级）[pdf:p19–p20]；难点含雷电/高 $dv/dt$ 绝缘、多层保护与容错 [pdf:p19–p22]。
4. **跨层集成**：监控平滑、800 V 热插拔、封装局放（避硅胶）与散热、液冷电热、数字孪生及 800 V EV 迁移 [pdf:p22–p25]。

**边界**：纯综述（235 文献），无自研实验/仿真 [pdf:p1]、[pdf:p26–p34]；依 IEC 60364/IEEE C62.82.1，未含成本、谐波与液冷流场；开放问题含 LV 隔离规范、最优 $V_{IB}$、LV DC 保护与交直流接地耦合、WBG SCFM、MV 绝缘标准及数字孪生 [pdf:p7]、[pdf:p16–p25]。

## 2. 关键公式、实验配置与核心量化表

**公式与配置**：无自建实验/仿真；矩阵变压器 4 式及 1 条定标律 [pdf:p7]、[pdf:p12–p13]：传统 $v_S=(N_S/N_P)v_P$，$i_S=(N_P/N_S)i_P$ [pdf:p12 Eq. (1)]；矩阵（$N_{\text{Core}}$ 单元原边串、副边磁解耦并）$v_{Sk}=N_S v_P/(N_{\text{Core}}N_P)$ [pdf:p12 Eq. (2)]，$i_{Sk}=(N_P/N_S)i_P$ [pdf:p12 Eq. (3)]，$i_S=\sum i_{Sk}=N_{\text{Core}}N_P i_P/N_S$（等效匝比 $N_{\text{Core}}N_P:N_S$）[pdf:p13 Eq. (4)]；开关损耗 $P_{\text{sw}}\propto V_B^3$（引 [42]）[pdf:p7]。

**Table I（ELV-PDN vs. LV-PDN）**[pdf:p7 Table I]

|Type of PDN|Conventional ELV-PDN|LV-PDN|
|---|---|---|
|In-rack bus voltage|ELV DC (e.g., 48 V)|LV DC (e.g., 800 V)|
|Power density|high|very high|
|EMI/EMC requirement|moderate|very high (higher voltage)|
|Transient dynamics|high|very high (higher rack power)|
|Voltage conversion ratio|moderate|very high|
|Galvanic isolation|optional|preferred|

**Table II（高降压比拓扑对比）**[pdf:p13 Table II]

|Class of topology|Buck-derived|Hybrid SC|Transformer-based|
|---|---|---|---|
|Efficiency|moderate|low (charge sharing loss)|high (soft-switching)|
|Power density|low|very high|moderate|
|Control performance|very high|low (fixed ratio)|moderate|
|Voltage conversion ratio|moderate|very high|high|
|Galvanic isolation|no|no|yes|

**文献量化规格**

|模块|引用数值与边界|定位|
|---|---|---|
|机柜/节能|48 V 100 kW >2 kA、1 MW ~20 kA；800 V 变比增 ~17 倍；Sidecar 800 kW–>1 MW；BBU 替 UPS 省电 ~10% [18]；48→1 V 年省 ~$500k [39],[40]|[pdf:p1]、[pdf:p3]、[pdf:p6–p7]|
|LV-IBC|ISOP LLC 800–12.5 V [105]；Hybrid SC+DAB 1,500–48 V [118]；PCB 矩阵变压器 >98.8% [112],[113]（密度未单列）|[pdf:p12–p14]|
|MV-SST|较 LFT 重/容降至 ~1/3 [145]–[149]；10–15 kV SiC（13.8 kV）、20 kV SiC IGBT；CHB-ISOP：Delta 13.2 kV–400 kW [176]、Hitachi 6.6 kV–350 kW [177]、[178] 13.2 kV–1 MVA（限测 200 kW）；单级 MMC 10 kV–400 V [189]|[pdf:p17–p19]|

**原稿微差**：① 正文述 Fig. 20 含 `equipment safety`/`protection` [pdf:p15–p16]，但雷达图实印 `personal safety`/`fault tolerance`/`EMC`/`fault current` 且缺 TN-C-S [pdf:p16 Fig. 20]；② p12 误印 `Fig. 11(b)`（实 11(a)）[pdf:p12]，p16 误引 `Fig. 16`（实 17）[pdf:p16]，Fig. 1 注 `PDB` 图面仅 `PDN` [pdf:p3]；③ 脚注误印 `S. Mukhuerjee`/`V. Rallbandi`（简历 `Subhajyoti (“Subho”) Mukherjee`/`Vandana P Rallabandi`），首页仅印 `arXiv:2606.25095v1` 无正式 DOI [pdf:p1]、[pdf:p35–p36]。

## 3. 视觉与证据地图（逐页回查索引）

|物理页|资产编号|展示内容|建议直看原页图的场景|
|---|---|---|---|
|[pdf:p1–p2]|首页、Sec. I–II|题名、16 作者、arXiv、IEC 分级|核元数据与声明|
|[pdf:p3–p6]|Fig. 1–5、Sec. II–III-A|传统架构、Shift 1–3、三种 LV-PDN|核 Sidecar/LFT|
|[pdf:p7]|Table I、Sec. III-A|ELV/LV-PDN 表、$V_{IB}$、$P_{\text{sw}}\propto V_B^3$|查 Table I 与隔离|
|[pdf:p8–p11]|Fig. 6–10、Sec. III-B–D|Buck 衍生、Hybrid SC、隔离/LLC/DAB|查 $L_{\text{comp}}$/DAB|
|[pdf:p12–p13]|Table II、Fig. 11–13、Eq. (1)–(4)|输出并联三构型、矩阵变压器、Table II|查磁解耦/Table II|
|[pdf:p14–p16]|Fig. 14–20、Sec. IV-A–B|单双极 DC、五接地与四轴雷达图|查 ESS/Fig. 20 微差|
|[pdf:p17–p20]|Fig. 21–23、Sec. IV-C–V-C|直流保护、SCFM、CHB-ISOP、MMC、绝缘|查 SCFM/样机边界|
|[pdf:p21–p25]|Fig. 24–25、Sec. V-C–VII|容错、监控、热插拔/封装/液冷/孪生/EV|核 Fig. 24–25|
|[pdf:p26–p36]|Sec. VII–VIII、Ref.、简历|结论、DOE 致谢、235 文献与作者简历|溯文献与拼写|
