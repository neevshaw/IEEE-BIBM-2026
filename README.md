# Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity

Code, figures, paper, and poster for *Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity: A Cross-Cohort Metagenomic Analysis* (Neil Shaw and Neev Shaw, IEEE BIBM 2026).

- [Paper](paper/Shaw-IEEE-BIBM-2026-UGHS.pdf)
- [Poster](paper/S59220_poster.pdf)

## Summary

Butyrate is a short-chain fatty acid made by gut bacteria and has been linked to blood pressure regulation. Earlier studies of butyrate production in hypertension used small cohorts, 16S taxonomic profiling, or a simple normotensive vs. hypertensive split. We pooled shotgun metagenomes from four public cohorts (871 samples) and asked how the gut microbiome's genetic potential to make butyrate changes across the four AHA blood pressure categories.

- **Batch correction.** MMUPHin cut the share of variation explained by study from 8.8% to 4.4% for MetaPhlAn 3 species and from 9.5% to 5.8% for HUMAnN 3 functional profiles (PERMANOVA on Bray-Curtis distances).
- **Butyrate routes.** The butyrate kinase (ptb/buk) route showed no significant differences. The CoA-transferase (but/ato) route showed a nominal drop from Stage 1 to Stage 2 (p = 0.024, q = 0.144).
- **F. plautii.** *Flavonifractor plautii*'s contribution to the but/ato route was lower in Stage 2 than in Stage 1 (q = 0.029).
- **Alpha diversity.** Shannon diversity was modestly higher in Stage 2 than in Stage 1 (q = 0.009), with no steady decline across categories.

## Data

Taxonomic (MetaPhlAn 3) and functional (HUMAnN 3) profiles come from the [curatedMetagenomicData](https://waldronlab.io/curatedMetagenomicData/) R package. Blood pressure was not in curatedMetagenomicData for every sample, so systolic and diastolic BP were taken from each study's publication and supplementary data and matched to sample IDs.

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

`data/` holds:

- `metacardis_qin_keohane_zhucontrol_metadata.csv`: sample ID, study, age, sex, BMI, SBP, DBP, and a three-level BP group (`Control` / `pHTN` / `HTN`) used as a covariate in batch correction.
- `metacardis_qin_keohane_zhucontrol_metadata_bp_stages.csv`: the same 871 samples with the AHA category in `condition`.
- `combined_humann_ko_mmuphin_adjusted.tsv`: MMUPHin-adjusted HUMAnN 3 gene families regrouped to KEGG Orthology (KO), with both community-level and species-stratified rows. It is 176 MB, over GitHub's file size limit, so it is not tracked in git.

## Butyrate markers

| Route | KEGG Orthology |
|---|---|
| Shared step (crotonyl-CoA to butyryl-CoA) | K00248 |
| CoA-transferase (but/ato) | K01034, K01035 |
| Butyrate kinase (ptb/buk) | K00634, K00929 |

Each route's abundance is the sum of its KOs, including the shared K00248.

## Layout

```
paper/      paper and poster PDFs
figures/    final figures used in the paper and poster
code/       analysis notebooks (R)
data/       sample metadata and the adjusted KO table
results/    output of code/03_butyrate_routes.ipynb
```

### Figures

| File | Shows | Paper | Poster |
|---|---|---|---|
| `figures/Figure1.tiff` | butyrate KO markers | Fig. 1 | Fig. 1 |
| `figures/Figure2.tiff` | PCoA before/after batch correction | Fig. 2 | Fig. 4 |
| `figures/Figure3.tiff` | butyrate routes and *F. plautii* across BP categories | Fig. 3 | Figs. 2 and 3 |
| `figures/Figure4.tiff` | Shannon diversity across BP categories | Fig. 4 | Fig. 5 |

### Notebooks

1. `01_batch_correction_metaphlan.ipynb`: fetches MetaPhlAn 3 species abundances, runs MMUPHin `adjust_batch` (batch = study; covariates = BP group, age, sex, BMI), and reports PERMANOVA R^2 for study before and after correction.
2. `02_batch_correction_humann.ipynb`: the same steps on community-level HUMAnN 3 pathway abundances, plus the PCoA plots in Figure 2.
3. `03_butyrate_routes.ipynb`: two-sided Wilcoxon rank-sum tests between every pair of BP categories for the buk route, the but route, and each species' contribution to the but route. P-values are BH-corrected within each of those three families. Writes Figure 3, its single panels, and the test results (`all_KO_species_pairwise_tests.tsv`) to `results/butyrate_routes/`.

## Running the code

The notebooks use an R kernel in Jupyter (R 4.5). Run them from inside `code/`.

R packages:

- Bioconductor: `curatedMetagenomicData`, `MMUPHin`
- CRAN: `vegan`, `ape`, `patchwork`, `ggplot2`, `dplyr`, `magrittr`, `data.table`, `tidyverse`, `ggpubr`, `rstatix`, `scales`

Notebooks 01 and 02 download their profiles from curatedMetagenomicData. Notebook 03 needs `data/combined_humann_ko_mmuphin_adjusted.tsv`.
