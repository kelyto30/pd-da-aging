# Aim 1 step 3 — PD vs control meta-analysis (8 Dec 2026)

9 pooled cohorts, 73 controls, 94 PD. Model A = PD + sex + age (where recorded for every donor); Model B = Model A + dopamine-neuron score. Random-effects (REML) meta-analysis. Positive = higher in PD.

## Pre-registered results

| Readout | Model | k | Estimate (95% CI) | p | q (BH, family) | I² | Cohorts up |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **H4 SenMayo score (SD)** | A | 9 | 0.415 (0.088 to 0.742) | 0.013 | – | 0 | 7 |
| **H4 SenMayo score (SD)** | **B (primary)** | 9 | **−0.314 (−0.666 to 0.039)** | **0.081** | – | 3 | 3 |
| H5 IGFBP4 (log2FC) | A | 8 | 0.197 (0.105 to 0.290) | 3.0e-5 | 0.00015 | 0 | 4 |
| H5 IGFBP4 | B | 8 | 0.169 (0.027 to 0.310) | 0.020 | 0.099 | 0 | 5 |
| H5 TIMP2 | A | 9 | 0.136 (0.024 to 0.249) | 0.018 | 0.044 | 18 | 7 |
| H5 TIMP2 | B | 9 | 0.109 (−0.063 to 0.280) | 0.21 | 0.36 | 45 | 8 |
| H5 CTSB | A | 9 | −0.136 (−0.347 to 0.074) | 0.20 | 0.26 | 55 | 3 |
| H5 CTSB | B | 9 | −0.183 (−0.471 to 0.105) | 0.21 | 0.36 | 64 | 4 |
| H5 SERPINE2 | A | 9 | −0.188 (−0.460 to 0.083) | 0.17 | 0.26 | 80 | 2 |
| H5 SERPINE2 | B | 9 | −0.050 (−0.355 to 0.256) | 0.75 | 0.75 | 75 | 4 |
| H5 BMP6 | A | 9 | 0.000 (−0.085 to 0.085) | 1.00 | 1.00 | 0 | 4 |
| H5 BMP6 | B | 9 | −0.063 (−0.238 to 0.113) | 0.48 | 0.60 | 48 | 3 |
| Brain-aging score (LU_AGING_BRAIN_UP) | A | 9 | 0.608 (0.085 to 1.130) | 0.023 | 0.045 | 63 | 7 |
| Brain-aging score | **B** | 9 | **0.454 (0.128 to 0.780)** | 0.0064 | **0.025** | 0 | 6 |
| CellAge score | A | 9 | 0.719 (0.365 to 1.074) | 7.0e-5 | 0.00028 | 21 | 8 |
| CellAge score | B | 9 | −0.008 (−0.567 to 0.551) | 0.98 | 0.98 | 64 | 4 |
| CDKN1A | A / B | 9 | 0.139 / −0.127 | 0.31 / 0.51 | 0.31 / 0.85 | | |
| CDKN2A | A / B | 9 | 0.064 / −0.021 | 0.065 / 0.64 | 0.087 / 0.85 | | |

Genome-wide (14,591 genes in ≥4 cohorts): Model A 2,599 genes at FDR < 0.05 (993 up, 1,606 down; top DDC, SLC18A2, FGF13, ALDH1A1); Model B 333 (199 up, 134 down; e.g. GAD1 +0.78, RELN +0.71, H2AC6 +0.57).

H4 sensitivity (Model B): all 16 analyses negative (−0.22 to −0.43); p 0.03 to 0.24 (only leaving out GSE7621 or GSE49036 gives p < 0.05). Full table: `sensitivity_H4_H5_modelB_output.txt`.

Staging (GSE49036, per Braak step): SenMayo +0.287 SD (p 0.073) in Model A, +0.163 (p 0.33) in Model B; stage means −0.38, −0.35, 0.09, 0.51 while the DA score falls 0.64 → −0.49. SERPINE2 +0.098 log2 per stage (p 0.020; Model B p 0.075).

GSE20141 (pars compacta, separate): SenMayo +1.04 SD (p 0.020) Model A, +0.97 (p 0.005) Model B; H5 genes null. Low array quality (step 2).

Figures: `fig_H4_forest.png` (SenMayo score per cohort, Models A and B), `fig_H5_forest_modelB.png` (the five Aim 2 genes, Model B).
