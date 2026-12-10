# IEEE Transactions on Visualization and Computer Graphics（TVCG）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（217 篇实测）
- **编号公式中位**：**7.0 个**（Q1–Q3：`3.0–12.2`）
- **正式定理/引理覆盖率**：**2.8%** ｜ **数学证明覆盖率**：**1.8%**
- **Algorithm 伪代码覆盖率**：**14.3%** ｜ **复杂度分析覆盖率**：**40.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`6.0–12.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`1.0–5.0`）
- **消融实验占比**：**20.7%** ｜ **全文开源代码占比**：**34.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 105, 'pct': 48.4}, 'statistical_significance_tests': {'count': 86, 'pct': 39.6}, 'bold_underline_best_second': {'count': 57, 'pct': 26.3}, 'mean_plus_minus_std': {'count': 47, 'pct': 21.7}, 'metric_arrows_up_down': {'count': 33, 'pct': 15.2}, 'monte_carlo_or_crb_simulations': {'count': 16, 'pct': 7.4}}`

---

## 三、TVCG 真刊 PDF 矢量提取高频配色 DNA（实测 `49` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#DCECF4` `#FC7C0C` `#1C74B4` `#D4242C` `#2CA42C` `#FCF4CC` `#9464BC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#D4242C` `#04BCC4` `#FC746C` `#9464BC` `#9CC4E4` `#1C74B4` `#FCFC04` `#048404`

```python
# IEEE TVCG 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#D4242C", "#04BCC4", "#FC746C", "#9464BC", "#9CC4E4", "#1C74B4"]
FILL_COLORS   = ["#A4CC3C", "#DCECF4", "#FC7C0C", "#1C74B4", "#D4242C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**55.6%** ｜ **Conclusion 词数中位**：**200.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **67.0 篇**，Q1–Q3：`53.0–79.2`）
- **文献时效铁律**：近 3 年文献中位占 **24.4%**，近 5 年中位占 **41.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
