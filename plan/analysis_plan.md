# Analysis plan: DCM vs non-failing consensus genes

**Question:** Which genes are consistently differentially expressed in DCM vs
non-failing left ventricle in GSE5406 and GSE42955?
**Status:** awaiting approval. Nothing is downloaded or run before approval.

## Step 1 - GSE5406 (notebooks/01_GSE5406.ipynb)
1. Download the series matrix with GEOquery into data/raw/.
   Check: 210 samples, platform GPL96.
2. Build the sample manifest from the GEO titles and characteristics.
   Keep Idiopathic (DCM) and NonFailing (control); drop Ischemic.
   Save results/tables/GSE5406_manifest.csv.
   Check: 86 DCM, 16 control.
3. Confirm the scale: values about 2-14 (log2). Do not re-normalize.
4. QC: boxplot, density plot, PCA colored by group -> results/figures/.
   Exclude a sample only if it is a clear outlier on both distributions and
   PCA; record any exclusion and the reason.
5. Probes to genes with the GPL96 annotation. Drop probe sets with no symbol
   or several symbols. Per gene, keep the probe set with the highest mean
   expression (chosen before testing).
6. limma: ~ group, contrast DCM - control, eBayes, BH adjustment.
   Save results/tables/GSE5406_limma.csv
   (gene, probe, logFC, AveExpr, t, P.Value, adj.P.Val).
7. Checks: NPPA and NPPB have positive logFC, MYH6 negative.
8. sessionInfo(). Commit.

## Step 2 - GSE42955 (notebooks/02_GSE42955.ipynb)
1. Download the series matrix (metadata) and GSE42955_RAW.tar into data/raw/.
   Check: 29 samples, GPL6244.
2. Manifest: keep Dilated cardiomyopathy (DCM) and Normal heart (control);
   drop Ischemic. Save results/tables/GSE42955_manifest.csv.
   Check: 12 DCM, 5 control.
3. Read only the 17 kept CEL files with oligo; RMA at transcript (core) level.
   Check: values about 2-14.
4-8. Same QC, probe-to-gene (GPL6244 annotation), limma, checks and
   sessionInfo as Step 1. Save results/tables/GSE42955_limma.csv.

## Step 3 - Consensus (notebooks/03_consensus.ipynb)
1. Join the two gene-level tables by gene symbol (genes present in both).
2. Consistent = adj.P.Val < 0.05 in both studies AND same logFC sign.
3. Save results/tables/consensus_genes.csv (gene, logFC and adj.P.Val per
   study, direction). Report the number up, down and discordant.
4. Checks: NPPA/NPPB up and MYH6 down appear in the list.
5. sessionInfo(). Commit.

## Metadata checks
- Group counts match GEO and the papers (Hannenhalli 2006; Molina-Navarro 2013).
- Confirm that GSE5406 "idiopathic" means idiopathic dilated cardiomyopathy.

## Limitations
- Different platforms and processing (submitter RMA on all 210 arrays vs our
  RMA on 17 arrays).
- GSE5406 normalization included the ischemic arrays; no CEL files to redo it.
- Only 5 controls in GSE42955, so power is low there.
- No covariates (sex, age, medication).
- Genes missing from either platform can't be tested for consistency.
- Association only; LV tissue at end stage; no causal conclusions.
