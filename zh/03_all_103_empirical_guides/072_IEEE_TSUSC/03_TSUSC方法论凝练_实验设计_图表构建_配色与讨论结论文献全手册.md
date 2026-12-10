# IEEE Transactions on Sustainable Computing（TSUSC）方法论凝练、实验设计、图表构建、真刊配色与文献全手册

---

## 一、方法论与理论深度标尺（25 篇实测）
- **编号公式中位**：**16.0 个**（Q1–Q3：`3.8–23.0`）
- **正式定理/引理覆盖率**：**12.0%** ｜ **数学证明覆盖率**：**8.0%**
- **Algorithm 伪代码覆盖率**：**44.0%** ｜ **复杂度分析覆盖率**：**76.0%**
- **编排建议**：严格遵守“问题形式化/物理模型 → 核心机理与推导 → 伪代码/复杂度 → 理论分析（长证明移 Appendix）”的清晰层次。

---

## 二、实验与图表规模标尺
- **图数中位**：**8.0 张**（Q1–Q3：`6.0–10.0`）
- **表数中位**：**5.0 张**（Q1–Q3：`3.0–6.0`）
- **消融实验占比**：**4.0%** ｜ **全文开源代码占比**：**44.0%**
- **高频实验与表格规范（实测覆盖率）**：`{'hardware_or_real_testbed': {'count': 18, 'pct': 72.0}, 'bold_underline_best_second': {'count': 5, 'pct': 20.0}, 'metric_arrows_up_down': {'count': 1, 'pct': 4.0}, 'monte_carlo_or_crb_simulations': {'count': 1, 'pct': 4.0}, 'mean_plus_minus_std': {'count': 1, 'pct': 4.0}, 'statistical_significance_tests': {'count': 1, 'pct': 4.0}}`

---

## 三、TSUSC 真刊 PDF 矢量提取高频配色 DNA（实测 `13` 篇含矢量图 PDF）
- **高频框图/柱状填充色（Top Fill HEX）**：`#A4CC3C` `#FCF4CC` `#1C74B4` `#BC9404` `#CCE4F4` `#FCFC04` `#0474BC` `#047C04`
- **高频曲线/描边主色（Top Stroke HEX）**：`#048404` `#1C74B4` `#FCA404` `#FC7C0C` `#D4242C` `#2CA42C` `#0474BC` `#047C04`

```python
# IEEE TSUSC 实测真刊矢量色板（Matplotlib 直接调用）
STROKE_COLORS = ["#048404", "#1C74B4", "#FCA404", "#FC7C0C", "#D4242C", "#2CA42C"]
FILL_COLORS   = ["#A4CC3C", "#FCF4CC", "#1C74B4", "#BC9404", "#CCE4F4"]
```

---

## 四、讨论、结论与参考文献配比
- **独立 Discussion 节占比**：**15.4%** ｜ **Conclusion 词数中位**：**276.0 词**
- **参考文献总量**：Crossref 无偏全量中位 **None 篇**（本库 OA 实测中位 **46.5 篇**，Q1–Q3：`38.8–55.2`）
- **文献时效铁律**：近 3 年文献中位占 **30.6%**，近 5 年中位占 **55.0%**。务必保证核心近 3–5 年本刊与顶会前沿覆盖率！
