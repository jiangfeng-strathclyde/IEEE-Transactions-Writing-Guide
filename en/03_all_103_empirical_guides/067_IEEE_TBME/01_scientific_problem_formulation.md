# IEEE Transactions on Biomedical Engineering (TBME): Scientific Problem Formulation & Entry-Point Guide

> Combine the 8 universal problem-entry paradigms in [`01_cross_journal_scientific_problem_formulation.md`](../../00_fundamentals/01_cross_journal_scientific_problem_formulation.md) with TBME's empirical review DNA below.

---

## 1. TBME Editorial Taste & High-Hit Problem Paradigms

### `#67` IEEE Transactions on Biomedical Engineering (TBME)
- **Positioning & Sponsoring Societies**: The oldest (founded in 1953) and most historically distinguished **general overarching flagship of biomedical engineering** sponsored by IEEE EMBS; active and in good standing, renowned for rigor and solidity.
- **Reviewer Taste in One Sentence**: Return to **"Biomedical Engineering—using hardcore physics, mathematics, signal processing, and engineering instrumentation to solve real physiological and clinical measurement/therapeutic problems"**! Compared with JBHI's emphasis on informatics and big data, TBME strongly favors **physical modeling of bioelectrophysiology and hemodynamics, novel biomedical sensor/device prototypes, complex physiological signal denoising/unmixing, and in-vitro/animal/human experimental validation**.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Physiological Signal Physical Modeling & Precision Extraction**: Non-invasive fetal ECG separation, contactless radar/video vital-sign extraction, wearable physiological signal reconstruction under severe motion artifacts, and physical inversion of non-invasive intracranial pressure / blood glucose / continuous blood pressure.
  2. **Bioelectromagnetics, Acoustic/Thermal Therapy & Biomechanics**: RF/microwave tumor ablation thermal field modeling, electrical impedance tomography (EIT), cardiovascular computational fluid dynamics (CFD) simulation, and tissue optical diagnostics.
  3. **Novel Medical Instrumentation & Clinical Translation Prototypes**: Portable point-of-care testing (POCT) optoelectronic instruments, smart auscultation/endoscopic sensing, and animal/clinical feasibility measurements.
- **Typical Writing Skeleton & Evidence Hard Currency**: 9–12 pages (concise and rigorous); hard currency consists of **clear physiological-physical equations or system hardware block diagrams + phantom / ex-vivo / animal or real human subject controlled experiments (benchmarked against gold-standard clinical reference instruments such as arterial catheter blood pressure or polysomnography PSG) + Bland-Altman agreement plots and statistical confidence intervals**.
- **High-Frequency Rejection Red Lines**: ① Applying generic deep learning to public medical datasets without explaining physiological or physical mechanisms; ② Lacking a gold-standard medical reference instrument benchmark or omitting Bland-Altman error agreement analysis; ③ Missing ethics approval statements.
- **Sibling Routing**: Large-scale EHR and cloud health informatics go to **JBHI**; major medical image analysis goes to **TMI**; neurorehabilitation goes to **TNSRE**.

---

---

## 2. Unbiased Recent Topic Frontier (2024–2026 Crossref Population)

- **Top Unbiased Keywords**: See baseline JSON
- **Sample Recent Published Titles (Zero-Bias Crossref Sample)**:


---

## 3. Four Mandatory Pre-Writing Alignment Checks for TBME

1. **Formalization Fit**: Median equations = **11.0**, Theorem/Lemma prevalence = **1.9%**, Algorithm pseudocode = **15.0%**, Complexity analysis = **23.5%**. Does your formulation match this rigor?
2. **Evidence Fit**: Median **8.0 figures** and **3.0 tables**, Ablation = **11.3%**, Open-source code = **21.6%**. Have you prepared the make-or-break evidence required by TBME reviewers (proofs / multi-benchmark SOTA / hardware prototype / physical testbed)?
3. **Venue Specificity**: Why does this paper belong specifically in **TBME** rather than its closest look-alike IEEE Transaction?
4. **Anti-Incremental Filter**: Ensure your core innovation addresses a verifiable physical, mathematical, or system bottleneck—not an ad-hoc module combination.

---

## 4. Copyright Compliance Note
> In accordance with academic copyright compliance, long verbatim paper excerpts and author emails are omitted from this public release. You can regenerate local full-text exemplar digests from lawful OA sources using `scripts/run_103_ieee_pipeline.py`.
