# IEEE Transactions on Computers (TC): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 150`)
- **Numbered Equations Median**: **9.0** (IQR `4.0–18.0`)
- **Theorem / Lemma Prevalence**: **29.3%** | **Formal Proof Prevalence**: **23.3%**
- **Algorithm Pseudocode**: **45.3%** | **Complexity Analysis**: **83.3%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.0–13.0`)
- **Tables Median**: **4.0** (IQR `2.0–5.5`)
- **Ablation Study Rate**: **8.0%** | **Open-Source Code Rate**: **41.3%**
- **Observed Experimental Conventions**: `{'hardware_or_real_testbed': {'count': 121, 'pct': 80.7}, 'bold_underline_best_second': {'count': 30, 'pct': 20.0}, 'mean_plus_minus_std': {'count': 26, 'pct': 17.3}, 'monte_carlo_or_crb_simulations': {'count': 15, 'pct': 10.0}, 'statistical_significance_tests': {'count': 7, 'pct': 4.7}, 'metric_arrows_up_down': {'count': 7, 'pct': 4.7}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `38` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#DCECF4` `#A4CC3C` `#1C74B4` `#EC7C34` `#FCC404` `#FCF4CC` `#4474C4` `#FC7C0C`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#FC7C0C` `#D4242C` `#2CA42C` `#C40404` `#EC7C34` `#0474C4` `#4474C4`

```python
# Empirically extracted IEEE TC vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#D4242C", "#2CA42C", "#C40404", "#EC7C34"]
FILL_COLORS   = ["#DCECF4", "#A4CC3C", "#1C74B4", "#EC7C34", "#FCC404"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **19.3%** | **Conclusion Words Median**: **159.0 words**
- **Total References**: Unbiased Crossref median **41.0** (OA sample median **40.0**, IQR `29.0–44.5`)
- **Reference Recency**: Median **31.6%** from the last 3 years; **52.1%** from the last 5 years.
