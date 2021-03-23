Human-mouse bladder single cell markers (Table 2)
https://pubmed.ncbi.nlm.nih.gov/31462402/

"single-cell RNA sequencing on 8 BC tumor samples and 3 para tumor samples, we identify 19 different cell types in the BC microenvironment, indicating high intra-tumoral heterogeneity. 52721 single cells were clustered into eight major clusters. Cluster-specific genes were used to annotate cell types with classic markers described in previous studies5: epithelial (EPCAM+) cells; endothelial (CD31+) cells; two types of fibroblasts (COL1A1+)—iCAFs (PDGFRA+) and myo-CAFs (mCAFs) (RGS5+); B cells (CD79A+); myeloid cells (LYZ+); T cells (CD3D+); and mast cells (TPSAB1+). EPCs were divided into 4 groups based on CNVs. Comparing to normal epithelial cells, cancer cells almost lost the ability to produce immunoglobulin, and they expressed lower levels of MHC-II molecules. Pathway analysis with gene set variation analysis (GSVA) revealed that E2F targets, MYC targets and the G2M checkpoint pathway were enriched in the CNV high group, while inflammatory and other immune-related pathways were downregulated (Fig. 1h). These results further confirmed that cancer cells in the advanced stage of BC downregulated immunogenicity and displayed high proliferation ability. 


Reclustering of myeloid cells identified seven cell types: tumor-associated macrophages (TAMs, MRC1+C1high); CD1C+ dendritic cells (CD1C+ DCs, CD1C+CLEC10A+); monocytes (S100A8+S100A9+); proliferating myeloid cells (TOP2A+); cross-presenting DCs (CLEC9A+); follicular B cells (CD79A+MS4A1+); and LAMP3+ DCs (LAMP3+CCR7+). 
over 3000 BC samples, we identify a role for inflammatory cancer-associated fibroblasts (iCAFs) in tumor progression." 
[natcomm2020](https://www.nature.com/articles/s41467-020-18916-5)
[33033240](https://pubmed.ncbi.nlm.nih.gov/33033240/)

(PMhttps://www.ncbi.nlm.nih.gov/pmc/articles/PMC5687509/)

| name | feature | description |
| TAM | MRC1,SERPING1(C1) | tumor associated macrophages |
|CD1C+dentric cells| CD1C,CLEC10A | |
|monocytes | S100A8,S100A9 | |
|proliferating myeloid cells | TOP2A ||
|cross-presenting DCs | CLEC9A ||
|Follicular B cells | CD79A,MS4A1 | |
|LAMP3+DCs|LAMP3,CCR7||


## Candidate projects
- project google drive https://drive.google.com/drive/folders/1Pc_9lS8O6smXJki-4tsJRwlKFc6ZX6o-?ths=true
- 2019shurbi shared: https://drive.google.com/drive/folders/17abcYvuIBcvzak-qE7hxpYIjoxRVTnGA?usp=sharing


### 5' single-cell microbiome-host pipeline 
Shown in GATK PathSeq tool there is a small population of non-human, microbiome reads not aligned to human or host. 
When it is especially 5' seq there is possibility the reads come from non-human organisms. If we tweak the GATK PathSeq
we might be able to run it on sc-RNA data. There is high demands from pathologists working on cancer patient samples.
 
- contributors: (2019shurbi, hmgene) 
- references: bench mark, Braken is the winner [31398336], and slow GATK PathSeq [5048938]