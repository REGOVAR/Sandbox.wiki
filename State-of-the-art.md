Here is a state of the art of genetic data analysis. In the context of Regovar project, we will focus mainly on variant analysis, prediction tools and on databases available.
Once this state of the art done, we will decide which features and data that will be managed by Regovar.

Resume
===
Below, as a resume of this state of the art, the list of all good ideas found by testing others tools, and also the list of all wrong thinks, and how we could avoid/fix it in regovar.


Pros
--
* Open Source license and free to use;
* Interactivity (Regovar shall be strong enougth to return result quickly);
* Saving intermediate results while doing an analyse;
* Using HPO to describe phenotype;
* Using [Phenolyzer](http://phenolyzer.usc.edu/) to return list of gene that should be checked
* A simplified online demo to test Regovar.
* Quick diagnostic's features (predifined set of genes and filters/annotation)
* Bed regions filter
* Server side computing (speed up analyses and save space for users)

Cons
--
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

***

Summary of tested tools
===
Softwares
--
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


Prediction
--


<table>
<tr><th>Name</th><th>Description</th><tr>
<tr><td>CADD</td><td>
<ul><li></li></ul></td></tr>
<tr><td valign="top"><b><a href="http://ibis.tau.ac.il/ssat/SpliceSiteFrame.htm>SSAT</a></b></td><td><ul>
   <li>Algorithm (Shapiro and Senapathy)</li>
   <li>Splicing site prediction</li>
   <li>Primate and Rodents</li>
   <li>Online tool</li>
   <li>INPUT : FASTA</li>
</ul></td></tr>

<tr><td valign="top"><b><a href="http://fathmm.biocompute.org.uk/">FATHMM</a></b></td><td><ul>
   <li>Functional Analysis through Hidden Markov Models</li>
   <li>Predicting the functional consequences of non-synonymous single nucleotide variants (nsSNVs), and non-coding variants</li>
   <li>HMM trained on the <a href="http://www.hgmd.cf.ac.uk/ac/index.php">HGMD</a> database</li>
   <li>Free and open source, possibility to download and trained with our datasets</li>
</ul></td></tr>

<tr><td valign="top"><b><a href="http://mendel.stanford.edu/SidowLab/downloads/gerp/">GERP</a></b></td><td><ul>
   <li></li>
</ul></td></tr>

<tr><td valign="top"><b><a href="http://www.umd.be/HSF3/">Human Splicing Finder</a></b></td><td><ul>
   <li></li>
</ul></td></tr>
<tr><td valign="top">LRScore</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">LRT</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">Mutation Taster</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">MutationAssessor</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">PhastCons</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">PhyloP</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">Polyphen2 (HDIV HVAR)</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">RadialSVM</td><td><ul><li></li></ul></td></tr>

<tr><td valign="top"><b><a href="http://sift.jcvi.org/">SIFT</a></b></td><td><ul>
   <li>Databases</li>
   <li>Work only for coding genom</li>
   <li>Based on the degree of conservation of amino acid</li>
</ul></td></tr>
<tr><td valign="top">SiPhy</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">UMD Predictor</td><td><ul><li></li></ul></td></tr>
<tr><td valign="top">Vest3Score</td><td><ul><li></li></ul></td></tr>
</table>




Databases
--
###Genes

* [ ] RefGene 
* [ ] Gencode
* [ ] UCSC Gene 

###Variation 
* [ ] 1000 Genomes
* [ ] dbSNP 
* [ ] DGV 
* [ ] ExAC
* [ ] EVS

###Phenotype & literature

* [ ] OMIM
* [ ] ClinVar
* [ ] Cancer gene census
* [ ] HGMD

###Regulation

* [ ] Encode 

###Conservation

* [ ] PhyloP
* [ ] PhastCons 

###Prediction

* [ ] dbNSFP




_Variants
* [ ] ?? Base de donnée cumulant les grandes cohortes d'exomes


* [ ] CG46



_Variants_
* [ ] ?? Base de donnée cumulant les grandes cohortes d'exomes
* [ ] 1000 Genomes
* [ ] Cancer gene census
* [ ] CG46
* [ ] ClinVar
* [ ] Cosmic
* [ ] dbNSFP
* [ ] dbSNP
* [ ] Decipher et DDD
* [ ] EVS
* [ ] ExAC
* [ ] gEAR [ext link] (http://gear.igs.umaryland.edu)
* [ ] Geno2MP [ext link] (http://geno2mp.gs.washington.edu/Geno2MP/#/)
* [ ] GoNL
* [ ] GWAS
* [ ] HRC
* [ ] Kaviar
* [ ] MakeMatcher
* [ ] Matchmaker Exchange
* [ ] MyGene2
* [ ] NCI60
* [ ] Occular Tissue DB [ext link] (https://genome.uiowa.edu/otdb/)
* [ ] Phenome Central
* [ ] SHIELD [ext link] (https://shield.hms.harvard.edu/)
* [ ] Sisu [ext link] (http://www.sisuproject.fi)

_Misc_
* [ ] ENCODE
* [ ] HPO
* [ ] HGMD
* [ ] OMIM
* [ ] RefGene
  - **Resume :** list of know transcriptions
  - [Schema description](http://ucscbrowser.genap.ca/cgi-bin/hgTables?hgsid=7474_TguneC5qhYKxDwJ1WJ3XiiTSRbCd&hgta_doSchemaDb=hg19&hgta_doSchemaTable=refGene)
  - [SQL schema](http://hgdownload.cse.ucsc.edu/goldenpath/hg19/database/refGene.sql), [data (txt.gz)](http://hgdownload.cse.ucsc.edu/goldenpath/hg19/database/refGene.txt.gz)