# Aim 1 step 5 — EXPLORATORY all-cell-type adjustment (8 Dec 2026)

Reference: GSE178265 control-donor nuclei (26,334; 8 cell types). Signature: 345 marker genes (readout genes excluded). NNLS deconvolution per sample. Model C = Model A + estimated DA-neuron, astrocyte and microglia shares.

**Checks.** Estimated DA-neuron share correlates with the step 2 DA score in every dataset (r 0.79 to 0.95) and is lower in PD: −7.7 percentage points (95% CI −10.1 to −5.4, p 1.6e-10, 0/9 cohorts up). Oligodendrocyte share higher in PD (+5.1 pp, p 0.0004); astrocyte (+0.2) and microglia (+0.4) shares unchanged.

| Readout (Model C, 9 cohorts) | Estimate (95% CI) | p | I² | Cohorts up |
| --- | --- | --- | --- | --- |
| SenMayo score | −0.353 SD (−0.705 to −0.001) | 0.049 | 0 | 3 |
| Brain-aging score | +0.247 SD (−0.039 to 0.533) | 0.091 | 0 | 8 |
| CellAge score | +0.012 SD (−0.485 to 0.509) | 0.96 | 43 | 3 |
| SERPINE2 | −0.033 log2 | 0.53 | 0 | 4 |
| TIMP2 | +0.118 log2 (−0.001 to 0.237) | 0.052 | 0 | 8 |
| IGFBP4 | +0.051 log2 | 0.66 | 30 | 3 |
| CTSB | −0.103 log2 | 0.33 | 51 | 3 |
| BMP6 | −0.069 log2 | 0.40 | 31 | 4 |

GSE114517 Model C: SenMayo +0.13 SD (p 0.64); brain-aging +0.06 (p 0.88); CellAge +0.44 (p 0.28); SERPINE2 −0.20 (p 0.084); others null.

Exploratory; does not replace H4/H5. Figure: `fig_cell_composition.png`.
