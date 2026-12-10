# IEEE Transactions on Applied Superconductivity（TAS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（220 篇实测）
- **编号公式中位**：**4.0 个**（Q1–Q3：`2.0–11.0`）
- **正式定理/引理覆盖率**：**0.5%** ｜ **数学证明覆盖率**：**0.0%**
- **Algorithm 伪代码覆盖率**：**0.0%** ｜ **复杂度分析覆盖率**：**2.7%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**6.0 张**（Q1–Q3：`5.0–9.0`）
- **表数中位**：**2.0 张**（Q1–Q3：`1.0–2.0`）
- **消融实验占比**：**0.0%** ｜ **全文开源代码占比**：**5.5%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 82, 'pct': 37.3}, 'mean_plus_minus_std': {'count': 75, 'pct': 34.1}, 'monte_carlo_or_crb_simulations': {'count': 20, 'pct': 9.1}, 'bold_underline_best_second': {'count': 9, 'pct': 4.1}, 'metric_arrows_up_down': {'count': 2, 'pct': 0.9}, 'statistical_significance_tests': {'count': 2, 'pct': 0.9}}`

---

## 三、TAS 真刊 PDF 矢量提取高频配色 DNA（实测 `24` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#04B4F4` `#ECB424` `#DC541C` `#0474BC` `#0474C4` `#049C74` `#1C74B4`
- **高频曲线/描边主色（Top Stroke HEX）**：`#ECB424` `#0474BC` `#DC541C` `#048404` `#FC7C0C` `#1C74B4` `#B4DC2C` `#345C8C`

```python
# IEEE TAS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#ECB424", "#0474BC", "#DC541C", "#048404", "#FC7C0C", "#1C74B4"]
FILL_COLORS   = ["#A4CC3C", "#04B4F4", "#ECB424", "#DC541C", "#0474BC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**32.0%** ｜ **Conclusion 词数中位**：**179.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **21.0 篇**（本库 OA 实测中位 **21.0 篇**，Q1–Q3：`15.0–29.0`）
- **文献时效铁律**：近 3 年文献中位占 **30.2%**，近 5 年中位占 **44.4%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
