# IEEE Transactions on Ultrasonics, Ferroelectrics, and Frequency Control（TUFFC/T-USON）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（74 篇实测）
- **编号公式中位**：**8.0 个**（Q1–Q3：`4.0–20.5`）
- **正式定理/引理覆盖率**：**1.4%** ｜ **数学证明覆盖率**：**1.4%**
- **Algorithm 伪代码覆盖率**：**5.4%** ｜ **复杂度分析覆盖率**：**13.5%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`5.0–10.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–4.0`）
- **消融实验占比**：**2.7%** ｜ **全文开源代码占比**：**10.8%**
- **高频实验与表格规范（实测覆盖率）**：`{'mean_plus_minus_std': {'count': 41, 'pct': 55.4}, 'hardware_or_real_testbed': {'count': 32, 'pct': 43.2}, 'monte_carlo_or_crb_simulations': {'count': 17, 'pct': 23.0}, 'bold_underline_best_second': {'count': 9, 'pct': 12.2}, 'statistical_significance_tests': {'count': 8, 'pct': 10.8}, 'metric_arrows_up_down': {'count': 3, 'pct': 4.1}}`

---

## 三、TUFFC/T-USON 真刊 PDF 矢量提取高频配色 DNA（实测 `36` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4EC` `#148CDC` `#0474C4` `#EC1C24` `#1C346C` `#840404` `#DCE4F4` `#C40404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#FC0404` `#048404` `#048CDC` `#148CDC` `#14A4DC` `#047C04` `#3C5C8C` `#04BCBC`

```python
# IEEE TUFFC/T-USON 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#FC0404", "#048404", "#048CDC", "#148CDC", "#14A4DC", "#047C04"]
FILL_COLORS   = ["#FCF4EC", "#148CDC", "#0474C4", "#EC1C24", "#1C346C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**72.3%** ｜ **Conclusion 词数中位**：**178.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **46.5 篇**（本库 OA 实测中位 **42.5 篇**，Q1–Q3：`32.2–50.8`）
- **文献时效铁律**：近 3 年文献中位占 **25.2%**，近 5 年中位占 **39.5%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
