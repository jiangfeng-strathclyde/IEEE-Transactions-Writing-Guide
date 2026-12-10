# IEEE Transactions on Software Engineering（TSE）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**5.0 个**（Q1–Q3：`3.0–10.5`）
- **正式定理/引理覆盖率**：**2.7%** ｜ **数学证明覆盖率**：**3.2%**
- **Algorithm 伪代码覆盖率**：**28.2%** ｜ **复杂度分析覆盖率**：**65.9%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`5.0–10.0`）
- **表数中位**：**8.0 张**（Q1–Q3：`5.0–11.0`）
- **消融实验占比**：**27.7%** ｜ **全文开源代码占比**：**80.9%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 118, 'pct': 53.6}, 'statistical_significance_tests': {'count': 96, 'pct': 43.6}, 'bold_underline_best_second': {'count': 69, 'pct': 31.4}, 'mean_plus_minus_std': {'count': 35, 'pct': 15.9}, 'metric_arrows_up_down': {'count': 33, 'pct': 15.0}, 'monte_carlo_or_crb_simulations': {'count': 12, 'pct': 5.5}}`

---

## 三、TSE 真刊 PDF 矢量提取高频配色 DNA（实测 `46` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#D4ECD4` `#A4CC3C` `#FCF4CC` `#DCECFC` `#FCCCCC` `#FCE4CC` `#FC7C0C` `#048404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#84B464` `#142C54` `#6C8CBC` `#D4B454` `#042434` `#BC5454` `#D49C04` `#FC7C0C`

```python
# IEEE TSE 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#84B464", "#142C54", "#6C8CBC", "#D4B454", "#042434", "#BC5454"]
FILL_COLORS   = ["#D4ECD4", "#A4CC3C", "#FCF4CC", "#DCECFC", "#FCCCCC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**43.4%** ｜ **Conclusion 词数中位**：**171.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **66.0 篇**（本库 OA 实测中位 **73.5 篇**，Q1–Q3：`57.0–90.8`）
- **文献时效铁律**：近 3 年文献中位占 **45.6%**，近 5 年中位占 **66.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
