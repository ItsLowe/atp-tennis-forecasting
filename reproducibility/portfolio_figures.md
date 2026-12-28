# Portfolio figures: source and regeneration

## Source

All three images redraw **dissertation-reported aggregate results**. The source is Zhiheng Huang's *When Ratings and Markets Disagree: TTT-Informed Covariate Models for Tennis Match Prediction*, MSc in Statistics and Sustainability, Trinity College Dublin, August 2026.

The CSVs were checked against Table 4.3, Figures 4.1/4.2 and the sixteen Figure 4.3 values in its accompanying text. All 20 rows and 44 numerical result/count cells matched the source.

Page references are one-based PDF viewer pages. Printed chapter pages are 13 lower for these results. The original PDF is not included in this repository.

## Input-to-image map

Inputs are in [the reviewed aggregate directory](../outputs/selected_results/reported_aggregates/), with a [provenance note](../outputs/selected_results/README.md).

| Reviewed input | Public image | Source | Population |
|---|---|---|---|
| `figure_4_1_gap_reduction_reported.csv` | [test_gap_reduction.png](../figures/test_gap_reduction.png) | Figure 4.1, PDF p.57 | All 7,725 test matches, 2023-2025 |
| `figure_4_2_disagreement_by_uncertainty_reported.csv` | [disagreement_by_uncertainty.png](../figures/disagreement_by_uncertainty.png) | Figure 4.2, PDF p.60 | All test matches within each training-defined uncertainty group |
| `figure_4_3_disagreement_logloss_reported.csv` | [disagreement_logloss_by_uncertainty.png](../figures/disagreement_logloss_by_uncertainty.png) | Figure 4.3/text, PDF pp.61-62 | 1,496 test disagreement matches; subgroup n = 332/396/377/391 |
| `table_4_3_primary_test_results_reported.csv` | README metric table only | Table 4.3, PDF p.55 | All 7,725 test matches |

Formatting restores trailing zeros (21.7 to 21.70%) without changing values. Figure 4.1 percentages are read directly, not recalculated.

## Source checksums

SHA-256 checksums:

| File | SHA-256 |
|---|---|
| Dissertation PDF (not included) | `bf06fce4888d91ac6812c7acc815f9925fbaddd6e8d55472906fa2b8b06ef3e2` |
| `figure_4_1_gap_reduction_reported.csv` | `eb692ace73af88ddb38b629c1c8923e425df243a82bf67fba4712a48385255cd` |
| `figure_4_2_disagreement_by_uncertainty_reported.csv` | `affa41a6080051a51263b61f6a7f251ce3ae16e1d8b12cd18be5d71be2bc3fe6` |
| `figure_4_3_disagreement_logloss_reported.csv` | `9436eb55817b6279d458a45783f4092e3a3f8a1d539a6eace2fd928f05c2d940` |
| `table_4_3_primary_test_results_reported.csv` | `07d2ea3a95c8e16cfeded73031606dbbecb543a47e129b785ba0506e31dc5a02` |

## Numerical precision and interpretation

Gap closure is `100 * (TTT log loss - model log loss) / (TTT log loss - bookmaker log loss)`, evaluated separately on the full test set and disagreement subset.

Figure 4.1 reports primary logistic 57.3% and primary NN 58.8%. Rounded Table 4.3 entries yield approximately 57.323944% and 58.732394%; the latter rounds to 58.7% at one decimal. Some extension percentages also differ when recomputed from four-decimal tables. PDF p.57 reports a benchmark gap of 0.0709, whereas displayed entries give 0.6576 - 0.5866 = 0.0710.

These differences are consistent with rounding in the published tables. The labels published in Figure 4.1 are kept.

Disagreement-subset closures 69.6% and 75.1% are explicitly reported on PDF pp.59-60; they are not overall test closures. Full-sample disagreement is 18.25% (7,145/39,154), while test disagreement is 19.37% (1,496/7,725).

TTT uncertainty is the combined standard deviation of the two estimated skills. Training quartile cutoffs were held fixed. Cutoff values and all-test-group denominators are not in the CSVs. Do not assume equal test groups or use Figure 4.3 subset counts as Figure 4.2 denominators.

## Regeneration

Run from the repository root. Choose one presentation helper:

```sh
python3 reproducibility/make_portfolio_figures.py
```

This script produced the published PNGs (Matplotlib 3.10.8, Agg backend, DejaVu Sans, 200 dpi). It reads only three reviewed aggregate CSVs, guards their SHA-256 hashes, checks displayed text bounds and writes exactly the three named PNGs. It does not source R or read raw/processed research data.

```sh
Rscript --vanilla R/15_make_portfolio_figures.R
```

The base R alternative is untested. It uses `utils`, `tools`, `graphics` and `grDevices`, with no external packages. MD5 byte guards identify the same reviewed CSVs; these are consistency checks, not security authentication. Its typography and layout may differ from Matplotlib. Running it replaces the same three PNG paths.

Neither helper continues the research pipeline. The author confirms permission for public display of the existing aggregate CSVs and three author-created figures. The figures remain attributed to the dissertation and Tennis-Data as the underlying match/odds source. This does not authorize redistribution of source workbooks or match-level records. Scripts 01-14 are not needed for these images. Rerunning the full analysis needs the [research pipeline](pipeline.md), [environment](environment.md), [input inventory](dependencies.md), the Tennis-Data workbooks and substantial computation.
