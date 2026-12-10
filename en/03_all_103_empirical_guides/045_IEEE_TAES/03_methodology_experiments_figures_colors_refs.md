# IEEE Transactions on Aerospace and Electronic Systems (TAES): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 220`)
- **Numbered Equations Median**: **33.0** (IQR `18.0–56.0`)
- **Theorem / Lemma Prevalence**: **34.5%** | **Formal Proof Prevalence**: **26.8%**
- **Algorithm Pseudocode**: **31.4%** | **Complexity Analysis**: **52.3%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.8–12.2`)
- **Tables Median**: **3.0** (IQR `2.0–5.0`)
- **Ablation Study Rate**: **5.0%** | **Open-Source Code Rate**: **12.3%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 124, 'pct': 56.4}, 'hardware_or_real_testbed': {'count': 89, 'pct': 40.5}, 'mean_plus_minus_std': {'count': 51, 'pct': 23.2}, 'bold_underline_best_second': {'count': 48, 'pct': 21.8}, 'statistical_significance_tests': {'count': 8, 'pct': 3.6}, 'metric_arrows_up_down': {'count': 6, 'pct': 2.7}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `45` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#0474BC` `#DC541C` `#FCE4CC` `#04B454` `#FCFC04` `#DCECFC` `#ECB424` `#D4ECD4`
- **Top Stroke HEX Colors (Curves / Lines)**: `#0474BC` `#DC541C` `#ECB424` `#7C2C8C` `#74AC34` `#6C8CBC` `#048404` `#84B464`

```python
# Empirically extracted IEEE TAES vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#7C2C8C", "#74AC34", "#6C8CBC"]
FILL_COLORS   = ["#0474BC", "#DC541C", "#FCE4CC", "#04B454", "#FCFC04"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **9.1%** | **Conclusion Words Median**: **248.0 words**
- **Total References**: Unbiased Crossref median **42.0** (OA sample median **40.5**, IQR `28.0–53.0`)
- **Reference Recency**: Median **24.1%** from the last 3 years; **39.5%** from the last 5 years.
