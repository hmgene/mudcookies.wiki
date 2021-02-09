## Usage of Wiki
We use this wiki to collect useful, frequent information supporting significance and novelty of the projects.
Who creates a page is responsible for updating contents in that category.
All sources of information such as quotes or borrowed ideas must be acknowledged in your work.
Quote sentences and link the Pubmed URLs. 

``` example 
## Batch correction 
"Harmony, LIGER, and Seurat 3 are the recommended methods for batch integration. Due to its significantly shorter runtime, Harmony is recommended as the first method to try, with the other methods as viable alternatives" [31948481](https://pubmed.ncbi.nlm.nih.gov/31948481/). Objective maximizes diversity. "Harmony enables the integration of ~106 cells on a personal computer."[31740819](https://pubmed.ncbi.nlm.nih.gov/31740819/)
```

[Harmony](https://www.nature.com/articles/s41592-019-0619-0)


We will place literatures and education materials

## Literatures

| keyword | description | links |
| :-- | :- | :-: |
| sc-basic | nice perspective review | https://www.nature.com/articles/s41592-019-0698-y |
| sc-clustering | metacell algorithm | [PMC6790056](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6790056/)| 
| single-cell technologies, immunotherapy | Applying high-dimensional single-cell technologies to the analysis of cancer immunotherapy | [PMID: 33277626](https://pubmed.ncbi.nlm.nih.gov/33277626/) |
| T-cell definition | reviewed T-cell markers | [PMID: 30515169](https://pubmed.ncbi.nlm.nih.gov/30515169/)  | 
| RCC immunotheraphy review | RCC-specific immune cycles, TIM-3+ exhausted CD8+T (T-0), partially exhausted CD8+T (T-1) and PD-1+CD4+T (T-18),CD39–CD73–adenosine (detect extracelullar ATP), cGAS/STING (detect cytosolic DNA)  | [natureRev2020]( https://www.nature.com/articles/s41571-020-00455-z ) |
| cell-identification benchmark | Classification performance depends on dataset complexity. Prior knowledge is limitedly improve the performance. This benchmark provides R and snakemake workflow for 22 classification methods. SVM_rejection is the winner, but **I like scPred because it corrects batch using harmony**.  Zheng 68K dataset contains 11 immune cell populations which are harder to differentiate, particularly the T cell compartment (6 out of 11 cell populations | [article](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1795-z ), [github](https://github.com/tabdelaal/scRNAseq_Benchmark) |
| clustering | They compared the proposed method with five other existing methods: RaceID, SNN-Cliq, SINCERA, SEURAT, and SC3. The results show that the proposed method performs better than the existing methods. Avoid this approach because better performance depends on your questions | [DBSCAN](https://www.nature.com/articles/s41598-020-66848-3)  |
| cell-identification immune | T-cell subtypes of Tumor vs viral-infection. Pseudo-bulk links celltypes and clusters | [article](https://www.sciencedirect.com/science/article/abs/pii/S1074761319304959) |
| cell-identification immune | **extract cell markers** |  [article](https://www.nature.com/articles/s41467-020-16164-1) |