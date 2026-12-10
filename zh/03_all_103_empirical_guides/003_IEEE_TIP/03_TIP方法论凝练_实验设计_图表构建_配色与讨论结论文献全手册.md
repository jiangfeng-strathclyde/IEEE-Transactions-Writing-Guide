# IEEE Transactions on Image Processing（TIP）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**15.0 个**（Q1–Q3：`10.2–22.8`）
- **正式定理/引理覆盖率**：**15.9%** ｜ **数学证明覆盖率**：**11.8%**
- **Algorithm 伪代码覆盖率**：**35.9%** ｜ **复杂度分析覆盖率**：**60.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`7.0–11.0`）
- **表数中位**：**7.0 张**（Q1–Q3：`5.0–9.0`）
- **消融实验占比**：**78.6%** ｜ **全文开源代码占比**：**63.2%**
- **高频实验与表格规范（实测覆盖率）**：`{'bold_underline_best_second': {'count': 102, 'pct': 46.4}, 'metric_arrows_up_down': {'count': 98, 'pct': 44.5}, 'hardware_or_real_testbed': {'count': 81, 'pct': 36.8}, 'mean_plus_minus_std': {'count': 46, 'pct': 20.9}, 'monte_carlo_or_crb_simulations': {'count': 24, 'pct': 10.9}, 'statistical_significance_tests': {'count': 17, 'pct': 7.7}}`

---

## 三、TIP 真刊 PDF 矢量提取高频配色 DNA（实测 `48` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#DCECF4` `#FCE4D4` `#FCC404` `#E4F4DC` `#DCE4F4` `#4474C4` `#EC7C34`
- **高频曲线/描边主色（Top Stroke HEX）**：`#142C54` `#ACD48C` `#F4B484` `#EC7C34` `#C40404` `#4474C4` `#2C74B4` `#FCC404`

```python
# IEEE TIP 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#142C54", "#ACD48C", "#F4B484", "#EC7C34", "#C40404", "#4474C4"]
FILL_COLORS   = ["#FCF4CC", "#DCECF4", "#FCE4D4", "#FCC404", "#E4F4DC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**19.0%** ｜ **Conclusion 词数中位**：**167.5 词**
- **参考文献总量**：Crossref 无偏全量中位 **65.0 篇**（本库 OA 实测中位 **65.0 篇**，Q1–Q3：`55.0–77.0`）
- **文献时效铁律**：近 3 年文献中位占 **38.1%**，近 5 年中位占 **63.6%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
