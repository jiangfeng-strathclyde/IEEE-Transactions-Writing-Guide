# IEEE Transactions on Network Science and Engineering（TNSE）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（136 篇实测）
- **编号公式中位**：**21.5 个**（Q1–Q3：`14.0–37.8`）
- **正式定理/引理覆盖率**：**58.8%** ｜ **数学证明覆盖率**：**56.6%**
- **Algorithm 伪代码覆盖率**：**58.1%** ｜ **复杂度分析覆盖率**：**63.2%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`5.0–10.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`1.0–6.0`）
- **消融实验占比**：**9.6%** ｜ **全文开源代码占比**：**19.9%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 48, 'pct': 35.3}, 'hardware_or_real_testbed': {'count': 44, 'pct': 32.4}, 'mean_plus_minus_std': {'count': 26, 'pct': 19.1}, 'bold_underline_best_second': {'count': 22, 'pct': 16.2}, 'metric_arrows_up_down': {'count': 7, 'pct': 5.1}, 'statistical_significance_tests': {'count': 6, 'pct': 4.4}}`

---

## 三、TNSE 真刊 PDF 矢量提取高频配色 DNA（实测 `51` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#DCECF4` `#C45C14` `#FC7C0C` `#DCE4F4` `#C40404` `#048404` `#1C74B4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#ECB424` `#FC7C0C` `#1C74B4` `#D4242C` `#2CA42C` `#7C2C8C`

```python
# IEEE TNSE 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#FC7C0C", "#1C74B4", "#D4242C"]
FILL_COLORS   = ["#FCF4CC", "#DCECF4", "#C45C14", "#FC7C0C", "#DCE4F4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**25.0%** ｜ **Conclusion 词数中位**：**221.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **80.0 篇**（本库 OA 实测中位 **45.0 篇**，Q1–Q3：`36.0–58.5`）
- **文献时效铁律**：近 3 年文献中位占 **28.8%**，近 5 年中位占 **47.1%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
