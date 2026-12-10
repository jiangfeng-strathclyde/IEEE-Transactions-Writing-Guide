# IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems（TCAD）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（150 篇实测）
- **编号公式中位**：**8.0 个**（Q1–Q3：`4.8–18.0`）
- **正式定理/引理覆盖率**：**12.0%** ｜ **数学证明覆盖率**：**11.3%**
- **Algorithm 伪代码覆盖率**：**48.0%** ｜ **复杂度分析覆盖率**：**78.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**11.0 张**（Q1–Q3：`8.0–15.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`3.0–6.0`）
- **消融实验占比**：**14.7%** ｜ **全文开源代码占比**：**40.7%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 124, 'pct': 82.7}, 'mean_plus_minus_std': {'count': 25, 'pct': 16.7}, 'bold_underline_best_second': {'count': 23, 'pct': 15.3}, 'monte_carlo_or_crb_simulations': {'count': 22, 'pct': 14.7}, 'metric_arrows_up_down': {'count': 15, 'pct': 10.0}, 'statistical_significance_tests': {'count': 4, 'pct': 2.7}}`

---

## 三、TCAD 真刊 PDF 矢量提取高频配色 DNA（实测 `46` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#DCECFC` `#FCE4D4` `#D4ECD4` `#C40404` `#E4F4DC` `#4474C4` `#DCECF4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#C40404` `#142C54` `#D49C04` `#4474C4` `#FC7C0C` `#1C74B4` `#84B464` `#048404`

```python
# IEEE TCAD 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#C40404", "#142C54", "#D49C04", "#4474C4", "#FC7C0C", "#1C74B4"]
FILL_COLORS   = ["#FCF4CC", "#DCECFC", "#FCE4D4", "#D4ECD4", "#C40404"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**21.6%** ｜ **Conclusion 词数中位**：**168.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **39.0 篇**（本库 OA 实测中位 **39.0 篇**，Q1–Q3：`28.0–50.0`）
- **文献时效铁律**：近 3 年文献中位占 **31.4%**，近 5 年中位占 **53.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
