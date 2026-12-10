# IEEE Transactions on Aerospace and Electronic Systems（TAES）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**33.0 个**（Q1–Q3：`18.0–56.0`）
- **正式定理/引理覆盖率**：**34.5%** ｜ **数学证明覆盖率**：**26.8%**
- **Algorithm 伪代码覆盖率**：**31.4%** ｜ **复杂度分析覆盖率**：**52.3%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`6.8–12.2`）
- **表数中位**：**3.0 张**（Q1–Q3：`2.0–5.0`）
- **消融实验占比**：**5.0%** ｜ **全文开源代码占比**：**12.3%**
- **高频实验与表格规范（实测覆盖率）**：`{'monte_carlo_or_crb_simulations': {'count': 124, 'pct': 56.4}, 'hardware_or_real_testbed': {'count': 89, 'pct': 40.5}, 'mean_plus_minus_std': {'count': 51, 'pct': 23.2}, 'bold_underline_best_second': {'count': 48, 'pct': 21.8}, 'statistical_significance_tests': {'count': 8, 'pct': 3.6}, 'metric_arrows_up_down': {'count': 6, 'pct': 2.7}}`

---

## 三、TAES 真刊 PDF 矢量提取高频配色 DNA（实测 `45` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#0474BC` `#DC541C` `#FCE4CC` `#04B454` `#FCFC04` `#DCECFC` `#ECB424` `#D4ECD4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#ECB424` `#7C2C8C` `#74AC34` `#6C8CBC` `#048404` `#84B464`

```python
# IEEE TAES 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#ECB424", "#7C2C8C", "#74AC34", "#6C8CBC"]
FILL_COLORS   = ["#0474BC", "#DC541C", "#FCE4CC", "#04B454", "#FCFC04"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**9.1%** ｜ **Conclusion 词数中位**：**248.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **42.0 篇**（本库 OA 实测中位 **40.5 篇**，Q1–Q3：`28.0–53.0`）
- **文献时效铁律**：近 3 年文献中位占 **24.1%**，近 5 年中位占 **39.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
