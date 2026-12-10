# IEEE Transactions on Field Robotics（T-FR）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（33 篇实测）
- **编号公式中位**：**13.0 个**（Q1–Q3：`7.0–29.0`）
- **正式定理/引理覆盖率**：**0.0%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**42.4%** ｜ **复杂度分析覆盖率**：**60.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**3.0 张**（Q1–Q3：`2.0–8.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–7.5`）
- **消融实验占比**：**42.4%** ｜ **全文开源代码占比**：**57.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 30, 'pct': 90.9}, 'mean_plus_minus_std': {'count': 16, 'pct': 48.5}, 'metric_arrows_up_down': {'count': 9, 'pct': 27.3}, 'bold_underline_best_second': {'count': 8, 'pct': 24.2}, 'statistical_significance_tests': {'count': 5, 'pct': 15.2}, 'monte_carlo_or_crb_simulations': {'count': 2, 'pct': 6.1}}`

---

## 三、T-FR 真刊 PDF 矢量提取高频配色 DNA（实测 `29` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCE4CC` `#FCFC04` `#D4ECD4` `#FCC404` `#FCF4CC` `#B4D4AC` `#DCECF4` `#1C74B4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#FCFC04` `#1C74B4` `#9464BC` `#FC7C0C` `#042434` `#04B454` `#D4242C` `#2CA42C`

```python
# IEEE T-FR 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#FCFC04", "#1C74B4", "#9464BC", "#FC7C0C", "#042434", "#04B454"]
FILL_COLORS   = ["#FCE4CC", "#FCFC04", "#D4ECD4", "#FCC404", "#FCF4CC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**51.6%** ｜ **Conclusion 词数中位**：**299.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **54.0 篇**（本库 OA 实测中位 **58.0 篇**，Q1–Q3：`46.5–69.5`）
- **文献时效铁律**：近 3 年文献中位占 **43.8%**，近 5 年中位占 **58.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
