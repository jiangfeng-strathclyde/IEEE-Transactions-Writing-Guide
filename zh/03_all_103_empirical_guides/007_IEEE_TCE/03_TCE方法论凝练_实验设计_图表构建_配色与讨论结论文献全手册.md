# IEEE Transactions on Consumer Electronics（TCE）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（40 篇实测）
- **编号公式中位**：**12.0 个**（Q1–Q3：`7.5–18.5`）
- **正式定理/引理覆盖率**：**5.0%** ｜ **数学证明覆盖率**：**5.0%**
- **Algorithm 伪代码覆盖率**：**40.0%** ｜ **复杂度分析覆盖率**：**67.5%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.5 张**（Q1–Q3：`5.0–9.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.8–7.0`）
- **消融实验占比**：**20.0%** ｜ **全文开源代码占比**：**32.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 26, 'pct': 65.0}, 'mean_plus_minus_std': {'count': 4, 'pct': 10.0}, 'monte_carlo_or_crb_simulations': {'count': 3, 'pct': 7.5}, 'metric_arrows_up_down': {'count': 3, 'pct': 7.5}, 'bold_underline_best_second': {'count': 3, 'pct': 7.5}, 'statistical_significance_tests': {'count': 2, 'pct': 5.0}}`

---

## 三、TCE 真刊 PDF 矢量提取高频配色 DNA（实测 `33` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FCC404` `#FCFC04` `#FCF4CC` `#94D454` `#FCE49C` `#DCECF4` `#C4B49C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#FC7C0C` `#D4242C` `#2CA42C` `#1C74B4` `#94D454` `#FC7C04` `#343474` `#9464BC`

```python
# IEEE TCE 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#FC7C0C", "#D4242C", "#2CA42C", "#1C74B4", "#94D454", "#FC7C04"]
FILL_COLORS   = ["#A4CC3C", "#FCC404", "#FCFC04", "#FCF4CC", "#94D454"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**18.9%** ｜ **Conclusion 词数中位**：**208.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **40.0 篇**（本库 OA 实测中位 **39.0 篇**，Q1–Q3：`32.0–50.0`）
- **文献时效铁律**：近 3 年文献中位占 **43.4%**，近 5 年中位占 **64.3%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
