# IEEE Transactions on Industrial Informatics（TII）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **150 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TII** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TII 专属领域问题基因与避坑红线

### `#13` IEEE Transactions on Industrial Informatics（TII）
- **基本定位与主办学会**：IEEE Industrial Electronics Society（IES）工业信息学第一旗舰，在刊正常，审稿极快、影响力极高，是**工业 AI、IIoT 与智能制造**的首选顶刊。
- **一句话看懂审稿人口味**：**“信息与智能技术赋能真实工业系统（Information & AI for Industry）”**——要求篇幅高度精炼（常规控制在 10 页内超页费高），直击工业现场痛点（小样本、强噪声、跨工况、隐私孤岛、实时控制延迟、可解释性），并证明工程可落地性。
- **科学问题基因与高命中切入范式**：
  1. **工业装备智能故障诊断与预测性维护**：跨负载/跨设备迁移故障诊断、零样本/小样本未知故障识别、联邦工业诊断与可解释根因定位。
  2. **工业物联网（IIoT）、边缘计算与确定性网络**：工业低时延边缘推理卸载、时间敏感网络（TSN）调度、工业视觉表面缺陷高速在线检测。
  3. **工业大模型、数字孪生与工控安全**：面向产线排程/工艺优化的工业知识图谱与大模型、工控系统异常入侵检测。
- **典型写作骨架与证据硬通货**：10–12 页；常设精炼 `Related Work`；硬通货为**真实工业现场数据或权威工业测试台验证（如多工况轴承/齿轮箱/产线视觉/工业控制测试床）+ 推理延迟与资源占用（边缘部署可行性）+ 强基线消融**。
- **高频拒稿红线**：① 通用 CV/NLP/ML 算法硬套一个“Industrial”标题却完全不体现工业约束（实时性、小样本、噪声、安全可靠）；② 仅在过于简单的公开数据集（如原始凯斯西储 CWRU 99.9% 饱和集）上刷点。
- **近亲分流**：偏纯机电/电力电子硬件实测波形去 **TIE**；偏虚实闭环 CPS 架构去 **TICPS**；偏计量精度与传感器误差溯源去 **TIM**。

---

---

## 二、从全量无偏热点看 TII 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`industrial`(32), `control`(31), `learning`(29), `detection`(22), `network`(18), `prediction`(14), `reinforcement`(14), `fault`(14), `energy`(13), `neural`(12), `deep`(11), `power`(10), `optimization`(10), `fusion`(10), `nonlinear`(9)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Universal Context Entropy Model for Point Cloud Geometry Compression Across Diverse Scenes
  - Self-Supervised Pretraining for Integrated Prediction and Planning of Automated Vehicles
  - Adaptive Temporal Partitioning for Communication-Efficient Consensus in Nonlinear Multiagent Systems
  - Modular Safety-Certified Collision Avoidance for Nonholonomic Vehicles in Cluttered Polygonal Obstacle Environments
  - IEEE Industrial Electronics Society Publication Information
  - Human Trajectory Generation in High-Density Spaces via a Dual Knowledge-Driven Diffusion Model
  - The $\lambda$-Spectrum of Dynamical Network Markers for Multiscale Early Warning and Industrial Covariance Fingerprinting
  - ASDA: An Autonomic Self-Defense Agent for Cyber-Resilient Offshore Wind Software-Defined Industrial Networks
  - <i>Siia:</i> Secure Industrial IoT Architecture for HTTPS Communication Over LoRa Using TLS
  - Asynchronous Ensemble Deep Reinforcement Learning for Inverter-Based Volt-Var Control in Partially Observable Distribution Networks
  - Detection Method of Vehicle Wheel Alignment Parameters Based on Over Constrained Feature Tetrahedra in Optical Field
  - CGenMARL: Constraint-Aware Generative Multiagent Reinforcement Learning for Power Distribution System Restoration

---

## 三、TII “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **12.0 个**、定理覆盖率 **17.3%**、伪代码 **44.0%**、复杂度 **59.3%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **8.0 张**、表数中位 **4.0 张**、消融覆盖率 **20.7%**、开源代码 **20.0%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TII**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
