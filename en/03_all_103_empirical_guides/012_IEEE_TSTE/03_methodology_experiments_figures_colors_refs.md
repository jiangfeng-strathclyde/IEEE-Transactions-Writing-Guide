# IEEE Transactions on Sustainable Energy (TSTE): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 46`)
- **Numbered Equations Median**: **24.5** (IQR `14.2–39.8`)
- **Theorem / Lemma Prevalence**: **19.6%** | **Formal Proof Prevalence**: **13.0%**
- **Algorithm Pseudocode**: **32.6%** | **Complexity Analysis**: **34.8%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.5** (IQR `8.0–12.0`)
- **Tables Median**: **3.0** (IQR `2.0–5.8`)
- **Ablation Study Rate**: **2.2%** | **Open-Source Code Rate**: **8.7%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 17, 'pct': 37.0}, 'mean_plus_minus_std': {'count': 17, 'pct': 37.0}, 'hardware_or_real_testbed': {'count': 10, 'pct': 21.7}, 'bold_underline_best_second': {'count': 9, 'pct': 19.6}, 'statistical_significance_tests': {'count': 3, 'pct': 6.5}, 'metric_arrows_up_down': {'count': 1, 'pct': 2.2}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `36` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#FCC404` `#4474C4` `#C40404` `#B4C4E4` `#DC541C` `#048404` `#04B454` `#1C74B4`
- **Top Stroke HEX Colors (Curves / Lines)**: `#DC541C` `#0474BC` `#048404` `#FC7C0C` `#1C74B4` `#ECB424` `#4474C4` `#047C04`

```python
# Empirically extracted IEEE TSTE vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#DC541C", "#0474BC", "#048404", "#FC7C0C", "#1C74B4", "#ECB424"]
FILL_COLORS   = ["#FCC404", "#4474C4", "#C40404", "#B4C4E4", "#DC541C"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **25.0%** | **Conclusion Words Median**: **231.0 words**
- **Total References**: Unbiased Crossref median **36.0** (OA sample median **33.5**, IQR `28.0–39.0`)
- **Reference Recency**: Median **43.1%** from the last 3 years; **57.7%** from the last 5 years.
