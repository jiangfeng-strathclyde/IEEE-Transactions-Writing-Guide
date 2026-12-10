# IEEE Transactions on Computational Biology and Bioinformatics (TCBB): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 46`)
- **Numbered Equations Median**: **7.5** (IQR `3.0–13.2`)
- **Theorem / Lemma Prevalence**: **37.0%** | **Formal Proof Prevalence**: **30.4%**
- **Algorithm Pseudocode**: **32.6%** | **Complexity Analysis**: **47.8%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **5.0** (IQR `4.0–8.2`)
- **Tables Median**: **4.5** (IQR `2.0–6.0`)
- **Ablation Study Rate**: **15.2%** | **Open-Source Code Rate**: **32.6%**
- **Observed Experimental Conventions**: `{'bold_underline_best_second': {'count': 12, 'pct': 26.1}, 'mean_plus_minus_std': {'count': 10, 'pct': 21.7}, 'statistical_significance_tests': {'count': 10, 'pct': 21.7}, 'hardware_or_real_testbed': {'count': 9, 'pct': 19.6}, 'metric_arrows_up_down': {'count': 6, 'pct': 13.0}, 'monte_carlo_or_crb_simulations': {'count': 1, 'pct': 2.2}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `22` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#EC7C34` `#8CACDC` `#ACD48C` `#F4B484` `#2C5494` `#DCECF4` `#4474C4` `#FCDC64`
- **Top Stroke HEX Colors (Curves / Lines)**: `#2C548C` `#EC7C34` `#C40404` `#048404` `#04BCBC` `#FCBC04` `#7434A4` `#9CC4E4`

```python
# Empirically extracted IEEE TCBB vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#2C548C", "#EC7C34", "#C40404", "#048404", "#04BCBC", "#FCBC04"]
FILL_COLORS   = ["#EC7C34", "#8CACDC", "#ACD48C", "#F4B484", "#2C5494"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **33.3%** | **Conclusion Words Median**: **318.0 words**
- **Total References**: Unbiased Crossref median **46.0** (OA sample median **40.0**, IQR `25.8–47.2`)
- **Reference Recency**: Median **22.4%** from the last 3 years; **46.4%** from the last 5 years.
