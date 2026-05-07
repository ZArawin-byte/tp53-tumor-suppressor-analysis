# TP53 Tumor Suppressor Analysis

Exploratory analysis of how *TP53* mutation status relates to cancer stage at diagnosis and patient survival across multiple cancer types, using clinical and mutation data from [The Cancer Genome Atlas (TCGA)](https://www.cancer.gov/ccg/research/genome-sequencing/tcga).

Developed during my Summer 2024 computational research internship at the **Fred Hutchinson Cancer Center**.

## Background

*TP53* is one of the most frequently mutated genes in human cancers. It normally functions as a tumor suppressor — when DNA damage is detected, *TP53* triggers repair pathways or programmed cell death so damaged cells don't proliferate. When *TP53* itself is mutated, that safety mechanism breaks down, which is associated with more aggressive disease in many cancer types.

This analysis explores two questions in TCGA pan-cancer data:

1. Does the distribution of cancer stage (AJCC stage) at diagnosis differ between patients with and without a *TP53* mutation?
2. Does survival time (days to death) differ by *TP53* mutation status, both overall and across individual cancer types?

## Data

`tcga_tp53_clinical.csv` — TCGA clinical and mutation data, including:

| Column | Description |
| --- | --- |
| `TP53_mutation` | *TP53* mutation status for each patient |
| `ajcc_stage` | AJCC clinical cancer stage at diagnosis |
| `days_to_death` | Survival time, in days |
| `cancer_type` | TCGA cancer-type abbreviation |

The pipeline filters out rows missing any of these fields before analysis.

## Methods

- Data wrangling with **`dplyr`**
- Visualization with **`ggplot2`**, including faceting by `cancer_type` to compare patterns across cancers
- Plot types:
  - Grouped bar charts — cancer stage distribution by mutation status
  - Boxplots — survival time by mutation status (overall and per-cancer-type)

## How to run

Open `tumor_suppressor.Rmd` in RStudio and run the chunks in order. Required packages:

```r
install.packages(c("readr", "dplyr", "ggplot2"))
```

Then knit the document or execute chunks interactively.

## Reflection

This was my first deeper dive into working with biomedical data and using R for exploratory analysis. The goal wasn't to publish findings — it was to learn how to get from raw clinical data to a visualization that helps a researcher see something they didn't see before. Along the way I picked up working with TCGA's data conventions, handling missingness in clinical fields, and using `facet_wrap` to compare patterns across many cancer types in a single view.

## Author

**Zahra Waezzada** · [GitHub](https://github.com/ZArawin-byte) · [LinkedIn](https://www.linkedin.com/in/zahra-waezzada-a4a86a288)
