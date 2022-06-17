### Tools
| name | description | link |
| - | - | - |
| RepDenovo | K-mer-based TE assembly |  [article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0150719) [dissertation](https://opencommons.uconn.edu/dissertations/1475/) [github](https://github.com/simoncchu/REPdenovo) |
| RepAHR | K-mer-based TE assembly, argue it outperforms RepARK and RepDenovo | [article](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-020-03779-w ) [github](https://github.com/bioinfomaticsCSU/RepAHR ) | 
| RepeatModeler2 | More comprelhensive .. | [article ](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7196820/ ) [github ](https://github.com/Dfam-consortium/RepeatModeler) |
| NearTrans | DEG + TEs | - |
| TEffectR | DEG + TEs | - |
| SPAdes | A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing The multisized de Bruijn graph DB | [article](https://www.liebertpub.com/doi/full/10.1089/cmb.2012.0021) | 

### Evolution Models
Genomic approaches to trace the history of human brain evolution with an emerging opportunity for transposon profiling of ancient humans
- There are two major classes of TEs: DNA transposons, which mobilize in the genome through a non-RNA-mediated cut-and-paste mechanism, and retrotransposons, which mobilize through RNA-mediated copy-and-paste mechanisms. Among retrotransposons, there are long terminal repeat (LTR) retrotransposon families, including endogenous retrovirus (ERVs), and non-LTR retrotransposon families. We mainly focus on the latter, specifically LINE-1s (L1s), Alus, and SVAs (SINE-VNTR-Alus) that generate de novo copies at the rate of ~ 1/104 births, ~ 1/29 births, and ~ 1/192 births in human germlines, respectively. ERV and L1 are highly expressed early in development and have undergone exaptation to regulate the expression of lncRNA and host genes, influencing blastocyst development, stem cell pluripotency, and antiviral resistance. Tools such as NearTrans [[96](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8525043/#CR96)] and TEffectR [[97](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8525043/#CR97)] have been developed to identify differentially expressed TEs and associate them with differentially expressed genes (DEGs) or nearby genes, respectively in the context of cancer, and the methods can be potentially repurposed to identify candidate regulatory TEs in the context of evolution.
- Technical challenges in TE insertion profiling with ancient DNA
 - cytosine deamination

 
### de brujn :
De novo Repeat Classification and Fragment Assembly https://dl.acm.org/doi/10.1145/974614.974643

algorithm and explanation: https://towardsdatascience.com/genome-assembly-using-de-bruijn-graphs-69570efcc270

SPAdes: A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing https://www.liebertpub.com/doi/full/10.1089/cmb.2012.0021

## 
A Field Guide to Eukaryotic Transposable Elements
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8293684/

Ten things you should know about transposable elements

Mammalian transposable elements and their impacts on genome evolution
1/3 are TEs (LINEs and SINES), horizontal TEs among lineages is rare. 
TEs in defense mechanisms has led to an evolution

Sequencing three crocodilian genomes to illuminate the evolution of archosaurs and amniotes
MITEs, ancient SINEs 23% of the alligator and 27% of the crocodile (50% human)
https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-1-415

Alu elements: know the SINEs
https://genomebiology.biomedcentral.com/articles/10.1186/gb-2011-12-12-236

New Ther1-derived SINE Squam3 in scaled reptiles
https://mobilednajournal.biomedcentral.com/articles/10.1186/s13100-021-00238-y

The Mobilome of Reptiles: Evolution, Structure, and Function
The mobilome of archosaurs
https://www.karger.com/Article/Fulltext/496416


Transposable elements contribute to cell and species-specific chromatin looping and gene regulation in mammalian genomes
https://www.nature.com/articles/s41467-020-15520-5

Horizontal transfer and evolution of transposable elements in vertebrates
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7070016/

Rare horizontal transmission does not hide long-term inheritance of SINE highly conserved domains in the metazoan evolution : evolution model
https://pubmed.ncbi.nlm.nih.gov/29491954/

Origin and evolution of SINEs in eukaryotic genomes
Ther-1 (vertebrates), B1 (rodents), CAN (carnivores)
Monomeric/Dimeric/Trimeric SINES : tRNA, 7SL RNA, 5SL RNA
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3242629/

RepeatProfiler: A pipeline for visualization and comparative analysis of repetitive DNA profiles
https://onlinelibrary.wiley.com/doi/10.1111/1755-0998.13305

SINEBase : 
https://sines.eimb.ru/