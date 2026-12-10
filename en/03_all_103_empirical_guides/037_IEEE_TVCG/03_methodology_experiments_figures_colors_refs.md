# IEEE Transactions on Visualization and Computer Graphics (TVCG): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 217`)
- **Numbered Equations Median**: **7.0** (IQR `3.0–12.2`)
- **Theorem / Lemma Prevalence**: **2.8%** | **Formal Proof Prevalence**: **1.8%**
- **Algorithm Pseudocode**: **14.3%** | **Complexity Analysis**: **40.1%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.0–12.0`)
- **Tables Median**: **3.0** (IQR `1.0–5.0`)
- **Ablation Study Rate**: **20.7%** | **Open-Source Code Rate**: **34.6%**
- **Observed Experimental Conventions**: `{'hardware_or_real_testbed': {'count': 105, 'pct': 48.4}, 'statistical_significance_tests': {'count': 86, 'pct': 39.6}, 'bold_underline_best_second': {'count': 57, 'pct': 26.3}, 'mean_plus_minus_std': {'count': 47, 'pct': 21.7}, 'metric_arrows_up_down': {'count': 33, 'pct': 15.2}, 'monte_carlo_or_crb_simulations': {'count': 16, 'pct': 7.4}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `49` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#A4CC3C` `#DCECF4` `#FC7C0C` `#1C74B4` `#D4242C` `#2CA42C` `#FCF4CC` `#9464BC`
- **Top Stroke HEX Colors (Curves / Lines)**: `#D4242C` `#04BCC4` `#FC746C` `#9464BC` `#9CC4E4` `#1C74B4` `#FCFC04` `#048404`

```python
# Empirically extracted IEEE TVCG vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#D4242C", "#04BCC4", "#FC746C", "#9464BC", "#9CC4E4", "#1C74B4"]
FILL_COLORS   = ["#A4CC3C", "#DCECF4", "#FC7C0C", "#1C74B4", "#D4242C"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **55.6%** | **Conclusion Words Median**: **200.0 words**
- **Total References**: Unbiased Crossref median **None** (OA sample median **67.0**, IQR `53.0–79.2`)
- **Reference Recency**: Median **24.4%** from the last 3 years; **41.0%** from the last 5 years.
