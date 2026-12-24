# 图示指南：已核验图片（2026-12-24）

[中文](README.zh.md) / [English](README.md)

本文件夹收录十张来自开放获取论文的图片，按综述各步骤分组。十张图均为 CC BY 4.0 许可，从 PMC Open Access 文件原样复制，未作修改。完整来源和 SHA-256 校验值见 [FIGURE_ATTRIBUTION_20261224.md](../../FIGURE_ATTRIBUTION_20261224.md)。

这些图用于说明方法，不是本套件的输出。本套件用 `skills/literature-screening/scripts/prisma_flow.py` 自行绘制 PRISMA 流程图，示例见 [prisma_flow_examples](../../skills/literature-screening/references/prisma_flow_examples/prisma_flow_example.svg)。

## PRISMA 2020 流程图

对应 `literature-screening` 和 `search-export-and-dedup`。这两个技能写出识别、筛选和纳入各阶段的计数，用来填写 PRISMA 2020 流程图。

### PRISMA 2020 流程图模板

![用于系统综述的 PRISMA 2020 流程图模板](prisma2020_flow_template_page2021.jpg)

新系统综述使用的标准 PRISMA 2020 模板。左栏是综述先前版本中的研究。中栏跟踪经数据库和注册库找到的记录，依次经过识别、去重、筛选、获取全文和资格评估。右栏对其他途径找到的记录做同样的跟踪，例如网站、机构和引文检索。灰色框只在适用时填写。可用它核对 `dedup.py` 和筛选文件写出的计数是否落在正确的框里。

来源：Page MJ, McKenzie JE, Bossuyt PM, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. PLoS Medicine. 2021;18(3):e1003583. Figure 1. [doi:10.1371/journal.pmed.1003583](https://doi.org/10.1371/journal.pmed.1003583)，[PMC8007028](https://pmc.ncbi.nlm.nih.gov/articles/PMC8007028/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### PRISMA2020 R 包的完整输出

![PRISMA_flowdiagram 函数的完整输出图](prisma2020_r_full_output_haddaway2022.jpg)

一张填好示例数字的 PRISMA 2020 流程图，每个框都有数字，包括先前研究栏和其他途径栏。它展示筛选结束后完整流程图的样子。

来源：Haddaway NR, Page MJ, Pritchard CC, McGuinness LA. PRISMA2020: An R package and Shiny app for producing PRISMA 2020-compliant flow diagrams. Campbell Systematic Reviews. 2022;18:e1230. Figure 1. [doi:10.1002/cl2.1230](https://doi.org/10.1002/cl2.1230)，[PMC8958186](https://pmc.ncbi.nlm.nih.gov/articles/PMC8958186/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### PRISMA 2020 布局变体

![四种 PRISMA 2020 布局：完整图、含先前研究、仅数据库和注册库、含其他研究](prisma2020_layout_variants_haddaway2022.jpg)

PRISMA 2020 流程图的四种布局：(a) 完整图，(b) 含先前研究，(c) 仅数据库和注册库，(d) 含其他研究。本套件同时提供完整示例和仅数据库示例，这张图说明综述没有用到某些栏时如何去掉它们。

来源：Haddaway NR, Page MJ, Pritchard CC, McGuinness LA. Campbell Systematic Reviews. 2022;18:e1230. Figure 3. [doi:10.1002/cl2.1230](https://doi.org/10.1002/cl2.1230)，[PMC8958186](https://pmc.ncbi.nlm.nih.gov/articles/PMC8958186/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### 含数据库、注册库和其他来源的实例

![检索了数据库、注册库和其他来源的新系统综述 PRISMA 2020 流程图实例](prisma2020_flow_example_rethlefsen2022.jpg)

一篇综述的流程图实例：既检索了数据库和注册库，也通过其他途径找到记录。它回答注册库记录和引文检索记录应计入哪里这类常见问题。

来源：Rethlefsen ML, Page MJ. PRISMA 2020 and PRISMA-S: common questions on tracking records and the flow diagram. Journal of the Medical Library Association. 2022;110(2):253-257. Figure 1. [doi:10.5195/jmla.2022.1449](https://doi.org/10.5195/jmla.2022.1449)，[PMC9014944](https://pmc.ncbi.nlm.nih.gov/articles/PMC9014944/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

## 去重

对应 `search-export-and-dedup`。`dedup.py` 依次按 DOI、PMID、规范化标题加年份合并记录，并写出 PRISMA 识别阶段计数。

### 去重方法的表现

![五种去重工具在五个综述数据集上的总体表现](asysd_deduplication_performance_hair2023.jpg)

五种去重工具在五个系统综述数据集上的灵敏度和特异度。它说明去重结果需要抽查：不同工具找出的重复记录数量不同，误把不同记录合并的情况也不同。

来源：Hair K, Bahor Z, Macleod M, Liao J, Sena ES. The Automated Systematic Search Deduplicator (ASySD): a rapid, open-source, interoperable tool to remove duplicate citations in biomedical systematic reviews. BMC Biology. 2023;21:189. Figure 1. [doi:10.1186/s12915-023-01686-z](https://doi.org/10.1186/s12915-023-01686-z)，[PMC10483700](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483700/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

## 引文滚雪球

对应 `search-export-and-dedup`。`snowball.py` 用 OpenAlex 查找反向引用（种子文献引用的文献）和正向引用（引用种子文献的文献）。这些记录用 `--source snowball` 加入去重，并计入 PRISMA 其他途径栏。

### 多层引文检索

![BibliZap 引文检索概览，正向和反向引用扩展两层](biblizap_citation_searching_bentegeac2026.jpg)

从种子文献出发做正向（蓝色）和反向（橙色）引用扩展，再扩展到第二层，结果按相关性得分排序。它展示 `snowball.py` 跟踪的两个方向。

来源：Bentegeac R, Le Guellec B, Leblanc V, et al. BibliZap: An exploratory evaluation of an automated multi-level citation searching tool for systematic and rapid reviews. Research Synthesis Methods. 2026. Figure 2. [doi:10.1017/rsm.2026.10079](https://doi.org/10.1017/rsm.2026.10079)，[PMC13311337](https://pmc.ncbi.nlm.nih.gov/articles/PMC13311337/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### 反向滚雪球流程

![SYMBALS 方法中的反向滚雪球流程，以 BPMN 图表示](symbals_backward_snowballing_vanhaastrecht2021.jpg)

反向滚雪球的循环：取主动学习纳入的文献，设定停止标准，开始反向滚雪球，选取并筛选下一篇，评估新纳入的文献后存入数据集。它展示滚雪球在筛选之后的位置。

来源：van Haastrecht M, Sarhan I, Yigit Ozkan B, Brinkhuis M, Spruit M. SYMBALS: A Systematic Review Methodology Blending Active Learning and Snowballing. Frontiers in Research Metrics and Analytics. 2021;6:685591. Figure 3. [doi:10.3389/frma.2021.685591](https://doi.org/10.3389/frma.2021.685591)，[PMC8193570](https://pmc.ncbi.nlm.nih.gov/articles/PMC8193570/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

## 主动学习筛选与 ASReview

对应 `literature-screening`。该技能可以把文献库导出到 ASReview LAB 筛选，再把结果导回（`asreview_io.py`）。

### ASReview LAB v.2 筛选循环

![ASReview v.2 多智能体、多专家筛选循环示意图](asreview_v2_screening_cycle_debruin2025.jpg)

ASReview v.2 的筛选循环：先验知识、给未看记录排序的模型、标注记录的筛选者，以及重新训练。智能体和多位专家可以参与同一个循环。

来源：de Bruin J, Lombaers P, Kaandorp C, et al. ASReview LAB v.2: Open-source text screening with multiple agents and a crowd of experts. Patterns. 2025;6(10):101318. Figure 1. [doi:10.1016/j.patter.2025.101318](https://doi.org/10.1016/j.patter.2025.101318)，[PMC12416088](https://pmc.ncbi.nlm.nih.gov/articles/PMC12416088/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### ASReview 模型的召回曲线

![比较 ASReview v.1 与 v.2 默认模型的召回曲线，含全图和局部放大图](asreview_v2_recall_plots_debruin2025.jpg)

van de Schoot 2018 数据集上的召回曲线：已找到的相关记录比例对已筛选记录比例，比较 v.1 和 v.2 的默认模型，并给出随机基线。曲线越早上升，说明相关记录越早被找到。放大图显示筛选的前段。

来源：de Bruin J, Lombaers P, Kaandorp C, et al. Patterns. 2025;6(10):101318. Figure 2. [doi:10.1016/j.patter.2025.101318](https://doi.org/10.1016/j.patter.2025.101318)，[PMC12416088](https://pmc.ncbi.nlm.nih.gov/articles/PMC12416088/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

### 主动学习与随机筛选的召回曲线

![主动学习与随机筛选的示例召回曲线，比较已找到的相关记录与已查看的记录](safe_recall_plot_boetje2024.jpg)

已找到的相关记录对已查看的记录，比较主动学习和随机筛选。SAFE 流程用这条曲线判断何时停止筛选。在标题和摘要筛选中查看 ASReview 进度时，可作参考。

来源：Boetje J, van de Schoot R. The SAFE procedure: a practical stopping heuristic for active learning-based screening in systematic reviews and meta-analyses. Systematic Reviews. 2024;13:81. Figure 2. [doi:10.1186/s13643-024-02502-7](https://doi.org/10.1186/s13643-024-02502-7)，[PMC10908130](https://pmc.ncbi.nlm.nih.gov/articles/PMC10908130/)。许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。

## 未覆盖的主题

DOI 和 PMID 核对（`verify_ids.py`）、偏倚风险图和森林图，没有找到经核验的 CC BY、CC0 或公有领域图片，因此这里没有收录。
