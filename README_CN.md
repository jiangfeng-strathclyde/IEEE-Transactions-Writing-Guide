# IEEE Transactions 全系列 116 刊实证写作指南（中英双语）

<p align="center">
  <a href="./README.md"><b>English</b></a> | <b>简体中文</b>
</p>

<p align="center">
  <em>一套基于 <b>12,716 篇合法开放获取全文</b> 与 <b>112 本在刊 Crossref 无偏基线</b> 实证提炼的 <b>IEEE Transactions 全系列 116 刊写作百科</b>——涵盖选刊路由、科学问题构建、结构对标、真刊矢量配色与投稿前自检清单。</em>
</p>

> 本仓库为 [**Athena**](https://github.com/jiangfeng-strathclyde/Athena) 的姊妹开源写作指南库，**仅包含纯 Markdown 原创指南与总览信息图**——不含任何受版权保护的 PDF 原文、不含论文大段原文摘录、不含冗余二进制大文件。

<p align="center">
  <img src="./assets/ieee_trans_empirical_overview_zh.png" alt="IEEE Transactions 全系列 112 本在刊写作基因实证全景（12,716 篇真刊全文）" width="100%">
</p>

---

## 基于 12,716 篇真刊全文的 IEEE Trans 六大实证“硬规律”

1. **数学定理圣殿 Top 5（定理覆盖率）**：`TIT` (**98.2%**) · `TAC` (**97.7%**) · `TCNS` (**93.3%**) · `TSP` (**85.9%**) · `TSIPN` (**82.5%**)
2. **公式密度天花板 Top 5（中位公式数）**：`TIT` (**63.5**) · `TSP` (**55.0**) · `TWC` (**49.5**) · `TCOM` (**45.0**) · `TSIPN` (**41.0**)
3. **“要不要单设 Related Work？”极端分化**：
   - **必设派 Top 5**：`TMM` (**94.5%**) · `TCSVT` (**87.3%**) · `TNSM` (**86.1%**) · `TIP` (**84.8%**) · `TSE` (**83.0%**)
   - **0% 独立 RW 硬件/物理派**：`TPEL` (**0.0%**) · `TAP` (**0.0%**) · `TIA` (**0.0%**) · `TUFFC/T-USON` (**0.0%**) · `TAS` (**0.0%**)
4. **全文开源代码率 Top 5**：`TSE` (**80.9%**) · `TPAMI` (**68.5%**) · `TASLP` (**65.5%**) · `TDSC` (**63.4%**) · `TIP` (**63.2%**)
5. **重硬件波形/实物图派 Top 5（中位图数）**：`TPEL` (**15.0 图**) · `T-RO` (**14.0 图**) · `TMTT` (**13.0 图**) · `TVLSI` (**13.0 图**) · `TCAS-I` (**12.5 图**)
6. **多基准密集打榜大表派 Top 5（中位表数）**：`TPAMI` (**8.0 表**) · `TSE` (**8.0 表**) · `TIP` (**7.0 表**) · `TCSVT` (**7.0 表**) · `TMM` (**7.0 表**)

---

## 仓库目录结构（纯 `.md` 极简双语架构）

```text
IEEE-Transactions-Writing-Guide/
├── README.md                              # 英文主首页
├── README_CN.md                           # 简体中文首页（本页）
├── LICENSE                                # CC-BY-4.0 开源许可
├── en/                                    # 完整英文版（574 份纯 .md 指南）
└── zh/                                    # 完整中文版（574 份纯 .md 指南）
    ├── 00_fundamentals/                   #   ├── 科研写作启蒙 + 跨期刊科学问题构建总纲
    ├── 01_all_116_landscape/              #   ├── 全 116 刊全景总纲 + 10 大学科分册 + 10 组近亲分流表
    ├── 02_flagship_9_deep_dive/           #   ├── 9 大旗舰刊精雕五册深库（TSP/TKDE/TPAMI/TWC/TMC/TGRS/TNNLS/TIM/TSIPN）
    └── 03_all_103_empirical_guides/       #   └── 全 112 在刊实证总表 + 103 刊双轨五册手册
```

---

## 快速上手（中文版核心入口）

| 步骤 | 推荐阅读 | 直达入口 |
| :---: | :--- | :--- |
| **1** | **全 116 刊全景总对照与近亲选刊路由总纲**（五大写作阵营 + 10 组双胞胎期刊分流 + 更名/停刊核验） | [`zh/01_all_116_landscape/00_IEEE_Transactions全116刊全景总对照表与跨刊选刊路由总纲.md`](./zh/01_all_116_landscape/00_IEEE_Transactions全116刊全景总对照表与跨刊选刊路由总纲.md) |
| **2** | **全 112 本在刊 IEEE Trans 双轨实证量化总表**（Crossref 无偏基线 + 12,716 篇真刊全文指标一键对标） | [`zh/03_all_103_empirical_guides/00_全112在刊IEEE_Trans实证量化总对照表.md`](./zh/03_all_103_empirical_guides/00_全112在刊IEEE_Trans实证量化总对照表.md) |
| **3** | **跨期刊科学问题构建与新问题切入总纲**（8 大新问题切入母范式 + 纯外行启蒙） | [`zh/00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md`](./zh/00_fundamentals/01_跨期刊科学问题构建与新问题切入总纲.md) · [`00_启蒙`](./zh/00_fundamentals/00_给纯外行的科研论文启蒙_到底什么是科研论文.md) |
| **4** | **点进目标期刊 `00`–`04` 五册实操手册**（全景画像 / 立题指南 / 门面引言 / 方法图表配色 / LaTeX 模板与自检清单） | [`zh/02_flagship_9_deep_dive/`](./zh/02_flagship_9_deep_dive/) · [`zh/03_all_103_empirical_guides/`](./zh/03_all_103_empirical_guides/) |

---

## 版权合规与许可声明

- **纯原创 Markdown 指南**：本仓库**不含任何论文 PDF**、**不含受版权保护的论文完整摘要或大段原文摘录**，仅呈现基于公开学术接口提炼的原创方法论与事实性聚合统计。
- **开源许可**：采用 [CC-BY-4.0](./LICENSE) 许可，欢迎注明出处自由阅读与分享。
