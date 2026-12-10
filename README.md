# TCGA Capstone: Does your gene respond to p53 loss?

## The Question

Does the expression of **FOXM1** respond to loss of p53 function in human tumours — and if so, in which direction?

## My Assignment

- **Gene:** FOXM1
- **Cancer type:** BRCA (Breast Invasive Carcinoma)
- **Student ID:** mm2582

## How to Run

1. Open each notebook in Google Colab:
   - `01_cohort_table.ipynb` — cleans the phenotype data and produces Table 1
   - `02_p53_analysis.ipynb` — runs the core analysis (landscape, comparisons, figure)
   - `03_extension.ipynb` — Option B: tests whether FOXM1 copy number confounds the result
2. In each notebook, set `STUDENT_ID = "mm2582"` in the setup cell.
3. Run all cells from top to bottom.

## One-Sentence Answer

FOXM1 is higher in TP53-mutant breast cancer, median difference +1.26 on the log2 scale, p < 1e-37 — consistent with FOXM1 being a proliferation gene held back by p53, and rising when that brake is lost.

## Extension Summary (Option B)

I tested whether FOXM1 copy number could explain the expression difference between TP53-mutant and wild-type tumours. Copy number differs slightly (median difference 0.035, p = 0.003) and correlates moderately with expression (Spearman r = 0.41), but the magnitude is too small to account for the +1.26 log2 TPM expression difference. Gene dosage is therefore a modest confounder but not the primary driver — loss of p53 function remains the main explanation.

## Data Sources

- The Cancer Genome Atlas (TCGA): https://www.cancer.gov/tcga
- Genotype-Tissue Expression (GTEx) Project
