# IEEE Transactions on Information Forensics and Security（TIFS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**16.0 个**（Q1–Q3：`8.0–37.5`）
- **正式定理/引理覆盖率**：**42.7%** ｜ **数学证明覆盖率**：**32.7%**
- **Algorithm 伪代码覆盖率**：**45.9%** ｜ **复杂度分析覆盖率**：**54.5%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–11.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`2.0–9.0`）
- **消融实验占比**：**28.6%** ｜ **全文开源代码占比**：**39.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 87, 'pct': 39.5}, 'bold_underline_best_second': {'count': 71, 'pct': 32.3}, 'mean_plus_minus_std': {'count': 55, 'pct': 25.0}, 'monte_carlo_or_crb_simulations': {'count': 47, 'pct': 21.4}, 'metric_arrows_up_down': {'count': 29, 'pct': 13.2}, 'statistical_significance_tests': {'count': 18, 'pct': 8.2}}`

---

## 三、TIFS 真刊 PDF 矢量提取高频配色 DNA（实测 `43` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#DCECF4` `#4474C4` `#FCE4D4` `#DCE4F4` `#F4B484` `#1C74B4` `#2CA42C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#0474BC` `#DC541C` `#2CA42C` `#ECB424` `#FCA404` `#C40404` `#D4242C`

```python
# IEEE TIFS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#0474BC", "#DC541C", "#2CA42C", "#ECB424", "#FCA404"]
FILL_COLORS   = ["#A4CC3C", "#DCECF4", "#4474C4", "#FCE4D4", "#DCE4F4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**30.6%** ｜ **Conclusion 词数中位**：**207.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **50.0 篇**（本库 OA 实测中位 **49.0 篇**，Q1–Q3：`38.0–60.0`）
- **文献时效铁律**：近 3 年文献中位占 **34.5%**，近 5 年中位占 **57.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
