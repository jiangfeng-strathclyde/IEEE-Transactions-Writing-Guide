# IEEE Transactions on Systems, Man, and Cybernetics: Systems (TSMC:S): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 80`)
- **Numbered Equations Median**: **24.0** (IQR `10.0–39.0`)
- **Theorem / Lemma Prevalence**: **48.8%** | **Formal Proof Prevalence**: **48.8%**
- **Algorithm Pseudocode**: **51.2%** | **Complexity Analysis**: **46.2%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.0–12.0`)
- **Tables Median**: **3.0** (IQR `2.0–5.0`)
- **Ablation Study Rate**: **8.8%** | **Open-Source Code Rate**: **18.8%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 25, 'pct': 31.2}, 'hardware_or_real_testbed': {'count': 24, 'pct': 30.0}, 'mean_plus_minus_std': {'count': 23, 'pct': 28.8}, 'bold_underline_best_second': {'count': 12, 'pct': 15.0}, 'statistical_significance_tests': {'count': 7, 'pct': 8.8}, 'metric_arrows_up_down': {'count': 4, 'pct': 5.0}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `43` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#FCF4CC` `#FCCCCC` `#0474BC` `#DC541C` `#DCECF4` `#ECB424` `#FCDC64` `#FCFCDC`
- **Top Stroke HEX Colors (Curves / Lines)**: `#0474BC` `#74AC34` `#DC541C` `#ECB424` `#FC7C0C` `#2CA42C` `#1C74B4` `#FC8404`

```python
# Empirically extracted IEEE TSMC:S vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#0474BC", "#74AC34", "#DC541C", "#ECB424", "#FC7C0C", "#2CA42C"]
FILL_COLORS   = ["#FCF4CC", "#FCCCCC", "#0474BC", "#DC541C", "#DCECF4"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **22.7%** | **Conclusion Words Median**: **265.0 words**
- **Total References**: Unbiased Crossref median **47.0** (OA sample median **46.0**, IQR `38.0–54.0`)
- **Reference Recency**: Median **25.8%** from the last 3 years; **43.5%** from the last 5 years.
