# IEEE Transactions on Computational Social Systems（TCSS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（92 篇实测）
- **编号公式中位**：**12.0 个**（Q1–Q3：`5.0–18.0`）
- **正式定理/引理覆盖率**：**21.7%** ｜ **数学证明覆盖率**：**15.2%**
- **Algorithm 伪代码覆盖率**：**33.7%** ｜ **复杂度分析覆盖率**：**39.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`5.0–9.2`）
- **表数中位**：**4.0 张**（Q1–Q3：`3.0–7.5`）
- **消融实验占比**：**21.7%** ｜ **全文开源代码占比**：**37.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'bold_underline_best_second': {'count': 30, 'pct': 32.6}, 'statistical_significance_tests': {'count': 15, 'pct': 16.3}, 'mean_plus_minus_std': {'count': 14, 'pct': 15.2}, 'hardware_or_real_testbed': {'count': 14, 'pct': 15.2}, 'monte_carlo_or_crb_simulations': {'count': 10, 'pct': 10.9}, 'metric_arrows_up_down': {'count': 4, 'pct': 4.3}}`

---

## 三、TCSS 真刊 PDF 矢量提取高频配色 DNA（实测 `39` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#1C74B4` `#2CA42C` `#FC7C0C` `#048404` `#A4CC3C` `#04BCC4` `#4474C4` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#048404` `#D4242C` `#2CA42C` `#2C548C` `#4474C4` `#347CBC`

```python
# IEEE TCSS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#048404", "#D4242C", "#2CA42C", "#2C548C"]
FILL_COLORS   = ["#1C74B4", "#2CA42C", "#FC7C0C", "#048404", "#A4CC3C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**32.4%** ｜ **Conclusion 词数中位**：**240.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **48.0 篇**（本库 OA 实测中位 **45.0 篇**，Q1–Q3：`36.2–56.8`）
- **文献时效铁律**：近 3 年文献中位占 **31.2%**，近 5 年中位占 **47.3%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
