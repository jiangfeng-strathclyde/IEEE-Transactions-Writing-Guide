# IEEE Transactions on Neural Systems and Rehabilitation Engineering (TNSRE): Journal Profile & 83-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TNSRE (**2,346 total**, auditing the latest **200** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **83** lawfully accessible OA full-text PDFs (sources: `{'oa_hal': 30, 'oa_arxiv': 39, 'oa_repo': 14}`; years: `{'2017': 7, '2018': 6, '2019': 5, '2020': 6, '2021': 11, '2022': 4, '2023': 3, '2024': 7, '2025': 7, '2026': 27}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#51` IEEE Transactions on Neural Systems and Rehabilitation Engineering (TNSRE)
- **Positioning & Sponsoring Societies**: Sponsored by IEEE EMBS; the **undisputed global #1 flagship in neural engineering, brain-computer interfaces (BCI), and rehabilitation engineering**; active and in good standing.
- **Reviewer Taste in One Sentence**: **"Neural mechanisms + closed-loop decoding/modulation algorithms + real human (especially stroke / spinal cord injury / amputee patient) experimental validation"**! Purely black-box classification papers that treat EEG as generic time series fed into deep learning will not fly; authors must articulate neuro-electrophysiological meaning (e.g., ERD/ERS, brain region topology, muscle synergy) and real rehabilitation or closed-loop control gains!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Invasive & Non-Invasive Brain-Computer Interfaces (BCI)**: Addressing cross-day/cross-subject non-stationary drift in EEG/ECoG/cortical microelectrodes, few-shot calibration transfer decoding, and high-efficiency online closed-loop SSVEP / motor imagery / speech-BCI spelling and control.
  2. **Rehabilitation Robots, Exoskeletons & Intelligent Prosthetic Control**: Continuous joint torque and motion intent decoding based on sEMG/EEG fusion, and assist-as-needed compliant human-robot interaction control.
  3. **Neuromodulation & Quantitative Rehabilitation Assessment**: Closed-loop modulation via transcranial magnetic/electrical stimulation (TMS/tDCS), functional electrical stimulation (FES), and deep brain stimulation (DBS), validated with quantitative clinical rehabilitation functional metrics.
- **Typical Writing Skeleton & Evidence Hard Currency**: 9–12 pages; hard currency consists of **formal IRB ethics approval and human subject demographic tables + strict cross-subject (LOSO) or online real-time closed-loop experiments (never rely solely on offline k-fold shuffling!) + information transfer rate (ITR) / response latency / clinical kinematic and EMG metrics + topographic brain map (Topomap) neurophysiological interpretability validation**.
- **High-Frequency Rejection Red Lines**: ① **Fine-tuning black-box networks solely on aging public offline BCI Competition datasets** (lacks cross-session/online closed-loop validation and neurophysiological insight; very hard to pass review); ② Rehabilitation exoskeleton papers with simulation only and no real human wearing trials.
- **Sibling Routing**: Surgical/interventional robotic mechanisms go to **TMRB**; ultra-low-power implantable neural chip tape-outs go to **TBioCAS**; affective/psychological EEG goes to **TAFFC**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 83-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=200`) | Legal OA Full-Text Corpus (`n=83`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **13.0 words** | 13.0 words | Anchor your title length to the unbiased baseline (`13.0` words) |
| **Colon-Style Title Rate** | **26.0%** | 30.1% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **48.0 refs** | 44.0 refs | Target the unbiased population median (`48.0` references) |
| **Recent CC-OA Share** | 100.0% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`stimulation` (22), `during` (22), `control` (20), `learning` (20), `gait` (19), `brain` (19), `motor` (17), `rehabilitation` (16), `stroke` (15), `eeg` (13), `assessment` (13), `neural` (12), `ankle` (12), `effects` (11), `assistance` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 83`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **12.0 pages** | 11.0–13.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **8276.0 words** | 7272.5–9698.5 | Keep high information density |
| **Title Words / Colon %** | **13.0w / 30.1%** | 10.0–15.0 | Align with unbiased baseline (13.0w, 26.0%) |
| **Abstract Words / Sentences** | **202.0w / 8.0s** | 175.0–257.0 | Code URL in abstract: **7.8%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **12.7%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **86.1%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **926.0 words** | 755.5–1195.0 | Longer when Related Work is merged |
| **Numbered Equations** | **8.0 eqs** | 3.2–15.0 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **1.2% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **14.5% / 32.5%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **7.0 figs / 3.0 tabs** | Figs 5.0–9.0 · Tabs 2.0–5.0 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **12.0% / 22.9%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **189.0 words** | 148.0–277.0 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **44.0 / 26.4% / 42.1%** | 39.0–55.0 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
