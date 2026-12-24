# Visual guide: verified figures (2026-12-24)

[中文](README.zh.md) / [English](README.md)

This folder holds ten figures from open-access papers, grouped by the step of a review where each one helps. All ten are licensed CC BY 4.0 and are copied unchanged from the PMC Open Access files. Full source details and SHA-256 checksums are in [FIGURE_ATTRIBUTION_20261224.md](../../FIGURE_ATTRIBUTION_20261224.md).

The figures explain methods. They are not outputs of this suite. The suite draws its own PRISMA flow diagrams with `skills/literature-screening/scripts/prisma_flow.py`; see the examples in [prisma_flow_examples](../../skills/literature-screening/references/prisma_flow_examples/prisma_flow_example.svg).

## PRISMA 2020 flow diagrams

Used by `literature-screening` and `search-export-and-dedup`, which write the identification, screening, and inclusion counts that fill a PRISMA 2020 flow diagram.

### PRISMA 2020 flow diagram template

![PRISMA 2020 flow diagram template for systematic reviews](prisma2020_flow_template_page2021.jpg)

The standard PRISMA 2020 template for new systematic reviews. The left column holds studies from earlier versions of the review. The middle column follows records found through databases and registers, from identification through duplicate removal, screening, retrieval, and eligibility. The right column does the same for records found by other methods, such as websites, organisations, and citation searching. Grey boxes are filled only when they apply. Use it to check that the counts written by `dedup.py` and the screening files land in the right boxes.

Source: Page MJ, McKenzie JE, Bossuyt PM, et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. PLoS Medicine. 2021;18(3):e1003583. Figure 1. [doi:10.1371/journal.pmed.1003583](https://doi.org/10.1371/journal.pmed.1003583), [PMC8007028](https://pmc.ncbi.nlm.nih.gov/articles/PMC8007028/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Full output of the PRISMA2020 R package

![Full output plot from the PRISMA_flowdiagram function](prisma2020_r_full_output_haddaway2022.jpg)

A filled PRISMA 2020 diagram with example numbers in every box, including the previous-studies column and the other-methods column. It shows what a completed diagram looks like once screening is finished.

Source: Haddaway NR, Page MJ, Pritchard CC, McGuinness LA. PRISMA2020: An R package and Shiny app for producing PRISMA 2020-compliant flow diagrams. Campbell Systematic Reviews. 2022;18:e1230. Figure 1. [doi:10.1002/cl2.1230](https://doi.org/10.1002/cl2.1230), [PMC8958186](https://pmc.ncbi.nlm.nih.gov/articles/PMC8958186/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### PRISMA 2020 layout variants

![Four PRISMA 2020 layouts: full plot, previous studies included, databases and registers only, other studies included](prisma2020_layout_variants_haddaway2022.jpg)

The four layouts of the PRISMA 2020 diagram: (a) the full plot, (b) previous studies included, (c) databases and registers only, and (d) other studies included. The suite ships both a full example and a databases-only example, and this figure shows how the columns are dropped when a review did not use them.

Source: Haddaway NR, Page MJ, Pritchard CC, McGuinness LA. Campbell Systematic Reviews. 2022;18:e1230. Figure 3. [doi:10.1002/cl2.1230](https://doi.org/10.1002/cl2.1230), [PMC8958186](https://pmc.ncbi.nlm.nih.gov/articles/PMC8958186/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Worked example with databases, registers, and other sources

![Example PRISMA 2020 flow diagram for new systematic reviews which included searches of databases, registers and other sources](prisma2020_flow_example_rethlefsen2022.jpg)

An example diagram for a review that searched databases and registers and also found records by other methods. It answers common questions about where records from registers and from citation searching are counted.

Source: Rethlefsen ML, Page MJ. PRISMA 2020 and PRISMA-S: common questions on tracking records and the flow diagram. Journal of the Medical Library Association. 2022;110(2):253-257. Figure 1. [doi:10.5195/jmla.2022.1449](https://doi.org/10.5195/jmla.2022.1449), [PMC9014944](https://pmc.ncbi.nlm.nih.gov/articles/PMC9014944/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Deduplication

Used by `search-export-and-dedup`. `dedup.py` merges records by DOI, then PMID, then normalized title and year, and writes the PRISMA identification counts.

### Performance of deduplication methods

![Overall performance of deduplication methods across five review datasets](asysd_deduplication_performance_hair2023.jpg)

Sensitivity and specificity of five deduplication tools on five systematic review datasets. It shows why a deduplication step should be checked: tools differ in how many duplicates they catch and how many distinct records they wrongly merge.

Source: Hair K, Bahor Z, Macleod M, Liao J, Sena ES. The Automated Systematic Search Deduplicator (ASySD): a rapid, open-source, interoperable tool to remove duplicate citations in biomedical systematic reviews. BMC Biology. 2023;21:189. Figure 1. [doi:10.1186/s12915-023-01686-z](https://doi.org/10.1186/s12915-023-01686-z), [PMC10483700](https://pmc.ncbi.nlm.nih.gov/articles/PMC10483700/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Citation snowballing

Used by `search-export-and-dedup`. `snowball.py` uses OpenAlex to find backward citations (works cited by the seeds) and forward citations (works that cite the seeds). Those records are added to deduplication with `--source snowball` and counted in the PRISMA other-methods column.

### Multi-level citation searching

![Overview of BibliZap citation searching, with forward and backward citation expansion over two depths](biblizap_citation_searching_bentegeac2026.jpg)

Forward (blue) and backward (orange) citation expansion from seed articles, repeated to a second depth, with results ranked by a relevance score. It shows the two directions that `snowball.py` follows.

Source: Bentegeac R, Le Guellec B, Leblanc V, et al. BibliZap: An exploratory evaluation of an automated multi-level citation searching tool for systematic and rapid reviews. Research Synthesis Methods. 2026. Figure 2. [doi:10.1017/rsm.2026.10079](https://doi.org/10.1017/rsm.2026.10079), [PMC13311337](https://pmc.ncbi.nlm.nih.gov/articles/PMC13311337/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Backward snowballing process

![Backward snowballing process in the SYMBALS method, drawn as a BPMN diagram](symbals_backward_snowballing_vanhaastrecht2021.jpg)

The backward snowballing loop: take active learning inclusions, define a stopping criterion, start backward snowballing, select and screen the next paper, and evaluate new inclusions before storing them. It shows where snowballing sits after screening.

Source: van Haastrecht M, Sarhan I, Yigit Ozkan B, Brinkhuis M, Spruit M. SYMBALS: A Systematic Review Methodology Blending Active Learning and Snowballing. Frontiers in Research Metrics and Analytics. 2021;6:685591. Figure 3. [doi:10.3389/frma.2021.685591](https://doi.org/10.3389/frma.2021.685591), [PMC8193570](https://pmc.ncbi.nlm.nih.gov/articles/PMC8193570/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Active-learning screening and ASReview

Used by `literature-screening`, which can export the library for screening in ASReview LAB and import the results back (`asreview_io.py`).

### ASReview LAB v.2 screening cycle

![Schematic overview of the multiagent, multiexpert screening cycle in ASReview v.2](asreview_v2_screening_cycle_debruin2025.jpg)

The screening cycle in ASReview v.2: prior knowledge, a model that ranks unseen records, the reviewer who labels them, and retraining. Agents and several experts can take part in the same cycle.

Source: de Bruin J, Lombaers P, Kaandorp C, et al. ASReview LAB v.2: Open-source text screening with multiple agents and a crowd of experts. Patterns. 2025;6(10):101318. Figure 1. [doi:10.1016/j.patter.2025.101318](https://doi.org/10.1016/j.patter.2025.101318), [PMC12416088](https://pmc.ncbi.nlm.nih.gov/articles/PMC12416088/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Recall plots for ASReview models

![Recall plots comparing the default models in ASReview v.1 with those in v.2, full view and zoomed view](asreview_v2_recall_plots_debruin2025.jpg)

Recall curves on the van de Schoot 2018 dataset: the share of relevant records found against the share of records screened, for the default models in v.1 and v.2, with a random baseline. A curve that rises early means relevant records are found sooner. The zoomed panel shows the first part of screening.

Source: de Bruin J, Lombaers P, Kaandorp C, et al. Patterns. 2025;6(10):101318. Figure 2. [doi:10.1016/j.patter.2025.101318](https://doi.org/10.1016/j.patter.2025.101318), [PMC12416088](https://pmc.ncbi.nlm.nih.gov/articles/PMC12416088/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Recall plot for active learning versus random screening

![Example recall plot comparing relevant records found against records viewed for active learning versus random screening](safe_recall_plot_boetje2024.jpg)

Relevant records found against records viewed, for active learning and for random screening. The SAFE procedure uses this curve to decide when to stop screening. It is a useful reference when reading ASReview progress during title and abstract screening.

Source: Boetje J, van de Schoot R. The SAFE procedure: a practical stopping heuristic for active learning-based screening in systematic reviews and meta-analyses. Systematic Reviews. 2024;13:81. Figure 2. [doi:10.1186/s13643-024-02502-7](https://doi.org/10.1186/s13643-024-02502-7), [PMC10908130](https://pmc.ncbi.nlm.nih.gov/articles/PMC10908130/). License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Not covered

No CC BY, CC0, or public-domain figure was verified for DOI and PMID checks (`verify_ids.py`) or for risk-of-bias and forest plots, so none is included here.
