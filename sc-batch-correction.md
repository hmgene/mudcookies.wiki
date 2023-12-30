JOINTLY: interpretable joint clustering of single-cell transcriptomes

## Banchmark 
Benchmarking atlas-level data integration in single-cell genomics
>https://pubmed.ncbi.nlm.nih.gov/34949812/
>We selected 12 single-cell data integration tools: mutual nearest neighbors (MNN)[12](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR12) and its extension FastMNN[12](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR12), Seurat v3 (CCA and RPCA)[13](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR13), scVI[14](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR14) and its extension to an annotation framework (scANVI[15](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR15)), Scanorama[16](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR16), batch-balanced k nearest neighbors (BBKNN)[17](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR17), LIGER[18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR18), Conos[19](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR19), SAUCIE[20](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR20) and Harmony[21](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR21); one bulk data integration tool (ComBat[22](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR22)); a method for clustering with batch removal (DESC[23](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR23)) and two perturbation modeling tools developed previously by one of the authors (trVAE[24](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR24) and scGen[25](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8748196/#CR25))

## Batch correction 

UINMF performs mosaic integration of single-cell multi-omic datasets using nonnegative matrix factorization
> include unshared feature 
> https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8828882/

"Harmony, LIGER, and Seurat 3 are the recommended methods for batch integration. Due to its significantly shorter runtime, Harmony is recommended as the first method to try, with the other methods as viable alternatives" [31948481]. "Harmony enables the integration of ~106 cells on a personal computer."[31740819].

## Missions 
1. I recommend to read Harmony paper to understand how maximization of diversity resolve batch problem.
1. Run it with [merge-cellranger.sh] for merging cellranger files and [integrate-with-harmony.sh] for integration on your own data.
1. Find the tuning parameter to adjust between null correction and over-correction.

[31740819]: https://pubmed.ncbi.nlm.nih.gov/31740819/
[31948481]: https://pubmed.ncbi.nlm.nih.gov/31948481/
[integrate-with-harmony.sh]: https://github.com/hmgene/mudcookies/blob/main/src/integrate-with-harmony.sh
[merge-cellranger.sh]: https://github.com/hmgene/mudcookies/blob/main/src/merge-cellranger.sh
