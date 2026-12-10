# IEEE Transactions on Emerging Topics in Computing（TETC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（71 篇实测）
- **编号公式中位**：**6.0 个**（Q1–Q3：`4.0–11.0`）
- **正式定理/引理覆盖率**：**15.5%** ｜ **数学证明覆盖率**：**12.7%**
- **Algorithm 伪代码覆盖率**：**43.7%** ｜ **复杂度分析覆盖率**：**54.9%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`7.0–12.5`）
- **表数中位**：**4.0 张**（Q1–Q3：`3.0–6.0`）
- **消融实验占比**：**7.0%** ｜ **全文开源代码占比**：**39.4%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 52, 'pct': 73.2}, 'mean_plus_minus_std': {'count': 11, 'pct': 15.5}, 'bold_underline_best_second': {'count': 11, 'pct': 15.5}, 'monte_carlo_or_crb_simulations': {'count': 6, 'pct': 8.5}, 'metric_arrows_up_down': {'count': 3, 'pct': 4.2}, 'statistical_significance_tests': {'count': 3, 'pct': 4.2}}`

---

## 三、TETC 真刊 PDF 矢量提取高频配色 DNA（实测 `43` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#4474C4` `#EC7C34` `#FCF4CC` `#1C74B4` `#0474BC` `#FCE4D4` `#B4C4E4` `#FCFC04`
- **高频曲线/描边主色（Top Stroke HEX）**：`#2C548C` `#4474C4` `#1C74B4` `#EC7C34` `#C40404` `#0474BC` `#2CA42C` `#04B454`

```python
# IEEE TETC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#2C548C", "#4474C4", "#1C74B4", "#EC7C34", "#C40404", "#0474BC"]
FILL_COLORS   = ["#4474C4", "#EC7C34", "#FCF4CC", "#1C74B4", "#0474BC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**26.5%** ｜ **Conclusion 词数中位**：**229.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **42.0 篇**（本库 OA 实测中位 **40.0 篇**，Q1–Q3：`32.0–45.0`）
- **文献时效铁律**：近 3 年文献中位占 **31.2%**，近 5 年中位占 **49.1%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
