# IEEE Transactions on Circuits and Systems for Artificial Intelligence（TCASAI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（16 篇实测）
- **编号公式中位**：**7.0 个**（Q1–Q3：`4.5–15.5`）
- **正式定理/引理覆盖率**：**0.0%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**31.2%** ｜ **复杂度分析覆盖率**：**81.2%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**12.0 张**（Q1–Q3：`9.5–16.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–6.5`）
- **消融实验占比**：**18.8%** ｜ **全文开源代码占比**：**50.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 15, 'pct': 93.8}, 'mean_plus_minus_std': {'count': 7, 'pct': 43.8}, 'bold_underline_best_second': {'count': 6, 'pct': 37.5}, 'monte_carlo_or_crb_simulations': {'count': 2, 'pct': 12.5}, 'metric_arrows_up_down': {'count': 2, 'pct': 12.5}}`

---

## 三、TCASAI 真刊 PDF 矢量提取高频配色 DNA（实测 `11` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#D4ECD4` `#FCE4D4` `#FCCCAC` `#DCECF4` `#9474A4` `#E4D4E4` `#FCF4CC` `#DCECFC`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#2CA42C` `#9464BC` `#9474A4` `#D4242C` `#6C8CBC` `#BC5454`

```python
# IEEE TCASAI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#2CA42C", "#9464BC", "#9474A4", "#D4242C"]
FILL_COLORS   = ["#D4ECD4", "#FCE4D4", "#FCCCAC", "#DCECF4", "#9474A4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**12.5%** ｜ **Conclusion 词数中位**：**161.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **43.0 篇**（本库 OA 实测中位 **42.0 篇**，Q1–Q3：`37.5–51.5`）
- **文献时效铁律**：近 3 年文献中位占 **37.8%**，近 5 年中位占 **60.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
