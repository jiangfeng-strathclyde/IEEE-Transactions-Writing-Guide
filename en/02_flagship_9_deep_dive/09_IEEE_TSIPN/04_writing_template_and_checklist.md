# IEEE TSIPN Verbatim Writing Templates & Pre-Submission Logic Self-Check List

> **How to Use This Manual**:
> - **Drafting from Scratch**: Fill in the `[bracketed]` role prompts sentence by sentence from top to bottom to assemble a complete Regular Paper English skeleton aligned with the theoretical depth, section cadence, and Signal Processing Society formatting standards of **IEEE Transactions on Signal and Information Processing over Networks (IEEE TSIPN)**.
> - **Targeted Revision of an Existing Draft**: Place your draft alongside these templates and audit "closed-loop graph/network notation," "depth of theorems and `Remark`s," "dual-track Monte Carlo/synthetic + real experiments," and the **30-Point TSIPN Pre-Submission Red-Line Checklist** at the end.
> - **Dual Sub-School Tags**: `[School A]` applies to GSP, graph learning, topology identification, simplicial complexes, and GNN theory papers; `[School B]` applies to distributed/decentralized optimization, consensus, communication compression, privacy, and Byzantine-resilient federated learning papers.

---

## I. Title Templates (Strictly 7–12 Words; Only 22.5% Use Colons; Concise & Restrained)

- **Template T1 (TSIPN #1 Workhorse, 33.8%: `Method/Operator for Network Task`)**:
  > `[Core Mathematical Method / Operator] for [Graph / Distributed Task] Over [Network Topology Constraint]`
  > *Published Example*: `Privacy-Preserving Push-Pull Method for Decentralized Optimization via State Decomposition` (9 words)
- **Template T2 (#2 Workhorse, 26.3%: `Task via/with Mechanism or Constraint`)**:
  > `[Specific Network/Graph Task] With/Via [Core Mechanism or Realistic Constraint]`
  > *Published Example*: `Online Joint Topology Identification and Signal Estimation from Streams with Missing Data` (12 words)
- **Template T3 (Classical Direct Compound Noun Phrase, 17.5%)**:
  > `[Concise Modifier + Core Network Signal/Optimization Noun Phrase]`
  > *Published Example*: `Subset Random Sampling and Reconstruction of Finite Time-Vertex Graph Signals` (10 words)
- **Template T4 (Two-Part Colon Perspective Shift, 17.5%)**:
  > `[Core Trade-off / Problem Domain]: [Novel Mathematical Perspective or Sparse/Resilient Architecture]`
  > *Published Example*: `Higher-Order GNNs Meet Efficiency: Sparse Sobolev Graph Neural Networks` (9 words)

---

## II. Abstract Sentence-by-Sentence Template (Strictly 160–215 Words, 6–9 Sentences, Single Paragraph, No Citations, No `% / dB` Leaderboard Boasts, Spotlight Theoretical Guarantees!)

```text
[S1 Network/Graph Background & Task Anchor (~20-25 words)]
[Specific Graph/Network Task, e.g., Decentralized nonconvex optimization / Time-varying graph signal reconstruction] plays a fundamental role in [multi-agent networks / sensor networks / large-scale machine learning].

[S2 Dominant Paradigm & Achilles' Heel of Idealized Assumptions (~25-30 words)]
Existing [distributed / spectral GSP / graph learning] algorithms predominantly rely on [Ideal Assumption, e.g., undirected symmetric topologies / synchronous error-free communication / known spectral support / expensive eigendecomposition], which [inevitably break down / incur prohibitive computational or communication overhead / sacrifice exact convergence accuracy] in practical [directed / time-varying / bandwidth-constrained / adversarial] networks.

[S3 Proposed Framework (~20-25 words; classic TSIPN opener "In this paper, we")]
To overcome these limitations, in this paper, we propose [MethodName / a novel Operator/Algorithm], a [core positioning, e.g., fully asynchronous / state-decomposition-based / sparse higher-order] framework for [Specific Task] over [Target Network Class].

[S4 Core Mathematical Mechanism 1 (~25-30 words, crystal clear without equations)]
Specifically, [by exploiting / relying on] [Core Mathematical Tool, e.g., spectral graph theory / Hadamard powers of the graph Laplacian / monotone operator splitting / state decomposition], [each agent / the proposed scheme] [exact local operation or graph filter construction].

[S5 Core Mathematical Mechanism 2 / Compute or Communication Advantage (~20-25 words)]
This design effectively [eliminates the impact of data heterogeneity / preserves matrix sparsity / avoids explicit eigendecomposition / conceals private gradient states from honest-but-curious neighbors] while requiring only [O(1) per-iteration complexity / local neighbor communications / partial local updates].

[S6 Hardcore Theoretical Guarantee 1 — Convergence Rate / Stability / Identifiability (~25-30 words ★ Soul Sentence of a TSIPN Abstract!)]
Under mild assumptions on [network connectivity and objective smoothness], we theoretically prove that [MethodName] achieves [an R-linear / geometric convergence rate for strongly convex objectives and an O(1/T) sublinear rate for general nonconvex problems / a tight perturbation stability bound / high-probability exact recovery / a dynamic regret bound].

[S7 Deeper Theoretical Result or Secondary Guarantee (optional, ~20-25 words)]
Furthermore, we derive [a closed-form expression for the steady-state mean-square error / a rigorous local differential privacy bound / sufficient sampling conditions], revealing the explicit interplay between [algorithmic performance] and [network spectral properties, e.g., algebraic connectivity / Perron eigenvector].

[S8 Synthetic & Real-World Network Experimental Closure (~20-25 words, restrained and authoritative; avoid scattered percentages)]
Numerical experiments on both synthetic [random graphs / unbalanced digraphs] and real-world [sensor / brain / traffic / federated learning] datasets corroborate our theoretical findings and demonstrate the superior performance of [MethodName] over state-of-the-art methods.
```

---

## III. Index Terms Template (4–5 Terms, Strictly Alphabetized A–Z, Ending Period `.`)

```text
[School A Example]
Index Terms—Directed graphs, graph Laplacian, graph neural networks, graph signal processing, spectral stability.

[School B Example]
Index Terms—Byzantine resilience, consensus, decentralized optimization, gradient tracking, privacy preservation.
```

---

## IV. Section I. INTRODUCTION Paragraph-by-Paragraph Template (Target: 1,100–1,600 Words; 74.3% of TSIPN Papers Integrate Review Here Without a Standalone Related Work)

### Paragraph 1: Network/Graph Setting + Why It Must Be Solved "over Networks" (150–200 words)
```text
Modern [cyber-physical systems / wireless sensor networks (WSNs) / biological and social networks] generate massive volumes of structured data residing on irregular network topologies [1]–[3]. In such networked environments, [centralized data aggregation / standard Euclidean processing] is often infeasible due to [strict communication bandwidth budgets, privacy constraints, lack of a central coordinator, or non-Euclidean relational geometry] [4], [5]. Consequently, [Specific Task, e.g., distributed optimization / graph signal reconstruction / network topology inference] over graphs has emerged as a cornerstone problem across [signal processing, distributed control, and networked machine learning] [6]–[8].
```

### Paragraphs 2–3: Condensed Taxonomy by "Mathematical Mechanism & Assumption Boundary" + Surgical Critique (450–650 words)
```text
Over the past decade, substantial efforts have been devoted to [Specific Task], which can be broadly categorized into [two/three] lines of research. The first class of methods [9]–[13] [summarize Camp 1's core mathematical mechanism, e.g., consensus-based first-order algorithms / spectral Chebyshev filters / smoothness-based graph learning]. While theoretically well-understood under [Ideal Assumption 1, e.g., undirected doubly-stochastic mixing matrices / static known topologies], these methods fail when [Practical Network Condition 1, e.g., the communication graph is directed and column-stochastic only / edge weights are asymmetric]. A second body of literature [14]–[18] attempts to address [Condition 1] via [Camp 2 mechanism, e.g., Push-Sum / Hermitian Laplacians / differential privacy noise injection]. However, these approaches still suffer from [Deep Mathematical Bottleneck, e.g., severe accuracy-privacy trade-off / O(N^3) eigendecomposition complexity / loss of sparsity under high-order matrix powers / sensitivity to packet losses and data heterogeneity] [19]–[21].

*(If prior literature is vast, introduce Table I smoothly here: `Table I summarizes the key theoretical assumptions, topology requirements, and convergence rates of representative prior methods in comparison with our proposed framework.`)*
```
> *Tip*: If your subfield has sprawling branches (such as GNNs or federated learning, 25.7% of papers), compress Paragraphs 2–3 into one crisp pain-point paragraph (~250 words) and place a standalone `II. RELATED WORK` (600–800 words) immediately after Section I.

### Paragraph 4: Proposed Framework & Core Mathematical Insight (180–250 words)
```text
To bridge this theoretical and algorithmic gap, in this paper, we propose [MethodName], a [core mathematical characterization] framework for [Specific Task] over [Target Network Topology]. Our central insight is that [one sentence nailing the core mathematical observation—e.g., the Hadamard power of the graph Laplacian exhibits spectral behavior analogous to its regular matrix power while strictly preserving graph sparsity / decomposing each node's auxiliary gradient state into an interactive substate and a private substate decouples privacy protection from exact consensus convergence]. Leveraging this principle, [MethodName] [2 sentences explaining in plain technical prose how the core iteration or operator resolves the contradiction above].
```

### Paragraph 5: Explicit Contributions List (Strictly 3–4 Items; At Least 1 Highlighting Hardcore Theorems! 180–250 words)
```text
The main contributions of this paper are summarized as follows:
1) [Short Header for New Algorithm/Operator]: We formulate [Specific Problem] under [Relaxed Realistic Network Constraint] and propose [MethodName], which [core mathematical mechanism] while [key compute/comm/sparsity advantage, e.g., avoiding explicit eigendecomposition / requiring only local one-hop neighbor exchanges].
2) [Short Header for Hardcore Theoretical Guarantee ★ Mandatory!]: Through rigorous [spectral / Lyapunov / monotone-operator / mean-square] analysis, we prove that [MethodName] achieves [exact theoretical guarantee: e.g., an R-linear convergence rate under strongly convex smooth costs and O(1/T) stationarity for nonconvex objectives / provable stability against graph perturbations / rigorous zCDP privacy guarantees], explicitly quantifying the dependence on [network topology parameters, e.g., algebraic connectivity / spectral gap].
3) [Short Header for Secondary Property or Structural Insight]: Unlike prior works [xx]–[xx] that require [strong old assumption], we further establish [additional theoretical result, e.g., optimal online bit-allocation rule / superior variance of Rademacher vs. Gaussian Monte Carlo estimators / permutation equivariance and simplicial-awareness].
4) [Closed-Loop Synthetic & Real-Network Validation]: Extensive numerical experiments on both synthetic random graphs ([ER, SBM, RGG / unbalanced digraphs]) and real-world networked datasets ([Molène / NOAA / brain fMRI / Non-IID MNIST]) confirm our theoretical predictions and demonstrate significant gains in [accuracy / convergence speed / communication efficiency / resilience].
```

### Paragraph 6: `Organization` Roadmap + Graph & Matrix `Notation` Paragraph ★ Signature TSIPN Paragraph! (120–180 words)
```text
The remainder of this paper is organized as follows. Section II introduces the graph/network preliminaries and formulates the problem. Section III develops the proposed [MethodName] algorithm and analyzes its computational and communication complexity. Section IV establishes the main theoretical guarantees. Section V presents numerical evaluations on synthetic and real-world networks, and Section VI concludes the paper.

Notation: Throughout this paper, scalars, vectors, and matrices are denoted by lowercase italic ($x$), lowercase boldface ($\mathbf{x}$), and uppercase boldface ($\mathbf{X}$) letters, respectively, while sets and graphs are denoted by calligraphic letters ($\mathcal{V}, \mathcal{G}$). The operators $(\cdot)^\top$, $(\cdot)^{\mathsf{H}}$, $\mathrm{tr}(\cdot)$, $\odot$, and $\otimes$ denote transpose, Hermitian transpose, trace, Hadamard (elementwise) product, and Kronecker product, respectively. We use $\|\cdot\|_2$ and $\|\cdot\|_F$ for the Euclidean/spectral norm and Frobenius norm, $\mathbf{I}_N$ for the $N \times N$ identity matrix, $\mathbf{1}_N$ for the all-ones vector of length $N$, and $\mathbb{E}[\cdot]$ for mathematical expectation. For a graph $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$ with $|\mathcal{V}| = N$ nodes, $\mathcal{N}_i$ (or $\mathcal{N}_i^{\text{in}}, \mathcal{N}_i^{\text{out}}$ for digraphs) denotes the neighbor set of node $i$, and $\mathbf{S}$ (or $\mathbf{L} = \mathbf{D} - \mathbf{A}$) denotes the graph shift operator (graph Laplacian).
```

---

## V. Section II. PRELIMINARIES AND PROBLEM FORMULATION (Preliminaries, Model & Standing Assumptions)

```text
II. PRELIMINARIES AND PROBLEM FORMULATION

A. Network/Graph Model (and Spectral/Communication Preliminaries)
Consider a [undirected / unbalanced directed / time-varying] network modeled as a graph $\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathbf{W})$ with node set $\mathcal{V} = \{1, \dots, N\}$ and edge set $\mathcal{E} \subseteq \mathcal{V} \times \mathcal{V}$.
- [School A continuation]: A graph signal is defined as a vector $\mathbf{x} \in \mathbb{R}^N$ (or time-vertex signal $\mathbf{X} \in \mathbb{R}^{N \times T}$). Let $\mathbf{S} \in \mathbb{R}^{N \times N}$ (e.g., adjacency $\mathbf{A}$ or Laplacian $\mathbf{L} = \mathbf{D} - \mathbf{A}$) denote the graph shift operator (GSO) with eigendecomposition $\mathbf{S} = \mathbf{V}\mathbf{\Lambda}\mathbf{V}^{\mathsf{H}}$, where the Graph Fourier Transform (GFT) of $\mathbf{x}$ is $\tilde{\mathbf{x}} = \mathbf{V}^{\mathsf{H}}\mathbf{x}$.
- [School B continuation]: Each agent $i \in \mathcal{V}$ communicates exclusively with its immediate neighbors $j \in \mathcal{N}_i$ using [row-stochastic / column-stochastic / doubly-stochastic] mixing weights $w_{ij} > 0$ if $(j,i) \in \mathcal{E}$ and $w_{ij} = 0$ otherwise.

B. Problem Formulation
- [School A example]: Given noisy and partially observed graph signals $\mathbf{y}_t = \mathbf{M}_t (\mathbf{x}_t + \mathbf{n}_t)$, our objective is to jointly recover the underlying signal $\mathbf{x}_t$ and/or infer the graph operator $\mathbf{S}$ by solving:
    $\min_{\mathbf{X}, \mathbf{S} \in \mathcal{S}} \; \mathcal{L}_{\text{data}}(\mathbf{X}, \mathbf{Y}) + \gamma_1 \mathcal{R}_{\text{graph}}(\mathbf{X}, \mathbf{S}) + \gamma_2 \mathcal{R}_{\text{struct}}(\mathbf{S})$,          (1)
  where $\mathcal{S}$ denotes the feasible set of valid graph Laplacians/GSOs, and $\gamma_1, \gamma_2 > 0$ are regularization parameters.
- [School B example]: The $N$ agents cooperatively solve the decentralized optimization problem:
    $\min_{\mathbf{x} \in \mathbb{R}^d} \; F(\mathbf{x}) \triangleq \frac{1}{N} \sum_{i=1}^{N} f_i(\mathbf{x}) + g(\mathbf{x})$,          (1)
  where $f_i: \mathbb{R}^d \to \mathbb{R}$ is a private local cost function known only to agent $i$, and $g(\cdot)$ is a common convex (possibly nonsmooth) regularizer.

C. Standing Assumptions (★ Mandatory Inspection Module for TSIPN Reviewers!)
To establish rigorous theoretical guarantees, we introduce the following standard assumptions:
- Assumption 1 (Network Connectivity / Mixing Matrix): The graph $\mathcal{G}$ is [strongly connected / $B$-connected / contains two spanning trees sharing a common root], and the mixing matrix $\mathbf{W}$ satisfies [doubly/row/column stochasticity with spectral gap $\sigma_2 < 1$].
- Assumption 2 (Objective Smoothness & Convexity / Graph Signal Smoothness): Each local function $f_i$ is $L$-smooth, i.e., $\|\nabla f_i(\mathbf{x}) - \nabla f_i(\mathbf{y})\|_2 \le L \|\mathbf{x} - \mathbf{y}\|_2$ for all $\mathbf{x}, \mathbf{y} \in \mathbb{R}^d$ [and $\mu$-strongly convex, if applicable]. (School A: The true graph signal satisfies bounded Sobolev/Dirichlet energy $\mathrm{tr}(\mathbf{X}^\top \mathbf{L} \mathbf{X}) \le c_0$, or the perturbation satisfies $\|\mathbf{E}\|_2 \le \epsilon$.)
- Assumption 3 (Noise / Compression / Adversary Model): The stochastic gradient noise $\boldsymbol{\xi}_i^k$ is unbiased with bounded variance $\mathbb{E}[\|\boldsymbol{\xi}_i^k\|_2^2] \le \sigma^2$ (or: at most $F$ neighbors of each regular node are Byzantine).
```

---

## VI. Section III & IV. PROPOSED ALGORITHM & THEORETICAL ANALYSIS (Algorithm, Pseudocode, Theorems, Proofs & Remarks Skeleton)

```text
III. PROPOSED [METHODNAME] ALGORITHM

A. Core Mathematical Mechanism & Derivation
To resolve [Bottleneck 1 and Bottleneck 2] without violating [Network Constraint], we construct [core operator / state decomposition / splitting iteration]:
    [Eq. (2) – Eq. (8): Clearly show every step of the derivation, e.g., local computation step, auxiliary tracking-variable update, neighbor aggregation communication step, or sparse Sobolev filter layer / primal-dual splitting step]

B. Algorithmic Summary (Algorithm 1 Standard Pseudocode Box — Used in 61.2% of TSIPN Papers!)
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

C. Computational and Communication Complexity (Used in 56.2% of TSIPN Papers!)
At each iteration $k$, each node $i$ evaluates [one local gradient / sparse matrix-vector product] incurring $\mathcal{O}([d \text{ or } K|\mathcal{E}_i|])$ arithmetic operations, strictly avoiding [the $\mathcal{O}(N^3)$ eigendecomposition / dense matrix inversion]. Regarding communication overhead, each node transmits only [$d$ scalars / $b$-bit quantized vectors] exclusively to its one-hop neighbors, which scales independently of the global network size $N$.

---------------------------------------------------------------------------
IV. THEORETICAL ANALYSIS (★ Core Section in 82.5% of TSIPN Papers!)

In this section, we establish the [convergence rate / perturbation stability / privacy / identifiability] guarantees of [MethodName]. Detailed proofs of all technical lemmas and theorems are deferred to the Appendix to preserve readability.

Lemma 1 (Consensus & Tracking Error Contraction / Spectral Equivalence):
Under Assumptions 1–3, the [consensus error $\|\mathbf{X}^k - \mathbf{1}\bar{\mathbf{x}}^{k\top}\|_F$ and gradient tracking error] satisfy the coupled linear inequality:
    $\mathbf{e}^{k+1} \preceq \mathbf{G}(\alpha) \mathbf{e}^k + \mathbf{b}^k$,          (15)
where the system matrix $\mathbf{G}(\alpha)$ has spectral radius $\rho(\mathbf{G}(\alpha)) < 1$ whenever $0 < \alpha < \bar{\alpha}$.
Proof: See Appendix A.

Theorem 1 (Main Convergence / Stability / Dynamic Regret Guarantee):
Suppose Assumptions 1–3 hold and the step-size satisfies $0 < \alpha \le \alpha_{\max}(\mu, L, \sigma_2)$. Then, the sequence $\{\mathbf{x}_i^k\}$ generated by Algorithm 1 satisfies:
    $\mathbb{E}\left[\frac{1}{N}\sum_{i=1}^N \|\mathbf{x}_i^k - \mathbf{x}^*\|_2^2\right] \le C_1 \rho^k + C_2(\alpha, \sigma^2, \sigma_2)$,          (18)
where $\rho \in (0,1)$ denotes the explicit geometric contraction factor. (Nonconvex version: $\frac{1}{K}\sum_{k=0}^{K-1} \mathbb{E}[\|\nabla F(\bar{\mathbf{x}}^k)\|_2^2] \le \mathcal{O}(1/\sqrt{NK}) + \mathcal{O}(1/(K(1-\sigma_2)^2))$.)
Proof Sketch: Combining Lemma 1 with the descent inequality of the global Lyapunov function $V^k = \dots$ yields (18); full derivations are provided in Appendix B.

Remark 1 (Physical & Topological Insight — ★ High-Impact Score Booster!):
Theorem 1 reveals two fundamental insights into the network dynamics: First, [explain how the network spectral gap $1-\sigma_2$ or algebraic connectivity $\lambda_2(\mathbf{L})$ quantitatively governs convergence speed or steady-state error]. Second, in contrast to [Prior Method A] [xx] which suffers from a non-vanishing bias proportional to data heterogeneity $\zeta^2$, [MethodName] completely eliminates the heterogeneity floor and recovers the exact linear rate $\mathcal{O}(\rho^k)$ (matching centralized gradient descent up to the topology factor $(1-\sigma_2)^{-1}$).
```

---

## VII. Section V. NUMERICAL EXPERIMENTS (High-Value Tables + Synthetic/Real Dual Track + Captions + Four-Step Attribution)

### 1. Standard Subsection Layout
- `A. Experimental Setup and Baselines` (synthetic random graph parameters, real network dataset stats, Monte Carlo trial count `M = 50/100`, baseline citations & fair hyperparameter-tuning protocol)
- `B. Synthetic Graph/Network Validation & Theoretical Verification` (focusing on tight overlap between theoretical curves and Monte Carlo markers, plus sensitivity curves over network size $N$ / connectivity $p$ / SNR / Byzantine count $F$)
- `C. Real-World Network Applications` (real sensor/weather/brain/traffic/citation networks or Non-IID federated learning benchmarks)

### 2. Two High-Impact Standard Table Skeletons for TSIPN (Median 2 Tables—Lean & Dense!)

#### (1) Theoretical Assumptions & Convergence/Complexity Comparison Table (`Table I` — Ideal in Intro or End of Section III!)
> **TABLE I**  
> COMPARISON OF THEORETICAL PROPERTIES, TOPOLOGY REQUIREMENTS, AND COMPLEXITY WITH REPRESENTATIVE METHODS.

| Algorithm | Network Topology | Async / Packet Loss | Privacy / Resilience | Objective Class | Convergence Rate | Comm. Cost / Iter |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline-1 [xx] | Undirected (DS) | Sync only | None | Strongly Convex | $\mathcal{O}(\rho^k)$ | $2d$ |
| Baseline-2 [xx] | Unbalanced Digraph | Sync only | DP (Biased) | Strongly Convex | Suboptimal floor | $2d$ |
| Baseline-3 [xx] | Time-Varying Digraph | Bounded delay | None | Nonconvex | $\mathcal{O}(1/\sqrt{K})$ | $3d$ |
| **[MethodName] (Ours)** | **Unbalanced / General** | **Fully Async + Loss** | **Exact Privacy / Byzantine** | **SC & Nonconvex** | **R-Linear / $\mathcal{O}(1/K)$** | **$d$ (or $b$-bit)** |

#### (2) Quantitative Comparison on Synthetic & Real Networks (`Table II` — 38.8% Bold Best / Underline Second-Best; 21.2% Report `mean ± std`)
> **TABLE II**  
> QUANTITATIVE COMPARISON ON REAL-WORLD NETWORK DATASETS (MEAN ± STD OVER 20 MONTE CARLO TRIALS). BEST IN **BOLD**, SECOND-BEST <u>UNDERLINED</u>.

| Method | Molène Weather (NRMSE ↓) | NOAA Sensor (NRMSE ↓) | Brain fMRI (Edge F1 ↑) | Runtime (s) ↓ |
| :--- | :---: | :---: | :---: | :---: |
| Classic-Spectral [xx] | 0.184 ± 0.012 | 0.215 ± 0.015 | 0.742 ± 0.018 | 14.82 |
| Recent-TSIPN'23 [xx] | 0.142 ± 0.009 | 0.171 ± 0.011 | 0.816 ± 0.014 | <u>3.45</u> |
| Recent-TSIPN'24 [xx] | <u>0.129 ± 0.008</u> | <u>0.156 ± 0.010</u> | <u>0.848 ± 0.012</u> | 4.12 |
| **[MethodName] (Ours)** | **0.108 ± 0.006** | **0.131 ± 0.008** | **0.889 ± 0.009** | **1.64** |

### 3. Parameter-Self-Contained Figure Caption Templates (Golden Sweet Spot: 30–40 Words)
- **Theory–Simulation Matching Convergence Plot**:
  > `Fig. 4. Optimality gap $\|\mathbf{x}^k - \mathbf{x}^*\|_2^2$ (log scale) versus communication rounds $k$ over an unbalanced directed Erdős–Rényi graph ($N = 50$, edge probability $p = 0.2$, averaged over 100 Monte Carlo runs). Solid curves denote theoretical bounds from Theorem 1, matching empirical markers closely.`
- **Real-World Network Signal Recovery / Topology Plot**:
  > `Fig. 7. Signal reconstruction NRMSE versus missing-data ratio on the Molène weather sensor network ($N = 37$, $T = 744$, $\text{SNR} = 10\text{ dB}$). Shaded bands indicate one standard deviation across 50 random sampling realizations.`

### 4. Four-Step "Theorem-Callback Attribution Paragraph" Template for Experimental Results
```text
[Step 1 Macro Verdict] Fig. 4 illustrates the convergence trajectories of [MethodName] compared against [Baseline A–C] over the unbalanced directed network.
[Step 2 Convergence Order & Quantitative Anchor] Consistent with the R-linear rate established in Theorem 1, [MethodName] decays linearly on the logarithmic scale and reaches a $10^{-8}$ optimality gap within [420] communication rounds—outperforming [Baseline B] by a factor of [2.4×] while [Baseline C (DP)] plateaus at an irreducible error floor of [$10^{-2}$].
[Step 3 Topological & Theoretical Attribution] This advantage directly reflects our state-decomposition / sparse Sobolev mechanism analyzed in Remark 1: as network connectivity increases from $p=0.1$ to $p=0.3$ (Fig. 5), the spectral gap $1-\sigma_2$ widens and all curves accelerate precisely in proportion to the theoretical factor $\rho$ in (18).
[Step 4 Candid Boundary Regime Explanation] Under extreme packet-loss rates exceeding [50%], a slight variance uptick is observed during transient iterations due to delayed buffer updates, yet asymptotic convergence remains strictly preserved.
```

---

## VIII. Section VI. CONCLUSION & APPENDIX (Conclusion & Proof Appendix Templates)

### Conclusion (Target: 150–250 Words, 6–10 Sentences, Past/Present-Perfect Tense, Distill Theoretical Essence Without Copying the Abstract)
```text
In this paper, we studied [Core Network Problem] over [Target Graph/Network Class] and developed [MethodName], a [core characterization] framework grounded in [Key Mathematical Principle]. By integrating [Core Mechanism 1] with [Core Mechanism 2], the proposed approach successfully overcomes the [old fundamental trade-off] without imposing [restrictive classical assumptions, e.g., symmetric graphs / full synchronization / eigendecomposition]. Our theoretical analysis established [summarize core convergence rate, stability bound, or closed-form MSE result], explicitly characterizing how network topology governs achievable performance. Extensive simulations on synthetic random graphs and real-world networked datasets confirmed both the tightness of our theoretical bounds and the practical advantages of [MethodName] over existing methods. While our current analysis assumes [1 sentence candidly stating known theoretical boundaries, e.g., static graph support or Lipschitz smoothness], this framework opens promising avenues for future research, including extensions to [Direction 1: time-varying higher-order simplicial/hypergraph topologies] and [Direction 2: jointly optimizing communication quantization and asynchronous scheduling under nonconvex objectives].
```

### Appendix Proof Skeleton
```text
APPENDIX A: PROOF OF LEMMA 1
Starting from the update equations (X)–(Y) and applying the Cauchy–Schwarz and Young's inequalities together with Assumption 1–2, we obtain ... (clearly number key intermediate inequalities line by line) $\blacksquare$

APPENDIX B: PROOF OF THEOREM 1
Define the composite Lyapunov function $V^k \triangleq \dots$. Substituting Lemma 1 into the descent bound of $F(\bar{\mathbf{x}}^k)$ yields ... Choosing $0 < \alpha \le \alpha_{\max}$ ensures $\rho(\mathbf{G}(\alpha)) < 1$, which completes the proof. $\blacksquare$
```

---

## IX. Pre-Submission "30-Point Hardcore Logic & Writing Red-Line Checklist" for IEEE TSIPN

Check off every single item before submitting a new manuscript or major revision to **IEEE TSIPN**:

### A. Venue Fit & Closed-Loop Scientific Problem (1–8)
- [ ] **1. Irreplaceable "Network/Graph DNA"**: If you delete the graph matrices ($\mathbf{S}/\mathbf{L}/\mathbf{W}$) or inter-node network topology from the paper, does the core problem still stand? If yes, it is not TSIPN enough—tighten the topological coupling!
- [ ] **2. Zero "Pure Porting & Leaderboard" Pseudo-Problems**: Completely eliminate low-depth narratives like "running off-the-shelf GNN/FL on graph datasets for +1% gain"; every algorithmic step is grounded in spectral theory, graph topology, or network communication dynamics.
- [ ] **3. Pinpoints Broken Idealized Network Assumptions**: Clearly states which unrealistic prior premise is relaxed (undirected symmetry, synchronous lossless links, known spectral support, i.i.d. data, honest nodes, costly eigendecomposition).
- [ ] **4. Four-Dimensional Problem–Mechanism–Theorem–Experiment Loop**: Introduction bottlenecks, proposed algorithm, headline theorems, and validation curves align 100%.
- [ ] **5. Clear Sub-School Positioning**: Clearly anchored in School A (GSP/graph learning/GNN theory) or School B (distributed optimization/consensus/federated networks), adopting matching sections and experiments.
- [ ] **6. No Overclaiming**: Strip unsupported promotional claims ("first ever," "completely solves"); state theoretical applicability honestly via assumptions and theorem conditions.
- [ ] **7. Candid Theoretical Boundaries**: Explicitly specify required assumptions (strong convexity, smoothness, connectivity, bounded variance) and offer natural extensions in the Conclusion.
- [ ] **8. Distinct From Sibling Signal Processing Venues**: Narrative foregrounds **network topology, graph-operator spectral properties, or local multi-agent collaboration**, rather than isolated single-node signal processing.

### B. Front Matter, Abstract, Introduction & Structure (9–16)
- [ ] **9. Ultra-Concise Title**: Strictly **7–12 words** (median 9), includes clear network/graph terms, follows IEEE Title Case, avoids `Research on / Study on`, avoids forced gimmicky acronyms, and has no trailing period.
- [ ] **10. Theory-First, Restrained Abstract**: Single paragraph of **160–215 words (6–9 sentences)**, no citations `[1]`, no standalone equations, **no `% / dB` leaderboard boasts**, explicitly stating **core mathematical mechanism + theoretical convergence/stability/privacy guarantees**.
- [ ] **11. Compliant Index Terms**: **4–5 terms** covering parent domain + topological trait + mathematical tool + task constraint, sorted strictly **A–Z alphabetically**, ending with a period `.`.
- [ ] **12. Section Structure Matches TSIPN Norms**: ~**6–7 top-level sections**; unless a standalone Related Work is warranted (74.3% omit it), literature is synthesized by school inside the Introduction and Section II jumps straight to `Preliminaries & Problem Formulation`.
- [ ] **13. Contributions List Carries Hardcore Theory**: Lists **3–4** contributions (recommended numbered + short bold headers), with at least 1 dedicated specifically to **theorem-level breakthroughs**.
- [ ] **14. Complete `Notation` Paragraph at End of Intro**: Unifies scalar/vector/matrix/set/graph $\mathcal{G}=(\mathcal{V},\mathcal{E},\mathbf{W})$, neighbor sets $\mathcal{N}_i$, transpose, norms, and Hadamard/Kronecker products.
- [ ] **15. Consistent Terminology & Acronyms**: Spell out acronyms on first use (GSO, GFT, WSN, ADMM, etc.), and use `this paper` or `this article` consistently throughout.
- [ ] **16. Conclusion Does Not Paraphrase Abstract**: **150–250 words (6–10 sentences)** in past/present-perfect tense, distilling mathematical insights and concrete Future Work.

### C. Theorems, Algorithms, Experiments, Figures, Colors & References (17–30)
- [ ] **17. Equation Density & Zero-Ambiguity Symbols**: Substantive, crystal-clear derivations (golden zone **27–69 numbered equations**), every symbol defined on first appearance, and dimensions checked for consistency.
- [ ] **18. Explicitly Numbered `Assumption` List**: Network connectivity, mixing stochasticity, smoothness/convexity, and noise/Byzantine models are all explicitly numbered—never smuggle in unstated assumptions.
- [ ] **19. Complete `Lemma → Theorem → Proof → Remark` Chain**: Core claims have formal Theorems and rigorous Proofs (long proofs moved to Appendix), plus **`Remark`s** interpreting physical/topological meaning.
- [ ] **20. Clear `Algorithm` Pseudocode Box**: Explicitly separates **local computation** from **neighbor communication**, proving genuine distributed execution or eigendecomposition-free design.
- [ ] **21. Dual Compute & Communication Complexity Analysis**: Reports both per-step arithmetic complexity (e.g., avoiding $O(N^3)$) and per-round per-node communication cost (scalars/bits).
- [ ] **22. Synthetic + Real-Network Dual-Track Experiments**: Combines controlled synthetic graphs (ER / SBM / BA / RGG / unbalanced digraphs) with real weather/sensor/brain/traffic/citation or Non-IID federated benchmarks.
- [ ] **23. Monte Carlo Averages Overlaid With Theoretical Bounds**: Averages stochastic runs over multiple Monte Carlo trials (e.g., 50–100) and plots **theoretical curves alongside empirical markers** wherever applicable to verify tightness.
- [ ] **24. Key Network Parameter Sensitivity Sweeps**: Systematically evaluates robustness across network size $N$, edge density/connectivity $p$, SNR, missingness, packet loss, Byzantine fraction $F$, or perturbation intensity.
- [ ] **25. Lean, High-Value Tables (0–4 Tables)**: Prioritizes a **theoretical assumptions & convergence comparison table**, notation/dataset tables, and compact quantitative tables (uppercase Roman numerals centered above, bold best + underlined second-best, `mean ± std`).
- [ ] **26. Log-Scale Axes & 47-Paper Verified TSIPN Palette**: Uses `semilogy` for convergence plots so linear rates show crisp slopes; uses the measured IEEE SPS high-contrast palette (`#D4242C` / `#0474BC` / `#DC541C` / `#ECB424` / `#7C2C8C` / `#74AC34`) paired with distinct linestyles and markers.
- [ ] **27. Low-Saturation Professional Colors for Architectures/Networks**: Uses clear node-role color semantics (anomalous/source `#C40404`, normal `#4474C4`/`#048404`, active `#FC8C04`) and soft low-saturation block fills (`#FCE4D4`, `#E4E4FC`) with crisp thin borders.
- [ ] **28. Vector Graphics & Parameter-Self-Contained Captions**: Exports all curves and topologies as vector `.pdf`/`.eps` (`pdf.fonttype=42` to avoid Type 3 font errors), keeps in-figure text ≥8 pt, and writes **30–40 word** captions stating $N$, parameters, and Monte Carlo trial count.
- [ ] **29. Reference Volume & 3:4:3 Golden Ratio**: **42–55 references** (median 48), with ~**30%+** from the last 3 years and ~**48%+** from the last 5 years, balancing mathematical/SP classics with **6–12 directly relevant recent *IEEE TSIPN* papers**.
- [ ] **30. Flawless IEEE Citation Formatting**: Numbered in order of first appearance, multi-citations formatted as `[1], [2]` or `[1]–[5]` (never `[1, 2, 3]`), never uses `[12]` as a grammatical subject, and updates all published arXiv preprints to formal journal/conference citations.
