# PAM50 Gene Set

There's a widely used gene set — **PAM50**, consisting of **50 genes** — used to classify breast cancer subtypes. It was introduced in the following paper:

> **Parker et al.**  
> *Supervised Risk Predictor of Breast Cancer Based on Intrinsic Subtypes*  
> [Journal of Clinical Oncology, 2009](http://jco.ascopubs.org/content/27/8/1160.abstract)

However, the **actual listing of the 50 genes** identified through their analysis **does not appear as a supplementary table** in that paper (or in most follow-up publications).

The **only place I’ve found the gene names explicitly listed** is in **Figure 1** of this later paper:

> [PMC3487945 – Figure 1](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3487945/figure/F1/)

But extracting gene symbols from a figure is **primitive, error-prone**, and—more importantly—**using gene symbols alone is imprecise** for unambiguous gene identification (due to symbol changes, aliases, etc.).

Nevertheless, for the benefit of others who may be searching, here is the list I manually typed out from the image:

```
[UBE2T
BIRC5
NUF2
CDC6
CCNB1
TYMS
MYBL2
CEP55
MELK
NDC80
RRM2
UBE2C
CENPF
PTTG1
EXO1
ORC6L
ANLN
CCNE1
CDC20
MKI67
KIF2C
ACTR3B
MYC
EGFR
KRT5
PHGDH
CDH3
MIA
KRT17
FOXC1
SFRP1
KRT14
ESR1
SLC39A6
BAG1
MAPT
PGR
CXXC5
MLPH
BCL2
MDM2
NAT1
FOXA1
BLVRA
MMP11
GPR160
FGFR4
GRB7
TMEM45B
ERBB2]
```


If you know of an **official, parseable source** for the PAM50 gene list (preferably with stable gene identifiers), please share it!
