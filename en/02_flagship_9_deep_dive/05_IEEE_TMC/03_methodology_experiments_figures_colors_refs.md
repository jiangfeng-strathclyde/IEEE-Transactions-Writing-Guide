# Complete Manual for IEEE TMC Methodology Distillation, Experimental Design, Figure Construction, Color Palettes, Discussion, Conclusion & References

> **Empirical Basis**: All metrics in this manual are extracted from `05_IEEE_TMC/corpus_stats/corpus_summary.json` (**220 full-text IEEE TMC papers** + **vector-graphic color extraction from 48 real published TMC PDFs**), establishing an end-to-end operational standard from methodology through experiments, figures, colors, conclusions, and references.

---

## Part 1: Dual-Track Methodology Distillation

In methodological rigor, IEEE TMC exhibits a distinctive dual standard unmatched across CS/communications flagship venues: **"High Mathematical Rigor × High System Deployability"**.

### 1. Empirical Profile of Methodology Elements Across 220 TMC Papers

| Methodology Element | Empirical Stats (`n = 217–220`) | Actionable Guidance for Authors |
| :--- | :---: | :--- |
| **Numbered Equations** | **Median 27.0 eq.** (Mean 31.1, **Golden Zone 16–43 eq.**, P10–P90: 9–59 eq.) | Substantially higher than vision venues! Subculture B (optimization/FL/wireless) typically uses 25–55 equations; Subculture A (system prototypes) is leaner (1–18), emphasizing architecture and pipeline formalization. |
| **`Algorithm` Pseudocode Blocks** | **78.2%** (standard in nearly 4/5 of papers!) | **Strongly include at least 1–2 formal pseudocode blocks!** Distill iterative solvers, online decision loops, or scheduling logic into `Algorithm 1 / 2` so reviewers immediately see inputs, outputs, and execution flow. |
| **`Theorem / Lemma` & `Proof`** | **41.8%** include theorems/lemmas (median **4.0** among papers with theorems, Q1–Q3: **2–7**); **34.1%** include formal proofs | For Subculture B (convergence analysis, NP-hardness, Lyapunov drift bounds, game equilibrium existence, submodularity, approximation ratios), **formal Theorems/Lemmas + Proofs are virtually expected for top scores**; move overly long proofs to an Appendix while keeping corollaries and physical intuition in the main text! |
| **Complexity / Overhead Analysis** | **91.8%** (near-universal mandate!) | **An unbreakable TMC iron rule!** Optimization papers must state explicit time/space/communication complexity $O(\cdot)$; systems papers must report runtime decision latency, memory footprint, control signaling overhead, and energy budgets. |

---

### 2. Dual-Track Golden Methodology Skeletons (Match Your Subculture Precisely!)

#### Track A: Mobile Systems, On-Device AI & Wireless Sensing Prototypes (MobiCom / MobiSys / SenSys Style)
Representative exemplars: `EdgeMoE` (`TMC_001`), `FedPipe` (`TMC_004`), `TypeFly` (`TMC_006`), `X5G` (`TMC_012`), `radarODE` (`TMC_018`)

1. **`II. PILOT EXPERIMENTS AND ANALYSIS / BACKGROUND & MOTIVATION`**
   - Use 2–3 real-hardware measurement plots (profiling breakdowns, latency/memory curves) to anchor **2–3 bolded `Observation / Takeaway` statements**, each directly motivating a core module in Section III.
2. **`III-A. System Overview`** (paired tightly with a two-column architecture figure `Fig. 2`)
   - Use ~200 words to trace data flow, control flow, and the clean split between **Offline Phase (Profiling / Pre-configuration)** and **Online Runtime**.
3. **`III-B / C / D. Core System / Signal Processing Modules`** (2–3 modules, 1-to-1 with Pilot Observations)
   - Structure each module in three steps: **`Design Challenge → Core Mechanism (equations / state machine / scheduling pseudocode) → Self-Overhead Control`** (e.g., `EdgeMoE`: storage hierarchy → expert-wise bitwidth adaptation → compute-I/O pipelined prefetching; `TypeFly`: `MiniSpec` grammar → stream interpreter → `probe/replan`).
4. **`IV. IMPLEMENTATION`** (a major scoring section in Subculture A!)
   - Explicitly report lines of code (LoC), software stack (PyTorch / C++ / CUDA / OpenAirInterface / TensorRT / Android NDK / ROS / USRP UHD), kernel/system optimizations (custom operators, async threads, zero-copy shared memory, packet formats), and deployment hardware specs.

#### Track B: Mobile Edge Computing, Online Optimization & Mobile FL (INFOCOM Style)
Representative exemplars: `HSFL` (`TMC_003`), `TACO` (`TMC_209`), `DRO Aerial MEC` (`TMC_008`), `MVTORA` (`TMC_213`), `PACP` (`TMC_215`), `Movable Antennas` (`TMC_217`)

1. **`III-A. System Model`** (rigorously defines all physical and computational equations)
   - Typically organized into: **Network Topology & Mobility Model** (Gaussian-Markov mobility, UAV 3D kinematics, satellite orbital geometry), **Wireless Communication Model** (Shannon rate, multipath/Rician fading, imperfect CSI error model, collaborative beamforming array factor), and **Computation & Energy Model** (local/edge CPU cycles, DVFS power $\kappa f^3$, UAV propulsion power, training/inference latency).
   - **Notation Iron Rule**: When variables abound, **strongly include `Table I: Summary of Main Notations`** (161 notation/parameter tables exist in our corpus!), and define every symbol immediately upon first appearance in prose.
2. **`III-B. Problem Formulation & Complexity/Hardness Analysis`**
   - Write the objective and physical constraints formally as $\mathcal{P}1: \min / \max \text{ s.t. } \text{(C1)–(Ck)}$ (delay, energy, bandwidth, compute, privacy/accuracy, queue stability);
   - **Mandatory Hardness Analysis**: Immediately diagnose $\mathcal{P}1$'s mathematical obstacles (non-convex, MINLP, long-term stochastic coupling, multi-timescale asynchrony), ideally proving **NP-hardness in Theorem 1** to justify why commercial solvers cannot run online and decomposition/approximation/online algorithms are essential.
3. **`IV. Algorithm Design & Theoretical Analysis`**
   - **Clean Decomposition Path**: e.g., `Lyapunov drift-plus-penalty` (converting long-term stochastic optimization into per-slot deterministic problems) → `Decomposition (BCD / alternating optimization / primal-dual / hierarchical game)` → `Subproblem Exact/Approx Solvers (KKT / SCA / CVaR-MISOCP / submodular greedy / diffusion-RL D2SAC/GDMTD3)`.
   - **Three Hardcore Pillars**: (1) formal **`Algorithm 1 / 2` pseudocode blocks**; (2) **core theorem proofs** (convergence bounds, Lyapunov $[O(1/V), O(V)]$ trade-offs, Nash/stable-matching equilibria, approximation ratios); (3) **`Complexity Analysis` subsection** stating per-iteration and total time complexity $O(\cdot)$ plus signaling exchange rounds.

---

## Part 2: Experimental Design System — Making Evidence Irrefutable Across Both Tracks

IEEE TMC reviewers never stop at *"our main metric beats baselines by a few points"*—they interrogate **Realism, Breakdown/Attribution, Robustness, and Scalability**.

### 1. Empirical Experiment Statistics & Dual-Subculture Checklist
- **Real hardware / physical testbed mention rate reaches 55.9% (123/220 papers)**!
- **Monte Carlo simulation or theoretical-bound verification accounts for 43.6% (96/220 papers)**;
- **Explicit ablation studies appear in 35.9%**, and **open-source code repositories in 27.7%**.

| Experimental Dimension | Subculture A Standard (Mobile Systems / Sensing / On-Device AI) | Subculture B Standard (MEC / FL / UAV / Satellite Optimization) |
| :--- | :--- | :--- |
| **1. Testbed & Data Foundation** | **Real COTS hardware testbeds** (multiple Android phones, Jetson Orin/Nano, Raspberry Pi, RTX edge servers, Tello/PX4 drones, TI mmWave radar, USRP + OAI 5G private network), listing full hardware specs and power meters (e.g., Monsoon power monitor / onboard PMU) | **Real trace/dataset-driven simulation** (real cellular bandwidth traces, taxi/vehicle GPS trajectories, real Non-IID image/text datasets, satellite ephemerides) + **small-scale hardware prototype validation** (massive bonus! e.g., wall-clock runs on 4–8 Raspberry Pis / Jetsons / RTX nodes) |
| **2. End-to-End Overall Comparison** | Benchmark against 4–8 recent flagship systems (MobiCom / MobiSys / NSDI / TMC): **end-to-end latency (including P50/P90/P99 tail latency or CDF), throughput/token rate, peak memory, energy/thermal profile, task accuracy/success rate** | Benchmark against 5–8 classic + SOTA baselines (including theoretical upper bound / small-scale exhaustive optimum + classic heuristics + recent DRL/convex/FL SOTA): **objective utility, total latency, total energy, convergence rounds & wall-clock time, deadline violation rate** |
| **3. Micro-Benchmarks & Breakdown** | **Soul of TMC systems papers!** Stacked bar breakdown of end-to-end latency/energy (Compute vs. Comm vs. I/O Swapping vs. Scheduling Overhead) proving self-overhead is tiny (e.g., <5%), plus isolated module benchmarks | **Algorithm convergence curves + theoretical bound fit verification + solver runtime tables** (proving your BCD/heuristic solves in milliseconds—2–3 orders of magnitude faster than commercial solvers with <3% gap) |
| **4. Environmental Robustness & Stress Tests** | **Full-spectrum physical sweeps**: wireless sensing must test **distance, angle, NLOS occlusion, multi-person interference, cross-subject/cross-environment generalization, mobility speed**; on-device systems must test **heterogeneous devices, concurrent apps, sustained thermal throttling** | **Large-scale scalability & non-ideal perturbations**: sweep **user/UAV/edge node count, task arrival rate, bandwidth/compute heterogeneity, Non-IID Dirichlet $\alpha$, CSI estimation error variance, sudden node dropouts/failures** |
| **5. Ablation Study** | Toggle each system mechanism off one-by-one (`w/o Bitwidth Adaptation`, `w/o Preloading`, `w/o Replan`) to isolate individual impacts on latency, memory, and accuracy | Remove individual dimensions of joint optimization (fixed split point, static resource allocation, no priority matching, no diffusion policy head) to prove true net gains of cross-layer co-design |

---

## Part 3: Figure Construction & Empirical Vector Color Palettes from 48 Published PDFs

### 1. Empirical Figure Volume & Layout Statistics Across 220 Papers
- **Figure Count**: Median **10.0 figures** (mean 10.9, **golden zone 8–13 figures**, P10–P90: 6–17)—TMC relies heavily on multi-dimensional line plots, CDFs, and grouped bar charts to tell the full performance story!
- **Multi-Panel Rate**: **55.5%** use `(a)(b)(c)(d)` subfigure layouts;
- **Caption Length**: Median **30.3 words** (`Q1–Q3`: **26.6–34.0 words**)—concise and self-contained;
- **Undisputed Dominance of Fig. 1**: **51.8% (114/220 papers)** use **Fig. 1 as a system architecture / network topology / end-to-end workflow diagram**!

### 2. Building TMC's "7 Signature High-Scoring Figure Types"

| Recommended Slot | Figure Type | Corpus Frequency (220 Papers) | Flagship TMC Visual Principles |
| :---: | :--- | :---: | :--- |
| **Fig. 1** | **Mobile/Edge Network Topology OR End-to-End System Workflow** | **#1 Page-1 Pick in 114 papers** (534 total across corpus) | Must make **physical tiers** (cloud–edge–device / satellite–HAP–UAV–ground / radar–human–pipeline) and **data/control arrows** clear at first glance (strongly recommend circled step numbers `①→②→③` like `TypeFly`, or distinct solid/dashed forward/backward/aggregation arrows like `HSFL`). |
| **Fig. 2** | **Pilot Bottleneck Plot (Subculture A) OR Detailed System Architecture** | Core high-frequency slot | Subculture A places 2–3 side-by-side panels in Section II (e.g., memory footprint vs. latency breakdown bars) to nail down the pain point empirically; Subculture B presents iterative solver flowcharts or two-timescale timeline diagrams. |
| **Fig. 3–4** | **Real Testbed Photograph / Deployment Setup** | 82 figures (Subculture A standard!) | **Trust anchor for wireless sensing / robotics / O-RAN / edge hardware!** Overlay crisp vector callout boxes onto real photos (labeling hardware models, distance scale bars, antenna orientation, wiring)—never drop unlabeled messy desk snapshots! |
| **Fig. 5–6** | **Cumulative Distribution Function (CDF) & Convergence Curves** | 314 figures (convergence/perf) | **Mobile computing's most iconic statistical plot!** Means hide long tails in sensing error, latency, and rate; plot CDFs (x-axis: error/latency, y-axis: CDF `0→1`) with dotted horizontal markers for **P50 median and P90/P95 tail performance** for instant authority! |
| **Fig. 7–8** | **Grouped / Stacked Bar Charts (with Error Bars & Hatches)** | 617 figures (workhorse chart) | Compare latency breakdowns (Compute / Comm / I/O / Sync stacks) or ablations across devices/models/baselines; **pair distinct hatch patterns (`///`, `...`, `xxx`) + std error bars** so methods stay 100% distinguishable even in grayscale print! |
| **Fig. 9** | **Multi-Parameter Sensitivity & Scalability Curves** | **333 figures** | Sweep user count, task size, bandwidth, mobility speed, CSI error, or Lyapunov $V$ on x-axis against energy/latency/accuracy/utility on y-axis; arrange compactly in `1×3` or `2×2` grids. |
| **Fig. 10** | **Pareto Trade-Off Scatter Plot (Latency/Energy vs. Accuracy)** | 136 efficiency/scale plots | Plot comm/energy/latency on x-axis and accuracy/utility on y-axis, annotate a **"Better"** arrow toward the optimal corner, and highlight your method with a crimson five-point star on the Pareto frontier! |

---

### 3. Official Published Color Specifications Extracted from 48 Real IEEE TMC Vector PDFs (Empirical HEX Palettes)

Using low-level vector parsing directly on **48 IEEE TMC PDFs containing genuine vector graphics**, we extracted the highest-frequency fill and stroke colors. One clear principle emerges: **the refined aesthetic of flagship TMC figures comes from strict separation between "low-saturation pastel fills for architecture boxes" and "high-contrast classic scientific strokes for experimental curves"!**

#### Palette 1: System Topology & Architecture Box Fills (Empirical High-Frequency Fills from 48 PDFs)
| Visual Role | High-Frequency Fill HEX (with Paper Count in 48 PDFs) | Recommended Paired Border Stroke HEX | Typical TMC Architectural Usage |
| :--- | :---: | :---: | :--- |
| **Soft Peach** | **`#FCE4D4`** (16 papers, #1 overall!) | `#EC7C34` / `#C45C14` | **Your core innovation modules / scheduler-optimizer / key controller highlight** |
| **Soft Cream** | **`#FCF4CC`** (15 papers, #2 overall!) | `#FCC404` / `#C45C14` | Edge server nodes / cache tier / policy inference modules |
| **Soft Sky Blue** | **`#DCECF4`** (12 papers) | `#1C74B4` / `#0474BC` | Cloud / base station / PHY wireless link background containers |
| **Soft Academic Blue** | **`#DCE4F4`** (12 papers) | `#4474C4` / `#2C548C` | Mobile terminal / client device groups / standard data-flow modules |
| **Soft Mint Green** | **`#E4F4DC`** (11 papers) / `#C4E4B4` (8 papers) | `#048404` / `#2CA42C` / `#74AC44` | Sensing front-end / feature extraction / feedback & actuation loops |
| **Neutral Light Gray Dashed Container** | `#F5F6F8` | `#666666` (dashed) | Dashed grouping frames separating Cloud / Edge / End physical tiers |

#### Palette 2: High-Contrast Palette for Line Plots, CDFs & Grouped Bars (Empirical High-Frequency Strokes & Bars from 48 PDFs)
> **Visual Hierarchy Iron Rule**: Reserve the boldest **Deep Crimson (`#C40404` / `#D4242C`)** exclusively for **Your Method (`Ours`)** (`lw=2.2 pt`, solid line + filled circle/star marker), then assign baselines down the order below with distinct line styles (`--`, `-.`, `:`) and distinct markers (`s`, `^`, `D`, `v`) so plots look publication-grade in color and remain 100% readable in black-and-white print!

| Priority | Empirical High-Frequency HEX (Verified Across 48 PDFs) | Color Family Name | Visual Role Assignment |
| :---: | :---: | :--- | :--- |
| **1 (Primary Highlight)** | **`#C40404`** (11 Fill / 10 Stroke) or **`#D4242C`** (9 papers) | **Deep Crimson / Brick Red** | **Ours (Proposed Method — #1 visual focal point!)** |
| **2** | **`#1C74B4`** (11 Stroke / 10 Fill) or **`#4474C4`** (12 papers) | **Classic Academic Steel Blue** | Strongest SOTA Baseline 1 (or theoretical optimum reference) |
| **3** | **`#2CA42C`** (11 papers) or **`#048404`** (11 Stroke, tied #1!) | **Deep Emerald / Forest Green** | Strong Baseline 2 |
| **4** | **`#FC7C0C`** (10 papers) or **`#EC7C34`** (7 papers) | **Vibrant Warm Orange** | Baseline 3 |
| **5** | **`#9464BC`** (8 Fill & Stroke) | **Refined Academic Purple** | Baseline 4 |
| **6** | **`#FCC404`** (11 Fill / 10 Stroke; use `#D9A404` for thin lines) | **Amber Gold** | Baseline 5 / Highlighted region |
| **7** | **`#0474BC`** (9 papers) or **`#04B4F4`** (7 papers) | **Deep Ocean Cyan / Sky** | Baseline 6 |
| **8** | **`#8C544C`** (7 papers) / **`#2C548C`** (7 papers) / **`#142C54`** (5 papers) | **Muted Brown / Deep Navy** | Classic weak baseline / upper-lower bound dashed reference lines |

#### Reusable TMC-Ready Matplotlib Script (CDF + Error-Bar & Hatched Grouped Bar Chart)
```python
import numpy as np
import matplotlib.pyplot as plt

# 1. IEEE TMC two-column / single-column publication globals (48-PDF empirical palette)
plt.rcParams.update({
    "font.family": "serif",
    "font.serif": ["Times New Roman", "DejaVu Serif"],
    "mathtext.fontset": "stix",
    "font.size": 8.5,
    "axes.labelsize": 9.0,
    "axes.titlesize": 9.5,
    "xtick.labelsize": 8.0,
    "ytick.labelsize": 8.0,
    "legend.fontsize": 7.5,
    "axes.linewidth": 0.8,
    "grid.linestyle": "--",
    "grid.alpha": 0.25,
    "pdf.fonttype": 42,   # Ensures full TrueType font embedding in vector PDF (zero IEEE PDF eXpress errors)
    "ps.fonttype": 42,
})

TMC_COLORS = {
    "ours": "#C40404",       # Deep Crimson (Proposed Method highlight)
    "b1":   "#1C74B4",       # Classic Steel Blue
    "b2":   "#2CA42C",       # Forest Green
    "b3":   "#FC7C0C",       # Academic Orange
    "b4":   "#9464BC",       # Academic Purple
    "navy": "#142C54",       # Deep Navy reference line
}

# 2. Demo: Classic IEEE TMC dual-panel figure (two-column width 7.16 in, height 2.55 in)
# (a) End-to-end latency CDF + P90 tail marker; (b) Multi-device grouped bars + error bars + hatches
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(7.16, 2.55), dpi=300)

# --- (a) CDF Plot ---
x = np.linspace(10, 120, 200)
cdf_ours = 1 / (1 + np.exp(-(x - 32) / 6))
cdf_b1   = 1 / (1 + np.exp(-(x - 54) / 9))
cdf_b2   = 1 / (1 + np.exp(-(x - 76) / 11))

ax1.plot(x, cdf_ours, color=TMC_COLORS["ours"], lw=2.2, ls="-",  label="Ours")
ax1.plot(x, cdf_b1,   color=TMC_COLORS["b1"],   lw=1.5, ls="--", label="Baseline-1")
ax1.plot(x, cdf_b2,   color=TMC_COLORS["b2"],   lw=1.5, ls="-.", label="Baseline-2")
ax1.axhline(0.9, color=TMC_COLORS["navy"], lw=0.9, ls=":")
ax1.text(92, 0.92, "P90 Tail", fontsize=7.5, color=TMC_COLORS["navy"])
ax1.set_xlabel("End-to-End Latency (ms)")
ax1.set_ylabel("CDF")
ax1.set_ylim(0, 1.03)
ax1.grid(True)
ax1.legend(loc="lower right", frameon=True, framealpha=0.9)
ax1.set_title("(a) Latency CDF Comparison", y=-0.30)

# --- (b) Grouped Bar Chart with Error Bars & Hatches ---
devices = ["Jetson Nano", "Orin NX", "Smartphone"]
idx = np.arange(len(devices))
w = 0.24
ours_m, ours_s = [28.4, 14.2, 35.1], [1.6, 0.9, 2.1]
b1_m,   b1_s   = [52.0, 24.8, 66.5], [3.2, 1.8, 4.0]
b2_m,   b2_s   = [74.5, 36.1, 91.2], [4.5, 2.5, 5.2]

ax2.bar(idx - w, b2_m,   w, yerr=b2_s,   color="#DCECF4", edgecolor=TMC_COLORS["b2"], hatch="///", capsize=2.5, label="Baseline-2")
ax2.bar(idx,     b1_m,   w, yerr=b1_s,   color="#DCE4F4", edgecolor=TMC_COLORS["b1"], hatch="...", capsize=2.5, label="Baseline-1")
ax2.bar(idx + w, ours_m, w, yerr=ours_s, color="#FCE4D4", edgecolor=TMC_COLORS["ours"], lw=1.2, capsize=2.5, label="Ours")
ax2.set_xticks(idx)
ax2.set_xticklabels(devices)
ax2.set_ylabel("Energy per Task (mJ)")
ax2.grid(True, axis="y")
ax2.legend(loc="upper left", frameon=True, framealpha=0.9)
ax2.set_title("(b) Energy Across Edge Devices", y=-0.30)

plt.tight_layout()
plt.savefig("tmc_demo_fig.pdf", bbox_inches="tight")  # Always save as vector PDF!
```

---

## Part 4: Table Design Standards — Lean to 3 Tables, Every One Essential

Unlike vision/remote-sensing journals that frequently pack 7–9 dense tables, **IEEE TMC has a median of just 3.0 tables (mean 4.0, golden zone 2–5 tables)**! Multi-dimensional parameter sweeps go into line charts, CDFs, and bar charts, while tables are reserved for **high-density parameter summaries, testbed specs, and headline benchmark tables**.

### "Four Core Table Archetypes" Across 204 TMC Papers with Tables
1. **Notation Definitions or Simulation/System Parameter Tables (161 tables, e.g., `TMC_008 TABLE I: PARAMETER SETTING`, `TMC_016 TABLE I: SIMULATION PARAMETERS`)**:
   - Consolidate bandwidth, transmit power, CPU frequency, noise PSD, mobility speed, UAV altitude, and hyperparameters into a compact 2- or 4-column table, freeing body prose for crisp analysis!
2. **Hardware Testbed / Model / Benchmark Task Specification Tables (92 tables, e.g., `TMC_001 TABLE I: MoE models used in experiments`, `TMC_006 Table 1: Benchmark tasks`, `TMC_012 Table 1: main features and operational...`)**:
   - Document every testbed node (CPU/GPU/RAM/OS/power), model parameter count, or benchmark task category to ensure 100% reproducibility.
3. **Cross-Model / Cross-Scenario Quantitative Comparison & System Overhead Summary Tables (443 tables total: 216 quantitative comparisons + 227 overall results + 68 complexity/efficiency tables, e.g., `TMC_004 TABLE II/IV`, `TMC_010 TABLE I`)**:
   - Present **accuracy/utility + latency + communication/VRAM + complexity $O(\cdot)$** side-by-side. Although only 15.9% corpus-wide use bold/underline, 15.5% use `↑/↓` arrows, and 14.5% report `mean ± std`, in modern AI/edge-intelligence TMC papers **adding `↑/↓` direction arrows, bold best + underlined second-best, and multi-run `mean ± std` (or confidence intervals) looks noticeably more authoritative!**
4. **Core Component Ablation Tables (56 tables, e.g., `TMC_006 Table 3: with/without replan`, `TMC_010 TABLE II–IV`)**:
   - Isolate net performance gains and extra overhead for 2–3 core mechanisms.

> **IEEE TMC Table Formatting Iron Rules**: Use booktabs three-line tables (`\toprule / \midrule / \bottomrule`); place table titles **above the table**, centered in uppercase `TABLE I` followed by a line break and title (`TABLE I` / `SIMULATION PARAMETERS`); place units in parentheses in column headers (`Latency (ms) ↓`, `Energy (J) ↓`), never repeated inside data cells.

---

## Part 5: Discussion, Conclusion, and References

### 1. How to Write Discussion & Limitations Without Weakening Your Paper
- **Empirical Reality**: Only **11.9%** of TMC papers include a standalone `DISCUSSION` section; most integrate deeper mechanistic discussion at the end of `Evaluation` or note limitations briefly in `Conclusion` (`13.8%`).
- **When Should You Include a Standalone `Discussion` Section?** Whenever your system faces **practical deployment boundary conditions** (e.g., severe multipath/through-wall blockage in wireless sensing, long-context memory contention from background smartphone apps, Byzantine clients or extreme link outages in distributed algorithms, or protocol-standard compatibility), a crisp 300–500 word `Discussion & Limitations` wins tremendous respect from systems reviewers—proving you actually ran real hardware and hit real-world edge cases!
- **Never "Read Numbers Aloud" in Result Analysis**: Every paragraph discussing a figure or table must follow the four-step structure: **"Headline Verdict → Key Quantitative Gains (with %/×) → Underlying System/Mathematical Attribution → Boundary or Trade-Off Analysis"**.

### 2. Conclusion Golden Volume & Pitfall Rules (`n = 152`)
- **Exact Metrics**: Median **159.5 words** (mean 184.9, **golden zone 130–215 words**), median **7.0 sentences** (`Q1–Q3`: **5–9 sentences**).
- **High-Frequency Content**: **40.1%** present concrete, actionable **Future Work**, and **13.8%** candidly acknowledge current **Limitations**.
- **Core Drafting Rules (Never Copy-Paste the Abstract!)**:
  1. Use **simple past / present perfect tense** (`In this paper, we proposed / have designed...`) to summarize the mobile computing problem solved and your core architectural/theoretical contributions (3–4 sentences);
  2. Distill 1–2 sentences of **system-level or theoretical scientific insight** that transcend raw benchmark numbers (e.g., `TMC_003` highlighting how convergence bounds guide cross-layer optimization, or `TMC_001` highlighting how storage hierarchy + prefetching unlock real-time on-device sparse LLM inference);
  3. Close with 1–2 sentences on current boundaries and **technically concrete Future Work** (e.g., heterogeneous multi-device collaborative inference, online adaptation to non-stationary wireless environments, or large-scale 6G/O-RAN hardware-in-the-loop deployment).

### 3. References: Volume, Recency, and Flagship Venue Mix (`n = 217–220`)

| Reference Metric | P10 | Q1 | **Median (Sweet Spot)** | Mean | Q3 | P90 | Empirical Recommendation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total References** | 35 | **41** | **48.0** | 51.1 | **60** | 73 | **Golden Target: 45–60 references** (never <30, which looks under-surveyed, and no need to bloat past 100+) |
| **Last 3 Years Share** | 22.6% | **34.1%** | **44.8%** | 46.2% | **59.4%** | 69.9% | **Keep ≥40%!** Proves your work sits squarely on the 2024–2026 frontier |
| **Last 5 Years Share** | 43.9% | **54.5%** | **66.3%** | 65.4% | **77.1%** | 84.0% | **Keep ≥65%!** |

- **The "Flagship Journal + Top Conference Citation Portfolio" Favored by IEEE TMC Reviewers**:
  1. **Home-Venue Anchoring (8–15 refs)**: Accurately cite directly relevant papers published in ***IEEE Transactions on Mobile Computing (TMC)*** over the past 3 years, signaling natural fit with the TMC community;
  2. **Mobile Systems & Networking Flagship Conferences (10–18 refs)**: Balance **ACM MobiCom, MobiSys, SenSys, UbiComp/IMWUT, SIGCOMM, USENIX NSDI/OSDI/ATC** (Subculture A core) and **IEEE INFOCOM, ACM MobiHoc** (Subculture B core) as appropriate;
  3. **Sister Flagship Journals (10–15 refs)**: **IEEE/ACM ToN, IEEE JSAC, IEEE TWC, IEEE TCOM, IEEE IoT-J, IEEE TPDS**;
  4. **AI / Algorithmic Foundations (5–10 refs)**: When using LLMs / Diffusion / DRL / FL, cite foundational works from NeurIPS / ICML / ICLR / MLSys;
  5. **Zero-Tolerance IEEE Citation Formatting**: Number in order of appearance; format multiple citations as `[1], [2], [3]` or `[1]–[5]` (never `[1, 2, 3]` in IEEE style); never use `[12]` directly as a grammatical subject (write `Zhang et al. [12] proposed...`); and before submission, update every published `arXiv` preprint to its official journal/conference entry!
