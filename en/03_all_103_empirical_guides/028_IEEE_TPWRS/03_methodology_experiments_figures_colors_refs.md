# IEEE Transactions on Power Systems (TPWRS): Methodology, Experiments, Figures, Vector Palette & References Manual

---

## 1. Formalization & Theoretical Rigor (`n = 220`)
- **Numbered Equations Median**: **23.0** (IQR `15.0–33.2`)
- **Theorem / Lemma Prevalence**: **32.7%** | **Formal Proof Prevalence**: **27.3%**
- **Algorithm Pseudocode**: **32.3%** | **Complexity Analysis**: **30.0%**
- **Structural Flow**: Problem Formulation / Physical Model -> Principled Design -> Algorithm & `Big-O` Complexity -> Theoretical Guarantees (move lengthy proofs to Appendix).

---

## 2. Experiments, Figures & Tables Scale
- **Figures Median**: **9.0** (IQR `6.0–12.0`)
- **Tables Median**: **3.0** (IQR `2.0–5.0`)
- **Ablation Study Rate**: **2.3%** | **Open-Source Code Rate**: **16.8%**
- **Observed Experimental Conventions**: `{'monte_carlo_or_crb_simulations': {'count': 73, 'pct': 33.2}, 'mean_plus_minus_std': {'count': 58, 'pct': 26.4}, 'bold_underline_best_second': {'count': 36, 'pct': 16.4}, 'hardware_or_real_testbed': {'count': 28, 'pct': 12.7}, 'statistical_significance_tests': {'count': 14, 'pct': 6.4}, 'metric_arrows_up_down': {'count': 12, 'pct': 5.5}}`

---

## 3. Real PDF Vector HEX Color DNA (Extracted from `49` Papers with Vector Drawings)
- **Top Fill HEX Colors (Diagrams / Bars)**: `#1C74B4` `#A4CC3C` `#048404` `#DC541C` `#FCFC04` `#FC7C0C` `#FCF4CC` `#0474BC`
- **Top Stroke HEX Colors (Curves / Lines)**: `#1C74B4` `#ECB424` `#0474BC` `#048404` `#DC541C` `#FC7C0C` `#74AC34` `#7C2C8C`

```python
# Empirically extracted IEEE TPWRS vector color palette (ready for Matplotlib)
STROKE_COLORS = ["#1C74B4", "#ECB424", "#0474BC", "#048404", "#DC541C", "#FC7C0C"]
FILL_COLORS   = ["#1C74B4", "#A4CC3C", "#048404", "#DC541C", "#FCFC04"]
```

---

## 4. Discussion, Conclusion & Reference Recency
- **Standalone Discussion Rate**: **12.0%** | **Conclusion Words Median**: **221.0 words**
- **Total References**: Unbiased Crossref median **37.0** (OA sample median **36.0**, IQR `28.0–46.0`)
- **Reference Recency**: Median **32.1%** from the last 3 years; **50.0%** from the last 5 years.
