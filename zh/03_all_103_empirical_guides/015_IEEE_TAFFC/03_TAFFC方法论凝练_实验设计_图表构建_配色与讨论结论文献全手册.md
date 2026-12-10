# IEEE Transactions on Affective Computing（TAFFC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（150 篇实测）
- **编号公式中位**：**12.0 个**（Q1–Q3：`5.0–17.0`）
- **正式定理/引理覆盖率**：**2.0%** ｜ **数学证明覆盖率**：**2.0%**
- **Algorithm 伪代码覆盖率**：**14.7%** ｜ **复杂度分析覆盖率**：**25.3%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`6.0–9.0`）
- **表数中位**：**6.0 张**（Q1–Q3：`4.0–8.0`）
- **消融实验占比**：**36.7%** ｜ **全文开源代码占比**：**42.7%**
- **高频实验与表格规范（实测覆盖率）**：`{'statistical_significance_tests': {'count': 59, 'pct': 39.3}, 'bold_underline_best_second': {'count': 55, 'pct': 36.7}, 'mean_plus_minus_std': {'count': 52, 'pct': 34.7}, 'hardware_or_real_testbed': {'count': 41, 'pct': 27.3}, 'metric_arrows_up_down': {'count': 18, 'pct': 12.0}, 'monte_carlo_or_crb_simulations': {'count': 8, 'pct': 5.3}}`

---

## 三、TAFFC 真刊 PDF 矢量提取高频配色 DNA（实测 `46` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#D4ECD4` `#A4CC3C` `#1C74B4` `#DCECF4` `#FCCCCC` `#E4D4E4` `#FC7C0C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#BC5454` `#84B464` `#D4242C` `#9474A4` `#D4B454` `#2CA42C`

```python
# IEEE TAFFC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#BC5454", "#84B464", "#D4242C", "#9474A4"]
FILL_COLORS   = ["#FCF4CC", "#D4ECD4", "#A4CC3C", "#1C74B4", "#DCECF4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**66.1%** ｜ **Conclusion 词数中位**：**203.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **60.0 篇**（本库 OA 实测中位 **71.0 篇**，Q1–Q3：`54.0–93.0`）
- **文献时效铁律**：近 3 年文献中位占 **28.4%**，近 5 年中位占 **50.6%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
