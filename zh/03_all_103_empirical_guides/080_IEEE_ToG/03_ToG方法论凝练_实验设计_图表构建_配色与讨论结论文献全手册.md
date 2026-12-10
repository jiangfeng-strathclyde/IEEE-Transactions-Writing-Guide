# IEEE Transactions on Games（ToG）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（74 篇实测）
- **编号公式中位**：**5.0 个**（Q1–Q3：`3.0–7.5`）
- **正式定理/引理覆盖率**：**5.4%** ｜ **数学证明覆盖率**：**5.4%**
- **Algorithm 伪代码覆盖率**：**31.1%** ｜ **复杂度分析覆盖率**：**41.9%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**6.5 张**（Q1–Q3：`4.0–10.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.0–6.0`）
- **消融实验占比**：**14.9%** ｜ **全文开源代码占比**：**60.8%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 31, 'pct': 41.9}, 'statistical_significance_tests': {'count': 28, 'pct': 37.8}, 'monte_carlo_or_crb_simulations': {'count': 28, 'pct': 37.8}, 'mean_plus_minus_std': {'count': 22, 'pct': 29.7}, 'bold_underline_best_second': {'count': 17, 'pct': 23.0}, 'metric_arrows_up_down': {'count': 4, 'pct': 5.4}}`

---

## 三、ToG 真刊 PDF 矢量提取高频配色 DNA（实测 `33` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FC7C0C` `#1C74B4` `#2CA42C` `#DCECFC` `#FCE4D4` `#DCECF4` `#9464BC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#6C8CBC` `#D4242C` `#2CA42C` `#D4B454` `#84B464` `#EC7434`

```python
# IEEE ToG 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#6C8CBC", "#D4242C", "#2CA42C", "#D4B454"]
FILL_COLORS   = ["#A4CC3C", "#FC7C0C", "#1C74B4", "#2CA42C", "#DCECFC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**49.3%** ｜ **Conclusion 词数中位**：**270.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **40.5 篇**，Q1–Q3：`33.0–52.0`）
- **文献时效铁律**：近 3 年文献中位占 **33.3%**，近 5 年中位占 **52.7%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
