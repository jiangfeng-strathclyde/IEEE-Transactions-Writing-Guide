# IEEE TKDE 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标均来自 ``02_IEEE_TKDE/papers/`` *(公开版略)* 内 **220 篇已核验 IEEE TKDE 全文（98.6% 为 2024–2026 年论文）** 的逐篇自动化解析统计，并结合多篇高被引/正式刊标杆论文逐字精读提炼而成。

---

## 第一部分：题目（Title）——精确字数、6 大命名范式与避坑铁律

题目是编辑（AE）分配审稿人、以及审稿人建立第一印象的入口。一篇优秀的 IEEE TKDE 题目必须在 **2 秒内** 传达两件事：**你要攻克什么数据/知识/系统任务** + **你的核心模型/机制或理论切入点是什么**。

### 1. 精确词数统计（n = 220）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 3 词 | 6 词 | **8 词** | **10.0 词** | 9.6 词 | **11 词** | 13 词 | 17 词 |

- **黄金铁律**：把题目严格控制在 **8–12 个英文词**（比 TGRS 中位 11 词更精炼利落！双栏标题刚好 1.5–2 行；超过 15 词像拖沓的长句子，少于 5 词则往往像综述或口号）。
- **冒号使用率**：**52.7%（116/220 篇）** 的 TKDE 论文题目带有冒号 `:`（略超半数，尤其在命名型模型与路线图综述中最主流）。

### 2. 220 篇总结出的“6 大命名结构范式”与真刊范例

| 排名 | 命名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（来自本库 220 篇） | 最佳适用场景 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **模型/系统缩写名 + 冒号 + 功能副标题** | **73 篇 (33.2%)** | `[Acronym]: [核心机制] for [具体任务]` | • `CoLLM: Integrating Collaborative Embeddings Into Large Language Models for Recommendation` (10词)<br>• `TokenRec: Learning to Tokenize ID for LLM-Based Generative Recommendations` (9词)<br>• `XiYan-SQL: A Novel Multi-Generator Framework for Text-to-SQL` (7词)<br>• `STABLE: Efficient Hybrid Nearest Neighbor Search via Magnitude-Uniformity and Cardinality-Robustness` (10词) | **流派 A & 流派 B 通用首选！** 只要你的模型/索引系统有响亮易记的英文缩写，最利于同行在后续对比表中引用 |
| **2** | **方法/算法 + `for` + 任务/场景** | **65 篇 (29.5%)** | `[核心方法/算法机制] for [具体任务/数据结构]` | • `Multi-Scale Adaptive Graph Neural Network for Multivariate Time Series Forecasting` (10词)<br>• `Spatio-Temporal Meta Learning for Urban Traffic Prediction` (7词)<br>• `Dual Test-Time Training for Out-of-Distribution Recommender System` (7词)<br>• `Learning Dynamics and Heterogeneity of Spatial-Temporal Graph Data for Traffic Forecasting` (11词) | 偏重算法通用性或不想生造奇怪缩写的稳健学术风 |
| **3** | **双段冒号结构（非缩写名）** | **43 篇 (19.5%)** | `[核心概念/权衡/问题]: [视角/综述/解决方案]` | • `The Capacity and Robustness Trade-Off: Revisiting the Channel Independent Strategy for Multivariate Time Series Forecasting` (15词)<br>• `One Fits All: General Mobility Trajectory Modeling via Masked Conditional Diffusion` (11词)<br>• `Deep Graph Anomaly Detection: A Survey and New Perspectives` (9词)<br>• `Unifying Large Language Models and Knowledge Graphs: A Roadmap` (9词) | **反思权衡型、统一框架型、旗舰综述/路线图型**最出彩！ |
| **4** | **任务 + `via / with` + 核心机制** | **20 篇 (9.1%)** | `[改进/解决任务] via/with [核心机制]` | • `Improving Sequential Recommendations via Bidirectional Temporal Data Augmentation With Pre-Training` (10词)<br>• `Enhancing Hyperedge Prediction With Context-Aware Self-Supervised Learning` (7词)<br>• `Generalizing Graph Transformers Across Diverse Graphs and Tasks via Pre-Training` (10词) | 当你的**问题/任务本身最吸睛**、机制清晰简洁时极好用 |
| **5** | **直述复合名词短语（无介词/冒号）** | **11 篇 (5.0%)** | `[限定词 + 机制 + 任务名词短语]` | • `Intent Propagation Contrastive Collaborative Filtering` (5词)<br>• `Ensemble-based Deep Multilayer Community Search` (5词)<br>• `Atomic Fact Decomposition Helps Attributed Question Answering` (7词) | 极简霸气，KDD/SIGIR/TKDE 老牌精悍风 |
| **6** | **概念/反思/问句/宣言式** | **8 篇 (3.6%)** | `Are X Really Y? / Revisiting X / Exploring X / Towards X` | • `Are Large Language Models Really Good Logical Reasoners? A Comprehensive Evaluation and Beyond` (13词)<br>• `Revisiting Edge Perturbation for Graph Neural Network in Graph Data Augmentation and Attack` (13词)<br>• `Exploring Backdoor Attack and Defense for LLM-Empowered Recommendations` (8词) | **实证评测（Benchmark/Evaluation）、批判反思、攻防探索**类论文的王牌吸睛写法 |

### 3. IEEE TKDE 题目格式与避坑细则
1. **IEEE Title Case 大小写规范**：实词及长度 ≥4 个字母的介词/连词（`With`, `From`, `Over`, `Into`, `Across`）首字母大写；冠词（`a, an, the`）和短介词/连词（`in, on, of, for, to, via, and`）小写；**冒号后首词永远大写**！
2. **缩写克制**：`LLM`、`GNN`、`SQL`、`OOD` 等数据挖掘/AI 全民皆知的缩写可直接用，但小众自创缩写切勿在题目中裸奔（副标题尽量写全称，便于检索命中）。
3. **绝对避讳**：切勿以 `A Study on...` / `Research on...` / `An Analysis of...` 开头（中式翻译重灾区）；不要连用 `Novel, Effective, and Efficient` 空洞自夸（若写 `Efficient`，正文必须给出显著的时间/吞吐/内存加速铁证！）；题目末尾**绝不加句号 `.`**。

---

## 第二部分：摘要（Abstract）——200 词精准架构与逐句解剖

在 IEEE TKDE 的投稿系统中，摘要是**一篇高度凝练的 200 词独立微型论证**（单一自然段、无公式、无文献引用编号 `[1]`、所有专业缩写首次出现必须拼全称）。

### 1. 218 篇 TKDE 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数（最佳靶心）** | 均值 | Q3 | P90 | 实证解读与 TKDE 独特气质 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 152 词 | **178 词** | **200.0 词** | 206.0 词 | **229 词** | 256 词 | **极其工整地落在 200 词正中！** IEEE CS 官方标准 150–250 词，黄金靶心 **180–230 词** |
| **总句数** | 7 句 | **8 句** | **9.0 句** | 9.2 句 | **10 句** | 11.3 句 | **8–10 句**为最舒适节奏，平均每句 **21–24 词** |
| **含密集具体量化数字比例** | — | — | **1.8%** | — | — | — | **TKDE 独特发现！** 不同于某些视觉/遥感刊爱在摘要堆一串小数点，**98.2% 的 TKDE 论文不在摘要里罗列零碎小数指标**，而是用凝练的定性结论概括多数据集全面胜出（仅在有炸裂系统级倍数加速如 `32× faster` 或跨任务大涨 `+12%/+33%` 时简短点出！） |
| **摘要末尾附代码 URL 比例** | — | — | **24.8%** | — | — | — | 约 **1/4** 的论文直接把 GitHub 链接放在摘要末句（而全篇含代码仓库的比例高达 **62.3%**——另外约 37.5% 把链接放在引言脚注或实验节开头） |

### 2. 逐句级目的地图：摘要的“每一句话到底要完成什么任务？”

基于对 **218 篇 TKDE 摘要的逐句功能位置解析（`S1` 到 `S_last`）**，我们还原出命中率最高的 **“9 句黄金节奏”**：

| 句位 | 核心功能目的 | 218 篇实证分布数据 | 实测最高频 TKDE 句首模板（直接复用！） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定领域背景与任务重要性**（1 句话定位你在做哪个数据/知识工程问题） | **74.3% (162/218)** 为背景与重要性；13.3% 交代范式；11.0% 直接抛痛点 | • `[Task] plays a crucial/important role in [Applications].`<br>• `Large Language Models (LLMs) / Graph Neural Networks (GNNs) have witnessed rapid advancements in [Field]...` |
| **S2** | **交代现有主流范式 → 顺势切入核心痛点** | **58.3% (127/218)** 交代现有范式；**33.0% (72/218)** 直接亮出核心痛点 | • `Existing [Paradigm] methods primarily focus on [X] / assume [Ideal Assumption]...`<br>• `However, due to [Data/Structural Property], existing approaches often suffer from [Limitation].` |
| **S3** | **精准钉死痛点根因（若 S2 已转折，S3 深化第 2 个痛点或顺势提出总方案）** | **37.6% (82/218)** 为痛点深化；43.1% 进入机制/框架；17.9% 提出方案 | • `However, these methods overlook [Root Cause 1], leading to [Failure Phenomenon].`<br>• `Despite years of studies, [Task] still faces two major challenges: (1) ... and (2) ...` |
| **S4** | **正式提出本文方法/框架总定位**（全摘要承上启下的枢纽句！） | **32.6% (71/218)** 提出方案（S3–S5 合计为提案峰值区！）；45.0% 展开机制 | • **`In this paper, we propose [MethodName], a ...`（37 篇，全库第一高频！）**<br>• **`To address these challenges/issues/limitations, we introduce [MethodName], ...`（合计 47 篇！）**<br>• *注：IEEE 正式排期刊常自动或推荐将 `In this paper` 写作 `In this article`。* |
| **S5** | **展开核心机制 1（精准打击痛点 1）** | **58.3% (127/218)** 为核心技术机制展开 | • `Specifically, we first design a [Module 1] to [exact technical operation solving Root Cause 1].`<br>• `[MethodName] exploits/treats [X] as [Key Insight] to [Function 1].` |
| **S6** | **展开核心机制 2（精准打击痛点 2）** | **61.9% (135/218)** 为核心技术机制展开（机制密度最高峰！） | • `Furthermore / Meanwhile, a [Module 2] is developed to [Function 2] without [Undesirable Cost/Prior].`<br>• `Then / After that, we introduce [Mechanism 2] to jointly model [A] and [B].` |
| **S7** | **展开核心机制 3 / 融合策略 / 理论与复杂度保证** | **52.8% (115/218)** 为机制补充或理论保证；16.1% 开始进入实验 | • `Moreover, we provide rigorous theoretical analysis proving [unbiasedness / variance bounds / fairness-informativeness guarantee].`（若有理论证明，**务必在 S7 亮剑！**）<br>• `By doing so, [MethodName] significantly reduces [time/memory complexity] while preserving [key property].` |
| **S8（倒数第 2 句）** | **实验验证广度与核心胜出结论**（或收束机制后在末句写实验） | 倒数第 2 句中 **24.8%** 为实验结论（当末句放代码或升华时） | • **`Extensive experiments on [N] real-world datasets demonstrate that [MethodName] consistently outperforms state-of-the-art methods [in terms of both effectiveness and efficiency].`** |
| **S9（末句）** | **实验收尾 / 代码开源声明 / 意义升华** | **34.9% (76/218)** 为实验验证收尾；**22.9% (50/218)** 为代码/数据开源链接；8.3% 为意义升华 | • `Our source code and datasets are publicly available at https://github.com/xxx/xxx.`<br>• （若不放链接在摘要，则将实验验证放在 S9 强势收官！） |

### 3. 两篇真刊 TKDE 摘要逐句解剖示范（正式刊 + 高被引新刊双标杆）

#### 标杆 A：`MAGNN`（IEEE TKDE 2023 正式正刊，`TKDE_001`，精准 200 词，11 句——经典数据挖掘/时序图范本）
> - **【S1 背景重要性】** *Multivariate time series (MTS) forecasting plays an important role in the automation and optimization of intelligent applications.*
> - **【S2 任务本质难度】** *It is a challenging task, as we need to consider both complex intra-variable dependencies and inter-variable dependencies.*
> - **【S3 现有范式局限】** *Existing works only learn temporal patterns with the help of single inter-variable dependencies.*
> - **【S4–S5 真实数据根因剖析】** *However, there are multi-scale temporal patterns in many real-world MTS. Single inter-variable dependencies make the model prefer to learn one type of prominent and shared temporal patterns.*（极其透彻：直指“单一依赖图导致尺度模式淹没”！）
> - **【S6 正式提出方案】** *In this article, we propose a multi-scale adaptive graph neural network (MAGNN) to address the above issue.*（注意正刊规范用词：`In this article`！）
> - **【S7 核心模块 1】** *MAGNN exploits a multi-scale pyramid network to preserve the underlying temporal dependencies at different time scales.*
> - **【S8 核心模块 2】** *Since the inter-variable dependencies may be different under distinct time scales, an adaptive graph learning module is designed to infer the scale-specific inter-variable dependencies without pre-defined priors.*
> - **【S9 核心模块 3】** *Given the multi-scale feature representations and scale-specific inter-variable dependencies, a multi-scale temporal graph neural network is introduced to jointly model intra-variable dependencies and inter-variable dependencies.*
> - **【S10 核心模块 4】** *After that, we develop a scale-wise fusion module to effectively promote the collaboration across different time scales, and automatically capture the importance of contributed temporal patterns.*
> - **【S11 简洁有力实验收官】** *Experiments on six real-world datasets demonstrate that MAGNN outperforms the state-of-the-art methods across various settings.*（6 个真实数据集，干净利落，不堆砌琐碎小数！）

#### 标杆 B：`CoLLM`（IEEE TKDE 2025，`TKDE_004`，384 次引用，163 词，7 句——精悍紧凑 + 代码链接范本）
> - **【S1 背景+优势铺垫】** *Leveraging Large Language Models as recommenders, referred to as LLMRec, is gaining traction and brings novel dynamics for modeling user preferences, particularly for cold-start users.*
> - **【S2 精准痛点转折】** *However, existing LLMRec approaches primarily focus on text semantics and overlook the crucial aspect of incorporating collaborative information from user-item interactions, leading to potentially sub-optimal performance in warm-start scenarios.*
> - **【S3 提出总方案】** *To ensure superior recommendations across both warm and cold scenarios, we introduce CoLLM, an innovative LLMRec approach that explicitly integrates collaborative information for recommendations.*
> - **【S4 核心机制一句话点透】** *CoLLM treats collaborative information as a distinct modality, directly encoding it from well-established traditional collaborative models, and then tunes a mapping module to align this collaborative information with the LLM’s input text token space for recommendations.*
> - **【S5 架构工程优势】** *By externally integrating traditional models, CoLLM ensures effective collaborative information modeling without modifying the LLM itself, providing the flexibility to adopt diverse collaborative information modeling mechanisms.*
> - **【S6 实验验证】** *Extensive experimentation validates that CoLLM adeptly integrates collaborative information into LLMs, resulting in enhanced recommendation performance.*
> - **【S7 开源代码链接】** *Our implementations are available in Github: https://github.com/zyang1580/CoLLM.*

---

## 第三部分：关键词（Index Terms）——IEEE CS 规范与 4 层选词法

在 IEEE TKDE（隶属 IEEE Computer Society）的投稿系统中，`Index Terms` 直接绑定到 **IEEE Computer Society 审稿人专业分类库**，选错词可能导致稿件被分给不熟悉你细分子领域的审稿人。

### 1. 精确统计（n = 183）
- **数量分布**：中位数 **4.0 个**，均值 **4.2 个**，黄金区间 **3–5 个**（P10–P90 同样收束在 **3–5 个**！建议固定写 **4 个或 5 个**，千万不要超过 6 个）。
- **排版格式规范**：IEEE Computer Society 期刊使用 `Index Terms—`（长破折号）引导，逗号分隔，末尾加句号 `.`。虽然在 arXiv 预印本中作者按字母排序的仅占 `7.5%`（本地 3 篇正刊亦多按主题重要性由大到小排列），但 **IEEE 官方作者指南推荐按字母顺序（或核心主题优先）清晰规范书写**，首词首字母大写，其余除专有名词/全大写缩写外均小写（例：`Index Terms—Graph neural networks, heterophily, graph representation learning, message passing.`）。

### 2. 给外行的“4 层黄金选词法”（精准凑齐 4–5 个）
1. **第 1 层 · 领域大类词（1 个）**——锚定 AE 与学科大方向（如 `Recommender systems`、`Graph neural networks`、`Data mining`、`Time series forecasting`、`Knowledge graphs`、`Database interface`）。
2. **第 2 层 · 细分任务/数据形态词（1 个）**——锚定你的具体对象（如 `Sequential recommendation`、`Graph anomaly detection`、`Trajectory data mining`、`Text-to-SQL`、`Spatio-temporal data`、`Streaming bipartite graphs`）。
3. **第 3 层 · 核心技术范式词（1–2 个）**——匹配懂方法论的审稿人（如 `Large language models`、`Self-supervised learning`、`Contrastive learning`、`Federated learning`、`Diffusion model`、`Meta learning`）。
4. **第 4 层 · 特色机制/问题属性词（1 个）**——凸显文章辨识度（如 `Out-of-distribution`、`Multi-scale modeling`、`Machine unlearning`、`Fairness`、`Hybrid nearest neighbor search`）。

- **220 篇 TKDE 最高频关键词风向标（2024–2026）**：
  `large language models / large language model` (30)、`graph neural networks / network` (17)、`recommender systems / system` (16)、`knowledge graph / graphs` (11)、`graph learning` (9)、`graph representation learning` (9)、`self-supervised learning` (8)、`contrastive learning` (7)、`anomaly detection` (6)、`federated learning` (6)、`data mining` (6)、`data augmentation` (6)、`time series / forecasting` (8)、`deep learning` (5)、`sequential recommendation` (4)、`knowledge distillation` (4)、`graph anomaly detection` (3)、`graph condensation` (3)、`collaborative filtering` (3)、`diffusion model` (3)。

---

## 第四部分：Introduction（引言）与 Related Work（相关工作）双格局全解

### 1. 重大实证发现：IEEE TKDE 独有的 Related Work“前置 vs 后置”双强格局！

基于 **149 篇**清晰解析出一级章节树的 TKDE 论文统计，**高达 80.5% 的 TKDE 论文设置了独立的 `RELATED WORK` 章节**（仅 16.8% 将其合并进引言直接进入方法）。

但与 IEEE TGRS 几乎一边倒把 `Related Work` 放在 Section II 不同，**IEEE TKDE 承袭了数据挖掘与数据库顶会（KDD / SIGMOD / VLDB / WWW / ICDE）的深厚基因，实际存在两大高频主流排布位置**（来自 `top_12_section_flows` 实测统计）：

| 结构流派 | 典型章节流向（来自 `top_12_section_flows`） | 代表真刊案例 | 什么时候选这种排布？ |
| :--- | :--- | :--- | :--- |
| **格局 A：前置型 `Section 2 Related Work`**（最经典稳健，占比最高！） | `1. Introduction` → **`2. Related Work`** → `3. Preliminaries / Problem Formulation` → `4. Methodology` → `5. Experiments` → `6. Conclusion`（高频骨架累计 37+ 篇） | `TKDE_001` (MAGNN)、`TKDE_004` (CoLLM)、`TKDE_043` (STABLE) | 当你的读者需要**先了解 2–3 条前人技术脉络与共性短板**，才能更好理解你后面提出的新问题定义与方法时，**默认首选格局 A**！ |
| **格局 B：后置型 `Section 5/6 Related Work`（紧邻 Conclusion 之前！）**（KDD / VLDB / TKDE 标志性特色！） | `1. Introduction` → **`2. Problem Definition / Preliminaries`** → `3. Methodology (+ Theory)` → `4. Experiments` → **`5. Related Work`** → `6. Conclusion`（单此精准骨架高居全库 Top 3！） | `TKDE_014` (TokenRec)、`TKDE_019` (DT3OR)、`TKDE_114` (DEABC) | 当你的**问题形式化非常硬核、方法本身极具吸引力**，想让审稿人读完引言后**零缓冲、第 2 节立刻切入数学问题定义和核心算法**，最后在实验之后再系统对比相关工作以深化差异时，选格局 B 极其丝滑高级！ |
| **格局 C：合并型（无独立 Related Work，16.8%）** | `1. Introduction (含文献综述)` → `2. Preliminaries / Methodology` → `3. Experiments` → `4. Conclusion` | `TKDE_120` (合并为 `Preliminaries and Related Work`) | 当 14 页篇幅极度紧张、且前人直接相关文献脉络高度聚焦时，可合并进引言或第 2 节 `Preliminaries and Related Work`。 |

> **关键写法铁律**：无论选前置还是后置，`Related Work` **绝不能写成“张三做了 A [1]，李四做了 B [2]”的流水账！** 必须分成 **2–3 个清晰的子主题**（例如：`A. LLM-Based Recommender Systems`、`B. Multimodal Alignment for LLMs`），**每个子主题的最后 1–2 句必须强行转折回本文**（*“Different from these studies, our method explicitly ...”*），向审稿人划清不可替代的创新边界！

---

### 2. Introduction 精确体量与逐段写作蓝图

- **词数统计（n = 219）**：中位数 **1,429.0 词**（均值 1,460.2 词，**黄金区间 1,061–1,708 词**，常规 P10–P90：900–1,827 词）。
  - *对比洞察*：TKDE 的引言明显比 TGRS（中位 1,172 词）更厚实！因为 TKDE 审稿人希望在引言里看到**极其透彻的动机论证、甚至包含初步实证发现（如 `CoLLM` Fig. 1 温冷对比图）与清晰的方法核心直觉**，通常占第 1 页至第 2 页半（约 **1.5–2 页双栏**）。
- **全文结构导读段（Paper Organization）**：本库仅 **11.9%** 的论文写了 *“The remainder of this paper is organized as follows...”*！在 14 页寸土寸金的 TKDE 预算里，**完全可以省去这段套话**，把宝贵版面留给消融分析或复杂度证明！

#### TKDE 引言“黄金五段蓝图”（目标 1,200–1,600 词）

1. **第 1 段 · 场景重要性与任务定义（150–220 词）**：交代真实数据/系统应用场景（电商推荐、交通路网、金融反欺诈、数据库查询），用一句话清晰定义目标任务及现实价值。
2. **第 2 段 · 现有技术演进脉络（220–300 词）**：按范式高度概括从传统方法（如矩阵分解 / VAR / 人工规则 / 精确索引）到现代深度/大模型方法的演进；点出它们为什么成功，为下一段转折蓄力。
3. **第 3 段 · 痛点根因纵深解剖 + Fig. 1 实证钩子（350–500 词，全引言最重头戏！）**：
   - 用 `However, despite these promising advances, existing methods still face two/three critical challenges...` 强力转折；
   - **强烈建议用加粗编号（如 `1) ...`、`2) ...` 或 `Challenge 1:`）分点解剖 2–3 个底层数据结构/系统根因**，并紧配 **Fig. 1**（例如：`CoLLM` 展示温冷启动 AUC 反转柱状图、`ST-MetaNet+` 展示时空扩散示意图、`Heterophilic GNN` 展示同配 vs 异配图对比）。
4. **第 4 段 · 本文总体方案与核心直觉映射（250–350 词）**：
   - 抛出方法全称与缩写，用非公式化的高维直觉讲清楚：**“为了攻克痛点 1，我们设计了模块 A……；为了攻克痛点 2，我们设计了模块 B……；此外，我们还从理论上分析了其复杂度/无偏性/公平性保证……”**。
5. **第 5 段 · 显式贡献总结 Contributions（200–280 词）**：直接向审稿人递交“一页纸评审得分清单”！

---

### 3. Contribution（主要贡献）统计规律与 4 篇真刊原话拆解

- **使用率（n = 219）**：**53.0%（116/219 篇）** 使用显式的圆点/编号列表（`•` / `1)`）列出贡献（尤其在常规研究论文中接近 75%+，剩余未列者多为综述或直述段落）。
- **黄金条数（n = 116）**：
  - **3 条**：43 篇（**37.1%**，第一主流！）
  - **4 条**：37 篇（**31.9%**，第二主流！）
  - 5 条：21 篇（18.1%）；6 条：14 篇（12.1%）；2 条：仅 1 篇（0.9%）。
  - **结论**：**严格凝练为 3 条或 4 条（合计占 69.0%）**，绝不凑 5–6 条把无关细节充数！

#### 经典 3–4 条贡献黄金分工（对照真刊 `verbatims.txt` 原文！）
- **第 1 条：问题洞见 / 新问题视角 / 总体范式定位**
- **第 2 条：核心模型 / 算法机制创新（直击痛点根因）**
- **第 3 条（若做 4 条贡献的必杀加分项！）：理论分析 / 复杂度或无偏性保证**
- **最后 1 条：多数据集 + 多维度硬核实证结果（可选附开源承诺）**

来看看本库 4 篇 2025–2026 年真刊 TKDE 论文的**原汁原味 Contribution 写法**：

1. **`CoLLM`（IEEE TKDE 2025，`TKDE_004`——经典 3 条：问题洞察 + 核心框架 + 实证）**：
   > *The main contributions are summarized as follows:*
   > - *We highlight the significance of incorporating collaborative information modeling into LLMs for recommendation, so as to make LLMRec perform well in both warm and cold users/items.*
   > - *We introduce CoLLM, a novel method that effectively integrates collaborative information into LLMs by harnessing the capability of external traditional models to capture the information.*
   > - *We conduct extensive experiments on two real-world datasets. Extensive results demonstrate the effectiveness of our proposal.*

2. **`DT3OR`（IEEE TKDE 2025，`TKDE_019`——教科书 4 条：机制 + 首次范式 + 理论分析 + 5 数据集实证）**：
   > *The main contributions of this work are summarized as follows:*
   > - *In this work, we design test-time training strategies that enable the model to adapt to shifts in feature distributions, addressing the out-of-distribution (OOD) recommendation challenge.*
   > - *In our paper, two self-supervised strategies are introduced to capture users’ invariant preferences, i.e., self-distillation task and contrastive task. To the best of our knowledge, this is the first study to leverage test-time training for addressing the OOD recommendation problem.*
   > - *We provide a theoretical analysis of the effectiveness of the proposed test-time training strategy design.*
   > - *A comprehensive set of comparative experiments on five datasets confirms the effectiveness of our proposed approach relative to existing state-of-the-art methods.*

3. **`FairDgcl`（IEEE TKDE 2025，`TKDE_038`——硬核 3 条：痛点定位 + 含理论证明的新框架 + 公平精度双赢实证）**：
   > *The main contributions of this paper are outlined as follows:*
   > - *We investigate the drawbacks of existing data augmented approaches for improving recommendation fairness. To our knowledge, this is the first attempt to employ adversarial contrastive learning to address the fairness issue in recommender systems.*
   > - *We present FairDgcl, a novel data-augmented framework that develops a view generator and a view discriminator to generate fair node representation via a minimax adversarial game. We theoretically prove that FairDgcl can generate improved representations with fairness and informativeness.*
   > - *Our experimental results demonstrate that our FairDgcl outperforms most baseline models on four datasets in terms of both fairness and accuracy, highlighting its effectiveness.*

4. **`CommFormer`（IEEE TKDE 2026，`TKDE_035`——流派 B/理论风 3 条：图建模双层优化 + 单调提升理论保证 + 多任务实证）**：
   > *The contributions can be summarized as follows:*
   > - *We conceptualize the communication structure as a graph and introduce an innovative algorithm for learning it through bi-level optimization, which efficiently enables the simultaneous optimization of the communication graph and architectural parameters.*
   > - *We propose the adoption of the attention unit within the framework of graph modeling to dynamically allocate credit to received messages, thereby enjoying a monotonic performance improvement guarantee while also improving communication efficiency.*
   > - *Through extensive experiments on a variety of cooperative tasks, CommFormer consistently outperforms robust baseline methods...*
