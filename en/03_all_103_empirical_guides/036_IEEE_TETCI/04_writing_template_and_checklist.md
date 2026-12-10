# IEEE TETCI Fill-in-the-Blank Writing Template & 15-Point Pre-Submission Checklist

---

## 1. Ready-to-Use LaTeX & Structural Skeleton (Calibrated to TETCI)

```latex
% Target: IEEE Transactions on Emerging Topics in Computational Intelligence (TETCI) | Target Pages: ~14.0 | Target Refs: ~50.0
\title{[Target ~10.0 words; Colon Rate 25.5% — State Core Mechanism & Domain Constraint]}

\begin{abstract}
% Target: ~203.5 words, ~9.0 sentences
[S1: Importance of the domain problem within TETCI's scope.]
[S2-S3: Existing SOTA methods suffer from <specific physical/mathematical/system bottleneck> due to <root cause>.]
[S4: In this paper, we propose <Method>, which overcomes this bottleneck via <core insight>.]
[S5-S6: Specifically, we formulate <model/problem> and develop <Module/Algorithm 1 & 2>, achieving <theoretical/structural guarantee>.]
[S7-S8: Extensive experiments/simulations/measurements on <benchmarks/testbed> demonstrate that <Method> outperforms SOTA baselines by <key metrics>.]
\end{abstract}

\begin{IEEEkeywords}
% Target: ~5.0 terms, sorted A-Z
[Domain], [Core Task], [Core Mechanism], [Key Property], [Validation Paradigm]
\end{IEEEkeywords}
```

### Section Skeleton
```markdown
## I. INTRODUCTION (Target ~1124.0 words)
- Para 1: High-stakes real-world / scientific motivation anchored in TETCI
- Para 2: Concise critical synthesis of existing SOTA approaches
- Para 3: Root-cause diagnosis of the fundamental failure mode / trade-off
- Para 4: High-level overview of our principled solution (1-to-1 mapped to Para 3)
- Para 5: 3–4 crisp bulleted Contributions (+ Notation & Organization if theory-heavy)

## II. RELATED WORK
- Subsection A: [Paradigm 1 — Strengths & Root Limitation]
- Subsection B: [Paradigm 2 — Strengths & Root Limitation]
- Positioning Summary: [Exact gap bridged by this paper]

## III. SYSTEM / PROBLEM FORMULATION & METHODOLOGY
- Empirical Targets: ~13.0 Equations | Theorems/Proofs: 11.3%/8.5% | Algorithm: 52.1% | Complexity: 62.0%

## IV. EXPERIMENTS / SIMULATIONS / HARDWARE VALIDATION
- Empirical Targets: ~7.0 Figures, ~5.0 Tables | Ablation: 33.8% | Open Code: 46.5%
- Subsections: Setup & SOTA Baselines -> Main Quantitative/Physical Comparison -> Ablation & Sensitivity -> Mechanism / Real-World Validation -> Complexity & Failure Cases

## V. CONCLUSION (Target ~218.0 words)
- Core insight + verified quantitative boundary + honest limitations & future directions
```

---

## 2. 15-Point Pre-Submission Reviewer Self-Audit for TETCI

- [ ] **1. Exact Scope Fit**: Title, abstract, and Intro Para 1 align 100% with **TETCI** rather than a look-alike sister journal.
- [ ] **2. Verifiable Pain Point**: Motivation is backed by literature, physical/mathematical analysis, or failure diagnostics—not ad-hoc stitching.
- [ ] **3. 1-to-1 Logical Closure**: Every listed contribution maps directly to a dedicated method component and a dedicated experimental validation.
- [ ] **4. Title & Abstract Calibration**: Title length near `10.0` words (colon rate `25.5%`); abstract near `203.5` words with concrete quantitative gains.
- [ ] **5. Related Work Placement**: Matches TETCI's `56.7%` standalone Related Work norm.
- [ ] **6. Mathematical / Physical Rigor**: Equation density (`~13.0`), proofs (`11.3%`), pseudocode (`52.1%`), and complexity (`62.0%`) meet venue expectations.
- [ ] **7. Contemporary SOTA Baselines**: Includes strongest 1–2 year SOTA from TETCI and top sister venues.
- [ ] **8. Make-or-Break Evidence**: Hardware/prototype waveforms, reference instrumentation, patient-level splits, or tight theoretical bounds are included where required.
- [ ] **9. Statistical Robustness**: Reports `mean ± std`, confidence intervals, or significance tests rather than single lucky seeds.
- [ ] **10. Complete Ablation & Sensitivity**: Isolates every core component (venue ablation rate `33.8%`) and key hyperparameters.
- [ ] **11. Runtime & Resource Transparency**: Reports `Big-O` complexity and wall-clock latency/memory/hardware overhead.
- [ ] **12. Publication-Grade Vector Figures**: Uses clean vector PDFs with TETCI's color DNA, readable fonts, and self-contained captions.
- [ ] **13. Four-Step Result Discussion**: Every main table/figure follows "Claim -> Exact Data -> Causal Mechanism -> Boundary Condition".
- [ ] **14. Reference Volume & Recency**: Total references near `50.0`, with ~`53.5%` from the last 5 years and zero hallucinated citations.
- [ ] **15. Honest Limitations & Reproducibility**: Clearly states limitations and provides reproducible setup or code repository (venue rate `46.5%`).
