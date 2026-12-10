# IEEE Transactions on Medical Imaging (TMI): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 220`)
- **Numbered Equations Median**: **12.0** (IQR `7.0–18.0`)
- **Theorem / Lemma Prevalence**: **5.0%** | **Formal Proof Prevalence**: **5.5%**
- **Algorithm Pseudocode**: **26.8%** | **Complexity Analysis**: **43.6%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `7.0–11.0`)
- **Tables Median**: **5.0** (IQR `3.0–8.0`)
- **Ablation Study Rate**: **57.3%** | **Open-Source Code Rate**: **58.6%**
- **Observed Experimental Conventions**: `{'mean_plus_minus_std': {'count': 133, 'pct': 60.5}, 'statistical_significance_tests': {'count': 94, 'pct': 42.7}, 'bold_underline_best_second': {'count': 84, 'pct': 38.2}, 'hardware_or_real_testbed': {'count': 69, 'pct': 31.4}, 'metric_arrows_up_down': {'count': 63, 'pct': 28.6}, 'monte_carlo_or_crb_simulations': {'count': 36, 'pct': 16.4}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `48` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#DCECF4` `#4474C4` `#FCC404` `#FCF4CC` `#FCFC04` `#E4F4DC` `#FCE4D4` `#EC7C34`
- **Top Stroke HEX Colors (Curves / Lines)**: `#048CDC` `#EC7C34` `#FCC404` `#1C74B4` `#FCFC04` `#C40404` `#FC7C0C` `#74AC44`

```python
# Empirically extracted IEEE TMI vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#048CDC", "#EC7C34", "#FCC404", "#1C74B4", "#FCFC04", "#C40404"]
FILL_COLORS   = ["#DCECF4", "#4474C4", "#FCC404", "#FCF4CC", "#FCFC04"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **73.8%** | **Conclusion Words Median**: **147.0 words**
- **Total References**: Unbiased Crossref median **50.0** (OA sample median **52.0**, IQR `44.0–63.0`)
- **Reference Recency**: Median **39.5%** from the last 3 years; **61.5%** from the last 5 years.
