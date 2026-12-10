# Verbatim-Level IEEE TSP Writing Template and Logic Self-Audit Checklist

> **How to Use This Manual**:
> - **Drafting from Scratch**: Follow the `[bracketed]` role prompts strictly sentence by sentence to assemble a full Regular Paper manuscript that fully conforms to the structural skeleton, mathematical rigor, and stylistic norms of *IEEE Transactions on Signal Processing* (IEEE TSP).
> - **Targeted Revision of an Existing Draft**: Place your draft side by side with the template, verify that every sentence fulfills its designated logical role, and run a final sweep using the **30-Item Pre-Submission Red-Line Checklist for TSP Reviewers** at the end.
> - **Three Sub-School Adaptation Tags**: `[School A]` Statistical estimation / radar / ISAC / MIMO; `[School B]` Convex & nonconvex optimization / distributed & federated / graph signal processing / tensors; `[School C]` Deep unrolling / physics-guided / interpretable statistical learning.

---

## 1. Title Templates (Strictly 8–12 Words; Only 27.3% Use a Colon)

- **Template 1 (First Choice Across All Schools, 40.5% — `Method for Task/Domain`)**:
  > `[Core Mathematical Method / Framework] for [Specific Signal Processing Task] in/Over [System / Channel / Network Setting]`
  > *Example*: `Flexible WMMSE Beamforming for MU-MIMO Movable Antenna Communications` (8 words)
- **Template 2 (Theoretical Limit + Algorithm Dual Core, 17.3% — Two-Part Colon)**:
  > `[Specific Signal Processing Problem / Structural Discovery]: [Theoretical Analysis (CRB / Theory)] and [Algorithm / Estimator Design]`
  > *Example*: `Near-Field 3D Localization via MIMO Radar: Cramér–Rao Bound Analysis and Estimator Design` (13 words)
- **Template 3 (Highlighting Mathematical Mechanism or Convergence Guarantee, 15.0% — `Task via/with Mechanism`)**:
  > `[Specific Task / Optimization Problem] via/With [Core Mathematical Mechanism or Convergence Guarantee]`
  > *Example*: `Differentially Private Distributed Optimization Over Time-Varying Unbalanced Networks With Linear Convergence Rates` (12 words)
- **Template 4 (School C Dedicated Naming, 10.0% — `Acronym: Subtitle`)**:
  > `[MethodName]: [Principled Statistical/Physics-Informed Mechanism] for [Specific Task]`
  > *Example*: `DANSE: Data-Driven Non-Linear State Estimation of Model-Free Process in Unsupervised Learning Setup` (12 words)

---

## 2. Abstract Sentence-by-Sentence Fill-in-the-Blank Template (Strictly 180–225 Words, 7–9 Sentences, Single Paragraph, No Citations `[1]`)

```text
[S1 Domain Background & Core Signal Processing Task Anchoring (~20–25 words)]
[Core Signal Processing Task, e.g., Multi-target localization / Beamforming design / Graph signal learning] plays a crucial role in [Target System, e.g., sixth-generation (6G) integrated sensing and communication (ISAC) / massive multiple-input multiple-output (MIMO) / distributed sensor networks].
(Or direct opener: This paper investigates the problem of [Exact Estimation/Optimization Problem] in [System] under [Key Physical/Statistical Setting].)

[S2 Existing Paradigm & Mathematical/Physical Core Pain Point (~25–30 words)]
However, existing methods typically rely on [Idealized Assumption, e.g., deterministic signaling / far-field planar wavefronts / doubly-stochastic topologies / high-dimensional matrix inversions], which inevitably lead to [Mathematical Failure, e.g., severe model mismatch / prohibitive computational complexity / unbounded calibration error] when [Realistic Condition].

[S3 Formal Presentation of This Paper's Mathematical Framework / Formulation (~20–25 words; #1 most frequent opener "In this paper, we...")]
In this paper, we address these challenges by formulating [Exact General Problem, e.g., a joint antenna position and beamforming optimization / a distributionally robust graph learning] framework that explicitly captures [Key Physical/Statistical Structure].

[S4 Core Theoretical Breakthrough: Structural Theorem / CRB / Uniqueness / Scaling Law (~25–30 words ★ TSP Soul Sentence!)]
First, we theoretically prove that [any stationary point exhibits a low-dimensional subspace (LDS) structure / the estimation error is lower-bounded by a closed-form Cramér–Rao bound (CRB) / the separation is unique up to ...], and analyze its asymptotic scaling behavior with respect to [System Dimension N / SNR / Distance r].

[S5 Core Algorithm Design 1 — Exploiting the Theoretical Structure (~25–30 words)]
Leveraging this [structural property / analytical characterization], we propose a computationally efficient [Algorithm 1 Name] based on [MM / ADMM / PDD / alternating optimization / algorithm unrolling] to obtain [closed-form / stationary / globally optimal] solutions.

[S6 Algorithmic Extension / Distributed Implementation & Strict Convergence/Complexity Guarantees (~25–30 words)]
Furthermore, we [extend the method to general NLoS/multi-target settings / decentralize the algorithm over time-varying networks], establishing provable [convergence to stationary points / O(1/√T) or linear convergence rate / linear complexity O(MK²)] without requiring [Restrictive Old Assumption, e.g., convexity / large batch sizes].

[S7 Theoretical Tradeoff Insight or Broad Applicability Elevation (~18–24 words; may merge with S6 for a 7-sentence version)]
Notably, our analytical findings reveal fundamental tradeoffs between [Metric A, e.g., sensing CRB / communication overhead] and [Metric B, e.g., achievable rate / estimation accuracy], and are broadly applicable to [Extended Scenarios].

[S8 Numerical Simulation / Experimental Dual Validation Closing (~20–28 words)]
Extensive numerical simulations [and real-world/hardware experiments] validate our theoretical analyses and demonstrate that the proposed [algorithm/estimator] closely approaches the [CRB / global optimum] while significantly outperforming existing benchmarks in both accuracy and efficiency.
```

---

## 3. Index Terms Template (4–5 Terms, Strict IEEE A–Z Alphabetical Order)

```text
Index Terms—[A-Z Term 1: e.g., Beamforming design], [Term 2: e.g., Cramér–Rao bound (CRB)], [Term 3: e.g., integrated sensing and communication (ISAC)], [Term 4: e.g., nonconvex optimization], [Term 5: e.g., subspace structure].
```
> **Formatting Rules**: Capitalize only the first letter of the first term, and keep the remaining terms lowercase except for proper nouns and all-caps acronyms; separate with commas, end with a period `.`; sort strictly in A–Z alphabetical order.

---

## 4. Section I. INTRODUCTION (Block-by-Block Long Introduction Template | 91% Merge Related Work, Target 1,250–1,750 Words)

> **Layout Tip**: Because 91.0% of IEEE TSP papers do not include a standalone `II. Related Work`, divide `I. INTRODUCTION` naturally into 5–6 logical blocks (if exceeding 1,500 words, use subsections `A. Related Work / Literature Review` and `B. Main Contributions and Organization` for clean hierarchy).

### Block 1: Macro Context + Core Signal Processing Problem Anchoring (150–220 words)
```text
[Broad Technological Trend, e.g., Integrated sensing and communications (ISAC) / Distributed signal processing over large-scale networks] has emerged as a cornerstone of [Application Domain, e.g., 6G wireless networks / autonomous sensing / modern data science] [1]–[3]. A fundamental problem in this context is [Exact Signal Processing Task], which seeks to [concise mathematical goal: estimate parameters / design precoders / recover structured signals] from [noisy/incomplete/distributed observations] [4]–[6].
```

### Block 2: Systematic Literature Synthesis & "Taxonomy-Based Critique" (500–750 words, optional subsection `A. Related Works`)
```text
A. Related Works

Existing studies on [Core Task] can be broadly classified into [two/three] main categories according to their [modeling assumptions / algorithmic paradigms].

1) [School 1 Name, e.g., Model-Based Deterministic / Centralized Methods]: Early and classical works [7]–[12] formulated [Task] under the assumption of [Idealized Assumption 1, e.g., far-field planar waves / deterministic transmit covariance / doubly-stochastic mixing matrices]. Specifically, [Representative Work A] [8] proposed [Method A] using [Tool], while [Work B] [10] extended it to [Setting]. However, these approaches suffer from [Specific Mathematical Drawback 1, e.g., cubic complexity O(M³) in the number of antennas / severe performance degradation under random data symbols] [11], [12].

2) [School 2 Name, e.g., Low-Complexity Heuristics / Data-Driven Learning Methods]: To mitigate computational burdens or model uncertainty, recent efforts [13]–[18] have explored [Suboptimal Heuristics / Deep Learning / Distributed Schemes]. For instance, [Work C] [14] leveraged [Mechanism], and [Work D] [16] applied [Neural Architecture]. Nevertheless, these methods either lack [theoretical convergence / optimality / identifiability guarantees] or fail to account for [Critical Physical/Statistical Coupling, e.g., spherical amplitude-phase variation / non-uniform gradient quantization] [17], [18].

[Optional: Reference Table I here — cross-literature comparison of theoretical assumptions and convergence rates!]
Table I summarizes the key theoretical differences between our work and representative existing algorithms in terms of [assumptions, complexity, and convergence guarantees].
```

### Block 3: Research Motivation & Core Mathematical Intuition (180–250 words)
```text
Despite these notable advances, a unified theoretical understanding and a provably efficient algorithm for [Exact Problem Under Realistic Setting] remain largely open. Motivated by this gap, we take a fundamentally different perspective: rather than directly tackling the [high-dimensional / intractable] original formulation via generic solvers or black-box approximations, we first uncover [Core Mathematical Structure / Fundamental Performance Limit, e.g., an inherent low-dimensional subspace structure / the exact fourth-moment governing law / a closed-form spherical-wave CRB]. This theoretical insight directly unlocks [low-complexity / provably convergent / globally optimal] algorithm design.
```

### Block 4: Explicit Contributions List (Strictly 3–4 Items, 220–350 words, optional subsection `B. Main Contributions`)
```text
B. Main Contributions

The main contributions of this paper are summarized as follows:
• [Contribution 1 — Exact Model & Fundamental Limit / Structural Theorem]: We formulate [Exact Problem] under [Realistic Physical/Statistical Model] and theoretically establish [Theorem 1–2: e.g., exact FIM/CRB and its asymptotic scaling law / a universal low-dimensional subspace structure for all positive stationary points / uniqueness of signal separation up to ...].
• [Contribution 2 — Structure-Exploiting Efficient Algorithm Design]: Exploiting this theoretical characterization, we develop [Algorithm 1 Name], which reformulates the coupled nonconvex problem into [tractable subproblems with closed-form updates], reducing per-iteration complexity from O([Old]) to O([New]).
• [Contribution 3 — Rigorous Convergence/Error/Optimality Proof & General Extension]: We rigorously prove that [Algorithm 1] achieves [stationary convergence / O(1/√T) or linear convergence rate / bounded variance / minimum MSE] without requiring [restrictive old assumption in [X], [Y]]. Moreover, we extend the framework to [distributed / multi-target / NLoS / general settings].
• [Contribution 4 — Monte Carlo & Experimental Dual Validation]: Extensive numerical simulations [and experiments on real-world/hardware datasets] corroborate our theoretical bounds and demonstrate substantial gains over state-of-the-art benchmarks in both estimation/optimization accuracy and runtime/communication efficiency.
```

### Block 5: Paper Organization Roadmap (60–90 words, used in 26.8% of papers, strongly recommended for multi-section papers!)
```text
The remainder of this paper is organized as follows. Section II introduces the system/signal model and formulates the mathematical problem. Section III derives the fundamental theoretical bounds [or structural properties]. Section IV develops the proposed low-complexity algorithm along with its convergence and complexity analyses. Section V presents numerical simulations [and real-data experiments], and Section VI concludes the paper.
```

### Block 6: `Notation` Paragraph (80–130 words, ★ Strongly Recommended IEEE TSP Signature!)
```text
Notation: Throughout this paper, scalars, vectors, matrices, and sets are denoted by italic ($x$), boldface lowercase ($\mathbf{x}$), boldface uppercase ($\mathbf{X}$), and calligraphic ($\mathcal{X}$) letters, respectively. The superscripts $(\cdot)^{\mathsf{T}}$, $(\cdot)^{*}$, $(\cdot)^{\mathsf{H}}$, $(\cdot)^{-1}$, and $(\cdot)^{\dagger}$ represent the transpose, complex conjugate, Hermitian transpose, inverse, and pseudoinverse, respectively. $\mathbb{R}^{M \times N}$ and $\mathbb{C}^{M \times N}$ denote the sets of $M \times N$ real and complex matrices, while $\mathbf{I}_N$ and $\mathbf{0}$ denote the $N \times N$ identity matrix and all-zero matrix/vector. $\|\cdot\|_2$, $\|\cdot\|_F$, $\mathrm{Tr}(\cdot)$, $\mathrm{rank}(\cdot)$, and $\mathrm{diag}(\cdot)$ represent the Euclidean norm, Frobenius norm, trace, rank, and diagonalization operator, respectively. $\mathbb{E}[\cdot]$ denotes expectation, $\Re\{\cdot\}$ and $\Im\{\cdot\}$ denote real and imaginary parts, and $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ stands for the circularly symmetric complex Gaussian distribution with mean $\boldsymbol{\mu}$ and covariance $\boldsymbol{\Sigma}$.
```

---

## 5. Section II. SYSTEM / SIGNAL MODEL AND PROBLEM FORMULATION (51% TSP Section II Standard!)

```text
II. SYSTEM MODEL AND PROBLEM FORMULATION

A. Physical Observation / Signal Model
Consider a [System Description, e.g., monostatic near-field MIMO radar / multi-cell MU-MIMO / decentralized network of N agents] as depicted in Fig. 1. [Clearly describe physical geometry and dimension variables]. The received observation vector/matrix at [time slot / node] is modeled as
    $\mathbf{y} = \mathbf{H}(\boldsymbol{\theta})\mathbf{x} + \mathbf{n},$    (1)
where $\mathbf{H}(\boldsymbol{\theta}) \in \mathbb{C}^{M \times N}$ denotes the [channel/steering/sensing matrix] parameterized by the unknown vector $\boldsymbol{\theta}$, $\mathbf{x}$ is the [transmitted signal / source vector], and $\mathbf{n} \sim \mathcal{CN}(\mathbf{0}, \sigma^2 \mathbf{I}_M)$ represents additive white Gaussian noise (AWGN).

[Put every mathematical premise used in proofs in plain sight!]
Before proceeding, we state the following standard assumptions used in our theoretical analysis:
• Assumption 1 (Smoothness / Boundedness / Regularity): [e.g., The local objective function $f_i(\cdot)$ is $L$-smooth, i.e., $\|\nabla f_i(\mathbf{x}) - \nabla f_i(\mathbf{y})\|_2 \le L\|\mathbf{x}-\mathbf{y}\|_2$, $\forall \mathbf{x}, \mathbf{y}$.]
• Assumption 2 (Network Connectivity / Identifiability / Noise Statistics): [e.g., The communication graph $\mathcal{G}$ is strongly connected and the mixing matrix $\mathbf{W}$ is column-stochastic.]

B. Problem Formulation
Our goal is to [estimate $\boldsymbol{\theta}$ / jointly optimize variables $(\mathbf{W}, \mathbf{t})$] to [minimize MSE/CRB / maximize weighted sum rate] subject to [hardware/power/communication constraints]. Formally, the optimization problem is formulated as
    $(\text{P1}) \quad \min_{\mathbf{W}, \mathbf{t}} \; f(\mathbf{W}, \mathbf{t}) \quad \text{s.t.} \; g_k(\mathbf{W}, \mathbf{t}) \le 0, \; \forall k \in \mathcal{K}, \quad \mathbf{t} \in \mathcal{C},$    (2)
where [define the physical meaning of $f, g_k, \mathcal{C}$].

[Proactively dissect the mathematical obstacles of (P1), proving this is far from a trivial CVX call!]
Problem (P1) is highly challenging to solve directly for three main reasons: (i) the objective function $f(\mathbf{W}, \mathbf{t})$ is strongly nonconvex with respect to [variable $\mathbf{t}$]; (ii) the variables $\mathbf{W}$ and $\mathbf{t}$ are intricately coupled inside [term]; and (iii) the dimension of $\mathbf{W}$ scales with the large array size $M$, rendering conventional solvers computationally prohibitive.
```

---

## 6. Section III & IV. THEORETICAL ANALYSIS, PROPOSED ALGORITHM & COMPLEXITY (TSP Crown Skeleton!)

### 1. Fundamental Limit / Solution-Structure Theorems + `Remark` Translator Skeleton
```text
III. FUNDAMENTAL PERFORMANCE LIMITS [OR: STRUCTURAL PROPERTIES OF (P1)]

To gain theoretical insights into (P1) and establish a rigorous performance benchmark, we first derive [the Cramér–Rao bound / the optimal solution structure].

Lemma 1 (Intermediate Technical Result): Under Assumption 1, [auxiliary matrix identity / equivalent relaxation relation / FIM block expression]:
    [Eq. (12)]
Proof: [Include directly in main text if only 4–6 lines; if lengthy, write] See Appendix A. □

Theorem 1 (Main Theoretical Result — CRB / Optimal Structure / Uniqueness): Under Assumptions 1–2, [any positive stationary point admits a low-dimensional subspace form / closed-form general multi-target CRB / uniqueness theorem]:
    [Eq. (15)]
Proof: See Appendix B. □

Corollary 1 (Asymptotic Scaling Law / Special-Case Closed Form): In the [single-target / high-SNR / large-array $M \to \infty$] regime, the bound in (15) simplifies to
    [Eq. (18)]
which scales as $\mathcal{O}(1 / [M^3 \cdot \text{SNR}])$ [or: yields a maximum performance gain upper-bounded by X.XX dB over conventional fixed systems].

Remark 1 (Physical and Engineering Insights): Theorem 1 and Corollary 1 reveal two important insights. First, [translate the physical mechanism behind the equations in plain terms]. Second, when [special-case parameter vanishes], Eq. (15) smoothly reduces to the classical result in [12], serving as a consistency check.
```

### 2. Algorithm Design & `Algorithm 1` Pseudocode Skeleton (73.2% Mandatory in TSP!)
```text
IV. PROPOSED LOW-COMPLEXITY ALGORITHM AND CONVERGENCE ANALYSIS

A. [Alternating / Majorization-Minimization / ADMM / Unrolled] Framework
Exploiting the [structure in Theorem 1], we decouple (P1) into two tractable subproblems and solve them iteratively.
1) Updating $\mathbf{W}$ with fixed $\mathbf{t}$: [present equivalent reformulation Proposition 1 and closed-form update (24)].
2) Updating $\mathbf{t}$ with fixed $\mathbf{W}$: [construct convex surrogate upper bound (27) and gradient-projection/closed-form step (30)].

The overall procedure is summarized in Algorithm 1.

------------------------------------------------------------------------
Algorithm 1: Proposed [Acronym] Algorithm for Solving Problem (P1)
------------------------------------------------------------------------
Input:  Channel/observation data $\mathbf{y}$, system parameters $(M, K, \sigma^2)$,
        step sizes $\{\eta^{(t)}\}$, tolerance $\varepsilon > 0$, max iterations $T_{\max}$.
Output: Optimized solution $(\mathbf{W}^{\star}, \mathbf{t}^{\star})$ [or estimate $\hat{\boldsymbol{\theta}}$].
1: Initialize $\mathbf{W}^{(0)}$ and $\mathbf{t}^{(0)}$ via [smart initialization, e.g., geometric/ZF init]; set $t \leftarrow 0$.
2: repeat
3:    Update auxiliary variable $\mathbf{U}^{(t+1)}$ in closed form via (21);
4:    Update $\mathbf{W}^{(t+1)}$ in the reduced subspace via (24);
5:    Construct surrogate function via (27) and update $\mathbf{t}^{(t+1)}$ via (30);
6:    $t \leftarrow t + 1$;
7: until $|f^{(t)} - f^{(t-1)}| / |f^{(t-1)}| \le \varepsilon$ or $t = T_{\max}$.
8: Return $(\mathbf{W}^{(t)}, \mathbf{t}^{(t)})$.
------------------------------------------------------------------------

B. Convergence and Complexity Analysis
Theorem 2 (Convergence Guarantee / Rate): Suppose Assumptions 1–2 hold and the step size satisfies [condition]. Then, the objective sequence $\{f(\mathbf{W}^{(t)}, \mathbf{t}^{(t)})\}$ generated by Algorithm 1 is monotonically non-increasing and every limit point is a stationary point of (P1) [or: converges to an $\epsilon$-stationary point at a rate of $\mathcal{O}(1/\sqrt{T})$ / linearly as $\mathcal{O}(\rho^t)$].
Proof: See Appendix C. □

[Complexity Analysis Paragraph (72.7% Mandatory in TSP!)]
Complexity Analysis: In each iteration of Algorithm 1, Step 3 requires $\mathcal{O}(MK^2)$ floating-point operations (flops), Step 4 incurs $\mathcal{O}(K^3)$ flops owing to the low-dimensional subspace reduction, and Step 5 costs $\mathcal{O}(MN)$. Hence, the total per-iteration computational complexity is $\mathcal{O}(MK^2 + MN)$, which scales linearly with the array size $M$, in sharp contrast to the cubic complexity $\mathcal{O}(M^3)$ of conventional full-dimensional methods [10], [14] (see Table II).
```

---

## 7. Section V. NUMERICAL / SIMULATION RESULTS (Simulation, Compact Table Skeletons, Captions & 4-Step Discussion Template)

### 1. Standard Subsection & Simulation Setup Paragraph
```text
V. NUMERICAL RESULTS

A. Simulation Setup and Benchmarks
In this section, we evaluate the performance of the proposed [MethodName] through Monte Carlo simulations averaged over [N_mc = 500 / 1000] independent trials [and validate it on real-world/hardware data]. Unless otherwise specified, the default system parameters are summarized in Table I [or list key parameters inline: carrier frequency $f_c = 28$ GHz, $M = 64$, $K = 8$, $\varepsilon = 10^{-4}$]. We compare our method against the following benchmarks: (1) Theoretical CRB (Theorem 1) [or Global Optimal BT-BFS]; (2) [Benchmark 1] [10]; (3) [Benchmark 2] [14]; and (4) [Benchmark 3] [18].
```

### 2. Two Signature High-Value Compact Table Skeletons in IEEE TSP

#### (1) Theoretical Property & Complexity Comparison Table (Table I — Place in Sec. I or Sec. IV; Huge Authority Booster!)
> **TABLE I**  
> COMPARISON OF THEORETICAL ASSUMPTIONS, PER-ITERATION COMPLEXITY, AND CONVERGENCE GUARANTEES WITH EXISTING ALGORITHMS.

| Algorithm | Network / Channel Setting | Nonconvexity Allowed | Per-Iteration Complexity | Convergence Rate |
| :--- | :--- | :---: | :---: | :---: |
| Baseline A [10] | Centralized / Ideal FPA | No | $\mathcal{O}(M^3)$ | Sublinear $\mathcal{O}(1/T)$ |
| Baseline B [14] | Doubly-Stochastic | Yes (Large Batch) | $\mathcal{O}(M^2 K)$ | $\mathcal{O}(1/\sqrt{T})$ |
| Baseline C [18] | Left-Stochastic | Yes | $\mathcal{O}(M^2 K + K^3)$ | Asymptotic |
| **Proposed (Alg. 1)** | **Time-Varying / General** | **Yes (No Large Batch)** | **$\mathcal{O}(MK^2 + MN)$** | **Linear / $\mathcal{O}(1/\sqrt{T})$** |

#### (2) Default Simulation Parameters Summary Table (Table II — Keeps Simulation Section Clean)
> **TABLE II**  
> DEFAULT SIMULATION PARAMETERS.

| Parameter | Symbol | Default Value | Parameter | Symbol | Default Value |
| :--- | :---: | :---: | :--- | :---: | :---: |
| Number of BS antennas | $M$ | $64$ | Carrier frequency | $f_c$ | $28\text{ GHz}$ |
| Number of users / targets | $K$ | $8$ | Noise variance | $\sigma^2$ | $-90\text{ dBm}$ |
| Number of snapshots | $L$ | $100$ | Convergence tolerance | $\varepsilon$ | $10^{-4}$ |
| Monte Carlo trials | $N_{\text{mc}}$ | $500$ | Max iterations | $T_{\max}$ | $200$ |

### 3. Golden Self-Contained TSP Figure Caption Templates (Target 30–40 Words)
- **System Geometry Diagram Fig. 1**:
  > `Fig. 1. Illustration of the considered [near-field MIMO radar / MA-enabled ISAC / distributed sensor network] system with $M$ antennas and $K$ targets/users, highlighting the [spherical wavefront geometry / movable aperture region / communication topology].`
- **Log-Scale RMSE vs. SNR (With CRB Reference) Fig. 3**:
  > `Fig. 3. Position estimation RMSE versus SNR for different algorithms over $N_{\text{mc}} = 500$ Monte Carlo trials ($M = 64$, $K = 4$, $L = 100$). The theoretical CRB derived in Theorem 1 is plotted as a dashed reference line.`
- **Convergence Curves & Runtime Tradeoff Fig. 2 / Fig. 6**:
  > `Fig. 2. Convergence behavior of Algorithm 1 under different array sizes $M \in \{32, 64, 128\}$ at $\text{SNR} = 10\text{ dB}$: (a) objective value versus iteration index, and (b) normalized optimality residual on a logarithmic scale.`

### 4. Fill-in-the-Blank Template for the "Four-Step Theory-Confirmed Discussion" (Universal Across Every Figure!)
```text
[Step 1 Direct Macro Trend] Fig. 3 plots the estimation RMSE versus SNR for the proposed estimator and all benchmarks, alongside the theoretical CRB derived in Theorem 1.
[Step 2 Strict Check Against Theoretical Bound ★ TSP Core!] As observed, in the moderate-to-high SNR regime ($\text{SNR} \ge 5\text{ dB}$), the RMSE curve of Algorithm 1 tightly coincides with the theoretical CRB, achieving a reduction of approximately [X.X dB] over [Benchmark A] [10] and verifying the asymptotic efficiency established in Theorem 1.
[Step 3 Physical/Mathematical Root-Cause Attribution] In contrast, [Benchmark B] [14] exhibits a noticeable error floor at high SNR because it relies on the [far-field planar-wave / deterministic covariance] approximation, introducing an irreducible model-mismatch bias that cannot be eliminated by increasing transmit power.
[Step 4 Boundary Phenomenon & Tradeoff Disclosure] At very low SNR ($\text{SNR} < -5\text{ dB}$), all practical estimators slightly depart from the CRB due to the well-known threshold effect, while our method still maintains the lowest error floor and requires [85% less CPU runtime] as reported in Table III.
```

---

## 8. Section VI. CONCLUSION & APPENDIX (Conclusion & Appendix Templates)

### 1. Conclusion (Target 150–210 Words, 6–8 Sentences, Primarily Past Tense; Strictly Do NOT Copy-Paste the Abstract!)
```text
VI. CONCLUSION

In this paper, we investigated [Exact Signal Processing Problem] in [System Setting] by explicitly accounting for [Key Physical/Statistical Realism]. We first established a rigorous theoretical foundation by deriving [Theorem 1: e.g., the closed-form CRB and asymptotic scaling laws / the universal LDS structure of stationary points / uniqueness conditions]. Building upon these analytical properties, we developed [Algorithm 1 Name] and its [distributed / general] extension, proving [monotonic convergence to stationary points / exact convergence rate] with significantly reduced complexity $\mathcal{O}(\cdot)$. Extensive Monte Carlo simulations [and real-data validations] corroborated our theoretical findings, demonstrating that the proposed framework closely approaches the fundamental performance limits while outperforming existing benchmarks in both accuracy and computational efficiency. Future work will extend this theoretical framework to [Concrete Theoretical Extension, e.g., wideband beam-squint regimes / asynchronous time-varying topologies / nonlinear observation models].
```

### 2. Full Appendix Proof Skeleton (The Ultimate Tool to Keep the Main Text Clean!)
```text
APPENDIX A
PROOF OF THEOREM 1

To prove Theorem 1, we first examine the Karush–Kuhn–Tucker (KKT) optimality conditions [or: block structure of the Fisher information matrix (FIM)] of problem (P1). Let $\boldsymbol{\lambda} \ge \mathbf{0}$ denote the Lagrange multipliers associated with constraints (2b). Setting the Wirtinger gradient with respect to $\mathbf{W}^{*}$ to zero yields
    [Eq. (A.1)]
Applying Lemma 1 and [Matrix Inversion Lemma / Cauchy–Schwarz / Jensen's inequality] to (A.1), we obtain
    [Eq. (A.2)]
Finally, combining (A.2) with Assumption 1 establishes (15), which completes the proof. □
```

---

## 9. "30-Item Logic & Writing Red-Line Self-Audit Checklist" Before Submitting to IEEE TSP (Mandatory Pre-Flight Sweep!)

Before finalizing or revising any manuscript targeting *IEEE Transactions on Signal Processing*, check off every item below through the eyes of a strict TSP reviewer:

### A. Scientific Problem & Mathematical Framing Closed Loop (1–8)
- [ ] **1. Farewell to "Black-Box / Minor-Tweak" Pseudo-Problems**: Does the paper establish genuine signal-processing structural insights, fundamental performance limits (CRB / scaling laws / uniqueness), or convergence theory under relaxed assumptions—rather than merely stacking black-box networks?
- [ ] **2. Physical Self-Consistency of the Observation Model**: Is the signal/system observation equation $\mathbf{y} = \mathbf{H}(\boldsymbol{\theta})\mathbf{x} + \mathbf{n}$ in Section II unambiguous, with dimensions, physical units, statistical distributions, and hardware constraints fitting together seamlessly?
- [ ] **3. Zero Gaps in the 4D Closed Loop**: Do Intro pain points → Core Theorems/Lemmas → Algorithm steps → Simulation curves align strictly one-to-one, with zero "orphan theorems" and zero "unverified claims"?
- [ ] **4. Explicit `Assumptions` Upfront**: Are all mathematical premises relied upon by the theorems (smoothness, boundedness, connectivity, element spacing, etc.) stated honestly, explicitly, and reasonably?
- [ ] **5. Title Claims Match Proven Theorems**: If the title claims `Optimal`, `Low-Complexity`, `Linear Convergence`, or `Variance-Bounded`, does the main text contain a matching rigorous proof (rather than just a local heuristic)?
- [ ] **6. Rigorous Dissection of Problem Obstacles**: Immediately after formulating `(P1)`, have you explicitly identified its 2–3 mathematical barriers (nonconvexity, tight coupling, high-dimensional inversion) explaining why off-the-shelf solvers fail?
- [ ] **7. Degenerate Sanity Checks**: In limiting special cases (single target, fixed antennas, noiseless setting, symmetric graph), do your core theorems or closed-form formulas cleanly reduce to classical known results?
- [ ] **8. Honest Boundary Delimitation**: Are the exact validity conditions of each theorem clearly stated (e.g., *"up to the indeterminacy of the signal averages,"* *"moderate-to-high SNR regime,"* *"globally optimal under LoS vs. stationary point under NLoS"*)?

### B. Front Matter, Long Introduction & Notation Discipline (9–16)
- [ ] **9. Concise, Restrained Title**: **8–12 words** (never >15 words), proper Title Case, no forced awkward acronym + colon, no hollow self-praising adjectives, and no trailing period?
- [ ] **10. Hardcore, Dense Abstract**: Single paragraph of **180–225 words (7–9 sentences)**, zero citations `[1]`, zero undefined acronyms, with the middle (S3–S7) clearly spotlighting core theoretical results, algorithmic mechanisms, and convergence/complexity guarantees?
- [ ] **11. Compliant, Targeted Index Terms**: 4–5 terms covering broad field + task + mathematical tool + physical constraint, sorted in **A–Z alphabetical order** as recommended by IEEE, ending with a period?
- [ ] **12. True to TSP Section DNA**: Is the literature review woven naturally into **`I. INTRODUCTION`** (without blindly copying vision journals' redundant standalone `II. Related Work`), allowing Section II to enter `System Model / Preliminaries / Problem Formulation` directly?
- [ ] **13. Proper Long-Intro Length & Taxonomy**: Is the Introduction around **1,250–1,750 words**, organizing prior work by mathematical paradigm and critiquing gaps (rather than a chronological "A did X, B did Y" ledger)?
- [ ] **14. Contribution Count & Hardcore Substance**: Are **3–4 explicit contributions** listed, each specifying concrete mathematical outcomes (such as $\mathcal{O}(\cdot)$ rates, closed-form CRB, or exact assumptions relaxed over `[X]`)?
- [ ] **15. Mandatory Standard `Notation` Paragraph**: Does Section I end with a complete `Notation:` paragraph, and are boldface vectors/matrices, transposes $(\cdot)^{\mathsf{T}}$, Hermitian transposes $(\cdot)^{\mathsf{H}}$, and norms 100% consistent throughout?
- [ ] **16. Conclusion Is Not a Reworded Abstract**: Summarizes theoretical outcomes, algorithmic guarantees, and simulation confirmation concisely in past tense (150–210 words), with restrained, concrete theoretical extensions?

### C. Equations, Theorems, Algorithms, Figures, Colors & References (17–30)
- [ ] **17. Sufficient Theoretical Depth**: Is the numbered-equation chain thorough and airtight (TSP median **~55 equations**), containing formal `Theorem / Lemma / Proposition / Corollary` environments (85.9% standard, median **~6 items**)?
- [ ] **18. Complete Proofs & Clean Layout**: Does every theorem have a rigorous proof (never skipping core steps with *"obviously"*), with tedious matrix/inequality derivations (>15 lines) gracefully offloaded to **`Appendix A / B`**?
- [ ] **19. `Remark` Translates Physical Intuition**: Is every core theorem followed immediately by a concise, insightful `Remark` translating cold equations into physical/engineering insights?
- [ ] **20. Compliant `Algorithm` Pseudocode**: Formatted cleanly with `Input / Output / Initialize / repeat-until`, with every update step referencing exact main-text equation numbers?
- [ ] **21. Dual-Closed Complexity Analysis**: Have you both derived theoretical Big-$\mathcal{O}(\cdot)$ arithmetic/communication complexity AND verified it with measured CPU runtime or transmitted bit plots/tables in simulations?
- [ ] **22. Theoretical Benchmark Curves Plotted**: Do estimation plots overlay the **dashed CRB / CRLB benchmark** (65.5% standard)? Do optimization plots show convergence curves or small-scale global optima?
- [ ] **23. Transparent Monte Carlo Trials & Settings**: Are the number of independent Monte Carlo trials (e.g., 500–1,000), noise definitions, step sizes, and initialization strategies clearly stated for reproducibility?
- [ ] **24. Log Scales & Scaling-Law Verification**: Are MSE/RMSE/NMSE/residual convergence curves plotted on logarithmic Y-axes (`semilogy`)? Do parameter sweeps over key dimensions ($M, L, r, K$) directly verify theoretical scaling laws?
- [ ] **25. Simulation Colors Follow TSP Vector Standards**: Do line plots use a high-contrast cycle (e.g., `#0474BC`, `#DC541C`, `#ECB424`, `#7C2C8C`, `#74AC34`, `#142C54` dashed CRB) **paired simultaneously with distinct line styles + distinct markers so black-and-white prints stay 100% distinguishable**?
- [ ] **26. Soft Diagram Fills & High-Resolution Vectors**: Do system diagrams use low-saturation soft fills (`#DCECF4`, `#FCE4D4`, `#FCF4CC`, `#ACD48C`) with small-area accents (`#A4CC3C`), with all figures exported as vector `.pdf/.eps` and inner labels remaining $\ge 7.5\text{–}8\text{ pt}$ when scaled to a `3.5 in` single column?
- [ ] **27. Compact, High-Value Tables**: Free of redundant numerical tables (1–3 crisp tables such as theoretical property comparison / parameter summary / complexity table), captions placed above (`TABLE I`), booktabs style with zero vertical rules, best bolded + second-best underlined?
- [ ] **28. Figure Discussions Avoid Coordinate Recitation**: Does every figure discussion follow the 4-step structure ("macro trend → check alignment with Theorem/CRB → physical/mathematical mismatch attribution → boundary/threshold disclosure")?
- [ ] **29. Classics-Plus-Frontier Reference Balance**: Total references around **42–60** (median 49), **~28%–40% from the last 3 years and ~45%–60% from the last 5 years**, anchoring classical mathematical foundations alongside **12–20 papers from *IEEE TSP* itself**?
- [ ] **30. Zero-Flaw IEEE Citation Formatting**: Numbered strictly in order of first appearance; multi-citations formatted as `[1]–[5]` or `[1], [3], [5]` (never `[1, 3, 5]`); `[12]` never used as a grammatical subject; and all formally published arXiv preprints updated to official journal metadata?
