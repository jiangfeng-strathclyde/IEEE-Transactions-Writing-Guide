# IEEE Transactions on Microwave Theory and Techniques（TMTT）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（162 篇实测）
- **编号公式中位**：**16.0 个**（Q1–Q3：`7.0–25.0`）
- **正式定理/引理覆盖率**：**0.6%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**4.9%** ｜ **复杂度分析覆盖率**：**11.7%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**13.0 张**（Q1–Q3：`10.0–17.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–4.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**0.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 106, 'pct': 65.4}, 'mean_plus_minus_std': {'count': 71, 'pct': 43.8}, 'monte_carlo_or_crb_simulations': {'count': 27, 'pct': 16.7}, 'bold_underline_best_second': {'count': 10, 'pct': 6.2}, 'statistical_significance_tests': {'count': 2, 'pct': 1.2}, 'metric_arrows_up_down': {'count': 1, 'pct': 0.6}}`

---

## 三、TMTT 真刊 PDF 矢量提取高频配色 DNA（实测 `43` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FCFC04` `#FC8404` `#FCF4CC` `#0484FC` `#0474BC` `#FCC404` `#C40404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#048404` `#DC541C` `#74AC34` `#7C2C8C` `#ECB424` `#FCFC04` `#FC8404`

```python
# IEEE TMTT 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#048404", "#DC541C", "#74AC34", "#7C2C8C", "#ECB424"]
FILL_COLORS   = ["#A4CC3C", "#FCFC04", "#FC8404", "#FCF4CC", "#0484FC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**22.7%** ｜ **Conclusion 词数中位**：**210.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **38.0 篇**（本库 OA 实测中位 **34.0 篇**，Q1–Q3：`25.2–42.0`）
- **文献时效铁律**：近 3 年文献中位占 **26.4%**，近 5 年中位占 **40.1%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
