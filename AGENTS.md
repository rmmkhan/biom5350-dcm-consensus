# Project
Find genes consistently differentially expressed in dilated cardiomyopathy (DCM)
vs non-failing human left ventricle across two GEO microarray studies.

# Data
- Homo sapiens, left ventricular myocardium.
- GSE5406: GPL96 (Affymetrix HG-U133A). Use 86 "Idiopathic" (= DCM) vs 16
  "NonFailing". Exclude 108 "Ischemic". No CEL files; use the submitter's RMA
  values (log2, normalized across all 210 arrays).
- GSE42955: GPL6244 (HuGene 1.0 ST, transcript version). Use 12 "Dilated
  cardiomyopathy" vs 5 "Normal heart". Exclude 12 "Ischemic". CEL files available.
- Contrast is always DCM minus control (positive logFC = higher in DCM).
- Map probes to genes only with the annotation for that study's own platform.

# Conventions
- R. Bioconductor (GEOquery, oligo, limma) for arrays; tidyverse for data
  handling, tables and plots wherever practical.
- Every code cell is commented so a person can follow why each step is there.
- Record sessionInfo() at the end of every notebook.

# Layout
- notebooks/: analysis notebooks (.ipynb)
- results/figures/: plots; results/tables/: output tables (.csv)
- data/raw/: downloaded data
- plan/: analysis plan; chat/: saved chats

# Boundaries
- Never modify files in data/raw/, and never commit raw data.
- Do not download data or run analyses until the plan is approved.
- Do not change the sample groups or the contrast without asking me.
- Tell me whenever you make a decision I did not specify.
