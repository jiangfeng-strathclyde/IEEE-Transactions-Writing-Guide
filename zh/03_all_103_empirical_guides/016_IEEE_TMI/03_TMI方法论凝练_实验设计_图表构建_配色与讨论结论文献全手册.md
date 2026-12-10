# IEEE Transactions on Medical Imaging（TMI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**12.0 个**（Q1–Q3：`7.0–18.0`）
- **正式定理/引理覆盖率**：**5.0%** ｜ **数学证明覆盖率**：**5.5%**
- **Algorithm 伪代码覆盖率**：**26.8%** ｜ **复杂度分析覆盖率**：**43.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`7.0–11.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–8.0`）
- **消融实验占比**：**57.3%** ｜ **全文开源代码占比**：**58.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 133, 'pct': 60.5}, 'statistical_significance_tests': {'count': 94, 'pct': 42.7}, 'bold_underline_best_second': {'count': 84, 'pct': 38.2}, 'hardware_or_real_testbed': {'count': 69, 'pct': 31.4}, 'metric_arrows_up_down': {'count': 63, 'pct': 28.6}, 'monte_carlo_or_crb_simulations': {'count': 36, 'pct': 16.4}}`

---

## 三、TMI 真刊 PDF 矢量提取高频配色 DNA（实测 `48` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#DCECF4` `#4474C4` `#FCC404` `#FCF4CC` `#FCFC04` `#E4F4DC` `#FCE4D4` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#048CDC` `#EC7C34` `#FCC404` `#1C74B4` `#FCFC04` `#C40404` `#FC7C0C` `#74AC44`

```python
# IEEE TMI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#048CDC", "#EC7C34", "#FCC404", "#1C74B4", "#FCFC04", "#C40404"]
FILL_COLORS   = ["#DCECF4", "#4474C4", "#FCC404", "#FCF4CC", "#FCFC04"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**73.8%** ｜ **Conclusion 词数中位**：**147.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **50.0 篇**（本库 OA 实测中位 **52.0 篇**，Q1–Q3：`44.0–63.0`）
- **文献时效铁律**：近 3 年文献中位占 **39.5%**，近 5 年中位占 **61.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
