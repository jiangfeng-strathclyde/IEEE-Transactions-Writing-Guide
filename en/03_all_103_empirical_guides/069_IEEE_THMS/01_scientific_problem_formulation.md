# IEEE Transactions on Human-Machine Systems (THMS): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with THMS's empirical review DNA below.

---

## 1. THMS Editorial Taste & High-Hit Problem Paradigms

### `#69` IEEE Transactions on Human-Machine Systems (THMS)
- **Positioning & Sponsoring Society**: One of the three core pillars of IEEE SMCS (successor to *IEEE TSMC-Part C*, carrying the orthodox legacy of human factors and interactive systems); active. It is the **authoritative flagship for human-in-the-loop (HITL) engineering and human-machine teaming**.
- **Reviewer Mindset in One Sentence**: **"Without genuine 'Human' participation and measurement, it is absolutely not a THMS paper!"** Reviewers scrutinize **interaction interfaces, dynamic trust calibration, human cognitive workload, situational awareness, shared autonomy allocation, and task performance**. Nearly 90%+ of empirical papers require a rigorous **human-subjects controlled experiment**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Human-Machine Co-Driving, Multi-UAV Supervision & Shared Control**: Emergency takeover interaction design in L2/L3 autonomous driving, dynamic autonomy switching, and transparency interfaces for single-operator multi-robot swarm supervision.
  2. **Real-Time Human State Sensing & Adaptive Teaming**: Monitoring operator fatigue, distraction, and cognitive overload via eye-tracking/EEG/heart-rate variability, plus AI explanation strategies for calibrating over-trust or distrust.
  3. **Augmented Interaction & Assistive Wearable Ergonomics**: AR-guided industrial assembly, human-factors interfaces compensating for teleoperation latency, and assistive human-machine interfaces for elderly or disabled users.
- **Typical Writing Skeleton & Hard Currency**: 10–13 pages. Hard currency: **rigorous within-subjects/between-subjects experimental design (IRB approval, statistically powered sample size, Latin-square counterbalancing) + objective task performance (success rate, reaction time, error) + standard subjective human-factors scales (NASA-TLX cognitive load, SUS usability, trust scales) + rigorous ANOVA/mixed-effects modeling with post-hoc tests**.
- **High-Frequency Rejection Red Lines**: (1) **Only machine-side algorithmic simulation across the entire paper with zero real human-subjects experiments** (the #1 fatal flaw—almost instant rejection!); (2) Casually testing 3–5 lab mates with underpowered sample sizes and flawed statistical tests; (3) Neglecting discussion of human psychological and behavioral mechanisms.
- **Near-Neighbor Routing**: For haptic force-feedback hardware and psychophysics, route to **ToH**; for visualization and graphical UIs, route to **TVCG**; for clinical neurorehabilitation patients, route to **TNSRE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for THMS

1. **Formalization Fit**: Median equations = **8.5**, Theorem/Lemma prevalence = **0.0%**, Algorithm pseudocode = **5.6%**, Complexity analysis = **13.9%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **9.0 figures** and **3.0 tables**, Ablation = **5.6%**, Open-source code = **30.6%**. Have you prepared the make-or-break evidence required by THMS reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **THMS** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
