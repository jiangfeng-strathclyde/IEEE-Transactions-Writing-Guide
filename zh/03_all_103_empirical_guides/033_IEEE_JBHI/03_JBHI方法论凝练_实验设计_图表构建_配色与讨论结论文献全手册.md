# IEEE Journal of Biomedical and Health Informatics（JBHI）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（219 篇实测）
- **编号公式中位**：**10.0 个**（Q1–Q3：`5.0–15.0`）
- **正式定理/引理覆盖率**：**1.8%** ｜ **数学证明覆盖率**：**0.5%**
- **Algorithm 伪代码覆盖率**：**21.9%** ｜ **复杂度分析覆盖率**：**37.4%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**7.0 张**（Q1–Q3：`5.0–9.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–7.0`）
- **消融实验占比**：**41.6%** ｜ **全文开源代码占比**：**47.9%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 128, 'pct': 58.4}, 'bold_underline_best_second': {'count': 83, 'pct': 37.9}, 'statistical_significance_tests': {'count': 83, 'pct': 37.9}, 'hardware_or_real_testbed': {'count': 62, 'pct': 28.3}, 'metric_arrows_up_down': {'count': 41, 'pct': 18.7}, 'monte_carlo_or_crb_simulations': {'count': 18, 'pct': 8.2}}`

---

## 三、JBHI 真刊 PDF 矢量提取高频配色 DNA（实测 `41` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#E4F4DC` `#DCECF4` `#DCE4F4` `#FCE4D4` `#F4B484` `#FCCCAC` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#1C74B4` `#4474C4` `#84B464` `#6C8CBC` `#BC5454` `#EC7C34` `#FCC404` `#5C9CD4`

```python
# IEEE JBHI 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#1C74B4", "#4474C4", "#84B464", "#6C8CBC", "#BC5454", "#EC7C34"]
FILL_COLORS   = ["#FCF4CC", "#E4F4DC", "#DCECF4", "#DCE4F4", "#FCE4D4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**66.3%** ｜ **Conclusion 词数中位**：**177.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **49.0 篇**（本库 OA 实测中位 **48.0 篇**，Q1–Q3：`37.0–57.5`）
- **文献时效铁律**：近 3 年文献中位占 **39.3%**，近 5 年中位占 **59.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
