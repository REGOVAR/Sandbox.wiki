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
* User friendly (users without programming experience can easily use tools and workflows)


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


<li>Selects automatic (and only) varying the most deleterious<br/>
<i>Regovar shall only help user to select and filter variant. It should not take the decision for her</i></li>
</ul>


<li>boring setting befor stating<br/>
<i>Regovar shall be easy to set up, and quickly ready to start</i></li>


<li>Hard to install, lot of (and sometime old) dependencies<br/>
<i>Regovar shall be easy to install for the enduser. package for Linux and Mac, setup exe for Windows. And shall require external dependencies that the user shall install himself</i></li>


<li>Need to contact by email or phone the team to get a trial version of the tool<br>
<i>Regovar shall be simple to test, without engaging the user (account creation, contact information, etc.)</i></li>
</ul>



###Summary of tested softwares
* [x] [**Alamut visual**](https://github.com/REGOVAR/REGOVAR/wiki/soft_alamut_visual) - _license fee, native GUI_
* [x] [**Alamut Batch**](https://github.com/REGOVAR/REGOVAR/wiki/soft_alamut_batch) - _license fee, cmd line tool_
* [x] [**Annovar**](https://github.com/REGOVAR/REGOVAR/wiki/soft_annovar) - _free, cmd line_
* [x] [**BAPT**](https://github.com/REGOVAR/REGOVAR/wiki/soft_BAPT) - _free, cmd line tool_
* [x] [**DNAstar**](https://github.com/REGOVAR/REGOVAR/wiki/soft_dnastar) - _license fee, native GUI_
* [ ] [ERIS](https://github.com/REGOVAR/REGOVAR/wiki/soft_eris) - _no license fee but not free, online GUI_
* [x] [~~EVA~~] (https://github.com/REGOVAR/REGOVAR/wiki/soft_eva) - _no more available ?_
* [x] [~~ExAM~~] (https://github.com/REGOVAR/REGOVAR/wiki/soft_exam) - _free_
* [x] [**Exomiser**](https://github.com/REGOVAR/REGOVAR/wiki/soft_exomiser) - _free, cmd line, online tool demo_
* [x] [**Galaxy**](https://github.com/REGOVAR/REGOVAR/wiki/soft_galaxy) - _free, online GUI_
* [x] [**Gemini**](https://github.com/REGOVAR/REGOVAR/wiki/soft_gemini) - _free, cmd line_
* [x] [**Gene.iobio**](https://github.com/REGOVAR/REGOVAR/wiki/soft_geneiobio) - _free, online GUI, online API_
* [ ] [GenoDiag] - _license fee_ , test gratuit dispo (mail 02/2016)
* [x] [**Genouest**](https://github.com/REGOVAR/REGOVAR/wiki/soft_genouest)
* [x] [**Knime4Bio**] (https://github.com/REGOVAR/REGOVAR/wiki/soft_knime) - _free_
* [ ] [Nextgene] (https://github.com/REGOVAR/REGOVAR/wiki/soft_nextgene) - sacha essaye de le faire fonctionner :)
* [x] [**Polyweb**] (https://github.com/REGOVAR/REGOVAR/wiki/soft_polyweb)
* [ ] [Taverne] (https://github.com/REGOVAR/REGOVAR/wiki/soft_taverne)
* [ ] [UCSC genome browser] (https://github.com/REGOVAR/REGOVAR/wiki/soft_ucscGenomeBrowser) - _free, online_
* [x] [**VarAFT**](https://github.com/REGOVAR/REGOVAR/wiki/soft_varaft) - _free, native GUI_
* [x] [**VaRank**](https://github.com/REGOVAR/REGOVAR/wiki/soft_varank) - _free, cmd line tool_
* [ ] [Variant Analysis] (https://github.com/REGOVAR/REGOVAR/wiki/soft_variantAnalysis) - _license fee, online_
* [x] [**VariantTools**](https://github.com/REGOVAR/REGOVAR/wiki/soft_vtools) - _free, cmd line tool_
* [x] [**VarSeq**] (https://github.com/REGOVAR/REGOVAR/wiki/soft_varseq) - _license fee, native GUI_
* [x] [**wAnnovar**] (https://github.com/REGOVAR/REGOVAR/wiki/soft_wannovar) - _free, online tool_



***

Prediction tools
===
* [x] [**CADD**](http://cadd.gs.washington.edu/) - _Combined Annotation Dependent Depletion; quantitatively prioritize functional, deleterious, and disease causal variants across a wide range of functional categories, effect sizes and genetic architectures_
* [x] [**dbNSFP**](https://sites.google.com/site/jpopgen/dbNSFP) - _variants database that compiles for each variant several informations (prediction score, conservation score, ...)_
* [x] [**FATHMM**](http://fathmm.biocompute.org.uk/) - _predicting the functional consequences of non-synonymous single nucleotide variants (nsSNVs), and non-coding variants. HMM trained on the [HGMD](http://www.hgmd.cf.ac.uk/ac/index.php). Free and open source, possibility to download and trained with our datasets database_
* [x] [**GERP**](http://mendel.stanford.edu/SidowLab/downloads/gerp/) - _Genomic Evolutionary Rate Profiling; gives a score, the more an area is preserved in the species, the higher the score is_
* [x] [**Human Splicing Finder**](http://www.umd.be/HSF3/) - _aimed to help studying the pre-mRNA splicing; integrated all available matrices to identify exonic and intronic motifs, as well as new matrices to identify hnRNP A1, Tra2-β and 9G8_
* [x] ~~LR score / LRT~~ - _"common" statistical algorithm_
* [x] [**MutaScript**](http://www.assises-genetique.org/upload/flash1.pdf) (page 5) - _give a mutational score to transcript_
* [x] [**Mutation Taster**](http://www.mutationtaster.org/) - _online tool to predict the impact of a variant in coding or non coding sequence (based on Ensembl)_
* [x] [**MutationAssessor**](http://mutationassessor.org/r3/) - _predicts the functional impact of amino-acid substitutions in proteins, such as mutations discovered in cancer or missense polymorphisms. The functional impact is assessed based on evolutionary conservation of the affected amino acid in protein homologs. The method has been validated on a large set (60k) of disease associated (OMIM) and polymorphic variants_
* [x] [**PhastCons**](http://genome.ucsc.edu/goldenPath/help/phastCons.html) - _gives a score, the more an area is preserved in the species, the higher the score is_
* [x] [**PhyloP**](https://genome.ucsc.edu/cgi-bin/hgTables?hgsid=506321175_h1JbHXxGYrLbdVyTCqBUNBk7diW8&clade=vertebrate&org=Zebrafish&db=danRer7&hgta_group=allTables&hgta_track=danRer7&hgta_table=phyloP8way&hgta_regionType=range&position=chr13%3A20187470-20192898&hgta_outputType=wigData&hgta_outFileName=) - _conservation score derived from Multiz alignment of 8 vertebrate species_
* [x] [**Polyphen2** (HDIV HVAR)](http://genetics.bwh.harvard.edu/pph2/) - _predicts possible impact of an amino acid substitution on the structure and function of a human protein using straightforward physical and comparative considerations_
* [x] ~~RadialSVM~~ - _algo type like HMM_
* [x] [**SIFT**](http://sift.jcvi.org/) - _only for coding genom, prediction based on the degree of conservation of amino acid_
* [x] [**SiPhy**](http://portals.broadinstitute.org/genome_bio/siphy/) - _help o detect bases under specises conservation. It takes full advantage of deeply sequenced **phylogenies** to estimate both unlikely substitution patterns as well as slowdowns or accelerations in mutation rates_
* [x] [**SSAT**](http://ibis.tau.ac.il/ssat/SpliceSiteFrame.htm) - _online tool to predict splicing sites (Shapiro and Senapathy Algorithm)_
* [x] [UMD Predictor](http://umd-predictor.eu/) - _identify potential pathogenic variations, by analyzing localization within the protein, conservation, biochemical properties of the mutant and wild-type residues, and the potential impact of the variation on mRNA_



***

Databases
===

###Genes
* [x] [**Ensembl**](http://www.ensembl.org/info/genome/index.html) - _stores areas of the genome that differ between individual genomes ("variants") and, where available, associated disease and phenotype information_
* [x] [**Gencode**](http://www.gencodegenes.org/about.html) - _sub-project of the ENCODE; enhanced human genom database, including protein-coding loci with alternatively splices variants, non-coding loci and pseudogenes_
* [x] [**RefGen**](http://ucscbrowser.genap.ca/cgi-bin/hgTables?hgsid=7474_TguneC5qhYKxDwJ1WJ3XiiTSRbCd&hgta_doSchemaDb=hg19&hgta_doSchemaTable=refGene) - _list of know transcriptions_
* [x] [**UCSC Gene**](https://genome.ucsc.edu/cgi-bin/hgTables) - _online browser which allow to find description and download severeal of the best known databases_

###Variation 
* [x] [**1000 Genomes**](http://www.1000genomes.org/data) - _2500 genoms (vcf files)_
* [x] [**ClinVar**](http://www.ncbi.nlm.nih.gov/clinvar/) - _relationships among human variations and clinical phenotypes_
* [x] [**COSMIC Cancer gene census**](http://cancer.sanger.ac.uk/census/) - _about 500 genes for which mutations have been causally implicated in cancer_
* [x] [**dbSNP**](http://www.ncbi.nlm.nih.gov/SNP/index.html) - _SNP variants database_
* [x] [**Decipher**](https://decipher.sanger.ac.uk/) - _contains data from 21510 patients who have given consent for broad data-sharing. Used to share and compare phenotypic and genotypic data_
* [x] [**DGV**](http://dgv.tcag.ca/dgv/app/home) - _curated catalogue of human genomic structural variation_ 
* [x] [**EVS**](http://evs.gs.washington.edu/EVS/) - _Exome Variant Server; genes mutatation contributing to heart, lung and blood disorders_
* [x] [**ExAC**](http://exac.broadinstitute.org/about) - _variants databases aggregation with additional information like population frequencies_
* [x] [**GoNL**](http://www.nlgenome.nl/) - _DNA of 750 Dutch people (trio)_
* [x] [**HGMD**](http://www.hgmd.cf.ac.uk/ac/index.php) - _the Human Gene Mutation Database; gene lesions responsible for human inherited disease_



###Phenotype & literature

* [x] [**OMIM**](http://www.omim.org/) - _associated variant has Mendelian diseases_


###Regulation
* [x] [**Encode**](https://genome.ucsc.edu/ENCODE/) - _annotation of non-coding genom (including elements that act at the protein and RNA levels, and regulatory elements, ...)_



