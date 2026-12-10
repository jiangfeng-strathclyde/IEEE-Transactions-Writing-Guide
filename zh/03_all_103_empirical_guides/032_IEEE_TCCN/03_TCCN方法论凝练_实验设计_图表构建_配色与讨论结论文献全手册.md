# IEEE Transactions on Cognitive Communications and Networking（TCCN）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（122 篇实测）
- **编号公式中位**：**26.0 个**（Q1–Q3：`15.5–42.5`）
- **正式定理/引理覆盖率**：**38.5%** ｜ **数学证明覆盖率**：**32.8%**
- **Algorithm 伪代码覆盖率**：**64.8%** ｜ **复杂度分析覆盖率**：**82.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**10.0 张**（Q1–Q3：`8.0–12.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–3.0`）
- **消融实验占比**：**8.2%** ｜ **全文开源代码占比**：**16.4%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 69, 'pct': 56.6}, 'hardware_or_real_testbed': {'count': 66, 'pct': 54.1}, 'bold_underline_best_second': {'count': 33, 'pct': 27.0}, 'mean_plus_minus_std': {'count': 8, 'pct': 6.6}, 'statistical_significance_tests': {'count': 5, 'pct': 4.1}, 'metric_arrows_up_down': {'count': 1, 'pct': 0.8}}`

---

## 三、TCCN 真刊 PDF 矢量提取高频配色 DNA（实测 `51` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#DCECF4` `#1C74B4` `#0474BC` `#FC7C0C` `#2CA42C` `#FCE49C` `#FCE4D4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#ECB424` `#048404` `#74AC34` `#7C2C8C` `#1C74B4` `#FC7C0C`

```python
# IEEE TCCN 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#048404", "#74AC34", "#7C2C8C"]
FILL_COLORS   = ["#FCF4CC", "#DCECF4", "#1C74B4", "#0474BC", "#FC7C0C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**10.1%** ｜ **Conclusion 词数中位**：**202.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **44.0 篇**（本库 OA 实测中位 **44.0 篇**，Q1–Q3：`37.0–52.0`）
- **文献时效铁律**：近 3 年文献中位占 **44.8%**，近 5 年中位占 **66.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
