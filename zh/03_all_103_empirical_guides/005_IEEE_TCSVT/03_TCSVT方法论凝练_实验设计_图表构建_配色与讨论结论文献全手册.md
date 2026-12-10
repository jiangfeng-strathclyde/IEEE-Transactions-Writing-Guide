# IEEE Transactions on Circuits and Systems for Video Technology（TCSVT）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**13.0 个**（Q1–Q3：`9.0–17.0`）
- **正式定理/引理覆盖率**：**5.5%** ｜ **数学证明覆盖率**：**2.7%**
- **Algorithm 伪代码覆盖率**：**30.0%** ｜ **复杂度分析覆盖率**：**62.3%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**9.0 张**（Q1–Q3：`7.0–12.0`）
- **表数中位**：**7.0 张**（Q1–Q3：`5.0–9.0`）
- **消融实验占比**：**70.5%** ｜ **全文开源代码占比**：**49.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'bold_underline_best_second': {'count': 96, 'pct': 43.6}, 'metric_arrows_up_down': {'count': 90, 'pct': 40.9}, 'hardware_or_real_testbed': {'count': 85, 'pct': 38.6}, 'mean_plus_minus_std': {'count': 39, 'pct': 17.7}, 'statistical_significance_tests': {'count': 14, 'pct': 6.4}, 'monte_carlo_or_crb_simulations': {'count': 8, 'pct': 3.6}}`

---

## 三、TCSVT 真刊 PDF 矢量提取高频配色 DNA（实测 `51` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#FCF4CC` `#FCE4D4` `#FCC404` `#DCE4F4` `#C4E4B4` `#C45C14` `#FCDC64` `#FCE49C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#C45C14` `#048404` `#C40404` `#548434` `#4474C4` `#1C74B4` `#142C54` `#FC7C0C`

```python
# IEEE TCSVT 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#C45C14", "#048404", "#C40404", "#548434", "#4474C4", "#1C74B4"]
FILL_COLORS   = ["#FCF4CC", "#FCE4D4", "#FCC404", "#DCE4F4", "#C4E4B4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**18.0%** ｜ **Conclusion 词数中位**：**157.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **58.5 篇**（本库 OA 实测中位 **63.0 篇**，Q1–Q3：`50.5–75.0`）
- **文献时效铁律**：近 3 年文献中位占 **45.8%**，近 5 年中位占 **67.9%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
