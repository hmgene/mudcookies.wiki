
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
