## To read
- Dissection of a CTCF topological boundary uncovers principles of enhancer-oncogene regulation

## Background
Core Transcriptional Regulatory Circuitry in Human Embryonic Stem Cells
- OCT4, SOX2 and NANOC form a regulatory circuitry consisting of autoregulatory and feedforward loops in ES cell development


## dbs 
- CRCdb https://bio.liclab.net/crcdb/index.html
- ATACdb https://academic.oup.com/nar/article/49/D1/D55/5943839
- dbCoRC http://dbcorc.cam-su.cn/ https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5753200/
- ATACdb https://academic.oup.com/nar/article/49/D1/D55/5943839 

## cell/tissue-type determinants

Promoter/enhancer-based controllability of regulatory networks

SCENIC+: single-cell multiomic inference of enhancers and gene regulatory networks
> enhancer-driven GRNs (eGRNs).

### CRC Lung
Aberrant super-enhancer landscape reveals core transcriptional regulatory circuitry in lung adenocarcinoma


### CRC Muscle 
Genomic and Epigenetic Changes Drive Aberrant Skeletal Muscle Differentiation in Rhabdomyosarcoma

### Other applications
Single-cell, whole-embryo phenotyping of mammalian developmental disorders

## Methods

### String hashing
https://cp-algorithms.com/string/string-hashing.html

### Super Enhancer Callers

Cell2013Young, Master transcription factors and mediator establish super-enhancers at key cell identity genes
> ROSE
> https://github.com/younglab/ROSE
> cloudROSE https://www.sciencedirect.com/science/article/pii/S221501612030385X

NatGen2019Lander, Activity-by-contact model of enhancer–promoter regulation from thousands of CRISPR perturbations
> https://github.com/broadinstitute/ABC-Enhancer-Gene-Prediction


| ![image](https://user-images.githubusercontent.com/23003112/195414236-4f903ed5-5ec8-4565-a78e-6ce019f34657.png) | ![image](https://user-images.githubusercontent.com/23003112/195414740-31a0a6ae-406d-4e3e-aca0-c143ddea7cfd.png) |


### CRC Callers

GR2016Young, Models of human core transcriptional regulatory circuitries
> CRCMapper
> https://github.com/younglab/CRCmapper

Aberrant super-enhancer landscape reveals core transcriptional regulatory circuitry in lung adenocarcinoma
> ROSE, CRCMapper were used 

Core transcriptional regulatory circuitries in cancer
> Key features of CRC include (1) self-regulated expression of each core TF, (2) direct regulation among core factors, and (3) feed-forward transcriptional control.
> Coltron vs CRC Mapper 
![image](https://user-images.githubusercontent.com/23003112/194879216-df823be1-3329-4f2d-a667-553972052bde.png)
![image](https://user-images.githubusercontent.com/23003112/195414593-6043cc7e-22c9-4eba-bfaf-0b1ec90cce62.png)


Active medulloblastoma enhancers reveal subgroup-specific cellular origins
> coltron

NatComm2021, Multiple roles of H2A.Z in regulating promoter chromatin architecture in human cells
> despite nucleosomes displaying a similar level of occupancy in promoters, they exhibited differential sensitivity to MNase digestion[28](https://www.nature.com/articles/s41467-021-22688-x#ref-CR28),[29](https://www.nature.com/articles/s41467-021-22688-x#ref-CR29),[30](https://www.nature.com/articles/s41467-021-22688-x#ref-CR30). Combined with a more recent study[23](https://www.nature.com/articles/s41467-021-22688-x#ref-CR23), the emerging view is that high nucleosome occupancy does not necessarily exclude high accessibility.

CSC2016Young, 3D chromosome regulatory landscape of human pluripotent cells
> CTCF-CTCF=>TAD


Nat2022Stark,Differential cofactor dependencies define distinct types of human enhancers
> canonical Mediator[7](https://www.nature.com/articles/s41586-022-04779-x#ref-CR7) seemed dispensable for P53-responsive enhancers, and MED14-depleted cells induced endogenous P53 target genes. Similarly, BRD4 was not required for the transcription of genes that bear CCAAT boxes and a TATA box (including histone genes and LTR12 retrotransposons) or for the induction of heat-shock genes.
> Multicellular organisms depend on differential gene transcription mediated by enhancers, which bind transcription factors (TFs) and recruit cofactors (COFs) to activate transcription[1](https://www.nature.com/articles/s41586-022-04779-x#ref-CR1). Both COFs and the DNA-binding TFs are crucial for enhancer function[2](https://www.nature.com/articles/s41586-022-04779-x#ref-CR2) and transcription activation at the initiation, pause-release or elongation step[7](https://www.nature.com/articles/s41586-022-04779-x#ref-CR7),[8](https://www.nature.com/articles/s41586-022-04779-x#ref-CR8). Prominent COFs include the acetyltransferase P300 (also known as EP300) and the Mediator complex, which mediate histone modifications, RNA polymerase II (Pol II) recruitment and transcription initiation[7](https://www.nature.com/articles/s41586-022-04779-x#ref-CR7),[9](https://www.nature.com/articles/s41586-022-04779-x#ref-CR9), and bromodomain-containing protein 4 (BRD4) and cyclin-dependent kinase 9 (CDK9), which mediate transcriptional pause-release and elongation[8](https://www.nature.com/articles/s41586-022-04779-x#ref-CR8),[10](https://www.nature.com/articles/s41586-022-04779-x#ref-CR10).
> stress-inducible promoters do not associate with Mediator in yeast[24](https://www.nature.com/articles/s41586-022-04779-x#ref-CR24). However, it is also unexpected, as P53 directly interacts with Mediator[7](https://www.nature.com/articles/s41586-022-04779-x#ref-CR7),[25](https://www.nature.com/articles/s41586-022-04779-x#ref-CR25),[26](https://www.nature.com/articles/s41586-022-04779-x#ref-CR26), and most activators of stress-responsive genes recruit Mediator[24](https://www.nature.com/articles/s41586-022-04779-x#ref-CR24).

NatComm2018Kellis,High-resolution genome-wide functional dissection of transcriptional regulatory regions and nucleotides in human
> HiDRA (High-resolution Dissection of Regulatory Activity), ATAC-STARR-seq
> both enhancers and promoters have high DNA accessibility and low H3K27me3, but distal enhancers show relatively higher H3K27ac and H3K4me1 while promoters show relatively higher H3K9ac and H3K4me3[8](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR8),[9](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR9). 
> Synthesis-based approaches (e.g., MPRA[14](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR14), CRE-seq[15](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR15)) use oligonucleotide synthesis technology to generate elements and coupled barcodes. Genome-fragmentation approaches (e.g., STARR-seq[16](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR16), Cap-STARR-seq[17](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR17),[18](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR18), ChIP-STARR[19](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6300699/#CR19)) use DNA fragments collected or captured from genomic DNA.

Nature2019Stark, Transcriptional cofactors display specificity for distinct types of core promoters
> Distinct compatibilities between COFs and promoters can explain how different enhancers specifically activate distinct sets of genes[9](https://www.nature.com/articles/s41586-019-1210-7#ref-CR9), alternative promoters within the same genes, and distinct transcription start sites within the same promoter[13](https://www.nature.com/articles/s41586-019-1210-7#ref-CR13).
> high-throughput promoter-activity assay, self-transcribing active core promoter-sequencing (STAP-seq)[14](https://www.nature.com/articles/s41586-019-1210-7#ref-CR14),

Nature2017Stark, Resolving systematic errors in widely used enhancer activity assays in human cells
> (i) the bacterial plasmid origin of replication (ORI) functions as a conflicting core promoter and (ii) a type I interferon (IFN-I) response is activated. These cause confounding false positives and negatives in luciferase assays and STARR-seq screens. We overcome both problems by employing the ORI as core promoter and by inhibiting two IFN-I-inducing kinases, enabling genome-wide STARR-seq screens in human cells

## new readings
CSC2016, Young, 3D chromosome regulatory landscape of human pluripotent cells
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4848748/
> insulator neighborhood, TAD seperation
> e-p, p-p

## experiments - active enhancer assays



De novo identification of essential protein domains from CRISPR-Cas9 tiling-sgRNA knockout screens

Nature2022, Differential cofactor dependencies define distinct types of human enhancers
https://pubmed.ncbi.nlm.nih.gov/35650434/, https://www.imp.ac.at/groups/alexander-stark/publications/
> Similarly, BRD4 was not required for the transcription of genes that bear CCAAT boxes and a TATA bo

NatGenetics2022, Long-range phasing of dynamic, tissue-specific and allele-specific regulatory elements
https://www.nature.com/articles/s41588-022-01188-8
> Structural variance
> H19 parental imprinting (F:met, M:not-met), CTCF barrier -| IGF2
> 


## CRISPR mutagenesis
Discovery of cancer drug targets by CRISPR-Cas9 screening of protein domains


Integrative genome modeling platform reveals essentiality of rare contact events in 3D genome organizations

Systematic discovery of biomolecular condensate-specific protein phosphorylation



Dynamics and Spatial Genomics of the Nascent Transcriptome by Intron seqFISH
> distance between nascent RNAs and gene loci  

## Deep learning
Train Pr(ChIP|RNA) with GAN 
> 

3D modeling and rendering of chromatin
> Contact matrix => geometric format => rendered image
> 

## Acetylation & Pol2
Now open: Evolving insights to the roles of lysine acetylation in chromatin organization and function  
>H3K4me3 and H3K9ac serve as markers for genes that have been transcribed rather than as drivers of transcription per se ([Howe et al., 2017](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib41)).
>maintenance of histone acetylation patterns at already active genes requires ongoing transcription. However, these studies do not address how histone acetylation at inactive, repressed genes enhances Pol II recruitment and [transcription activation](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/transcription-initiation).
>YEATS2 is amplified in non-small-cell lung cancer (NSCLC), contributing to tumorigenic transcription programs ([Mi et al., 2017](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib75)).
>residence time of Pol II was clearly influenced by [transcription elongation](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/transcription-elongation) and H3K4me levels.
>SIRT6 (sirtuin 6) deacetylase interacts with Pol II and inhibits the release of the [negative elongation factor](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/negative-elongation-factor) (NELF), thereby stabilizing Pol II pausing near promoters in mESCs
>p300/CBP (CREB binding protein) and H3K27ac at enhancers are key to the regulation of transcriptional bursting in various cellular contexts
>promoter-enhancer interaction enhances PIC assembly, release of paused Pol2, tuning of Pol2 burst duration
>[HDAC3](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/hdac3), as part of NCOR/SMRT (nuclear receptor corepressor/silencing mediator for [retinoid](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/retinoid) and thyroid receptor) co-repressor complexes, antagonizes p300/CBP function in multiple myeloma cell lines ([Hogg et al., 2021](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib40))
>**inhibition of p300/CBP KAT activity does not disrupt p300/CBP or TF binding but does severely attenuate Pol II recruitment and transcription initiation at enhancers and enhancer-regulated genes**
>[BRD2](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/brd2) and BRD4 also participate in blocking R-loop accumulation ([Kim et al., 2019](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib55); [Lam et al., 2020](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib59)). BRD2 interacts with and enhances the activity of [TOP1](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/top1) (topoisomerase I) to restrain R-loops, and BRD4 indirectly promotes TOP1 activity by phosphorylation of CTD (carboxy-terminal domain) of the largest subunit of Pol II ([Baranello et al., 2016](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib1); [Kim et al., 2019](https://www.sciencedirect.com/science/article/pii/S1097276521010662?via%3Dihub#bib55)).

## nucleosome occupancy
Sequence-based prediction of single nucleosome positioning and genome-wide nucleosome occupancy
https://www.pnas.org/doi/10.1073/pnas.1205659109
Octamer energy model 

## Pol2
Structural insights into nuclear transcription by eukaryotic DNA-dependent RNA polymerases  
broad vs peak promoter in housekeeping vs cell-specific 

Tight associations between transcription promoter type and epigenetic variation in histone positioning and modification
broad promoters histones were highly distributed and aligned in an orderly fashion (H3K9ac).

Transcription shapes genome-wide histone acetylation patterns 
    histone acetylation is a consequence of RNAPII promoting both the recruitment and activity of histone acetyltransferases.
##
Enhancer reprogramming promotes pancreatic cancer metastasis

Multiscale and integrative single-cell Hi-C analysis with Higashi
https://www.nature.com/articles/s41587-021-01034-y

4D nucleome modeling : not involve merely an improvement of our computational and experimental techniques, but also a restructuring of the community itself. 

Transcriptional activation during cell reprogramming correlates with the formation of 3D open chromatin hubs

Differential cofactor dependencies define distinct types of human enhancers : fig.2.e TP53(independent of BRD4 vs JUN (P300-dependent)

Restraint-based three-dimensional modeling of genomes and genomic domains : Fig.1 data-driven modeling (collection, representation, model building, model analysis ), Table 1. summary of scoring 

De novo prediction of human chromosome structures: Epigenetic marking patterns encode genome architecture : entropy model 

Dynamics of CTCF- and cohesin-mediated chromatin looping revealed by live-cell imaging : cohesin distance model, Bayesian


## bioinformatics
Deep convolutional neural networks (CNNs) achieve the current state of the art at predicting gene expression from DNA sequences for the human and mouse genomes
- Deep learning sequence-based ab initio prediction of variant effects on expression and disease risk
- Cross-species regulatory sequence activity prediction.
- Sequential regulatory activity prediction across chromosomes with convolutional neural networks
- Predicting mRNA abundance directly from genomic sequence using deep convolutional neural networks
- Effective gene expression prediction from sequence by integrating long-range interactions
- DeepSTARR predicts enhancer activity from DNA sequence and enables the de novo design of synthetic enhancers 
- A systematic evaluation of Hi-C data enhancement methods for enhancing PLAC-seq and HiChIP dataJ
- Sequence training : http://compbio.mit.edu/ChromHMM/

Identifying synergistic high-order 3D chromatin conformations from genome-scale nanopore concatemer sequencing : concatemer network. Pore-c, Association Rule mining

Identification of significant chromatin contacts from HiChIP data by FitHiChIP

https://kipoi.org/:  It currently contains 2199 different models, covering canonical predictive tasks in transcriptional and post-transcriptional gene regulation.

 : 

Histone hyperacetylation disrupts core gene regulatory architecture in rhabdomyosarcoma : hyperacetylation selectively halts CR TF transcription. Hyperacetylation removes RNA polymerase II (RNA Pol II) from core regulatory genetic elements, and eliminates RNA Pol II but not BRD4 phase condensates.

YY1 Is a Structural Regulator of Enhancer-Promoter Loops : CTCF-CTCF interactions are major. Variance of Cancer/Tissue-specific Enhancers > Promoters

Phase separation drives aberrant chromatin looping and cancer development : IDR, FG within NUP98-HOXA9, cancer acquiring mutation to establish oncogenic TF condensates via phase separation. Ewing's sarcoma. IDRs in chimeric TFs drive oncogenesis.

Chromatin extrusion explains key features of loop and domain formation in wild-type and engineered genomes : a fractal globule => tension globule + CTCF and cohesin interphase. 

A pathway for mitotic chromosome formation : condensin I (scaffold) and II (looper) compact model 

Mechanistic modeling of chromatin folding to understand function : bridge-induced vs loop extrusion attraction models https://www.nature.com/articles/s41592-020-0852-6


A conceptual framework for understanding phase separation and addressing open questions and challenges
- coacervation, percolation(networking transition) vs phase separation (density)

Writing methods:
https://www.nature.com/articles/nature16546
Gryder, https://www.nature.com/articles/s41588-019-0534-4


Phase separation transcriptional condensates, transition points at a particular number of binding sites. It will also support how multi-3D-contacts become more predictive model the binding sites model.  
https://pubmed.ncbi.nlm.nih.gov/31398323/

GR forms phase-separated condensates
https://www.pnas.org/doi/10.1073/pnas.2024685118

“H3K27ac can actively promote transcription at two temporally distinct stages” https://www.nature.com/articles/nrm3889

high mobility group N (HMGN) proteins. https://www.nature.com/articles/s42003-022-03099-0

histone acetylation stimulates transcription of paused genes by release of Pol II into elongation, and that increased acetylation is not a consequence of their enhanced expression. https://academic.oup.com/nar/article/48/9/4877/5820882

CTCF insulating effect https://www.cell.com/cell/pdf/S0092-8674(17)31317-X.pdf

Shell theory: core: Pol2, med: Histone, outer: TF, 3D contact frequency Pol2 > Histone > TF
 
Gryder, PolII consendation and hyper acetylation https://pubs.acs.org/doi/full/10.1021/acschembio.1c01000

R. young BRD4,Pol2 in LLP https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8675292/

Liquid-Liquid-Phase (LLP) Separation in the active enhancer clusters https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6709854/

brd4: https://reader.elsevier.com/reader/sd/pii/S0092867419309560?token=32F203CA5D88799AC6231CAEEC473CE81377CD8527724510E7E222A49AE496DC2F0AD58FBCD63007B26EBF48D03FCFDE&originRegion=us-east-1&originCreation=20220317170749
### tools
web-base network tools : https://www.ecoomicsanalyst.ca/home.xhtml

4DNucleome browser : https://twitter.com/jmuiuc/status/1496306341560086528?t=hug1GEHjgJjkcwWD2r4cTQ&s=09&fbclid=IwAR2YAUDpHjnn8OWqY1lNKzllK-s3diVbY4H2HMAxrGq0ReGZnmt8OVtBexU

docking simulator :https://vina.scripps.edu/ 

### Super Enhancer model
- Original paper: https://pubmed.ncbi.nlm.nih.gov/24119843/
- Review 2022: https://www.sciencedirect.com/science/article/pii/S0955067422000114
BG15n effect prediction ~ AR binding at the promoter (B) + ac (A) + AR 3D contacts (B) +  PPI (CTCF, and  TF-TF interactions)  (d)
- CTCF-E-P interaction transition profiles, cell identification problem, 2D profiling (Fig.3-C) :https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4197132/

### Cotranscriptional Regulation
- MYC pause releases (RichardYoung2010cell) https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2864022/
- PolII associated model  : https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7410051/

## Pol2 model
Pause regulates initiation: https://www.nature.com/articles/s41467-019-11536-8

### ABC model
(nat.genetics 2019) https://www.nature.com/articles/s41588-019-0538-0  : DE-G and DP-G contacts are tested using CRISPR perterbation at the DNA elements.
ABC model : 

`
ABC_score = A_e x C_e,g / sum( A_e x C_eg ) for all e
`

### normalization
- https://experiments.springernature.com/articles/10.1007/978-1-0716-1390-0_1

MYC - enhancer docking :
https://www.sciencedirect.com/science/article/pii/S2211124718304017?via%3Dihub#fig1
### Stability
decay, T_half score : https://www.nature.com/articles/s41588-019-0534-4/figures/8

### Methods
web programming : https://www.youtube.com/watch?v=t1aXuJkmTg8&ab_channel=TechLead
https://github.com/techleadhd/bigcanvasdemo
 