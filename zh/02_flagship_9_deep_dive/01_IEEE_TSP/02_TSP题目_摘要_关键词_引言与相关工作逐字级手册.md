# IEEE TSP 题目、摘要、关键词、引言与相关工作逐字级手册

> **数据依据**：本手册全部量化指标均来自 ``01_IEEE_TSP/papers/`` *(公开版略)* 内 **220 篇已核验 IEEE TSP 全文（96.8% 为 2024–2026 年最新发表论文）** 的逐篇解析统计，并结合 19 篇官方正刊 PDF 与 18 篇跨方向标杆论文逐字精读提炼而成。

---

## 第一部分：题目（Title）——极简克制的“数学名片”

与计算机视觉或遥感 AI 期刊热衷“花哨模型缩写名 + 冒号”截然不同，IEEE TSP 的题目极其讲究**精准、克制、学术厚重感**——审稿人看一眼题目，就要立刻读出你的**核心理论工具/算法范式**与**精确信号处理问题**。

### 1. 精确字数统计（`n = 220`）

| 统计指标 | 最小值 | P10 | Q1（下四分位） | **中位数（最佳靶心）** | 均值 | Q3（上四分位） | P90 | 最大值 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **英文词数** | 3 词 | 6 词 | **8 词** | **10.0 词** | 9.8 词 | **12 词** | 14 词 | 17 词 |

- **黄金铁律**：把题目严格控制在 **8–12 个英文词**（80% 论文在 6–14 词之间，最高仅 17 词——**绝不要写超过 15 词的冗长句子式标题！**）。
- **冒号使用率**：仅 **27.3%（60/220 篇）** 的 TSP 论文带冒号 `:`（远低于视觉/遥感顶刊的 55%+）。在 TSP 中，**不要强行造一个生硬的英文缩写名硬加冒号**，直述清楚问题与理论工具反而更显顶级底气！

### 2. 220 篇总结出的“6 大起名范式”与真刊范例

| 排名 | 起名结构范式 | 样本数与占比 | 结构公式 | 真刊原题范例（来自本库 220 篇） | 适用流派 |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **1** | **方法/框架 + `for` + 任务/系统** | **89 篇 (40.5%)** | `[核心算法/理论框架] for [具体信号处理任务/系统]` | • `Flexible WMMSE Beamforming for MU-MIMO Movable Antenna Communications` (8词)<br>• `Communication-Efficient Decentralized Linear Precoding for Massive MU-MIMO Systems` (8词)<br>• `A New Approach for Graph Signal Separation Based on Smoothness` (10词)<br>• `Diffusion Stochastic Optimization for Min-Max Problems` (6词) | **全流派绝对首选！** 稳重、经典、零风险 |
| **2** | **双段冒号结构（主题 + 理论/方法维度）** | **38 篇 (17.3%)** | `[物理现象/理论结构/任务]: [理论分析、框架或双核心]` | • `A Universal Low-Dimensional Subspace Structure in Beamforming Design: Theory and Applications` (11词)<br>• `Near-Field 3D Localization via MIMO Radar: Cramér–Rao Bound Analysis and Estimator Design` (13词)<br>• `Distributed Graph Learning From Smooth Data: A Bayesian Framework` (9词)<br>• `Combating Interference for Over-the-Air Federated Learning: A Statistical Approach via RIS` (11词) | **理论+算法双核论文极佳！** 尤其是“CRB 分析 + 估计器设计”或“理论 + 应用” |
| **3** | **任务 + `via / with / using` + 核心机制** | **33 篇 (15.0%)** | `[待解信号处理任务] via/with/using [数学机制/理论保证]` | • `Wasserstein Distributionally Robust Graph Learning via Algorithm Unrolling` (8词)<br>• `Differentially Private Distributed Optimization Over Time-Varying Unbalanced Networks With Linear Convergence Rates` (12词)<br>• `Manifold Graph Signal Restoration Using Gradient Graph Laplacian Regularizer` (9词)<br>• `Batch SLAM With PMBM Data Association Sampling and Graph-Based Optimization` (10词) | 当你的**数学机制或收敛速率结果（如 Linear Convergence Rates）最亮眼**时强推 |
| **4** | **极简直述复合名词短语** | **32 篇 (14.5%)** | `[限定修饰词 + 核心概念/任务名词]` | • `Massive Synchrony in Distributed Antenna Systems` (6词)<br>• `Learning Graph ARMA Processes From Time-Vertex Spectra` (7词)<br>• `Distributionally Robust Receive Combining` (4词)<br>• `Direct Multipath-Based SLAM` (3词) | 理论大牛或高度凝练的原创概念专属，惜字如金、气场极强 |
| **5** | **缩写/专属方法名 + 冒号 + 说明** | **22 篇 (10.0%)** | `[MethodName]: [核心功能或理论保障]` | • `DANSE: Data-Driven Non-Linear State Estimation of Model-Free Process in Unsupervised Learning Setup` (12词)<br>• `Bayesian KalmanNet: Quantifying Uncertainty in Deep Learning Augmented Kalman Filter` (10词)<br>• `QuantFactor REINFORCE: Mining Steady Formulaic Alpha Factors With Variance-Bounded REINFORCE` (10词)<br>• `Polynomial Graphical Lasso: Learning Edges From Gaussian Graph-Stationary Signals` (9词) | **流派 C（模型驱动深度学习/展开/统计学习）** 常用，方便同行引用 |
| **6** | **观点/设问/前瞻式标题** | **6 篇 (2.7%)** | `[精准科学论断]` 或 `[尖锐理论设问?]` | • `Random ISAC Signals Deserve Dedicated Precoding` (6词)<br>• `Rethinking WMMSE: Can Its Complexity Scale Linearly With the Number of BS Antennas?` (13词)<br>• `How Does CP Length Affect the Sensing Range for OFDM-ISAC?` (10词) | 当你有**强反直觉定理或重审经典算法（Rethinking）的硬核突破**时，极其吸睛！ |

### 3. IEEE TSP 题目格式与避坑规范
1. **Title Case 规则**：所有实词及长度 ≥4 个字母的介词/连词（`With`, `From`, `Over`, `Using`, `Based`）首字母大写；冠词与短介词（`a, an, the, of, in, on, for, to, via, and`）小写；**冒号后首词一律大写**。
2. **慎用廉价形容词**：尽量避免 `Novel and Effective`、`Improved`、`High-Performance` 等空泛词。如果你写 `Optimal`、`Low-Complexity`、`Linear Convergence`、`Variance-Bounded`，**正文必须有对应的严格定理证明！**（TSP 审稿人极度较真：标题写 `Optimal`，若正文只求了局部驻点，必然被猛批！）
3. **避免生僻缩写**：仅在业内公认通用缩写（`MIMO`, `OFDM`, `ISAC`, `RIS`, `WMMSE`, `SLAM`, `DOA`, `CRB`）时可在标题直接出现，其余一律写全称；结尾不加句号 `.`。

---

## 第二部分：摘要（Abstract）——逐句级功能地图与真刊全文精拆

在 IEEE TSP 里，摘要是一份**195 词左右的严谨数学与算法简报**。IEEE 官方规定：单一自然段、无参考文献编号 `[1]`、避免复杂独立公式、所有缩写首次出现必须先写全称（即使题目里出现过！）。

### 1. 219 篇 TSP 摘要精确量化画像

| 统计指标 | P10 | Q1 | **中位数** | 均值 | Q3 | P90 | 实证解读（对比视觉/AI 顶刊的震撼差异！） |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **英文词数** | 145 词 | **169 词** | **197.0 词** | 198.8 词 | **228 词** | 256 词 | **最佳靶心：180–225 词**（短小精悍，每句话都载满信息密度） |
| **总句数** | 6 句 | **7 句** | **8.0 句** | 8.1 句 | **9 句** | 11 句 | **最佳靶心：7–9 句**，每句约 22–26 词 |
| **含工程量化百分点比例** | — | — | **仅 1.8%** | — | — | — | **极大特色！** TSP 摘要极少写“准确率提高 1.23%”，而是重墨报告**理论结论**（如“证明了低维子空间结构”、“推导了闭式 CRB 与 4.77 dB 理论增益上界”、“达到 $O(1/\sqrt{T})$ 收敛率”）！ |
| **摘要内附代码 URL 比例** | — | — | **仅 2.7%** | — | — | — | TSP 习惯把开源链接放在引言脚注或仿真节首段，摘要末句留给数值验证与核心结论 |

### 2. 逐句级解剖：TSP 摘要的“8 句黄金架构”（来自 219 篇位置标注统计）

统计 219 篇 TSP 摘要从 `S1` 到 `S_last` 的逐句角色分布，我们发现 TSP 摘要**极快进入硬核技术与理论结果**（从 S3 到倒数第 2 句，**59%–69% 的句子全部在讲数学模型、定理结论与算法机制**！）：

| 句位 | 这一句话的唯一目的 | 219 篇实证占比特征 | 高频标准句首模板（直接来自 220 篇高频提取） |
| :---: | :--- | :--- | :--- |
| **S1** | **锚定信号处理任务/系统背景与核心目标** | **67.1% (147/219)** 为领域背景与任务重要性；15.5% 交代范式；11.0% 开门见山直奔主题 | • `[Task/System] plays a crucial role in [Domain], where ...`<br>• `This paper addresses/investigates/considers the problem of [Exact Problem] in [System].`（TSP 极其喜欢开篇直入！） |
| **S2** | **交代现有范式并迅速刺出数学/物理核心痛点** | **53.0% (116/219)** 交代现有上下文/设定，**21.9% (48/219)** 立刻转折给核心痛点（S2–S3 为痛点爆发区） | • `However, existing methods often face/suffer from [High Complexity / Unbounded Error / Idealized Assumption].`<br>• `However, [Physical Reality, e.g., random signaling / spherical wavefront] introduces [Mathematical Difficulty], which impairs ...` |
| **S3** | **正式提出本文理论框架 / 数学问题建模** | **25.6%** 提出核心目标（S3–S4 合计 **52%+** 正式立标），**58.9%** 已切入机制推导 | • `In this paper, we ...`（全库第一高频，45 次！） / `In this work, we ...`（17 次）<br>• `To address these challenges/issues, we formulate/analyze [General Optimization / Estimation Problem] ...` |
| **S4** | **亮出最核心的“理论突破 / 基本极限 / 结构定理”** | **62.6% (137/219)** 阐述理论结果或数学机制 | • `We prove that [any stationary point / the optimal estimator] exhibits [Exact Structural Property / Closed-Form Expression].`<br>• `First, we derive the [FIM / CRB / analytical MSE / convergence rate] and analyze its asymptotic scaling with respect to [Parameters].` |
| **S5** | **展开基于该理论结构设计的核心算法 1** | **68.5% (150/219)** 为技术机制/算法推导主干 | • `Building upon / Leveraging this [structure/property], we propose a [low-complexity / provably convergent] algorithm based on [MM / ADMM / PDD / AO] ...`<br>• `Specifically, we reformulate the subproblems into [Tractable Form] and develop [Algorithm 1] ...` |
| **S6** | **展开算法 2 / 分布式或低复杂度扩展 / 收敛与复杂度保证** | **60.7% (133/219)** 深化算法扩展与理论保证 | • `Furthermore, we extend/decentralize the algorithm to [General / Distributed / NLoS Scenario], guaranteeing [convergence to stationary points / O(·) complexity / low interaction cost].`<br>• `Theoretically, we show that the proposed algorithm achieves [convergence rate / unbiasedness / bounded variance] without requiring [restrictive old assumption].` |
| **S7（倒数第 2 句）** | **揭示更广普适性 / 核心理论权衡洞察** | **64.4% (141/219)** 在倒数第 2 句收束核心理论机制或广义推广 | • `Notably, the proposed [structure/framework] is broadly applicable to [ISAC / IRS / general settings].`<br>• `Our analytical findings reveal fundamental tradeoffs between [Metric A] and [Metric B].` |
| **S8（末句）** | **数值仿真 / 实测验证对理论与算法的双重印证** | **44.3% (97/219)** 为仿真与实验验证；**40.6% (89/219)** 直接以核心理论/方法结论收尾 | • `Extensive numerical/simulation results demonstrate that [the proposed algorithm] approaches the [CRB / theoretical bound] and significantly outperforms [existing benchmarks].`<br>• `Numerical experiments validate our theoretical analyses and confirm the efficacy/versatility of the proposed approach.` |

### 3. 真刊逐句解剖示范：`TSP_001`（IEEE TSP 2025 官方正刊，189 词，8 句，教科书级标杆！）

> **原题**：*A Universal Low-Dimensional Subspace Structure in Beamforming Design: Theory and Applications*
>
> - **【S1 领域背景与核心任务】** *Beamforming design plays a crucial role in multiantenna systems, with numerous methods proposed to optimize key performance metrics such as spectral efficiency and power consumption.*（1 句精准定位，不讲废话。）
> - **【S2 精准刺出两大硬痛点】** *However, these methods often face two major challenges: high computational complexity and excessive communication overhead in distributed implementations.*（两个痛点清晰并列，后面全篇严格围绕这两点展开！）
> - **【S3 提出统一数学问题框架】** *This paper addresses these challenges by analyzing a general beamforming optimization framework—referred to as the standard-form beamforming problem—which encompasses various beamforming design tasks.*（不是解一个特例，而是抽象出一个“标准型通用框架”，格局瞬间拉满！）
> - **【S4 亮出皇冠级核心定理】** *We prove that any positive stationary point of this problem exhibits a low-dimensional subspace (LDS) structure, enabling the development of low-complexity and communication-efficient beamforming algorithms.*（强动词 **`We prove that`** 直接亮出 TSP 最值钱的理论核心！）
> - **【S5 实例化落地算法 + 收敛保证】** *As an illustrative example, we leverage the LDS structure to propose a computationally efficient beamforming algorithm for weighted sum rate maximization in coordinated multi-cell systems, with provable convergence to stationary points.*（回应痛点 1：低复杂度 + 可证收敛！）
> - **【S6 分布式推广 + 交互开销独立性】** *Furthermore, we decentralize the algorithm for distributed coordinated beamforming, ensuring low interaction costs independent of the number of base station antennas.*（精准回应痛点 2：分布式低交互！）
> - **【S7 升华通用适用边界】** *Notably, the proposed LDS structure is broadly applicable to a wide range of beamforming problems, including integrated sensing and communication (ISAC), intelligent reflecting surfaces (IRS), and beyond.*（点出理论普适性，极大拔高学术价值！）
> - **【S8 仿真双重验证收尾】** *Extensive numerical simulations validate the effectiveness and versatility of our approach, particularly the general applicability of the LDS structure.*（干净收尾，呼应 S4 与 S7，零多余字！）

---

## 第三部分：关键词（Index Terms）——4 层选词法与排序规范

### 1. 精确统计（`n = 180`）
- **数量分布**：中位数 **5.0 个**，均值 **4.7 个**，黄金区间 **4–5 个**（P10–P90 为 3–6 个）。
- **字母顺序实证真相**：实测显示，本库 arXiv 预印本中按字母排序的占 **19.1%**，已出版正刊样本中占 **5.9%**（说明部分 TSP 作者和排版编辑并未像 TGRS 那样严格强制重排）；**但 IEEE Author Guidelines 官方规范依然明确建议按英文字母 A–Z 顺序排列**（首词首字母大写，其余除专有名词与缩写外小写，逗号分隔，末尾加句号 `.`）。因此**最规范无瑕疵的做法仍是严格按 A–Z 排序**！
  - 示例：`Index Terms—Beamforming design, Cramér–Rao bound (CRB), integrated sensing and communication (ISAC), movable antenna (MA), nonconvex optimization.`

### 2. 给外行的“4 层黄金选词法”（挑出 4–5 个最能匹配精准审稿人的词）
1. **第 1 层：一级学科/系统领域词（1 个）**——锚定 TSP 副主编（AE）分稿大类（如 `graph signal processing`, `integrated sensing and communication (ISAC)`, `massive MIMO`, `federated learning`, `MIMO radar`）。
2. **第 2 层：核心信号处理任务词（1 个）**——精准标定问题类型（如 `channel estimation`, `beamforming design`, `direction-of-arrival estimation`, `near-field localization`, `graph learning`, `multi-object tracking`）。
3. **第 3 层：核心数学工具 / 理论基准词（1–2 个）**——匹配懂你数学推导的硬核审稿人（如 `Cramér–Rao bound`, `nonconvex optimization`, `decentralized optimization`, `tensor decomposition`, `variational Bayesian inference`, `algorithm unrolling`, `random finite sets`）。
4. **第 4 层：本文独特物理约束或理论特性词（1 个）**——突出创新切入点（如 `movable antenna`, `beyond diagonal RIS`, `smooth graph signal`, `quantization`, `differential privacy`, `ambiguity function`）。

- **220 篇 TSP 高频关键词 Top 榜单（2024–2026 热词风向）**：`graph signal processing` (12)、`channel estimation` (10)、`federated learning` (7)、`integrated sensing and communication (ISAC)` (8)、`massive MIMO` (5)、`graph learning` (5)、`graph neural networks` (4)、`OFDM` (4)、`decentralized optimization` (4)、`quantization` (4)、`weighted MMSE` (3)、`distributed optimization` (3)、`tensor decomposition` (3)、`beamforming design` (3)、`ambiguity function` (3)、`Bayesian optimization` (3)、`multiobject tracking` (3)、`Gaussian process` (3)、`unsupervised learning` (3)、`differential privacy` (2)、`matrix completion` (2)。

---

## 第四部分：Introduction 与 Related Work——TSP 最震撼的结构真相！

> **纯外行最容易踩的“跨刊照搬大坑”**：
> 如果你照搬 CVPR / IEEE TGRS 的模板，在 TSP 里写一个短短 900 词的 `I. Introduction`，然后大张旗鼓地单开一节 `II. Related Work` 写 1,000 词文献综述——**你立刻就会显得像个外行！**

### 1. 硬核实证真相：91.0% 的 IEEE TSP 论文**不设独立的 Related Work 节！**

对 210 篇成功解析出一级章节树的 IEEE TSP 论文做结构统计，呈现出与视觉/遥感期刊**截然相反**的黄金格局：

| 一级章节结构模式 | 篇数与占比（`n=210`） | 典型章节流向 | 什么时候采用？ |
| :--- | :---: | :--- | :--- |
| **模式 A（绝对主流）：文献综述融入 `I. INTRODUCTION`，第 II 节直接进入 `System Model / Preliminaries / Problem Formulation`** | **107 篇 (51.0%)** | `I. Introduction → II. System Model / Preliminaries / Problem Formulation → III. Theoretical Analysis (CRB/Properties) → IV. Algorithm Design → V. Numerical/Simulation Results → VI. Conclusion` | **IEEE TSP 默认首选！** 尤其是流派 A（雷达/ISAC/MIMO/估计）与流派 B（优化/分布式/GSP），先快速在引言梳完文献，第 II 节立刻亮出严谨数学模型！ |
| **模式 B（第二主流）：文献综述融入 `I. INTRODUCTION`，第 II 节直接展开核心方法或问题背景分析** | **84 篇 (40.0%)** | `I. Introduction → II. [Domain-Specific Problem/Analysis] → III. [Proposed Algorithm/Theory] → IV. Simulation Results → V. Conclusion` | 当模型极简（如单一方程盲源分离或分布式相位同步）时，第 II 节直接切入核心问题推导与理论展开。 |
| **模式 C（少数例外）：独立设置 `II. RELATED WORK(S)`** | **仅 19 篇 (9.0%)** | `I. Introduction → II. Related Work → III. Problem Formulation → IV. Method → V. Experiments → VI. Conclusion` | **仅推荐给流派 C（偏机器学习/强化学习/深度图网络，如 `TSP_026`）**，或需要跨越两个完全不同社区（如金融量化 + RL）做深度对比的论文。 |

- **210 篇高频第 II 节标题实证 Top 榜单**：
  - `II. SYSTEM MODEL`（42 篇）
  - `II. PRELIMINARIES`（25 篇）
  - `II. PROBLEM FORMULATION`（11 篇）
  - `II. SYSTEM MODEL AND PROBLEM FORMULATION`（10 篇）
  - `II. SYSTEM MODEL AND PRELIMINARIES`（6 篇）
  - `II. SIGNAL MODEL AND PROBLEM FORMULATION`（4 篇）
  - `II. PROBLEM DEFINITION`（4 篇） / `II. BACKGROUND`（4 篇）
  - 仅 9 篇叫 `II. RELATED WORK(S)`！

**为什么 IEEE TSP 几乎把 Related Work 全部并入 `I. INTRODUCTION`？**
因为信号处理论文的“核心主菜”是**数学模型、性能极限推导与算法定理**，正文往往长达 6–8 节、55 个公式。把前人工作按清晰脉络直接融入引言（甚至可在 `I. Introduction` 内设小节 `A. Literature Review / Related Works` 与 `B. Contributions and Organization`，如 `TSP_001`、`TSP_023`！），能让审稿人在读完第 2 页时就立刻看到第 II 节的硬核 `System Model`，绝不拖泥带水！

---

### 2. IEEE TSP“长引言”逐段写作蓝图（中位数 1,499 词，约 1.8–2.5 页双栏）

正因为合并了文献综述与符号约定，220 篇 TSP 的 Introduction 词数显著长于其他工科期刊：
- **中位数**：**1,499 词**（均值 1,519 词），**黄金区间：1,233–1,774 词**（P10–P90：978–1,968 词）。

对于初学者，把 TSP 的 `I. INTRODUCTION` 严格拆解为 **6 大功能块**（如超过 1,500 词，强烈推荐像 `TSP_001` 一样用小标题 `A. Related Works / Motivation`、`B. Main Contributions`、`C. Organization and Notation` 分层，读起来极其清爽！）：

1. **块 1：应用背景与核心信号处理问题定位（150–220 词，1 段）**
   - 迅速锁定技术演进背景（如 6G ISAC、Massive MU-MIMO、分布式传感器网络、大规模图数据）与待解核心数学/估计/优化问题，配 3–6 篇高引权威综述或开山之作 `[1]–[6]`。
2. **块 2：系统化文献脉络梳理与“精准归类批判”（500–750 词，2–3 段或小节 `A. Literature Review`）**
   - **千万不要写成流水账！** 按数学范式或物理假设把前人工作分成 **2–3 个清晰流派**（例如 `TSP_001` 把波束赋形分成 `1) Spectral Efficiency Maximization` 与 `2) Power Minimization`，或按“集中式 vs 分布式”、“经典模型驱动 vs 深度学习”、“远场平面波 vs 近场球面波”分类）；
   - 对每一类，点明代表作的核心数学工具，随后立刻用 `However` 指出该类方法在**复杂度阶数、理想假设、收敛条件或物理建模**上的致命硬伤；
   - **高分加分项**：对于分布式优化、收敛速率、图滤波等方向，可以直接在引言或第 II 节放一张 **Table I 特性/收敛速率对比汇总表**（如 `TSP_009`、`TSP_010`、`TSP_011`、`TSP_012`），把本文与 5–8 篇代表前人工作在“凸性假设 / 拓扑条件 / 复杂度 / 收敛率”上的压倒性优势一表对比到底！
3. **块 3：本文研究动机与核心数学直觉（180–250 词，1 段）**
   - 承上启下，明确说出为了破解上述数学鸿沟，本文提出的新视角或核心洞见（例如：“我们反其道而行之，不直接求高维矩阵逆，而是先证明任意正驻点必落于低维子空间……”）。
4. **块 4：显式贡献列表 Contributions（220–350 词，详看下方第 3 节）**
   - 把你的“理论建模 → 核心定理/极限 → 高效算法与收敛/复杂度证明 → 仿真/实测验证”逐条锚定！
5. **块 5：全文结构导读段 Organization（60–90 词，26.8% 论文采用）**
   - 因为 TSP 章节多（中位 **7.0 节**，且常含多个理论/算法子节与附录），加上一段简明的 `The remainder of this paper is organized as follows...` 非常有助于审稿人把握全篇数学地图。
6. **块 6：符号约定段 `Notation`（80–130 词，IEEE TSP 绝对标志性标配！）**
   - **几乎所有高水准 TSP 论文都会在 Section I 末尾单独用一段 `Notation:` 统一全篇数学符号**，避免后面 55 个公式里反复解释转置、共轭转置、Frobenius 范数、复高斯分布！
   - **拿来即用的标准 TSP `Notation` 段**：
     > *Notation:* Boldface lowercase and uppercase letters denote vectors and matrices, respectively (e.g., $\mathbf{x}$ and $\mathbf{X}$), while calligraphic letters denote sets (e.g., $\mathcal{S}$). The operators $(\cdot)^{\mathsf{T}}$, $(\cdot)^{*}$, $(\cdot)^{\mathsf{H}}$, $(\cdot)^{-1}$, and $(\cdot)^{\dagger}$ represent the transpose, conjugate, Hermitian transpose, inverse, and Moore–Penrose pseudoinverse, respectively. $\mathbb{R}^{M \times N}$ and $\mathbb{C}^{M \times N}$ denote the spaces of $M \times N$ real and complex matrices. $\|\cdot\|_2$, $\|\cdot\|_F$, $\mathrm{Tr}(\cdot)$, $\mathrm{rank}(\cdot)$, and $\mathrm{diag}(\cdot)$ denote the Euclidean norm, Frobenius norm, trace, rank, and diagonalization operator, respectively. $\mathbf{I}_N$ is the $N \times N$ identity matrix, $\mathbb{E}[\cdot]$ denotes statistical expectation, $\Re\{\cdot\}$ and $\Im\{\cdot\}$ extract the real and imaginary parts, and $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ represents the circularly symmetric complex Gaussian distribution with mean $\boldsymbol{\mu}$ and covariance $\boldsymbol{\Sigma}$.

---

### 3. Contribution（贡献）怎么写才够“TSP 味”？（220 篇实证规律 + 真刊逐字示范）

#### （1）精确统计规律（`n = 220`）
- **风格分布**：
  - **显式圆点/编号列表（`•` / `1)`）**：**105 篇（47.7%）** —— 最推荐！清晰直白，审稿人 10 秒抓全你的理论与算法卖点；
  - **融入叙述正文（None/Implicit）**：**101 篇（45.9%）** —— 传统老派理论大牛常用；
  - **独立总结段落（Narrative Prose）**：**14 篇（6.4%）**。
- **条数分布（在 105 篇显式列表论文中）**：
  - **4 条贡献**：**42 篇（40.0%）** —— TSP 第一高频！
  - **3 条贡献**：**33 篇（31.4%）** —— TSP 第二高频！
  - **3–4 条合计占 71.4%！**（2 条占 7.6%，5 条占 13.3%，6 条占 7.6%）。
  - **黄金建议**：**严格写 3 条或 4 条**，精准对应“① 问题建模与理论洞察/CRB → ② 关键结构定理/唯一性/误差界 → ③ 低复杂度算法与收敛证明 → ④ 推广扩展与数值/实测验证”。

#### （2）真刊原味 Contribution 逐字示范（直接取自 `verbatims.txt`）

- **示范 A（优化理论+收敛率型，`TSP_010`, 2024）**：
  > *Our main contributions in this work are as follows:*
  > - *We introduce and analyze a new variant of stochastic optimistic gradient that achieves a convergence rate of $\mathcal{O}(1/T^{1/2})$ in finding the primal solution under the nonconvex-PL setting. Our analysis improves the existing performance bound by addressing the issue of large batch size [8]. We also provide insights into theoretical limitations that prevent the conventional stochastic optimistic gradient from achieving better results.*
  > - *We extend the applicability of stochastic optimistic gradient to a fully distributed setting. We consider left-stochastic combination matrices, which are more general than the doubly-stochastic setting considered in [15], [21], [35], [36], [37], [39]. We also carry out convergence analysis...*
  - **亮点拆解**：每一条都同时包含 **精确数学结果（$\mathcal{O}(1/T^{1/2})$）+ 明确对比前人突破了哪条具体假设（去大 batch、左随机取代双随机）+ 精确引用被超越的文献 `[8], [15]...`！**

- **示范 B（理论建模+唯一性+闭式误差型，`TSP_007`, 2024）**：
  > *The main contributions of this article are as follows:*
  > - *Based on additional consideration of the smoothness criteria of graph signals on the graph of other signals alongside their corresponding graphs, new methods are proposed for both noiseless and noisy data, which outperform previous methods.*
  > - *In case of $K = 2$, the uniqueness of our separation method with noiseless data is shown up to the indeterminacy of the average values of the signals. Additionally, a fixed point algorithm is proposed in this case.*
  > - *In case of complement graphs, closed-form formulas are derived for the estimation error of both our method and the method of [14].*
  - **亮点拆解**：绝不喊空口号！精确标出**成立条件（$K=2$、无噪、补图）与精确边界（up to the indeterminacy of the average values）**——这正是 TSP 审稿人最信任的极致数学诚实！

- **示范 C（分布鲁棒+算法展开融合型，`TSP_019`, 2025）**：
  > *The contributions of this study are as follows:*
  > - *We propose a smoothness-based graph learning model from a distributionally robust perspective. Leveraging modern reformulation techniques, we reformulate the problem into a tractable form, where robustness is achieved via a regularizer whose weight is equivalent to the uncertainty set size. Our framework builds an interpretable bridge between robustness and graph regularizers. Furthermore, we theoretically analyze the OOS performance of the proposed graph estimator...*
  > - *We propose an ADMM algorithm to solve the induced problem and [unroll it into an interpretable neural architecture]...*
  - **亮点拆解**：先立**理论等价桥梁**与**样本外风险理论分析**，再给**优化算法与展开落地**，流派 C 论文的满分开局！

---

> **下一篇衔接**：门面和长引言搭稳之后，如何组织全篇 **55 个编号公式、6 条定理与证明、Algorithm 伪代码、蒙特卡洛/CRB 仿真图与 62 篇真刊矢量提取 HEX 配色、精简表格以及参考文献**？请继续阅读 [`03_TSP方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md`](./03_TSP方法论凝练_实验设计_图表构建_配色与讨论结论文献全手册.md)。
