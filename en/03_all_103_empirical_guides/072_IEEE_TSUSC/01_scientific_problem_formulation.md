# IEEE Transactions on Sustainable Computing (TSUSC): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TSUSC's empirical review DNA below.

---

## 1. TSUSC Editorial Taste & High-Hit Problem Paradigms

### `#72` IEEE Transactions on Sustainable Computing (TSUSC)
- **Positioning & Sponsoring Society**: Core flagship for sustainable computing founded by the IEEE Computer Society (active), directly addressing the global AI compute energy crisis and carbon-neutrality mandates.
- **Reviewer Taste in One Sentence**: Elevates **"energy efficiency, carbon footprint (both operational carbon and hardware embodied carbon), thermal management, and e-waste lifecycle"** to first-class citizens equal to or above raw computational performance!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Carbon-Aware Data Centers & Green AI Scheduling**: Dynamic scheduling of LLM training/inference jobs coupled with spatiotemporal grid carbon intensity and wind/solar forecasts, alongside DVFS and liquid cooling / waste-heat recovery co-optimization.
  2. **Low-Carbon Hardware Architectures & Embodied Carbon Optimization**: Lifetime extension and reuse of aging heterogeneous servers, Chiplet manufacturing embodied-carbon modeling, and batteryless intermittent computing for edge/IoT.
  3. **Green Software Engineering & Energy Benchmarks**: Quantifying real joule-level energy and carbon trade-offs across algorithms, programming languages, model compression, and data pipelines.
- **Typical Writing Skeleton & Hard-Currency Evidence**: 11–14 pages; hard currency requires **real hardware power/temperature measurements (RAPL, NVML, external power meters) + simulations or field tests driven by real grid carbon-intensity databases (Electricity Maps / WattTime) + crisp "Energy/Carbon vs. Performance/Tail-Latency" Pareto frontier plots**.
- **High-Frequency Rejection Red Lines**: (1) Slapping a "Sustainable" title onto ordinary energy-saving scheduling without accurate hardware power/thermal/carbon models or real energy/carbon-intensity data; (2) Ignoring cooling power overhead (PUE) or performance degradation penalties.
- **Sibling Routing**: Green cellular base stations & communication networks → **TGCN**; renewable power grid dispatch → **TSTE**; standard cloud performance scheduling → **TCC**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for TSUSC

1. **Formalization Fit**: Median equations = **16.0**, Theorem/Lemma prevalence = **12.0%**, Algorithm pseudocode = **44.0%**, Complexity analysis = **76.0%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **8.0 figures** and **5.0 tables**, Ablation = **4.0%**, Open-source code = **44.0%**. Have you prepared the make-or-break evidence required by TSUSC reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TSUSC** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
