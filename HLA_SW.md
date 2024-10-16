# HLA typing tools

## with WES, WGS

[HLA-LA](https://github.com/DiltheyLab/HLA-LA) 

[HLAscan](https://github.com/SyntekabioTools/HLAscan)

[Kourami](https://github.com/Kingsford-Group/Kourami) 

[Michigan Imputation Server](https://imputationserver.readthedocs.io/en/latest/): HLA reference panel spanning five global populations based on ~20,000 whole-genome sequencing data 
* Based on my personal experience, they are probably good at G-group resolution, but may have low accuracy at 2-field resolution comparing to output from HIBAG.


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

[HLAMatchmaker](http://www.epitopes.net/downloads.html):
* Microsoft Excel format and they consider two groups of epitopes (1) eplets verified experimentally with informative HLA antibodies and (2) the remaining eplets are theoretical considerations, and we do not know which ones will be antibody-verified. The International HLA Epitope Registry https://epregistry.com.br/ has HLA class I and class II eplet lists together with other types of information.

[Allele Frequencies Net Database (AFND)](http://www.allelefrequencies.net/default.asp)
* The Allele Frequency Net Database (AFND) provides the scientific community with a freely available repository for the storage of immune gene frequencies in different worldwide populations. Users can contribute the results of their work into one common database and can perform database searches on information already available. We have currently collected data in allele, haplotype and genotype format. However, the success of this website will depend on you to contribute your data.

[allelefrequencies](http://www.allelefrequencies.net/KIR-HLA/default.asp)
* The The KIR/HLA ligands Database (KIR/HLA-DB) is also a section of the [Allele Frequencies Net Database (AFND)](http://www.allelefrequencies.net/default.asp). The aim of this module is to serve as a repository for the storage of KIR and HLA ligands across worldwide populations.

[allelefrequencies](https://github.com/slowkow/allelefrequencies)
* HLA allele frequencies in tab-delimited format. 
* They share a single file [afnd.tsv](https://github.com/slowkow/allelefrequencies/blob/main/afnd.tsv) (5.99MB) in tab-delimited format with all allele frequencies for 8 HLA genes, 18 KIR genes, 2 MIC genes, and 29 cytokine genes from [Allele Frequency Net Database](http://allelefrequencies.net/) (AFND).


# HLA structure

[HLA3DB](https://hla3db.research.chop.edu): comprehensive annotation of peptide/HLA complexes enables blind structure prediction of T cell epitopes

[HLA3D](http://117.73.12.92:8083/home): an integrated structure-based computational toolkit for immunotherapy

[HLA-Arena](https://github.com/KavrakiLab/hla-arena): for the structural modeling and analysis of peptide-HLA complexes


# HLA-peptide binding 

[NetMHCpan](https://services.healthtech.dtu.dk/services/NetMHCpan-4.1/): Quantitative Predictions of  binding of peptides to any MHC molecule of known sequence using artificial neural networks (ANNs)

[PANDORA](https://github.com/X-lab-3D/PANDORA): anchor restrained modelling pipeline for generating peptide-MHC structures.
* It contains multiple functions to pre-process data and it's able to exploit different crucial domain knowledge provided by the user to guide the modelling.



[IEDB](http://tools.iedb.org/main/): Epitope Prediction

MATHLA: HLA-peptide binding prediction integrating bidirectional LSTM and multiple head attention mechanism


# HLA-TCR

[TCRMatch](https://github.com/IEDB/TCRMatch): Predicting T-Cell Receptor Specificity Based on Sequence Similarity to Previously Characterized Receptors

[CLAIRE](https://github.com/louzounlab/CLAIRE): deep learning based model for predicting TCR-HLA binding

[TCRdock](https://github.com/phbradley/TCRdock): TCR:peptide-MHC modeling and analysis, Structure-based prediction of T cell receptor:peptide-MHC interactions


# Others


[HATK](https://github.com/WansonChoi/HATK): a collection of tools and modules to perform HLA fine-mapping analysis, which is to identify which HLA allele or amino acid position of the HLA gene is driving the disease. 

[LOHHLA](https://github.com/mskcc/lohhla): Loss Of Heterozygosity in Human Leukocyte Antigen, a computational tool to evaluate HLA loss using next-generation sequencing data.


[HLA‐EMMA](https://hla-emma.com): tool to analyse HLA class I and class II compatibility on the amino acid level

[immunotation](https://www.bioconductor.org/packages/release/bioc/html/immunotation.html):Tools for working with diverse immune genes
[tcrdist3](https://github.com/kmayerb/tcrdist3):Flexible distance measures for comparing T cell receptors


