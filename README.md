# Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity

Code, figures, paper, and poster for *Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity: A Cross-Cohort Metagenomic Analysis* (Neil Shaw and Neev Shaw, IEEE BIBM 2026).

- <a href="paper/Shaw-IEEE-BIBM-2026-UGHS.pdf" target="_blank">Paper</a>
- <a href="paper/S59220_poster.pdf" target="_blank">Poster</a>

## Summary

Butyrate is a short-chain fatty acid made by gut bacteria and has been linked to blood pressure regulation. Earlier studies of butyrate production in hypertension used small cohorts, 16S taxonomic profiling, or a simple normotensive vs. hypertensive split. We pooled shotgun metagenomes from four public cohorts (871 samples) and asked how the gut microbiome's genetic potential to make butyrate changes across the four AHA blood pressure categories.

- **Batch correction.** MMUPHin cut the share of variation explained by study from 8.8% to 4.4% for MetaPhlAn 3 species and from 9.5% to 5.8% for HUMAnN 3 functional profiles (PERMANOVA on Bray-Curtis distances).
- **Butyrate routes.** The butyrate kinase (ptb/buk) route showed no significant differences. The CoA-transferase (but/ato) route showed a nominal drop from Stage 1 to Stage 2 (p = 0.024, q = 0.144).
- **F. plautii.** *Flavonifractor plautii*'s contribution to the but/ato route was lower in Stage 2 than in Stage 1 (q = 0.029).
- **Alpha diversity.** Shannon diversity was modestly higher in Stage 2 than in Stage 1 (q = 0.009), with no steady decline across categories.

## Data

Taxonomic (MetaPhlAn 3) and functional (HUMAnN 3) profiles come from the <a href="https://waldronlab.io/curatedMetagenomicData/" target="_blank">curatedMetagenomicData</a> R package. Blood pressure was not in curatedMetagenomicData for every sample, so systolic and diastolic BP were taken from each study's publication and supplementary data and matched to sample IDs.

| Cohort | curatedMetagenomicData study | Country | Samples |
|---|---|---|---|
| Fromentin et al. (MetaCardis) | `MetaCardis_2020_a` | Denmark, France, Germany | 511 |
| Qin et al. (non-diabetic) | `QinJ_2012` | China | 163 |
| Keohane et al. | `KeohaneDM_2020` | Ireland | 116 |
| Zhu et al. (controls) | `ZhuF_2020` | China | 81 |

Samples are grouped by the AHA categories:

| Category | Definition | Samples |
|---|---|---|
| Normal | SBP < 120 and DBP < 80 | 263 |
| Elevated | SBP 120-129 and DBP < 80 | 141 |
| Stage 1 | SBP 130-139 or DBP 80-89 | 266 |
| Stage 2 | SBP >= 140 or DBP >= 90 | 201 |

## Butyrate markers

| Route | KEGG Orthology |
|---|---|
| Shared step (crotonyl-CoA to butyryl-CoA) | K00248 |
| CoA-transferase (but/ato) | K01034, K01035 |
| Butyrate kinase (ptb/buk) | K00634, K00929 |

Each route's abundance is the sum of its KOs, including the shared K00248.

## Methods

**Batch correction.** MetaPhlAn 3 species abundances and HUMAnN 3 gene families (regrouped to KEGG Orthology) were batch-corrected with MMUPHin `adjust_batch`, with study as the batch and BP category, age, sex, and BMI as covariates. Study-associated variation was measured before and after correction with PERMANOVA (999 permutations) on Bray-Curtis distances and shown with principal coordinate analysis (Fig. 2).

**Butyrate routes.** Community-level abundances of the buk and but routes, and each species' contribution to the but route, were compared between every pair of BP categories with two-sided Wilcoxon rank-sum tests. P-values were BH-corrected within each of those three families (Fig. 3).

**Alpha diversity.** The Shannon index was computed for each sample from the batch-corrected MetaPhlAn 3 species abundances and compared between every pair of BP categories with two-sided Wilcoxon rank-sum tests and BH correction (Fig. 4).

All analyses were done in R with `curatedMetagenomicData`, `MMUPHin`, `vegan`, `ape`, `ggplot2`, `ggpubr`, and `rstatix`.
