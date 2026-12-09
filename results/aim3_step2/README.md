# Aim 3 step 2 — colocalisation and Mendelian randomization (9 Dec 2026)

PD GWAS: Nalls 2019 without 23andMe (GCST009325). eQTL: eQTL Catalogue (47 datasets; 214 gene-dataset pairs). coloc.abf priors 1e-4/1e-4/1e-5. MR: lead cis-eQTL variant per pair (Wald ratio; LD reference download too slow, logged before results). OR per 1 SD higher expression.

**H6 (CTSB, iPSC dopaminergic neurons, Jerber DA_Naive_D52):** MR OR 0.838 (95% CI 0.767-0.916), p 9.3e-5, q 0.0004, Steiger direction correct; colocalisation PP.H4 0.746 (PP.H3 0.196; own-implementation check 0.757; p12 = 5e-6: 0.594). MR criterion met; colocalisation below the pre-registered 0.8 threshold (suggestive).

CTSB in 11 brain/neural datasets: OR 0.78-0.89 (all p < 1e-3, q <= 0.001), PP.H4 0.68-0.76 (putamen 0.761, ependymal 0.759, DA neurons 0.746, DLPFC 0.742, serotonergic 0.732, caudate 0.716, neocortex 0.682). Cerebellum 0.380, nucleus accumbens 0.334, BrainSeq 0.057; ROSMAP PP.H3 0.773 (distinct variants), MR null. Substantia nigra tissue (GTEx, Braineac2): no CTSB eQTL (min p 5e-4, 2.8e-3), PP.H4 0.05 -> not testable.

SERPINE2 (iPSC astrocytes): MR OR 0.89 (q 0.03-0.04) but PP.H4 0.04-0.05 -> no shared variant; not interpreted. BMP6 null; TIMP2 and IGFBP4 have no cis-eQTL (not testable).

Interpretation: genetically higher CTSB expression is associated with lower PD risk, consistent with prior protein-level MR and with Aim 2 (lower CTSB in vulnerable neurons). The signal is shared across brain regions and neural cell types rather than specific to dopaminergic neurons; colocalisation is suggestive (PP.H4 ~0.75), limited by the sub-genome-wide PD signal at this locus without 23andMe.

**FinnGen R12 replication (G6_PARKINSON, 21.3 M variants), same lead instrument:** OR 0.934 (0.847-1.031), p 0.18 -> same direction, smaller, not significant. Descriptive (not pre-registered) inverse-variance combination with the discovery estimate: OR 0.88 (0.82-0.94), p 1.4e-4; heterogeneity Q 2.6 (p 0.11).

Figure `fig_CTSB_locus.png`: PD GWAS and CTSB eQTL peaks overlap at ~11.83 Mb (GRCh38) in DA neurons and putamen; the strongest GWAS variants are not the strongest eQTL variants, consistent with PP.H4 ~0.75 rather than > 0.8.

LD reference (Cell 4) not used: lead-variant Wald ratio throughout (logged 9 Dec before MR results).
