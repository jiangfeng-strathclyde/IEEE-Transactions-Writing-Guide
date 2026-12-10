# IEEE Transactions on Radar Systems (TRS): Journal Profile & 32-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TRS (**367 total**, auditing the latest **367** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **32** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 18, 'oa_hal': 6, 'oa_repo': 8}`; years: `{'2023': 5, '2024': 9, '2025': 8, '2026': 10}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#104` IEEE Transactions on Radar Systems (TRS) [Recent Flagship Launch]
- **Positioning & Sponsoring Society**: A major new **dedicated radar systems flagship** recently launched by IEEE AESS jointly with GRSS, SPS, MTT-S, AP-S, and partner societies; active (rapidly growing into the central authoritative venue for radar engineering).
- **Reviewer Taste in One Sentence**: Created specifically to solve the fragmentation of radar papers across TAES, TSP, TGRS, and TMTT—TRS reviewers look for **"a complete radar-system perspective"**: RF front-end/array architecture, waveform and resource scheduling, clutter/jamming countermeasures, cognitive and ISAC radar, with an **overwhelming preference for real measured echoes from physical radar hardware**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Next-generation & cognitive radar systems**: MIMO radar, distributed coherent radar, millimeter-wave / automotive 4D imaging radar, passive bistatic radar, and quantum/photonic radar.
  2. **Anti-jamming & clutter suppression in complex EM environments**: Mainlobe/sidelobe smart-jamming recognition and suppression, non-Gaussian statistical modeling of sea/ground clutter, and detection of weak slow-moving targets (e.g., UAVs).
  3. **Radar-centric Integrated Sensing and Communications (ISAC)**: Joint waveform design and radar imaging validation accounting for real hardware nonlinearities, phase noise, and synchronization errors.
- **Typical Structure & Empirical Evidence Currency**: 10–14 pages; Section II jumps directly into the radar echo signal model and system architecture block diagram. Core evidence currency: **crisp Range-Doppler (RD) maps / range-azimuth heatmaps + detection probability / false-alarm rate / SINR improvement-factor curves + outdoor field or anechoic-chamber measured radar echoes (photos of the radar hardware and test site provide a major boost)**.
- **High-Frequency Rejection Red Lines**: ① Paper-only optimization detached from physical radar constraints (e.g., assuming infinite dynamic range, zero clutter, or ideal point targets); ② Generic image-processing methods disconnected from the radar system itself; ③ Omitting a system-level parameter table (carrier frequency, bandwidth, PRF, transmit power, array aperture).
- **Sibling Routing**: Pure mathematical CRB/estimation theorems without hardware system emphasis → **TSP**; spaceborne SAR Earth-surface interpretation → **TGRS**; integrated radar + aerospace navigation systems → **TAES**; pure RF/antenna front-end components → **TMTT / TAP**.

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 32-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=367`) | Legal OA Full-Text Corpus (`n=32`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **15.3%** | 25.0% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **40.0 refs** | 39.5 refs | Target the unbiased population median (`40.0` references) |
| **Recent CC-OA Share** | 12.8% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`radar` (203), `detection` (50), `estimation` (48), `target` (40), `imaging` (36), `mimo` (32), `recognition` (24), `sar` (24), `automotive` (24), `learning` (23), `radars` (23), `joint` (22), `fmcw` (21), `doppler` (21), `targets` (20)

---

## 3. Full-Text Quantitative Benchmarks (`n = 32`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **14.0 pages** | 12.0–16.2 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **9251.5 words** | 7604.0–11666.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 25.0%** | 8.0–12.0 | Align with unbiased baseline (11.0w, 15.3%) |
| **Abstract Words / Sentences** | **180.5w / 7.5s** | 155.5–227.2 | Code URL in abstract: **3.1%** |
| **Index Terms Count** | **5.0 terms** | 4.2–6.8 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **15.6%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **21.9%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **1138.0 words** | 888.0–1281.5 | Longer when Related Work is merged |
| **Numbered Equations** | **23.0 eqs** | 13.5–34.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **9.4% / 3.1%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **37.5% / 59.4%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **11.0 figs / 3.0 tabs** | Figs 9.8–14.0 · Tabs 1.5–3.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **12.5% / 15.6%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **380.0 words** | 199.8–554.2 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **39.5 / 34.4% / 46.8%** | 31.8–54.2 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
