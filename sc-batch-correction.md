
## Batch correction 
"Harmony, LIGER, and Seurat 3 are the recommended methods for batch integration. Due to its significantly shorter runtime, Harmony is recommended as the first method to try, with the other methods as viable alternatives" [31948481](https://pubmed.ncbi.nlm.nih.gov/31948481/). "Harmony enables the integration of ~106 cells on a personal computer."[31740819](https://pubmed.ncbi.nlm.nih.gov/31740819/).

## Missions 
1. I recommend to read Harmony paper to understand how maximization of diversity resolve batch problem.
1. Run it with [src](https://github.com/hmgene/mudcookies/blob/main/src/integrate-with-harmony.sh) on your own data
1. Find the tuning parameter to adjust between null correction and over-correction.

## Update source
- raise an issue if any
- update the source [src](https://github.com/hmgene/mudcookies/blob/main/src/integrate-with-harmony.sh) using branching and pulling request
this [31948481]


[31948481]: https://pubmed.ncbi.nlm.nih.gov/31948481/