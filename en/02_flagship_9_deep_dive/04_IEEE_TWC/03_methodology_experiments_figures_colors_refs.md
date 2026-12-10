# Comprehensive Manual for IEEE TWC Methodology, Experimental Design, Figure Construction, Color Palettes, Discussion, Conclusion, and References

> **Empirical Basis**: All quantitative statistics in this manual are drawn from **220 verified IEEE TWC full-text papers** (``corpus_stats/corpus_summary.json``), and every recommended HEX color value is extracted directly from **62 authentic TWC PDFs containing vector graphics**, completely eliminating guesswork.

---

## Part 1: Hardcore Standards for Methodology (`System Model → Problem Formulation → Proposed Solution`)

If the soul of IEEE TGRS is "visual intuition and multi-dataset ablation," then **the soul of IEEE TWC is "bulletproof physical system modeling + complete mathematical derivations and complexity proofs."**

### 1. Empirical Profile of Hardcore Methodology Metrics Across 220 TWC Papers

| Methodology Element | Empirical Evidence (220 Papers) | Mandatory Target for Novices |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 49.5 eqs** (mean 51.2; **golden zone 35–66 eqs**; P10–P90: 25.9–82.0 eqs) | TWC demands self-consistent derivations with zero skipped steps; **fewer than 25 equations risks criticism for insufficient mathematical depth**—aim for **35–65** clearly numbered equations. |
| **`Theorem / Proposition / Lemma`** | **65.0% (143/220 papers) include them**; median **3.0** when present (mean 4.1, Q1–Q3: 2–5, P90: 9) | Distilling key equivalent transformations, closed-form optimal updates, feasibility/uniqueness conditions, convergence guarantees, or asymptotic bounds into **`Proposition 1` / `Lemma 1` / `Theorem 1` / `Remark 1`** instantly elevates scholarly rigor! |
| **Formal Mathematical `Proof`** | **57.3%** contain explicit `Proof:` blocks | Keep short proofs (≤10 lines) directly below the proposition; move lengthy proofs to **`Appendix A / B`** with `Proof: Please refer to Appendix A.` in the main text so the narrative flows smoothly! |
| **`Algorithm` Pseudocode Blocks** | **71.8%** include standard pseudocode (1–3 blocks) | Any iterative optimization, alternating solver, tensor/CS estimator, or online Lyapunov/DRL algorithm **must include a standard `Algorithm 1` block** specifying Input, Initialize, `while`/`for` stopping criterion $\epsilon$, and Output! |
| **Complexity Analysis ($\mathcal{O}(\cdot)$)** | **83.6%** explicitly analyze complexity! | **Virtually a mandatory security checkpoint at TWC!** Omitting Big-O complexity almost always triggers a major-revision demand to add it. |

---

### 2. Step-by-Step Guide to Writing TWC's "Three-Segment Golden Spine"

Following `I. Introduction`, 92.2% of TWC papers omit a standalone Related Work and advance the core methodology in three structured stages:

#### Stage 1: `II. SYSTEM MODEL AND PROBLEM FORMULATION` (Canonical Section II in 64.8% of Papers!)
Break this section into 3–4 crisp subsections advancing step by step—**never drop `(P1)` cold without establishing the physical model first**:
1. **`A. System Architecture / Network Topology`**:
   - **Must pair with `Fig. 1` (system model schematic, 56.4% of all first figures in the corpus!)**.
   - Specify nodes and array dimensions: e.g., 1 BS equipped with $M$ antennas / MAs / an $L$-layer SIM with $N$ elements per layer, $K$ single-antenna UEs, $Q$ sensing targets, and index sets such as $\mathcal{K} = \{1,\dots,K\}$.
2. **`B. Channel Model`**:
   - Specify large-scale path loss (e.g., $\beta_k = \beta_0 d_k^{-\alpha}$) and small-scale physical channel models (e.g., Rician fading, multipath field-response model $\mathbf{h}_k(\mathbf{t}) = \mathbf{F}_k^H(\mathbf{t})\boldsymbol{\Sigma}_k\mathbf{g}_k$, near-field spherical-wave array response, wideband $m$-th subcarrier channel $\mathbf{H}[m]$, or two-way target response $\mathbf{G}_t = \alpha_t \mathbf{a}(\theta_t)\mathbf{a}^H(\theta_t)$).
   - If modeling practical impairments (a hallmark of 66.8% of TWC papers!), define the CSI error model (statistical Gaussian or norm-bounded spherical error) or hardware quantization model ($b$-bit discrete phase-shift set $\mathcal{F}$) here.
3. **`C. Signal Model and Performance Metrics`**:
   - Write the transmitted signal $\mathbf{x} = \sum_{k=1}^K \mathbf{w}_k s_k$ (plus dedicated sensing signal $\mathbf{s}_0$ if needed) and power constraint $\mathbb{E}[\|\mathbf{x}\|_2^2] \le P_{\max}$;
   - Write the received signal $y_k$ at user $k$ and radar echo $\mathbf{y}_r$;
   - Derive core metrics: communication **SINR** $\gamma_k$ and achievable rate $R_k = \log_2(1 + \gamma_k)$, energy efficiency $\mathrm{EE} = \frac{\sum_k R_k}{P_{\text{total}}}$, sensing **SNR / mutual information (MI) / Cramér-Rao bound (CRB)**, or eavesdropping/secrecy rate $R_k^{\text{sec}} = [R_k - R_e]^+$.
4. **`D. Problem Formulation` (Formally Pose `(P1)`!)**:
   - Format `(P1)` using standard IEEE `aligned` syntax, numbering every constraint individually `(12a), (12b), (12c)...`:
     - Objective function (e.g., maximizing weighted sum-rate / min-rate / EE, or minimizing CRB / total energy);
     - Constraints (maximum transmit power, minimum user QoS rate, minimum sensing SNR / max CRB, unit-modulus $|[\boldsymbol{\theta}]_n|=1$ or discrete phase shifts, MA movement region $\mathbf{t}_m \in \mathcal{C}$ and anti-coupling spacing $\|\mathbf{t}_m - \mathbf{t}_j\|_2 \ge D_{\min}$).
   - **Essential Closing Paragraph**: Immediately after `(P1)`, write a 3–4 sentence **Challenge Diagnosis** clinically explaining why `(P1)` cannot be solved directly (① non-convex log-fractional or nested-fractional objective; ② tightly coupled multiplicative or exponential phase variables; ③ non-convex unit-modulus / discrete-phase / minimum-distance feasible sets), seamlessly motivating Section III!

#### Stage 2: `III. PROPOSED SOLUTION / ALGORITHM DESIGN` (Peeling the Onion Elegantly)
- **Core Drafting Philosophy**: Never dump equations like raw code; write like a mathematical detective: **"Equivalent Reformulation → Block Decoupling → Closed-Form or Convex Approximation per Block → Summary Pseudocode."**
- **Six Signature Solver Toolkits Most Favored by TWC Reviewers**:
  1. **Fractional Programming (FP)**: Apply Lagrangian dual transform + quadratic transform to decouple sums of `log(1 + A/B)` and ratio objectives `SE/Power` into alternating quadratic forms (`TWC_004`, `TWC_006`, `TWC_015`).
  2. **Alternating Optimization / Block Coordinate Descent (AO / BCD)**: Partition coupled blocks $\{\mathbf{W}, \boldsymbol{\Theta}, \mathbf{t}, \mathbf{p}\}$ into 2–4 iterative subproblems (`TWC_007`, `TWC_012`, `TWC_216`).
  3. **Successive Convex Approximation (SCA) & Majorization-Minimization (MM)**: Construct first-order Taylor lower bounds or quadratic surrogate functions to safely convexify non-convex constraints (e.g., MA spacing $\|\mathbf{t}_m - \mathbf{t}_j\|_2^2 \ge D_{\min}^2$ or quadratic RIS phase terms, as in `TWC_012`).
  4. **Penalty Dual Decomposition (PDD) & Penalty Methods**: Move tightly coupled equality or non-convex constraints into augmented Lagrangian penalty terms with an outer decreasing penalty schedule (`TWC_004`, `TWC_012`).
  5. **Closed-Form KKT / Rayleigh Quotient / Water-Filling / Projected Gradient Ascent (PGA)**: Whenever a subproblem admits a closed-form solution or first-order gradient update, **never lazily throw it into CVX interior-point solvers**—deriving closed-form updates (e.g., LDTFP in `TWC_004`, KKT in `TWC_006`, closed-form compute/altitude in `TWC_016`) is pure gold to TWC reviewers!
  6. **Non-Optimization Subgenres (Camps B & C)**: Tensor decomposition (Vandermonde CPD + uniqueness theorems, `TWC_009`/`TWC_220`), stochastic-geometry statistical derivations (`TWC_008`), Lyapunov drift-plus-penalty + convergence upper-bound theorems (`TWC_014`), and diffusion posterior sampling + SURE (`TWC_010`).

#### Stage 3: `Convergence and Complexity Analysis` (Mandatory Finale Subsection!)
Immediately after `Algorithm 1`, **dedicate a standalone subsection** (e.g., `III-D. Convergence and Computational Complexity Analysis`):
1. **Convergence Proof**: Show that every block update yields a monotonically non-decreasing (or non-increasing) objective $f(\mathbf{x}^{(t+1)}) \ge f(\mathbf{x}^{(t)})$, combine with compact feasible sets / finite power budget to establish boundedness, and invoke the monotone convergence theorem to guarantee convergence to a stationary point.
2. **Complexity Breakdown**: State the asymptotic cost of each subproblem (matrix inversion/SVD/SOCP/SDP via interior-point methods vs. closed-form or PGA updates such as $\mathcal{O}(K M^2)$), multiply by outer iterations $I_{\text{out}}$ for total complexity, and contrast quantitatively against baselines (such as SDR's $\mathcal{O}(N^{4.5})$ or exhaustive search) in a **Complexity Comparison Table**!

---

## Part 2: Experimental Design System (`Simulation Results` / `Numerical Results`)

Unlike CV/remote-sensing papers built around multi-dataset leaderboards, the simulation section of IEEE TWC (`SIMULATION RESULTS` or `NUMERICAL RESULTS`) serves to **prove via Monte Carlo statistical curves (77.3% of papers) and rigorous baseline anchoring that your theoretical derivations are error-free, your algorithmic gains are genuine, and your design holds up under hardware/CSI degradation**.

### 1. Five Mandatory Simulation Modules in Top TWC Papers

| Simulation Module | What Must Be Plotted / Verified? | How Reviewers Nitpick & How to Seal Every Gap |
| :--- | :--- | :--- |
| **1. System Parameters & Topology Setup** | Open with 1 paragraph specifying exact coordinates (e.g., BS at `(0,0,10) m`, RIS at `(30,10,5) m`, users uniformly distributed in a 5 m disk), carrier frequency $f_c$, bandwidth $B$, path-loss model, noise power $\sigma^2$, and **number of independent Monte Carlo channel realizations** (typically 100–1,000), paired with a **Simulation Parameters Table**. | Unphysical parameters (forgetting molecular absorption in THz, wrong antenna spacing, miscalculating noise from $-174\text{ dBm/Hz}$) trigger instant expert backlash! |
| **2. Algorithmic Convergence Verification (Mandatory for Optimization Camp!)** | Plot **`Target Metric (Sum-Rate / EE / Objective) vs. Iteration Number`** (typically 3 curves across different antenna counts $M$ or powers $P_{\max}$). | Demonstrate rapid, smooth monotonic convergence within 10–30 iterations, directly corroborating Section III's proof; for two-layer penalty methods, add an inset/subplot showing **constraint violation dropping below $10^{-5}$**! |
| **3. Analytical vs. Simulation Overlay (Mandatory for Theory/Estimation Camp!)** | Plot **`Analytical (Solid Line) vs. Monte Carlo Simulation (Discrete Markers)`** alongside **`CRB / Asymptotic Bound`**. | Exact visual overlap between analytical curves and Monte Carlo markers is irrefutable proof that 50 equations contain zero derivation bugs! |
| **4. Core Physical Parameter Sweeps (4–6 Mainstay Figures!)** | Systematically sweep the primary physical knobs: **transmit power $P_{\max}$ / SNR**, **BS antennas $M$**, **RIS/SIM elements $N$ or layers $L$**, **normalized MA movement region $A/\lambda$**, **bandwidth $B$**, and **comm-sensing weight $\rho$ (Pareto frontier!)**. | **Every sweep must form a "sandwich baseline hierarchy"**: ① **Theoretical Upper Bound** (full-digital / perfect CSI / continuous phase); ② **Proposed Schemes** (high-precision + low-complexity variants); ③ **Classical & Recent Strong Benchmarks** (FPA, narrowband HBF, single-layer RIS, SDR, ZF/MRC, DGA, and recent SOTA methods). |
| **5. Non-Ideal Robustness & Engineering Insights (High-Impact Differentiator!)** | ① Performance degradation vs. **CSI error variance** $\sigma_e^2$; ② **Discrete phase-shift / TTD quantization bits** (1-bit / 2-bit / 3-bit vs. continuous); ③ **CPU runtime comparison**; ④ *(AI/DRL camp)* **Ablation study + physical constraint satisfaction table** (`TWC_013` Tables III–IV). | 66.8% of recent TWC papers explicitly address practical hardware/CSI impairments! This module elevates a paper from "toy simulation" to "deployable flagship engineering." |

---

## Part 3: Figure Construction & Empirical Color Palettes from 62 Authentic TWC Vector PDFs

### 1. Figure Count and Layout Statistics Across 220 TWC Papers
- **Total Figures (n = 220)**: Median **10.0 figures** (mean 10.2, **golden zone 8–12 figures**, P10–P90: 7.0–14.1 figures).
- **Multi-Panel Layouts**: **51.8%** employ `(a), (b), (c)` multi-panel figures (e.g., side-by-side single-column curves, or Fig. 1(a) scenario + Fig. 1(b) hardware architecture).
- **Caption Length**: Median **31.5 words** (mean 31.9, Q1–Q3: 27.9–36.1 words)—concise and self-contained, specifying axes and fixed parameters (e.g., `$M=16, K=4, P_{\max}=30\text{ dBm}$`).
- **Golden Rule for Fig. 1**: **56.4% (124/220 papers)** open with a **system model / hardware architecture / physical geometry schematic as Fig. 1** on pages 2–3 (start of Section II), letting reviewers grasp all transceivers, metasurfaces, channel notation ($\mathbf{H}, \mathbf{G}, \mathbf{h}_k$), users, and targets in 3 seconds!

### 2. Golden Arrangement of the Six Core TWC Figure Types
1. **Fig. 1: Physical System Model & Geometry / Hardware Block Diagram** (drawn in vector format via Visio / PowerPoint / TikZ / Illustrator; label every link directly with exact text notation $\mathbf{W}, \boldsymbol{\Phi}, \mathbf{h}_k, \mathbf{t}_m$!).
2. **Fig. 2: Algorithmic Framework / Hardware Substructure / Physical Phenomenon Diagram** (e.g., near-field spherical-wave vs. far-field planar-wave beam split, multi-layer SIM propagation, or time-frequency pilot frame structure).
3. **Fig. 3: Iterative Convergence Curves** (Sum-Rate / Objective vs. Iterations, with zoom-in inset if needed).
4. **Figs. 4–7: Mainstay Performance Comparison Curves** (Rate / SE / EE / NMSE / CRB vs. SNR / $P_{\max}$ / $M$ / $N$ / $A/\lambda$ / bandwidth).
5. **Figs. 8–9: Physical Mechanism & Trade-Off Insight Plots** (Communication rate vs. sensing CRB/MI **Pareto trade-off**, beam pattern / spatial energy heatmap, 2D/3D UAV trajectory, or pre-/post-optimization MA positions).
6. **Fig. 10: Imperfect CSI / Hardware Quantization Bits / Complexity-Runtime Comparison**.

---

### 3. Complete Top-Journal Color Specification Extracted from 62 Authentic TWC Vector PDFs

We directly parsed fill and stroke RGB/HEX colors across **62 authentic IEEE TWC PDFs containing vector graphics**, uncovering a striking discipline-specific pattern:

> **Core Empirical Finding**: The Top 7 stroke colors in IEEE TWC numerical plots (`#0474BC`, `#DC541C`, `#ECB424`, `#7C2C8C`, `#74AC34`, `#4CBCEC`, `#A4142C`) align almost identically with the classic **MATLAB 7-color scientific cycle**, augmented by **`#C40404` (deep crimson to highlight Proposed)** and **`#142C54` (deep navy for Upper Bound / Reference)**; meanwhile, fills in system architecture diagrams (Fig. 1) use a completely separate palette of **low-saturation soft pastels**!

#### Palette 1: Fig. 1 System Model / Hardware Diagram Fills (Soft Academic Pastels — Never Harsh Neon!)

| Visual Role | High-Frequency Fill HEX (62 PDFs) | Recommended Paired Border HEX | Typical TWC Diagram Usage |
| :--- | :---: | :---: | :--- |
| **Soft Academic Blue** | `#DCE4F4` (11 papers) / `#DCECF4` (9) / `#B4C4E4` (8) | `#0474BC` / `#142C54` | Base station (BS) / digital baseband / transmitter block / communication zone |
| **Soft Warm Cream** | `#FCF4CC` (10 papers) / `#FCFCDC` (5) | `#ECB424` / `#C45C14` | Analog phase shifters / TTD network / FPGA controller / core algorithm block |
| **Soft Mint Green** | `#E4F4DC` (7 papers) / `#ACD48C` (7) | `#74AC34` / `#548434` | RIS / SIM metasurface layers / wireless channel & propagation medium |
| **Soft Peach Orange** | `#FCE4D4` (7 papers) / `#F4B484` (8) | `#DC541C` / `#C45C14` | **Highlight for core hardware/module innovation** (e.g., MA movement region / sensing target) |
| **Soft Rose Pink** | `#F4DCDC` (5 papers) | `#A4142C` / `#C40404` | Eavesdropper (Eve) / interference source / hardware impairment warning block |

#### Palette 2: Numerical Simulation Curves (MATLAB / Matplotlib) Extracted Top Stroke Colors (62 PDFs!)

| Curve Priority | Authentic High-Frequency Stroke HEX | Paper Count | Color Name | Recommended Line Style + Marker (**100% Grayscale-Print Distinguishable!**) |
| :---: | :---: | :---: | :--- | :--- |
| **Primary Highlight (Ours)** | **`#C40404`** (or `#A4142C`) | 8 / 8 papers | **Deep Crimson / Maroon** | Solid `'-'`, linewidth `2.0 pt`, filled circle `'o'` or star `'*'` |
| **Curve 1 (Ours Variant / Strong Main)** | **`#0474BC`** | **25 papers (#1!)** | **Classic Comm. Blue** | Solid `'-'`, linewidth `1.8 pt`, filled square `'s'` |
| **Curve 2 (Strong Baseline 1)** | **`#DC541C`** | **21 papers (#2!)** | **Classic Vermilion** | Dashed `'--'`, linewidth `1.6 pt`, upward triangle `'^'` |
| **Curve 3 (Strong Baseline 2)** | **`#ECB424`** | **20 papers (#3!)** | **Amber Gold** | Dash-dot `'-.'`, linewidth `1.6 pt`, diamond `'D'` |
| **Curve 4 (Baseline 3)** | **`#7C2C8C`** | **19 papers (#4!)** | **Muted Violet** | Dashed `'--'`, linewidth `1.6 pt`, downward triangle `'v'` |
| **Curve 5 (Baseline 4)** | **`#74AC34`** | **13 papers (#5!)** | **Academic Olive Green** | Dotted `':'`, linewidth `1.6 pt`, hollow circle `'o'` (`mfc='none'`) |
| **Curve 6 (Theoretical Upper Bound)** | **`#142C54`** (or `#000000`) | **8 papers** | **Deep Navy / Black** | Thick dark dashed `'--'` or solid, with `'x'` or `'+'` |
| **Curve 7 (Auxiliary Baseline)** | **`#4CBCEC`** | **7 papers** | **Crisp Sky Cyan** | Dash-dot `'-.'`, linewidth `1.4 pt`, pentagon `'p'` |

> **Five Golden Rules for IEEE TWC Line Plots (Crucial for Grayscale-Printing Reviewers!)**:
> 1. **Dual-Channel Encoding (Color + Line Style + Marker)**: Never rely on color alone! Give every curve a **unique combination of marker shape and line style** so it remains 100% readable even when printed in black and white!
> 2. **Downsample Markers Cleanly**: If the x-axis has 100 points, use `markevery=5` (Matplotlib) or `MarkerIndices` (MATLAB) so markers do not smear into a thick black rope.
> 3. **Restrained Gridlines**: Enable light dashed grids `grid(True, linestyle='--', alpha=0.35)`—never heavy black solid gridlines.
> 4. **Exact Two-Column Sizing + Vector Export**: Single-column width **`3.5 in`** (height `2.6–2.8 in`), double-column width **`7.16 in`**; unify font to `Times New Roman`, axis labels `9–10 pt`, ticks and legend `8 pt`; **always export vector `.pdf` or `.eps`**—never paste blurry PNG screenshots!
> 5. **Use Zoom-In Insets and Callout Arrows**: When two high-SNR curves run close together, or to highlight a `"+2.8 dB gain"`, add a clean zoom-in inset with callout leaders.

#### Ready-to-Run IEEE TWC Flagship Style Python/Matplotlib Plotting Template

```python
import numpy as np
import matplotlib.pyplot as plt

# IEEE TWC global vector figure configuration (color palette extracted from 62 published TWC papers)
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman"],
    "mathtext.fontset": "stix",
    "font.size": 9,
    "axes.labelsize": 9.5,
    "axes.titlesize": 9.5,
    "legend.fontsize": 7.8,
    "xtick.labelsize": 8.5,
    "ytick.labelsize": 8.5,
    "lines.linewidth": 1.6,
    "lines.markersize": 5.2,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.35,
    "savefig.bbox": "tight",
    "savefig.pad_inches": 0.03,
})

# High-contrast curve style dictionary from 62 TWC papers (colorblind- & grayscale-safe)
TWC_STYLES = {
    "upper_bound": dict(color="#142C54", ls="--", marker="x", lw=1.6, label="Upper Bound (Full Digital)"),
    "proposed":    dict(color="#C40404", ls="-",  marker="o", lw=2.0, label="Proposed Scheme"),
    "proposed_lc": dict(color="#0474BC", ls="-",  marker="s", lw=1.7, label="Proposed Low-Complexity"),
    "baseline1":   dict(color="#DC541C", ls="--", marker="^", lw=1.5, label="Benchmark 1 (SDR / SOTA)"),
    "baseline2":   dict(color="#ECB424", ls="-.", marker="D", lw=1.5, label="Benchmark 2 (Conventional FPA)"),
    "baseline3":   dict(color="#7C2C8C", ls=":",  marker="v", lw=1.5, label="Benchmark 3 (ZF / Random)"),
    "baseline4":   dict(color="#74AC34", ls="-.", marker="o", lw=1.4, mfc="none", label="Benchmark 4 (Imperfect CSI)"),
}

fig, ax = plt.subplots(figsize=(3.5, 2.7))  # Golden IEEE single-column width: 3.5 in
P_dBm = np.arange(10, 45, 5)
# Replace with your actual Monte Carlo averaged simulation data
ax.plot(P_dBm, 0.36 * P_dBm + 3.2, **TWC_STYLES["upper_bound"])
ax.plot(P_dBm, 0.34 * P_dBm + 2.8, **TWC_STYLES["proposed"])
ax.plot(P_dBm, 0.32 * P_dBm + 2.3, **TWC_STYLES["proposed_lc"])
ax.plot(P_dBm, 0.27 * P_dBm + 1.5, **TWC_STYLES["baseline1"])
ax.plot(P_dBm, 0.21 * P_dBm + 1.0, **TWC_STYLES["baseline2"])

ax.set_xlabel(r"Maximum Transmit Power $P_{\max}$ (dBm)")
ax.set_ylabel(r"Achievable Sum-Rate (bps/Hz)")
ax.set_xlim(10, 40)
ax.grid(True)
ax.legend(loc="upper left", frameon=True, edgecolor="#CCCCCC", framealpha=0.92)
fig.savefig("fig_sum_rate_vs_power.pdf")  # Always export vector PDF/EPS!
```

---

## Part 4: The Art of Lean Tables — TWC's Signature "Three Classic Tables"

### 1. Empirical Table Counts Across 220 TWC Papers
- **Surprising Fact**: Out of 220 TWC papers, **72 papers (32.7%) have ZERO tables**! Among the remaining **148 papers with tables, the median is just 2.0 tables** (mean 2.4, golden zone **1–3 tables**, P10–P90: 1–5 tables).
- **Takeaway**: TWC never pads page count with 8 metric tables; **include only the 1–3 high-value reference tables that genuinely save the reader time**!

### 2. TWC's Three Most Iconic Tables (with Authentic Corpus Examples)

1. **Table Type 1: Literature Feature Comparison Matrix (`TABLE I`, inside `I. Introduction`!)**
   - *Authentic Examples*: `TWC_007` (`TABLE I: A COMPARISON BETWEEN WAVE-BASED BEAMFORMING AND OTHER BEAMFORMING SCHEMES`), `TWC_008` (`TABLE I: CONTRASTING THE NOVELTY OF OUR PAPER TO THE EXISTING LEO SATELLITE COMMUNICATIONS LITERATURE`).
   - *Purpose*: Uses `✓ / ✗` to expose at a glance which combination of physical/algorithmic gaps prior work failed to cover simultaneously.
2. **Table Type 2: Simulation Parameters Summary (`TABLE I / II`, opening `Simulation Results`!)**
   - *Corpus Favorite (82 tables)*: Seen in `TWC_001` (`SIMULATION PARAMETERS`), `TWC_002` (`SYSTEM PARAMETERS FOR SIMULATION`), `TWC_005` (`SUMMARY OF DEFAULT SIMULATION PARAMETERS`), and `TWC_016` (`MAIN SYSTEM PARAMETERS`).
   - *Purpose*: Tabulates carrier frequency, bandwidth, antenna counts, noise power, path-loss exponent, movement region, and Monte Carlo runs cleanly (`Parameter | Symbol | Value`, or compact 6-column two-column layout), keeping prose clean and making reproducibility checks effortless!
3. **Table Type 3: Computational Complexity & Runtime Comparison (`TABLE II / III`, closing Methodology or in Simulation!)**
   - *Corpus Favorite (45 tables)*: Seen in `TWC_003` (`COMPLEXITY ORDER FOR THE PROPOSED COMPRESSIVE...`), `TWC_008` (`COMPLEXITY OF THE MMSE RC METHODS BASED ON VARIOUS LEVELS OF CSI`), and `TWC_010` (`COMPLEXITY, LATENCY, AND PARAMETERS COMPARISON`).
   - *Purpose*: Pairs analytical asymptotic $\mathcal{O}(\cdot)$ order on the left with empirical per-iteration/total CPU runtime (ms/s) and performance trade-off on the right—turning "low-complexity near-optimal" claims into airtight proof!
4. *(Camp C: AI/DRL/Semantic Comm Add-Ons)*: Network hyperparameter table (`TWC_013` Table I), quantitative benchmark tables (46.8% bold/underline best/second-best; 18.6% report `mean ± std`), and physical constraint satisfaction audit tables (`TWC_013` Tables III–IV).

---

## Part 5: Discussion, Conclusion, and References Standards

### 1. Discussion: Why Do Only 6.4% Include a Standalone Discussion Section?
- Statistics across 220 papers show **93.6% of TWC papers omit a standalone `Discussion` section**! That never means skipping discussion—rather, TWC embeds **deep physical explanations and engineering insights directly at the end of every figure's analysis paragraph** (one rigorous paragraph per figure following **"Observed Trend → Quantitative Gain Anchor → Underlying EM/Math Root Cause → Practical System Design Takeaway"**, never hollow narration like *"as power increases, the curve goes up"*!).
- **Exemplar (Top-Tier Engineering Insight from `TWC_006`)**: Goes beyond citing a 59.8% gain of MA over FPA to highlight *"only 4 MAs outperform 8 FPAs, substantially reducing RF chains and hardware cost in deployment"*; and candidly notes *"MA gains are most pronounced under rich multipath scattering and narrow in pure LoS channels."*

### 2. Conclusion: Exact Length and Drafting Rules (n = 218)
- **Empirical Volume**: Median **185.5 words** (mean 218.9, **golden zone 143–260 words**, P10–P90: 123–363 words), median **8.0 sentences** (Q1–Q3: 6–10 sentences).
- **Structural Features**: **23.9%** close with `Future Work` (e.g., multi-BS/multi-UAV extensions, dynamic moving targets, heterogeneous reconfigurable antennas, hardware prototyping, or OOD analysis); **9.6%** explicitly note `Limitations`.
- **Absolute Taboo**: Never copy-paste the Abstract into past tense as your Conclusion! Write in **past / present-perfect tense** summarizing what was accomplished, distill **2–3 physical/system-level takeaway insights** drawn from theory and simulations (see `TWC_007`: *"First, increasing the number of metasurface layers..."*), and close in 1–2 sentences with concrete future extensions.

### 3. References: Exact Count, Recency, and IEEE Red Lines (n = 219)

| Reference Metric | P10 | Q1 | **Median (Sweet Spot)** | Mean | Q3 | P90 | Reviewer Subtext |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total References** | 31 refs | **36 refs** | **43.0 refs** | 43.9 refs | **50 refs** | 59 refs | **Golden target: 38–52 refs** (tighter than TGRS's 59; never pad to 80+ irrelevant citations) |
| **Last-3-Years Share** | 27.7% | **37.8%** | **50.0%** | 50.5% | **63.6%** | 76.9% | **Over half must be from the last 3 years!** 6G moves fast—dated bibliographies get flagged as "outdated topic" |
| **Last-5-Years Share** | 45.4% | **56.6%** | **68.1%** | 67.0% | **78.9%** | 85.9% | Keep 5-year share steady at **65%–80%**, reserving 20%–35% for classic information theory / convex optimization / MIMO / radar foundations |

- **Recommended Venue Mix**: Within 40–50 references, strongly aim to include **12–20 recent, directly relevant papers from *IEEE TWC* itself**, balanced with top wireless/signal-processing venues (*IEEE JSAC*, *IEEE TSP*, *IEEE TCOM*, *IEEE TVT*, *IEEE WCL/CL*, *IEEE GLOBECOM / ICC*) and classic textbooks (e.g., Boyd & Vandenberghe's *Convex Optimization*).
- **Four Zero-Tolerance IEEE Citation Rules**:
  1. Number strictly in order of first appearance `[1], [2], ...`;
  2. Multi-citation syntax follows IEEE style strictly: **two items `[1], [2]`; three or more consecutive items `[1]–[5]`** (never `[1, 2, 3]` or hyphen `[1-5]`!);
  3. Avoid using bare `[12]` as a grammatical subject (write `The authors in [12] investigated...` or `In [12], a joint beamforming scheme was proposed...`);
  4. **Scrub arXiv Preprints Before Submission**: For every 2023–2025 arXiv reference, check whether it has since appeared in IEEE TWC/JSAC/TCOM and update it to the formal volume, issue, pages, or DOI!

Next, open the final hands-on file [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md) and draft directly from the fill-in-the-blank templates!
