This example input was downloaded from STAR-Fusion website (https://github.com/STAR-Fusion/STAR-Fusion/wiki)

```r
library(PGA)
fusion_file <- system.file("extdata/fusion/", 
                           "star-fusion_example_input.tsv",
                           package="PGA")
res <- buildFusionProteinDB(fusion_file,
                            genome_version="hg19")
```