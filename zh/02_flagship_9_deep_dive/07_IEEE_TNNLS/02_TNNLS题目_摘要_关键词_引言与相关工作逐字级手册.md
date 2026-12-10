# IEEE TNNLS 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标均来自 ``07_IEEE_TNNLS/corpus_stats/corpus_summary.json`` 对 **220 篇已核验 2024–2026 年 IEEE TNNLS 全文**的逐篇解析统计，并结合 ``exemplars_digest.txt`` *(公开版略)* 与 ``verbatims.txt`` *(公开版略)* 中的标杆原文逐字提炼而成。

---

## 第一部分：题目（Title）——9.5 词精炼公式与 6 大起名范式

一篇优秀的 TNNLS 题目必须在 **2 秒内**向审稿人传达两个核心信号：**你要攻克什么学习系统难题/任务** + **你的核心学习机制/理论抓手是什么**。对比应用工程期刊，**TNNLS 的题目明显更短、更凝练、更具学理质感！**

### 1. 精确字数统计（n = 220）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 4 词 | 6.9 词 | **8 词** | **9.5 词** | 9.8 词 | **11 词** | 14 词 | 19 词 |

- **黄金铁律**：把题目严格控制在 **8–13 个英文实词**（靶心 **9–11 词**，双栏排布约 **1.5–2 行**，干净利落；超过 15 词显得拖沓，少于 5 词多为纯理论命题或宏大综述）。
- **冒号使用率**：**51.4%（113/220 篇）** 带有冒号 `:`（恰好过半，说明 TNNLS 既有鲜明的“模型缩写名+冒号”现代 AI 文化，也保留了大量“无冒号直述”的经典理论与方法传统）。

### 2. 220 篇实证总结出的“6 大 TNNLS 起名范式”

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（全部来自本库 220 篇） | 适用流派与场景 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **模型缩写名 + 冒号 + 完整说明** | **79 篇 (35.9%)** | `[Acronym]: [核心学习机制] for [任务/问题]` | • `TransXNet: Learning Both Global and Local Dynamics With a Dual Dynamic Token Mixer for Visual Recognition` (16词)<br>• `EmT: A Novel Transformer for Generalized Cross-Subject EEG Emotion Recognition` (10词)<br>• `MSFlow: Multiscale Flow-Based Framework for Unsupervised Anomaly Detection` (8词)<br>• `TCJA-SNN: Temporal-Channel Joint Attention for Spiking Neural Networks` (8词) | **流派 A 首选**（深度学习架构、图网络、联邦/异常检测/SNN 框架，便于同行记忆与引用） |
| **2** | **方法/机制 + `for` + 任务/领域** | **66 篇 (30.0%)** | `[核心学习方法/算子/理论] for [具体学习任务]` | • `Learning Self-Growth Maps for Fast and Accurate Imbalanced Streaming Data Clustering` (11词)<br>• `Variational Graph Generator for Multiview Graph Clustering` (7词)<br>• `Permutation Equivariant Graph Framelets for Heterophilous Graph Learning` (8词)<br>• `Exploiting Scale-Variant Attention for Segmenting Small Medical Objects` (8词) | **流派 A/B 通用**！尤其适合不强造缩写、突出**数学原理或核心算子**的方法论文 |
| **3** | **双段冒号结构（非缩写名）** | **34 篇 (15.5%)** | `[核心主题/反思]: [副标题/范围/核心方案]` | • `Partial Differential Equations Meet Deep Neural Networks: A Survey` (9词)<br>• `A Survey of Attacks on Large Vision–Language Models: Resources, Advances, and Future Trends` (14词)<br>• `When Heterophily Meets Heterogeneous Graphs: Latent Graphs Guided Unsupervised Representation Learning` (11词) | **旗舰综述**、或**跨领域碰撞/反思型**研究（如“当异配遇上异构图”） |
| **4** | **任务 + `via / with` + 核心机制** | **22 篇 (10.0%)** | `[核心学习目标] via/with [原理性机制/理论保证]` | • `Communication-Efficient Split Learning via Adaptive Feature-Wise Compression` (7词)<br>• `Forgettable Federated Linear Learning With Certified Data Unlearning` (8词)<br>• `Distilling Reasoning Ability From Large Language Models With Adaptive Thinking` (10词)<br>• `Retrieval-Augmented Few-Shot Medical Image Segmentation With Foundation Models` (8词) | 当你的**学习任务或约束**极具吸引力、且核心机制一语中的时效果极佳 |
| **5** | **无介词直述复合名词** | **10 篇 (4.5%)** | `[精准限定词 + 核心理论/任务名词]` | • `Copula Density Neural Estimation` (4词)<br>• `Reservoir Kernels and Volterra Series` (5词)<br>• `Power Characterization of Noisy Quantum Kernels` (6词)<br>• `Robust Multivariate Time Series Forecasting Against Intraseries and Interseries Transitional Shift` (11词) | **流派 B（理论/数学分析/统计估计）极简霸气风格** |
| **6** | **概念/探索/反思宣言式** | **9 篇 (4.1%)** | `Toward / Rethinking / Exploring [核心学习命题]` | • `Rethinking Spectral Graph Neural Networks With Spatially Adaptive Filtering` (9词)<br>• `Toward Quantum Federated Learning` (4词)<br>• `Exploring Dynamic Transformer for Efficient Object Tracking` (7词) | **反思旧范式（Rethinking）**或**开辟新前沿（Toward）**类高辨识度论文 |

### 3. 题目格式与逐字避坑规范（IEEE CIS 官方标准）
1. **Title Case 大小写铁律**：所有实词及长度 **≥4 个字母**的介词/连词（如 `With`、`From`、`Against`、`Through`、`Toward`）首字母必须大写；冠词（`a, an, the`）和短介词/连词（`in, on, of, for, to, via, and`）小写；**但冒号 `:` 后第一个词无论长短永远大写**！
2. **绝不滥用空洞自夸词**：慎用 `A Novel and Effective Method for...`、`Improved`、`High-Performance`；用具体的学习机制词替换（如把 `Improved GNN` 换成 `Spatially Adaptive Filtering` 或 `Permutation Equivariant Graph Framelets`）。若题目用了 `Efficient` / `Fast` / `Certified` / `Robust`，正文必须给出对应复杂度证明、加速比、认证界或扰动实验铁证！
3. **禁止中式直译与结尾句号**：绝不使用 `Study on...`、`Research on...`；题目末尾绝不加句号 `.`。

---

## 第二部分：摘要（Abstract）——198 词黄金体量与逐句目的图谱

在 IEEE TNNLS 中，摘要必须是一段**自包含、无引用 `[1]`、无复杂多行公式、首次出现缩写必写全称**的单一自然段微型论文。

### 1. 217 篇 TNNLS 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数（黄金靶心）** | 均值 | Q3 | P90 | 实证解读 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 148 词 | **172 词** | **198.0 词** | 200.9 词 | **227 词** | 256 词 | **最佳靶心：180–230 词**（IEEE TNNLS 审稿与出版界极其偏好 200 词左右的精炼摘要，忌超过 250–260 词！） |
| **总句数** | 6 句 | **7 句** | **9.0 句** | 8.9 句 | **10 句** | 12 句 | **最佳靶心：8–10 句**，平均每句约 21–24 词 |
| **摘要末句附代码 URL 比例** | — | — | **24.9%** | — | — | — | 约 **1/4** 直接在摘要末尾放 GitHub 链接（全篇正文+摘要总开源率达 **52.3%**）；流派 A 强烈推荐放在摘要末句加分！ |
| **摘要写量化数字的特殊规律** | — | — | **仅 1.8% 含强量化提升表达*** | — | — | — | *实证发现*：与 CV 顶会满屏堆百分比不同，大量 TNNLS 摘要更倾向于在有限 200 词内讲透**核心学习痛点 + 理论性质（如收敛/等变/梯度恒等）+ 多基准全面超越结论**；当然，若你在 ImageNet / MVTec AD 等顶级公认基准上有震撼战绩（如 `MS-ResNet` 76.02% / 482 层、`MSFlow` 99.7% AUROC、`TransXNet` 84.6%），用 1 句凝练点出极具说服力！ |

### 2. 逐句级解剖：217 篇 TNNLS 摘要的“每一句话到底承担什么功能？”

基于 `corpus_summary.json` 中对 **217 篇 TNNLS 摘要从 `S1` 到 `S_last` 的逐句角色统计**，还原出命中率最高的 **“9 句黄金架构”**（精简版可压缩至 7–8 句）：

| 句位 | 这一句话的核心目的 | 217 篇实证主导角色占比 | TNNLS 高频地道句首模板（直接套用！） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定学习领域背景与核心价值** | **66.8% (145/217)** 为领域背景与任务重要性；18.9% 切入现有范式 | • `Graph neural networks (GNNs) / Federated learning (FL) / Spiking neural networks (SNNs) have attracted significant attention in...`<br>• `Despite the rapid progress of [Paradigm], [Core Limitation] severely restricts...`（背景+痛点合一） |
| **S2** | **交代现有主流范式 & 抛出现实痛点/挑战** | **52.1% (113/217)** 交代现有范式；**36.4% (79/217)** 直接转折给痛点 | • `However, most existing methods [rely on ideal assumption X / ignore Y], which inevitably leads to [Failure].`<br>• `While numerous techniques emphasize [A], they still struggle with [B] due to [Root Cause].` |
| **S3** | **深化第 2 个痛点根因 OR 正式提出本文总方案** | **43.3%** 进入技术机理/理论结果；**30.9%** 深化痛点；**24.4%** 提出本文方案 | • `To address this issue / these challenges / these limitations, in this paper/article, we propose [MethodName], a [core characterization] framework for [Task].`（**`In this paper, we`** 出现 42 次、`To address this issue/challenges/issues` 合计 26 次，为全库绝对第一高频句首！） |
| **S4** | **展开核心技术机制 1（直击痛点 1）或承接方案总览** | **58.1% (126/217)** 技术机制/理论结果；28.6% 方案总览 | • `Specifically, we first [design / formulate / construct] a [Module/Mechanism 1] to [exact mathematical or structural operation], thereby [solving Root Cause 1].` |
| **S5** | **展开核心技术机制 2（直击痛点 2）** | **59.4% (129/217)** 技术机制/理论结果 | • `Furthermore, we design a [Module/Mechanism 2] to [couple / regularize / adaptively fuse] ...`<br>• `Additionally, we introduce a [Loss / Strategy] that [key function].` |
| **S6** | **展开理论背书（定理/收敛/等变/复杂度）或机制 3** | **61.8% (134/217)** 技术机制/理论结果（**S4–S6 是全摘要的硬核方法与理论腹地！**） | • `Theoretically, we prove that [MethodName] achieves [gradient norm equality / certified unlearning / convergence guarantee / permutation equivariance] with [O(·) complexity].`<br>• `Furthermore, we develop an efficient [alternating optimization] algorithm with proven convergence...` |
| **S7** | **收束方法整体收益 或 开启实验验证** | **55.8%** 机制/理论收尾；**15.7%** 开启实验验证 | • `Consequently / Thus, [MethodName] enables [holistic capability, e.g., training up to 482 layers without degradation].` |
| **S8（倒数第 2 句）** | **多基准实验验证与核心战绩** | 倒数第 2 句实验验证占比升至 **32.3% (70/217)** | • `Extensive experiments on [N] benchmark datasets demonstrate that [MethodName] consistently outperforms state-of-the-art methods [in accuracy, robustness, and efficiency].`<br>• `Experimental results show that [MethodName] achieves [key metric/gain]...` |
| **S9（末句）** | **代码开源链接 OR 领域意义升华 / 补充验证** | **28.6%** 实验结果、**24.9% (54/217)** 代码/资源链接、**12.0%** 意义升华 | • `The source code is publicly available at https://github.com/xxx/xxx.`<br>• `We believe our [framework/findings] will provide strong support for further exploration of [Field].` |

### 3. 真刊逐句解剖示范：`MS-ResNet`（`TNNLS_205`，2024，238 词，9 句——流派 A + B 融合天花板！）

> - **【S1 背景+宏观痛点】** *Despite the rapid progress of neuromorphic computing, inadequate capacity and insufficient representation power of spiking neural networks (SNNs) severely restrict their application scope in practice.*（1 句直接点破全领域最大焦虑！）
> - **【S2 现有范式与忽视的盲区】** *Residual learning and shortcuts have been evidenced as an important approach for training deep neural networks, but rarely did previous work assess their applicability to the characteristics of spike-based communication and spatiotemporal dynamics.*（精准戳出“机械照搬 ANN 残差”的盲区！）
> - **【S3 根因诊断】** *In this paper, we first identify that this negligence leads to impeded information flow and the accompanying degradation problem in previous residual SNNs.*（把失败现象与根因钉死！）
> - **【S4 提出方案 + 理论定理背书（绝杀句！）】** *To address this issue, we propose a novel SNN-oriented residual architecture termed MS-ResNet, which establishes membrane-based shortcut pathways, and further prove that the gradient norm equality can be achieved in MS-ResNet by introducing block dynamical isometry theory, which ensures the network can be well-behaved in a depth-insensitive way.*（**架构创新 + 数学定理证明无缝融合在 1 句话里，TNNLS 审稿人看这一句就想给 Accept！**）
> - **【S5 理论带来的突破性结果】** *Thus we are able to significantly extend the depth of directly trained SNNs, e.g., up to 482 layers on CIFAR-10 and 104 layers on ImageNet, without observing any slight degradation problem.*
> - **【S6 实验设定广度】** *To validate the effectiveness of MS-ResNet, experiments on both frame-based and neuromorphic datasets are conducted.*
> - **【S7 硬核标杆战绩】** *MS-ResNet104 achieves a superior result of 76.02% accuracy on ImageNet, which is the highest to our best knowledge in the domain of directly trained SNNs.*
> - **【S8 呼应领域核心优势（能耗）】** *Great energy efficiency is also observed, with an average of only one spike per neuron needed to classify an input sample.*
> - **【S9 学术意义收束】** *We believe our powerful and scalable models will provide a strong support for further exploration of SNNs.*

*(补充参考纯流派 A 示范：`TNNLS_211 MSFlow`，214 词，10 句——S1–S4 铺垫无监督异常检测与归一化流潜力 → S5 抛出“异常尺寸不可预测变化”痛点 → S6–S7 介绍非对称并行多尺度流 + 差异化聚合策略 → S8–S9 亮出 3 个基准及 MVTec AD 99.7% / 98.8% / 97.1% 战绩 → S10 给出 GitHub 代码链接，同样堪称教科书！)*

---

## 第三部分：关键词（Index Terms）——IEEE CIS 规范、字母排序与 4 层选词法

在 IEEE TNNLS 的 ScholarOne 投稿系统中，`Index Terms` 直接决定副主编（AE）为你匹配哪位细分领域的审稿人。

### 1. 精确统计与“隐藏的正式刊排序铁律”
- **数量分布（n = 177）**：中位数 **4.0 个**，均值 **4.4 个**，黄金区间 **4–5 个**（常规 3–6 个；最少 2 个、最多 9 个）。
- **必须注意的预印本 vs 正式排版差异**：
  - 在 220 篇 arXiv 预印本版本中，作者自己按字母排序的比例仅为 **6.2%**；
  - **但 IEEE CIS / IEEE TNNLS 官方排版规则明确要求：`Index Terms` 必须严格按英文字母 A→Z 顺序排列**，首词首字母大写，其余除专有名词/全大写缩写（如 `GNNs`、`Bayesian`、`Markov`、`Lyapunov`）外均小写，逗号分隔，末尾加句号 `.`！投稿初稿就排好字母顺序，能立刻给编辑留下极其专业的印象。
  - **正确格式示范**：`Index Terms—Federated learning, graph neural networks, heterophily, permutation equivariance, representation learning.`

### 2. 给外行的“TNNLS 4 层黄金选词法”（精准凑齐 4–5 个）
1. **第 1 层：所属一级学习范式（1 个）**——锚定 AE 与审稿人大池（如 `federated learning`、`graph neural networks`、`reinforcement learning`、`spiking neural networks`、`self-supervised learning`、`contrastive learning`、`machine unlearning`）。
2. **第 2 层：核心任务或问题属性（1 个）**——锁死细分赛道（如 `anomaly detection`、`node classification`、`multiview clustering`、`uncertainty quantification`、`adversarial robustness`、`out-of-distribution detection`）。
3. **第 3 层：核心数学工具或基础架构（1–2 个）**——吸引懂理论与方法的审稿人（如 `normalizing flows`、`variational inference`、`optimal transport`、`graph framelets`、`state space model`、`vision transformer`、`granular-ball computing`）。
4. **第 4 层：本文独特机制或理论性质（1 个）**——强化检索独特性（如 `certified unlearning`、`dynamical isometry`、`heterophily`、`mutual information regularization`、`adaptive compression`）。

- **220 篇 TNNLS 最高频关键词风向标**：`deep learning` (15)、`federated learning` (12+5)、`graph neural networks` (12)、`reinforcement learning` (7)、`spiking neural networks` (8)、`neuromorphic computing` (6)、`contrastive learning` (6)、`self-supervised learning` (7)、`machine learning` (5)、`transformer` (4)、`anomaly detection` (4)、`privacy` (4)、`knowledge distillation` (4)、`autonomous driving` (4)、`representation learning` (3)、`personalized federated learning` (3)、`variational inference` (3)、`optimal transport` (3)、`machine unlearning` (3)、`diffusion model` (3)、`foundation models` (3)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）全解

### 1. 硬核实证答案：Introduction 和 Related Work 到底该分开写还是合在一起？

基于 182 篇清晰解析出一级章节结构的 TNNLS 全文统计：

| 结构模式 | 篇数与占比 | 典型章节流向 | 什么时候选这种结构？ |
| :--- | :---: | :--- | :--- |
| **模式 A（明确主流）：独立 `II. RELATED WORK`** | **123 篇 (67.6%)** | `I. Introduction → II. Related Work → III. Methodology → IV. Experiments → (V. Discussion) → V/VI. Conclusion`（最经典 5 节流向单条即占 27 篇！） | **流派 A（现代深度学习、GNN、联邦、多模态、异常检测、视觉骨干）默认首选！**（其中标题用 `RELATED WORK` 82 篇、`RELATED WORKS` 26 篇，推荐单数 `RELATED WORK` 更规范） |
| **模式 B：合并在 `I. INTRODUCTION` 中，第 II 节直接进方法/理论** | **41 篇 (22.5%)** | `I. Introduction → II. Methodology / Theory → III. Experiments → IV. Conclusion` | **流派 B（理论分析、梯度/优化理论、认证遗忘、神经动力学控制、如 `TNNLS_032`、`TNNLS_046`、`TNNLS_051`、`TNNLS_074`）高频采用！** 当文献脉络紧凑、需要在第 II 节立刻建立符号与定理体系时，合并写入引言极其利落。 |
| **模式 C：第 II 节先写 `PRELIMINARIES / BACKGROUND`** | **18 篇 (9.9%)** | `I. Introduction → II. Preliminaries / Background → III. Proposed Method → IV. Experiments → V. Conclusion` | 当方法高度依赖一套必须先铺垫的数学基础（如 `TNNLS_205 MS-ResNet` 的 `II. PRELIMINARIES AND MOTIVATION`，或图谱理论、马尔可夫决策过程、变分推断先备知识）时采用；有时也会写成 `II. PRELIMINARIES AND RELATED WORK`。 |

> **一句话决策法则**：
> - 属于 **流派 A（深度架构/GNN/FL/RL/多模态系统）** → 优先走 **模式 A（独立 `II. RELATED WORK`）**，并在第 III 节开头用 `III-A. Preliminaries and Problem Formulation` 交代符号；
> - 属于 **流派 B（强理论定理/优化收敛/动力系统控制）** → 可走 **模式 B 或 模式 C**，在引言用 2 段精炼评述前人文献，第 II 节立刻进入问题形式化与先备引理！
> - **严禁重复**：若设了独立 `II. Related Work`，引言里只需按**范式高度概括**以引出痛点；`II. Related Work` 则按 2–3 条主线展开细粒度对比，且**每个小节最后 1 句必须明确写清“本文与上述方法的本质区别”**！

---

### 2. Introduction 逐段写作蓝图（中位数 1,144 词，黄金区间 891–1,555 词）

214 篇 TNNLS 论文的 Introduction 词数中位数为 **1,144 词**（约 **1.2–1.6 页双栏**，P10–P90 为 759–1,765 词）。推荐按 **5 段（或加第 6 段结构导读）** 严格推进：

1. **第 1 段：学习范式宏观背景 + 问题定义 + 现实价值（150–200 词）**
   - 锚定你所属的核心学习范式（GNN / FL / SNN / UAD / MARL / UDA 等），给出清晰的一句话问题定义与代表性应用，配 `[1]–[6]` 权威基础文献。
2. **第 2 段：主流技术脉络演进与共性局限概览（200–280 词）**
   - 按 2–3 个清晰流派梳理前人做法（例如 `TNNLS_214` 将多视图聚类分为神经网络派 NNMVC 与启发式派 HMVC 下的四小类；`TNNLS_205` 将 SNN 训练分为 ANN-to-SNN 转换与替代梯度直接训练两大派），简明点出各自的天花板。
   - *(若采用模式 B 不设独立 Related Work，请把本段扩展为 2 段约 450–600 词完成详尽评述。)*
3. **第 3 段：核心痛点深度诊断（全引言最值钱段落！250–380 词 + 强烈建议配 Fig. 1 诊断/动机图！）**
   - 把前人失效的原因**下钻到数学假设或学习机理层面**（如 `TNNLS_004 TransXNet` 揭示静态卷积与动态自注意力的表征落差并配 Fig. 2 ERF 图；`TNNLS_209 PEGFAN` 剖析异配图在空间多跳与拉普拉斯谱域高频振荡的双重困境；`TNNLS_215 TFDet` 在 Fig. 1 指出多模态融合噪声导致的假阳性 FP）。
   - 强烈建议用 `1) ... 2) ...` 或 `First, ... Second, ...` 将 2–3 个痛点根因清晰拆开。
4. **第 4 段：提出本文框架 + 核心原理直觉与痛点映射（200–280 词）**
   - 用 `To address these challenges, in this article, we propose [MethodName]...` 启动，先用 1 句点破你的**核心原理洞见（Key Insight）**，再逐一说明你的 2–3 个机制（以及理论性质）如何精准对应破解第 3 段的痛点。
5. **第 5 段：显式贡献列表 Contributions（180–260 词）**——详见下文第 3 节！
6. **第 6 段（可选，全库仅 15.0% 使用）：全文结构导读（50–70 词）**
   - `The remainder of this article is organized as follows. Section II reviews...`
   - **实证建议**：因为仅 **15.0%** 的近年 TNNLS 论文保留此段，现代流派 A 论文如果篇幅紧凑**完全可以省略**；但若你的章节流向非常规（如流派 B 含多节理论分析、稳定性证明与仿真/实物双验证），保留一段 50 词导读有助于审稿人快速导航。

---

### 3. Contribution（贡献）怎么写最受 TNNLS 审稿人青睐？（214 篇实证 + 真刊原文）

#### （1）精确统计规律
- **贡献呈现形式（n = 214）**：
  - **显式圆点/编号列表（`•` 或 `1) 2) 3)`）**：**111 篇（51.9%）** —— 主流首选，审稿人扫一眼就能提炼出你的核心卖点！
  - **隐式融入引言末段（None/Implicit）**：**100 篇（46.7%）** —— 在偏传统或纯理论文章中也很常见；
  - **纯叙述性总结段**：仅 **3 篇（1.4%）**。
- **贡献条数铁律（n = 111）**：
  - **3 条贡献：55 篇（49.5%）** —— 绝对黄金第一首选！
  - **4 条贡献：35 篇（31.5%）** —— 第二主流（常用于“新问题定义 + 核心算法/架构 + 理论证明/可扩展性 + 全面实验”四维齐备的文章）；
  - **3 条或 4 条合计高达 81.1%！**（仅 1 篇写 2 条，5 条与 6 条各 10 篇多见于综述）。**黄金法则：研究论文严格写 3 条或 4 条！**

#### （2）来自本库 `verbatims.txt` 的真实 TNNLS 高分 Contribution 原文拆解

- **范例 1（新问题发现 + 原理架构 + 可扩展性与实证，`TNNLS_024 LatGRL`, 2025）**：
  > *Our contributions can be summarized as follows.*
  > - *To our knowledge, this is the first work considering semantic heterophily in unsupervised heterogeneous graph learning. We define semantic heterophily and explore complex node neighborhood patterns through in-depth empirical study.*（**第 1 条：新问题定义 + 实证洞察**）
  > - *We propose a novel framework to address the challenges of semantic heterophily. LatGRL employs a similarity mining approach that couples global structures and features and constructs homophilic and heterophilic latent graphs to guide representation learning. An adaptive dual-frequency semantic fusion mechanism with dual-pass graph filtering is proposed to handle the various patterns of the node neighborhoods.*（**第 2 条：核心方法与关键机制**）
  > - *A scalable method is further developed for large-scale data. Extensive experiments in classification...*（**第 3 条：可扩展性 + 全面实证**）

- **范例 2（框架提出 + 首次突破假设 + 算力与理论优势，`TNNLS_016 FedSI`, 2025）**：
  > *Main Contributions. Our main contributions are summarized as follows:*
  > - *We propose a novel Bayesian PFL framework called FedSI, which can achieve scalable inference and preserve network uncertainty at the same time. This introduced client-specific subnetwork inference method may help mitigate distribution drift resulting from data heterogeneity during training, thereby enhancing the convergence speed of modeling.*
  > - *To the best of our knowledge, FedSI is the first work to investigate efficient uncertainty quantification in the context of FL. Thanks to the low-dimensional subnetworks within the representation layer, our model is able to significantly reduce computational consumption while achieving efficient inference. More importantly, we overcome the independence assumption over model...*

- **范例 3（双机制深度剖析 + 链式法则精巧设计，`TNNLS_029`, 2025）**：
  > *The major contributions of this paper can be summarized as follows:*
  > - *We propose the adaptive feature-wise dropout strategy, which probabilistically drops intermediate feature vectors with adaptive dropout probabilities. Moreover, our strategy also allows the PS to reduce the communication overhead for transmitting the intermediate gradient vectors: by the chain rule, the PS only needs to transmit the intermediate gradient vectors associated with the non-dropped intermediate feature vectors.*
  > - *We introduce an adaptive feature-wise quantization strategy for non-dropped intermediate feature and gradient vectors. Each vector is quantized using either a two-stage quantizer or a mean-value quantizer, depending on its range...*

#### （3）TNNLS 贡献写作“3 条避坑红线”
1. **绝不把“做了普通实验”单凑成一条空洞贡献**：如果想把实验写进最后一条，必须搭配**理论发现、可扩展性扩展、或大规模/多任务/开源基准意义**（如 `TNNLS_024` 写“开发大规模可扩展算法 + 全面验证”，或写“在理论与多基准上揭示了反直觉机制洞见”）。
2. **绝不把“常规层/常规损失”吹成贡献**：如“我们用了残差连接和交叉熵损失”会被秒嘲；每一条贡献必须直接对应你在引言第 3 段诊断出的**一个具体学习瓶颈**。
3. **慎用无依据的 `first`**：若写 `To the best of our knowledge, this is the first work to...`，必须极其精准地限定定语范围（如 `TNNLS_024` 严格限定为 *“considering semantic heterophily in unsupervised heterogeneous graph learning”*），防止审稿人随手甩出一篇前人论文直接打脸！
