# IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 150`)
- **Numbered Equations Median**: **8.0** (IQR `4.8–18.0`)
- **Theorem / Lemma Prevalence**: **12.0%** | **Formal Proof Prevalence**: **11.3%**
- **Algorithm Pseudocode**: **48.0%** | **Complexity Analysis**: **78.0%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **11.0** (IQR `8.0–15.0`)
- **Tables Median**: **4.0** (IQR `3.0–6.0`)
- **Ablation Study Rate**: **14.7%** | **Open-Source Code Rate**: **40.7%**
- **Observed Experimental Conventions**: `{'hardware_or_real_testbed': {'count': 124, 'pct': 82.7}, 'mean_plus_minus_std': {'count': 25, 'pct': 16.7}, 'bold_underline_best_second': {'count': 23, 'pct': 15.3}, 'monte_carlo_or_crb_simulations': {'count': 22, 'pct': 14.7}, 'metric_arrows_up_down': {'count': 15, 'pct': 10.0}, 'statistical_significance_tests': {'count': 4, 'pct': 2.7}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `46` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#FCF4CC` `#DCECFC` `#FCE4D4` `#D4ECD4` `#C40404` `#E4F4DC` `#4474C4` `#DCECF4`
- **Top Stroke HEX Colors (Curves / Lines)**: `#C40404` `#142C54` `#D49C04` `#4474C4` `#FC7C0C` `#1C74B4` `#84B464` `#048404`

```python
# Empirically extracted IEEE TCAD vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#C40404", "#142C54", "#D49C04", "#4474C4", "#FC7C0C", "#1C74B4"]
FILL_COLORS   = ["#FCF4CC", "#DCECFC", "#FCE4D4", "#D4ECD4", "#C40404"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **21.6%** | **Conclusion Words Median**: **168.5 words**
- **Total References**: Unbiased Crossref median **39.0** (OA sample median **39.0**, IQR `28.0–50.0`)
- **Reference Recency**: Median **31.4%** from the last 3 years; **53.2%** from the last 5 years.
