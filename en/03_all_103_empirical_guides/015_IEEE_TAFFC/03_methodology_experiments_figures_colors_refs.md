# IEEE Transactions on Affective Computing (TAFFC): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 150`)
- **Numbered Equations Median**: **12.0** (IQR `5.0–17.0`)
- **Theorem / Lemma Prevalence**: **2.0%** | **Formal Proof Prevalence**: **2.0%**
- **Algorithm Pseudocode**: **14.7%** | **Complexity Analysis**: **25.3%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **7.0** (IQR `6.0–9.0`)
- **Tables Median**: **6.0** (IQR `4.0–8.0`)
- **Ablation Study Rate**: **36.7%** | **Open-Source Code Rate**: **42.7%**
- **Observed Experimental Conventions**: `{'statistical_significance_tests': {'count': 59, 'pct': 39.3}, 'bold_underline_best_second': {'count': 55, 'pct': 36.7}, 'mean_plus_minus_std': {'count': 52, 'pct': 34.7}, 'hardware_or_real_testbed': {'count': 41, 'pct': 27.3}, 'metric_arrows_up_down': {'count': 18, 'pct': 12.0}, 'monte_carlo_or_crb_simulations': {'count': 8, 'pct': 5.3}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `46` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#FCF4CC` `#D4ECD4` `#A4CC3C` `#1C74B4` `#DCECF4` `#FCCCCC` `#E4D4E4` `#FC7C0C`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#FC7C0C` `#BC5454` `#84B464` `#D4242C` `#9474A4` `#D4B454` `#2CA42C`

```python
# Empirically extracted IEEE TAFFC vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#BC5454", "#84B464", "#D4242C", "#9474A4"]
FILL_COLORS   = ["#FCF4CC", "#D4ECD4", "#A4CC3C", "#1C74B4", "#DCECF4"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **66.1%** | **Conclusion Words Median**: **203.5 words**
- **Total References**: Unbiased Crossref median **60.0** (OA sample median **71.0**, IQR `54.0–93.0`)
- **Reference Recency**: Median **28.4%** from the last 3 years; **50.6%** from the last 5 years.
