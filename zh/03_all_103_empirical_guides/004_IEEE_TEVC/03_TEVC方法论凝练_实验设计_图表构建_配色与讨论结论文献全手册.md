# IEEE Transactions on Evolutionary Computation（TEVC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（106 篇实测）
- **编号公式中位**：**10.0 个**（Q1–Q3：`4.0–19.5`）
- **正式定理/引理覆盖率**：**27.4%** ｜ **数学证明覆盖率**：**24.5%**
- **Algorithm 伪代码覆盖率**：**62.3%** ｜ **复杂度分析覆盖率**：**66.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`5.0–10.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.0–6.0`）
- **消融实验占比**：**12.3%** ｜ **全文开源代码占比**：**38.7%**
- **高频实验与表格规范（实测覆盖率）**：`{'statistical_significance_tests': {'count': 48, 'pct': 45.3}, 'bold_underline_best_second': {'count': 33, 'pct': 31.1}, 'hardware_or_real_testbed': {'count': 27, 'pct': 25.5}, 'mean_plus_minus_std': {'count': 25, 'pct': 23.6}, 'monte_carlo_or_crb_simulations': {'count': 16, 'pct': 15.1}, 'metric_arrows_up_down': {'count': 10, 'pct': 9.4}}`

---

## 三、TEVC 真刊 PDF 矢量提取高频配色 DNA（实测 `47` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#1C74B4` `#FC7C0C` `#D4242C` `#2CA42C` `#9464BC` `#8C544C` `#14BCCC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#2CA42C` `#D4242C` `#9464BC` `#C40404` `#4474C4` `#8C544C`

```python
# IEEE TEVC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#2CA42C", "#D4242C", "#9464BC", "#C40404"]
FILL_COLORS   = ["#A4CC3C", "#1C74B4", "#FC7C0C", "#D4242C", "#2CA42C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**20.5%** ｜ **Conclusion 词数中位**：**344.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **52.5 篇**，Q1–Q3：`38.0–64.0`）
- **文献时效铁律**：近 3 年文献中位占 **25.9%**，近 5 年中位占 **37.9%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
