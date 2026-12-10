# IEEE Transactions on Multimedia（TMM）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（218 篇实测）
- **编号公式中位**：**13.0 个**（Q1–Q3：`9.0–17.0`）
- **正式定理/引理覆盖率**：**4.6%** ｜ **数学证明覆盖率**：**4.1%**
- **Algorithm 伪代码覆盖率**：**30.3%** ｜ **复杂度分析覆盖率**：**67.4%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–10.0`）
- **表数中位**：**7.0 张**（Q1–Q3：`5.0–10.0`）
- **消融实验占比**：**86.2%** ｜ **全文开源代码占比**：**55.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'bold_underline_best_second': {'count': 101, 'pct': 46.3}, 'metric_arrows_up_down': {'count': 100, 'pct': 45.9}, 'hardware_or_real_testbed': {'count': 75, 'pct': 34.4}, 'mean_plus_minus_std': {'count': 31, 'pct': 14.2}, 'statistical_significance_tests': {'count': 17, 'pct': 7.8}, 'monte_carlo_or_crb_simulations': {'count': 9, 'pct': 4.1}}`

---

## 三、TMM 真刊 PDF 矢量提取高频配色 DNA（实测 `46` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCE4D4` `#E4F4DC` `#DCE4F4` `#FCF4CC` `#ACD48C` `#DCECF4` `#A4CC3C` `#FCC404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#C40404` `#FCC404` `#4474C4` `#2C74B4` `#1C74B4` `#04B454` `#548434` `#EC7C34`

```python
# IEEE TMM 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#C40404", "#FCC404", "#4474C4", "#2C74B4", "#1C74B4", "#04B454"]
FILL_COLORS   = ["#FCE4D4", "#E4F4DC", "#DCE4F4", "#FCF4CC", "#ACD48C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**20.5%** ｜ **Conclusion 词数中位**：**155.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **62.5 篇**，Q1–Q3：`53.0–73.0`）
- **文献时效铁律**：近 3 年文献中位占 **43.1%**，近 5 年中位占 **66.7%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
