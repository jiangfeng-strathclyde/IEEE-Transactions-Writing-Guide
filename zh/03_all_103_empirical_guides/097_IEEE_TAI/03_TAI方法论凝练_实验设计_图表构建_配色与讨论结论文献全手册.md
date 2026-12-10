# IEEE Transactions on Artificial Intelligence（TAI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（135 篇实测）
- **编号公式中位**：**10.0 个**（Q1–Q3：`6.0–18.0`）
- **正式定理/引理覆盖率**：**15.6%** ｜ **数学证明覆盖率**：**17.0%**
- **Algorithm 伪代码覆盖率**：**43.7%** ｜ **复杂度分析覆盖率**：**49.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`5.0–10.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–7.0`）
- **消融实验占比**：**34.8%** ｜ **全文开源代码占比**：**55.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 51, 'pct': 37.8}, 'bold_underline_best_second': {'count': 48, 'pct': 35.6}, 'mean_plus_minus_std': {'count': 45, 'pct': 33.3}, 'metric_arrows_up_down': {'count': 25, 'pct': 18.5}, 'monte_carlo_or_crb_simulations': {'count': 21, 'pct': 15.6}, 'statistical_significance_tests': {'count': 14, 'pct': 10.4}}`

---

## 三、TAI 真刊 PDF 矢量提取高频配色 DNA（实测 `48` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#4474C4` `#A4CC3C` `#E4F4DC` `#1C74B4` `#DCE4F4` `#FCE4D4` `#DCECF4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#4474C4` `#FC7C0C` `#BC5454` `#1C74B4` `#7434A4` `#2CA42C` `#C40404` `#BC9404`

```python
# IEEE TAI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#4474C4", "#FC7C0C", "#BC5454", "#1C74B4", "#7434A4", "#2CA42C"]
FILL_COLORS   = ["#FCF4CC", "#4474C4", "#A4CC3C", "#E4F4DC", "#1C74B4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**33.3%** ｜ **Conclusion 词数中位**：**199.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **49.0 篇**（本库 OA 实测中位 **53.0 篇**，Q1–Q3：`41.0–71.0`）
- **文献时效铁律**：近 3 年文献中位占 **35.5%**，近 5 年中位占 **57.9%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
