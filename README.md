# HBB Variant Analysis in Python

Reproduces the predicted protein effects of two HBB gene variants found in my undergraduate thesis on β-thalassemia.

## Method
- Fetched the HBB reference mRNA (NCBI RefSeq NM_000518.5) with Biopython
- Extracted the coding sequence and translated it to protein
- Applied each variant and translated again
- Compared each mutant protein with the normal protein

## Results
- **c.26_27insG:** causes a frameshift from residue 10, giving a truncated protein of 22 amino acids (Ser10Valfs*14)
- **c.92G>C:** causes a single substitution at residue 31 (Arg31Thr); the protein stays 147 amino acids

## Tools
Python, Biopython, matplotlib, Google Colab

## Notebook
`HBB_variant_analysis.ipynb`

## Note
'This code was generated with assistance from Claude AI' 
