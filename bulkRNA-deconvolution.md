benchmark
https://www.nature.com/articles/s41467-020-19015-1

[xCell](https://academic.oup.com/bioinformatics/article/35/14/i436/5529146)
 
[MuSiC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6342984/)
[SCDC](https://academic.oup.com/bib/article/22/1/416/5699815)

```
Sys.setenv(R_REMOTES_NO_ERRORS_FROM_WARNINGS="true")
remotes::install_github("renozao/xbioc",auth_token="your token")
devtools::install_github("meichendong/SCDC",auth_token="your token")
```