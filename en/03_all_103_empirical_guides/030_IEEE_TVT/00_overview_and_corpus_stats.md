# IEEE Transactions on Vehicular Technology (TVT): Journal Profile & 220-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TVT (**10,344 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **220** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 35, 'oa_arxiv': 185}`; years: `{'2024': 77, '2025': 68, '2026': 75}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#30` IEEE Transactions on Vehicular Technology (TVT)
- **Positioning & Sponsoring Society**: #1 flagship of the IEEE Vehicular Technology Society (VTS), active, high publication volume and fast review turnaround, spanning three pillars: **wireless mobile communications, vehicular networks / intelligent connected vehicle electronics, and rail/aviation mobile carriers**.
- **One-Sentence Reviewer Taste**: Although it accepts broad wireless communications, its core identity is **"mobile carriers and high-dynamics environments (High Mobility / Vehicular / UAV / Railway / Maritime)"**! Reviewers strongly value practicality and robustness under **high-speed Doppler, rapid topology changes, strict latency, and limited onboard compute**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Vehicular Networks (V2X) & Air-Ground Cooperative Communications**: URLLC vehicle-to-infrastructure comms, joint UAV relay trajectory and comms optimization, and high-Doppler channel estimation for high-speed rail / LEO satellites (OTFS / radar-aided beam tracking).
  2. **Sensing, Localization, and Cooperative Control for Connected Carriers**: Onboard mmWave/LiDAR cooperative perception, multi-vehicle platooning control, and vehicular edge offloading and compute routing.
  3. **Vehicular Power Electronics & Powertrain Management** (traditional VTS pillar): Wireless EV charging, onboard energy scheduling, and vehicle-to-grid (V2G) interaction.
- **Typical Writing Skeleton & Hard Evidence Currency**: 11–14 pages (plus short Correspondence papers); ~30% include a standalone Related Work, with comms papers styled like a streamlined TWC; experiments strongly emphasize **realistic mobility-dynamics parameters** (vehicle velocity, Doppler shift, road-topology SUMO simulation, 3GPP V2X channel models) alongside computational complexity and real-time evaluation.
- **Frequent Rejection Red Lines**: ① Slapping "in Vehicular Networks" onto a generic static-scene algorithm without modeling mobility, velocity, Doppler, or vehicle-dynamics constraints; ② Overly incremental tweaks.
- **Sibling Routing**: For pure advanced 6G theoretical optimization, go to **TWC**; for closed-loop autonomous driving planning/control, go to **TIV**; for macro road-network traffic scheduling, go to **TITS**; for EV electric drive and battery hardware, go to **TTE**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 220-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=220`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.5 words** | 11.0 words | Anchor your title length to the unbiased baseline (`11.5` words) |
| **Colon-Style Title Rate** | **28.0%** | 22.7% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **35.0 refs** | 37.0 refs | Target the unbiased population median (`35.0` references) |
| **Recent CC-OA Share** | 3.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`networks` (34), `learning` (25), `communication` (23), `joint` (19), `optimization` (18), `control` (18), `mimo` (15), `allocation` (15), `leo` (14), `vehicular` (13), `satellite` (13), `reinforcement` (13), `resource` (13), `network` (12), `wireless` (12)

---

## 3. Full-Text Quantitative Benchmarks (`n = 220`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 7.0–16.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9141.5 words** | 5405.8–11012.5 | Keep high information density |
| **Title Words / Colon %** | **11.0w / 22.7%** | 9.0–12.0 | Align with unbiased baseline (11.5w, 28.0%) |
| **Abstract Words / Sentences** | **180.0w / 7.0s** | 154.5–212.5 | Code URL in abstract: **4.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **16.3%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **7.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1196.0 words** | 877.5–1529.8 | Longer when Related Work is merged |
| **Numbered Equations** | **26.0 eqs** | 14.0–41.8 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **30.9% / 25.9%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **48.2% / 72.3%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **8.0 figs / 2.0 tabs** | Figs 5.0–11.0 · Tabs 1.0–3.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **6.4% / 12.7%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **168.0 words** | 117.0–243.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **37.0 / 41.5% / 61.7%** | 22.0–46.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
