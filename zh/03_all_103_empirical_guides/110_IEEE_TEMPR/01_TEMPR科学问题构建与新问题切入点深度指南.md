# IEEE Transactions on Energy Markets, Policy and Regulation（TEMPR）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **9 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TEMPR** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TEMPR 专属领域问题基因与避坑红线

### `#110` IEEE Transactions on Energy Markets, Policy and Regulation（TEMPR）〔近年新刊〕
- **基本定位与主办学会**：IEEE PES 近年重磅创办的**能源市场、政策与监管专属旗舰新刊**，在刊（精准承接原分散在 TPWRS/TSG 中的电力市场与碳政策研究）。
- **一句话看懂审稿人口味**：**“严谨微观经济学/机制设计理论 + 真实电力物理网络约束 + 面向真实监管者与市场运营商的政策洞察”**！绝不是纯写宏观定性政策的文科综述，也不是忽略经济学激励相容的纯电网调度。
- **科学问题基因与高命中切入范式**：
  1. **高比例新能源下的电力市场机制重构**：零边际成本风光接入下的稀缺定价、容量市场、灵活性爬坡辅助服务、节点边际电价（LMP）拓展与跨省/跨国市场出清。
  2. **电-碳-绿证多市场耦合与博弈均衡**：双层优化/均衡约束数学规划（MPEC/EPEC）分析发电商策略报价、市场力监控与碳边界调节机制对电网脱碳的量化影响。
  3. **分布式能源聚合商、储能套利与监管实证**：虚拟电厂参与批发市场的激励相容（IC）与个体理性（IR）分配机制、配网过网费率设计及真实市场历史数据实证评估。
- **典型写作骨架与证据硬通货**：10–14 页；硬通货为**清晰的市场出清与博弈数学模型 + 经济学核心性质证明（激励相容、预算平衡、社会福利最优性）+ 真实电力市场历史数据（如 ERCOT、PJM、CAISO、Nord Pool、澳大利亚 NEM 或中国现货试点数据）定量政策情景模拟与明确监管建议**。
- **高频拒稿红线**：① 只有空洞宏观政策评论，缺乏定量市场模型或真实数据实证；② 经济定价模型完全无视电网输电阻塞、爬坡或电压等关键物理特性。
- **近亲分流**：纯物理电网潮流稳定去 **TPWRS**；偏用户侧微网物理运行去 **TSG**；偏企业技术研发管理去 **TEM**。

---

## 二、从全量无偏热点看 TEMPR 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`energy`(71), `markets`(47), `electricity`(36), `market`(32), `power`(30), `information`(24), `policy`(17), `storage`(16), `bidding`(14), `regulation`(14), `flexibility`(13), `renewable`(13), `authors`(12), `amp`(12), `society`(12)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Missing Money and Market-Based Adequacy in Deeply Decarbonized Power Systems With Long-Duration Energy Storage
  - Table of Contents
  - Optimizing Portfolio Bidding in Multiple Electricity Markets Based on Excess Return–Loss Ratio
  - IEEE Transactions on Energy Markets, Policy, and Regulation Information for Authors
  - IDSO-Managed Bid-Based Transactive Design for DER Participation in Wholesale Markets While Preserving T–D Interactions
  - Modeling Coincident Peak Pricing in Electricity Markets: Challenges and Peak Shaving Effectiveness
  - Price Consistency and Uplift in Wholesale Electricity Markets
  - Impact of Cross-Border Flow Forecast Alignment on Flow-Based Market Coupling Efficiency
  - Long-Term Trading Risk Management for Intra-Regional Market Operators With Participant Risk Preferences
  - IEEE Power &amp; Energy Society Information
  - Real-Time Multiregional Market-to-Market Congestion Management Through Exchange of Relief Cost Curve
  - Bidding Aggregated Flexibility in European Electricity Auctions

---

## 三、TEMPR “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **26.0 个**、定理覆盖率 **22.2%**、伪代码 **33.3%**、复杂度 **22.2%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **8.0 张**、表数中位 **4.0 张**、消融覆盖率 **0.0%**、开源代码 **11.1%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TEMPR**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
