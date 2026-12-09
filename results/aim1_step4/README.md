# Aim 1 step 4 — validation in held-out GSE114517 (8 Dec 2026)

Substantia nigra RNA-seq, 12 non-demented controls vs 17 PD with dementia (age, sex, RIN for all). 60,498 Ensembl features -> 35,378 genes; 11,874 kept after filtering. Low depth: 0.1 to 2.9 million reads per sample. SLC6A3 filtered out (7/8 DA genes). Dopamine-neuron score PD minus control -0.73 SD.

| Test (pre-registered) | Result |
| --- | --- |
| **Model B signature (333 meta genes, FDR < 0.05)** | 231 measured; **71.4% same direction**, binomial p = 5.8e-11; Spearman rho 0.27 (p 4.5e-5) |
| Model A signature (2,599 genes) | 2,300 measured; 88.4% same direction (p < 1e-300); rho 0.80 |
| H4 SenMayo score, Model B | +0.440 SD (SE 0.441), p = 0.33 (meta: -0.314) |
| H4 SenMayo score, Model A | +0.633 SD (SE 0.431), p = 0.15 (meta: +0.415) |
| SenMayo, Model B + RIN | +0.334 SD (SE 0.416), p = 0.43 |
| Brain-aging score, Model B | +0.267 SD (SE 0.440), p = 0.55 (meta: +0.454) |
| CellAge score, Model B | +0.590 SD (SE 0.420), p = 0.17 |
| SERPINE2 | A -0.300 log2 (p 0.027); B -0.206 (p 0.13) |
| TIMP2 | A +0.013; B -0.025 (ns) |
| IGFBP4 | A +0.222; B +0.347 (ns) |
| CTSB | A -0.021; B -0.052 (ns) |
| BMP6 | filtered out (too low) |

No single gene reached FDR < 0.05 in GSE114517 (small, shallow dataset).
