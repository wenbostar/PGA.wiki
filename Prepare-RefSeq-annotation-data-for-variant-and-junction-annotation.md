1. Firstly, we need to download RefSeq protein and CDS sequences from UCSC: https://genome.ucsc.edu/cgi-bin/hgTables:

### Download protein sequence:
Step 1:

![](https://github.com/wenbostar/PGA/blob/gh-pages/images/UCSC_download_RefSeq_Protein_step1.png)

Step 2:

![](https://github.com/wenbostar/PGA/blob/gh-pages/images/UCSC_download_RefSeq_Protein_step2.png)

### Download CDS sequence:
Step 1:

![](https://github.com/wenbostar/PGA/blob/gh-pages/images/UCSC_download_RefSeq_CDS_step1.png)

Step 2:

![](https://github.com/wenbostar/PGA/blob/gh-pages/images/UCSC_download_RefSeq_CDS_step2.png)

Step 3:

![](https://github.com/wenbostar/PGA/blob/gh-pages/images/UCSC_download_RefSeq_CDS_step3.png)

2. After the protein and CDS sequences are downloaded from UCSC, run the following R code to download annotation data for variant and junction annotation:

```r
library(PGA)
annotation_path <- "~/Downloads/hg38_RefSeq/" 
pepfasta <- "~/Downloads/hg38_refGenePro.fa"
CDSfasta <- "~/Downloads/hg38_refGeneCDS.fa"
PrepareAnnotationRefseq2(genome='hg38', CDSfasta, pepfasta, annotation_path,
                         dbsnp=NULL, splice_matrix=TRUE, COSMIC=FALSE)

```

