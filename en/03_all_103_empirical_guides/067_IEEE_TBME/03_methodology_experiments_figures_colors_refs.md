# IEEE Transactions on Biomedical Engineering (TBME): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 213`)
- **Numbered Equations Median**: **11.0** (IQR `6.0–18.0`)
- **Theorem / Lemma Prevalence**: **1.9%** | **Formal Proof Prevalence**: **1.4%**
- **Algorithm Pseudocode**: **15.0%** | **Complexity Analysis**: **23.5%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **8.0** (IQR `6.0–10.0`)
- **Tables Median**: **3.0** (IQR `2.0–5.0`)
- **Ablation Study Rate**: **11.3%** | **Open-Source Code Rate**: **21.6%**
- **Observed Experimental Conventions**: `{'mean_plus_minus_std': {'count': 136, 'pct': 63.8}, 'statistical_significance_tests': {'count': 83, 'pct': 39.0}, 'hardware_or_real_testbed': {'count': 67, 'pct': 31.5}, 'bold_underline_best_second': {'count': 43, 'pct': 20.2}, 'monte_carlo_or_crb_simulations': {'count': 34, 'pct': 16.0}, 'metric_arrows_up_down': {'count': 15, 'pct': 7.0}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `50` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#1C74B4` `#FCC404` `#C40404` `#EC7C34` `#0474B4` `#D45C04` `#049C74` `#DC541C`
- **Top Stroke HEX Colors (Curves / Lines)**: `#048CDC` `#0474BC` `#DC541C` `#1C74B4` `#048404` `#FC7C0C` `#2CA42C` `#D45C04`

```python
# Empirically extracted IEEE TBME vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#048CDC", "#0474BC", "#DC541C", "#1C74B4", "#048404", "#FC7C0C"]
FILL_COLORS   = ["#1C74B4", "#FCC404", "#C40404", "#EC7C34", "#0474B4"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **72.1%** | **Conclusion Words Median**: **180.0 words**
- **Total References**: Unbiased Crossref median **None** (OA sample median **45.0**, IQR `36.0–54.0`)
- **Reference Recency**: Median **23.2%** from the last 3 years; **38.7%** from the last 5 years.
