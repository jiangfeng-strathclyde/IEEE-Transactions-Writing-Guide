# IEEE Transactions on Machine Learning in Communications and Networking（TMLCN）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（115 篇实测）
- **编号公式中位**：**21.5 个**（Q1–Q3：`14.2–34.8`）
- **正式定理/引理覆盖率**：**22.6%** ｜ **数学证明覆盖率**：**17.4%**
- **Algorithm 伪代码覆盖率**：**63.5%** ｜ **复杂度分析覆盖率**：**82.6%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`5.0–11.0`）
- **表数中位**：**4.0 张**（Q1–Q3：`2.2–6.0`）
- **消融实验占比**：**16.5%** ｜ **全文开源代码占比**：**32.2%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 61, 'pct': 53.0}, 'monte_carlo_or_crb_simulations': {'count': 55, 'pct': 47.8}, 'bold_underline_best_second': {'count': 31, 'pct': 27.0}, 'mean_plus_minus_std': {'count': 18, 'pct': 15.7}, 'statistical_significance_tests': {'count': 8, 'pct': 7.0}, 'metric_arrows_up_down': {'count': 7, 'pct': 6.1}}`

---

## 三、TMLCN 真刊 PDF 矢量提取高频配色 DNA（实测 `50` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#04547C` `#A4CC3C` `#04649C` `#0474BC` `#DC541C` `#DCE4F4` `#FCC404` `#045C9C`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#4474C4` `#74AC34` `#7C2C8C` `#ECB424` `#DC541C` `#1C74B4` `#2CA42C`

```python
# IEEE TMLCN 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#4474C4", "#74AC34", "#7C2C8C", "#ECB424", "#DC541C"]
FILL_COLORS   = ["#04547C", "#A4CC3C", "#04649C", "#0474BC", "#DC541C"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**13.0%** ｜ **Conclusion 词数中位**：**237.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **46.0 篇**（本库 OA 实测中位 **44.0 篇**，Q1–Q3：`37.0–51.0`）
- **文献时效铁律**：近 3 年文献中位占 **37.3%**，近 5 年中位占 **57.3%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
