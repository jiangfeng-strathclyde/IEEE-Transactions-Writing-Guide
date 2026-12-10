# IEEE TSIPN 逐字级写作模板与改稿逻辑自检清单

> **使用说明**：
> - **零基础写初稿**：从头到尾按 `[方括号]` 中的中文角色提示逐句填空，即可搭出一篇完全契合 **IEEE Transactions on Signal and Information Processing over Networks（IEEE TSIPN）** 理论深度、章节节奏与信号处理学会排版规范的正刊（Regular Paper）英文骨架。
> - **已有草稿定向改稿**：将你的草稿逐段贴在本模板旁，重点核对“图/网络符号闭环”、“理论定理与 Remark 深度”、“蒙特卡洛/合成+实测双轨实验”以及文末 **30 条 TSIPN 投稿红线自检清单**。
> - **双子流派标注**：`[流派 A]` 适用于图信号处理（GSP）、图学习、拓扑辨识、单纯复形与 GNN 理论论文；`[流派 B]` 适用于分布式/去中心化优化、共识、通信压缩、隐私与抗拜占庭联邦学习论文。

---

## 一、Title（题目模板｜严格控制 7–12 词，仅 22.5% 带冒号，重精炼克制）

- **模板 T1（TSIPN 第一主力，占 33.8%：`方法/算子 for 网络任务`）**：
  > `[Core Mathematical Method / Operator] for [Graph / Distributed Task] Over [Network Topology Constraint]`
  > *真刊范例*：`Privacy-Preserving Push-Pull Method for Decentralized Optimization via State Decomposition`（9 词）
- **模板 T2（第二主力，占 26.3%：`任务 via/with 机制或约束`）**：
  > `[Specific Network/Graph Task] With/Via [Core Mechanism or Realistic Constraint]`
  > *真刊范例*：`Online Joint Topology Identification and Signal Estimation from Streams with Missing Data`（12 词）
- **模板 T3（古典直述复合名词，占 17.5%）**：
  > `[Concise Modifier + Core Network Signal/Optimization Noun Phrase]`
  > *真刊范例*：`Subset Random Sampling and Reconstruction of Finite Time-Vertex Graph Signals`（10 词）
- **模板 T4（双段冒号视角转换型，占 17.5%）**：
  > `[Core Trade-off / Problem Domain]: [Novel Mathematical Perspective or Sparse/Resilient Architecture]`
  > *真刊范例*：`Higher-Order GNNs Meet Efficiency: Sparse Sobolev Graph Neural Networks`（9 词）

---

## 二、Abstract（摘要逐句填空模板｜严格控制 160–215 词，6–9 句，单一自然段，无引用，无 `% / dB` 刷榜自吹，突出理论保证！）

```text
[S1 网络/图背景与任务锚定（约20-25词）]
[Specific Graph/Network Task, e.g., Decentralized nonconvex optimization / Time-varying graph signal reconstruction] plays a fundamental role in [multi-agent networks / sensor networks / large-scale machine learning].

[S2 现有主流范式与理想假设死穴（约25-30词）]
Existing [distributed / spectral GSP / graph learning] algorithms predominantly rely on [Ideal Assumption, e.g., undirected symmetric topologies / synchronous error-free communication / known spectral support / expensive eigendecomposition], which [inevitably break down / incur prohibitive computational or communication overhead / sacrifice exact convergence accuracy] in practical [directed / time-varying / bandwidth-constrained / adversarial] networks.

[S3 提出本文方案（约20-25词；TSIPN 最经典句首 "In this paper, we"）]
To overcome these limitations, in this paper, we propose [MethodName / a novel Operator/Algorithm], a [core positioning, e.g., fully asynchronous / state-decomposition-based / sparse higher-order] framework for [Specific Task] over [Target Network Class].

[S4 核心数学机制 1（约25-30词，不用公式讲透核心原理）]
Specifically, [by exploiting / relying on] [Core Mathematical Tool, e.g., spectral graph theory / Hadamard powers of the graph Laplacian / monotone operator splitting / state decomposition], [each agent / the proposed scheme] [exact local operation or graph filter construction].

[S5 核心数学机制 2 / 计算或通信优势（约20-25词）]
This design effectively [eliminates the impact of data heterogeneity / preserves matrix sparsity / avoids explicit eigendecomposition / conceals private gradient states from honest-but-curious neighbors] while requiring only [O(1) per-iteration complexity / local neighbor communications / partial local updates].

[S6 硬核理论保证 1——收敛率 / 稳定性 / 可辨识性（约25-30词 ★ TSIPN 摘要灵魂句！）]
Under mild assumptions on [network connectivity and objective smoothness], we theoretically prove that [MethodName] achieves [an R-linear / geometric convergence rate for strongly convex objectives and an O(1/T) sublinear rate for general nonconvex problems / a tight perturbation stability bound / high-probability exact recovery / a dynamic regret bound].

[S7 理论深挖或额外保证（可选，约20-25词）]
Furthermore, we derive [a closed-form expression for the steady-state mean-square error / a rigorous local differential privacy bound / sufficient sampling conditions], revealing the explicit interplay between [algorithmic performance] and [network spectral properties, e.g., algebraic connectivity / Perron eigenvector].

[S8 合成与真实网络实验收束（约20-25词，克制大气，拒绝堆叠零散百分比）]
Numerical experiments on both synthetic [random graphs / unbalanced digraphs] and real-world [sensor / brain / traffic / federated learning] datasets corroborate our theoretical findings and demonstrate the superior performance of [MethodName] over state-of-the-art methods.
```

---

## 三、Index Terms（关键词模板｜4–5 个，严格按 A–Z 字母序排列，末尾句号 `.`）

```text
[流派 A 示例]
Index Terms—Directed graphs, graph Laplacian, graph neural networks, graph signal processing, spectral stability.

[流派 B 示例]
Index Terms—Byzantine resilience, consensus, decentralized optimization, gradient tracking, privacy preservation.
```

---

## 四、Section I. INTRODUCTION（引言逐段填空模板｜目标 1,100–1,600 词，74.3% TSIPN 融合综述不单设 Related Work）

### 第 1 段：网络/图系统背景 + 为什么必须“over Networks”（150–200 词）
```text
Modern [cyber-physical systems / wireless sensor networks (WSNs) / biological and social networks] generate massive volumes of structured data residing on irregular network topologies [1]–[3]. In such networked environments, [centralized data aggregation / standard Euclidean processing] is often infeasible due to [strict communication bandwidth budgets, privacy constraints, lack of a central coordinator, or non-Euclidean relational geometry] [4], [5]. Consequently, [Specific Task, e.g., distributed optimization / graph signal reconstruction / network topology inference] over graphs has emerged as a cornerstone problem across [signal processing, distributed control, and networked machine learning] [6]–[8].
```

### 第 2–3 段：按“数学机制与假设边界”浓缩梳理前人工作并精准刺穿痛点（450–650 词）
```text
Over the past decade, substantial efforts have been devoted to [Specific Task], which can be broadly categorized into [two/three] lines of research. The first class of methods [9]–[13] [简述阵营1核心数学机制，如 consensus-based first-order algorithms / spectral Chebyshev filters / smoothness-based graph learning]. While theoretically well-understood under [理想假设1，如 undirected doubly-stochastic mixing matrices / static known topologies], these methods fail when [真实网络条件1，如 the communication graph is directed and column-stochastic only / edge weights are asymmetric]. A second body of literature [14]–[18] attempts to address [条件1] via [阵营2机制，如 Push-Sum / Hermitian Laplacians / differential privacy noise injection]. However, these approaches still suffer from [深层数学痛点，如 severe accuracy-privacy trade-off / O(N^3) eigendecomposition complexity / loss of sparsity under high-order matrix powers / sensitivity to packet losses and data heterogeneity] [19]–[21].

*(若前人工作极多，在此顺势引出 Table I：`Table I summarizes the key theoretical assumptions, topology requirements, and convergence rates of representative prior methods in comparison with our proposed framework.`)*
```
> *提示*：如果本方向分支极其庞杂（如 GNN / 联邦学习，占 25.7%），可将第 2–3 段精简为 1 段核心痛点（250 词），并紧接单独设立 `II. RELATED WORK`（600–800 词）。

### 第 4 段：本文方案提出与核心数学洞见（180–250 词）
```text
To bridge this theoretical and algorithmic gap, in this paper, we propose [MethodName], a [core mathematical characterization] framework for [Specific Task] over [Target Network Topology]. Our central insight is that [一句话点破核心数学观察——例如：the Hadamard power of the graph Laplacian exhibits spectral behavior analogous to its regular matrix power while strictly preserving graph sparsity / decomposing each node's auxiliary gradient state into an interactive substate and a private substate decouples privacy protection from exact consensus convergence]. Leveraging this principle, [MethodName] [用 2 句自然语言讲清核心迭代或算子构造如何同时化解上述矛盾].
```

### 第 5 段：显式贡献列表 Contributions（严格 3–4 条，至少 1 条专讲硬核定理！180–250 词）
```text
The main contributions of this paper are summarized as follows:
1) [新算法/新图算子短标题]: We formulate [Specific Problem] under [Relaxed Realistic Network Constraint] and propose [MethodName], which [核心数学机制] while [核心计算/通信/稀疏优势，如 avoiding explicit eigendecomposition / requiring only local one-hop neighbor exchanges].
2) [硬核理论保证短标题 ★ 必写！]: Through rigorous [spectral / Lyapunov / monotone-operator / mean-square] analysis, we prove that [MethodName] achieves [exact theoretical guarantee: e.g., an R-linear convergence rate under strongly convex smooth costs and O(1/T) stationarity for nonconvex objectives / provable stability against graph perturbations / rigorous zCDP privacy guarantees], explicitly quantifying the dependence on [network topology parameters, e.g., algebraic connectivity / spectral gap].
3) [扩展特性或结构洞见短标题]: Unlike prior works [xx]–[xx] that require [旧方法强假设], we further establish [附加理论结果，如 optimal online bit-allocation rule / superior variance of Rademacher vs. Gaussian Monte Carlo estimators / permutation equivariance and simplicial-awareness].
4) [合成与真实网络闭环实证]: Extensive numerical experiments on both synthetic random graphs ([ER, SBM, RGG / unbalanced digraphs]) and real-world networked datasets ([Molène / NOAA / brain fMRI / Non-IID MNIST]) confirm our theoretical predictions and demonstrate significant gains in [accuracy / convergence speed / communication efficiency / resilience].
```

### 第 6 段：全文导读（Organization）+ 图与矩阵符号约定（Notation）★ TSIPN 标志性段落！（120–180 词）
```text
The remainder of this paper is organized as follows. Section II introduces the graph/network preliminaries and formulates the problem. Section III develops the proposed [MethodName] algorithm and analyzes its computational and communication complexity. Section IV establishes the main theoretical guarantees. Section V presents numerical evaluations on synthetic and real-world networks, and Section VI concludes the paper.

Notation: Throughout this paper, scalars, vectors, and matrices are denoted by lowercase italic ($x$), lowercase boldface ($\mathbf{x}$), and uppercase boldface ($\mathbf{X}$) letters, respectively, while sets and graphs are denoted by calligraphic letters ($\mathcal{V}, \mathcal{G}$). The operators $(\cdot)^\top$, $(\cdot)^{\mathsf{H}}$, $\mathrm{tr}(\cdot)$, $\odot$, and $\otimes$ denote transpose, Hermitian transpose, trace, Hadamard (elementwise) product, and Kronecker product, respectively. We use $\|\cdot\|_2$ and $\|\cdot\|_F$ for the Euclidean/spectral norm and Frobenius norm, $\mathbf{I}_N$ for the $N \times N$ identity matrix, $\mathbf{1}_N$ for the all-ones vector of length $N$, and $\mathbb{E}[\cdot]$ for mathematical expectation. For a graph $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$ with $|\mathcal{V}| = N$ nodes, $\mathcal{N}_i$ (or $\mathcal{N}_i^{\text{in}}, \mathcal{N}_i^{\text{out}}$ for digraphs) denotes the neighbor set of node $i$, and $\mathbf{S}$ (or $\mathbf{L} = \mathbf{D} - \mathbf{A}$) denotes the graph shift operator (graph Laplacian).
```

---

## 五、Section II. PRELIMINARIES AND PROBLEM FORMULATION（预备知识、模型与标准假设）

```text
II. PRELIMINARIES AND PROBLEM FORMULATION

A. Network/Graph Model (and Spectral/Communication Preliminaries)
Consider a [undirected / unbalanced directed / time-varying] network modeled as a graph $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$ with node set $\mathcal{V} = \{1, \dots, N\}$ and edge set $\mathcal{E} \subseteq \mathcal{V} \times \mathcal{V}$.
- [流派 A 接续]: A graph signal is defined as a vector $\mathbf{x} \in \mathbb{R}^N$ (or time-vertex signal $\mathbf{X} \in \mathbb{R}^{N \times T}$). Let $\mathbf{S} \in \mathbb{R}^{N \times N}$ (e.g., adjacency $\mathbf{A}$ or Laplacian $\mathbf{L} = \mathbf{D} - \mathbf{A}$) denote the graph shift operator (GSO) with eigendecomposition $\mathbf{S} = \mathbf{V}\mathbf{\Lambda}\mathbf{V}^{\mathsf{H}}$, where the Graph Fourier Transform (GFT) of $\mathbf{x}$ is $\tilde{\mathbf{x}} = \mathbf{V}^{\mathsf{H}}\mathbf{x}$.
- [流派 B 接续]: Each agent $i \in \mathcal{V}$ communicates exclusively with its immediate neighbors $j \in \mathcal{N}_i$ using [row-stochastic / column-stochastic / doubly-stochastic] mixing weights $w_{ij} > 0$ if $(j,i) \in \mathcal{E}$ and $w_{ij} = 0$ otherwise.

B. Problem Formulation
- [流派 A 示例]: Given noisy and partially observed graph signals $\mathbf{y}_t = \mathbf{M}_t (\mathbf{x}_t + \mathbf{n}_t)$, our objective is to jointly recover the underlying signal $\mathbf{x}_t$ and/or infer the graph operator $\mathbf{S}$ by solving:
    $\min_{\mathbf{X}, \mathbf{S} \in \mathcal{S}} \; \mathcal{L}_{\text{data}}(\mathbf{X}, \mathbf{Y}) + \gamma_1 \mathcal{R}_{\text{graph}}(\mathbf{X}, \mathbf{S}) + \gamma_2 \mathcal{R}_{\text{struct}}(\mathbf{S})$,          (1)
  where $\mathcal{S}$ denotes the feasible set of valid graph Laplacians/GSOs, and $\gamma_1, \gamma_2 > 0$ are regularization parameters.
- [流派 B 示例]: The $N$ agents cooperatively solve the decentralized optimization problem:
    $\min_{\mathbf{x} \in \mathbb{R}^d} \; F(\mathbf{x}) \triangleq \frac{1}{N} \sum_{i=1}^{N} f_i(\mathbf{x}) + g(\mathbf{x})$,          (1)
  where $f_i: \mathbb{R}^d \to \mathbb{R}$ is a private local cost function known only to agent $i$, and $g(\cdot)$ is a common convex (possibly nonsmooth) regularizer.

C. Standing Assumptions (★ TSIPN 审稿人必查模块！)
To establish rigorous theoretical guarantees, we introduce the following standard assumptions:
- Assumption 1 (Network Connectivity / Mixing Matrix): The graph $\mathcal{G}$ is [strongly connected / $B$-connected / contains two spanning trees sharing a common root], and the mixing matrix $\mathbf{W}$ satisfies [doubly/row/column stochasticity with spectral gap $\sigma_2 < 1$].
- Assumption 2 (Objective Smoothness & Convexity / Graph Signal Smoothness): Each local function $f_i$ is $L$-smooth, i.e., $\|\nabla f_i(\mathbf{x}) - \nabla f_i(\mathbf{y})\|_2 \le L \|\mathbf{x} - \mathbf{y}\|_2$ for all $\mathbf{x}, \mathbf{y} \in \mathbb{R}^d$ [and $\mu$-strongly convex, if applicable]. (流派 A: The true graph signal satisfies bounded Sobolev/Dirichlet energy $\mathrm{tr}(\mathbf{X}^\top \mathbf{L} \mathbf{X}) \le c_0$, or the perturbation satisfies $\|\mathbf{E}\|_2 \le \epsilon$.)
- Assumption 3 (Noise / Compression / Adversary Model): The stochastic gradient noise $\boldsymbol{\xi}_i^k$ is unbiased with bounded variance $\mathbb{E}[\|\boldsymbol{\xi}_i^k\|_2^2] \le \sigma^2$ (or: at most $F$ neighbors of each regular node are Byzantine).
```

---

## 六、Section III & IV. PROPOSED ALGORITHM & THEORETICAL ANALYSIS（算法、伪代码、定理、证明与 Remark 骨架）

```text
III. PROPOSED [METHODNAME] ALGORITHM

A. Core Mathematical Mechanism & Derivation
To resolve [痛点1与痛点2] without violating [网络约束], we construct [核心算子/状态分解/分裂迭代]:
    [Eq. (2) – Eq. (8): 清晰展示每一步的数学推导，例如局部计算步、辅助追踪变量更新步、邻居聚合通信步，或稀疏 Sobolev 滤波层 / 原对偶分裂步]

B. Algorithmic Summary (Algorithm 1 伪代码标准骨架 — 61.2% TSIPN 标配！)
---------------------------------------------------------------------------
Algorithm 1: Proposed [MethodName] over [Directed/Time-Varying] Networks
---------------------------------------------------------------------------
Input: Initial states $\{\mathbf{x}_i^0\}_{i=1}^N$, step-size $\alpha > 0$, mixing weights $\mathbf{W}$, max iterations $K$.
Output: Estimated network solution $\{\mathbf{x}_i^K\}_{i=1}^N$ (or graph operator $\hat{\mathbf{S}}$).
1: Initialize local auxiliary variables $\mathbf{y}_i^0 = \nabla f_i(\mathbf{x}_i^0)$ for each node $i \in \mathcal{V}$.
2: for $k = 0, 1, \dots, K-1$ do
3:     for each node $i \in \mathcal{V}$ in parallel do
4:         [Local Communication]: Broadcast compressed/decomposed message $\mathbf{m}_i^k$ to out-neighbors $j \in \mathcal{N}_i^{\text{out}}$ and receive $\{\mathbf{m}_l^k\}_{l \in \mathcal{N}_i^{\text{in}}}$.
5:         [Local State Update]: Update $\mathbf{x}_i^{k+1}$ using Eq. (X).
6:         [Auxiliary / Dual / Graph Update]: Update $\mathbf{y}_i^{k+1}$ using Eq. (Y).
7:     end for
8: end for
---------------------------------------------------------------------------

C. Computational and Communication Complexity (56.2% TSIPN 标配！)
At each iteration $k$, each node $i$ evaluates [one local gradient / sparse matrix-vector product] incurring $\mathcal{O}([d \text{ or } K|\mathcal{E}_i|])$ arithmetic operations, strictly avoiding [the $\mathcal{O}(N^3)$ eigendecomposition / dense matrix inversion]. Regarding communication overhead, each node transmits only [$d$ scalars / $b$-bit quantized vectors] exclusively to its one-hop neighbors, which scales independently of the global network size $N$.

---------------------------------------------------------------------------
IV. THEORETICAL ANALYSIS (★ 82.5% TSIPN 核心章节！)

In this section, we establish the [convergence rate / perturbation stability / privacy / identifiability] guarantees of [MethodName]. Detailed proofs of all technical lemmas and theorems are deferred to the Appendix to preserve readability.

Lemma 1 (Consensus & Tracking Error Contraction / Spectral Equivalence):
Under Assumptions 1–3, the [consensus error $\|\mathbf{X}^k - \mathbf{1}\bar{\mathbf{x}}^{k\top}\|_F$ and gradient tracking error] satisfy the coupled linear inequality:
    $\mathbf{e}^{k+1} \preceq \mathbf{G}(\alpha) \mathbf{e}^k + \mathbf{b}^k$,          (15)
where the system matrix $\mathbf{G}(\alpha)$ has spectral radius $\rho(\mathbf{G}(\alpha)) < 1$ whenever $0 < \alpha < \bar{\alpha}$.
Proof: See Appendix A.

Theorem 1 (Main Convergence / Stability / Dynamic Regret Guarantee):
Suppose Assumptions 1–3 hold and the step-size satisfies $0 < \alpha \le \alpha_{\max}(\mu, L, \sigma_2)$. Then, the sequence $\{\mathbf{x}_i^k\}$ generated by Algorithm 1 satisfies:
    $\mathbb{E}\left[\frac{1}{N}\sum_{i=1}^N \|\mathbf{x}_i^k - \mathbf{x}^*\|_2^2\right] \le C_1 \rho^k + C_2(\alpha, \sigma^2, \sigma_2)$,          (18)
where $\rho \in (0,1)$ denotes the explicit geometric contraction factor. (非凸版本：$\frac{1}{K}\sum_{k=0}^{K-1} \mathbb{E}[\|\nabla F(\bar{\mathbf{x}}^k)\|_2^2] \le \mathcal{O}(1/\sqrt{NK}) + \mathcal{O}(1/(K(1-\sigma_2)^2))$.)
Proof Sketch: Combining Lemma 1 with the descent inequality of the global Lyapunov function $V^k = \dots$ yields (18); full derivations are provided in Appendix B.

Remark 1 (Physical & Topological Insight — ★ 极度提分段落！):
Theorem 1 reveals two fundamental insights into the network dynamics: First, [解释网络谱间隙 $1-\sigma_2$ 或代数连通度 $\lambda_2(\mathbf{L})$ 如何定量控制收敛速度或稳态误差]. Second, in contrast to [Prior Method A] [xx] which suffers from a non-vanishing bias proportional to data heterogeneity $\zeta^2$, [MethodName] completely eliminates the heterogeneity floor and recovers the exact linear rate $\mathcal{O}(\rho^k)$ (matching centralized gradient descent up to the topology factor $(1-\sigma_2)^{-1}$).
```

---

## 七、Section V. NUMERICAL EXPERIMENTS（高价值表骨架 + 合成/真实图双轨 + 图注 + 四步归因）

### 1. 标准子节排布
- `A. Experimental Setup and Baselines`（合成随机图参数、真实网络数据集统计、蒙特卡洛试验次数 `M = 50/100`、对比基线引用与超参公平调优协议）
- `B. Synthetic Graph/Network Validation & Theoretical Verification`（重点验证理论预测曲线与蒙特卡洛仿真点的精确贴合，以及跨网络规模 $N$ / 连通度 $p$ / 噪声 SNR / 拜占庭数 $F$ 的敏感性曲线）
- `C. Real-World Network Applications`（真实传感器网/气象网/脑网/交通网/引文网或 Non-IID 联邦学习基准对比）

### 2. TSIPN 最具杀伤力的两张标准表骨架（中位 2 张表，少而精！）

#### （1）理论假设与收敛/复杂度对比表骨架（Table I — 放引言或 Section III 末尾效果极佳！）
> **TABLE I**  
> COMPARISON OF THEORETICAL PROPERTIES, TOPOLOGY REQUIREMENTS, AND COMPLEXITY WITH REPRESENTATIVE METHODS.

| Algorithm | Network Topology | Async / Packet Loss | Privacy / Resilience | Objective Class | Convergence Rate | Comm. Cost / Iter |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline-1 [xx] | Undirected (DS) | Sync only | None | Strongly Convex | $\mathcal{O}(\rho^k)$ | $2d$ |
| Baseline-2 [xx] | Unbalanced Digraph | Sync only | DP (Biased) | Strongly Convex | Suboptimal floor | $2d$ |
| Baseline-3 [xx] | Time-Varying Digraph | Bounded delay | None | Nonconvex | $\mathcal{O}(1/\sqrt{K})$ | $3d$ |
| **[MethodName] (Ours)** | **Unbalanced / General** | **Fully Async + Loss** | **Exact Privacy / Byzantine** | **SC & Nonconvex** | **R-Linear / $\mathcal{O}(1/K)$** | **$d$ (or $b$-bit)** |

#### （2）合成与真实网络定量对比表骨架（Table II — 38.8% 最优加粗/次优下划线，21.2% 报 `mean ± std`）
> **TABLE II**  
> QUANTITATIVE COMPARISON ON REAL-WORLD NETWORK DATASETS (MEAN ± STD OVER 20 MONTE CARLO TRIALS). BEST IN **BOLD**, SECOND-BEST <u>UNDERLINED</u>.

| Method | Molène Weather (NRMSE ↓) | NOAA Sensor (NRMSE ↓) | Brain fMRI (Edge F1 ↑) | Runtime (s) ↓ |
| :--- | :---: | :---: | :---: | :---: |
| Classic-Spectral [xx] | 0.184 ± 0.012 | 0.215 ± 0.015 | 0.742 ± 0.018 | 14.82 |
| Recent-TSIPN'23 [xx] | 0.142 ± 0.009 | 0.171 ± 0.011 | 0.816 ± 0.014 | <u>3.45</u> |
| Recent-TSIPN'24 [xx] | <u>0.129 ± 0.008</u> | <u>0.156 ± 0.010</u> | <u>0.848 ± 0.012</u> | 4.12 |
| **[MethodName] (Ours)** | **0.108 ± 0.006** | **0.131 ± 0.008** | **0.889 ± 0.009** | **1.64** |

### 3. TSIPN 参数自包含图注（Figure Caption）模板（黄金靶心 30–40 词）
- **理论-仿真贴合收敛图**：
  > `Fig. 4. Optimality gap $\|\mathbf{x}^k - \mathbf{x}^*\|_2^2$ (log scale) versus communication rounds $k$ over an unbalanced directed Erdős–Rényi graph ($N = 50$, edge probability $p = 0.2$, averaged over 100 Monte Carlo runs). Solid curves denote theoretical bounds from Theorem 1, matching empirical markers closely.`
- **真实网络信号重构/拓扑图**：
  > `Fig. 7. Signal reconstruction NRMSE versus missing-data ratio on the Molène weather sensor network ($N = 37$, $T = 744$, $\text{SNR} = 10\text{ dB}$). Shaded bands indicate one standard deviation across 50 random sampling realizations.`

### 4. 实验结果“回扣定理四步归因段”模板
```text
[Step 1 宏观论断] Fig. 4 illustrates the convergence trajectories of [MethodName] compared against [Baseline A–C] over the unbalanced directed network.
[Step 2 关键收敛阶与数值锚定] Consistent with the R-linear rate established in Theorem 1, [MethodName] decays linearly on the logarithmic scale and reaches a $10^{-8}$ optimality gap within [420] communication rounds—outperforming [Baseline B] by a factor of [2.4×] while [Baseline C (DP)] plateaus at an irreducible error floor of [$10^{-2}$].
[Step 3 拓扑与理论机制归因] This advantage directly reflects our state-decomposition / sparse Sobolev mechanism analyzed in Remark 1: as network connectivity increases from $p=0.1$ to $p=0.3$ (Fig. 5), the spectral gap $1-\sigma_2$ widens and all curves accelerate precisely in proportion to the theoretical factor $\rho$ in (18).
[Step 4 边界现象诚实剖析] Under extreme packet-loss rates exceeding [50%], a slight variance uptick is observed during transient iterations due to delayed buffer updates, yet asymptotic convergence remains strictly preserved.
```

---

## 八、Section VI. CONCLUSION & APPENDIX（结论与证明附录模板）

### Conclusion（目标 150–250 词，6–10 句，过去时/完成时，提炼理论本质而非复读摘要）
```text
In this paper, we studied [Core Network Problem] over [Target Graph/Network Class] and developed [MethodName], a [core characterization] framework grounded in [Key Mathematical Principle]. By integrating [Core Mechanism 1] with [Core Mechanism 2], the proposed approach successfully overcomes the [old fundamental trade-off] without imposing [restrictive classical assumptions, e.g., symmetric graphs / full synchronization / eigendecomposition]. Our theoretical analysis established [summarize core convergence rate, stability bound, or closed-form MSE result], explicitly characterizing how network topology governs achievable performance. Extensive simulations on synthetic random graphs and real-world networked datasets confirmed both the tightness of our theoretical bounds and the practical advantages of [MethodName] over existing methods. While our current analysis assumes [1 句诚实交代已知理论边界，如 static graph support or Lipschitz smoothness], this framework opens promising avenues for future research, including extensions to [具体方向 1：time-varying higher-order simplicial/hypergraph topologies] and [具体方向 2：jointly optimizing communication quantization and asynchronous scheduling under nonconvex objectives].
```

### Appendix 证明附录骨架
```text
APPENDIX A: PROOF OF LEMMA 1
Starting from the update equations (X)–(Y) and applying the Cauchy–Schwarz and Young's inequalities together with Assumption 1–2, we obtain ... (逐行清晰编号关键中间不等式) $\blacksquare$

APPENDIX B: PROOF OF THEOREM 1
Define the composite Lyapunov function $V^k \triangleq \dots$. Substituting Lemma 1 into the descent bound of $F(\bar{\mathbf{x}}^k)$ yields ... Choosing $0 < \alpha \le \alpha_{\max}$ ensures $\rho(\mathbf{G}(\alpha)) < 1$, which completes the proof. $\blacksquare$
```

---

## 九、IEEE TSIPN 投稿前“30 条硬核逻辑与写作红线自检清单”

每次向 **IEEE TSIPN** 投出稿件或大修返稿前，请逐条打勾核验：

### A. 期刊契合度与科学问题闭环（1–8）
- [ ] **1. 不可替代的“网络/图基因”**：把论文里的图矩阵（$\mathbf{S}/\mathbf{L}/\mathbf{W}$）或节点间网络拓扑删掉，核心问题是否依然成立？如果依然成立，说明不够 TSIPN，必须强化网络拓扑耦合！
- [ ] **2. 告别“纯搬运刷榜”伪问题**：绝无“把现成 GNN/FL 跑在图数据集上刷高 1%”的低维叙事，每个算法改动均有清晰的谱理论、图拓扑或网络通信动力学依据。
- [ ] **3. 精准戳破真实网络理想假设**：清楚点明放宽了前人的哪一条不现实前提（无向对称、同步无丢包、频谱支撑已知、i.i.d. 数据、无恶意节点、昂贵特征分解）。
- [ ] **4. 问题—机制—定理—实验四维闭环**：引言痛点、核心算法、主定理结论、实验验证曲线四者口径 100% 严格一致。
- [ ] **5. 明确子流派定位**：已明确归属流派 A（GSP/图学习/GNN 理论）还是流派 B（分布式优化/共识/联邦网络），并采用匹配的章节与实验范式。
- [ ] **6. 无过度吹嘘（No Overclaiming）**：已删除毫无数学依据的 “first ever”、“completely solves” 等浮夸词，理论适用条件在假设与结论中诚实界定。
- [ ] **7. 诚实交代理论边界**：已明确写出当前定理所依赖的假设（强凸/光滑/连通度/有界方差），并在 Conclusion 中给出自然合理的推广方向。
- [ ] **8. 与同门刊物差异清晰**：全文叙事突出**网络拓扑结构、图算子谱性质或节点间局部协作机理**，而非孤立单机信号处理。

### B. 门面、摘要、引言与结构规范（9–16）
- [ ] **9. 题目极简精炼**：控制在 **7–12 词**（中位 9 词），包含明确网络/图关键词，符合 IEEE Title Case，无 `Research on / Study on`，不强行造廉价缩写名，末尾无句号。
- [ ] **10. 摘要理论优先、精悍克制**：单一自然段 **160–215 词（6–9 句）**，无引用 `[1]`，无独立公式，**不用 `% / dB` 刷榜数字炫耀**，明确写出**核心数学机制 + 理论收敛率/稳定性/隐私保证**。
- [ ] **11. 关键词精准合规**：**4–5 个**，覆盖母领域+拓扑特征+数学工具+任务约束，且严格按 **A–Z 英文字母顺序** 排列，末尾加句号 `.`。
- [ ] **12. 章节结构契合 TSIPN 习惯**：总一级节数约 **6–7 节**；若无须单设 Related Work（74.3% 惯例），已将文献按流派批判浓缩入引言，第 II 节直入 `Preliminaries & Problem Formulation`。
- [ ] **13. 贡献列表有硬核理论分量**：列出 **3–4 条**贡献（推荐编号+短标题），其中至少 1 条专门概括你的**定理级别理论突破**。
- [ ] **14. 引言末尾附完整 `Notation` 符号段**：统一标量/向量/矩阵/集合/图 $\mathcal{G}=(\mathcal{V},\mathcal{E},\mathbf{W})$、邻居集 $\mathcal{N}_i$、转置、范数、Hadamard/Kronecker 积等全部符号。
- [ ] **15. 全文称呼与缩写严谨**：首次出现的缩写（GSO、GFT、WSN、ADMM 等）已拼全称，全文统一使用 `this paper` 或 `this article` 不混用。
- [ ] **16. Conclusion 非摘要复读**：约 **150–250 词（6–10 句）**，使用过去/完成时，提炼数学洞见与具体 Future Work。

### C. 数学定理、算法、实验、图表配色与文献（17–30）
- [ ] **17. 公式密度与零漏洞符号**：核心数学推导充实清晰（黄金区间 **27–69 个编号公式**），每一个公式符号在首次出现时均已严格定义，维度匹配无笔误。
- [ ] **18. 显式 `Assumption` 编号列表**：网络连通性、混合矩阵随机性、函数光滑/凸性、噪声或拜占庭模型假设全部显式编号列出，绝不暗中偷用未声明条件。
- [ ] **19. 完备的 `Lemma → Theorem → Proof → Remark` 逻辑链**：核心结论有正式 Theorem 声明与严格 Proof（长证明移至 Appendix），并配有解释网络物理/拓扑含义的 **`Remark`**。
- [ ] **20. 清晰 `Algorithm` 伪代码框**：明确区分**本地计算**与**邻居通信**步骤，证明算法是真分布式或真免特征分解。
- [ ] **21. 计算与通信复杂度双分析**：同时报告单步计算复杂度（如避开 $O(N^3)$）与每轮单节点通信开销（标量/比特数）。
- [ ] **22. 合成图 + 真实网络双轨实验**：既有 ER / SBM / BA / RGG / 不平衡有向图等可控合成网络，又有真实气象/传感器/脑网/交通/引文或 Non-IID 联邦数据集验证。
- [ ] **23. 蒙特卡洛仿真与理论界精准对照**：随机实验采用多次蒙特卡洛平均（如 50–100 次），尽可能把**理论曲线与仿真经验曲线同图叠画**以证理论紧致度。
- [ ] **24. 关键网络参数敏感性扫描**：已系统测试网络规模 $N$、边密度/连通度 $p$、噪声 SNR、缺失率、丢包率、拜占庭比例 $F$ 或图扰动强度下的鲁棒性。
- [ ] **25. 表格少而精（0–4 张）**：含表时优先配置**理论假设与收敛率对比表**、符号/数据集表及精炼定量表（表题全大写罗马数字置于表上方，最优加粗+次优下划线，附 `mean ± std`）。
- [ ] **26. 曲线图采用对数坐标与 47 篇实测 TSIPN 色板**：收敛图纵轴用 `semilogy` 直观呈现线性速率斜率；曲线严格采用 IEEE SPS 实测高对比色板（如 `#D4242C` / `#0474BC` / `#DC541C` / `#ECB424` / `#7C2C8C` / `#74AC34`）配不同线型与 Marker。
- [ ] **27. 架构/网络图低饱和专业配色**：节点角色颜色语义清晰（异常/源头 `#C40404`、正常 `#4474C4`/`#048404`、活跃 `#FC8C04`），框图采用低饱和底色（`#FCE4D4`、`#E4E4FC`）配清晰细边框。
- [ ] **28. 图表矢量高清与图注参数自包含**：全部曲线与拓扑图导出矢量 `.pdf`/`.eps`（设置 `pdf.fonttype=42` 防 Type 3 字体报错），图内字号 ≥8 pt，图注约 **30–40 词** 且写明网络规模 $N$、参数与蒙特卡洛次数。
- [ ] **29. 参考文献体量与 3:4:3 黄金配比**：总量 **42–55 篇**（中位 48 篇），近 3 年约 **30%+**、近 5 年约 **48%+**，兼顾经典数学/信号处理奠基作与 **6–12 篇近年 *IEEE TSIPN* 直接相关文献**。
- [ ] **30. IEEE 引用与排版零瑕疵**：按正文出现顺序编号，多篇引用写为 `[1], [2]` 或 `[1]–[5]`（绝无 `[1, 2, 3]`），无 `[12]` 直接作主语，所有已正式发表的 arXiv 文献均已更新为正式期刊/会议卷期页码。
