# IEEE Transactions on Games (ToG): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 74`)
- **Numbered Equations Median**: **5.0** (IQR `3.0–7.5`)
- **Theorem / Lemma Prevalence**: **5.4%** | **Formal Proof Prevalence**: **5.4%**
- **Algorithm Pseudocode**: **31.1%** | **Complexity Analysis**: **41.9%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **6.5** (IQR `4.0–10.0`)
- **Tables Median**: **4.0** (IQR `2.0–6.0`)
- **Ablation Study Rate**: **14.9%** | **Open-Source Code Rate**: **60.8%**
- **Observed Experimental Conventions**: `{'hardware_or_real_testbed': {'count': 31, 'pct': 41.9}, 'statistical_significance_tests': {'count': 28, 'pct': 37.8}, 'monte_carlo_or_crb_simulations': {'count': 28, 'pct': 37.8}, 'mean_plus_minus_std': {'count': 22, 'pct': 29.7}, 'bold_underline_best_second': {'count': 17, 'pct': 23.0}, 'metric_arrows_up_down': {'count': 4, 'pct': 5.4}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `33` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#A4CC3C` `#FC7C0C` `#1C74B4` `#2CA42C` `#DCECFC` `#FCE4D4` `#DCECF4` `#9464BC`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#FC7C0C` `#6C8CBC` `#D4242C` `#2CA42C` `#D4B454` `#84B464` `#EC7434`

```python
# Empirically extracted IEEE ToG vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#6C8CBC", "#D4242C", "#2CA42C", "#D4B454"]
FILL_COLORS   = ["#A4CC3C", "#FC7C0C", "#1C74B4", "#2CA42C", "#DCECFC"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **49.3%** | **Conclusion Words Median**: **270.0 words**
- **Total References**: Unbiased Crossref median **None** (OA sample median **40.5**, IQR `33.0–52.0`)
- **Reference Recency**: Median **33.3%** from the last 3 years; **52.7%** from the last 5 years.
