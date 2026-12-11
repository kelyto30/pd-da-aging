# PD dopaminergic vulnerability thesis — project status and handoff

Last updated: 9 December 2026, 1:10 AM (Aim 2 done; Aim 1 done incl. exploratory step 5; Aim 3 part A done (coloc + MR + FinnGen); Aim 3 part C done (exploratory drug screen: null); part B not planned; part C left out of the thesis (user decision 9 Dec); next: thesis writing)

**Start every new chat here.** Key documents:
- Thesis pipeline (plan, dataset tables, progress log): https://claude.ai/code/artifact/733fc522-8c3e-4d60-a735-159177b7e83d
- Research proposal (formal, for committee): https://claude.ai/artifact/F4cRzWdRXKBC6HDHVodQUK
- Thesis draft (Claude doc; full first draft 10 Dec): https://claude.ai/artifact/7ENwRpKYUSKBdYcbQN7347
- My Research Companion (plain-language step-by-step record for presenting): https://claude.ai/artifact/3ZJSg4PzaaSFGayXUv8Qk7
- GitHub (public, by the user's choice): https://github.com/kelyto30/pd-da-aging

**Standing request from the user:** after each analysis step, update (1) the Research Companion (new section in the what/why/how/results/meaning pattern, plus its update log and committee Q&A where relevant), (2) the thesis pipeline Progress log, (3) this file, and (4) the GitHub repo.

## The question
Do the dopaminergic (DA) neurons that die in Parkinson's disease (the SOX6_AGTR1 subtype, Kamath et al. 2022) carry a senescence or accelerated-aging program, compared with resilient subtypes (CALB1+), in human substantia nigra? Which of those genes have genetic (Mendelian randomization) support?

Purely computational, public data only. Standalone project (no links to other work).

## Setup
- Computer: MacBook Pro Early 2015, Intel, 8 GB RAM, macOS Monterey 12.7.6, ~100 GB free disk.
- Single-cell steps run in Google Colab (free; CPU runtime, no High-RAM option on this account; Colab now runs Python 3.13). Outputs go to Google Drive > My Drive.
- Notebooks live in Google Drive > Colab Notebooks (outputs, tables and plots saved inside them). Copies are attached to this project.
- Aim 1 runs in Google Colab too (decided 8 Dec): Python runtime with R through rpy2 (`%%R` cells); R packages installed each session from Posit Package Manager / Bioconductor. Outputs go to My Drive > pd-da-aging_aim1. The Mac (Intel R 4.6) is a fallback only.
- Newer GEOquery returns SummarizedExperiment objects, not ExpressionSet: use colData()/assay() (helpers geo_pdata, geo_exprs in the notebooks).

## Done
1. Topic, design and novelty check. Ferraro et al. 2022 (Cells) already did the bulk SN meta-analysis with cell-composition correction, so novelty lives in Aim 2 (subtype aging test) and Aim 3 (causal layer).
2. Dataset screening: 20 GEO series verified on GEO pages (table in the thesis doc).
3. Aim 2 step 1 (Colab, 9 Oct): GSE178265 human matrix (41,625 genes x 434,340 cells) reduced to 50,058 cells: 30,058 DA candidates + 20,000 marker-negative cells.
4. Aim 2 step 2 (Colab, 23 Oct):
   - 97 libraries matched to GEO records; caudate removed (2,627 cells).
   - 18 donors: 8 control (ages 49-92), 6 PD, 4 LBD. Donor ID = first 4-digit number in the sample name. No conflicts.
   - QC (>=500 genes, <5% mito): 40,078 cells. Harmony on sample, Leiden 0.5: 19 clusters.
   - Clusters 14-18 = DA neurons (16,755 cells). Cluster 14: highest SOX6 (1.88) and AGTR1 (0.66) = vulnerable subtype. Cluster 18: highest CALB1 (0.68) = resilient. Cluster 8 borderline DA/GABA, excluded.
   - Lesson: the step 1 candidate rule made the original Cell 7 detection table circular; DA identity was confirmed by marker-strength scores (Cell 7b) instead.
5. Set-up before step 3 (23 Oct):
   - GitHub kelyto30/pd-da-aging: commit 24ec439 (steps 1-2 notebooks, src, README, LICENSE, .gitignore, docs) + analysis plan v2 commit. Uploads are MANUAL (Claude's GitHub link is to a different account); tell the user exactly which files changed and where to put them.
   - Analysis plan v2 (docs/ANALYSIS_PLAN.md, also in this project) written and revised BEFORE any scoring.
   - Both .h5ad files backed up on the Mac: Documents/MY PERSONAL PROJECTS/pd-da-aging/data (ignored by git).
   - Research proposal and Research Companion created (links above).
6. Aim 2 step 3 (Colab, 25 Nov; notebook step3_subtypes_and_senescence.ipynb, in this project):
   - Notebook tested first on simulated data (labels 100% correct, planted effect found, 0/3 false positives under the null).
   - Analysis plan v2.1 and v2.2, both BEFORE scoring: readout genes excluded from clustering HVGs; H2 as diff ~ disease on per-donor differences (identical to the planned model; always converges) plus a sex+age-adjusted version; AUCell counts detected genes only; Kamath markers = Fig 1E panel from authors' code (commit cae72e1); brain-aging set = LU_AGING_BRAIN_UP; CellAge = "Induces"; high-confidence-labels sensitivity check (drop |SOX6_minus_CALB1| < 0.5 and SOX6_AGTR1 margin < 0.25).
   - Colab fixes: numba thread error (set sc.settings.n_jobs = NUMBA_NUM_THREADS); Cell 5 resets X from raw counts (leftover uns['log1p'] from step 2).
   - Gene lists (downloaded 25 Nov): Kamath 17/17 in data; SenMayo 125 (105 used; GEM removed as a marker; 124/125 match MSigDB SAUL_SEN_MAYO); CellAge induces 370 (359); LU_AGING_BRAIN_UP 264 (249); CDKN1A detected in 1.9% and CDKN2A in 0.5% of neurons.
   - Subtypes: 21 sub-clusters (resolution 1.0), all 10 Kamath subtypes. SOX6_AGTR1 6,444 (vulnerable); CALB1 pooled 6,243 (resilient); other SOX6 4,068. Cross-check: 68% of SOX6_AGTR1 in step 2 cluster 14; only 36% of CALB1 in cluster 18 (reported, not corrected). Low-confidence sub-clusters: 2, 9, 11, 12.
   - **H1 (primary): opposite to prediction.** 7 of 8 controls qualified (>=108 neurons per group). SenMayo vulnerable minus resilient = -0.0217 (95% CI -0.0239 to -0.0195), paired t p = 3.1e-7, dz -9.2, Wilcoxon p = 0.016 (all 7 negative), random-slope MixedLM p < 1e-30.
   - Sensitivity, all same direction: min 10/50 identical; FACS-positive -0.0216; depth-adjusted -0.0193; AUCell -0.0070 (p = 0.0004); high-confidence -0.0234; leave-one-out -0.0211 to -0.0221. Vulnerable neurons have more UMIs (median 28,063 vs 26,096) and fewer genes (6,227 vs 6,580).
   - Secondary (controls, BH q): CellAge -0.008 (p 0.003, q 0.07); CDKN1A pseudobulk -0.13 (p 0.045, q 0.21); CDKN1A per-neuron p 0.05; CDKN2A and LU_AGING_BRAIN_UP null.
   - H2: 7 control vs 4 disease donors qualified; no interaction (SenMayo p 0.64; adjusted p 0.90). PD-only p = 0.004 with only 2 PD donors: unreliable.
   - H3 (exploratory): SenMayo rho 0.09 (p 0.85); LU_AGING_BRAIN_UP rho -0.85 (p 0.016, q 0.19); CDKN1A pseudobulk rho -0.79 (p 0.033, q 0.21).
   - Interpretation: baseline senescence program does not explain SOX6_AGTR1 vulnerability; small, robust difference in the opposite direction; SenMayo leans on secreted/immune genes neurons barely express, so identity effects are possible; not evidence of protection.
   - Research Companion (Step 3 section, update log, 5 new committee Q&As, next steps) and thesis pipeline progress log updated 25 Nov.
7. GitHub now committed by Claude directly (25 Nov): repo made public by the user (advisor fine with it); Claude GitHub App installed on kelyto30 (all repositories); claude.ai GitHub connector is kelyto30. Commits ab6fc63 (step 3) and later.
8. Aim 2 step 4, EXPLORATORY (decided after step 3; logged in ANALYSIS_PLAN v2.3 before running; Colab, 27 Nov; notebook step4_gene_drivers.ipynb):
   - Same 7 control donors, >=20 neurons per group. Per gene: detection, donor-averaged log-normalised difference, contribution to set gap, pseudobulk log2FC with paired t-test (BH within set).
   - SenMayo (105 genes): 80 lower / 25 higher in vulnerable; 30 lower in all 7 donors, 4 higher in all 7; 60 genes detected in <10% of neurons in both groups; 14 genes = 80% of the gap. Drivers: NRG1 (detected 98% vs 99%, log2FC -1.50, ~1/3 of gap), SERPINE2 (46% vs 76%, -2.20), PAPPA (-0.80), TIMP2 (-1.11), CTSB (-0.62), IGFBP4 (11% vs 36%, -2.44); higher: BMP6 (+1.07), KITLG (+1.83), EGF.
   - CellAge (359 genes): 262 lower / 97 higher; top lower genes are housekeeping (PEBP1, CKB, RPS14, RPL11, ATRX, SOD2); higher are neuronal (ITPR1, GRIK2, SORBS2).
   - vs 1,000 expression-matched random sets (22,608 genes detected in >1% of neurons, 25 bins): SenMayo -0.0397 vs mean -0.0090 (95% -0.026 to 0.009), 0.1% as low; without NRG1 -0.0269, 1.4%; without NRG1+SERPINE2 -0.0220, 4.9%. CellAge -0.0159 vs -0.0136, 31% (background).
   - SenMayo categories: protease inhibitors (10 genes, all lower) and growth factors drive the gap; cytokines/chemokines (23 genes, ~7% detected) contribute almost nothing.
   - Interpretation: no stronger senescence program in vulnerable neurons; the SenMayo gap reduces to a few secreted/matrix genes (NRG1, SERPINE2, protease inhibitors). Lower NRG1/SERPINE2 in vulnerable neurons is a lead to check in the literature and in replication.
   - Research Companion (Step 4 section, update log, 2 Q&As, next steps) and thesis pipeline progress log updated 27 Nov.

9. Aim 2 step 5, REPLICATION (27 Nov; notebooks step5a-step5d; every rule logged in ANALYSIS_PLAN before any scores):
   - GSE157783 (Smajic 2022): ~75 DA neurons total (0.18% of 41,435 nuclei) -> unusable.
   - GSE184950 (Wang 2024; 34 samples, 32 donors, 9 controls; GEO RAW.tar 1.7 GB; metadata col 'brain bank donor id', 'disease state'): step 5a streamed it, 4,837 DA candidates (controls 3,453; HBHF 2,441 over 2 samples, HctZP 741, HCT16HCV 147, others <=50). Median mito 14.5% -> cut-off raised 5%->20% before scoring. Step 5b labelling checkpoint FAILED: 3,167 neurons, labelling methods agree 34.3% vs 26.6% chance (kappa 0.10), many near-zero family calls, SOX6_AGTR1 only 7%. Stopped, no scores computed.
   - Siletti et al. 2023 Human Brain Cell Atlas v1.0 (CELLxGENE collection 283d65eb-dd53-496d-adb7-7570c7caa443; datasets 'Dissection: Midbrain (M) - Substantia Nigra - SN' 59,505 nuclei and '... SN-RN' 49,110). Step 5c: 3 healthy men H18.30.002 (50y) 310 DA, H19.30.001 (42y) 296, H19.30.002 (29y) 159; median genes 1,300-3,200. Step 5d settings: dissections pooled per donor, authors' QC (no mito filter), Harmony by donor x dissection.
   - Labels passed: 765 neurons, 15 subclusters, all 10 subtypes; vulnerable/resilient agreement 96% (kappa 0.90); our SOX6_AGTR1 = authors' subclusters 1875/1876; CALB1 subtypes = 1869-1874.
   - H1 REPLICATED in direction: 3/3 donors negative, mean diff -0.0217 (95% CI -0.044 to 0.001), p_t 0.053, dz -2.4 (n vulnerable 28/85/48; resilient 187/115/84). Authors' DA subclusters only -0.020 (3/3, p 0.092); depth-adjusted -0.013 (3/3, p 0.098); transferred labels -0.006 (2/3); LOO -0.018 to -0.027; CellAge -0.015 and brain aging -0.014 (3/3; consistent with general background shift).
   - Drivers (pseudobulk log2FC, 3 donors): SERPINE2 -2.19/-2.56/-2.30; TIMP2 -1.81/-1.85/-1.88; IGFBP4 -2.82/-2.60/-1.91; CTSB -1.02/-0.43/-0.70; BMP6 +2.28/+1.50/+1.27 -> replicate. KITLG 2/3; NRG1 +0.35/-1.49/-0.70 and PAPPA mixed -> NRG1 not the headline.
   - Research Companion (Step 5 section, figure, 3 Q&As, update log, next steps), thesis pipeline progress log, GitHub results/step5_replication updated 27 Nov.

10. Literature check on replicated genes (27 Nov, in Research Companion 5g):
   - SERPINE2 and TIMP2 are known markers of RESISTANT VTA dopamine neurons in human midbrain (Aguila et al. 2021, Front Mol Neurosci 14:699562) -> our gap largely reflects known vulnerable-vs-resistant identity, not senescence; not a new discovery on its own.
   - CTSB is a PD GWAS risk gene; protective allele linked to higher CTSB expression; cathepsin B promotes alpha-synuclein fibril clearance and GCase activity in DA neurons (Jones-Tabah et al. 2024, Mol Neurodegener 19). Lower CTSB in vulnerable neurons in both datasets -> top candidate for Aim 3 MR (higher CTSB expression -> lower PD risk?).
   - BMP-family (BMP2/7/GDF5) support DA neuron survival (O'Keeffe et al. 2017, Neuronal Signal); BMP6 not covered. IGFBP4: no DA/PD-specific evidence found.
   - Framing to use: no stronger senescence program in vulnerable neurons; lower senescence-gene score driven by resistant-neuron identity genes (SERPINE2, TIMP2) and lower CTSB. Avoid: "protected/younger", "new discovery" for SERPINE2/TIMP2, causal claims for CTSB.

11. Aim 1 plan fixed (8 Dec) in ANALYSIS_PLAN before any bulk data were analysed: H4 (SenMayo score PD vs control after adjusting for DA-neuron content, Model B) and H5 (SERPINE2, TIMP2, IGFBP4, CTSB, BMP6).
12. Aim 1 step 1, metadata audit (8 Dec; notebook aim1_step1_audit): all 11 cohorts readable. Findings:
   - GSE7621 GPL570 25 (Old Control vs PD; sex, no age). GSE20141 GPL570 18 SNpc (no age/sex). GSE49036 GPL570 28 (Braak CTRL/BR12/BR34/BR56; control/iLBD/PD; RIN; no age/sex).
   - GSE20292 GPL96 29 (age, sex). GSE20163 GPL96 17 (age partly N/A, no sex). GSE20164 GPL96 11 (age, sex). GSE8397 GPL96+GPL97, 47 arrays each (SFG, medial SN, lateral SN; age, sex). GSE20333 GPL201 12 (groups from titles; age, sex).
   - GSE42966 GPL4133 15 (clinical PD, Braak 3-4; age, sex) -> joins pooled set. GSE43490 GPL6480 41 (DMNV, SN, LC; Braak 4-5 PD; age, sex) -> SN only. GSE114517 RNA-seq 75 (SN, amygdala, MTG; PD with dementia vs non-demented).
   - Group definitions, covariate rules, duplicate rule and probe rules logged in ANALYSIS_PLAN (8 Dec) before processing.
   - Fix: newer GEOquery -> pData() fails on SummarizedExperiment; notebook helpers added.
13. Aim 1 step 2, processing and QC (8 Dec; notebook aim1_step2_process; Colab R):
   - RMA from CEL files for 7 Affymetrix cohorts + GSE20141; Agilent from deposited values (GSE42966 already log2; GSE43490). Genes: GPL570 21,605; GPL96 12,532; GPL201 8,079; GSE42966 19,665; GSE43490 9,482 (deposited matrix only 22,627 probes; 4/8 DA genes).
   - GSE8397: 39 SN arrays = 23 donors (23 medial, 16 lateral); 'disease-control case MS155' excluded from PD vs control; 7 controls, 15 PD. GSE49036: PD = Braak 3-6 per GEO labels (15), iLBD = Braak 1-2 (5), controls 8.
   - Duplicates: none (max cross-cohort r 0.97). Sex: 1 mismatch (GSE42966 GSM1054072, reported M, expression F; kept). Sex inferred for GSE49036, GSE20163, GSE20141.
   - Pooled: 73 controls, 94 PD in 9 cohorts. DA-neuron score lower in PD in all 9 (PD minus control -0.89 to -1.61 z; GSE43490 -0.34). GSE20141 (separate): -0.14, and low array-to-array correlation (median r 0.68).
   - Added sensitivity: meta-analysis without GSE43490.
14. Aim 1 step 3, meta-analysis (8 Dec; notebook aim1_step3_meta; 9 cohorts, 73 controls, 94 PD; table in results/aim1_step3/README.md):
   - H4 (primary, Model B): SenMayo score -0.314 SD (95% CI -0.666 to 0.039), p 0.081, I2 3%, 3/9 cohorts up -> NOT supported. Model A (no neuron adjustment): +0.415 (0.088 to 0.742), p 0.013, 7/9 up -> the tissue-level rise in PD is explained by dopamine-neuron loss / composition. All 16 sensitivity analyses negative (-0.22 to -0.43).
   - H5 (BH across 5): Model B none significant (IGFBP4 +0.169, p 0.020, q 0.099; CTSB -0.183, p 0.21). Model A: IGFBP4 +0.197 (q 0.00015) and TIMP2 +0.136 (q 0.044) higher in PD tissue; SERPINE2, BMP6 null.
   - Secondary: brain-aging score (LU_AGING_BRAIN_UP) higher in PD even in Model B: +0.454 SD (0.128 to 0.780), p 0.0064, q 0.025, I2 0% -> the one readout beyond neuron loss. CellAge +0.72 in A (q 0.0003) but -0.008 in B. CDKN1A/2A null.
   - Genome-wide: Model A 2,599 FDR<0.05 genes (top DDC, SLC18A2, ALDH1A1 = neuron loss); Model B 333 (e.g. GAD1, RELN up: other neuron types relatively enriched).
   - Staging GSE49036: SenMayo rises with Braak stage in parallel with DA loss (A p 0.073; B p 0.33). GSE20141 (separate, low quality): SenMayo +0.97 SD in B (p 0.005), opposite to pooled B.
   - Caveat: PD status and DA score are strongly collinear (DA ~1.3 SD lower in PD), so Model B widens SEs; Model B adjusts for neuron loss but not for gliosis.
15. Aim 1 step 4, validation in held-out GSE114517 (8 Dec; notebook aim1_step4_validation; results/aim1_step4/README.md):
   - SN RNA-seq, 12 non-demented controls vs 17 PD with dementia; counts per GSM (Ensembl, 'tabular.txt.gz'); 35,378 genes, 11,874 after filterByExpr; low depth 0.1-2.9 M reads/sample; SLC6A3 filtered out; DA score PD-control -0.73 SD.
   - Model B signature VALIDATED: 231/333 genes measured, 71.4% same direction (binomial p 5.8e-11), Spearman 0.27. Model A: 88.4% of 2,300 same direction, rho 0.80.
   - H4 null again: SenMayo Model B +0.44 SD (SE 0.44, p 0.33; opposite sign to meta -0.31, both null); + RIN +0.33 (p 0.43). Brain-aging Model B +0.27 (p 0.55): same direction as meta but not confirmed. CellAge B +0.59 (p 0.17).
   - H5: SERPINE2 lower in Model A (-0.30, p 0.027); others null; BMP6 not measured. No gene FDR<0.05 alone.
   - Aim 1 conclusion so far: the PD tissue signature is robust; no senescence increase beyond neuron loss; brain-aging signal suggestive only.
16. Aim 1 step 5, EXPLORATORY deconvolution (8 Dec; notebook aim1_step5_deconvolution; results/aim1_step5/README.md):
   - Reference: GSE178265 control nuclei (26,334; DA_neuron, GABA_neuron, Oligodendrocyte, Glut_neuron, Microglia, Astrocyte, Endothelial, OPC); 345 marker genes (readouts excluded; reference uses old GENCODE names e.g. RP11-...). NNLS per sample.
   - Checks pass: DA share vs DA score r 0.79-0.95; DA share -7.7 pp in PD (p 1.6e-10); oligodendrocyte share +5.1 pp (p 0.0004); astrocyte and microglia shares unchanged.
   - Model C (+ DA, astro, micro shares): SenMayo -0.353 SD (-0.705 to -0.001), p 0.049, 3/9 up; brain-aging +0.247 (p 0.091; attenuated from +0.454); CellAge null; TIMP2 +0.118 (p 0.052); others null. GSE114517 Model C all null.
   - Aim 1 conclusion: PD substantia nigra shows no extra senescence program once cell make-up is accounted for (if anything slightly lower); the brain-aging signal is partly composition and not robust. Consistent with Aim 2.

## Files in Google Drive (My Drive)
| File | Contents |
| --- | --- |
| GSE178265_DA_neurons.h5ad | 16,755 DA neurons x 29,685 genes, raw counts; obs has donor, status (Ctrl/PD/LBD), disease, sex, age, pmi, facs, sample, DA_cluster |
| GSE178265_celltype_reference.h5ad | 40,078 SN cells with cell_type labels, raw counts (for Aim 1 deconvolution) |
| GSE178265_cluster_identities.csv | Cell-type scores per cluster |
| GSE178265_samples_with_GEO.csv | 97 libraries with GEO metadata |
| GSE178265_all_cells_clusters.csv | Per-cell cluster labels and QC |
| GSE178265_DA_extract.zip | Step 1 output (raw, 955 MB) |
| pd-da-aging_step5/ | GSE184950 DA candidates per sample (da_candidates/), sample table, counts |
| pd-da-aging_step5c/ | Siletti atlas DA candidates, Siletti_DA_neurons_step5d.h5ad, replication tables and figures |
| pd-da-aging_step4/ | tables/ (genes_SenMayo, genes_CellAge_induces, SenMayo_by_category, random_set_comparison); figures/ (4 PNGs); software_versions.txt |
| pd-da-aging_aim1/ | geo_cache/ (series matrices, platform tables), metadata/ (sample tables per cohort, cohort_summary.csv), processed/ (step 2: per-cohort gene x donor tables, donor tables, probe maps), qc/, figures/, software_versions files |
| pd-da-aging_step3/ | GSE178265_DA_neurons_step3.h5ad (265 MB; subtype, group, subcluster and all scores in obs); figures/ (4 PNGs); tables/ (16 CSVs incl. H1_result_SenMayo, H1_sensitivity, all_readouts_H1_H2_H3, subcluster_subtype_labels); gene_sets/gene_sets_2026-11-25.json; software_versions.txt |

## Decisions
- Main comparison: PD + LBD together (as Kamath); PD alone as sensitivity.
- Statistics count donors, not libraries; minimum neurons per donor (some donors have <50 DA neurons, e.g. 1963: 20, 3298: 32).
- Primary test is within-donor (AGTR1 vs resilient subtypes in the same person).
- FACS sort status (Positive/Negative) recorded as a technical covariate.
- Gene lists (Kamath subtype markers, SenMayo, CellAge) must be taken from their original sources, not typed from memory.
- Analysis plan (now v2.2): see docs/ANALYSIS_PLAN.md and claude/ANALYSIS_PLAN.md; change log records every change and that all were made before scoring.
- Any analysis decided after seeing step 3 results (e.g. gene-level drivers) must be labelled exploratory / post hoc.

## Next
1b. Aim 3 part A plan written 8 Dec (ANALYSIS_PLAN): colocalisation (primary) + cis-eQTL MR for CTSB (H6) and SERPINE2, TIMP2, IGFBP4, BMP6; PD GWAS Nalls 2019 ex-23andMe (GCST009325) + FinnGen replication; eQTL Catalogue (GTEx SN, Braineac2 SN, Jerber 2021 iPSC DA neurons, brain, blood); open sources only (OpenGWAS needs a token since May 2024 - not used). Prior work: CTSB already MR-supported via plasma/CSF/brain pQTLs, so the angle is SN/DA-neuron expression and direction. Aim 3 step 1 audit done 8 Dec (after several access fixes: eQTL Catalogue API retired -> own byte-range tabix reader in Python; EBI server drops connections -> resumable curl): GWAS GCST009325 harmonised (17.4M variants, GRCh38); FinnGen R12 available; 1000G EUR + PLINK available. CTSB cis-eQTL in iPSC DA neurons (Jerber DA_Naive_D52, lead chr8:11833406 p 2.7e-7, beta +0.47), DLPFC, caudate, putamen, neocortex; NONE in SN tissue (GTEx, Braineac2). TIMP2, IGFBP4, BMP6 no eQTL; SERPINE2 in iPSC astrocytes. PD lead near CTSB rs7818035 p 1.2e-6 (not genome-wide). Aim 3 step 2 (9 Dec; results/aim3_step2/README.md): H6 CTSB in iPSC DA neurons MR OR 0.838 per SD (0.767-0.916), p 9.3e-5, q 0.0004, Steiger OK; coloc PP.H4 0.746 (< 0.8 pre-registered threshold -> suggestive). CTSB OR 0.78-0.89, PP.H4 0.68-0.76 across 11 brain/neural datasets (not DA-specific). SN tissue untestable (no eQTL). SERPINE2 MR nominal but no coloc; TIMP2/IGFBP4 untestable; BMP6 null. MR switched to lead-variant Wald ratio (LD server too slow), logged before results. FinnGen R12 replication: OR 0.934 (0.847-1.031), p 0.18 (same direction, not significant); descriptive combined OR 0.88 (0.82-0.94), p 1.4e-4, Q p 0.11. Figure results/aim3_step2/fig_CTSB_locus.png. Companion and pipeline updated 9 Dec.
3. Update Research Companion and thesis pipeline progress log with Aim 1 steps 1-2 once step 2 results are in.
1c. Aim 3 part C (9 Dec; exploratory; results/aim3_step3/README.md): LINCS L1000 drug-repurposing screen (Enrichr consensus library, 5,425 compounds; Repurposing Hub annotations; SigCom LINCS l1000_cp as sensitivity). Queries: S1 vulnerable-neuron signature (SOX6_AGTR1 vs CALB1, 7 control donors, limma-voom; CTSB −0.47 confirms Aim 2), S2 Aim 1 Model B PD signature (150 up, 42 down). Pre-registered exact-overlap test not specific (S1: 981 reversers AND 754 mimickers at FDR < 0.05; tiny effects, connectivity −0.07; SigCom supports 112/981; S2: 1 hit, YM-155, not robust). Post hoc direction-specific binomial test (logged as post hoc; calibrated ~5%): 0 reversers for S1 and S2, no enriched mechanism. Conclusion: no credible candidates; null exploratory result. Part B (blood classifier) not planned.
4. Aim 3: MR/colocalisation, CTSB first. User shares Aim 2 results with the advisor (email drafted).

## Remaining after that
- Aim 2 optional: backup scoring of GSE20141 (laser-captured SNpc); ASAP CRN datasets need an access application.
- Aim 1 (Colab, R): 11 bulk SN cohorts, per-cohort limma, random-effects meta-analysis, deconvolution with our reference, aging/senescence overlap, Braak staging (GSE49036, GSE42966), held-out RNA-seq validation (GSE114517).
- Aim 3: MR + colocalisation done; drug repurposing (part C) done 9 Dec, null; blood classifier (part B) not planned (decide with advisor).
- Aim 2 notebooks: Colab now runs Python 3.13; pip warning about pandas 3 vs google-colab is harmless. If 'Failed to fetch' appears, the runtime is not connected: Runtime > Manage sessions (terminate old), then Connect.
- Admin: advisor/committee approval of this project (share proposal + analysis plan); IRB not-human-subjects check.
- Writing: chapters and papers. Thesis set-up decided 9 Dec: traditional chapters; Claude doc; order Ch2 Aim 2, Ch3 Aim 1, Ch4 Aim 3, Ch5 general discussion; Methods inside each chapter; exploratory analyses in main text, labelled; US spelling, passive voice; plain author-year reference list. Methods and Results for all three chapters drafted 9 Dec (tables and figures included); Discussions for Chapters 2-4, chapter Introductions, Chapter 1 (general introduction) and Chapter 5 (general discussion) drafted 10 Dec: full first draft complete; consistency review against source files done 10 Dec (8 corrections); citation check against the cited papers done 10 Dec (Kamath TP53 wording, SenMayo description, Steiger formula; Lloyd-Jones 2018 removed). Figures expanded 10 Dec from 6 to 11: added subtype UMAP (Fig 2.1), H2/H3 (Fig 2.3), random-set null (Fig 2.5), dopamine-neuron score by cohort (Fig 3.1) and H5 five-gene forest plots (Fig 3.3); all figures renumbered in order and cited in the text. The other seven figures added 10 Dec as Appendix A (Figures S1-S7: step2 UMAP and cell-type dot plot, subtype marker dot plot, CellAge gene drivers and random-set check, Siletti UMAP and marker dot plot), each cited in the Chapter 2 text; Part C drug-screen figure excluded. Data-source citations added 10 Dec: original study for each bulk cohort in Table 3.2.2 (GSE7621 Lesnick 2007; GSE49036 Dijkstra 2015; GSE20292 Zhang 2005; GSE20163 Miller 2006; GSE20164 Hauser 2005; GSE8397 Moran 2006; GSE20333 Grunblatt 2004; GSE42966 Bando 2018, GEO dataset with no paper; GSE43490 Corradini 2014; GSE20141 Zheng 2010; GSE114517 Simchovitz 2020), with Zheng 2010 noted as the combined analysis behind the GSE201xx-203xx series; eQTL datasets cited in 4.2.2 (Braineac2 Guelfi 2020; ROSMAP Ng 2017; BrainSeq Jaffe 2018; CommonMind Hoffman 2019); GSE184950 confirmed as Wang Q et al. 2024 Science Advances 10:eadi8287 (data availability names GSE184950); nnls cited as CRAN package (Mullen and van Stokkum), version not recorded in the notebooks (current CRAN release 1.6). GEO pages were not reachable directly (browser check), so GSE20163/20164/20333 study mapping follows Ferraro et al. 2022 and Zheng et al. 2010. Package versions and per-cohort control/PD counts added 10 Dec. Still to do: abstract, acknowledgments, full reference check, advisor review.
