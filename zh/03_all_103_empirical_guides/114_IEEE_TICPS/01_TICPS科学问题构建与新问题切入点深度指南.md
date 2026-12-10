# IEEE Transactions on Industrial Cyber-Physical Systems（TICPS）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **2 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TICPS** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TICPS 专属领域问题基因与避坑红线

### `#114` IEEE Transactions on Industrial Cyber-Physical Systems（TICPS）〔近年新刊〕
- **基本定位与主办学会**：IEEE Industrial Electronics Society（IES）重磅创办的**工业信息物理系统（ICPS）专属旗舰新刊**，在刊（精准对接工业 4.0/5.0 与工业数字孪生）。
- **一句话看懂审稿人口味**：聚焦**“工业物理过程（控制/装备/制造/能源）与信息空间（计算/通信/AI/安全）的深度双向闭环耦合”**——不是单写一个工业算法，也不是单写一个通信协议，而是要证明**信息层与物理层之间的相互影响与协同优化**。
- **科学问题基因与高命中切入范式**：
  1. **工业数字孪生与虚实闭环调控**：高保真物理-数据融合数字孪生体构建、实时状态同步与预测性闭环工艺优化。
  2. **工业 CPS 信息物理安全与韧性**：针对工控网络（SCADA/PLC/时间敏感网络 TSN）的隐蔽虚假数据注入（FDI）/重放攻击检测、物理水印与韧性恢复控制。
  3. **工业边云协同、时间敏感网络与自主制造单元**：工业确定性低时延网络-控制联合设计、工业大模型与多智能体柔性制造协同。
- **典型写作骨架与证据硬通货**：11–14 页；硬通货为**清晰的“信息层—物理层”耦合架构与数学模型 + 硬件在环（HIL）/工业测试床（如 PLC/工业总线/微网或产线实验台）闭环实测验证**。
- **高频拒稿红线**：① 只做纯物理底层控制或纯软件数据挖掘，看不出“Cyber-Physical 双向耦合机制”；② 缺乏真实工业协议、实时约束或物理测试床验证。
- **近亲分流**：广义工业大数据与 IIoT 应用去 **TII**；传统工业电力电子硬件去 **TIE**；产线调度效率科学去 **T-ASE**。

---

---

## 二、从全量无偏热点看 TICPS 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`cyber-physical`(84), `control`(50), `industrial`(39), `attacks`(33), `detection`(26), `distributed`(24), `learning`(22), `power`(21), `optimization`(16), `attack`(16), `digital`(16), `event-triggered`(15), `reinforcement`(14), `energy`(14), `microgrids`(13)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Embodied Intelligence for Power Systems Inspection and Maintenance: A Safety-Governed Closed-Loop Perspective
  - Reinforcement Learning-Based Dynamic Threshold Estimation for Cyber-Resilient Secondary Control of AC Microgrids Under False Data Injection Attacks
  - Differentiable Min–Max MHE-MPC for Uncertain Industrial Cyber-Physical Systems
  - A Preference-Aware Data Augmentation and DNN Optimization Framework for Multi-Stage DoS Detection in Power SCADA Systems
  - Funnel-Based Surrounding Control for Underactuated USVs With Performance and Safety Constraints
  - Secure State Estimation for AUVs via T-N-L Observer With an Improved Adaptive Approach and Zonotopic Analysis
  - Resilient Monotonic Tracking Control for Nonlinear MIMO Cyber-Physical Systems With Application to Four-Tank Processes
  - Wavelet Coherence-Based Anomaly Detection and Isolation in Industrial Control Systems
  - Resilient Asynchronous Event-Triggered Impulsive Control for Networked Markov Jump Systems Under Hybrid Cyber-Attacks
  - Resilient Time-Varying Containment Formation Control Over Cooperative-Competitive Networks Under Denial-of-Service Attacks
  - Event-Triggered Consensus of Multi-Agent Systems via Observation and Truncated Prediction
  - Distributed Adaptive Observer-Based Security Control of Power Buffers in DC Microgrids Under Hybrid Attacks

---

## 三、TICPS “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **18.5 个**、定理覆盖率 **0.0%**、伪代码 **100.0%**、复杂度 **50.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **14.5 张**、表数中位 **3.5 张**、消融覆盖率 **0.0%**、开源代码 **0.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TICPS**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
