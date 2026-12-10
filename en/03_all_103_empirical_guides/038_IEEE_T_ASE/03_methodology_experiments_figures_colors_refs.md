# IEEE Transactions on Automation Science and Engineering (T-ASE): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 150`)
- **Numbered Equations Median**: **17.5** (IQR `9.0–28.0`)
- **Theorem / Lemma Prevalence**: **28.7%** | **Formal Proof Prevalence**: **22.0%**
- **Algorithm Pseudocode**: **50.0%** | **Complexity Analysis**: **50.7%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **11.0** (IQR `8.0–14.0`)
- **Tables Median**: **4.0** (IQR `2.0–6.0`)
- **Ablation Study Rate**: **28.0%** | **Open-Source Code Rate**: **27.3%**
- **Observed Experimental Conventions**: `{'hardware_or_real_testbed': {'count': 80, 'pct': 53.3}, 'mean_plus_minus_std': {'count': 47, 'pct': 31.3}, 'bold_underline_best_second': {'count': 32, 'pct': 21.3}, 'statistical_significance_tests': {'count': 30, 'pct': 20.0}, 'metric_arrows_up_down': {'count': 25, 'pct': 16.7}, 'monte_carlo_or_crb_simulations': {'count': 23, 'pct': 15.3}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `45` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#DCECF4` `#1C74B4` `#D4242C` `#A4CC3C` `#FC7C0C` `#FCFC04` `#C40404` `#4474C4`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#04B454` `#FC7C0C` `#2CA42C` `#042434` `#D4242C` `#146484` `#C40404`

```python
# Empirically extracted IEEE T-ASE vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#04B454", "#FC7C0C", "#2CA42C", "#042434", "#D4242C"]
FILL_COLORS   = ["#DCECF4", "#1C74B4", "#D4242C", "#A4CC3C", "#FC7C0C"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **26.1%** | **Conclusion Words Median**: **239.0 words**
- **Total References**: Unbiased Crossref median **41.0** (OA sample median **46.0**, IQR `38.0–58.0`)
- **Reference Recency**: Median **33.9%** from the last 3 years; **51.2%** from the last 5 years.
