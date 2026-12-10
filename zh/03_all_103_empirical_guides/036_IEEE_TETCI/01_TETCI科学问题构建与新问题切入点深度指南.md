# IEEE Transactions on Emerging Topics in Computational Intelligence（TETCI）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **71 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TETCI** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TETCI 专属领域问题基因与避坑红线

### `#36` IEEE Transactions on Emerging Topics in Computational Intelligence（TETCI）
- **基本定位与主办学会**：IEEE Computational Intelligence Society（CIS）创办的计算智能新兴交叉旗舰刊，在刊正常，对前沿热点和跨学科智能范式包容度高。
- **一句话看懂审稿人口味**：看重**“Emerging（新兴前沿性）”与计算智能三大支柱（神经网络、进化计算、模糊系统）的跨界融合**——例如大模型时代的可信/可解释/绿色计算智能、隐私联邦、具身与科学计算智能。
- **科学问题基因与高命中切入范式**：
  1. **新兴安全与可信计算智能**：后门攻防、机器遗忘（Machine Unlearning）、公平性、鲁棒性与不确定性量化。
  2. **跨学科新兴应用建模**：将计算智能引入智慧医疗、新能源、工业数字孪生、生物信息等新场景并提炼可迁移方法论。
  3. **多范式融合智能**：进化 + 神经（Neuroevolution）、模糊 + 深度表示、大模型 + 群体智能等跨支柱结合。
- **典型写作骨架与证据硬通货**：11–14 页；标准 AI 论文结构（含独立 `Related Work`、完整消融、参数敏感性分析、复杂度评估与开源链接）；审稿人期待在引言清晰论证“为什么这是一个真正的新兴前沿问题，而非老问题换皮”。
- **高频拒稿红线**：① 题目和方法都属于 10 年前的传统老问题，缺乏“Emerging”视角；② 纯应用案例报告，没有提炼出计算智能层面的方法论创新；③ 实验基线过旧。
- **近亲分流**：深理论神经网络去 **TNNLS**；广义 AI 及强调社会影响去 **TAI**；纯传统进化基准测试去 **TEVC**。

---

---

## 二、从全量无偏热点看 TETCI 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`learning`(40), `optimization`(28), `neural`(25), `network`(20), `evolutionary`(19), `information`(16), `image`(16), `graph`(16), `networks`(14), `computational`(13), `intelligence`(13), `multi-objective`(13), `architecture`(12), `classification`(12), `feature`(12)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Trajectory Tracking and Reinforcement Learning Based Obstacle Avoidance for a Cable-Driven Parallel Robot With Aerial-Ground Mobile Bases
  - IEEE Transactions on Emerging Topics in Computational Intelligence Publication Information
  - Guest Editorial: Neural Architecture Search and Large Machine Learning Models
  - LogicNAS: Multi-View Neural Architecture Search Method for Image Sequence Logic Prediction
  - Efficient DNN Knowledge Assessment in a Multi-Agent Teacher-Student DNN Environment
  - Cross-Modal Contrastive Diffusion Inversion With Learnable Conditioning Embedding for Image Attribute Manipulation
  - TLNet: Temporal Span Localization Network With Collaborative Graph Reasoning for Video Question Answering
  - EW2A: Evolutionary Window Attention Adaptation for Medical Image Segmentation
  - DartsNeXt: Bridging the Search-Evaluation Gap in Differentiable NAS With Router-Based Selection and Sequential Architecture
  - BAVDM: Behavioral-Pattern-Aware Value Decomposition for Multi-Agent Reinforcement Learning
  - A Survey on Model Compression for Transformer-Based Large Language Models
  - Multi-Task and Transfer Learning for Federated Learning Applications

---

## 三、TETCI “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **13.0 个**、定理覆盖率 **11.3%**、伪代码 **52.1%**、复杂度 **62.0%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **7.0 张**、表数中位 **5.0 张**、消融覆盖率 **33.8%**、开源代码 **46.5%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TETCI**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
