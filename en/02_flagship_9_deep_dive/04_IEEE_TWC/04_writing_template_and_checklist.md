# Verbatim-Level Writing Template and Pre-Submission Revision Checklist for IEEE TWC

> **How to Use This Manual**:
> - **Drafting from Scratch**: Follow the `[bracketed]` functional prompts sentence by sentence from top to bottom to assemble a complete English Regular Paper draft (approx. 13–15 pages, 40–65 equations) that aligns cleanly with *IEEE Transactions on Wireless Communications* (IEEE TWC) structure and prose norms.
> - **Targeted Revision of an Existing Draft**: Audit your manuscript section by section against the logical missions in each template and the **30-Item IEEE TWC Pre-Submission Red-Line Checklist** at the end.
> - **Subgenre Tagging**: `[Optimization Camp]` applies to joint optimization of beamforming / RIS / SIM / MA / UAV / resource allocation; `[Theory/Estimation Camp]` applies to performance analysis / stochastic geometry / tensor or CS channel estimation / near-field physics; `[AI/Wireless Camp]` applies to DRL / diffusion models / federated fine-tuning / semantic communications.

---

## 1. Title (Template | Strictly 8–13 Words, Median 10 Words)

- **Template 1 (Top TWC Default, 46.8%)**:
  > `[Core Architecture/Method] for [Specific 6G/Wireless System] (Under/in the Face of [Key Physical/Hardware Constraint])`
  > *Published Exemplar*: `Stacked Intelligent Metasurfaces for Multiuser Downlink Beamforming in the Wave Domain`
  > *Published Exemplar*: `Hybrid Delay-Phase Precoding in Wideband UM-MIMO Systems Under True Time Delay and Phase Shifter Hardware Limitations`
- **Template 2 (Two-Part Colon Structure, 26.4%)**:
  > `[Wireless System / Physical Scenario]: [Joint Optimization Variables / Dual Objectives / Unified Methodology]`
  > *Published Exemplar*: `Tri-Hybrid Beamforming for Radiation-Center Reconfigurable Antenna Array: Spectral Efficiency and Energy Efficiency`
  > *Published Exemplar*: `Multiuser Communications With Movable-Antenna Base Station: Joint Antenna Positioning, Receive Combining, and Power Control`
- **Template 3 (Compound Noun Phrase, 10.9%)**:
  > `[Enabling Technology]-Enabled/Aided [Wireless System or Task]`
  > *Published Exemplar*: `Movable Antenna Enabled Integrated Sensing and Communication`
- **Template 4 (AI/Concept Acronym + Colon, 8.2% — Only for New Architectures or Concepts)**:
  > `[Acronym/Concept]: [Core Mechanism] for [Specific Wireless Task]`
  > *Published Exemplar*: `LinFormer: A Linear-Based Lightweight Transformer Architecture for Time-Aware MIMO Channel Prediction`

---

## 2. Abstract (Sentence-by-Sentence Fill-in-the-Blank Template | Strictly 190–245 Words, 8–10 Sentences, Single Paragraph, No Citations or Numbered Equations)

```text
[S1 Domain background & technical value (~20–25 words)]
[Emerging 6G Technology, e.g., Integrated sensing and communication (ISAC) / Movable antenna (MA) / Stacked intelligent metasurface (SIM)] has emerged as a promising technology for [next-generation wireless networks] by [core physical advantage, e.g., sharing spectrum and hardware / reconfiguring the wireless channel in continuous space].

[S2 Limitations of existing paradigms & core physical/hardware pain point (~25–30 words)]
However, existing [fixed-position antenna / single-layer RIS / narrowband hybrid precoding / full-CSI] schemes suffer from [Root Cause 1, e.g., severe near-field beam split / prohibitive RF power consumption / excessive pilot overhead] when [practical physical or hardware condition].

[S3 Proposed system framework & research objective (~20–25 words; corpus #1 opener "In this paper, we...")]
To address this issue, in this paper, we investigate a [Proposed System Architecture] where [brief description of BS/RIS/MA/UAV/UE setup] to enhance [communication and sensing / spectral and energy efficiency / physical-layer security] performance.

[S4 Formal physical modeling & core optimization problem (P1) (~30–35 words; core sentence of a TWC abstract!)]
Specifically, we first model the [channel / signal / field-response / stochastic geometry] relationship and formulate an optimization problem to maximize/minimize [Core Objective, e.g., the achievable sum-rate / energy efficiency / Cramér-Rao bound] by jointly optimizing [Variable 1], [Variable 2], and [Variable 3], subject to [Constraints, e.g., the transmit power budget, minimum QoS/sensing requirements, and hardware/position constraints].

[S5 Diagnose non-convexity/coupling & state overall solver framework (~20–25 words)]
Since the formulated problem is highly non-convex with tightly coupled variables, we propose an efficient [alternating optimization (AO) / two-layer penalty-based / Lyapunov online] algorithm to obtain a high-quality suboptimal solution.

[S6 Key subproblem techniques & closed-form/convex updates (~25–30 words)]
In particular, by leveraging [fractional programming (FP) / majorization-minimization (MM) / successive convex approximation (SCA) / Lagrange duality], we decompose the original problem into tractable subproblems, where [Variable 1] is updated via a closed-form expression derived from [KKT conditions / Rayleigh quotient] and [Variable 2] is optimized via [PGA / BCD / convex programming].

[S7 Theoretical analysis / low-complexity variant / robust extension (~20–25 words)]
Furthermore, we rigorously analyze the [convergence behavior, computational complexity, and uniqueness/asymptotic bound] of the proposed algorithm [and extend our design to the imperfect CSI / discrete phase-shift / low-complexity case].

[S8 Monte Carlo simulation validation & key advantages (~25–30 words; corpus #1 closing opener!)]
Simulation results validate our theoretical analysis and demonstrate that the proposed scheme significantly outperforms existing benchmark schemes in terms of [Key Metric 1] and [Key Metric 2], while [reducing hardware/computational complexity or approaching the upper bound].
(Optional final sentence for open-source code: The simulation code is available at https://github.com/[user]/[repo].)
```

---

## 3. Index Terms (Template | 4–5 Terms, Strictly Ordered Alphabetically A–Z!)

```text
Index Terms—[1st alphabetically, e.g., Beamforming], [2nd, e.g., fractional programming], [3rd, e.g., integrated sensing and communication (ISAC)], [4th, e.g., movable antenna (MA)], [5th, e.g., non-convex optimization].
```
> **Formatting Check**: Capitalize only the first word (plus proper nouns and all-caps acronyms such as `6G`, `MIMO`, `ISAC`, `RIS`, `UAV`, `LEO`); separate with commas; end with a period `.`.

---

## 4. Section I. INTRODUCTION (Paragraph-by-Paragraph Template | Target 1,400–1,800 Words, Embedding Related Work!)

> **TWC Golden Rule Reminder**: 92.2% of IEEE TWC papers **do NOT include a standalone `II. RELATED WORK`**, instead weaving the literature review directly into Paragraphs 2–3 of `I. INTRODUCTION` (optionally paired with a `TABLE I` comparison matrix), and opening Section II straight with `II. SYSTEM MODEL AND PROBLEM FORMULATION`!

### Paragraph 1: 6G Macro Context & Rise of Core Technology (180–250 words)
```text
Sixth-generation (6G) wireless networks are envisioned to support emerging bandwidth-hungry and latency-critical applications, such as autonomous driving, low-altitude economy (LAE), digital twins, and ubiquitous space-air-ground connectivity [1]–[3]. To meet these stringent requirements, [Core Enabling Technology, e.g., integrated sensing and communication (ISAC) / extremely large antenna arrays (ELAAs) / reconfigurable intelligent surfaces (RISs)] has garnered widespread attention from both academia and industry [4]–[6]. By [key physical principle, e.g., integrating radar sensing and communication on shared hardware and spectrum / dynamically reconfiguring the electromagnetic propagation environment], [Technology] offers unprecedented potential to improve spectral efficiency (SE), energy efficiency (EE), and sensing accuracy [7]–[9].
```

### Paragraphs 2–3: Grouped Literature Review (Replaces Standalone Related Work! 450–650 words; optional `A. Prior Work` subsection)
```text
[Paragraph 2: Research Thread 1 — Prior work on system architecture / core task]
Substantial research efforts have been devoted to [Research Line 1, e.g., beamforming and resource allocation in RIS/ISAC/MA systems] [10]–[18]. Specifically, the authors in [10], [11] investigated [classic setup] and proposed [method 1] to maximize [metric 1]. Extending this line of work, [12]–[14] explored [multiuser / wideband / secure scenarios] by jointly designing [variables] via [SCA / SDR / WMMSE]. Meanwhile, [15]–[18] analyzed the fundamental performance limits in terms of [ergodic rate / CRB / DoF] under [assumptions].

[Paragraph 3: Research Thread 2 — Prior work on physical mechanisms / emerging enablers]
On the other hand, to further unlock spatial degrees of freedom (DoFs) / reduce hardware cost, [Research Line 2, e.g., movable antennas (MAs) / stacked intelligent metasurfaces (SIMs) / true time delayers (TTDs) / generative AI priors] has recently been introduced into wireless systems [19]–[26]. For instance, [19], [20] established the [field-response / wave-domain / piecewise-far-field] channel model and demonstrated substantial gains over conventional [FPA / single-layer RIS / narrowband HBF] architectures. Moreover, recent studies in [21]–[26] investigated [specific variants, e.g., channel estimation, discrete phase shifts, or DRL-based control].
```

### Paragraph 4: Pain-Point Eruption & Physical/Math Gap Diagnosis (250–350 words + Strongly Recommended `TABLE I` Comparison Matrix!)
```text
Despite these pioneering advances, several critical challenges remain unresolved for practical deployment in [Target Scenario], as contrasted in Table I:
1) [Physical/Hardware Assumption Breakdown — Pain Point 1]: Most existing studies [10]–[16] assume [idealized assumption, e.g., far-field planar wavefronts / infinite-resolution phase shifters / perfect instantaneous CSI of all interfering links / fixed antenna positions]. However, in practical [THz wideband / dense LEO / multi-path ISAC] systems, [exact physical phenomenon] inevitably causes [severe beamforming gain loss / prohibitive pilot overhead / eavesdropping leakage].
2) [Coupled Optimization / Algorithmic Complexity — Pain Point 2]: Even when [Mechanism X] is introduced [19]–[22], jointly optimizing [Variable A] and [Variable B] under [non-convex hardware/QoS/distance constraints] leads to a tightly coupled non-convex (or non-smooth) optimization problem. Conventional solvers such as [SDR / exhaustive search / direct gradient ascent / black-box DRL] either incur prohibitive computational complexity that scales poorly with array size or get trapped in poor local optima / violate hard physical constraints.
```

> **Optional `TABLE I` Skeleton (placed near Paragraph 4 to showcase marginal novelty in 3 seconds!)**
> **TABLE I**: CONTRASTING THE NOVELTY OF THIS PAPER TO EXISTING LITERATURE.
> | Literature | [Core Architecture / Scenario] | [Key Constraint 1, e.g., Wideband / Near-Field] | [Key Constraint 2, e.g., Finite Precision / Imperfect CSI] | [Low-Complexity Closed-Form / Convergence Proof] | [Multi-Objective Trade-Off, e.g., ISAC / PLS / EE] |
> | :--- | :---: | :---: | :---: | :---: | :---: |
> | [10], [11] | ✓ | ✗ | ✗ | ✓ | ✗ |
> | [19], [20] | ✓ | ✓ | ✗ | ✗ | ✗ |
> | [23], [24] | ✓ | ✗ | ✓ | ✗ | ✓ |
> | **This Paper** | **✓** | **✓** | **✓** | **✓** | **✓** |

### Paragraphs 5–6: Proposed Overview + Explicit Main Contributions List (350–450 words; Strictly 3–4 Bullets!)
```text
Motivated by the above observations, in this paper, we investigate [Proposed Architecture and Core Problem] to fundamentally resolve [Core Bottleneck]. The main contributions of this paper are summarized as follows:
1) [Short Lead-In for System Architecture & Physical Modeling]: We establish a [physics-compliant / hardware-aware] [System Name] model that explicitly accounts for [Key Physical Phenomenon & Constraints], and formulate a joint [Variables] optimization problem to maximize/minimize [Objective] subject to [Key Constraints].
2) [Short Lead-In for Core Algorithm & Closed-Form/Decoupling Breakthrough]: To solve the resulting highly coupled non-convex problem, we propose a [Algorithm Name] based on [AO / FP / PDD / MM / Lyapunov]. In particular, we derive [closed-form KKT / semi-closed-form / low-complexity] updates for [Key Variables] and design [Targeted Mechanism] to escape poor local optima.
3) [Short Lead-In for Theoretical Guarantees / Complexity / Robustness Extensions]: We rigorously prove the [monotonic convergence / uniqueness condition / upper bound / Δ-optimality] of the proposed framework and analyze its computational complexity in closed-form $\mathcal{O}(\cdot)$, [further extending the design to imperfect CSI / discrete hardware resolution].
4) [Short Lead-In for Simulation Verification & Engineering Insights]: Extensive Monte Carlo simulation results verify our theoretical derivations and demonstrate that our proposed scheme achieves [superior performance over SOTA benchmarks] while unveiling key engineering insights, such as [Concrete Insight, e.g., 4 MAs outperforming 8 FPAs / optimal metasurface layer depth].
```

### Paragraph 7: Paper Organization (45.9% usage) + Notations (Strongly Recommended!)
```text
The remainder of this paper is organized as follows. Section II presents the system model, channel characterization, and problem formulation. Section III develops the proposed [optimization / estimation / learning] algorithm along with convergence and complexity analyses. Section IV provides numerical results and performance discussions, and Section V concludes this paper.

Notations: Scalars, vectors, and matrices are denoted by italic, boldface lowercase, and boldface uppercase letters, respectively. $(\cdot)^T$, $(\cdot)^*$, $(\cdot)^H$, and $(\cdot)^{-1}$ denote the transpose, conjugate, conjugate transpose, and inverse, respectively. $\mathbb{C}^{M \times N}$ denotes the space of $M \times N$ complex matrices. $|\cdot|$, $\|\cdot\|_2$, $\|\cdot\|_F$, and $\mathrm{Tr}(\cdot)$ denote the absolute value, Euclidean norm, Frobenius norm, and matrix trace, respectively. $\mathrm{diag}(\mathbf{a})$ represents a diagonal matrix with $\mathbf{a}$ on its diagonal, $\mathcal{CN}(\boldsymbol{\mu}, \boldsymbol{\Sigma})$ denotes the circularly symmetric complex Gaussian distribution, and $\mathbb{E}[\cdot]$ denotes expectation.
```

---

## 5. Section II. SYSTEM MODEL AND PROBLEM FORMULATION (Section II Template)

```text
II. SYSTEM MODEL AND PROBLEM FORMULATION

A. System Architecture
As illustrated in Fig. 1, we consider a [downlink/uplink] [System Name] consisting of a BS equipped with $M$ [antennas / MAs / an $L$-layer SIM], [optional RIS with $N$ reflecting elements], $K$ single-antenna communication users indexed by $\mathcal{K} = \{1, \dots, K\}$, and [optional $Q$ sensing targets / an eavesdropper]. [Specify hardware interconnect topology and physical coordinate system, matching Fig. 1 notation 100% identically!]

B. Channel Model
Let $\mathbf{h}_k \in \mathbb{C}^{M \times 1}$ denote the channel vector from the BS to user $k \in \mathcal{K}$, which is modeled as [specify large-scale path loss $\beta_k$ + small-scale multipath/field-response/near-field spherical-wave/wideband subcarrier model, with Eqs. (1)–(4)].
[If sensing echoes or eavesdropper channels exist] Similarly, the target response matrix $\mathbf{G}_t \in \mathbb{C}^{M \times M}$ is expressed as $\mathbf{G}_t = \alpha_t \mathbf{a}(\theta_t)\mathbf{a}^H(\theta_t)$ [Eq. (5)], where $\alpha_t$ is the complex reflection coefficient and $\mathbf{a}(\theta_t)$ is the steering vector.
[If imperfect CSI / hardware quantization is modeled] In practice, due to [estimation error / finite hardware resolution], the imperfect CSI is modeled as $\mathbf{h}_k = \hat{\mathbf{h}}_k + \Delta\mathbf{h}_k$ with $\|\Delta\mathbf{h}_k\|_2 \le \varepsilon_k$ (or $\Delta\mathbf{h}_k \sim \mathcal{CN}(\mathbf{0}, \sigma_e^2 \mathbf{I})$) [Eq. (6)].

C. Signal Model and Performance Metrics
The transmitted baseband signal from the BS is given by $\mathbf{x} = \sum_{k=1}^{K} \mathbf{w}_k s_k$ (+ $\mathbf{s}_0$) [Eq. (7)], where $\mathbf{w}_k \in \mathbb{C}^{M \times 1}$ is the beamforming vector for user $k$ and $s_k \sim \mathcal{CN}(0,1)$ is the data symbol. The received signal at user $k$ is:
    $y_k = \mathbf{h}_k^H \mathbf{w}_k s_k + \sum_{j \neq k} \mathbf{h}_k^H \mathbf{w}_j s_j + n_k$,   (Eq. 8)
where $n_k \sim \mathcal{CN}(0, \sigma_k^2)$ is the additive white Gaussian noise (AWGN). Accordingly, the SINR and achievable rate of user $k$ are formulated as:
    $\gamma_k = \frac{|\mathbf{h}_k^H \mathbf{w}_k|^2}{\sum_{j \neq k} |\mathbf{h}_k^H \mathbf{w}_j|^2 + \sigma_k^2}$,   $R_k = \log_2(1 + \gamma_k)$.   (Eq. 9–10)
[If sensing/secrecy/energy-efficiency metrics apply, write Sensing SNR / CRB / Mutual Information / EE expressions next, Eq. (11).]

D. Problem Formulation
In this paper, we aim to maximize [the weighted sum-rate / EE / max-min rate] by jointly optimizing [beamforming $\mathbf{W}$, phase shifts $\boldsymbol{\Theta}$, and antenna positions $\mathbf{t}$]. The optimization problem is mathematically formulated as:
    (P1):  $\max_{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}} \quad \sum_{k=1}^{K} \omega_k R_k(\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t})$                                  (12a)
           $\text{s.t.} \quad \sum_{k=1}^{K} \|\mathbf{w}_k\|_2^2 \le P_{\max}$,                                        (12b)
                     $R_k(\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}) \ge R_k^{\min}, \quad \forall k \in \mathcal{K}$,     (12c)
                     $\text{CRB}(\theta_t) \le \Gamma_{\text{th}}$  (or $\text{SNR}_r \ge \Gamma_{\min}$),            (12d)
                     $|[\boldsymbol{\theta}]_n| = 1$ (or $[\boldsymbol{\theta}]_n \in \mathcal{F}$), $\forall n$,   (12e)
                     $\mathbf{t}_m \in \mathcal{C}, \quad \|\mathbf{t}_m - \mathbf{t}_j\|_2 \ge D_{\min}, \quad \forall m \neq j$. (12f)

[Mandatory Challenge Diagnosis transition paragraph right below (P1)!]
Problem (P1) is challenging to solve optimally due to three key obstacles: (i) the objective function (12a) involves non-convex logarithmic-fractional SINR terms with tightly coupled optimization variables $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}\}$; (ii) the [unit-modulus / discrete phase-shift / minimum inter-antenna distance] constraints (12e)–(12f) define non-convex feasible sets; and (iii) the [channel vector $\mathbf{h}_k(\mathbf{t})$] depends on $\mathbf{t}$ through highly nonlinear exponential phase functions. In the next section, we develop an efficient algorithm to tackle (P1).
```

---

## 6. Section III. PROPOSED ALGORITHM / THEORETICAL ANALYSIS (Section III Template)

```text
III. PROPOSED [ALGORITHM NAME] FOR SOLVING (P1)

A. Problem Reformulation via [Fractional Programming / Penalty Method / Lyapunov]
To decouple the fractional SINR terms in (12a), we invoke [Lagrangian dual transform and quadratic transform (FP)] by introducing auxiliary variables $\boldsymbol{\alpha}$ and $\boldsymbol{\beta}$.

[Proposition / Lemma Template (standard in 65.0% of TWC papers!)]
Proposition 1: Problem (P1) is equivalent to the reformulated problem (P2) over $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}, \boldsymbol{\alpha}, \boldsymbol{\beta}\}$, in the sense that they share the same globally optimal objective value and optimal solutions $\{\mathbf{W}^*, \boldsymbol{\Theta}^*, \mathbf{t}^*\}$.
Proof: Please refer to Appendix A. (If the proof is ≤8 lines, write it inline ending with $\blacksquare$.)

B. Alternating Subproblem Decomposition
We partition the variables into blocks and optimize each block iteratively while fixing the others:
1) Closed-Form Update of Auxiliary Variables / Beamforming $\mathbf{W}$:
   Given $\{\boldsymbol{\Theta}, \mathbf{t}\}$, the subproblem with respect to $\mathbf{W}$ is convex (or quadratic). By applying the first-order optimality (KKT) conditions, the optimal $\mathbf{w}_k^*$ admits the closed-form solution:
       $\mathbf{w}_k^* = (\mu^* \mathbf{I} + \mathbf{A})^{-1} \mathbf{b}_k$,   (Eq. XX)
   where the Lagrange multiplier $\mu^* \ge 0$ is efficiently found via bisection search to satisfy (12b).
2) Optimization of [Phase Shifts $\boldsymbol{\Theta}$ / Antenna Positions $\mathbf{t}$] via [MM / SCA / PGA]:
   [Derive surrogate lower bound or first-order Taylor expansion, formulate convex subproblem (P2-b) or projected gradient step, and show how (12e)/(12f) remain strictly feasible.]

[Remark Template (distill physical or mathematical insight!)]
Remark 1: From Eq. (XX), it is observed that [reveal physical intuition, e.g., at low SNR beamforming approaches maximum-ratio transmission, or antenna movement automatically aligns constructive multipath interference].

C. Overall Algorithm Summary
[Insert standard Algorithm 1 pseudocode block]
----------------------------------------------------------------------
Algorithm 1: Proposed [AO/FP/MM-Based] Algorithm for Solving (P1)
----------------------------------------------------------------------
Input: Channel parameters, power budget $P_{\max}$, tolerance $\epsilon > 0$, max iterations $I_{\max}$.
1: Initialize feasible $\mathbf{W}^{(0)}, \boldsymbol{\Theta}^{(0)}, \mathbf{t}^{(0)}$ and iteration index $r = 0$.
2: repeat
3:   Update auxiliary variables $\boldsymbol{\alpha}^{(r+1)}, \boldsymbol{\beta}^{(r+1)}$ via Eqs. (XX)–(XX);
4:   Update $\mathbf{W}^{(r+1)}$ via closed-form Eq. (XX) with bisection for $\mu^*$;
5:   Update $\boldsymbol{\Theta}^{(r+1)}$ by solving subproblem (P2-b) via [MM / PGA];
6:   Update $\mathbf{t}^{(r+1)}$ via [SCA / SPGA];
7:   Set $r \leftarrow r + 1$;
8: until $|f^{(r)} - f^{(r-1)}| / |f^{(r-1)}| \le \epsilon$ or $r \ge I_{\max}$.
Output: Optimized solution $\{\mathbf{W}^*, \boldsymbol{\Theta}^*, \mathbf{t}^*\}$.
----------------------------------------------------------------------

D. Convergence and Computational Complexity Analysis (Mandatory in 83.6% of papers!)
1) Convergence Analysis: At each iteration $r$, every subproblem update ensures a non-decreasing objective value, i.e., $f(\mathbf{W}^{(r)}, \boldsymbol{\Theta}^{(r)}, \mathbf{t}^{(r)}) \le f(\mathbf{W}^{(r+1)}, \boldsymbol{\Theta}^{(r)}, \mathbf{t}^{(r)}) \le \dots \le f(\mathbf{W}^{(r+1)}, \boldsymbol{\Theta}^{(r+1)}, \mathbf{t}^{(r+1)})$. Moreover, since the feasible region defined by (12b)–(12f) is compact and $f$ is upper-bounded by the finite transmit power budget, Algorithm 1 is guaranteed to converge monotonically to a stationary point of (P1).
2) Computational Complexity: In each inner iteration, updating $\mathbf{W}$ requires matrix inversion with complexity $\mathcal{O}(I_{\text{bi}} K M^3)$, updating $\boldsymbol{\Theta}$ via [MM/PGA] requires $\mathcal{O}(I_{\text{in}} N^2)$, and updating $\mathbf{t}$ requires $\mathcal{O}(M^{3.5})$ (or $\mathcal{O}(I_t M^2 L_p)$). Therefore, the overall complexity of Algorithm 1 is $\mathcal{O}(I_{\text{out}}(I_{\text{bi}} K M^3 + I_{\text{in}} N^2 + \dots))$, which is significantly lower than [SDR-based benchmark $\mathcal{O}((N+1)^{4.5})$], as summarized in Table III.
```

---

## 7. Section IV. SIMULATION RESULTS (Simulations, Classic Table Skeletons, Captions, and Four-Step Curve Analysis)

### 1. Three Classic TWC Table Skeletons (Lean and Practical, Median 2 Tables!)

#### (1) Simulation Parameters Summary Skeleton (`TABLE II`)
> **TABLE II**  
> DEFAULT SIMULATION PARAMETERS

| Parameter | Symbol | Value | Parameter | Symbol | Value |
| :--- | :---: | :---: | :--- | :---: | :---: |
| Carrier frequency | $f_c$ | 28 GHz | Noise power | $\sigma_k^2$ | $-90$ dBm |
| System bandwidth | $B$ | 100 MHz | Path-loss at 1 m | $\beta_0$ | $-30$ dB |
| Number of BS antennas | $M$ | 16 | Path-loss exponent | $\alpha$ | 2.8 |
| Number of RIS/SIM elements | $N$ | 64 | Min inter-MA distance | $D_{\min}$ | $\lambda/2$ |
| Number of users | $K$ | 4 | Convergence tolerance | $\epsilon$ | $10^{-4}$ |
| Max transmit power | $P_{\max}$ | 30 dBm | Monte Carlo realizations | $N_{\text{MC}}$ | 500 |

#### (2) Computational Complexity and Runtime Comparison Skeleton (`TABLE III`)
> **TABLE III**  
> COMPUTATIONAL COMPLEXITY AND AVERAGE CPU RUNTIME COMPARISON ($M=16, N=64, K=4$)

| Algorithm / Scheme | Analytical Complexity Order | Average CPU Time (s) ↓ | Sum-Rate (bps/Hz) ↑ |
| :--- | :---: | :---: | :---: |
| Exhaustive / SDR Benchmark [xx] | $\mathcal{O}(I_{\text{out}}(N+1)^{4.5})$ | 48.62 | <u>18.95</u> |
| DGA-Based Benchmark [xx] | $\mathcal{O}(I_{\text{out}}(K M^3 + I_g M^2))$ | 0.94 | 15.82 |
| **Proposed High-Precision Scheme** | **$\mathcal{O}(I_{\text{out}}(K M^3 + I_{\text{in}} N^2))$** | **1.45** | **19.42** |
| **Proposed Low-Complexity Scheme** | **$\mathcal{O}(I_{\text{out}}(K M^2 + N^2))$** | **0.28** | **18.88** |

### 2. Standard Self-Contained TWC Caption Templates (Median 31.5 Words)
- **Fig. 1 (System Model)**:
  > `Fig. 1. Illustration of the considered [MA-aided RIS-ISAC / SIM-aided CF mMIMO] system, where a BS serves $K$ communication users while simultaneously sensing [a target] under [key physical constraint].`
- **Fig. 3 (Convergence Curve)**:
  > `Fig. 3. Convergence behavior of the proposed Algorithm 1 under different numbers of BS antennas $M \in \{8, 16, 32\}$ ($P_{\max} = 30\text{ dBm}, K = 4, N = 64$).`
- **Fig. 4 (Main Performance Curve)**:
  > `Fig. 4. Achievable sum-rate versus maximum transmit power $P_{\max}$ for different schemes ($M = 16, K = 4, N = 64$, averaged over 500 Monte Carlo realizations).`

### 3. Four-Step Hardcore Analysis Paragraph Template for Every Plot (Never Just Read Numbers!)
```text
[Step 1 Overall Trend] Fig. 4 illustrates the achievable [sum-rate / EE / NMSE] versus [maximum transmit power $P_{\max}$ / SNR / number of elements $N$] for all considered schemes. As expected, the [sum-rate] of all schemes increases monotonically with $P_{\max}$, while the proposed scheme consistently outperforms all conventional benchmarks across the entire evaluated regime.
[Step 2 Quantitative Coordinates & Positioning] Specifically, at $P_{\max} = 30\text{ dBm}$, the proposed scheme achieves [19.42 bps/Hz], delivering a gain of [+3.60 bps/Hz (+22.8%)] over the conventional [FPA / narrowband HBF / single-layer RIS] benchmark and reaching within [97.4%] of the ideal [full-digital / continuous-phase] upper bound.
[Step 3 Physical & Mathematical Root Cause] This significant improvement stems from two coupled factors: (i) [Physical Mechanism 1, e.g., repositioning MAs constructively aligns multipath components while suppressing inter-user interference]; and (ii) [Algorithmic Mechanism 2, e.g., the proposed SPGA/MM update escapes poor stationary points encountered by DGA].
[Step 4 Engineering Design Insight (Reviewer Favorite!)] Notably, an insightful observation is that [e.g., deploying 4 MAs with our proposed algorithm surpasses 8 conventional FPAs / increasing SIM layers beyond $L=4$ yields diminishing returns due to inter-layer propagation loss], providing a practical guideline for cost-effective 6G transceiver design.
```

---

## 8. Section V. CONCLUSION & APPENDIX (Templates | Target 150–230 Words, 6–9 Sentences)

```text
V. CONCLUSION
In this paper, we investigated a [System Architecture] for [Wireless Task] under [Practical Constraints]. First, we established a [physics-compliant channel/signal model] and formulated a joint [Variables] optimization problem to maximize/minimize [Objective]. To resolve the tight variable coupling and non-convexity, we developed an efficient [Algorithm Name] leveraging [FP / AO / MM / PDD / Lyapunov], where [key closed-form or low-complexity highlight], accompanied by rigorous convergence and $\mathcal{O}(\cdot)$ complexity analyses. Extensive numerical results confirmed our theoretical derivations and demonstrated that the proposed scheme achieves substantial performance gains over existing benchmarks while maintaining robustness against [imperfect CSI / discrete hardware quantization]. Moreover, our findings revealed that [1–2 deepest physical/system engineering insights]. In future work, we will extend this framework to [concrete next steps, e.g., multi-BS cooperative sensing / fast time-varying doubly-selective channels / real-world hardware prototyping].

APPENDIX A
PROOF OF PROPOSITION 1
[Provide a rigorous, gap-free mathematical derivation ending with $\blacksquare$.]
```

---

## 9. 30-Item IEEE TWC Pre-Submission Logic & Writing Red-Line Checklist (Verify Item by Item Before Submitting!)

### A. Scientific Problem, Physical Fidelity, and Logical Closure (1–8)
- [ ] **1. Zero "Buzzword Stacking"**: Do combined technologies (e.g., RIS/MA/ISAC/UAV/LEO) expose and solve a **genuine new physical or mathematical bottleneck emerging from their coupling**?
- [ ] **2. Zero Physical Model Errors**: Are carrier frequency, wavelength $\lambda$, path loss, noise power $\sigma^2 = N_0 B$, near/far-field boundaries, energy conservation, and minimum spacing $D_{\min}$ 100% consistent with wireless physics?
- [ ] **3. No Fairy-Tale Castles**: Does the formulation confront at least 1–2 practical physical/hardware/overhead limits (finite-resolution PS/TTD, imperfect/statistical CSI, wideband beam split, mutual coupling, or low-complexity real-time execution)?
- [ ] **4. No Unjustified Black-Box AI (Mandatory for Camp C)**: If using DRL/Diffusion/DL, have you explained why classical optimization fails, designed constraint-enforcement mechanisms, and benchmarked fairly against classical optimization/estimation baselines and latency?
- [ ] **5. Four-Dimensional Logical Loop**: Do `Introduction pain points` ↔ `System Model & (P1) constraints` ↔ `Algorithm modules & propositions` ↔ `Simulation curves & engineering insights` map 1-to-1 with zero orphaned modules?
- [ ] **6. No Overclaiming**: Have you purged unsupported "first ever" and sloppy "optimal" claims (non-convex alternating solvers must strictly be called **`locally optimal / stationary / high-quality suboptimal solution`**, never globally optimal)?
- [ ] **7. Subgenre Alignment**: Does the manuscript match the exact theorem, pseudocode, and simulation conventions of the Optimization, Theory/Estimation, or Wireless AI camp?
- [ ] **8. Distilled Engineering Insights**: Do simulation discussions and Conclusion extract 2–3 concrete physical/engineering design rules for 6G systems rather than merely narrating rising/falling curves?

### B. Front Matter, Structure, and Prose Standards (9–16)
- [ ] **9. Disciplined, Precise Title**: 8–13 English words in proper Title Case, no `Study on / Research on`, no hollow adjectives, and no trailing period?
- [ ] **10. Abstract Within Hard Limits**: Single paragraph of **190–245 words (≤250 words hard cap!)**, 8–10 sentences, zero citation numbers `[1]`, zero numbered equations, and all acronyms spelled out on first mention?
- [ ] **11. Substance-Packed Middle of Abstract**: Do 3–5 sentences clearly detail the system model, optimization problem `(P1)` (objective + variables + constraints), and core solution mechanics?
- [ ] **12. Compliant Index Terms**: 4–5 terms covering system + task + physical constraint + algorithmic tool, ordered **alphabetically A–Z**, ending with a period?
- [ ] **13. TWC Merged-Introduction Rule**: Is the literature review woven seamlessly into `I. INTRODUCTION` (target 1,400–1,800 words, optionally with a `TABLE I` matrix), with Section II opening straight into `II. SYSTEM MODEL (AND PROBLEM FORMULATION)`?
- [ ] **14. Contributions, Organization, and Notations Trio**: Are **3–4** explicit contributions listed, followed at the end of Section I by both an `Organization` paragraph and a standard `Notations` paragraph?
- [ ] **15. Global Terminology & Symbol Consistency**: Does the paper consistently use `this paper` (or consistently `this article`) throughout, with italic scalars, bold lowercase vectors, bold uppercase matrices, and **zero symbol collisions** (e.g., the same letter denoting both antennas and iterations)?
- [ ] **16. Conclusion Not Copied from Abstract**: 150–230 words in past tense highlighting theoretical/empirical takeaways and concrete Future Work?

### C. Mathematical Derivations, Simulations, Figures, Colors, and References (17–30)
- [ ] **17. Mathematical Depth & Rigor**: ~**35–65** numbered equations with zero skipped steps; `(P1)` objective and every constraint clearly numbered and followed immediately by Challenge Diagnosis?
- [ ] **18. Propositions & Appendix Offloading**: Are key equivalences, closed-form optimality, uniqueness, or convergence bounds distilled into `Proposition / Lemma / Theorem / Remark`, with long proofs moved to `Appendix`?
- [ ] **19. Complete `Algorithm` Pseudocode**: Are 1–3 standard `Algorithm` blocks included with inputs, initialization, numbered equation references per update, convergence tolerance $\epsilon$, and outputs?
- [ ] **20. Mandatory Convergence & $\mathcal{O}(\cdot)$ Complexity**: Does the end of Section III explicitly prove monotone bounded convergence and derive per-subproblem and total analytical complexity $\mathcal{O}(\cdot)$?
- [ ] **21. Monte Carlo Trials & Reproducibility Parameters**: Are the number of independent channel realizations (e.g., 500–1,000) and a complete parameter table (`TABLE I / II`) clearly reported?
- [ ] **22. Convergence & Sandwich Baseline Hierarchy**: Are convergence curves (Optimization) or analytical-vs.-simulation overlays (Theory) plotted, and do primary sweeps include "Upper Bound + Proposed + 3–5 classical/recent SOTA benchmarks"?
- [ ] **23. Practical Robustness Verification**: Have you included at least one non-ideal stress test (e.g., imperfect CSI variance, discrete phase/TTD quantization bits, or empirical CPU runtime table)?
- [ ] **24. Crisp Vector `Fig. 1` System Model**: Does Fig. 1 depict transceiver topology, physical geometry, and exact matrix notation using soft low-saturation fills (`#DCE4F4`, `#FCF4CC`, `#E4F4DC`, `#FCE4D4`)?
- [ ] **25. Colorblind- & Grayscale-Safe Curves**: Do line plots use the empirical high-contrast TWC palette (`#C40404` / `#0474BC` / `#DC541C` / `#ECB424` / `#7C2C8C` / `#74AC34` / `#142C54`), with each curve assigned a **unique "line style + marker" pair** legible in black-and-white print?
- [ ] **26. Vector Quality & IEEE Sizing**: Are all diagrams and plots exported as vector `.pdf`/`.eps` sized accurately to IEEE single-column `3.5 in` / double-column `7.16 in`, with legible ≥8 pt text and ~30-word self-contained captions stating fixed parameters?
- [ ] **27. Lean, High-Value Tables**: Only 1–3 high-impact tables (literature comparison / simulation parameters / complexity comparison), with Roman-numeral titles (`TABLE I`) above the table, clear units, and bolded best entries?
- [ ] **28. Four-Step Analysis for Every Plot**: Does every simulation figure's prose cover "Trend → Quantitative Gain → Physical/Math Root Cause → Engineering Insight" instead of dry number narration?
- [ ] **29. Reference Count & Recency**: **38–52 total references**, with **≥50% from the last 3 years and ≥68% from the last 5 years**, including **12–20 recent, directly relevant *IEEE TWC* papers** (alongside JSAC/TSP/TCOM)?
- [ ] **30. Flawless IEEE Citation Formatting**: Numbered strictly in order of appearance, multi-citations formatted as `[1], [2]` or `[1]–[5]` (never `[1, 2, 3]`), never using `[12]` as a bare grammatical subject, and all published arXiv preprints updated to formal IEEE volume/issue/DOI?
