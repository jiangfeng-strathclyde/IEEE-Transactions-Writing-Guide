# IEEE Transactions on Radar Systems（TRS）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（32 篇实测）
- **编号公式中位**：**23.0 个**（Q1–Q3：`13.5–34.5`）
- **正式定理/引理覆盖率**：**9.4%** ｜ **数学证明覆盖率**：**3.1%**
- **Algorithm 伪代码覆盖率**：**37.5%** ｜ **复杂度分析覆盖率**：**59.4%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**11.0 张**（Q1–Q3：`9.8–14.0`）
- **表数中位**：**3.0 张**（Q1–Q3：`1.5–3.5`）
- **消融实验占比**：**12.5%** ｜ **全文开源代码占比**：**15.6%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 23, 'pct': 71.9}, 'mean_plus_minus_std': {'count': 12, 'pct': 37.5}, 'monte_carlo_or_crb_simulations': {'count': 10, 'pct': 31.2}, 'bold_underline_best_second': {'count': 7, 'pct': 21.9}, 'metric_arrows_up_down': {'count': 2, 'pct': 6.2}}`

---

## 三、TRS 真刊 PDF 矢量提取高频配色 DNA（实测 `25` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FCF4CC` `#DC541C` `#0474BC` `#DCECFC` `#FCCCCC` `#DCECF4` `#FCC404`
- **高频曲线/描边主色（Top Stroke HEX）**：`#0474BC` `#DC541C` `#7C2C8C` `#ECB424` `#1C74B4` `#6C8CBC` `#FC7C0C` `#D4B454`

```python
# IEEE TRS 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#0474BC", "#DC541C", "#7C2C8C", "#ECB424", "#1C74B4", "#6C8CBC"]
FILL_COLORS   = ["#A4CC3C", "#FCF4CC", "#DC541C", "#0474BC", "#DCECFC"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**21.9%** ｜ **Conclusion 词数中位**：**380.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **40.0 篇**（本库 OA 实测中位 **39.5 篇**，Q1–Q3：`31.8–54.2`）
- **文献时效铁律**：近 3 年文献中位占 **34.4%**，近 5 年中位占 **46.8%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
