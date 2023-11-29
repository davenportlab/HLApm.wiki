# HLA typing tools

## with WES, WGS

[HLA-LA](https://github.com/DiltheyLab/HLA-LA) 

[HLAscan](https://github.com/SyntekabioTools/HLAscan)

[Kourami](https://github.com/Kingsford-Group/Kourami) 


## with array data
[HIBAG](https://bioconductor.org/packages/release/bioc/html/HIBAG.html)
with [pre-fit models](https://hibag.s3.amazonaws.com/hlares_index.html)
* To generate a HIBAG ref. panel, filter SNPS that overlapping with your array data in a corresponding genome build.

[SNP2HLA](http://software.broadinstitute.org/mpg/snp2hla/)


## with bulk-RNA seq
[arcasHLA](https://github.com/RabadanLab/arcasHLA) 

[PHLAT](https://sites.google.com/site/phlatfortype) 
* It can also use DNA sequences as Input.
* To obtain access, please contact them at [regn.phlat@gmail.com](mailto:regn.phlat@gmail.com). A valid email with academic domain name is needed


> There are other tools: xHLA, HLAminer, HLAforest, OptType, seq2HLA, HLAprofiler, PolySolver,  etc.



# Public resource 
[HLA data from the 1000 Genome Project](https://www.internationalgenome.org/category/hla/): 5 sub-populations with about 500 individuals 

[HLA Ligand Atlas](https://hla-ligand-atlas.org/welcome): A resource of natural HLA ligands presented on benign tissues.
* comprehensive collection of tissue and HLA allele specific HLA ligands that are naturally presented. 

[HLA-SPREAD](https://hla-spread.igib.res.in):A Natural Language Processing based resource for curating HLA association from PubMed abstracts. HLA Web Resource for SNPs, Populations, Resources, ADRs, Diseases.

[IEAtlas](http://bio-bigdata.hrbmu.edu.cn/IEAtlas/): an atlas of HLA-presented immune epitopes derived from non-coding regions 


# HLA reference panel

[Michigan Imputation Server](https://imputationserver.readthedocs.io/en/latest/): HLA reference panel spanning five global populations based on ~20,000 whole-genome sequencing data 
* Based on my personal experience,  they are probably good at G-group resolution, but may have low accuracy at 2-field resolution comparing to output from HIBAG.


# HLA structure

[HLA3DB](https://hla3db.research.chop.edu): comprehensive annotation of peptide/HLA complexes enables blind structure prediction of T cell epitopes

[HLA3D](http://117.73.12.92:8083/home): an integrated structure-based computational toolkit for immunotherapy

[HLA-Arena](https://github.com/KavrakiLab/hla-arena): for the structural modeling and analysis of peptide-HLA complexes

[HLAMatchmaker](http://www.epitopes.net/downloads.html): Structural Modeling and Analysis of Peptide-HLA Complexes


# HLA-peptide binding 

[NetMHCpan](https://services.healthtech.dtu.dk/services/NetMHCpan-4.1/): Quantitative Predictions of  binding of peptides to any MHC molecule of known sequence using artificial neural networks (ANNs)

[PANDORA](https://github.com/X-lab-3D/PANDORA): anchor restrained modelling pipeline for generating peptide-MHC structures.
* It contains multiple functions to pre-process data and it's able to exploit different crucial domain knowledge provided by the user to guide the modelling.



[IEDB](http://tools.iedb.org/main/): Epitope Prediction

MATHLA: HLA-peptide binding prediction integrating bidirectional LSTM and multiple head attention mechanism


# Others


[HATK](https://github.com/WansonChoi/HATK): a collection of tools and modules to perform HLA fine-mapping analysis, which is to identify which HLA allele or amino acid position of the HLA gene is driving the disease. 

[LOHHLA](https://github.com/mskcc/lohhla): Loss Of Heterozygosity in Human Leukocyte Antigen, a computational tool to evaluate HLA loss using next-generation sequencing data.


[HLA‐EMMA](https://hla-emma.com): tool to analyse HLA class I and class II compatibility on the amino acid level

