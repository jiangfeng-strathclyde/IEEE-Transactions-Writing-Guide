# IEEE Transactions on Information Theory（TIT）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**63.5 个**（Q1–Q3：`28.0–99.0`）
- **正式定理/引理覆盖率**：**98.2%** ｜ **数学证明覆盖率**：**93.6%**
- **Algorithm 伪代码覆盖率**：**26.4%** ｜ **复杂度分析覆盖率**：**40.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**4.0 张**（Q1–Q3：`2.0–7.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**0.5%** ｜ **全文开源代码占比**：**9.1%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 68, 'pct': 30.9}, 'mean_plus_minus_std': {'count': 55, 'pct': 25.0}, 'bold_underline_best_second': {'count': 47, 'pct': 21.4}, 'metric_arrows_up_down': {'count': 29, 'pct': 13.2}, 'hardware_or_real_testbed': {'count': 23, 'pct': 10.5}, 'statistical_significance_tests': {'count': 9, 'pct': 4.1}}`

---

## 三、TIT 真刊 PDF 矢量提取高频配色 DNA（实测 `33` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#0474BC` `#FCE4D4` `#FCF4CC` `#FCC404` `#FCE4E4` `#ECECFC` `#BCD4EC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#EC1C24` `#049C54` `#142C54` `#DC541C` `#A424F4` `#FCA404` `#4C4CFC`

```python
# IEEE TIT 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#EC1C24", "#049C54", "#142C54", "#DC541C", "#A424F4"]
FILL_COLORS   = ["#A4CC3C", "#0474BC", "#FCE4D4", "#FCF4CC", "#FCC404"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**13.7%** ｜ **Conclusion 词数中位**：**247.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **43.0 篇**（本库 OA 实测中位 **44.0 篇**，Q1–Q3：`32.0–62.0`）
- **文献时效铁律**：近 3 年文献中位占 **18.4%**，近 5 年中位占 **29.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
