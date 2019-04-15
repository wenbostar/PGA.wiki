## Global FDR estimation

PSM level FDR estimation

```r
library(PGA)
calculateFDR(psmfile="all_psm.txt",
             db="db.fasta",
             fdr=0.01,
             decoyPrefix="XXX_",
             better_score_lower=TRUE,
             remap=FALSE,
             out_dir="./",
             protein_inference=FALSE,
             xmx=4)
```

Peptide level FDR estimation

```r
library(PGA)
calculateFDR(psmfile="all_psm.txt",
             db="db.fasta",
             peptide_level=TRUE,
             fdr=0.01,
             decoyPrefix="XXX_",
             better_score_lower=TRUE,
             remap=FALSE,
             out_dir="./",
             protein_inference=FALSE,
             xmx=4)
```