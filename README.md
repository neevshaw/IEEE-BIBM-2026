# Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity

Code, figures, paper, and poster for *Species-Resolved Gut Microbial Butyrogenic Potential Varies Across Hypertension Severity: A Cross-Cohort Metagenomic Analysis* (Neil Shaw and Neev Shaw, IEEE BIBM 2026).

- <a href="paper/Shaw-IEEE-BIBM-2026-UGHS.pdf" target="_blank">Paper</a>
- <a href="paper/S59220_poster.pdf" target="_blank">Poster</a>

## Background

Several human studies have linked hypertension to altered abundances of butyrate-producing taxa and reduced expression of butyrate-synthesis genes. However, these prior studies analyzed cohorts with modest sample sizes, relied on 16S rRNA sequencing, or used binary normotensive-hypertensive comparisons.

## Data

We analyzed 871 shotgun metagenomic samples from four publicly available studies (Fromentin et al., Keohane et al., Qin et al., and Zhu et al.) through the <a href="https://waldronlab.io/curatedMetagenomicData/" target="_blank">curatedMetagenomicData</a> R package. Samples were reclassified as Normal, Elevated, Stage 1 HTN, or Stage 2 HTN using the American Heart Association (AHA) criteria.

## Methods

- Taxonomic and functional abundance profiles were adjusted with MMUPHin to reduce technical variation across cohorts.
- Community-level abundances of the CoA-transferase (but/ato) and butyrate-kinase (ptb/buk) routes were compared across blood-pressure categories, along with the species-stratified contribution of *F. plautii* to the but/ato route.
- Alpha diversity was calculated for each sample using the Shannon index.
- Pairwise comparisons were performed using two-sided Wilcoxon rank-sum tests with Benjamini-Hochberg FDR correction.

## Key findings

- The ptb/buk route showed no significant pairwise differences after multiple-testing correction.
- The but/ato route showed a nominal decrease from Stage 1 to Stage 2 HTN (p = 0.024, q = 0.144).
- The *F. plautii*-stratified contribution to the but/ato route was lower in Stage 2 HTN than in the Normal, Elevated, and Stage 1 HTN groups (q = 0.029).
- Shannon diversity was modestly higher in Stage 2 than in Stage 1 HTN (q = 0.009), with no monotonic trend across categories.
