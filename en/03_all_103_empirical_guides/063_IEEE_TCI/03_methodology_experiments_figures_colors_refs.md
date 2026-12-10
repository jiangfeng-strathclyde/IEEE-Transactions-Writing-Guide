# IEEE Transactions on Computational Imaging (TCI): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 146`)
- **Numbered Equations Median**: **23.0** (IQR `13.8–34.0`)
- **Theorem / Lemma Prevalence**: **31.5%** | **Formal Proof Prevalence**: **18.5%**
- **Algorithm Pseudocode**: **45.2%** | **Complexity Analysis**: **52.1%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **10.0** (IQR `7.2–12.0`)
- **Tables Median**: **3.0** (IQR `2.0–5.0`)
- **Ablation Study Rate**: **19.9%** | **Open-Source Code Rate**: **36.3%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 57, 'pct': 39.0}, 'hardware_or_real_testbed': {'count': 55, 'pct': 37.7}, 'bold_underline_best_second': {'count': 49, 'pct': 33.6}, 'mean_plus_minus_std': {'count': 37, 'pct': 25.3}, 'metric_arrows_up_down': {'count': 19, 'pct': 13.0}, 'statistical_significance_tests': {'count': 5, 'pct': 3.4}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `46` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#1C74B4` `#FC7C0C` `#2CA42C` `#DCE4F4` `#A4CC3C` `#FCC404` `#C40404` `#D4242C`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#FC7C0C` `#2CA42C` `#048404` `#D4242C` `#04B454` `#04ACEC` `#9464BC`

```python
# Empirically extracted IEEE TCI vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#2CA42C", "#048404", "#D4242C", "#04B454"]
FILL_COLORS   = ["#1C74B4", "#FC7C0C", "#2CA42C", "#DCE4F4", "#A4CC3C"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **33.3%** | **Conclusion Words Median**: **241.5 words**
- **Total References**: Unbiased Crossref median **50.0** (OA sample median **54.0**, IQR `44.0–64.0`)
- **Reference Recency**: Median **28.1%** from the last 3 years; **42.0%** from the last 5 years.
