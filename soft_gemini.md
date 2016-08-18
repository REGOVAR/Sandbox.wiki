Resume :
===
_Framework for human genome annotations. Variants are automatically annotated by using several source such as ENCODE tracks, UCSC tracks, OMIM, dbSNP, KEGG, and HPRD. All of this information is stored in portable SQLite database that allows one to explore and interpret both coding and non-coding variation using “off-the-shelf” tools or an enhanced SQL engine._
* [Website](https://gemini.readthedocs.io/en/latest/)
* INPUTS : VCF, PED
* OUTPUTS : SQLite database
* OS : Linux
* Techno : Python, SQLite

<table><tr><td valign="top">
<b>Pros:</b>
<ul>

  <li>cohortes studies</li>
  <li>custom / adhoc queries</li>
  <li>speed - <i>database for queries, able to use multiple CPUs for import</i></li>
</ul>
</td><td valign="top">
<b>Cons :</b>
<ul>
  <li>not user friendly - <i>cmd line and need competences with SQL database (at least), and python</i></li>
  <li>precalculated annotation - <i>not possible to add custom annotation</i></li>
</ul>
</td></tr></table>



Screenshots
===
