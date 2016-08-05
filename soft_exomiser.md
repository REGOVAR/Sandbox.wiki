Resume :
===
_Software to finds potential disease-causing variants from whole-exome or whole-genome sequencing data. Based on Jannovar and uses UCSC KnownGene._
* [Website](http://www.sanger.ac.uk/science/tools/exomiser)
* INPUTS : VCF
* OUTPUTS : TSV, VCF
* OS : Linux, Windows
* Techno : java, + online demo

<table><tr><td valign="top">
<b>Pros:</b>
<ul>
  <li>GNU AGPL (V3) - <i>ie. free to use, change, and share this software</i></li>
  <li>use of <a href="http://www.human-phenotype-ontology.org/" target="_blank">phenotype onthology (HPO) </a></li>
  <li>a simplified online interface to test the tool <a href="http://www.sanger.ac.uk/resources/software/exomiser/submit/" target="_blank">here</a></li>
  <li>link result with external viewer like <a href="http://genome.ucsc.edu/cgi-bin/hgTracks?db=hg19&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chr3%3A100534855-100712334&hgsid=505861285_a6R6WDBQ55lr2bIVpkaU08J3DDsL" target="_blank">genome.ucsc.edu</a> or <a href="http://www.ensembl.org/Homo_sapiens/Location/View?db=core;r=3:100885707-100886707;source=dbSNP;v=rs199740093;vdb=variation;vf=47867090" target="blank">ensembl</a></li>
</ul>
</td><td valign="top">
<b>Cons :</b>
<ul>
  <li>not user friendly - <i>no GUI, only command line and "bash script" file to work</i></li>
  <li>"one shot" - <i>no interactivity, run the command on the input file and basta</i></li>
  <li>user alone - <i>no simple way to share work with other users, or to reuse filters set in another project</i></li>
  <li>not for MacOS - <i>only available for Windows and Linux</i></li>
</ul>
</td></tr></table>


Screenshots
===

![Exomiser shell](https://raw.githubusercontent.com/REGOVAR/REGOVAR/master/docs/state%20of%20the%20art/tools%20snapshots/exomiser-java-shell.png)

![Exomiser online](https://raw.githubusercontent.com/REGOVAR/REGOVAR/master/docs/state%20of%20the%20art/tools%20snapshots/exomiser-online-result.png)
