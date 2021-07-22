**We** are conducting collaborative international projects: Kim&KimLab@CCF group leads Clinical topics supporting all the literature and data materials related.
ParkLab@CNU leads Bioinformatics and support human power. All feel free to update this site, and make each project wiki page
with a prefix pj-XXXX (no worries we can change it later) where you will summarize and collect information.

**Team members:**
ojooseong, owljn-sy, hmgene, chungoo.park (github id required), Jihye (github id required)  

Your idea is the value. Automation and software suits are already available somewhere, (e.g. 
[BioTuring](https://blog.bioturing.com/)), but this also means that well-planned contributions in significant problems will
get more credit in the real market soon.  

## Meetings
### 07/22/2021 
- 오주성
GPCR-ligand interaction directionality (agonist vs antagonist)
db: IUPHAR CODA
feature: select 7k features using DRAGON | filter 1D,2D > 2-3k features | filter by RF importance > 990 features 
issues: RF vs SVD ( comment: cross reference identification)

SoEM 
application : human bladder cancer microbiome profiling
method : k-mer-based improvement

진소영
1. small-organelle enriched metagenomics: 
2. strobilation mechanisms of jellyfish: comment, model-based probablistic clustering 

paracentropogon rubripinnis (미역치)
perforin in fish and immunology in human https://www.pnas.org/content/117/38/23717

김성민
plastic dissimilation project


## Candidate Projects


### data-driven cell identification  
Bottom-up cell identification approaches consider a better batch correction, which 
correct technical, experimental biases. 
- issue: various cluster resolutions, or over-correction needs to be tunned  
- contributors: ojooseong
- references: Harmony [31740819], benchmarking [31948481], [sc-batch-correction](../wiki/sc-batch-correction)

### knowledge-base cell identification
Top-down cell identification utilizes human knowledge obtained from literature mining. 
Can you identify cell types and states by their marker genes?
[비트겐슈타인논리철학논고](https://www.youtube.com/watch?v=wNyv84wu_xM&ab_channel=5%EB%B6%84%EB%9A%9D%EB%94%B1%EC%B2%A0%ED%95%99)

- issues: cell type markers have categorical hierarchy among them, ordering and selective application changes the results.  
- contributors: owljn-sy
- references: read some topics ([cell-marker-macrophage](../wiki/cell-marker-macrophage), [MDSC](../wiki/MDSC) .. etc  


[31740819]: https://pubmed.ncbi.nlm.nih.gov/31740819/
[31948481]: https://pubmed.ncbi.nlm.nih.gov/31948481/
[31398336]: https://pubmed.ncbi.nlm.nih.gov/31398336/
[5048938]: https://academic.oup.com/bioinformatics/article/34/24/4287/5048938