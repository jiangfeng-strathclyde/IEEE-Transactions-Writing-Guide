# IEEE TSIPN 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化分布、句位功能、高频句首与真刊逐字范例，均直接提取自 ``09_IEEE_TSIPN/papers/`` *(公开版略)* 内 **80 篇已核验 IEEE TSIPN 全文**（`corpus_stats/corpus_summary.json` 与 `corpus_stats/verbatims.txt`），旨在让零基础初学者也能把一篇 TSIPN 论文的“前半段门面与逻辑骨架”写得像资深信号处理与网络科学学者一样老道。

---

## 第一部分：题目（Title）——极简凝练的 9 词美学

与动辄 11–14 词、酷爱“造花哨英文模型缩写名”的计算机视觉/遥感顶刊截然不同，**IEEE TSIPN 崇尚古典数学与信号处理式的克制、精准与凝练**：审稿人扫一眼题目，就应该准确读出两件事——**网络/图结构设定** + **核心数学方法或推理任务**。

### 1. 精确字数统计（n = 80）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 4 词 | 5 词 | **7.8 词（~8 词）** | **9.0 词** | 9.2 词 | **11.0 词** | 12.0 词 | 16 词 |

- **黄金铁律**：将英文题目严格控制在 **7–12 词**（双栏标题刚好 1–2 行，利落干脆）；尽量不超过 14 词。
- **冒号使用率**：仅 **22.5%（18/80 篇）** 带有冒号 `:`（远低于 TGRS 的 56.5%！），其中真正采用“模型缩写名: 副标题”的更是只占 **5.0%（4/80 篇）**。**不要为了显得高级强行给自己的分布式迭代算法或图滤波器生造一个拗口缩写名！**

### 2. 80 篇 TSIPN 实证“5 大起名结构范式”

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊范例（来自本库 80 篇 `verbatims.txt`） | 适用场景 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **方法/算子 + `for` + 网络/图任务** | **27 篇 (33.8%)** | `[核心方法/算子/分析] for [具体网络/图任务或拓扑]` | • `Haar-Laplacian for directed graphs`（2025, 4词）<br>• `Distributed Adaptive Signal Fusion for Fractional Programs`（2025, 7词）<br>• `Privacy-Preserving Push-Pull Method for Decentralized Optimization via State Decomposition`（2024, 9词）<br>• `Analysis of Distributed Average Consensus Algorithms for Robust IoT networks`（2026, 10词） | **TSIPN 绝对主力！** 适合提出新图算子、新分布式算法或理论分析框架 |
| **2** | **任务 + `via / with / using` + 关键机制/约束** | **21 篇 (26.3%)** | `[图/网络任务] via/with/using [数学机制或现实约束]` | • `Personalized Graph Federated Learning with Differential Privacy`（2023, 7词）<br>• `Large Graph Signal Denoising with Application to Differential Privacy`（2022, 9词）<br>• `Distributed Optimisation with Linear Equality and Inequality Constraints using PDMM`（2024, 10词）<br>• `Online Joint Topology Identification and Signal Estimation from Streams with Missing Data`（2023, 12词） | 适合“打破现实约束（缺失数据、隐私、不等式约束）”或用某优雅数学工具破局的论文 |
| **3** | **无冒号直述复合名词短语** | **14 篇 (17.5%)** | `[修饰词 + 网络信号/优化/拓扑核心名词短语]` | • `Compressed Regression over Adaptive Networks`（2024, 5词）<br>• `Algorithm Unrolling-based Denoising of Multimodal Graph Signals`（2026, 7词）<br>• `Scalable Distributed Optimization of Multi-Dimensional Functions Despite Byzantine Adversaries`（2024, 9词）<br>• `Subset Random Sampling and Reconstruction of Finite Time-Vertex Graph Signals`（2025, 10词） | 极度契合信号处理学会古典气质，简短有力、直奔数学本质 |
| **4** | **双段冒号结构（非缩写名）** | **14 篇 (17.5%)** | `[宏观问题/主张]: [理论视角或具体核心方案]` | • `Higher-Order GNNs Meet Efficiency: Sparse Sobolev Graph Neural Networks`（2024, 9词）<br>• `On Large-Scale Multiple Testing Over Networks: An Asymptotic Approach`（2024, 9词）<br>• `Decentralized and Model-Free Federated Learning: Consensus-Based Distillation in Function Space`（2022, 10词）<br>• `Resilience in Online Federated Learning: Mitigating Model-Poisoning Attacks via Partial Sharing`（2025, 11词） | 适合视角转换型（如函数空间、渐近视角）或“破除权衡型”工作 |
| **5** | **算法缩写名 + 冒号 + 完整说明** | **4 篇 (5.0%)** | `[Acronym]: [核心机制与网络任务]` | • `NEXT: In-Network Nonconvex Optimization`（2016, 4词）<br>• `OrthoNet: Multilayer Network Data Clustering`（2020, 5词）<br>• `ByRDiE: Byzantine-resilient distributed coordinate descent for decentralized learning`（2019, 8词）<br>• `DeepTrace: Learning to Optimize Contact Tracing in Epidemic Networks with Graph Neural Networks`（2025, 13词） | 仅当你提出的是**具有标志性的全新通用框架或深度图学习架构**时使用 |

### 3. TSIPN 题目逐字避坑细节
1. **必带“网络/图基因词”**：题目中几乎必须明确出现至少一个锚定 TSIPN 期刊范围的词——如 `Graph(s)`、`Network(s)`、`Distributed`、`Decentralized`、`Federated`、`Consensus`、`Topology`、`Simplicial`、`Over Adaptive Networks`、`In-Network`、`Multi-Agent`。如果题目里完全看不出“网络或图”的影子，主编初审就可能建议转投 TSP 或其他刊物！
2. **慎用廉价形容词**：少用 `Novel`、`Efficient`、`Effective`、`Improved` 连环叠罗汉；注意 `Analysis of...` 在 TSIPN **并不禁忌**（当你的核心贡献确实是严格的闭式特征值/收敛理论分析时，如 `TSIPN_001`、`TSIPN_050`），但绝不要写中式直译的 `Research on...` 或 `Study on...`。
3. **Title Case 规范**：所有实词及长度 ≥4 字母的介词（如 `Over`、`With`、`From`、`Despite`、`Using`）首字母大写，短介词/冠词小写，冒号后首词永远大写，结尾无句号 `.`。

---

## 第二部分：摘要（Abstract）——185 词的“理论优先型”精密结构

IEEE TSIPN 摘要与偏工程的 AI/视觉顶刊存在一个**极其震撼的实证反差**——如果你照搬 CV 摘要写法，审稿人一眼就会觉得“画风不对”！

### 1. 80 篇 TSIPN 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | 实证解读与避坑指南 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 135 词 | **158 词** | **185.0 词** | 187.2 词 | **215 词** | 244 词 | **最佳靶心：160–215 词**（IEEE 官方硬上限通常为 250 词，单自然段、无引用 `[1]`、无独立编号公式） |
| **总句数** | 5 句 | **6 句** | **7.0 句** | 7.7 句 | **9 句** | 11 句 | **最佳靶心：6–9 句**，每句约 22–28 词，逻辑密度极高 |
| **含 `% / dB` 刷榜式量化提升数字比例** | — | — | **0.0%** | — | — | — | **震撼发现！** TSIPN 摘要几乎**不写**“准确率涨了 +1.8% / PSNR 高了 0.9 dB”这种刷榜式数字，而是**用严谨的数学性质与理论速率说话**（如 `R-linear convergence rate`、`dynamic regret bound`、`permutation equivariance`、`closed-form MSE`、`up to F Byzantine agents`）！ |
| **摘要末尾附代码 URL 比例** | — | — | **1.2%** | — | — | — | 不同于 TGRS（53.2% 摘要放 GitHub），TSIPN 极少把 URL 放进摘要（开源链接通常放在 Introduction 末尾或 Experiments 脚注中，全文开源率 20.0%） |

### 2. 逐句级功能解剖：80 篇摘要的 `S1 → S_last` 黄金地图

基于 `corpus_summary.json` 对 80 篇 TSIPN 摘要的逐句角色统计，TSIPN 摘要的典型节奏是**“1–2 句快速立背景与痛点 → 3–5 句重兵铺陈数学机制与理论保证 → 1 句简洁收束数值与实测验证”**：

| 句位 | 这一句话的唯一逻辑目的 | 80 篇实证分布特征 | TSIPN 高频地道句首模板（来自 `top_openers_by_role`） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定网络/图问题背景或直接点明研究对象** | **67.5% (54/80)** 为背景与任务重要性；17.5% 交代现有范式；12.5% 开门见山直奔主题 | • `[Graph/Network Task] aims to / provides an efficient representation for ...`<br>• `Distributed optimization / Graph signal processing (GSP) has attracted significant attention in ...`<br>• `In this paper, we consider/study the problem of ...`（极简理论风开门见山！） |
| **S2** | **交代现有主流范式并顺势暴露数学/网络痛点** | **56.3% (45/80)** 交代现有范式与上下文；**13.8%** 直接引出痛点；**21.3%** 已进入机制说明 | • `Existing decentralized optimization / graph learning algorithms typically rely on [Ideal Assumption], which ...`<br>• `However, [FL / graphs / these local problems] are vulnerable to / unable to / suffer from [Root Cause].`<br>• `Although [Static/Known-Support Case] has been extensively studied, [Relaxed Realistic Case] remains challenging.` |
| **S3** | **正式提出本文算法/算子（Proposal）或展开首层数学机制** | **75.0% (60/80)** 已进入技术机制/理论结果；**18.8% (15/80)** 在此句提出总方案 | • **`In this paper, we`**（全库最高频句首，**18 次**！）`propose / develop / introduce [Algorithm/Operator], which ...`<br>• `To overcome these shortcomings / To address this requirement, we propose ...` |
| **S4–S5** | **精准阐述核心数学构造 / 局部更新机制 / 算子性质** | S4–S5 合计 **~73%** 集中于技术机制与数学原理阐述 | • `Specifically, each agent / the proposed scheme ...`<br>• `To this end, we ...` / `By exploiting the structure of ...` / `Relying on spectral graph theory, we ...` |
| **S6（或 S_penultimate）** | **宣告硬核理论保证（收敛率 / 稳定性界 / 闭式误差 / 隐私或可辨识性）！★ TSIPN 摘要的灵魂句！** | **倒数第 2 句高达 83.8% (67/80)** 为技术机制或**理论证明结论**！ | • `In particular, we show / prove that [Algo] converges to [optimum/stationary point] at an R-linear / geometric / sublinear rate under [mild network conditions].`<br>• `Furthermore, we derive a closed-form / dynamic regret bound / stability bound / sufficient condition for ...` |
| **S_last（末句）** | **数值仿真与真实网络验证收束（常兼提合成+实测数据）** | **32.5% (26/80)** 纯实验验证句；**56.3% (45/80)** 将理论发现与实验验证融合收束；8.8% 总结意义 | • `Numerical results / Extensive experiments on both synthetic and real-world [networks/data] demonstrate that [Algo] outperforms state-of-the-art methods [under Condition X].`<br>• `Simulations further confirm our theoretical findings.` |

### 3. 双流派真刊摘要逐句解剖示范

#### 示范 A（流派 A · GSP/图采样理论）：`TSIPN_006`（IEEE TSIPN 2025，153 词，7 句，紧凑如手术刀！）
> - **【S1 背景锚定】** *Finite time-vertex graph signals (FTVGS) provide an efficient representation for capturing spatio-temporal correlations across multiple data sources on irregular structures.*
> - **【S2 理想假设缺口 1】** *Although sampling and reconstruction of FTVGS with known spectral support have been extensively studied, the case of unknown spectral support requires further investigation.*（精准点出旧理论前提：频谱支撑已知！）
> - **【S3 实践约束痛点 2】** *Existing random sampling methods may extract samples from any vertex at any time, but such strategies are not friendly in practice, where sampling is typically limited to a subset of vertices and moments.*（点出真实网络物理限制！）
> - **【S4 提出方案】** *To address this requirement, we propose a subset random sampling scheme for FTVGS.*
> - **【S5 核心机制】** *Specifically, we first randomly select a subset of rows and columns to form a submatrix, followed by random sampling within that submatrix.*
> - **【S6 理论保证 ★】** *In theory, we provide sufficient conditions for reconstructing the original FTVGS with high probability.*（TSIPN 灵魂句：给出高概率重构充分条件定理！）
> - **【S7 重构算法+实验收束】** *Additionally, we introduce a reconstruction framework incorporating low-rank, sparsity, and smoothness priors (LSSP), and verify the feasibility of the reconstruction and the effectiveness of the framework through experiments.*

#### 示范 B（流派 B · 分布式隐私优化）：`TSIPN_009`（IEEE TSIPN 2024，173 词，10 句，教科书级闭环！）
> - **【S1 宏观背景】** *Distributed optimization is manifesting great potential in multiple fields, e.g., machine learning, control, and resource allocation.*
> - **【S2 安全痛点】** *Existing decentralized optimization algorithms require sharing explicit state information among the agents, which raises the risk of private information leakage.*
> - **【S3–S4 现有修补方案的两难权衡】** *To ensure privacy security, combining information security mechanisms, such as differential privacy and homomorphic encryption, with traditional decentralized optimization algorithms is a commonly used means. However, this would either sacrifice optimization accuracy or incur heavy computational burden.*（一针见血戳破旧路线的“精度 vs. 算力”死结！）
> - **【S5 提出本文算法】** *To overcome these shortcomings, we develop a novel privacy-preserving decentralized optimization algorithm, called PPSD, that combines gradient tracking with a state decomposition mechanism.*
> - **【S6–S7 核心数学机制】** *Specifically, each agent decomposes its state associated with the gradient into two substates. One substate is used for interaction with neighboring agents, and the other substate containing private information acts only on the first substate and thus is entirely agnostic to other agents.*（不用一个公式，两句话把核心机制讲得清清楚楚！）
> - **【S8 理论保证 1：收敛率 ★】** *For the strongly convex and smooth objective functions, PPSD attains a R-linear convergence rate.*
> - **【S9 理论保证 2：隐私性 ★】** *Moreover, the algorithm can preserve the agents’ private information from being leaked to honest-but-curious neighbors.*
> - **【S10 实验验证收束】** *Simulations further confirm the results.*（极致克制，绝不虚吹百分比！）

---

## 第三部分：关键词（Index Terms）——5 词精准锁定 TSIPN 审稿池

在 IEEE TSIPN 投稿系统中，`Index Terms` 直接决定副主编（Associate Editor）把你的稿件派发给 **GSP 谱理论审稿人**、**分布式优化审稿人**，还是 **图学习/网络推理审稿人**。

### 1. 精确统计与格式规则（n = 64）
- **数量分布**：中位数 **5.0 个**，均值 **5.0 个**，黄金区间 **4–5 个**（P10–P90：4–7 个）。
- **字母顺序规范**：arXiv 预印本作者较随意（仅 **12.9%** 排序），但 **IEEE TSIPN 正式出版规范要求 `Index Terms` 严格按英文字母 A–Z 升序排列**，首词首字母大写，其余除专有名词/全大写缩写（如 `ADMM`, `GNN`, `IoT`, `PDMM`）外均小写，逗号分隔，末尾加句号 `.`。
  - *规范示范*：`Index Terms—Consensus, decentralized optimization, directed graphs, gradient tracking, privacy preservation.`
- **语料 Top 18 高频关键词（来自 `corpus_summary.json`）**：
  - 流派 A 高频：`graph signal processing` (13)、`graph learning` (5)、`graph neural networks` (3)、`community detection` (2)、`spectral clustering` (2)、`graph Laplacian`、`directed graphs`、`simplicial complexes`、`time-varying graph signals`、`Sobolev smoothness`；
  - 流派 B 高频：`distributed optimization` (5)、`consensus` (4)、`social networks` (4)、`internet of things` (3)、`wireless sensor networks` (3)、`sensor networks` (3)、`machine learning` (3)、`federated learning` (2)、`differential privacy` (2)、`diffusion strategy` (2)、`social learning` (2)、`distributed learning` (2)、`non-convex optimization` (2)、`successive convex approximation` (2)。

### 2. 纯外行“TSIPN 四层选词法”（凑出最精准的 5 个词）
1. **第 1 层：期刊母领域词（1 个）**——锚定 TSIPN 大类，如 `graph signal processing`、`distributed optimization`、`network topology inference`、`topological signal processing`、`federated learning`。
2. **第 2 层：网络/图拓扑特征词（1 个）**——凸显“over Networks”灵魂，如 `directed graphs`、`time-varying graphs`、`simplicial complexes`、`multi-agent networks`、`wireless sensor networks`。
3. **第 3 层：核心数学工具/算法词（1–2 个）**——锁定懂理论的审稿人，如 `gradient tracking`、`primal-dual splitting`、`ADMM`、`Sobolev norm`、`Chebyshev polynomial approximation`、`successive convex approximation`。
4. **第 4 层：具体任务或现实约束词（1 个）**——精准界定贡献边界，如 `Byzantine resilience`、`differential privacy`、`missing data`、`signal denoising`、`asynchronous algorithms`。

---

## 第四部分：Introduction 与 Related Work——为什么 74.3% 的 TSIPN 不设独立 Related Work？

这是跨界作者投稿 TSIPN 时**最容易写错结构**的地方！看一眼 80 篇语料的真实结构统计（`parsed_n = 74`）：

### 1. 惊人的章节结构实证数据

| 结构决策指标 | 实证比例 / 统计值 | 深度解读与操作建议 |
| :--- | :---: | :--- |
| **独立设置 `II. Related Work`** | **仅 25.7%**（约 1/4） | 与 TGRS（75.6% 设独立 RW）完全相反！仅当你处于高度细分且流派极杂的方向（如 GNN / 联邦学习 / 传染病追踪，`TSIPN_008`、`TSIPN_017`、`TSIPN_034`）时，才建议单设 `II. Related Work`。 |
| **第 II 节直入 `System Model / Preliminaries / Problem Formulation`** | **37.8%** | Top 第 II 节标题：`PROBLEM FORMULATION`、`PRELIMINARIES`、`BACKGROUND`、`SYSTEM MODEL`、`SYSTEM MODEL AND PROBLEM FORMULATION`！ |
| **文献融入引言后直接进入领域核心模型/方法** | **36.5%** | 合计 **74.3%** 的 TSIPN 论文把文献综述**高度浓缩并融入 `I. Introduction`**（常以小标题 `A. Related Work` / `B. Main Contributions` / `C. Notation` 或紧凑自然段组织），第 II 节立刻开始严密数学建模！ |
| **正文一级节数** | **中位 7.0 节**（均值 6.9，Q1–Q3：6–7 节） | 因为 TSIPN 常把“预备知识/建模”、“所提算法”、“收敛性/稳定性/隐私理论分析”、“数值仿真”拆为独立的一级大节（而非把理论和算法揉在一个巨无霸 Methodology 里）！ |
| **Introduction 英文词数** | **中位 1,276.5 词**（Q1–Q3：**1,035–1,656 词**，P10–P90：803–1,890 词） | 因为约 3/4 的文章将 Related Work 融入了引言，TSIPN 引言体量偏大（约占正文 12%–16%），逻辑密度极高！ |

### 2. IEEE TSIPN 引言的“黄金六段逐段蓝图”（约 1,100–1,600 词）

如果你采用 TSIPN 最主流的**“融合综述 + 直入数学建模”**路线（占 74.3%），直接按以下 6 段推进（每段功能毫不含糊）：

1. **第 1 段（宏观网络场景 + 核心任务数学直觉，150–200 词）**
   - 锚定真实网络物理系统（如无线传感器网、物联网、脑功能网络、多智能体协同、社交/传染病网络），清晰交代为什么该任务必须在图/网络上求解（例如集中式汇聚带宽/隐私不可行，或数据天然驻留在不规则图拓扑上）。
2. **第 2–3 段（高度凝练的文献脉络与“分类精准批判”，450–650 词）**
   - **严禁流水账式逐篇罗列 `[1] did A, [2] did B`！** 必须按**数学机制或假设条件**把前人归类为 2–3 个阵营（例如：同步算法 vs. 异步算法；无向图拉普拉斯 vs. 有向图 Hermitian 算子；DP 噪声法 vs. 加密法），**每一阵营的最后 1 句必须直戳其“数学假设死穴”**（例如：要求双随机矩阵无法用于有向图、引入噪声破坏精确收敛、高阶矩阵幂破坏稀疏度）。
   - *高阶加分技巧*：如果该方向算法流派繁多（如分布式优化），可在引言或第 II 节放一张**“现有算法假设与收敛率对比小表”**（详见手册 `03`），让审稿人一眼看到你的空白生态位！
3. **第 4 段（本文总方案与核心数学洞见，180–250 词）**
   - 以 `To bridge this gap / To overcome these limitations, in this paper/article, we propose ...` 引出你的框架；用非公式化的高屋建瓴语言点破**核心数学洞见**（如：“我们的关键观察是拉普拉斯的 Hadamard 幂在频谱上与常规幂行为相近但严格保持稀疏性”）。
4. **第 5 段（显式贡献列表 Contributions，180–260 词）**
   - **实证统计**：33.8%（27/80）采用显式编号/圆点列表，其中 **3 条占 40.7%（11 篇）、4 条占 29.6%（8 篇）**——**3–4 条是最稳妥的黄金条数**！其余 58.8% 采用自然段隐含表述、7.5% 为叙事段落。**强烈建议初学者用显式 3–4 条编号列表**，帮审稿人省力抓重点！
   - **真刊标杆写法剖析（摘自 `verbatims.txt`）**：
     - `TSIPN_009`（2024）模式——**“机制创新 → 与现有理论范式的本质区分 → 严格收敛/隐私定理”**：
       > `1) We develop a state decomposition based privacy-preserving decentralized optimization algorithm, termed as PPSD, for unbalanced digraphs. Specifically, ...`
       > `2) In contrast to the privacy notions in unobservability [42], [43] and opacity [44]–[46] based methods, which only consider protecting the exact value, our privacy ...`
     - `TSIPN_017`（2024）模式——**“加粗短标题 + 一句亮明和旧方法的差异”**：
       > `1) New robust fully asynchronous algorithms over general topology. Different from the existing works, the proposed R-FAST method allows each node to ...`
     - `TSIPN_020`（2023）& `TSIPN_025`（2022）模式——**“框架提出 + 关键技术/理论变体 + 严格数学证明（收敛率/方差界） + 合成与实测验证”**。
   - **TSIPN 贡献列表铁律**：至少有 **1 条**专门亮出你的**数学理论保证**（证明了什么速率/稳定性/可辨识性/方差界，且说明放宽了哪条经典假设！），切忌把“我们在 3 个数据集上跑了实验”单独水成一条毫无理论含量的贡献。
5. **第 6 段（全文结构导读 `Organization` + 图与矩阵符号说明 `Notation`，120–180 词）★ TSIPN 标志性特征！**
   - 语料中 **17.5%** 在引言末尾给出全文结构导读（`The remainder of this paper is organized as follows...`）；
   - **更关键的 TSIPN 特色段落——`Notation`（符号约定段）**：几乎所有高分 TSIPN 论文都会在引言末尾（或 Section II 开头）用 80–120 词集中统一全篇的**线性代数 + 图论符号**，杜绝后文几十个公式出现歧义：
     - 标量小写斜体 $x$，向量粗体小写 $\mathbf{x}$，矩阵粗体大写 $\mathbf{X}$，集合/图花体 $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$；
     - 节点邻居集合 $\mathcal{N}_i$（有向图区分入邻居 $\mathcal{N}_i^{\text{in}}$ 与出邻居 $\mathcal{N}_i^{\text{out}}$）；
     - 图移位算子（GSO）$\mathbf{S}$、邻接矩阵 $\mathbf{A}$、度矩阵 $\mathbf{D}$、图拉普拉斯 $\mathbf{L} = \mathbf{D} - \mathbf{A}$；
     - 转置 $(\cdot)^\top$、共轭转置 $(\cdot)^{\mathsf{H}}$、Hadamard 逐元素积 $\odot$、Kronecker 积 $\otimes$、欧氏/Frobenius 范数 $\|\cdot\|_2, \|\cdot\|_F$、期望 $\mathbb{E}[\cdot]$、单位阵 $\mathbf{I}_N$ 与全 1 向量 $\mathbf{1}_N$。

### 3. 如果单设 `II. Related Work`（25.7% 情形）该怎么写？
若你的论文涉及 GNN、拓扑深度学习或联邦学习（文献分支多，放在引言里会超过 2,000 词显得臃肿），则独立设立 `II. RELATED WORK`（约 600–900 词），严格遵守**“三步走”**：
1. **按 2–3 个清晰技术脉络分子节**（如 `A. Spectral Graph Neural Networks`、`B. Higher-Order Graph Convolutions`）；
2. **只批判，不流水账**：按“共同底层数学机制 + 共同局限”打包对比引用；
3. **每个小节最后 1 句必须回扣本文**（`Different from the aforementioned approaches, our method avoids [explicit eigendecomposition / dense matrix powers / synchronous barriers] by ...`）。
