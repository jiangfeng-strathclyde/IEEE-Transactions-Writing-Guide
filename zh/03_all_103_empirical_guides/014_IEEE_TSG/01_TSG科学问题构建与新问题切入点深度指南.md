# IEEE Transactions on Smart Grid（TSG）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **220 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TSG** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TSG 专属领域问题基因与避坑红线

### `#14` IEEE Transactions on Smart Grid（TSG）
- **基本定位与主办学会**：IEEE PES 牵头多学会共建的**智能电网领域世界第一旗舰**，在刊正常，精准聚焦配用电侧、微电网与电网数字化交互革命。
- **一句话看懂审稿人口味**：突出**“Smart（双向互动、分布式协同、信息物理深度融合）”**——相比 TPWRS 偏传统高压主网，TSG 更爱**主动配电网、交直流微电网、虚拟电厂（VPP）、产消者（Prosumer）点对点交易、EV 车网互动（V2G）与智能电网网络攻击防御**。
- **科学问题基因与高命中切入范式**：
  1. **主动配电网与微电网分布式协同控制**：三相不平衡配网电压/无功控制、孤岛/并网平滑切换、分布式一致性二次控制与黑启动韧性恢复。
  2. **需求侧响应、虚拟电厂与点对点（P2P）能源交易**：考虑用户行为不确定性与配网潮流安全约束（DistFlow）的去中心化产消者博弈与隐私保护竞价。
  3. **智能电网信息物理安全与态势感知**：高级量测体系（AMI）窃电检测、隐蔽虚假数据注入攻击（FDIA）防御、基于 PMU/μPMU 的配网拓扑辨识。
- **典型写作骨架与证据硬通货**：11–14 页；常将综述融入引言；硬通货为**真实配网物理约束建模（必须校核节点电压越限与线路热稳定，而非忽略物理潮流！）+ IEEE 标准配网算例（IEEE 33/69/123 节点不平衡馈线）或实时数字仿真（RTDS/OPAL-RT）验证**。
- **高频拒稿红线**：① 做微网/P2P 交易/需求响应却**完全忽略配电网物理潮流方程与电压约束**（秒拒！）；② 做电网攻击检测只跑个黑盒分类器，未揭示攻击如何绕过传统残差检测（BDD）的物理机理。
- **近亲分流**：高压大电网输电级稳定与调度去 **TPWRS**；纯能源市场宏观政策监管去 **TEMPR**；风/光/氢单体并网去 **TSTE**。

---

---

## 二、从全量无偏热点看 TSG 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`power`(76), `distribution`(72), `control`(62), `learning`(60), `energy`(57), `networks`(45), `microgrids`(43), `distributed`(39), `smart`(31), `detection`(30), `load`(30), `considering`(28), `grid`(26), `attacks`(25), `network`(25)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - A Spatiotemporal Information Extraction-Based FDI Attack Detection and Data Recovery Architecture for Wind Power Prediction Systems
  - Robust Observer-Enhanced Resilient Control of Grid-Following <i>LCL</i> Inverters Under Cyber Sensor Attacks
  - A Behavioral-Strategic Market Mechanism for Energy Sharing: Integrating LLM-Driven Bounded Rationality With Regulatory Optimization
  - Enhancing Resilience of Power Distribution Systems Under Cyber-Physical Hybrid Attacks: A Coordinated Localization and Restoration Strategy With Feeder Automation
  - Distributed Resilient Power Control Strategy Against Data Injection Attacks in Wind Farms
  - Beyond Energy Trading: AI-Enhanced Peer-to-Peer Energy Bartering
  - Infrequent Control of Thermostatically Controlled Loads for Fast Power System Services
  - Cost-Aware Detection and Mitigation of Charge Manipulation Attacks in Electric Vehicle Aggregations
  - Reconnection-Time-Optimal Fractional-Chaotic SIR-Gossip Control for Resilient Microgrid Islanding and Reconnection
  - Learning a Unified Feasibility--Cost Interface for Heterogeneous Flexible Resources
  - Fuzzy Deep Reinforcement Learning-Based Space–Air–Ground Integration for Electric Power Emergency Communication
  - Microgrid Under-Frequency Load Shedding Strategy Integrating LMC-Shapley Value and Knowledge Distillation

---

## 三、TSG “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **24.0 个**、定理覆盖率 **41.4%**、伪代码 **45.9%**、复杂度 **45.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **8.0 张**、表数中位 **3.0 张**、消融覆盖率 **2.7%**、开源代码 **16.8%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TSG**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
