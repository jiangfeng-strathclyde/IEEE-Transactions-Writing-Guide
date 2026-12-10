# IEEE Transactions on Services Computing（TSC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（83 篇实测）
- **编号公式中位**：**13.0 个**（Q1–Q3：`7.0–19.0`）
- **正式定理/引理覆盖率**：**34.9%** ｜ **数学证明覆盖率**：**33.7%**
- **Algorithm 伪代码覆盖率**：**59.0%** ｜ **复杂度分析覆盖率**：**83.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.5 张**（Q1–Q3：`6.0–10.8`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**12.0%** ｜ **全文开源代码占比**：**38.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 47, 'pct': 56.6}, 'monte_carlo_or_crb_simulations': {'count': 14, 'pct': 16.9}, 'bold_underline_best_second': {'count': 13, 'pct': 15.7}, 'statistical_significance_tests': {'count': 11, 'pct': 13.3}, 'mean_plus_minus_std': {'count': 11, 'pct': 13.3}, 'metric_arrows_up_down': {'count': 6, 'pct': 7.2}}`

---

## 三、TSC 真刊 PDF 矢量提取高频配色 DNA（实测 `47` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#1C74B4` `#FCC404` `#DCECFC` `#FC7C0C` `#DCECF4` `#FCCCCC` `#2CA42C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#4474C4` `#FC7C0C` `#2CA42C` `#1C74B4` `#048404` `#2C74B4` `#D4242C` `#EC7C34`

```python
# IEEE TSC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#4474C4", "#FC7C0C", "#2CA42C", "#1C74B4", "#048404", "#2C74B4"]
FILL_COLORS   = ["#FCF4CC", "#1C74B4", "#FCC404", "#DCECFC", "#FC7C0C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**28.6%** ｜ **Conclusion 词数中位**：**171.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **43.0 篇**（本库 OA 实测中位 **45.0 篇**，Q1–Q3：`37.0–53.0`）
- **文献时效铁律**：近 3 年文献中位占 **39.5%**，近 5 年中位占 **60.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
