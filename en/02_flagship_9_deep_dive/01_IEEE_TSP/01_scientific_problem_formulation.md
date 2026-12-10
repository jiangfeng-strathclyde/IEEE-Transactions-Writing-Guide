# Deep Guide to Scientific Problem Formulation and Novel Entry Points in IEEE TSP

> **Why is this placed first as the core centerpiece with the largest length?**
> After closely reading 220 full-text *IEEE Transactions on Signal Processing* (IEEE TSP) papers (including 19 official regular-issue PDFs and 18 cross-domain benchmark exemplars), the single most striking conclusion is this: **what determines whether a paper clears IEEE TSP's stringent mathematical review bar is never "how long or ugly the equations you derived are" or "how flashy your stacked deep-learning modules look," but whether the scientific problem constructed in Sections I–II strikes a "fundamental physical/statistical contradiction" in signal processing and delivers a clear, provable structural insight or fundamental performance limit.**
>
> Below, we completely dissect how top IEEE TSP scientists discover and construct "hardcore scientific problems"—and how a complete outsider or beginning graduate student can refine a vague idea step by step into a top-tier problem that makes TSP reviewers nod immediately.

---

## 1. First, Eliminate 4 "Pseudo-Problem Traps" That Trigger Desk/First-Round Rejection in IEEE TSP

Many beginners crossing over from communications, radar, graph learning, or AI bring playbooks that work for ordinary conferences or applied journals to IEEE TSP—only to receive a first-round rejection citing *"Insufficient theoretical depth / heuristic / lacks mathematical justification / out of TSP scope."* Before writing a single word, you must completely avoid these 4 TSP-specific "pseudo-problem traps":

| Pseudo-Problem Framing (Instant Red Flag for TSP Reviewers) | Why It Fails in IEEE TSP | Right Direction to Upgrade into a True IEEE TSP Scientific Problem |
| :--- | :--- | :--- |
| **Trap 1: Pure Black-Box Deep Learning Hyperparameter Tuning**<br>"We apply Transformer/GNN/Diffusion to channel estimation/radar localization/filtering, achieving 2 dB lower MSE than traditional methods in simulations." | Lacks any **identifiability, CRB proximity, error bound, posterior characterization, or convergence guarantee**; reviewers cannot tell whether the gain stems from genuine signal structure or overfitting to specific simulation parameters. | Must ask: *"Which exact step of mathematical inference does the deep network replace? Can we derive a **closed-form posterior** (e.g., `TSP_201` DANSE), prove a **distributionally robust generalization bound and algorithm unrolling convergence** (e.g., `TSP_019`), or prove that it **approaches the CRB lower bound**?"* |
| **Trap 2: Trivial "Parameter Tweak / Ordinary Constraint Addition"**<br>"Prior work on Problem P only considered a sum-power constraint; we add a per-antenna power constraint and solve it using off-the-shelf CVX/SCA/ADMM." | Merely plugging an existing optimization toolkit into a slightly modified objective reveals neither a new **optimal solution structure** nor does it overcome a genuine mathematical barrier (such as strong nonconvexity, nonsmoothness, tight variable coupling, or exponential complexity). | Must ask: *"Where exactly does the new physical architecture (e.g., BD-RIS beyond-diagonal scattering constraints, continuous movable-antenna nonconvex manifolds, fourth-order moments of random signals) cause old algorithms to **break down mathematically**? Does the new problem's optimum hide a **closed-form structure or low-dimensional subspace** (e.g., `TSP_001`, `TSP_027`)?"* |
| **Trap 3: Living in an "Idealized Deterministic Assumptions" Bubble**<br>"We assume transmitted pilots/sensing waveforms are completely deterministic and known, antenna positions are fixed, waves are far-field planar, channels are perfectly synchronized, and graph topologies are strictly known and noiseless." | These are textbook assumptions from 10–20 years ago. In 6G ultra-massive arrays, near-field spherical wavefronts, random ISAC data waveforms, and distributed heterogeneous networks, **classical assumptions contradict real physics and information theory**. | Must ask: *"When communication data itself is **random** (`TSP_198`, `TSP_199`), electromagnetic waves are in the **near-field spherical regime** (`TSP_207`), or distributed network **scale grows unboundedly causing phase errors to diverge** (`TSP_202`), how do classical metrics and algorithms collapse?"* |
| **Trap 4: "Purely Heuristic Algorithm" Without a "Performance Benchmark"**<br>"We propose a new multi-target joint estimation algorithm and compare it against two 2018 classical algorithms; our RMSE is lower." | In TSP, **beating a couple of weak baselines is completely unconvincing!** Reviewers will inevitably ask: "How far is your algorithm from the physical/statistical limit (CRB / global optimum / information-theoretic capacity)? How do its complexity and asymptotic error scale as antenna count $N$ or dimension $d$ grows?" | Must establish a **Theoretical Benchmark**: either derive the **CRB / CRLB** (and analyze asymptotic scaling laws, e.g., $1/N^3$ vs. $1/N$), establish **global optimality / tight relaxation bounds**, or prove **theoretical convergence rate bounds** (e.g., $O(1/\sqrt{T})$ or linear convergence)! |

---

## 2. The "Five-Step Logical Chain of Problem Formulation" Used by Top IEEE TSP Scientists

Dissecting 18 representative exemplars from our 220-paper TSP corpus (`TSP_001`, `TSP_004`, `TSP_007`, `TSP_023`, `TSP_024`, `TSP_025`, `TSP_026`, `TSP_027`, `TSP_196`, `TSP_198`, `TSP_199`, `TSP_200`, `TSP_201`, `TSP_202`, `TSP_203`, `TSP_204`, `TSP_205`, `TSP_207`), we find that the problem-formulation skeleton of virtually every high-caliber TSP paper strictly follows this **five-step mathematical logic chain**:

```
[Step 1: Establish an Exact Physical/Statistical Observation Model (Signal / Observation Model)]
   Write out the signal generation process unambiguously in equations: y = H(θ)x + n (or graph smoothness / state-space / distributed gradient model),
   clearly specifying known quantities, variables to be estimated/optimized, physical hardware constraints, and statistical Assumptions.
        │
        ▼
[Step 2: Uncover Fundamental Performance Limits or Structural Essence (Identifiability / Fundamental Limit)] ★ TSP Crown Starting Point!
   Do not rush into guessing an algorithm! First interrogate the mathematical essence:
   • Are the parameters uniquely identifiable? (Uniqueness / Identifiability)
   • What is the physical lower bound on estimation error (CRB / FIM) or the hidden geometry of optimal solutions (Subspace / Fourth-Moment)?
   • How do error or gain scale as network size / antenna count / dimension grows (Asymptotic Scaling)?
        │
        ▼
[Step 3: Pinpoint the Exact "Mathematical Gap" in Existing Theory or Algorithms (Theoretical / Algorithmic Gap)]
   Show precisely why classical methods hit a wall:
   • Complexity explodes cubically with dimension/antennas as O(M^3)?
   • Critical physical couplings are ignored (e.g., random communication symbols inducing ambiguity-function sidelobe variance, near-field joint amplitude-phase variation, wideband beam-split)?
   • Traditional convergence analyses rely on overly restrictive assumptions (convexity, doubly-stochastic matrices, huge batch sizes, perfect synchronization)?
        │
        ▼
[Step 4: Present a Rigorous Mathematical Problem Formulation (Exact Mathematical Problem Formulation)]
   Translate the real-world challenge cleanly into a well-posed mathematical problem (P1):
   min / max  f(x)   s.t.  g_i(x) ≤ 0, x ∈ C
   and explicitly dissect the mathematical difficulties (nonconvexity, tightly coupled variables, implicit expectations, combinatorial discreteness, nonsmoothness).
        │
        ▼
[Step 5: Design a Structure-Exploiting Algorithm with "Provable Guarantees" (Algorithm + Provable Guarantees)]
   Convert Step 2's mathematical insight into an efficient algorithm (closed-form / AO / MM / PDD / ADMM / unrolled network),
   and prove via formal Theorem / Proposition: global/stationary convergence, convergence rate, error upper bounds, optimality, or strictly lower O(·) complexity!
```

---

## 3. Deep Dissection: "7 High-Hit Entry Paradigms for New Problems" in IEEE TSP (With Published Corpus Cases)

This is the core "topic selection and problem-cracking dictionary" of the entire TSP manual. Whether you work in wireless sensing, array radar, optimization theory, graph signal processing, or data-driven filtering, checking your work against these **7 paradigms** will help you pinpoint a top-tier IEEE TSP scientific entry point.

---

### Paradigm 1: Breakdown of Classical Idealized Premises Under Real Physics / Information Theory (Idealized Assumption Breakdown)
> **Core Idea**: Classical signal processing theory often rests on simplifying assumptions such as "deterministic waveforms, far-field planar waves, stationary unbiasedness, single-machine centralization." Under new hardware or new scenarios, **you rigorously prove that the old assumption no longer holds and derive the correct mathematical metric and model under the new physical mechanism**.

- **Published Case 1A (Deterministic Radar Waveform → Random Communication Waveform)**: *Random ISAC Signals Deserve Dedicated Precoding* (IEEE TSP 2024, `TSP_198`, 15 pages, 64 equations, 7 theorems, 4 algorithms)
  - **Punctured Old Assumption**: Traditional radar and early ISAC precoding optimize the sample covariance matrix of the transmitted waveform as if it were **deterministic**.
  - **Physical / Information-Theoretic Root Cause**: An ISAC system must transmit **random communication data** to carry information! Once the transmitted symbols are random Gaussian signals, the deterministic sample-covariance assumption suffers severe mismatch, causing sensing estimation errors to fluctuate drastically.
  - **New Problem Formulation**: Defines a brand-new **ergodic linear minimum mean square error (ELMMSE)** as the average sensing metric for random signals → derives the **closed-form optimal structure** of data-dependent precoding (DDP) in sensing-only scenarios → proposes stochastic gradient projection (SGP)-based data-independent precoding (DIP) to cut real-time overhead → extends to full ISAC via penalty-based alternating optimization, directly proving the title's thesis: *"Random ISAC signals deserve dedicated precoding!"*
- **Published Case 1B (Uncontrolled Random-Data Sidelobes → Fourth-Moment Constellation Governance)**: *Reshaping the ISAC Tradeoff Under OFDM Signaling: A Probabilistic Constellation Shaping Approach* (IEEE TSP 2024, `TSP_199`, 13 pages, 51 equations, 6 theorems)
  - **Novel Entry Point**: Random communication symbols carried by OFDM induce severe sidelobe fluctuations in the ambiguity function (AF), causing missed weak targets and false ghost targets.
  - **Mathematical Insight (Stunning!)**: The authors analytically derive the statistical properties of the random OFDM ambiguity function and **prove for the first time that AF sidelobe variance is completely governed by the fourth moment of the constellation amplitude**!
  - **Closed-Loop Solution**: Formulates the sensing-communication tradeoff cleanly as a convex/structured optimization problem maximizing achievable information rate (AIR) subject to fourth-moment, power, and probability constraints, solved via a modified Blahut–Arimoto algorithm for optimal probabilistic constellation shaping (PCS), accompanied by a low-complexity heuristic.
- **Published Case 1C (Far-Field Planar Wave → Near-Field Spherical Wave Joint Amplitude + Phase Modeling)**: *Near-Field 3D Localization via MIMO Radar: Cramér–Rao Bound Analysis and Estimator Design* (IEEE TSP 2024, `TSP_207`, 14 pages, 99 equations, 6 theorems)
  - **Punctured Old Assumption**: Classical radar localization relies on far-field planar waves (angle coupling only, constant amplitude across elements) or simplified single-target models, ignoring **joint cross-element amplitude and phase variation of spherical wavefronts** in ultra-massive near-field arrays as well as unknown clutter interference covariance.
  - **Five-Step Closed Loop**: Builds an exact near-field spherical-wave multi-target observation model → derives the 3D-coordinate Fisher information matrix (FIM) and general CRB under unknown clutter covariance → derives a **matrix-free closed-form analytical CRB** for the single-target case and reveals its **asymptotic scaling laws** with target range and array aperture → proposes two practical maximum-likelihood (ML) multi-target estimators that hug the CRB in simulations.

---

### Paradigm 2: Hidden Mathematical Structure Discovery & "Dimensionality-Reduction Strike" on Complexity (Structural Discovery & Complexity Reduction)
> **Core Idea**: Many classical algorithms (e.g., WMMSE, graph optimization, large matrix inversion) achieve great performance, yet their complexity explodes as $O(N^3)$ with antenna count $N$ or node count, or their distributed communication cost becomes prohibitive. If you **prove via theorems that optimal solutions / stationary points naturally reside in a low-dimensional subspace or special structure**, you can slash complexity down to linear $O(N)$ without sacrificing performance!

- **Published Case 2A (Grand Unification via Universal Low-Dimensional Subspace Theory)**: *A Universal Low-Dimensional Subspace Structure in Beamforming Design: Theory and Applications* (IEEE TSP 2025, `TSP_001`, 17 pages, 33 equations, 11 theorems, 2 algorithms)
  - **Core Bottleneck**: Massive MU-MIMO beamforming faces two deadlocks—computational complexity exploding with base-station antenna count $M$, and fronthaul interaction overhead in distributed cooperation scaling proportionally with $M$.
  - **Blockbuster Theorem (Core Structural Insight)**: The authors abstract a **standard-form beamforming problem** encompassing both spectral efficiency and power consumption optimization, and rigorously prove via **11 theorems/lemmas** that **any positive stationary point of this problem necessarily exhibits a universal low-dimensional subspace (LDS) structure!**
  - **Dimensionality-Reduction Closed Loop**: Using multi-cell coordinated weighted sum-rate (WSR) maximization as a flagship example, the LDS structure compresses optimization variable dimension from the huge antenna count $M$ down to the tiny user count $K$, achieving **linear complexity, provable convergence to stationary points, and distributed interaction overhead completely independent of base-station antenna count $M$**, while demonstrating direct extensibility to ISAC, IRS, and beyond.
- **Published Case 2B (Rethinking Classical Algorithm Complexity Bottlenecks)**: *Rethinking WMMSE: Can Its Complexity Scale Linearly With the Number of BS Antennas?* (IEEE TSP 2023, `TSP_003`) and *Optimal Bilinear Equalizer for Cell-Free Massive MIMO Systems Over Correlated Rician Channels* (IEEE TSP 2025, `TSP_025`, 16 pages, 49 equations, 12 theorems)
  - **Entry Playbook**: In `TSP_025`, conventional full-dimensional optimal combining requires high-dimensional instantaneous matrix inversions; the authors restrict the combiner to a **bilinear equalizer (BE) structure** (statistical matrix × instantaneous estimated channel), derive **closed-form achievable spectral efficiency (SE) expressions** for centralized and distributed modes, and obtain three brand-new **closed-form optimal solutions**—centralized (C-OBE), distributed global-statistics (DG-OBE), and distributed local-statistics (DL-OBE)—approaching fully optimal combining at drastically lower complexity!

---

### Paradigm 3: New Physical Degrees of Freedom & Exact Theoretical Limit Quantification (New Physical DoF + Exact Limit Quantification)
> **Core Idea**: When a new physical hardware architecture emerges (such as Movable Antennas, Beyond Diagonal RIS, or True-Time-Delay wideband near-field arrays), **never just plug into old formulas!** The entry mode most valued by TSP is: **precisely characterize the new hardware's unique mathematical constraint manifold → derive the theoretical performance gain upper bound over conventional hardware → design dedicated globally/locally optimal algorithms for the new nonconvex constraints.**

- **Published Case 3A (Quantifying the Theoretical Ceiling of New Hardware: 4.77 dB!)**: *Antenna Position and Beamforming Optimization for Movable Antenna Enabled ISAC: Optimal Solutions and Efficient Algorithms* (IEEE TSP 2025, `TSP_027`, 16 pages, 70 equations, 5 theorems, 4 algorithms)
  - **Exact Modeling**: Derives the angle-estimation CRB for a movable-antenna (MA)-assisted ISAC system and formulates a highly nonconvex joint optimization of the antenna position vector (APV) and beamforming subject to communication SNR constraints.
  - **High-Value Theoretical Highlight**: For the receive-only MA scenario, the authors obtain a **closed-form optimal antenna position solution** and rigorously prove theoretically that **compared with conventional fixed-position antennas (FPA), the sensing CRB gain brought by MA has an exact upper bound—at most 4.77 dB!** (A physical upper-bound theorem pinned down to two decimal places is catnip for TSP reviewers!)
  - **Hierarchical Algorithmic Completeness**: Then for transmit MA, they design boundary-traversal breadth-first search (BT-BFS, globally optimal) and depth-first search (BT-DFS, low-complexity locally optimal) under LoS channels, plus an MM-based Rosen gradient projection (RGP) algorithm guaranteeing stationary convergence under general NLoS channels and dual-side MA.
- **Published Case 3B (Special Matrix Constraints of New Hardware)**: *Channel Estimation and Beamforming for Beyond Diagonal Reconfigurable Intelligent Surfaces* (IEEE TSP 2024, `TSP_200`, 14 pages, 42 equations, 3 theorems)
  - **Special Constraint**: BD-RIS breaks the restriction that conventional RIS scattering matrices must be diagonal, introducing inter-element interconnections that create non-diagonal unitary/symmetric scattering matrices, rendering classical diagonal-RIS channel estimation completely invalid.
  - **Core Closed Loop**: Derives least-squares (LS) estimation MSE → formulates joint pilot and scattering-matrix design under unique BD-RIS constraints → proposes an efficient joint pilot and BD-RIS design that **theoretically achieves the strict minimum MSE**, revealing the quantitative tradeoff that "more interconnections yield stronger performance at the expense of proportionally higher pilot overhead."
- **Published Case 3C (Clever Reformulation of Old Algorithms for New Hardware)**: *Flexible WMMSE Beamforming for MU-MIMO Movable Antenna Communications* (IEEE TSP 2025, `TSP_004`, 13 pages, 60 equations, 3 theorems, 3 algorithms) and *Near-Field Wideband Secure Communications: An Analog Beamfocusing Approach* (IEEE TSP 2024, `TSP_205`, 13 pages, 40 equations, 4 theorems, 5 algorithms)
  - **Masterstroke**: `TSP_004` further reformulates both WMMSE precoding and combining subproblems into a **unified regularized least-squares (RLS) problem**, introduces a virtual channel dictionary to cast continuous antenna-position selection as a **sparse recovery problem**, and solves them jointly and rapidly via a tailored RLS-SOMP + matrix inversion lemma; `TSP_205` seizes upon the previously untouched physical intersection of **near-field spherical wavefronts × wideband beam-split**, using true-time delayers (TTDs) for analog beamfocusing to crack wideband physical-layer security.

---

### Paradigm 4: Relaxing Restrictive Classical Conditions & Tightening Convergence / Communication Rate Bounds (Relaxing Assumptions & Tightening Rates)
> **Core Idea**: Aimed at optimization theory, distributed/federated learning, stochastic gradients, and control. Reviewers read hundreds of optimization papers a day; **the only two criteria that move them are: either you relax highly unrealistic mathematical assumptions made by prior work (dropping convexity, doubly-stochastic topologies, huge batch sizes, or allowing unbalanced time-varying networks and non-uniform quantization), or you prove strictly tighter convergence rate bounds under more general conditions!**

- **Published Case 4A (Breaking Two Theoretical Shackles)**: *Diffusion Stochastic Optimization for Min-Max Problems* (IEEE TSP 2024, `TSP_010`)
  - **Prior Theoretical Pain Points**: Existing stochastic optimistic gradient methods for nonconvex-PL min-max problems either require an unrealistic **huge batch size**, or, when extended to distributed settings, forcibly require network combination matrices to be **doubly-stochastic**.
  - **Dual Theoretical Breakthrough**: (1) Proposes a new stochastic optimistic gradient variant under the nonconvex-PL setting that **completely eliminates the large batch-size requirement**, proves an $O(1/T^{1/2})$ convergence rate, and theoretically diagnoses why conventional methods fail to achieve better bounds; (2) extends it to a fully distributed diffusion framework requiring **only left-stochastic matrices** and completes the full convergence analysis.
- **Published Case 4B (Dropping Convexity + Adaptive Non-Uniform Quantization for Communication Efficiency)**: *Communication-Efficient Design for Quantized Decentralized Federated Learning* (IEEE TSP 2024, `TSP_203`, 22 pages, 99 equations, 12 theorems, 3 algorithms)
  - **Real Bottleneck**: Decentralized federated learning (DFL) relies solely on one-hop neighbor communication, requiring many rounds and huge communication overhead, while conventional uniform quantization severely distorts non-uniformly distributed gradients.
  - **Win-Win in Theory & Algorithm**: Incorporates Lloyd–Max optimal non-uniform quantization into DFL (LM-DFL), **establishing rigorous convergence guarantees without assuming convex loss functions** (12 theorems/lemmas!); further designs Doubly-Adaptive DFL with dynamically increasing quantization levels and adaptive non-uniform bounds to sharply reduce total communicated bits.
- **Published Case 4C (Linear Convergence Preserved Under Time-Varying Unbalanced Networks + Differential Privacy)**: *Differentially Private Distributed Optimization Over Time-Varying Unbalanced Networks With Linear Convergence Rates* (IEEE TSP 2025, `TSP_009`)
  - **Hardcore Highlight**: Under the harsh simultaneous presence of **time-varying directed unbalanced topologies + differential privacy noise injection**, still constructs an algorithm and rigorously proves a **linear convergence rate**, devoting Table I specifically to comparing theoretical breakthroughs across the entire literature on topology assumptions, privacy, and convergence rates!

---

### Paradigm 5: Foundational Extension of Graph Signal / Multi-Target / Classical Mathematical Operators (Foundational Theory Extension)
> **Core Idea**: Rigorously extend mature time-domain / Euclidean signal processing cornerstones (blind source separation, short-time Fourier time-frequency analysis, state-space filtering) to **non-Euclidean complex structures (undirected graphs, directed graphs, random finite sets RFS)**, proving **uniqueness, invertibility, closed-form error formulas, or exact recursive filtering equations**.

- **Published Case 5A (Uniqueness & Closed-Form Error for Single-Mixture Blind Source Separation)**: *A New Approach for Graph Signal Separation Based on Smoothness* (IEEE TSP 2024, `TSP_007`, 10 pages, 39 equations, 7 theorems, 1 algorithm)
  - **Counter-Intuitive Appeal**: Classical blind source separation (BSS) requires at least 2 observed mixtures to separate 2 sources; yet if 2 source signals are smooth on their respective known underlying graphs, can they be separated from just a **single summed mixture signal**?
  - **Core Elevation**: Prior methods only required each signal to be smooth on its own graph; the authors astutely recognize that it should **simultaneously be required to be "as non-smooth as possible" on the graphs of the other signals**! They provide both noiseless and noisy separation algorithms, rigorously prove via 7 theorems the **uniqueness of the noiseless separation solution for $K=2$ (up to an indeterminacy of the signal averages)**, and derive **closed-form exact estimation error formulas** for complement graphs (directly proving superiority over prior methods via theoretical error!).
- **Published Case 5B (Operator Construction for Vertex-Frequency Analysis on Directed Graphs)**: *Vertex-Frequency Analysis on Directed Graphs* (IEEE TSP 2025, `TSP_018`)
  - **Entry Point**: Classical graph short-time Fourier transforms are largely confined to undirected graphs with symmetric Laplacians, whereas eigendecomposition and energy localization on directed graphs are notoriously tricky. The authors rigorously propose windowed and localized directed graph Fourier transforms (WDGFT and LDGFT), providing **inverse-transform reconstruction conditions and low-complexity polynomial approximations**.
- **Published Case 5C (State-Space Trajectory Identity Theory for Multi-Object Systems)**: *An Overview of Multi-Object Estimation via Labeled Random Finite Set* (IEEE TSP 2024, `TSP_204`, 32 pages, 99 equations, 4 theorems)
  - **Essential Insight**: In single-object state-space models (SSMs), a time series of states naturally forms a trajectory; in multi-object systems with randomly appearing/disappearing targets, a time series of unlabeled state sets **cannot represent track crossings and breaks**. By unifying identity, spawning lineage, and set uncertainty via labeled random finite sets (LRFS), classical Kalman filtering is elevated into a rigorous multi-object trajectory filtering theory.

---

### Paradigm 6: Counter-Intuitive Large-Scale Scaling Laws & Forensic System Diagnosis (Counter-Intuitive Scaling Law & Theoretical Diagnosis)
> **Core Idea**: When a system scales up to the "massive / large-scale" regime, engineering intuition often crashes completely. Using rigorous signal processing mathematics to **uncover a counter-intuitive global law** can cleanly land a paper in IEEE TSP—even with moderate equation counts and without flashy experiments!

- **Published Case 6A (Master-Level Counter-Intuitive Theorem!)**: *Massive Synchrony in Distributed Antenna Systems* (IEEE TSP 2024, `TSP_202`, 12 pages, 86 equations, 2 core theorems, 0 algorithms, 0 tables!)
  - **Problem Background**: Distributed massive antenna arrays (Cell-Free MIMO / RadioWeaves) rely on over-the-air mutual measurements for reciprocity calibration (R-calibration), but how does calibration error evolve as network nodes scale massively?
  - **Dual Counter-Intuitive Discovery**: Using rigorous graph models and statistical estimation theory, the authors prove two jaw-dropping results: (i) under certain measurement topologies (e.g., line, ring, 2D grid), as network size grows, **phase-calibration estimation error actually diverges without bound**; (ii) **despite unbounded error, solving a single global calibration problem for the entire network and applying it to all users' beamforming remains globally optimal regardless of topology**—there is zero need to recompute local or user-specific calibration coefficients!
- **Published Case 6B (Turning Interference into an Ally via Statistical Properties)**: *Combating Interference for Over-the-Air Federated Learning: A Statistical Approach via RIS* (IEEE TSP 2025, `TSP_024`, 16 pages, 68 equations, 10 theorems)
  - **Physical / Statistical Insight**: Analog over-the-air federated learning (AirFL) is highly vulnerable to malicious and non-malicious interference. Instead of costly instantaneous interference cancellation, the authors propose the new statistical concepts of **phase-manipulated favorable propagation and channel hardening**, tuning RIS phase shifts to achieve statistically unbiased gradient estimation and interference variance suppression, fully characterizing statistical convergence via 10 theorems.

---

### Paradigm 7: Deep Marriage of Physical/Statistical Models and Machine Learning (Principled Physics/Model-Informed Learning)
> **Core Idea**: IEEE TSP **warmly welcomes machine learning and deep learning papers**, provided your model **"makes mathematical sense"**—using deep networks to tackle nonlinearities / unknown dynamics / hyperparameters that pure analytical models cannot handle, while **retaining the rigorous mathematical backbone of signal processing (closed-form posteriors, algorithm unrolling, distributionally robust duality, variance-bounded theory)**.

- **Published Case 7A (Trinity of Distributionally Robust Optimization ↔ Graph Regularization ↔ Algorithm Unrolling)**: *Wasserstein Distributionally Robust Graph Learning via Algorithm Unrolling* (IEEE TSP 2025, `TSP_019`)
  - **Ingenious Framing**: Reformulates smooth graph learning from a Wasserstein distributionally robust optimization (DRO) perspective, **theoretically transforming the intractable DRO problem into an equivalent tractable regularized problem**, uncovering the interpretable bridge *"uncertainty-set radius = regularization weight,"* and **theoretically proving that this regularizer strictly bounds out-of-sample (OOS) risk and curbs overfitting**; subsequently proposes an ADMM solver and **unrolls it into a learnable deep architecture**, marrying theoretical interpretability with data-driven efficiency!
- **Published Case 7B (RNN Learns Priors + Rigorously Derived Closed-Form Bayesian Posterior)**: *DANSE: Data-Driven Non-Linear State Estimation of Model-Free Process in Unsupervised Learning Setup* (IEEE TSP 2024, `TSP_201`, 14 pages, 23 equations, 13 figures)
  - **Hardcore Pain Point**: Classical Kalman / extended / unscented filters (KF/EKF/UKF) require exact known state-transition equations, whereas supervised learning filters require true latent state trajectories during training (in reality, often only noisy measurements are observable!).
  - **Elegant Breakthrough**: Uses an RNN solely on historical noisy observations to learn parameters of the latent state's prior distribution, then **combines this with the current linear observation equation to rigorously derive closed-form Bayesian posterior distributions for state estimation and prediction**—requiring **neither a process dynamics model nor true state labels (purely unsupervised learning)**, rivaling or surpassing model-aware classical filters on Lorenz and Chen chaotic attractors!
- **Published Case 7C (Diagnosing Why Old RL Fails + Proving Bounded Variance)**: *QuantFactor REINFORCE: Mining Steady Formulaic Alpha Factors With Variance-Bounded REINFORCE* (IEEE TSP 2025, `TSP_026`, 16 pages, 22 equations, 4 theorems, 1 algorithm)
  - **Exemplar of a TSP-Style AI Paper**: Instead of merely claiming "swapping in another RL algorithm boosts returns," the authors first dissect the inherent flaws of prior PPO for formulaic alpha mining from MDP theory, recognize that state transitions in this environment follow a **Dirac deterministic distribution** (near-zero environmental stochasticity), strip out the redundant Critic network, switch to unbiased REINFORCE with a greedy baseline, and **rigorously prove via 4 theorems that the policy-gradient variance is bounded!**

---

## 4. Practical Workshop for Complete Beginners: 5 Steps to Forge a "Vague Idea" into a Top-Tier IEEE TSP Scientific Problem

If you currently only have a rough direction (e.g., "I want to do RIS/ISAC estimation," "I want to do graph signal recovery," or "I want to use deep unrolling for optimization"), follow these **5 workshop steps** strictly to lock down your logic before writing a single paragraph of main text:

### Step 1: Write Down Your "One-Page Observation Model" First (Do Not Think About Networks or Algorithms Yet!)
Take a blank sheet of paper and write down only **3 mathematical objects**:
1. **Observation equation**: $\mathbf{y} = \mathcal{A}(\mathbf{x}; \boldsymbol{\theta}) + \mathbf{n}$ (specify dimensions, noise statistical distribution, and physical hardware constraint set $\mathcal{C}$);
2. **Core unknowns**: Which parameters $\boldsymbol{\theta}$ are we estimating / which signal $\mathbf{x}$ are we recovering / which variables $\mathbf{W}$ are we optimizing?
3. **Key non-idealities**: Compared to the textbook standard model, which 1–2 real physical/statistical difficulties neglected by prior work does this paper retain? (e.g., random signaling, near-field spherical waves, non-diagonal constraints, directed graphs, left-stochastic unbalanced networks, unknown dynamics).

### Step 2: Ask Yourself 3 "TSP Soul-Searching Questions" to Force Out Theoretical Anchors!
- **Question 1 (Limit / Benchmark)**: For the model in Step 1, **what is the best theoretical performance limit?** (Can we compute the Fisher information matrix and CRB? Can we prove optimal solutions always lie in a low-dimensional subspace? Can we prove uniqueness/identifiability conditions? Can we establish theoretical error lower bounds or convergence-rate benchmarks?)
- **Question 2 (Cause of Death of Old Methods)**: If you apply the 2 strongest classical algorithms in this field directly to this model, **at which exact mathematical step do they collapse?** (Matrix becomes singular? Nonconvexity traps in poor local minima? Complexity blows up as $O(M^3)$? Lack of synchronization makes error diverge with node count? Ignoring randomness makes variance explode?)
- **Question 3 (Structural Shortcut)**: Can I exploit the **special mathematical structure** of this model (e.g., low rank, smoothness, fourth moment, duality, spherical geometry, sparse dictionary, Dirac transitions) to design an algorithm that both **rigorously proves convergence/optimality** and slashes complexity by an order of magnitude?

### Step 3: Fill Out the TSP-Exclusive "Problem–Theorem–Algorithm–Simulation" 4D Locking Table (Anti-Logic-Gap Tool!)

In IEEE TSP, **every theorem, every algorithmic step, and every simulation curve in the manuscript must serve the scientific problem posed at the outset—never leave "orphan theorems" or "unmotivated simulations."** Before drafting, complete this 4D locking table:

| Scientific Pain Point / Mathematical Difficulty (Sec. I–II) | Theoretical Support: Theorem / Lemma / Bound (Sec. III) | Algorithmic Realization (Sec. III–IV) | Simulation / Experimental Proof (Sec. V) |
| :--- | :--- | :--- | :--- |
| **Difficulty 1**: [e.g., Near-field spherical-wave multi-target localization lacks a performance benchmark; unknown how aperture and range govern accuracy] | **Theorem 1 & Prop. 1**: [Derive general multi-target FIM/CRB; closed-form matrix-free single-target CRB and asymptotic scaling laws in range and aperture] | **Estimator 1 & 2**: [Propose 3D approximate ML and low-complexity decoupled estimator] | **Fig. 2–4**: [RMSE vs. SNR / range / antenna count hugs theoretical CRB at moderate-to-high SNR, with slopes matching scaling laws] |
| **Difficulty 2**: [e.g., Massive array joint optimization has dimension $M$, $O(M^3)$ complexity prevents distributed deployment] | **Theorem 2–3**: [Prove any positive stationary point satisfies an LDS structure, compressing variable dimension from $M$ to $K$] | **Algorithm 1 & 2**: [LDS-based centralized and low-interaction distributed algorithms + Theorem 4 stationary convergence + $O(MK^2)$ complexity] | **Fig. 5–7 & Table I**: [Convergence iteration curves + performance coincides with full-dimensional WMMSE + runtime and fronthaul traffic drop sharply] |
| **Difficulty 3**: [e.g., ...] | **Lemma / Theorem K**: [...] | **Algorithm K**: [...] | **Fig. K**: [...] |

### Step 4: Verify the Three "Theory–Algorithm–Simulation" Consistencies
1. **Assumption Consistency**: Are all `Assumption 1–3` invoked in the Theorems (e.g., Lipschitz smoothness, bounded variance, element spacing $\ge \lambda/2$, graph connectivity) honestly satisfied in simulations—or explicitly stress-tested under assumption violations?
2. **Benchmark Consistency**: If the paper centers on parameter estimation, do your simulation plots overlay the **CRB / theoretical lower bound you derived** as a dashed baseline? If the paper centers on optimization, do you plot **objective value / gradient norm vs. iteration count** to verify alignment with the theoretical convergence order (e.g., $O(1/\sqrt{T})$ or linear slope)?
3. **Gain Quantification Consistency**: If you claim "low complexity / low communication overhead," do you provide both a theoretical Big-$O(\cdot)$ comparison table **and** actual CPU runtime (seconds/milliseconds) or transmitted bits plots?

### Step 5: Final Acceptance Check via the "30-Second TSP Reviewer Elevator Test"
Try filling in the 4 sentences below. If you can deliver them seamlessly without a single hollow adjective, your TSP topic is rock-solid:
1. **Model & Significance**: `We study [core estimation/optimization/learning problem] under [exact physical/statistical signal model], which is a fundamental bottleneck in [6G ISAC / massive MIMO / graph learning / distributed intelligence].`
2. **Mathematical Root Gap**: `Existing methods rely on [specific idealized assumption or high-dimensional structure], which inevitably causes [quantifiable mismatch / error divergence / O(N^3) complexity explosion] in the presence of [realistic physical/statistical non-ideality].`
3. **Core Mathematical Insight**: `By analyzing the problem's [Fisher information matrix / stationary-point structure / fourth-moment / distributionally robust dual / graph spectral properties], we theoretically prove [a crisp theorem conclusion or fundamental performance bound].`
4. **Provable Closed-Loop Solution**: `Exploiting this mathematical structure, we design [Algorithm Name], rigorously prove its [convergence / optimality / low complexity O(·)], and verify via Monte Carlo simulations that it approaches [CRB / global optimum] while remaining robust on [real-world/measured data].`

---

> **Next Step**: Once the scientific problem and mathematical closed loop are firmly established, the next step is translating them cleanly into the four front-matter elements reviewers inspect in the first 5 minutes—Title, Abstract, Index Terms, and **the IEEE TSP Long Introduction (91% merging Related Work) with its Notation paragraph**. Continue to [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md).
