## Separate FDR estimation

```r
library(PGA)
calculateFDR(psmfile="all_psm.txt",
             db="customized_db.fasta",
             fdr=0.01,
             decoyPrefix="XXX_",
             novelPrefix="VAR",
             better_score_lower=TRUE,
             remap=FALSE,
             out_dir="./",
             protein_inference=FALSE,
             xmx=4)
```