# IEEE Transactions on Reliability (TR): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 52`)
- **Numbered Equations Median**: **20.5** (IQR `8.5–30.0`)
- **Theorem / Lemma Prevalence**: **26.9%** | **Formal Proof Prevalence**: **23.1%**
- **Algorithm Pseudocode**: **34.6%** | **Complexity Analysis**: **38.5%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.0–13.0`)
- **Tables Median**: **5.0** (IQR `3.0–8.0`)
- **Ablation Study Rate**: **11.5%** | **Open-Source Code Rate**: **17.3%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 22, 'pct': 42.3}, 'hardware_or_real_testbed': {'count': 19, 'pct': 36.5}, 'bold_underline_best_second': {'count': 8, 'pct': 15.4}, 'statistical_significance_tests': {'count': 8, 'pct': 15.4}, 'metric_arrows_up_down': {'count': 5, 'pct': 9.6}, 'mean_plus_minus_std': {'count': 2, 'pct': 3.8}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `34` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#C40404` `#DCE4F4` `#A4CC3C` `#4474C4` `#FCC404` `#FCCCCC` `#74AC34` `#0474BC`
- **Top Stroke HEX Colors (Curves / Lines)**: `#C40404` `#0474BC` `#ECB424` `#DC541C` `#7C2C8C` `#44749C` `#EC7C34` `#7434A4`

```python
# Empirically extracted IEEE TR vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#C40404", "#0474BC", "#ECB424", "#DC541C", "#7C2C8C", "#44749C"]
FILL_COLORS   = ["#C40404", "#DCE4F4", "#A4CC3C", "#4474C4", "#FCC404"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **22.2%** | **Conclusion Words Median**: **275.0 words**
- **Total References**: Unbiased Crossref median **41.0** (OA sample median **47.0**, IQR `37.5–58.0`)
- **Reference Recency**: Median **22.5%** from the last 3 years; **38.7%** from the last 5 years.
