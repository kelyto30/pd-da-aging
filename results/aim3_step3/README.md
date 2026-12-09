# Aim 3 part C (step 3): drug-repurposing screen, EXPLORATORY (9 Dec 2026)

Notebook: `notebooks/aim3_step3_drug_repurposing.ipynb`. Rules: docs/ANALYSIS_PLAN.md (Aim 3 part C, fixed before any drug data; checkpoint and post hoc entries in the change log).

## Inputs
- **S1, vulnerable-neuron signature:** GSE178265, 7 control donors, SOX6_AGTR1 vs CALB1 pseudobulk, limma-voom paired. 22,066 genes tested; 9,814 at FDR < 0.05. Aim 2 genes: CTSB log2FC −0.47 (FDR 5e-4), SERPINE2 −2.04, TIMP2 −0.91, IGFBP4 −2.67, BMP6 +1.37 (lower = lower in vulnerable). Query: top 150 up and 150 down (marker-panel genes removed).
- **S2, PD substantia nigra signature:** Aim 1 Model B meta-analysis; 150 up and 42 down genes (all that pass FDR < 0.05 within the library).
- **Drug library:** Enrichr LINCS_L1000_Chem_Pert_Consensus_Sigs (md5 119187e5849bc1bb283236d4ed9c9f50): 5,425 compounds, 9,525 genes. Repurposing Hub 2020-03-24 annotations: 3,153 compounds matched (1,548 launched). Sensitivity engine: SigCom LINCS `l1000_cp`.

## Pre-registered results (exact overlap test)
| Signature | Candidate reversers (FDR < 0.05) | Candidate mimickers | Strongest reverser | Robust to query size | SigCom support |
| --- | --- | --- | --- | --- | --- |
| S1 | 981 of 5,425 | 754 | Canrenone (23 reversal vs 3 mimic hits of 300 genes; connectivity −0.07) | 608 of 981 kept at 100 genes, 780 at 250 | 112 of 981 have ≥ 1 reverser signature |
| S2 | 1 (YM-155, FDR 0.047) | 1 | YM-155 | 0 at 100 and 251 genes | 1 of 1 |

S1 vs S2 compound scores: Spearman 0.08; no compound reverses both. S3: CTSB is in the consensus up set of 266 compounds (83 launched) and the down set of 356; no mechanism stands out.

**Interpretation:** the pre-registered test is not specific. Hundreds of compounds were significant in *both* directions, meaning the query genes are genes that many drugs change, either way, more than random genes are. SigCom's top reversers were cytotoxic drugs (camptothecin, topotecan, mitoxantrone), a known pattern for L1000.

## Post hoc direction-specific check (decided after the results; labelled post hoc)
Binomial test of whether a compound's overlaps lean toward reversal, given its total overlap and set sizes.

| Signature | Share p < 0.05, reversal / mimic direction | Reversers at FDR < 0.05 | Top compound | Mechanisms enriched (FDR < 0.05) |
| --- | --- | --- | --- | --- |
| S1 | 0.057 / 0.045 | **0** | Canrenone (p 4.4e-5, FDR 0.24) | none (best: topoisomerase inhibitors, FDR 0.42) |
| S2 | 0.048 / 0.045 | **0** | Cladribine (p 1.1e-4, FDR 0.25) | none (best: cell cycle inhibitors, FDR 0.34) |

The direction test behaves as expected under no effect (about 5% in each direction), and finds no compound or drug class that specifically reverses either signature.

## Conclusion
No credible drug-repurposing candidates emerge from the public L1000 data for the vulnerable-neuron or the PD tissue signature. Likely reasons: the signatures come from neurons and brain tissue, while L1000 was measured mostly in cancer cell lines; S1 is largely a cell-identity profile that drugs would not be expected to reverse; L1000 measures 978 genes and infers the rest. Reported as a null exploratory result.

Figure: `fig_drug_screen.png` (here and in the Drive results folder) shows the pre-registered scores; given the specificity problem it is kept for the record, not as evidence.
