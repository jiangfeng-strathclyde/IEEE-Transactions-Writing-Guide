# IEEE Transactions on Electron Devices（TED）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **80 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TED** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TED 专属领域问题基因与避坑红线

### `#7` IEEE Transactions on Consumer Electronics（TCE）
- **基本定位与主办学会**：IEEE Consumer Technology Society（CTSoc）核心旗舰，在刊正常，近年聚焦智能家居、边缘消费 AI、车载座舱、健康可穿戴与元宇宙消费硬件。
- **一句话看懂审稿人口味**：**“能否装进普通消费者买得起的量产电子产品里？”** 审稿人看重在极严苛的**BOM 成本、电池续航、端侧轻量化算力、隐私合规与用户直观体验**下解决真实消费电子痛点。
- **科学问题基因与高命中切入范式**：
  1. **端侧智能消费终端与超轻量 AI**：面向智能电视/音响/手机/XR 眼镜的端侧模型压缩、实时画质/音质增强与低功耗唤醒。
  2. **智能家居物联网、消费级健康与车机交互**：多设备无缝互联安全认证、无感居家养老健康监测、座舱多模态语音/手势交互系统。
  3. **消费电子低功耗硬件与隐私保护**：消费级边缘联邦学习、抗侧信道支付/认证硬件与高能效电源/显示驱动。
- **典型写作骨架与证据硬通货**：9–12 页；硬通货为**清晰消费产品应用场景界定 + 真实嵌入式/消费级硬件平台部署实测（如树莓派、Jetson Nano、手机 SoC、商用 MCU 上的实测延迟/内存/毫瓦功耗）+ 对比现有商用或学术方案表**。
- **高频拒稿红线**：① 拿动辄几十亿参数、需要多张 A100 跑的纯通用云端深度学习论文硬贴“Consumer Electronics”标签（高频 Desk Reject！）；② 脱离具体消费电子终端与成本约束。
- **近亲分流**：重移动系统网络感知去 **TMC**；重底层芯片电路设计去 **TCAS-I / TVLSI**；重工业产线去 **TII**。

---

### `#52` IEEE Transactions on Circuits and Systems I: Regular Papers（TCAS-I）
- **基本定位与主办学会**：IEEE Circuits and Systems Society（CASS）核心旗舰长文正刊（与 JSSC、TCAS-II 并称电路界顶流），在刊正常，覆盖模拟、射频、混合信号、电源管理、数字电路、非线性动力学与电路理论。
- **一句话看懂审稿人口味**：**“电路与系统级原创深度 + 严密电路小信号/噪声/稳定性解析推导 + 压倒性综合优值（FoM）量化对比！”** 无论是流片实测芯片（Silicon Measurement）还是极具理论突破的后仿真（Post-Layout Simulation）/非线性电路数学理论，都要把电路底层物理与权衡讲透。
- **科学问题基因与高命中切入范式**：
  1. **高精度模拟/混合信号与射频集成电路**：超低功耗 ADC/DAC、亚皮秒抖动 PLL、高能效 PMIC/DC-DC 芯片、宽带 LNA/PA 与感存算混合电路。
  2. **高速数字/通信基带与信号处理电路**：极化码/LDPC/后量子密码低延迟高吞吐硬件架构、近似计算与高能效 DSP 核。
  3. **非线性电路、忆阻器与混沌系统理论**：忆阻神经网络硬件电路、复杂同步动力学与抗物理攻击硬件安全电路（PUF/TRNG）。
- **典型写作骨架与证据硬通货**：10–14 页；极少独立 Related Work（常在引言和文末大型 `Comparison Table` 中与近 5 年 JSSC/ISSCC/TCAS-I 论文逐项硬刚）；硬通货为**完整晶体管级电路原理图 + 噪声/增益/带宽/稳定性解析公式 + 芯片显微照片（Die Photo，流片实测极度加分！）或工艺角 PVT/蒙特卡洛后仿结果 + 标准化 FoM 对比总表**。
- **高频拒稿红线**：① 模拟/射频电路仅跑理想原理图前仿（无寄生版图后仿、无 PVT/蒙特卡洛失配分析、无流片实测）；② 对比表里故意遗漏近 3 年 JSSC/TCAS-I 先进指标；③ 纯软件算法无任何电路架构或硬件综合落地。
- **近亲分流**：5 页单点快报去 **TCAS-II**；专攻 AI 芯片电路去 **TCASAI**；纯数字 VLSI 系统去 **TVLSI**；纯器件物理去 **TED**。

---

### `#57` IEEE Transactions on Circuits and Systems II: Express Briefs（TCAS-II）
- **基本定位与主办学会**：IEEE CASS 著名**高速短篇快报旗舰**，在刊正常，以**严格 5 页篇幅、极高信息密度和快速审稿周期**闻名电路界。
- **一句话看懂审稿人口味**：**“一针见血的单点精巧电路或系统创新！”** 没有废话铺垫——引言半页直击痛点，2 页把精妙的新电路拓扑/补偿技术/硬件架构公式讲透，2 页给出扎实仿真或流片实测与 FoM 对比表。
- **科学问题基因与高命中切入范式**：
  1. **关键模拟/电源/射频子模块精巧改良**：带隙基准超低温漂补偿、LDO 瞬态响应增强、电荷泵效率提升、高精度比较器失调消除。
  2. **紧凑数字/信号/控制算法硬件加速**：低面积 FIR/FFT/密码/编解码硬件技巧、精简事件触发非线性电路控制。
- **典型写作骨架与证据硬通货**：**严格 ≤5 页**（超页几乎直接退回）；无独立 Related Work；硬通货为**极其清晰的电路原理图 + 核心性能推导公式 + 工艺角/蒙特卡洛验证（或流片实测）+ 紧凑醒目的 State-of-the-Art 对比表**。
- **高频拒稿红线**：① 试图把 12 页庞杂系统硬塞进 5 页导致推导跳跃、细节不可复现；② 创新过于微小且指标甚至落后于已有基准；③ 超出 5 页篇幅红线。
- **近亲分流**：需要完整长篇推导与大系统验证去 **TCAS-I**；大芯片数字架构去 **TVLSI**。

---

### `#60` IEEE Transactions on Biomedical Circuits and Systems（TBioCAS）
- **基本定位与主办学会**：IEEE CASS 与 EMBS 联合主办的**生物医学集成电路与微系统绝对第一顶刊**，在刊正常。
- **一句话看懂审稿人口味**：**“电路极限功耗/微伏级噪声性能 × 严苛生物安全性与真实生物体接口验证”**！芯片不仅要省电（微瓦级）、低噪声（微伏级输入参考噪声），更要扛得住**电极-组织界面阻抗漂移、运动伪影、生物体散热温升限制（<1°C）与人体电磁安全标准（SAR）**！
- **科学问题基因与高命中切入范式**：
  1. **植入式脑机接口与闭环神经调控芯片**：高通道密度（百/千通道）超低噪声神经信号采集 AFE、片上尖峰压缩/癫痫实时检测解码、电荷平衡安全电刺激器。
  2. **可穿戴/无感生物传感与电化学微系统**：高共模抑制比（CMRR）干电极 ECG/EEG/EMG 前端、阻抗谱/生物荧光/微流控 CMOS 传感芯片。
  3. **植入式无线供能（WPT）与人体内高速低功耗通信**：跨组织超声/感应/人体耦合（HBC）能量与数据同步传输电路。
- **典型写作骨架与证据硬通货**：10–13 页；硬通货为**真实流片芯片（Die Photo + 完整电路图 + 噪声谱密度/CMRR/NEF/PEF 实测指标）+ 生理盐水/仿体/离体组织或动物/人体在体实测验证（In-vitro / In-vivo Validation）+ 与最新 JSSC/ISSCC/TBioCAS 的 FoM 对比表**。
- **高频拒稿红线**：① 纯软件生物信号 AI 分类算法，没有任何电路或硬件系统设计（应投 JBHI/TBME）；② 芯片设计忽略电极失调电压、生物安全电荷平衡或组织温升约束；③ 仅有理想电路仿真无流片或板级生物实测。
- **近亲分流**：纯生医信号软件算法去 **TBME / JBHI**；纯脑机康复范式实验去 **TNSRE**；通用非生医芯片去 **TCAS-I**。

---

### `#77` IEEE Transactions on Very Large Scale Integration (VLSI) Systems（TVLSI）
- **基本定位与主办学会**：IEEE CASS、CS 与 SSCS 三大学会联合旗舰，在刊正常，是**大规模数字集成电路、SoC 架构、存储电路与硬件安全芯片**的核心高地。
- **一句话看懂审稿人口味**：围绕硅片三大铁律 **PPA（Performance 性能、Power 功耗、Area 面积）** 展开！无论你做 AI/密码/视觉加速器、近阈值 SRAM、存算一体宏单元还是硬件木马防护，审稿人必查你的**晶体管/RTL 综合、版图布局布线（PnR）后的真实 PPA 与能效比（TOPS/W）**。
- **科学问题基因与高命中切入范式**：
  1. **领域定制数字 VLSI 架构与存算一体**：稀疏/量化大模型与边缘视觉加速器、SRAM/ReRAM/MRAM 存内计算宏电路、片上网络（NoC）与 Chiplet 互联接口。
  2. **超低功耗数字电路与存储可靠性**：近阈值/亚阈值抗工艺波动电路、高密度低漏电 SRAM 单元、抗软错误容错触发器与近似算术电路。
  3. **硅片级硬件安全与测试**：轻量级 PUF/TRNG、抗功耗侧信道加密核（Masked AES/PQC）、逻辑锁定与硬件木马检测电路。
- **典型写作骨架与证据硬通货**：10–14 页（另有短文 Briefs）；硬通货为**详细微架构/数据流图 + 工业级标准工艺库（如 28nm/22nm/7nm CMOS）综合与布局布线（Synopsys DC/ICC2 或 Cadence Genus/Innovus）后仿 PPA 数据，若含流片芯片实测更具决定性优势**，并严格按统一工艺节点归一化对比（Technology Scaling Normalization）。
- **高频拒稿红线**：① 与不同工艺节点（如拿自己 7nm 去比别人 65nm）直接比功耗面积却不做工艺归一化分析；② 仅停留在 Python/C++ 行为级估算而无真实 RTL 综合或电路级仿真。
- **近亲分流**：纯 EDA 工具软件算法去 **TCAD**；通用计算机体系结构微架构去 **TC**；专攻 AI 电路协同去 **TCASAI**；模拟射频电路去 **TCAS-I**。

---

### `#78` IEEE Transactions on Components, Packaging and Manufacturing Technology（TCPMT）
- **基本定位与主办学会**：IEEE Electronics Packaging Society（EPS）绝对第一旗舰，在刊正常，随着摩尔定律放缓与 Chiplet/2.5D/3D 先进封装爆发，TCPMT 地位空前提升。
- **一句话看懂审稿人口味**：**“后摩尔时代芯片怎么堆、怎么连、怎么散热、怎么不断裂！”** 审稿人看重**多物理场耦合（热—力学应力翘曲—高频电磁—电迁移）的深度物理建模与真实封装工艺/可靠性试验实证**。
- **科学问题基因与高命中切入范式**：
  1. **2.5D/3D 异构集成与 Chiplet 先进封装**：硅中介层（Interposer）、TSV 硅通孔、混合键合（Hybrid Bonding）、扇出型晶圆级封装（FOWLP）的翘曲控制与微凸点电迁移可靠性。
  2. **高功率 AI 芯片/功率模块先进热管理**：片上微通道嵌入式液冷、双面烧结散热、相变材料与热界面材料（TIM）低热阻设计及稳态/瞬态热阻建模。
  3. **封装材料、焊点疲劳与微电子制造工艺**：无铅焊料/纳米银烧结热循环疲劳寿命模型、高频玻璃基板（Glass Core Substrate）互连工艺。
- **典型写作骨架与证据硬通货**：9–12 页；硬通货为**精细多物理场有限元仿真（ANSYS/COMSOL 热-力-电耦合）+ 真实封装样品制备与表征（SEM 显微截面、红外热像仪温升分布、热循环/跌落可靠性威布尔统计、VNA 互连实测）**。
- **高频拒稿红线**：① 仅有简单几何传热或力学有限元仿真，既无解析物理洞察又无真实加工样片或权威实验数据校核；② 工艺参数与现代工业封装制程脱节。
- **近亲分流**：专攻高速通道眼图与电源分配网络（SI/PI）去 **TSIPI**；晶圆厂前端制造工艺控制去 **TSM**；芯片级器件可靠性去 **TDMR**。

---

### `#79` IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems（TCAD）
- **基本定位与主办学会**：IEEE Council on Electronic Design Automation（CEDA）与 CASS 合办的**全球 EDA（电子设计自动化）领域无可争议第一顶刊（CCF-A）**，与 DAC、ICCAD 齐名。
- **一句话看懂审稿人口味**：**“用极致的组合优化算法、形式化方法、物理建模或 AI，把超大规模百万/亿门级芯片设计自动化推向极限！”** 审稿人看重算法在**工业级超大电路网表基准上的质量提升（PPA/线长/时序违例/验证完备性）与运行时间加速比**。
- **科学问题基因与高命中切入范式**：
  1. **物理设计自动化与先进工艺约束**：超大规模芯片布局（Placement）、布线（Routing）、时钟树综合、3D IC/Chiplet 协同规划与光刻可制造性（OPC/DFM）。
  2. **高层次综合（HLS）、逻辑综合与 AI for EDA**：面向 AI 加速器与 FPGA 的自动设计空间探索（DSE）、GPU 加速并行 EDA 引擎、大语言模型辅助 RTL 生成与形式验证。
  3. **形式化验证、测试与嵌入式/CPS 系统级综合**：模型检验、等价性验证、汽车/安全关键嵌入式系统实时调度与可验证综合。
- **典型写作骨架与证据硬通货**：12–14 页；必设严谨问题形式化、算法伪代码与复杂度分析；硬通货为**权威 EDA 工业竞赛基准套件（ISPD、ICCAD Contest、EPFL、IWLS、OpenROAD 真实电路网表）+ 与最新冠军开源/学术工具正面对比 + 运行时间与最终布局布线后 PPA 指标**。
- **高频拒稿红线**：① 仅在几十个门的小玩具电路上验证算法，无法扩展到十万/百万单元级工业网表；② AI for EDA 论文只预测代理特征却未接回真实商用/开源 EDA 流程验证最终时序与布线合法性（DRC-clean）。
- **近亲分流**：芯片硬件电路本体设计去 **TVLSI / TCAS-I**；器件物理 TCAD 载流子仿真去 **TED**；通用体系结构去 **TC**。

---

### `#96` IEEE Transactions on AgriFood Electronics（TAFE）〔近年新刊〕
- **基本定位与主办学会**：IEEE CASS 联合 Sensors Council、RAS 等多学会近年新创办的**农业与食品全价值链电子硬件专属旗舰**，在刊，精准服务智慧农业、食品安全与可持续发展国家战略。
- **一句话看懂审稿人口味**：绝不收“拿个普通 CNN 跑 PlantVillage 叶片分类”的纯软件水文！TAFE 的灵魂是 **`Electronics`（电路、低功耗传感器、边缘硬件、无线供能节点、光谱/阻抗/超声无损检测仪器与农田机器人电子系统）**，且必须能扛住**田间高湿、温差、泥土与超低成本部署**的现实考验！
- **科学问题基因与高命中切入范式**：
  1. **精准农业超低功耗传感与无电池物联网**：土壤墒情/养分原位电化学传感前端、植物电生理/可穿戴叶面柔性电子贴片、太阳能/土壤微生物燃料电池能量采集电路。
  2. **农产品与食品品质快速无损检测电子系统**：便携式近红外/太赫兹/介电谱/电子鼻硬件集成电路、冷链智能保鲜 RFID 标签与边缘实时分选硬件。
  3. **智慧温室、畜牧与农田机器人感知电子**：耐恶劣气候的农机多传感融合硬件、牲畜健康可穿戴监测项圈电子系统。
- **典型写作骨架与证据硬通货**：9–13 页；硬通货为**完整电子电路/传感器/嵌入式硬件系统设计 + 功耗/成本/精度/抗环境干扰定量指标 + 真实农田、温室或真实食品样本实地测试数据**。
- **高频拒稿红线**：① 纯计算机视觉深度学习识别公开植物/水果照片，通篇无电路、传感器或硬件系统贡献（直接 Desk Reject！）；② 仅有实验室理想模拟，缺乏真实农产品/土壤/田间实测。
- **近亲分流**：纯精密通用仪器计量去 **TIM**；纯野外农林机器人导航控制去 **T-FR**；纯通用消费终端去 **TCE**。

---

### `#101` IEEE Transactions on Circuits and Systems for Artificial Intelligence（TCASAI）〔近年新刊〕
- **基本定位与主办学会**：IEEE CASS 牵头联合 CEDA、SSCS、CIS 等顶尖学会于近年重磅创办的**AI 专用电路与硬件系统新旗舰**，在刊（热度极高，直击大模型端云芯片浪潮）。
- **一句话看懂审稿人口味**：专门承接**“算法—架构—电路—器件跨层协同的 AI 硬件突破”**！审稿人既懂芯片电路（SRAM/RRAM CIM、低比特量化运算单元、光计算/神经形态电路），又懂现代 AI 工作负载（LLM Transformer、Diffusion、GNN、SNN、具身智能），看重**真实大模型/视觉精度与芯片能效（TOPS/W）、吞吐量、面积效率的协同跃升**。
- **科学问题基因与高命中切入范式**：
  1. **面向大模型与生成式 AI 的专用电路与架构**：克服内存墙的存内计算（CIM/PIM）宏观架构、动态稀疏/KV-Cache 压缩硬件电路、INT4/FP4/二值混合精度张量核。
  2. **神经形态与超低功耗边缘 AI 芯片**：事件驱动脉冲神经网络（SNN）混合信号电路、片上在线学习/微调硬件电路、传感-存算一体化芯片（In-Sensor Computing）。
  3. **AI 芯片可靠性、安全与自动化协同设计**：抗非理想器件漂移（阻变电导漂移/ADC 量化噪声）的电路-算法联合训练与验证。
- **典型写作骨架与证据硬通货**：10–14 页；硬通货为**清晰的软硬协同设计方法 + 真实流片实测或先进工艺版图后仿/FPGA 原型数据（主频、面积、功耗、TOPS/W、TOPS/mm²）+ 真实主流 AI 基准精度损失评估 + 与最新 ISSCC/JSSC/TCAS-I AI 芯片的综合对比表**。
- **高频拒稿红线**：① 纯软件剪枝量化算法，完全没有电路/硬件微架构实现与真实 PPA 评估；② 仅在 MNIST/CIFAR-10 上测个玩具 MLP 加速器，与现代 AI 工作负载严重脱节。
- **近亲分流**：传统非 AI 模拟/射频电路去 **TCAS-I**；通用数字 VLSI 与存储去 **TVLSI**；纯 EDA 算法去 **TCAD**。

---

### `#106` IEEE Transactions on Signal and Power Integrity（TSIPI）〔近年新刊〕
- **基本定位与主办学会**：IEEE EPS、EMC-S 与 MTT-S 联合创办的**高速信号完整性（SI）与电源完整性（PI）专属旗舰新刊**，在刊（随 AI 算力集群 112G/224G PAM4 互连与千瓦级 GPU 供电需求暴涨而成为刚需刊）。
- **一句话看懂审稿人口味**：锚定**“超高速数字比特流与超大电流电源在封装、中介层、PCB 和连接器里不失真、不串扰、不压降！”** 审稿人看重高精度电磁/电路建模、快速通道仿真算法与**真实 VNA 矢量网络分析仪 S 参数/示波器眼图实测校核**。
- **科学问题基因与高命中切入范式**：
  1. **超高速互连信道建模与均衡（SI）**：112/224 Gbps PAM4 SerDes、UCIe Chiplet 高密度短距互连的插损、回损、串扰、纤维编织效应建模与 ML 辅助快速统计眼图分析。
  2. **高电流低电压电源分配网络（PI）**：AI 芯片垂直供电（VPD）、芯片-封装-主板协同 PDN 阻抗优化、同步开关噪声（SSN）与去耦电容布局智能优化。
  3. **电磁兼容（EMC）与多物理场高速互连**：高速封装辐射抑制、热-电耦合信号退化与高效全波电磁降阶建模。
- **典型写作骨架与证据硬通货**：9–13 页；硬通货为**全波电磁仿真（HFSS/CST）校核 + 真实测试板/封装载板实测数据（S 参数幅相曲线、时域反射 TDR、实测眼图张开度/误码率 BER 或 PDN 阻抗曲线）**。
- **高频拒稿红线**：① 仅做低速电路分析或纯通用电磁天线设计（无高速数字 SI/PI 痛点）；② 缺乏电磁全波基准对比或实测板级验证。
- **近亲分流**：偏封装热机械制造工艺去 **TCPMT**；偏射频微波功放/滤波器去 **TMTT**；偏片上芯片电路去 **TCAS-I**。

---

### `#112` Journal of Technology Computer Aided Design（JTCAD）〔历史旧刊归档〕
- **基本定位与状态核验**：1990 年代末 IEEE Electron Devices Society / CEDA 试行的全电子化半导体工艺与器件仿真（Technology CAD）早期网络期刊，**已停止独立运作/归入历史归档，不可作为现代目标刊投稿**。
- **现代替代路由**：半导体工艺与器件物理 TCAD 建模仿真请投 **`#86` IEEE TED（电子器件）** 或 **`#90` IEEE TSM（半导体制造）**；集成电路设计与自动化 EDA 算法请投 **`#79` IEEE TCAD**。

---

## 二、从全量无偏热点看 TED 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`sub`(83), `gan`(31), `mosfets`(28), `transistors`(26), `gate`(26), `modeling`(24), `devices`(23), `reliability`(18), `electron`(17), `degradation`(17), `hemts`(16), `effect`(16), `investigation`(16), `power`(15), `voltage`(15)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Modeling of Interpixel Blooming Over the Complete Pixel Operating Cycle in CMOS Image Sensors
  - Bottom Electrode Interface Engineering for Leakage Current Control in SrTiO <sub>3</sub> -Based MIM Capacitor via Ar Plasma Pretreatment
  - Enhanced-Performance GaN p-i-n Betavoltaic Cell Through Epitaxial Quality Improvement and Intrinsic-Layer Thickness Optimization
  - High-Performance P-Channel Transistors With Sputtered Te-Se/TeO <sub>2</sub> Heterojunction
  - 2026 End-of-Year Editorial Thanks to T-ED Reviewers and Editors!
  - Monolithic 3-D Integration of IGZO/Si Hybrid SRAM--DRAM Memory for Last-Level Cache Applications
  - An Equivalent Circuit Model for Folded-Waveguide Traveling-Wave Tubes and Its Nonlinear Beam--Wave Interaction Analysis
  - High-Speed, Energy-Efficient, and High Information Density Spin-Wave Reservoir Computing Based on an Expandable Reconfigurable Array
  - Metallic Nanograting-Driven Ultrahigh-Performance Ga <sub>2</sub> O <sub>3</sub> Solar-Blind Photodetector
  - A Charge-Based Compact Model for p-GaN HEMTs Down to Cryogenic Temperatures
  - Effect of Surface Passivation on Surface Recombination in Perovskite Solar Cells Using Analytical Simulation
  - W-Band High-Power EIK With Horizontally Diverging Sheet-Beam and Width-Varying Circuit

---

## 三、TED “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **6.5 个**、定理覆盖率 **0.0%**、伪代码 **0.0%**、复杂度 **2.5%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **9.0 张**、表数中位 **1.0 张**、消融覆盖率 **0.0%**、开源代码 **1.2%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TED**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
