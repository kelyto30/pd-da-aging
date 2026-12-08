# Analysis plan for Aim 2, step 3 onward

Status: version 2.3, revised 2026-11-26. Versions up to 2.2 were fixed before any aging or senescence scores were computed; 2.3 adds exploratory analyses decided after seeing step 3 results (see change log). Any later change is recorded in the change log at the bottom, never made silently.

## Data
16,755 DA neurons (clusters 14–18 of step 2) from 18 donors in GSE178265: 8 control, 6 PD, 4 LBD. Raw counts; per-cell donor, status, sex, age, PMI and FACS sort status.

## Definitions fixed before scoring
1. **DA subtypes.** Subtypes follow Kamath et al. 2022, using the marker panel of the paper's Figure 1E, downloaded from the authors' own code (GitHub tkamath1/Kamathetal2022, commit cae72e1), not typed from memory. Each subtype is identified by the genes in its name (e.g. SOX6_AGTR1 = SOX6 + AGTR1). Assignment works in three steps:
   1. Re-cluster the DA neurons only: normalise, select highly variable genes (with every senescence/aging readout gene removed), run Harmony by library, then Leiden clustering (resolution 1.0).
   2. Score each sub-cluster for each Kamath subtype's markers and name it after the subtype with the highest mean marker score.
   3. Check that the SOX6_AGTR1 sub-clusters fall mainly within step 2 cluster 14 and the CALB1 sub-clusters mainly within cluster 18. Report this cross-tabulation.

   The two groups compared are:
   - **Vulnerable:** SOX6_AGTR1.
   - **Resilient:** CALB1-positive subtypes, pooled.

   Other SOX6 subtypes are analysed separately.
2. **Gene sets.** Taken from their original sources and saved with the code, with the download date:
   - **Primary:** SenMayo (Saul et al. 2022).
   - **Secondary:** CDKN1A (p21) and CDKN2A (p16), as single genes (core senescence cell-cycle inhibitors); CellAge senescence genes; a published human brain-aging gene set.
   - **Not used as a readout:** TP53 target gene sets. Kamath et al. already reported them highest in SOX6_AGTR1 neurons, so they would not test a new hypothesis.
   - **Marker removal:** before scoring, genes that are themselves subtype markers are removed from each set, so a score cannot simply re-detect the subtype.
3. **Score.** Per-nucleus gene-set score on log-normalised counts (scanpy `score_genes`, which subtracts expression of matched control genes). AUCell is a sensitivity check. Single genes (CDKN1A, CDKN2A) are analysed as log-normalised expression and, at the donor level, as pseudobulk counts.
4. **Inclusion.** A donor contributes to a subtype comparison only if it has at least 20 neurons of each subtype being compared. If fewer than 5 control donors meet this, the threshold for H1 becomes 10 neurons. This rule is fixed now, before scoring. The number of donors kept is reported for every test.

## Hypotheses and tests
- **H1 (primary).** In control donors, SOX6_AGTR1 neurons have a higher SenMayo score than resilient neurons.
  - **Unit of analysis:** donor. For each donor, take the mean score per subtype and compute the difference (vulnerable minus resilient).
  - **Primary test:** two-sided paired t-test on the per-donor differences (equivalently, a one-sample t-test of the differences against zero). Report the mean difference, its 95% confidence interval, and Cohen's d for paired data.
  - **Significance level:** 0.05.
  - **Supporting analyses:**
    - Paired Wilcoxon signed-rank test. Note that with 5 donors the smallest possible two-sided p is 0.0625, so it is supportive only.
    - Nucleus-level linear mixed model with a donor-specific subtype effect, `score ~ subtype + (1 + subtype | donor)`. If the random slope does not converge, fit `(1 | donor)` and say so.
- **H2 (secondary).** The vulnerable-minus-resilient difference is larger in PD/LBD than in controls.
  - Model on donor-by-subtype means: `score ~ subtype * status + (1 | donor)`, with sex and age as covariates if the model converges.
- **H3 (exploratory).** Among controls, the vulnerable-minus-resilient difference increases with donor age.
  - Spearman correlation. With 8 or fewer control donors this is exploratory and reported as such.
- **Secondary readouts.** H1 and H2 are repeated for CDKN1A, CDKN2A, CellAge and the brain-aging set.
- **Multiple testing.** Benjamini–Hochberg correction across all secondary readouts and tests. H1 (SenMayo, paired t-test) is a single pre-specified test.

## Sensitivity analyses (reported whatever the result)
- PD only (LBD excluded).
- Only FACS-positive (DA-enriched) libraries.
- Minimum neurons per donor of 10 and 50.
- AUCell instead of `score_genes`.
- Leave-one-donor-out for H1.
- **High-confidence labels only:** H1 repeated without sub-clusters whose SOX6-vs-CALB1 family call is weak (absolute z difference below 0.5) and without SOX6_AGTR1 sub-clusters that lead the next SOX6 subtype by less than 0.25.
- **Depth adjustment:** H1 repeated after regressing each nucleus's score on its log total counts and number of detected genes, so differences in cell size or sequencing depth between subtypes cannot explain the result.

## Replication
The same H1 test is repeated in GSE157783 (Smajić et al. 2022), and in GSE184950 if feasible. Exact replication is not expected, since these studies sampled fewer DA neurons. The direction of the effect is the main replication criterion.

## Exploratory analyses (decided after step 3 results, 2026-11-26)
These were added after seeing that H1 went in the opposite direction. They explain the H1 result and are reported as exploratory, never as confirmatory tests.
- **Gene-level drivers (step 4).** In the same 7 control donors, per gene of SenMayo and CellAge: detection in each group, donor-averaged log-normalised difference, its contribution to the set gap, and pseudobulk log2 fold change with a paired t-test across donors (Benjamini–Hochberg within each set).
- **Specificity.** The set's mean gene difference compared with 1,000 random gene sets matched gene-for-gene on expression level (25 bins, genes detected in more than 1% of neurons).
- **SenMayo categories.** The gap split by the category given in the SenMayo supplementary table.
- **Leave-out check (added after seeing the gene-level results).** The specificity comparison repeated without NRG1, and without NRG1 and SERPINE2, the two largest drivers.

## Replication protocol (GSE184950), fixed 2026-11-27 before any GSE184950 scores were computed
Fixed after step 5a counted dopamine-neuron candidates per donor (no scores or subtype labels had been computed).
- **Data and QC.** The dopamine-neuron candidates saved in step 5a (TH plus SLC6A3 or SLC18A2), filtered with at least 500 genes and under 20% mitochondrial reads (changed from step 2's 5%; see change log). Donor = brain bank donor id; two samples from one donor are combined.
- **Subtypes.** As in step 3: re-cluster (readout genes excluded, Harmony by sample, Leiden 1.0) and label by the Kamath Figure 1E panel. Sensitivity: labels transferred from the 16,755 labelled GSE178265 neurons (logistic regression on shared variable genes).
- **Scores.** The same gene lists as step 3 (the saved step 3 file, no new download), marker genes removed, scanpy score_genes.
- **Inclusion.** Control donors with at least 20 neurons in each group; 10 if fewer than 5 qualify.
- **Replication criterion.** The direction found in GSE178265: vulnerable minus resilient SenMayo below zero. Replicated if the donor-mean difference is negative and more than half of the qualifying donors are negative. Paired t-test, Wilcoxon and sign test are reported; with 3 to 5 donors they are descriptive.
- **Sensitivity.** Transferred labels; depth-adjusted score; leave-one-donor-out; CellAge and brain-aging sets.
- **Exploratory (from step 4).** Pseudobulk direction of NRG1, SERPINE2, TIMP2, PAPPA, CTSB, IGFBP4, BMP6 and KITLG per donor.
- **Not replicated here.** H2 and H3: disease donors have too few dopamine neurons (median 4 to 8 per sample).

## Aim 1 analysis plan: bulk substantia nigra meta-analysis (fixed 2026-12-08, before any bulk expression data were analysed)
Runs in Google Colab (Python runtime with R through rpy2), not on the Mac (decided 2026-12-08 for reliability and the same routine as Aim 2).

**Cohorts.**
- Pooled discovery (dissected substantia nigra tissue, PD vs control): GSE7621, GSE49036, GSE20292, GSE20163, GSE20164, GSE8397 (substantia nigra samples only; medial and lateral averaged per donor), GSE20333, GSE43490 (substantia nigra samples only). GSE42966 joins if its groups include clinical PD; otherwise it is used for staging only.
- Analysed separately: GSE20141 (laser-captured SNpc neurons, not tissue).
- Held out until the signature is fixed: GSE114517 (RNA-seq).
- Group definitions per cohort are fixed from the metadata audit (step 1) and added to the change log before any expression analysis. Rule: PD = clinically diagnosed PD, or Braak stage 5-6 where only Braak is given; incidental Lewy body or Braak 1-4 samples go to the staging analysis, not the PD-vs-control comparison.
- Duplicates: the 2010 cohorts from one group (GSE20141, GSE20163, GSE20164, GSE20292, GSE20333) are checked for shared donors (matching titles or expression correlation above 0.995 on a shared platform); a duplicated donor is kept once.

**Processing.** Affymetrix arrays from raw CEL files with RMA; Agilent arrays from the deposited values (log2 if needed, quantile normalised). Probes mapped to gene symbols with the GEO platform table; for each gene the probe with the highest mean expression is kept.

**Dopamine-neuron content.** Per sample, the mean within-cohort z-score of TH, SLC6A3, SLC18A2, DDC, KCNJ6, NR4A2, RET and ALDH1A1.

**Models (per cohort, limma).** Model A: PD vs control, plus sex and age where recorded for every sample. Model B (primary for "beyond neuron loss"): Model A plus the dopamine-neuron score.

**Meta-analysis.** Random-effects (REML, metafor) on per-cohort log fold changes, SE = logFC / t; genes measured in at least 4 cohorts; Benjamini-Hochberg FDR; I-squared reported.

**Hypotheses.**
- **H4 (primary for Aim 1).** Is the SenMayo score (mean within-cohort z-score of SenMayo genes; the same gene list as Aim 2) different between PD and control substantia nigra after adjusting for dopamine-neuron content (Model B)? Two-sided; per-cohort standardised difference, random-effects meta-analysis.
- **H5 (secondary, descriptive).** PD-vs-control meta effects (Models A and B) for the genes replicated in Aim 2: SERPINE2, TIMP2, IGFBP4, CTSB, BMP6. Benjamini-Hochberg across these 5.
- Secondary readouts: CellAge, brain-aging set (LU_AGING_BRAIN_UP), CDKN1A, CDKN2A.
- **Staging.** In GSE49036 (and GSE42966 if suitable): trend across Braak groups for the SenMayo score and the 5 genes (linear model, Braak group as ordered score).
- **Validation.** In GSE114517: direction concordance of genes at FDR < 0.05 in Model B, and the H4 test.

**Sensitivity.** Leave-one-cohort-out; fixed-effect meta-analysis; GSE8397 medial and lateral analysed separately; excluding cohorts with fewer than 10 samples; DA-neuron score without ALDH1A1 (also a subtype marker).

## Negative-result policy
A null H1 is reported as a finding. Gene sets, thresholds and tests are not changed after seeing results unless the change is logged below with a reason.

## Change log
| Date | Change | Reason |
| --- | --- | --- |
| 2026-10-23 | Version 2, made **before any scores were computed**. (1) H1 primary test changed from paired Wilcoxon to paired t-test with effect size and 95% CI; Wilcoxon and a random-slope mixed model kept as supporting; fallback threshold of 10 neurons if fewer than 5 controls qualify. (2) Subtype assignment method specified (re-cluster DA neurons, label by Kamath markers, cross-check against step 2 clusters 14 and 18). (3) CDKN1A and CDKN2A added as secondary readouts; TP53 target sets explicitly excluded as a readout. (4) Depth adjustment added as a sensitivity analysis. | Review found that with 5 qualifying control donors the Wilcoxon test cannot reach p < 0.05; the subtype method was unspecified; SenMayo is weighted toward secreted factors that neurons express weakly; and subtypes may differ in sequencing depth. |
| 2026-11-25 | Version 2.1, made **before any scores were computed**. (1) Kamath marker source specified: Figure 1E panel from the authors' code, pinned commit. (2) All readout genes (SenMayo, CellAge, brain-aging set, CDKN1A, CDKN2A) removed from the variable genes used to re-cluster. (3) Leiden resolution 1.0; it may be changed only at the labelling checkpoint, only on marker separation, and before scoring. (4) Brain-aging set fixed as MSigDB LU_AGING_BRAIN_UP (Lu et al. 2004); CellAge set fixed as genes whose effect is 'Induces' senescence. (5) H2 interaction computed as `diff ~ disease` on per-donor differences, which is mathematically identical to the planned two-rows-per-donor mixed model and always converges; a version adding sex and age is also reported. (6) AUCell: undetected genes never count as hits. | Testing on simulated data showed that (2) prevents subtype labels being driven by the genes being scored, that the planned H2 mixed model often fails to converge with two rows per donor, and that ties at zero biased AUCell in low-depth cells. Items (1) and (4) make sources that were described generally in v2 exact. |
| 2026-11-25 | Version 2.2, made at the subtype-labelling checkpoint, **before any scores were computed**. Labels accepted at Leiden resolution 1.0 (21 sub-clusters, all 10 Kamath subtypes found, each showing its defining marker). Added the high-confidence-labels sensitivity analysis. Recorded the pre-specified cross-check: 68% of SOX6_AGTR1 neurons fall in step 2 cluster 14, but only 36% of CALB1 neurons fall in cluster 18 (CALB1_CALCR mainly in cluster 17; CALB1_CRYM_CCDC68 and CALB1_PPP1R17 mainly in cluster 15). | Two sub-clusters had borderline labels (sub-cluster 9, SOX6_AGTR1 vs SOX6_DDT, margin 0.11; sub-cluster 12, CALB1 family call −0.46). The step 2 clusters were coarse, so the CALB1 split across clusters 15–18 reflects the finer DA-only clustering rather than mislabelling; it is reported, not corrected. |
| 2026-11-26 | Version 2.3: section "Exploratory analyses" added. | Decided **after** seeing the step 3 results (H1 significant in the opposite direction), to find which genes drive the gap and whether it is specific to senescence genes. Labelled exploratory. |
| 2026-11-27 | Replication dataset: GSE184950 (Wang et al. 2024; 32 donors, 9 controls, ~316,000 nuclei) becomes the primary replication set, replacing GSE157783. A feasibility step (5a) first counts dopamine neurons per donor; the H1 replication runs only if enough control donors have both groups (same 20/10-neuron rule). | GSE157783 (Smajić et al. 2022) contains only ~0.18% dopamine neurons of 41,435 nuclei (~75 in total), too few for a within-donor subtype test. Decided from the published paper, before any GSE184950 data were examined. |
| 2026-11-27 | Replication protocol for GSE184950 added (section above). | Fixed after the step 5a neuron counts and before any GSE184950 subtype labels or scores were computed. The direction criterion refers to the direction observed in GSE178265 (negative). |
| 2026-11-27 | GSE184950 mitochondrial cut-off raised from 5% to 20%. | At the labelling checkpoint, before any scores: GSE184950 nuclei carry far more mitochondrial reads (median 14.5% among dopamine-neuron candidates, vs a 5% rule set for GSE178265), so the 5% rule kept only 567 of 3,453 control neurons and left the subtype labels unstable. 20% is a common cut-off for post-mortem single-nucleus data. Qualifying control donors stay the same (HBHF, HctZP, HCT16HCV). |
| 2026-11-27 | Step 5b labelling checkpoint: subtype labels in GSE184950 judged not reliable; **no scores computed**. | With 3,167 neurons (20% mitochondrial cut-off), the two labelling methods agree on vulnerable/resilient/other for 34.3% of neurons against 26.6% expected by chance (Cohen's kappa 0.10); many sub-clusters have near-zero SOX6-vs-CALB1 family calls; AGTR1 is sparsely detected and SOX6_AGTR1 is only 7% of neurons (vs about 38% in GSE178265). Next step decided with the user. |
| 2026-11-27 | Third replication candidate: Siletti et al. 2023 human brain atlas (CELLxGENE; 3 healthy donors; deep 10x v3; substantia nigra dissections). Feasibility step 5c counts dopamine neurons per donor before any labelling or scoring. If feasible, the GSE184950 replication protocol applies unchanged (including the same labelling checkpoint), except the mitochondrial cut-off is set from that dataset's distribution before scoring. | Chosen from a search of public datasets because its authors report SOX6 and CALB1 dopamine-neuron classes matched to Kamath's subtypes, suggesting subtypes are resolvable. Limits: 3 donors, younger than the GSE178265 controls, no Parkinson's cases (H1 only). |
| 2026-11-27 | Siletti atlas replication (step 5d) settings, fixed after step 5c counts and before any labelling or scoring: both substantia nigra dissections (SN; SN with red nucleus and nearby nuclei) pooled per donor; the atlas authors' quality control kept with no extra mitochondrial filter; Harmony batch = donor x dissection; otherwise the GSE184950 protocol unchanged (labelling checkpoint, inclusion rule, direction criterion, sensitivity analyses). | Step 5c found 3 healthy male donors (29, 42 and 50 years) with 159 to 310 dopamine-neuron candidates each and deep sequencing (median 1,300 to 3,200 genes per nucleus). The SN-RN dissection may include ventral tegmental area neurons in the CALB1 group; this is reported as a limitation. |
| 2026-11-27 | Siletti labelling checkpoint passed; scoring approved. Added one sensitivity analysis: neurons in the atlas authors' dopamine-neuron subclusters (1869–1876) only. | 765 neurons, 15 sub-clusters, all 10 Kamath subtypes. Among neurons both methods call vulnerable or resilient, agreement is 96% (kappa 0.90); overall agreement 65% (kappa 0.41) because of the 'other SOX6' group, which is not part of H1. Our SOX6_AGTR1 maps onto the authors' subclusters 1875 and 1876 and each CALB1 subtype onto one of 1869–1874; some 'other SOX6' and CALB1_GEM neurons come from non-dopamine author clusters, hence the added check. Decided before any scores were computed. |
| 2026-12-08 | Aim 1 analysis plan added (section above), before any bulk expression data were analysed. Aim 1 runs in Colab, not on the Mac. | Pre-specification, as for Aim 2. H4 and H5 follow from the Aim 2 results (no stronger senescence program in vulnerable neurons; SERPINE2, TIMP2, IGFBP4, CTSB, BMP6 replicated). |
| 2026-12-08 | Aim 1 group definitions and processing details, fixed from the step 1 metadata audit **before any expression data were processed**. (1) Groups: PD = samples GEO labels Parkinson's disease; control = samples labelled control/normal (GSE7621 'Old Control'); GSE20333 groups from sample titles. GSE49036: control = Braak CTRL, PD = disease state PD (Braak 5-6), incidental Lewy body (Braak 1-2, 3-4) used for staging only. GSE42966 lists clinical PD (Braak 3-4) and so joins the pooled discovery set; staging therefore uses GSE49036 only. GSE43490: substantia nigra samples only (vagus nucleus and locus coeruleus dropped). GSE8397: A chip (GPL96) only, because the B chip (GPL97) holds mostly probes absent from the other platforms; substantia nigra arrays only, RMA on those arrays; donor = case number in the title. GSE114517 (validation) has PD with dementia vs non-demented controls; only its substantia nigra samples will be used. (2) Covariates: age enters a cohort's models only if recorded for every donor (on GEO it is missing for GSE7621, GSE49036 and GSE20141, and partly for GSE20163); sex uses the reported value where every donor has one, otherwise sex inferred from XIST and Y-chromosome genes, and is left out if a cohort has one sex only; mismatches between reported and inferred sex are reported, not excluded. (3) Duplicates: checked across all cohorts on the same platform (GPL570 cohorts; GPL96 cohorts including GSE8397; the two Agilent cohorts, which share one 44K design) by identical raw file, identical scan time, or expression r > 0.995; a pair is the same donor unless group, sex or age (more than 1 year apart) disagree; it is kept once, in the cohort with more donors; GSE20141 is never pooled, so it loses nothing. (4) Probes: probes mapping to more than one gene are dropped; gene names are updated to current official symbols (limma alias2SymbolTable) so genes match across platforms. (5) The dopamine-neuron score is computed in step 2 as a sanity check only (expected lower in PD). | The plan required group definitions to be fixed from the audit before analysis. The audit showed covariates are missing in several cohorts on GEO, GSE42966 has clinical PD, and GSE8397 and GSE43490 include other brain regions. Duplicate checking was widened beyond the 2010 cohorts because GSE8397, GSE42966 and GSE43490 share platforms with other cohorts. |
| 2026-12-08 | Correction to the entry above, made while reading sample information (before any expression data were processed): in GSE49036 GEO labels all Braak 3-4 donors (7) and Braak 5-6 donors (8) as Parkinson's disease, so PD there = 15 donors (Braak 3-6), not Braak 5-6 only; incidental Lewy body = the 5 Braak 1-2 donors. Added sensitivity analysis: GSE49036 with PD restricted to Braak 5-6. GSE8397 donor = sample title with region and chip words removed (titles did not all follow one 'case N' pattern). | The earlier entry assumed GSE49036 PD were Braak 5-6 only; the plan's primary rule (PD = clinically diagnosed PD) gives Braak 3-6. GSE42966 PD are also Braak 3-4, so including them is consistent. |
| 2026-12-08 | GSE8397: the donor labelled 'disease-control case MS155' (medial and lateral arrays) is left out of the PD-vs-control comparison; GSE8397 main comparison = 7 controls (case PDC1 kept as a control) and 15 PD. Medial and lateral pairing confirmed from titles: 23 donors, 23 medial and 16 lateral arrays, no age/sex disagreement within donor. | Decided from sample titles before any expression data were analysed. A disease control has another brain disorder, so it is not a neurologically normal control; the plan compares PD with controls. |
| 2026-12-08 | Step 2 quality checks recorded, and one sensitivity analysis added, **before any PD-vs-control gene or score tests**. (1) No duplicate donors: highest correlation between arrays from different cohorts was 0.97 (GSE7621 vs GSE49036), below 0.995; the only pair above 0.995 (GSE20163 GSM506000 vs GSM506004, r 0.9951) is a control and a PD case, so two different people, both kept. (2) One sex mismatch (GSE42966 GSM1054072: reported male, expression female); kept, reported sex used, as fixed. (3) Covariates: age in models for GSE20292, GSE20164, GSE8397, GSE20333, GSE42966, GSE43490; sex reported in 6 cohorts and inferred from expression in GSE49036, GSE20163 and GSE20141. (4) GSE43490's deposited matrix holds 22,627 probes (9,482 genes) and only 4 of the 8 dopamine-neuron genes, so its dopamine-neuron adjustment is weaker; added sensitivity analysis: meta-analysis without GSE43490. (5) GSE20141 arrays correlate poorly with each other (median r 0.68 vs 0.90-0.98 elsewhere); noted as a quality limitation of that separate analysis. Pooled set: 73 controls, 94 PD in 9 cohorts. The dopamine-neuron score was lower in PD in all 9 pooled cohorts (sanity check passed). | Records the step 2 quality checks; item (4) found while checking gene coverage. |
