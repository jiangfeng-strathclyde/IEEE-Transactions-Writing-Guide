# Volume 09: Biomedical Engineering, Neural Rehabilitation, Health Informatics, and Computational Biology (6 Journals)

> **Back to Master Index**: [`00_ieee_transactions_116_master_index_and_routing.md`](./00_ieee_transactions_116_master_index_and_routing.md)
> **Covered Journals**: `#16` TMI, `#33` JBHI (formerly TITB), `#51` TNSRE, `#67` TBME, `#68` TNB, `#108` TCBB (dropped ACM in 2025) (**6 journals** in total).

---

## I. Cross-Journal DNA Comparison Table for Volume 09 (6 Journals)

| No. | Abbr. | Sponsoring Society / Status | Core Positioning | Standalone Related Work | Clinical / Biological Empirical Requirements | Hard Currency (What Matters Most) | Typical Length & Format |
| :---: | :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **#16** | **TMI** | EMBS/SPS/NPSS | Premier global crown jewel in medical image reconstruction and analysis | Usually present (~65%) | **Extremely high (multi-center clinical)** | Physical reconstruction & precision analysis for CT/MRI/PET/pathology/ultrasound + **multi-center external validation & clinical value** | 11–14 pages; heavy on visual overlays & p-values |
| **#33** | **JBHI** | EMBS / Formerly TITB | Flagship in biomedical and health informatics | Mandatory (~75%) | **High (real-world clinical/cohort)** | Electronic health records (EHR), wearable health monitoring, multimodal clinical AI + explainable/privacy-compliant deployment | 10–13 pages; heavy on cross-center/cross-subject |
| **#51** | **TNSRE** | EMBS / Active | #1 flagship in neural systems and rehabilitation engineering | Usually present (~55%) | **Extremely high (human/patient)** | Brain-computer interfaces (BCI), neural decoding, exoskeletons/prosthetics/electrical stimulation + **real human/patient experiments** | 9–12 pages; heavy on cross-subject & clinical scales |
| **#67** | **TBME** | EMBS / Active | Long-standing overarching flagship in biomedical engineering (since 1953) | Less common (~40%) | **Extremely high (physiological/clinical)** | Physiological signal processing, novel biosensing & medical devices, biomechanical/electrophysiological physical modeling & clinical translation | 9–12 pages; dual emphasis on physical mechanisms & measurements |
| **#68** | **TNB** | EMBS/NTC / Active | Nanobiosensing, microfluidics, and biochips | Less common (~40%) | High (wet-lab/phantom) | Nanoscale biosensors, organ-on-a-chip/microfluidics, molecular delivery & nano-bio interface modeling | 9–12 pages; heavy on limit of detection (LOD) & specificity |
| **#108** | **TCBB** | CS/CIS/EMBS / Dropped ACM in 2025 | Authoritative flagship in computational biology and bioinformatics | Mandatory (~75%) | **High (biological pathways/wet-lab)** | Genomics/single-cell/protein structure prediction/drug discovery algorithms + **real biological mechanism validation & interpretation** | 12–15 pages; heavy on external omics & enrichment |

---

## II. Precision Journal-Routing Decision Tree for Sibling Venues in Volume 09

```
Does your core contribution fall in biomedicine, clinical AI, neural engineering, or life sciences?
 ├─ Core target is physical reconstruction, registration, segmentation, or diagnosis of medical images (MRI/CT/PET/pathology slides/fundus/endoscopy) ──→ #16 TMI
 ├─ Core target is clinical electronic health records (EHR), long-term wearable health monitoring, telemedicine, or multimodal health information systems ─→ #33 JBHI
 ├─ Core target is brain-computer interfaces (BCI), EEG/EMG motor intent decoding, rehabilitation exoskeletons, prosthetics, or neural electrical stimulation ─→ #51 TNSRE
 ├─ Core target is conventional physiological signals (ECG/PPG/blood pressure), medical device hardware, biomechanics, or electrophysiological physical modeling ─→ #67 TBME
 ├─ Core target is nanobiosensors, microfluidic chips, nanoparticle targeted drug delivery, or micro/nano-bio interface physics ─────────────────────────────→ #68 TNB
 ├─ Core target is DNA/RNA sequencing, single-cell multi-omics, protein folding/interaction, or AI drug discovery computational models ───────────────────────→ #108 TCBB
 ├─ (Cross-Volume Hint) If the core is low-power biomedical integrated circuit tape-out chips ───────────────────────────────────────────────────────────────→ Vol. 07 #60 TBioCAS
 ├─ (Cross-Volume Hint) If the core is surgical robotics / flexible interventional robotic arms with phantom measurements ───────────────────────────────────→ Vol. 05 #74 TMRB
 └─ (Cross-Volume Hint) If the core is ultrasound imaging physics and piezoelectric transducer hardware ─────────────────────────────────────────────────────→ Vol. 08 #76/#102 T-USON
```

---

## III. In-Depth Panoramic Profiles of All 6 Journals in Volume 09

### `#16` IEEE Transactions on Medical Imaging (TMI)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE EMBS, SPS, NPSS, UFFC, and others; the **undisputed global #1 crown jewel in medical imaging** (paired with *Medical Image Analysis* as the twin peaks of medical imaging); active and in good standing.
- **Reviewer Taste in One Sentence**: **"Never accept SOTA-chasing fluff that just renames a natural-image CV model and gains 0.5% Dice on a single public medical segmentation dataset!"** TMI reviewers (half algorithm scientists, half medical physicists and clinical experts) place the highest value on **imaging physics priors (k-space / projection domain / optical scattering), anatomical structure priors, domain generalization across hospitals/scanners/scanning protocols, and rigorous statistical significance plus clinical interpretation**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Medical Imaging Physics Reconstruction & Inverse Problems**: Low-dose CT denoising and reconstruction, fast undersampled MRI accelerated reconstruction (k-space physical consistency constraints), PET attenuation correction, and motion artifact removal.
  2. **Precision Medical Image Segmentation, Registration & Computational Pathology**: Gigapixel whole-slide image (WSI) multiple-instance learning, cross-modal deformable registration (topology-preserving / diffeomorphic constraints), weakly supervised / zero-shot medical foundation models.
  3. **Multi-Center Clinical Diagnosis, Prognosis & Uncertainty Quantification**: Addressing inter-hospital scanner domain shifts, inter-rater annotation disagreement, and well-calibrated uncertainty estimation for high-risk clinical decisions.
- **Typical Writing Skeleton & Evidence Hard Currency**: 11–14 pages; hard currency consists of **multiple public benchmarks + independent external validation cohort testing + strict patient-level splitting (Patient-Level Split, strictly preventing slice-level data leakage!) + statistical significance testing (paired Wilcoxon / DeLong test p-values) + crisp anatomical boundary overlay visualizations and clinician evaluation / error analysis**.
- **High-Frequency Rejection Red Lines**: ① **Random slice-level splitting that puts images from the same patient into both training and test sets** (instant death sentence!); ② Lack of imaging physics or anatomical medical priors, merely stitching together generic CV modules; ③ Testing only on a single small single-center dataset without statistical significance tests or failure case dissection.
- **Sibling Routing**: Non-imaging clinical health data / EHR / multimodal wearables go to **JBHI**; pure natural image restoration goes to **TIP**; pure optical computational imaging hardware goes to **TCI**.

---

### `#33` IEEE Journal of Biomedical and Health Informatics (JBHI) [Formerly TITB]
- **Positioning & Sponsoring Societies**: Core high-impact flagship of IEEE EMBS (**formerly *IEEE Transactions on Information Technology in Biomedicine (TITB)***; although the current title includes "Journal," in academic evaluation and within IEEE it is fully equivalent to top-tier IEEE Transactions venues); active and in good standing.
- **Reviewer Taste in One Sentence**: Anchored on **"full-lifecycle health informatics and trustworthy clinical AI from hospital bedside to home care"**—unlike TMI's strict focus on imaging itself, JBHI warmly welcomes **electronic health records (EHR), ICU time-series monitoring, wearable sensor physiological monitoring, multimodal medical foundation models, federated healthcare privacy preservation, and clinical decision support systems (CDSS)**!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Multimodal Clinical Decision-Making & Electronic Health Record Intelligence**: Fusing clinical text, lab time series, medical imaging, and genomics for early disease screening, sepsis/readmission early warning, and modeling irregularly sampled time series with missingness.
  2. **Unobtrusive Wearable Health Monitoring & Chronic Disease Management**: Atrial fibrillation detection, cuffless continuous blood pressure estimation, sleep apnea assessment, and home-based Parkinson's gait evaluation using PPG/ECG/IMU wearables.
  3. **Trustworthy, Explainable & Privacy-Preserving Medical AI**: Cross-hospital federated learning to resolve data silos and non-IID distributions, hallucination-mitigated evidence-based reasoning in medical LLMs, model fairness, and clinically interpretable attribution.
- **Typical Writing Skeleton & Evidence Hard Currency**: 10–13 pages; mandatory `Related Work`; hard currency consists of **strict cross-subject / cross-hospital split protocols + validation on authoritative clinical cohorts (MIMIC-III/IV, eICU, UK Biobank, PhysioNet, or multi-center real clinical data with IRB ethics approval numbers) + AUROC/AUPRC/calibration curves + clinical explainability case studies (e.g., aligning feature attributions with clinical guidelines)**.
- **High-Frequency Rejection Red Lines**: ① Running a small generic image/text algorithm on a tiny single-center medical dataset with neither a "health informatics / clinical workflow" perspective nor cross-subject leakage-free validation; ② Reporting only Accuracy on severely imbalanced disease prediction tasks without AUPRC, sensitivity, and specificity.
- **Sibling Routing**: Deep medical image reconstruction and anatomical registration go to **TMI**; underlying physics and hardware of physiological sensing go to **TBME**; brain-computer interfaces and rehabilitation go to **TNSRE**.

---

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

### `#68` IEEE Transactions on NanoBioscience (TNB)
- **Positioning & Sponsoring Societies**: Co-sponsored by IEEE EMBS, NTC, and others; a **core interdisciplinary journal bridging nanotechnology and life sciences**; active and in good standing, focusing on micro/nanoscale biosensing, biochips, and molecular engineering.
- **Reviewer Taste in One Sentence**: Anchored on **"nanoscale materials/structures/microfluidics × biomolecular recognition/cell manipulation/targeted delivery"**—reviewers value translating micro/nanoscale physical-chemical mechanisms, precision biosensing detection (ultra-low limit of detection, high specificity), or micro/nanoscale biophysical computation into verifiable biomedical detection and therapeutic modalities.
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Ultrasensitive Nanobiosensors & Microfluidic Chips**: Single-molecule DNA/protein/exosome detection based on graphene/nanowires/plasmonics/nanopores, microfluidic organ-on-a-chip systems, and single-cell micro/nano-manipulation.
  2. **Nanomedicine Delivery & Molecular-Scale Modeling**: Transport and release kinetics modeling of targeted nanoparticles in the tumor microenvironment, and physical analysis of magnetothermal/photothermal micro/nano-therapy.
  3. **Nanobioinformatics & Multiscale Biocomputation**: Combining molecular dynamics simulations with machine learning to elucidate nano-bio interface interactions and biomacromolecular recognition.
- **Typical Writing Skeleton & Evidence Hard Currency**: 9–12 pages; hard currency for experimental papers consists of **real biological sample detection performance curves (limit of detection LOD, linear dynamic range, selectivity / anti-interference specificity comparisons, reproducibility RSD, and real serum/cell validation)**; modeling and computational studies must be rigorously cross-validated against authoritative experimental literature data.
- **High-Frequency Rejection Red Lines**: ① Conventional macroscopic medical imaging or hospital big-data analytics (completely unrelated to NanoBioscience—desk-rejected immediately); ② Testing sensors only in ideal pure buffer solutions without specificity interference tests or real biological matrix validation.
- **Sibling Routing**: Pure non-biological nanoelectronic devices go to **TNANO**; pure molecular diffusion communication channel theory goes to **TMBMC**; macroscopic genomics and bioinformatics go to **TCBB**.

---

### `#108` IEEE Transactions on Computational Biology and Bioinformatics (TCBB)
- **Positioning & Sponsoring Societies**: Sponsored by IEEE Computer Society, CIS, EMBS, and others (**officially transitioned from *IEEE/ACM TCBB* to *IEEE TCBB* starting in 2025**); the **longest-standing premier CS–life sciences bridge journal in computational biology and bioinformatics**.
- **Reviewer Taste in One Sentence**: **"You must not only win on computational metrics (AUC/F1), you must answer: 'What real biological insights did your algorithm actually uncover?'"** Pure CS score-chasing papers that treat drug–target or gene–disease pairs as abstract bipartite graphs for link prediction are increasingly difficult to get accepted at TCBB!
- **Scientific Problem DNA & High-Hit Entry Paradigms**:
  1. **Single-Cell Multi-Omics & Spatial Transcriptomics Computation**: Single-cell batch-effect removal, cell trajectory inference, cell–cell communication network reconstruction, spatial domain identification, and gene regulatory network (GRN) inference.
  2. **Protein Structure/Function Prediction & AI-Aided Drug Discovery (AIDD)**: Protein–ligand binding affinity/pocket prediction, de novo molecular generation (satisfying druggability and synthesizability constraints), drug repurposing, and drug–drug interaction (DDI).
  3. **Genomics, Systems Biology & Precision Oncology**: Sequence alignment acceleration, cancer multi-omics subtyping, survival analysis, and discovery of key disease biomarkers.
- **Typical Writing Skeleton & Evidence Hard Currency**: 12–15 pages; mandatory `Related Work` and crisp biocomputational problem formulation; hard currency consists of **strict cold-start splits (Cold-Drug / Cold-Target / cross-cohort external validation to prevent homologous protein or similar-molecule leakage!) + real downstream biological functional validation (GO/KEGG pathway enrichment analysis, Kaplan-Meier survival curves, molecular docking simulations, or independent literature/wet-lab corroboration) + open-source code and reproducible data**.
- **High-Frequency Rejection Red Lines**: ① **Randomly splitting DTI/PPI data, causing leakage of highly similar molecules or homologous proteins** (reviewers spot this instantly and reject); ② Only abstract accuracy tables with zero biological pathway, gene, or target case interpretation throughout the paper; ③ Comparing only against outdated bioinformatics baselines from many years ago.
- **Sibling Routing**: Clinical imaging diagnosis goes to **TMI**; hospital EHR and wearable health go to **JBHI**; generic graph mining without biological validation goes to **TKDE**.
