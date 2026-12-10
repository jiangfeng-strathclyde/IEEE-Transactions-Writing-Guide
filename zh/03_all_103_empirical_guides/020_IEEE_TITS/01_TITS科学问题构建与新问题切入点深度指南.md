# IEEE Transactions on Intelligent Transportation Systems（TITS）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **220 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TITS** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TITS 专属领域问题基因与避坑红线

### `#20` IEEE Transactions on Intelligent Transportation Systems（TITS）
- **基本定位与主办学会**：IEEE Intelligent Transportation Systems Society（ITSS）历史最久、覆盖面最广的**智能交通领域总旗舰**，在刊正常（原清单拼写 System，官方为 Systems）。
- **一句话看懂审稿人口味**：站位高于单车，覆盖**“人—车—路—云—网—城”全维度智慧交通系统**——从宏观城市路网时空预测、区域信号配时、网约车/货运多模式调度，到轨道/航空/海运智能交通与网联自动驾驶交互。
- **科学问题基因与高命中切入范式**：
  1. **城市级时空交通预测与因果异常诊断**：克服传感器缺失、节假日/事故突发事件、跨城零样本迁移下的路网速度/流量/OD 需求精准预测。
  2. **大规模混合交通控制与调度优化**：区域多路口强化学习信号配时、网联自动驾驶（CAV）与人类驾驶混合流平滑控制、低空城市空中交通（UAM）与多式联运调度。
  3. **全天候交通视觉与基础设施感知**：路侧全息感知、交通事件自动检测、车路协同数字孪生与交通安全风险预警。
- **典型写作骨架与证据硬通货**：12–15 页；普遍单设 `Related Work`；硬通货为**真实大规模城市交通数据集（如 METR-LA、PEMS、NYC Taxi、NGSIM、HighD、真实路网微仿真 SUMO/VISSIM）+ 多维交通工程指标（平均延误、排队长度、通行吞吐量、排放/能耗）+ 显著性消融与可扩展性分析**。
- **高频拒稿红线**：① 拿通用图时空网络在老掉牙的 PEMS04/08 上微涨 0.3% 却无任何交通物理机理（如基本图、波传播、路网因果）解释；② 仅在单十字路口或 2 条虚拟车道上验证交通控制策略。
- **近亲分流**：聚焦自动驾驶单车感知规控细节去 **TIV**；聚焦车联网无线通信去 **TVT**；聚焦通用时空数据挖掘去 **TKDE**。

---

---

## 二、从全量无偏热点看 TITS 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`learning`(64), `autonomous`(48), `traffic`(46), `control`(45), `detection`(40), `driving`(39), `prediction`(39), `vehicle`(33), `reinforcement`(31), `vehicles`(30), `network`(29), `intelligent`(25), `transportation`(23), `trajectory`(23), `deep`(21)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Forecast-PEFT: Parameter-Efficient Fine-Tuning for Pre-Trained Motion Forecasting Models
  - On the Tradeoff at Autonomous Intersections: Mobility Versus Sustainability
  - Proactive Personalized Car-Following Behavior Generation: A Lateral-Safety-Prior Approach Based on Inverse Reinforcement Learning
  - Electric Vehicle Fleet Routing Using Deep Reinforcement Learning With Graph Convolutional Networks and Attention
  - Balanced Decoding of Constructive Neural Solvers for Vehicle Routing Problems
  - Fast Background Construction and Accurate Filtering Method for Roadside LiDAR
  - Scanning the Issue
  - Adaptive Event-Triggered Formation Control of Autonomous Vehicles
  - Performance Monitoring-Based Fault-Tolerant Control for Vehicular Platoons: Unified Failure Accommodation and Multi-Level Recovery
  - MMGA: A Multi-Scale Multi-Layer Gated Attention Mechanism for Train Number Recognition
  - Table of Contents
  - Maritime Intelligent Transportation Systems in Extreme Weather: A Dual-Enhanced Deep Q-Network Approach for Dynamic Vessel Routing

---

## 三、TITS “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **15.0 个**、定理覆盖率 **13.2%**、伪代码 **37.3%**、复杂度 **53.2%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **10.0 张**、表数中位 **5.0 张**、消融覆盖率 **30.5%**、开源代码 **35.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TITS**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
