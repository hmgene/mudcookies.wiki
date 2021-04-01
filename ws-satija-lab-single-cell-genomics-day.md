# 쫄지마!
한글로 써도 됩니다. 영어 한글 같이 있으면 한국 생명정보학에 기여하는 겁니다. 번역따윈 구글이 도울뿐 .. 

# 2021
* workshop location:
> * https://satijalab.org/scgd21/?fbclid=IwAR0B-zQPcyBL7WNqKcOnjrwu4uWEH1ea4eMWTJZpSHaAghh230s7QAkj_LM
* todo:
> * summarize the contents and implement scripts in the src directory
* contribution and participation:
> * use https://www.facebook.com/groups/koreanbioinformatics for Q/A
## regenerative single-cell models 
scVI model implements cell-specific gene expression using ZINB distributions  
https://www.nature.com/articles/s41592-018-0229-2
## cell topology matters
https://marionilab.github.io/miloR/articles/milo_gastrulation.html


# 2020 
link: https://satijalab.org/scgd20/
## Single-cell genomics: Recent advances and future directions
* link : https://www.youtube.com/watch?v=b9bqKulMLp8&ab_channel=SatijaLab
* Droplet scRNA-seq is not zero-inflated, but negative binomial; UMIs are key to this insight and dropouts are not needed (Svensson et al, Nat.Biot 2019).
* GLM-PCA (Townes et al, Genome Biology 2019)
* Reduce technical variation -> SCTransform
* Increase sensitivity -> SMART-seq3 (Hagemann-Jensen et al., bioRxiv 2019) : check out T-cell population profiles
* Cross-species alignment (Krienen et al, 2019, bioRxiv)
* cellular interactions by CellPhoneDB : Ligand-receptor, Secreted and cell surface (Vento-Tormo Nature 2018)
* NicheNet: signal transduction and gene regulatory networks (Browaeyes et al, Nature Methods 2019)
## Defining cellular identity based on multiple modalities
https://www.nature.com/articles/s41592-018-0229-2

## Analyzing single-cell ATAC-seq datasets
* common vs. unique tasks in scRNA-seq and scATAC-seq: peak calling and peak alignment to genes
* LSI (Latent Semantic Indexing) finds inverse document frequency(IDF) and local term frequency(TF) from rows and columns respectively for finding informative words  
* LDA (latent dirichelet allocation) for topic modeling factorize the problem into region-topic and topic-cell problems. 
* Jaccard similarity using binary data is fast but sensitive to sequencing depth.
* Benchmarking study (Chen et al, Genome Biol 2019)

## Analyzing spatially-resolved transcriptomic datasets
| general analysis | Spatial-specific tasks |
| :- | :- |
| Normalization, Feature Identification, Integration, Reduction, Clustering, Differentiation | Spatial pattern of genes, deconvolution of space to cell types, Spatial interaction |

