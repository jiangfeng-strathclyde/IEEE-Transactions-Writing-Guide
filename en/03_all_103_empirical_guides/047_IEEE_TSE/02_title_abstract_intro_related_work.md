# IEEE Transactions on Software Engineering (TSE): Title, Abstract, Index Terms, Introduction & Related Work Manual

> Quantitatively anchored to **220** parsed OA papers + **400** unbiased Crossref records.

---

## 1. Title Design Rules
- **Target Length**: Unbiased baseline median **11.0 words** (OA corpus median **10.0 words**, IQR `8.0–12.0`).
- **Colon-Style Preference**: Unbiased baseline **56.0%** (OA corpus **55.0%**).
  - If >45%: `Acronym: Concise Method for Domain Problem` is well accepted.
  - If <35%: Prefer direct, restrained declarative titles (`Core Mechanism for Task under Constraint`).
- **Observed Title Style Distribution**: `{'Acronym/Name: Descriptive Subtitle': 73, 'Method-for-Task/Domain': 50, 'Two-Part Colon Structure': 48, 'Task-via/with-Mechanism': 19, 'Conceptual/Declarative/Perspective': 15, 'Direct Compound Noun Phrase': 14, 'Survey/Benchmark/Dataset': 1}`

---

## 2. Abstract Sentence-by-Sentence Blueprint
- **Target Size**: Median **199.5 words** (IQR `145.8–256.8`), **9.0 sentences**.
- **Code Link in Abstract**: **4.1%** (anywhere in paper: **80.9%**).
- **Recommended 7–9 Sentence Flow**:
  1. `S1` (Context): Anchor the real-world/scientific importance within TSE's scope.
  2. `S2–S3` (Bottleneck & Root Cause): Diagnose why current SOTA fails under realistic constraints.
  3. `S4` (Core Proposal): `In this paper, we propose ...`
  4. `S5–S6` (Mechanism / Theory): Summarize 2–3 principled components or bounds mapped 1-to-1 to the root cause.
  5. `S7–S8` (Quantitative Evidence): Report decisive benchmark, simulation, or hardware measurement gains.

---

## 3. Index Terms, Introduction & Related Work Architecture
- **Index Terms**: Median **4.0 terms** (IQR `3.0–5.0`), sorted alphabetically A–Z.
- **Introduction Length**: Median **1694.0 words** (IQR `1617.0–1768.0`).
- **Related Work Convention**: **83.0%** of TSE papers include a **standalone `II. Related Work`** section. Organize it into 2–3 thematic taxonomies covering the last 3–5 years of SOTA and explicitly contrast your paper at the end of each subsection.

---

## 4. Copyright Compliance Note
> Verbatim contribution blocks and table captions from third-party papers are omitted from the public repository for copyright compliance.
