# Honest Benchmarking of Cancer Drug-Response Prediction (GDSC2)

**Author:** Dua Zahid, BS Biotechnology, International Islamic University Islamabad

## Question
Many drug-response models report a high global correlation, but a baseline that only predicts each drug's average already scores highly because drugs differ in potency. How much does gene expression add beyond that baseline, and beyond simply knowing the cancer type?

## Data (public)
- Drug response: GDSC2 fitted dose response (release 8.4), natural-log IC50 (969 cell lines, 295 drugs, 242,036 pairs).
- Expression: Cell Model Passports RNA-seq summary (RSEM TPM, file dated 2026-03-23).
- 944 of 969 cell lines had expression data (235,800 drug-response pairs).

## Method
- log2(TPM+1); genes measured in at least 95% of models; remaining gaps filled with the gene median.
- Hold out 20% of cell lines as a test set (cell-line-blind split); 3 random seeds.
- Per-drug Ridge regression on the 2,000 most variable genes (selected using training cells only).
- Baselines: (1) drug-average, (2) drug-average within cancer type (TCGA_DESC).
- Metric: skill = 1 - SSE(model) / SSE(baseline); above 0 means better than the baseline.
- Lab check: RNA-seq came from two sources (Broad, Sanger); I repeated the analysis after centering each gene within each source, using training cells only.

## Results
| Quantity | Value |
|---|---|
| Global r, drug-average baseline | about 0.84 |
| Global r, Ridge model | about 0.89 |
| Median skill vs drug-average (mean of 3 splits) | 0.29 (0.25 to 0.32) |
| Median skill of tissue baseline vs drug-average | 0.18 |
| Median skill of model vs tissue baseline | 0.14 (0.12 to 0.19) |
| Drug x split combinations where model beats tissue baseline | 95.8% |
| Classifier AUC for Broad vs Sanger from expression | 1.0 |

Main takeaways:
1. Global correlation is dominated by drug potency; per-drug skill is more informative.
2. A large share of the model's gain over the drug-average baseline is available from cancer type alone.
3. Expression still adds signal beyond cancer type for most drugs.
4. A classifier can tell the two RNA-seq sources apart from expression with AUC = 1.0, although they overlap in the top 2 principal components (see fig1). Results were nearly identical with and without lab-centering (median skill 0.262 vs 0.261 on one split).

## Limitations
- One model family (Ridge); no deep learning or tuning beyond the regularization strength.
- Cell-line-blind split only; no drug-blind or cross-dataset validation.
- Tissue labels are coarse (178 lines are UNCLASSIFIED).
- Cell lines are not patients; this does not support any clinical claim.
- The lab effect is not fully explained; I did not separate technical from biological differences.

## Reproduce
analysis_notebook.ipynb is my working log, with cells in the order I ran them. A cleaned, single-run version is a planned next step. Data files are not included; download links are in the notebook.

## Figures
See `results/`.
