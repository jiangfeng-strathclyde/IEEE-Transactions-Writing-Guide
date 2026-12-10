# IEEE TKDE Panoramic Profile and Empirical Overview of 220 Recent Full-Text Papers

> **Corpus Provenance and Transparency Statement**: All conclusions in this folder are derived from **220 full-text PDFs of *IEEE Transactions on Knowledge and Data Engineering* (IEEE TKDE)** actually ingested and verified in ``papers/`` *(omitted in the public release)* (comprising **3** officially typeset IEEE Xplore final-issue PDFs copied locally + **217** published TKDE full-text PDFs automatically retrieved and verified via OpenAlex / arXiv). Among them, **ultra-recent papers from 2024–2026 account for 98.6% (217/220 papers)** (98 from 2026, 112 from 2025, 7 from 2024, and 3 from 2020–2023). All raw per-paper data, bibliography manifests, and statistical JSON/CSV files are stored under the shared `corpus_stats/` directory (located in the mirrored Chinese folder `docs/zh/venues/ieee_transactions/flagship_9_deep_dive/02_IEEE_TKDE/corpus_stats/`) for verification at any time.

---

## 1. First Impressions for Outsiders: What Kind of Top-Tier Journal Is IEEE TKDE?

*IEEE Transactions on Knowledge and Data Engineering* (abbreviated **IEEE TKDE**; CCF Class-A journal, CAS Zone-1 TOP, and the flagship journal of the IEEE Computer Society) is one of the most authoritative comprehensive top-tier venues worldwide in **Data Mining, Knowledge Engineering & Knowledge Graphs (KG), Recommender Systems, Graph Learning, Time Series Analysis, Database Systems & Efficient Query Indexing, and LLM-for-Data Intelligence**.

If we summarize the core taste of IEEE TKDE reviewers in a single sentence for a complete outsider:

> **TKDE is neither like pure theoretical mathematics journals that care only about "abstract theorems detached from real data scale," nor like certain engineering-application venues that tolerate "haphazardly stitched networks chasing single small-dataset scores"; what TKDE values most is: "a formulation anchored in real-world large-scale data/knowledge/system structural pain points (sparsity, heterogeneity, long-tail cold start, distribution drift, non-stationarity, scalability bottlenecks) + a rigorously formalized methodology with algorithmic/complexity (and even theoretical) guarantees + solid multi-dataset empirical validation driven by explicit research questions (RQ1–RQ4)."**

### The Iron Rule of TKDE's "14-Page Classic Budget" Before Submission
- **Golden Length for a Regular Paper**: IEEE TKDE officially enforces a classic **14-page double-column budget** for regular manuscripts (exceeding this typically incurs overlength page charges or strict page limits; the median across our 220-paper corpus falls precisely at **14.0 pages**!).
- **Why Are the Mean (16.5 pages) and Q3 (20.0 pages) Higher Than the Median?**: Because IEEE TKDE is also renowned for publishing high-impact **flagship Survey / Roadmap Papers (typically 20–34 pages, with 150–268 references)** (such as `TKDE_215` LLMs+KGs Roadmap at 28 pages, `TKDE_005` MoE Survey at 29 pages, `TKDE_008` Deep GAD Survey at 25 pages, and `TKDE_216` VFL Survey at 44 pages in our corpus), and some arXiv preprints include lengthy technical appendices.
- **Takeaway for Regular Research Paper Authors**: When writing a regular research paper, strictly target **12–14 double-column pages (approximately 9,800–13,000 words)** including references—every inch of space is precious, so **deliver dense formal definitions, algorithmic complexity, and RQ-driven empirical evidence on every page, with zero fluff!**

---

## 2. Deep-Reading Discovery: Two Core Writing Sub-Tracks (+1 Flagship Survey Track) Within IEEE TKDE

Many first-time TKDE authors follow a subfield paradigm that does not match their manuscript type, only to be criticized by reviewers for "lacking theoretical/complexity analysis" or "having overly thin experimental dimensions." Before drafting or revising, confirm which track within TKDE your paper belongs to:

| Comparison Dimension | Track A: Data Mining / Recommender Systems / GNNs / Time Series / LLM-for-Data (~70%–75% in recent years) | Track B: Database Systems / Query Indexing / Streaming Graph Algorithms / Trajectory & Data Management (~25%–30% in recent years) | (Reference) Flagship Survey / Roadmap Track |
| :--- | :--- | :--- | :--- |
| **Typical Research Topics** | Graph Neural Networks (37 papers), Recommender Systems (35 papers), LLMs & Knowledge Graphs (20 papers), Privacy Protection & Federated/Unlearning (12 papers), Time Series & Traffic Forecasting (16 papers), Anomaly Detection, Domain Adaptation/OOD | Graph theory & streaming graph counting/community search algorithms (17 papers), Database query optimization & hybrid vector indexing (7 papers), Trajectory & data management (7 papers), Real-time data-stream concept drift detection | LLM+KG, LLMRec, MoE, Heterophilic GNN, Deep GAD, Text-to-SQL, Medical LLM, Dynamic GNN, Deep Graph Clustering, etc. |
| **Typical Title Style** | Strongly prefers **`ModelAcronym: Functional Description`** (e.g., `CoLLM: ...`, `TokenRec: ...`, `FairDgcl: ...`) or **`Method for Task`** (e.g., `Dual Test-Time Training for Out-of-Distribution Recommender System`) | Prefers **`System/IndexAcronym: Mechanism`** (e.g., `STABLE: Efficient Hybrid Nearest Neighbor Search...`) or **directly naming the algorithmic problem and constraints** (e.g., `Counting Butterflies Over Streaming Bipartite Graphs With Duplicate Edges`) | Classic **`Topic: A Survey / A Roadmap / Taxonomy, Challenge...`** (e.g., `Unifying Large Language Models and Knowledge Graphs: A Roadmap`) |
| **Related Work Placement** | **Dual-standard landscape**: roughly half place it in **`Section 2 Related Work`**, while another large group follows KDD/WWW tradition and places it in **`Section 5/6 Related Work` (immediately before Conclusion!)** | Also very commonly uses **`Section 2 Problem Definition → ... → Related Work (end of paper) → Conclusion`**, or a concise Section 2 | Entire paper organized section-by-section around a multi-dimensional Taxonomy, often without a standalone traditional Related Work section |
| **Core Methodological Hard Metrics** | Clear `Problem Formulation` + **Notation Summary Table (Table I)** + **10–21 core equations** + **Algorithm pseudocode (nearly 60%)** + **Big-O time/space complexity analysis (70%)**; ~20% include convergence/error-bound/fairness theorems | **Very high proportion with exact/approximate algorithm pseudocode (often 2–6 Algorithm boxes)** + **rigorous unbiasedness/variance-bound/correctness/approximation-ratio theorems and full proofs (Theorem/Lemma/Proof)** + fine-grained memory and time complexity derivations | Formal unified framework definition + multi-dimensional systematic Taxonomy Figure + large open-source code/benchmark comparison tables |
| **Signature Validation Paradigm** | **Signature `RQ1 / RQ2 / RQ3 / RQ4` research-question-driven structure**: main performance comparison (3–6 real datasets) + ablation + efficiency/scalability + hyperparameter sensitivity + case study/visualization + **statistical significance testing (t-test/Wilcoxon, `*`)** | **Scalability, Throughput, Query Latency, Memory Usage, and empirical approximation error/variance**, spanning 5–11 real ultra-large-scale datasets/graph streams | Unified re-benchmarking or systematic synthesis covering 150–268 papers and an open-problems roadmap |
| **Open-Source Code Habit** | Very high (62.3% across the full corpus include a GitHub link: 24.8% directly in the final sentence of the Abstract, the rest in an Introduction footnote or Experimental Setup) | Very high (algorithm/database system papers routinely provide open-source C++/Python reproduction repos in the Introduction or Experiments) | Almost all provide a continuously updated `Awesome-XXX` GitHub resource repo link |

---

## 3. Master Quantitative Benchmark Table of 220 IEEE TKDE Full-Text Papers (For Direct Calibration)

All metrics below come from automated parsing statistics of the 220 verified IEEE TKDE full-text papers in this directory (**Q1–Q3 represents the core "golden comfort zone," and P10–P90 represents the normal range covering 80% of papers**):

| Paper Element | Valid Sample `n` | Median | Mean | Golden Zone (Q1–Q3) | Normal Range (P10–P90) | Key Empirical Patterns & Calibration Advice |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Total Pages** | 220 | **14.0 pages** | 16.5 pages | **13–20 pages** | 12–24.1 pages | **Precisely hits TKDE's classic 14-page regular budget!** Regular papers should target **12–14 pages**; surveys are typically 20–34 pages |
| **Total English Words** | 220 | **11,103.5 words** | 12,378.0 words | **9,828–13,407 words** | 8,544–18,466 words | Higher information density than TGRS (median 9,838 words); **~10,000–13,000 words** is standard regular-paper volume |
| **Title Word Count** | 220 | **10.0 words** | 9.6 words | **8–11 words** | 6–13 words | **52.7% use a colon**; concise and punchy, slightly shorter than TGRS (median 11 words); **8–12 words** is cleanest |
| **Abstract Word Count** | 218 | **200.0 words** | 206.0 words | **178–229 words** | 152–256 words | **Lands dead center at 200 words!** IEEE CS officially recommends 150–250 words; golden bullseye is **180–230 words** |
| **Abstract Sentence Count** | 218 | **9.0 sentences** | 9.2 sentences | **8–10 sentences** | 7–11.3 sentences | ~21–24 words per sentence; **24.8%** attach a code link in the final sentence; only **1.8%** pack dense decimal metrics |
| **Index Terms Count** | 183 | **4.0 terms** | 4.2 terms | **3–5 terms** | 3–5 terms | **4–5 terms** is the gold standard; IEEE CS style typically combines broad domain + core task + key techniques |
| **Top-Level Sections** | 149 | **7.0 sections** | 7.4 sections | **6–8 sections** | 6–10 sections | **80.5% have a standalone Related Work** (split into "front-placed Section 2" and "rear-placed before Conclusion"); **18.8%** have a standalone Discussion |
| **Introduction Word Count** | 219 | **1,429.0 words** | 1,460.2 words | **1,061–1,708 words** | 900–1,827 words | Noticeably meatier than TGRS (median 1,429 words)! **53.0%** use an explicit bulleted list for contributions (3–4 bullets account for **69.0%**); only **11.9%** write a "paper organization roadmap paragraph" |
| **Numbered Equations** | 206 | **15.0** | 17.0 | **9–21** | 5–29 | Rigorous mathematical formalization is hard currency; golden zone is **10–21 equations** |
| **Algorithm Pseudocode Coverage** | 220 | — | **58.2%** | — | — | **One of TKDE's signature hallmarks!** Nearly 60% of papers include clearly structured pseudocode blocks |
| **Theorem / Lemma / Proof** | 220 | **2.0** (when present) | **23.2% / 22.7%** | **1–5** (when present) | 1–7 | **Nearly 1/4 of papers contain formal theorems and proofs** (a strong bonus for Track B algorithms and theory-oriented Track A papers!) |
| **Complexity Analysis (Big-O) Coverage** | 220 | — | **70.0%** | — | — | **TKDE's signature hard threshold!** 70% of papers explicitly derive time/space complexity $O(\cdot)$ |
| **Number of Figures** | 219 | **7.0** | 8.5 | **6–10** | 4–14 | **43.4%** contain multi-panel subfigures `(a)(b)(c)`; median Caption is **32.0 words** (Q1–Q3: 28.2–35.3 words) |
| **Number of Tables** | 217 | **6.0** | 6.5 | **4–8** | 2–11 | **52.7%** bold/underline best/runner-up; **25.5%** report `mean ± std`; **20.5%** mark `↑/↓`; **17.7%** run statistical significance tests |
| **Ablation Study / Open-Source Code Coverage** | 220 | — | **62.3% / 62.3%** | — | — | Excluding pure surveys, both ablation study and open-source code rates for regular empirical papers exceed **75%–80%** |
| **Conclusion Word Count** | 144 | **163.5 words** | 210.9 words | **128–218 words** | 107–308 words | Median **7.0 sentences**; **42.4%** outline Future Work; **20.8%** candidly discuss Limitations |
| **Total References** | 210 | **59.5** | 81.4 | **48.2–75.0** | 41.9–168.7 | Regular papers target **50–75 references**; **last 3 years account for 39.7% (median), last 5 years 61.8% (median)** |

---

## 4. Distribution of Core Hot Topics Across the 220 Papers (TKDE's Recent Main Battlegrounds at a Glance)

From the top-level topic clustering of the 220-paper corpus, IEEE TKDE's recent main battlegrounds are highly concentrated in the following areas:

1. **Graph Neural Networks & Graph Representation Learning (Advanced Graph Neural Networks, 37 papers)**: Heterophily, dynamic graphs, graph anomaly detection, graph condensation, graph self-supervised/contrastive learning, adversarial robustness, LLM-on-Graphs;
2. **Recommender Systems (35 papers)**: LLM-based recommendation (LLMRec, e.g., CoLLM, TokenRec), sequential recommendation, out-of-distribution (OOD) recommendation, fairness-aware recommendation, machine unlearning, multimodal/diffusion recommendation;
3. **LLMs Empowering Data & Knowledge Engineering (Topic Modeling / LLMs & KGs / Text-to-SQL, 20 papers)**: LLM + knowledge graph unification, Text-to-SQL, MoE, logical reasoning evaluation, fact verification;
4. **Data Privacy, Federated Learning & Trustworthy Security (Privacy-Preserving & Robustness, 17 papers)**: Vertical Federated Learning (VFL), recommendation unlearning, backdoor attack & defense, graph edge perturbation defense;
5. **Time Series & Spatio-Temporal Traffic Forecasting (Time Series & Traffic, 16 papers)**: Multi-scale adaptive graph forecasting, channel-independence/dependence trade-off, zero-shot retrieval-augmented time-series foundation models (TimeRAF), OD flow & trajectory representation;
6. **Graph Algorithms, Complex Networks, Database Queries & Data Management (Graph Algorithms / DB & Queries / Data Management, 31 papers)**: Streaming bipartite graph butterfly counting, directed hypergraph microstructures, multilayer community search, hybrid approximate nearest neighbor search (Hybrid ANNS), real-time unsupervised concept drift detection, general mobility trajectory modeling.

---

## 5. Complete Learning and Revision Roadmap for This Folder

Read and apply the materials in this directory systematically in the following order (if you still need a zero-background primer on "what a research paper actually is," first read [`00_research_paper_fundamentals.md`](../../00_fundamentals/00_research_paper_fundamentals.md) in the parent guides directory):

1. **Step 1 · Problem Framing & Breakthrough (Core Centerpiece)**: [`01_scientific_problem_formulation.md`](./01_scientific_problem_formulation.md)
   - Thoroughly debunks 4 high-rejection "pseudo-problem traps" at TKDE, dissects TKDE top scientists' "five-step problem-formulation chain," **7 high-acceptance new-problem entry paradigms** (with 14 real TKDE benchmark cases analyzed one by one), plus a 5-step hands-on framing workshop and 4D alignment matrix.
2. **Step 2 · Crafting the Front-End & Structural Skeleton**: [`02_title_abstract_intro_related_work.md`](./02_title_abstract_intro_related_work.md)
   - 6 title naming paradigms, sentence-by-sentence (`S1→S_last`) functional statistics and real-paper breakdowns for Abstracts, 4-layer IEEE CS Index Terms selection, the **"front-placed vs. rear-placed" dual-pattern decision guide** for Introduction and Related Work, and word-for-word Contribution writing.
3. **Step 3 · Polishing Hardcore Methodology, Experiments, Color Palettes & References**: [`03_methodology_experiments_figures_colors_refs.md`](./03_methodology_experiments_figures_colors_refs.md)
   - Notation table + formal definitions + pseudocode + Big-O complexity + theorem/proof writing; **TKDE's signature RQ1–RQ4 experimental framework and statistical significance testing**; **empirically extracted HEX color palettes from 57 published vector figures** and Matplotlib reproduction code; design standards for 6 high-frequency table types; Discussion, Conclusion, and reference ratios across KDD/VLDB/SIGMOD/WWW/ICDE/TKDE.
4. **Step 4 · Plug-and-Play Writing Templates & Pre-Submission Self-Audit**: [`04_writing_template_and_checklist.md`](./04_writing_template_and_checklist.md)
   - Full fill-in-the-blank English word-for-word templates from Title to Conclusion (with functional annotations, Notation table, Algorithm box, RQ1–RQ4 experiment & three core table skeletons, and four-step results discussion paragraphs) + **30 TKDE pre-submission logic and writing red-line checklist items**.
5. **Verify Raw Corpus & Statistics at Any Time**:
   - ``papers/`` *(omitted in the public release)*: 220 verified IEEE TKDE full-text PDFs;
   - `corpus_stats/corpus_manifest.csv`: complete bibliography metadata manifest of all 220 papers;
   - `corpus_stats/per_paper_metrics.csv`: full structured quantitative metrics table for each paper;
   - `corpus_stats/corpus_summary.json`: raw JSON containing all aggregate statistics and vector color palettes (shared `corpus_stats/` files reside under `docs/zh/venues/ieee_transactions/flagship_9_deep_dive/02_IEEE_TKDE/corpus_stats/`).
