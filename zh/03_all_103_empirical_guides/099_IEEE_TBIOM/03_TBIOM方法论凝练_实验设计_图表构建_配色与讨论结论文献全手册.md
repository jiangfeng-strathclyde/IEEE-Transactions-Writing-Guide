# IEEE Transactions on Biometrics, Behavior, and Identity Science（TBIOM）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（51 篇实测）
- **编号公式中位**：**7.0 个**（Q1–Q3：`3.2–13.5`）
- **正式定理/引理覆盖率**：**2.0%** ｜ **数学证明覆盖率**：**2.0%**
- **Algorithm 伪代码覆盖率**：**21.6%** ｜ **复杂度分析覆盖率**：**35.3%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–11.5`）
- **表数中位**：**7.0 张**（Q1–Q3：`5.0–10.0`）
- **消融实验占比**：**43.1%** ｜ **全文开源代码占比**：**60.8%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 21, 'pct': 41.2}, 'mean_plus_minus_std': {'count': 20, 'pct': 39.2}, 'bold_underline_best_second': {'count': 14, 'pct': 27.5}, 'metric_arrows_up_down': {'count': 9, 'pct': 17.6}, 'statistical_significance_tests': {'count': 6, 'pct': 11.8}, 'monte_carlo_or_crb_simulations': {'count': 3, 'pct': 5.9}}`

---

## 三、TBIOM 真刊 PDF 矢量提取高频配色 DNA（实测 `37` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FC7C0C` `#FCF4CC` `#1C74B4` `#A4CC3C` `#2CA42C` `#4474C4` `#DCECFC` `#FCCCCC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#FC7C0C` `#1C74B4` `#2CA42C` `#9464BC` `#D4242C` `#CC0404` `#8C544C` `#6C8CBC`

```python
# IEEE TBIOM 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#FC7C0C", "#1C74B4", "#2CA42C", "#9464BC", "#D4242C", "#CC0404"]
FILL_COLORS   = ["#FC7C0C", "#FCF4CC", "#1C74B4", "#A4CC3C", "#2CA42C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**36.4%** ｜ **Conclusion 词数中位**：**279.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **55.5 篇**（本库 OA 实测中位 **56.5 篇**，Q1–Q3：`46.2–64.0`）
- **文献时效铁律**：近 3 年文献中位占 **33.3%**，近 5 年中位占 **53.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
