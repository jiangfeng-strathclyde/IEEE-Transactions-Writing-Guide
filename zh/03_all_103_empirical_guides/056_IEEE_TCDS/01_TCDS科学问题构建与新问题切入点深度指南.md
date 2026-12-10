# IEEE Transactions on Cognitive and Developmental Systems（TCDS）科学问题构建与新问题切入点深度指南

> **核心导读**：本手册结合工作区[`01_跨期刊科学问题构建与新问题切入总纲.md`](../../00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) 的八大母范式、本刊专属审稿红线，以及本目录实际入库的 **76 篇近年全文实证**与 **Crossref 近期全量无偏热点**，拆解如何在 **TCDS** 立出审稿人一眼点头的高含金量科学问题。

---

## 一、TCDS 专属领域问题基因与避坑红线

### `#56` IEEE Transactions on Cognitive and Developmental Systems（TCDS）
- **基本定位与主办学会**：IEEE CIS、RAS 与 CS 联合主办（前身 *IEEE Trans. on Autonomous Mental Development*），在刊正常，是**发育机器人、具身认知与脑启发学习**的专属权威阵地。
- **一句话看懂审稿人口味**：绝不是普通深度强化学习或计算机视觉期刊！TCDS 审稿人最核心的追问是：**“你的计算模型或机器人系统如何呼应生物大脑、婴儿/人类认知发育机制或神经心理学理论，实现开放式（Open-Ended）自主技能习得与认知涌现？”**
- **科学问题基因与高命中切入范式**：
  1. **发育机器人与开放式自主学习**：内在动机（好奇心/赋能）、具身语言-视觉-动作联合习得、工具使用涌现与零样本持续技能发育。
  2. **脑启发认知架构与记忆-推理机制**：海马体情景记忆与情景回放建模、预测编码（Predictive Coding）、注意力与社会认知（心智理论 Theory of Mind）计算模型。
  3. **面向发育障碍/人机陪伴的认知交互**：自闭症儿童辅助交互机器人、模仿学习与人机共同注意力（Joint Attention）建立。
- **典型写作骨架与证据硬通货**：11–14 页；引言与讨论必须**与认知科学/发育心理学/神经科学文献深度对话**；实验硬通货为**具身仿真或真实交互机器人（如 iCub/NAO/机械臂）上的开放式长期发育演化曲线 + 内部认知表征可解释性分析 + 与生物/人类发育现象的定性或定量呼应**。
- **高频拒稿红线**：① 纯工程刷榜深度学习模型，强行贴上“Cognitive”标签却与认知科学、神经机制或自主发育毫无关系；② 缺乏对模型内部认知演化过程的剖析。
- **近亲分流**：偏通用神经网络学习理论去 **TNNLS**；偏硬核机器人运动控制去 **T-RO**；偏情感识别心理学去 **TAFFC**。

---

---

## 二、从全量无偏热点看 TCDS 近年真实发文风向（2024–2026）

- **全量高频主题锚点**：`learning`(97), `information`(50), `cognitive`(46), `network`(41), `neural`(35), `developmental`(34), `reinforcement`(29), `spiking`(28), `brain`(26), `human`(26), `recognition`(26), `deep`(25), `networks`(22), `intelligence`(21), `eeg`(21)
- **全量近期真实发表题目抽样（Crossref 零偏差最新真刊）**：
  - Cinematic Memories: EEG-Based Decoding of Recall Using Naturalistic Stimuli
  - Sp-GCN: A Spectral-Domain Framework for Long-Horizon Trajectory Prediction With Reduced Error Accumulation
  - Information Complementary Enhancement for Spiking Neural Networks in Image Classification Problems
  - Robust Motor Decoding Using Distribution Alignment Without Recalibrating Intracortical Brain–Computer Interfaces
  - Biologically Inspired Visual Sparse Coding and Retinal Foveal-Peripheral Antagonistic Learning for Image Semantic Segmentation
  - IEEE Transactions on Cognitive and Developmental Systems Publication Information
  - Hierarchical Graph Dynamic Attention Actor–Critic Multiagent Reinforcement Learning for Large-Scale Complex Environments
  - MTNP-NAS: Multi-Task Neural Predictors for Evolutionary Neural Architecture Search
  - A Survey of Large Language Models for Perception and Measurement of Human Psychology
  - Towards Intuitive and Safe Physical Human–Robot Collaboration: An Uninstrumented Touchpad Interface Powered by Intrinsic Robot Tactile Sensing
  - IEEE Computational Intelligence Society Information
  - A Cortico-Cerebellar Dynamical Model of Motor Learning With Variable Decision Boundaries and Temporal Error-Driven Adaptation

---

## 三、TCDS “问题—方法—证据”硬核自检四问（动笔前必答）

1. **理论与物理锚点匹配度**：本刊实测公式中位 **8.5 个**、定理覆盖率 **2.6%**、伪代码 **25.0%**、复杂度 **31.6%**。你的核心科学问题是否具备与该数值匹配的形式化深度？
2. **证据形态匹配度**：本刊实测图数中位 **8.0 张**、表数中位 **4.0 张**、消融覆盖率 **17.1%**、开源代码 **32.9%**。你是否补齐了本刊最看重的生死证据（理论证明 / 多基准表 / 真实硬件或实测台架）？
3. **跨刊差异化检验**：对照上方近亲期刊分流提示，问自己一句——*“为什么这篇稿子必须发在 **TCDS**，而不是发在它的近亲期刊？”*
4. **避免伪问题**：确保你的核心创新不能被审稿人用一句话概括为“把现成模块 A+B 拼在一起跑了一个简单场景”。

---

## 四、合规说明：原论文全文摘录已按版权规范移除

> 为严格遵守学术出版版权规范，本公开仓库不包含受版权保护论文的大段原文摘录与作者邮箱。如需在本地科研环境中复现单篇范例摘录，可通过 `scripts/run_103_ieee_pipeline.py` 从合法开放获取源（HAL / EuropePMC / arXiv）本地生成。
