Here is a state of the art of genetic data analysis. In the context of Regovar project, we will focus mainly on variant analysis, prediction tools and on databases available.
Once this state of the art done, we will decide which features and data that will be managed by Regovar.

Annotation tools
===
Below, as a resume of this state of the art, the list of all good ideas found by testing others tools, and also the list of all wrong thinks, and how we could avoid/fix it in regovar.


###Pros
* Open Source license and free to use;
* Interactivity (Regovar shall be strong enougth to return result quickly);
* Saving intermediate results while doing an analyse;
* Using HPO to describe phenotype;
* Using [Phenolyzer](http://phenolyzer.usc.edu/) to return list of gene that should be checked
* A simplified online demo to test Regovar.
* Quick diagnostic's features (predifined set of genes and filters/annotation)
* Bed regions filter
* Server side computing (speed up analyses and save space for users)

###Cons
<ul>
<li>No friendly user interface<br/>
<i>Regovar shall propose a modern and ergonomic HMI;</i></li>

<li>Space consuming <br/>
<i>Regovar heavy client shall not need to dowload on the user computer heavy database like hg19 to work;</i></li>

<li>"User alone" <br/> 
<i>Regovar shall have somthing like a hub or a library to allow user to share their analyses, merge/unify results;</i></li>

<li>Not available for a given OS <br/>
<i>Regovar heavy client shall be available on the 3 mains OS : Linux, Windows and Mac.</i></li>
</ul>


###Summary of tested softwares
* [x] [~~Alamut visual~~](https://github.com/REGOVAR/REGOVAR/wiki/soft_alamut_visual) (license fee)
* [x] [**Alamut Batch**](https://github.com/REGOVAR/REGOVAR/wiki/soft_alamut_batch) (license fee)
* [ ] [Annovar](https://github.com/REGOVAR/REGOVAR/wiki/soft_annovar)
* [ ] [BAPT](https://github.com/REGOVAR/REGOVAR/wiki/soft_BAPT) (free)
* [ ] [DNAstar](https://github.com/REGOVAR/REGOVAR/wiki/soft_dnastar) (trial, license fee)
* [ ] ERIS
* [ ] EVA (old version free, web)
* [ ] [**ExAM**] (http://sourceforge.net/projects/exam-exome-analysis-and-mining/) (free)
* [x] [**Exomiser**](https://github.com/REGOVAR/REGOVAR/wiki/soft_exomiser)
* [ ] Galaxy (libre, web)
* [ ] Gemini (libre, console)
* [x] [**Gene.iobio**](https://github.com/REGOVAR/REGOVAR/wiki/soft_geneiobio)
* [ ] GenoDiag (payant), test gratuit dispo (mail 02/2016)
* [ ] [**Genouest**](http://www.genouest.org/) - [git](https://github.com/genouest) (libre)
* [ ] KNIME (libre)
* [ ] Nextgene
* [ ] Polyweb
* [ ] Taverne (libre)
* [ ] UCSC genome browser (libre, web)
* [x] [**VarAFT**](https://github.com/REGOVAR/REGOVAR/wiki/soft_varaft) (free)
* [ ] [VaRank](http://www.lbgi.fr/VaRank/) (free, mail 12/2015)
* [ ] Variant Analysis
* [x] [**VariantTools**](https://github.com/REGOVAR/REGOVAR/wiki/soft_vtools)
* [ ] VarSeq (mail Sacha 22/07/2016)
* [x] [**wAnnovar**] (https://github.com/REGOVAR/REGOVAR/wiki/soft_wannovar)



***

Prediction tools
===

* [ ] CADD
* [x] [**SSAT**](http://ibis.tau.ac.il/ssat/SpliceSiteFrame.htm) - Online tool to predict splicing sites (Shapiro and Senapathy Algorithm)
* [x] [**FATHMM**](http://fathmm.biocompute.org.uk/) - Predicting the functional consequences of non-synonymous single nucleotide variants (nsSNVs), and non-coding variants. HMM trained on the [HGMD]. Free and open source, possibility to download and trained with our datasets(http://www.hgmd.cf.ac.uk/ac/index.php) database;
* [ ] [**GERP**](http://mendel.stanford.edu/SidowLab/downloads/gerp/)
* [ ] [**Human Splicing Finder**](http://www.umd.be/HSF3/)
* [ ] LRScore
* [ ] LRT
* [ ] Mutation Taster
* [ ] MutationAssessor
* [ ] PhastCons
* [ ] PhyloP<
* [ ] Polyphen2 (HDIV HVAR)
* [ ] RadialSVM
* [x] [**SIFT**](http://sift.jcvi.org/) - Only for coding genom, prediction based on the degree of conservation of amino acid
* [ ] SiPhy
* [ ] UMD Predictor
* [ ] Vest3Score


***

Databases
===

###Genes
* [x] [RefGen](http://ucscbrowser.genap.ca/cgi-bin/hgTables?hgsid=7474_TguneC5qhYKxDwJ1WJ3XiiTSRbCd&hgta_doSchemaDb=hg19&hgta_doSchemaTable=refGene) - _list of know transcriptions_
* [ ] [Gencode](http://www.gencodegenes.org/about.html)
* [ ] UCSC Gene 

###Variation 
* [x] [**1000 Genomes**](http://www.1000genomes.org/data) - _2500 genoms (vcf files)_
* [x] [**dbNSFP**](https://sites.google.com/site/jpopgen/dbNSFP) - _variants database that compiles for each variant several informations (prediction score, conservation score, ...)_
* [x] [**dbSNP**](http://www.ncbi.nlm.nih.gov/SNP/index.html) - _SNP variants database_
* [ ] DGV 
* [x] [**ExAC**](http://exac.broadinstitute.org/about) - _variants databases aggregation with additional information like population frequencies_
* [ ] EVS

###Phenotype & literature

* [x] [**OMIM**](http://www.omim.org/) - _associated variant has Mendelian diseases_
* [x] [**ClinVar**](http://www.ncbi.nlm.nih.gov/clinvar/) - _relationships among human variations and clinical phenotypes_
* [x] [**COSMIC Cancer gene census**](http://cancer.sanger.ac.uk/census/) - _about 500 genes for which mutations have been causally implicated in cancer_
* [x] [**HGMD**](http://www.hgmd.cf.ac.uk/ac/index.php) - _The Human Gene Mutation Database, gene lesions responsible for human inherited disease_

###Regulation

* [x] [**Encode**]() - _Annotation of non-coding genom (including elements that act at the protein and RNA levels, and regulatory elements, ...)_

###Conservation

* [ ] PhyloP
* [ ] PhastCons 

###Prediction

* [ ] dbNSFP

