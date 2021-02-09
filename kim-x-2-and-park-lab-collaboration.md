**We** are conducting collaborative international projects: Kim&KimLab@CCF group leads Clinical topics supporting all the literature and data materials related.
ParkLab@CNU leads Bioinformatics and support human power. All feel free to update this site, and make each project wiki page
with a prefix pj-XXXX (no worries we can change it later) where you will summarize and collect information.

**Team members:**
ojooseong, owljn-sy, hmgene, chungoo.park (github id required), Jihye (github id required)  

Your idea is the value. Automation and software suits are already available somewhere, (e.g. 
[BioTuring](https://blog.bioturing.com/)), but this also means that well-planned contributions in significant problems will
get more credit in the real market soon.  


## Candidate Projects
### 5' single-cell microbiome-host pipeline 
Shown in GATK PathSeq tool there is a small population of non-human, microbiome reads not aligned to human or host. 
When it is especially 5' seq there is possibility the reads come from non-human organisms. If we tweak the GATK PathSeq
we might be able to run it on sc-RNA data. There is high demands from pathologists working on cancer patient samples.
 
- contributors: (chungoo.park, hmgene) 
- references: GATK PathSeq [5048938]( https://academic.oup.com/bioinformatics/article/34/24/4287/5048938 )

### data-driven cell identification  
Bottom-up cell identification approaches consider a better batch correction, which 
correct technical, experimental biases. 
- issue: various cluster resolutions, or over-correction needs to be tunned  
- contributors: ojooseong
- references: Harmony [31740819], benchmarking [31948481], [sc-batch-correction](../wiki/sc-batch-correction)

### knowledge-base cell identification
Top-down cell identification utilizes human knowledge obtained from literature mining. 
- issues: cell type markers have categorical hierarchy among them, ordering and selective application changes the results.  
- contributors: owljn-sy
- references: read some topics ([cell-marker-macrophage](../wiki/cell-marker-macrophage), [MDSC](../wiki/MDSC) .. etc  


[31740819]: https://pubmed.ncbi.nlm.nih.gov/31740819/
[31948481]: https://pubmed.ncbi.nlm.nih.gov/31948481/