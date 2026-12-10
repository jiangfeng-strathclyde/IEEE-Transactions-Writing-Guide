# IEEE Transactions on Computational Imaging（TCI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（146 篇实测）
- **编号公式中位**：**23.0 个**（Q1–Q3：`13.8–34.0`）
- **正式定理/引理覆盖率**：**31.5%** ｜ **数学证明覆盖率**：**18.5%**
- **Algorithm 伪代码覆盖率**：**45.2%** ｜ **复杂度分析覆盖率**：**52.1%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`7.2–12.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**19.9%** ｜ **全文开源代码占比**：**36.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 57, 'pct': 39.0}, 'hardware_or_real_testbed': {'count': 55, 'pct': 37.7}, 'bold_underline_best_second': {'count': 49, 'pct': 33.6}, 'mean_plus_minus_std': {'count': 37, 'pct': 25.3}, 'metric_arrows_up_down': {'count': 19, 'pct': 13.0}, 'statistical_significance_tests': {'count': 5, 'pct': 3.4}}`

---

## 三、TCI 真刊 PDF 矢量提取高频配色 DNA（实测 `46` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#1C74B4` `#FC7C0C` `#2CA42C` `#DCE4F4` `#A4CC3C` `#FCC404` `#C40404` `#D4242C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#2CA42C` `#048404` `#D4242C` `#04B454` `#04ACEC` `#9464BC`

```python
# IEEE TCI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#2CA42C", "#048404", "#D4242C", "#04B454"]
FILL_COLORS   = ["#1C74B4", "#FC7C0C", "#2CA42C", "#DCE4F4", "#A4CC3C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**33.3%** ｜ **Conclusion 词数中位**：**241.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **50.0 篇**（本库 OA 实测中位 **54.0 篇**，Q1–Q3：`44.0–64.0`）
- **文献时效铁律**：近 3 年文献中位占 **28.1%**，近 5 年中位占 **42.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
