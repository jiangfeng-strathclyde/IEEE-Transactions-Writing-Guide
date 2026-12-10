# IEEE Transactions on Biomedical Circuits and Systems（TBioCAS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（30 篇实测）
- **编号公式中位**：**9.0 个**（Q1–Q3：`3.0–16.0`）
- **正式定理/引理覆盖率**：**0.0%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**6.7%** ｜ **复杂度分析覆盖率**：**50.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**13.0 张**（Q1–Q3：`8.0–17.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`1.2–4.8`）
- **消融实验占比**：**3.3%** ｜ **全文开源代码占比**：**16.7%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 27, 'pct': 90.0}, 'mean_plus_minus_std': {'count': 17, 'pct': 56.7}, 'monte_carlo_or_crb_simulations': {'count': 4, 'pct': 13.3}, 'bold_underline_best_second': {'count': 1, 'pct': 3.3}, 'metric_arrows_up_down': {'count': 1, 'pct': 3.3}, 'statistical_significance_tests': {'count': 1, 'pct': 3.3}}`

---

## 三、TBioCAS 真刊 PDF 矢量提取高频配色 DNA（实测 `24` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#EC7C34` `#DC541C` `#4474C4` `#0474BC` `#0474C4` `#A4CC3C` `#04B454` `#7434A4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474C4` `#0474BC` `#C40404` `#DC541C` `#7C2C8C` `#7434A4` `#04B454` `#EC7C34`

```python
# IEEE TBioCAS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474C4", "#0474BC", "#C40404", "#DC541C", "#7C2C8C", "#7434A4"]
FILL_COLORS   = ["#EC7C34", "#DC541C", "#4474C4", "#0474BC", "#0474C4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**30.0%** ｜ **Conclusion 词数中位**：**200.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **41.0 篇**（本库 OA 实测中位 **45.5 篇**，Q1–Q3：`37.0–56.8`）
- **文献时效铁律**：近 3 年文献中位占 **38.4%**，近 5 年中位占 **56.2%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
