# IEEE Transactions on Circuits and Systems for Artificial Intelligence (TCASAI): Journal Profile & 16-Paper Dual-Track Empirical Overview

> **Dual-Track Transparency Statement (Eliminating OA Selection Bias)**:
> 1. **Track 1 — Crossref 100% Unbiased Metadata Baseline**: Derived from all recent 2024–2026 published articles in TCASAI (**162 total**, auditing the latest **162** official bibliographic records including both subscription and OA papers) to anchor unbiased title length, colon usage, reference count, and topic frequencies.
> 2. **Track 2 — Legal OA Full-Text Structural Corpus**: Parsed from **16** lawfully accessible OA full-text PDFs (sources: `{'oa_arxiv': 14, 'oa_hal': 1, 'oa_repo': 1}`; years: `{'2024': 4, '2025': 3, '2026': 9}`). Aggregated statistics and manifests are preserved in ``corpus_stats/``.

---

## 1. Editorial DNA & Disciplinary Scope

### `#101` IEEE Transactions on Circuits and Systems for Artificial Intelligence (TCASAI) [Recent New Journal]
- **Positioning & Sponsoring Society**: Heavyweight new flagship for **AI-dedicated circuits and hardware systems**, spearheaded by IEEE CASS in partnership with CEDA, SSCS, CIS, and others, active (exceptionally high momentum, riding the wave of edge and cloud foundation-model chips).
- **Reviewer Taste in One Sentence**: Purpose-built for **"cross-layer algorithm–architecture–circuit–device co-design breakthroughs in AI hardware"**! Reviewers are fluent in both silicon circuits (SRAM/RRAM CIM, low-bit quantized arithmetic units, optical/neuromorphic circuits) and modern AI workloads (LLM Transformers, Diffusion, GNNs, SNNs, embodied AI), scrutinizing the **joint leap in real foundation-model/vision accuracy alongside chip energy efficiency (TOPS/W), throughput, and area efficiency**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Dedicated Circuits & Architectures for LLMs and Generative AI**: Compute-in-memory (CIM/PIM) macros overcoming the memory wall, hardware circuits for dynamic sparsity and KV-cache compression, and INT4/FP4/binary mixed-precision tensor cores.
  2. **Neuromorphic & Ultra-Low-Power Edge AI Chips**: Mixed-signal circuits for event-driven Spiking Neural Networks (SNNs), on-chip online learning/fine-tuning hardware circuits, and In-Sensor Computing chips.
  3. **AI Chip Reliability, Security & Automated Co-Design**: Hardware-algorithm joint training and verification resilient to non-ideal device drift (resistive conductance drift / ADC quantization noise).
- **Typical Writing Skeleton & Hard Evidence Currency**: 10–14 pages; hard currency consists of **a clear HW-SW co-design methodology + real tape-out measurements or advanced-node post-layout / FPGA prototype data (clock frequency, area, power, TOPS/W, TOPS/mm²) + accuracy degradation evaluation on real mainstream AI benchmarks + comprehensive comparison table against latest ISSCC/JSSC/TCAS-I AI chips**.
- **High-Frequency Rejection Red Lines**: (1) Pure software pruning/quantization algorithms completely devoid of circuit/hardware microarchitecture implementation and real PPA evaluation; (2) Testing only a toy MLP accelerator on MNIST/CIFAR-10, severely disconnected from modern AI workloads.
- **Sibling Routing**: For traditional non-AI analog/RF circuits, route to **TCAS-I**; for general digital VLSI and memory, route to **TVLSI**; for pure EDA algorithms, route to **TCAD**.

---

---

## 2. Dual-Track Calibration: Unbiased Crossref Baseline vs. 16-Paper OA Sample

| Calibration Metric | Unbiased Crossref Baseline (`n=162`) | Legal OA Full-Text Corpus (`n=16`) | Practical Takeaway |
| :--- | :---: | :---: | :--- |
| **Median Title Length** | **11.0 words** | 10.0 words | Anchor your title length to the unbiased baseline (`11.0` words) |
| **Colon-Style Title Rate** | **34.0%** | 68.8% | If OA > baseline, arXiv algorithm papers use branded acronyms more often |
| **Median Reference Count** | **43.0 refs** | 42.0 refs | Target the unbiased population median (`43.0` references) |
| **Recent CC-OA Share** | 4.3% | 100% Legal OA | Structural/formula/color metrics are stable; cross-check hardware vs. AI share via topics below |

**Top 15 Unbiased Recent Research Keywords (2024–2026 Crossref Population)**:
`intelligence` (28), `circuits` (27), `artificial` (27), `neural` (22), `accelerator` (18), `edge` (16), `learning` (15), `computing` (14), `network` (13), `table` (12), `contents` (12), `publication` (12), `information` (12), `issue` (12), `analog` (11)

---

## 3. Full-Text Quantitative Benchmarks (`n = 16`)

| Manuscript Element | Median / Prevalence | Golden IQR (Q1–Q3) | Actionable Benchmark |
| :--- | :---: | :---: | :--- |
| **Total Pages** | **13.0 pages** | 11.8–14.0 | Respect IEEE double-column page-charge thresholds |
| **Total Word Count** | **10145.5 words** | 8325.5–11323.8 | Keep high information density |
| **Title Words / Colon %** | **10.0w / 68.8%** | 8.0–13.2 | Align with unbiased baseline (11.0w, 34.0%) |
| **Abstract Words / Sentences** | **193.0w / 9.0s** | 184.5–241.5 | Code URL in abstract: **6.7%** |
| **Index Terms Count** | **5.0 terms** | 4.0–6.0 | Anchor to IEEE taxonomy; sort A–Z |
| **Standalone Related Work %** | **31.2%** | — | >55% -> dedicated Sec. II; <30% -> merge into Intro |
| **Standalone Discussion %** | **12.5%** | — | Low % -> embed insights in Results & Remarks |
| **Introduction Words** | **885.0 words** | 824.0–1311.0 | Longer when Related Work is merged |
| **Numbered Equations** | **7.0 eqs** | 4.5–15.5 | Mathematical formalization benchmark |
| **Theorem / Proof Prevalence** | **0.0% / 0.0%** | — | >50% indicates strong formal-theory expectation |
| **Algorithm / Complexity %** | **31.2% / 81.2%** | — | Provide `Algorithm 1` & explicit `Big-O` when high |
| **Figures / Tables** | **12.0 figs / 5.0 tabs** | Figs 9.5–16.0 · Tabs 3.0–6.5 | Distinguishes curve-driven vs. table-benchmark venues |
| **Ablation / Open-Code %** | **18.8% / 50.0%** | — | Key modern reviewer expectation |
| **Conclusion Words** | **161.0 words** | 119.5–317.5 | Concise synthesis + limitations & future scope |
| **Refs / Last-3yr / Last-5yr** | **42.0 / 37.8% / 60.0%** | 37.5–51.5 | Balance foundational classics with 3–5 yr frontier |

---

## 4. Complete 5-Book Suite Navigation
1. [`00_overview_and_corpus_stats.md`](./00_overview_and_corpus_stats.md) (this file)
2. [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
3. [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
4. [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
5. [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
