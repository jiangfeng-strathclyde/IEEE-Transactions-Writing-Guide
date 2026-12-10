# IEEE Transactions on Cognitive and Developmental Systems（TCDS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（76 篇实测）
- **编号公式中位**：**8.5 个**（Q1–Q3：`4.0–13.0`）
- **正式定理/引理覆盖率**：**2.6%** ｜ **数学证明覆盖率**：**3.9%**
- **Algorithm 伪代码覆盖率**：**25.0%** ｜ **复杂度分析覆盖率**：**31.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–10.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.0–5.2`）
- **消融实验占比**：**17.1%** ｜ **全文开源代码占比**：**32.9%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 29, 'pct': 38.2}, 'mean_plus_minus_std': {'count': 20, 'pct': 26.3}, 'bold_underline_best_second': {'count': 17, 'pct': 22.4}, 'statistical_significance_tests': {'count': 16, 'pct': 21.1}, 'monte_carlo_or_crb_simulations': {'count': 9, 'pct': 11.8}, 'metric_arrows_up_down': {'count': 5, 'pct': 6.6}}`

---

## 三、TCDS 真刊 PDF 矢量提取高频配色 DNA（实测 `43` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#DCECFC` `#FCCCCC` `#F4B484` `#048404` `#D4ECD4` `#FCE49C` `#A4CC3C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#9474A4` `#6C8CBC` `#DC541C` `#4474C4` `#048404` `#D4B454` `#84B464`

```python
# IEEE TCDS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#9474A4", "#6C8CBC", "#DC541C", "#4474C4", "#048404"]
FILL_COLORS   = ["#FCF4CC", "#DCECFC", "#FCCCCC", "#F4B484", "#048404"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**41.4%** ｜ **Conclusion 词数中位**：**292.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **52.0 篇**（本库 OA 实测中位 **56.5 篇**，Q1–Q3：`44.8–89.0`）
- **文献时效铁律**：近 3 年文献中位占 **25.6%**，近 5 年中位占 **45.6%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
