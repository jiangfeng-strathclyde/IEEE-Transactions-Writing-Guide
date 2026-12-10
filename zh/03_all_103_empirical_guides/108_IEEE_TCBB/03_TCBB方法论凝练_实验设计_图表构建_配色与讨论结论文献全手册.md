# IEEE Transactions on Computational Biology and Bioinformatics（TCBB）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（46 篇实测）
- **编号公式中位**：**7.5 个**（Q1–Q3：`3.0–13.2`）
- **正式定理/引理覆盖率**：**37.0%** ｜ **数学证明覆盖率**：**30.4%**
- **Algorithm 伪代码覆盖率**：**32.6%** ｜ **复杂度分析覆盖率**：**47.8%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**5.0 张**（Q1–Q3：`4.0–8.2`）
- **表数中位**：**4.5 张**（Q1–Q3：`2.0–6.0`）
- **消融实验占比**：**15.2%** ｜ **全文开源代码占比**：**32.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'bold_underline_best_second': {'count': 12, 'pct': 26.1}, 'mean_plus_minus_std': {'count': 10, 'pct': 21.7}, 'statistical_significance_tests': {'count': 10, 'pct': 21.7}, 'hardware_or_real_testbed': {'count': 9, 'pct': 19.6}, 'metric_arrows_up_down': {'count': 6, 'pct': 13.0}, 'monte_carlo_or_crb_simulations': {'count': 1, 'pct': 2.2}}`

---

## 三、TCBB 真刊 PDF 矢量提取高频配色 DNA（实测 `22` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#EC7C34` `#8CACDC` `#ACD48C` `#F4B484` `#2C5494` `#DCECF4` `#4474C4` `#FCDC64`
- **高频曲线/描边主色（Top Stroke HEX）**：`#2C548C` `#EC7C34` `#C40404` `#048404` `#04BCBC` `#FCBC04` `#7434A4` `#9CC4E4`

```python
# IEEE TCBB 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#2C548C", "#EC7C34", "#C40404", "#048404", "#04BCBC", "#FCBC04"]
FILL_COLORS   = ["#EC7C34", "#8CACDC", "#ACD48C", "#F4B484", "#2C5494"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**33.3%** ｜ **Conclusion 词数中位**：**318.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **46.0 篇**（本库 OA 实测中位 **40.0 篇**，Q1–Q3：`25.8–47.2`）
- **文献时效铁律**：近 3 年文献中位占 **22.4%**，近 5 年中位占 **46.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
