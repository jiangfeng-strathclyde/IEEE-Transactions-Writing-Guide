# IEEE Transactions on Emerging Topics in Computational Intelligence（TETCI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（71 篇实测）
- **编号公式中位**：**13.0 个**（Q1–Q3：`7.5–24.5`）
- **正式定理/引理覆盖率**：**11.3%** ｜ **数学证明覆盖率**：**8.5%**
- **Algorithm 伪代码覆盖率**：**52.1%** ｜ **复杂度分析覆盖率**：**62.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`5.0–9.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–7.0`）
- **消融实验占比**：**33.8%** ｜ **全文开源代码占比**：**46.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 32, 'pct': 45.1}, 'mean_plus_minus_std': {'count': 24, 'pct': 33.8}, 'bold_underline_best_second': {'count': 23, 'pct': 32.4}, 'statistical_significance_tests': {'count': 16, 'pct': 22.5}, 'monte_carlo_or_crb_simulations': {'count': 12, 'pct': 16.9}, 'metric_arrows_up_down': {'count': 8, 'pct': 11.3}}`

---

## 三、TETCI 真刊 PDF 矢量提取高频配色 DNA（实测 `42` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCC404` `#4474C4` `#5C9CD4` `#1C74B4` `#FC7C0C` `#FCA404` `#C40404` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#FC7C0C` `#C40404` `#D4242C` `#4474C4` `#2CA42C` `#142C54` `#DC541C`

```python
# IEEE TETCI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#FC7C0C", "#C40404", "#D4242C", "#4474C4", "#2CA42C"]
FILL_COLORS   = ["#FCC404", "#4474C4", "#5C9CD4", "#1C74B4", "#FC7C0C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**23.9%** ｜ **Conclusion 词数中位**：**218.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **50.0 篇**（本库 OA 实测中位 **52.0 篇**，Q1–Q3：`42.0–75.5`）
- **文献时效铁律**：近 3 年文献中位占 **37.4%**，近 5 年中位占 **53.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
