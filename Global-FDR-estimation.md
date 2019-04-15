## Global FDR estimation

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