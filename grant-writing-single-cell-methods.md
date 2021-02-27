Filtering and normalization of scRNA-seq data 

We applied three quality measures on raw gene-cell-barcode matrix for each cell: mitochondrial genes (≤10%, unique molecular identifiers (UMIs)), and gene count > 200. The UMI count for the genes in each cell was log-normalized and scaled by the total counts / 10k using NormalizeData in Seurat. For each batch, we used the filtered cells (min.cells = 10), and genes (min.feature = 100). For the remaining cells and genes, we defined relative expression by centering using the Seurat ScaleData function (regress out mitochondrial percentage), and ran PCA using RunPCA function (default options: npcs=50). The PCA  results were fed into Harmony integration to correct possible technical or patient batch factors (PMID: 31740819). The relative expression levels across the remaining subset of cells and genes were used for subsequent analysis. 

Unsupervised dimensional reduction and clustering 

The top 20 harmony embedding components were used as input of Seurat Clustering. Cell clustering and UMAP visualization were performed using the FindClusters and RunUMAP functions, respectively (R 3.6.2). Instead of applying various resolutions we used these fine clusters for examining cell types in a bottom-up way. The annotations of cell identity on each cluster were defined by the expression of known marker genes. 

