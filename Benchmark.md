Benchs goals
--
We did some benchmarks to choose the best technologies that fit to our needs :
* strategy for the database storage : SQL vs No-SQL
* database technology : PostgreSQL, MongoDB, SQLLite, ...
* database connector : SQLAlchemy, Mongoengine, pgxx, ...
* data model for the database
* vcf file parser : pySAM, pyVCF, vcflib, ...



Benchs conclusion
--

* **strategy for the database storage :** To be decide
* **database technology :** To be decide
* **database connector :** To be decide
* **data model for the database:** To be decide
* **vcf file parser :** pySAM is the faster parser we tried. It also very simple to use and use python.


Doing these benchs helped us to choose the best technologies that fit to our needs but also highlight that our code that wraps the parsing of the vcf file done by pySAM is also strategic. In python, some operation are most costly than others. And as we are manipulating heavy file (some VCF files will be very heavy (> 1Go)), it's important to keep these optimisations in mind
* [Python Speed](https://wiki.python.org/moin/PythonSpeed)
* [Python Performance Tips](https://wiki.python.org/moin/PythonSpeed/PerformanceTips)


***

_VCF file Parser_

| Name      | Techno       | Speed               | Friendly           |
| --------- | :----------: | ------------------- | ------------------ |
| pyVCF     | python       | :star::star:        | :star::star::star: |
| pySAM     | python       | :star::star::star:  | :star::star::star: |
| vcflib    | C++          | :star:              | :star::star:       |



_Database_

|  Techno        |  Strategy  |
| -------------- | ---------- |
| PostgreSQL 9.5 | Link (SQL) and/or NoSql (JSON and ARRAY fields) |
| MongoDB        | NoSql      |



_ORM / DAL_

|  Techno                     |  Speed     | Friendly |
| --------------------------- | ---------- | -------- |
| SQLAlchemy (Postgres/Python) (ORM)| :star::star:        | :star:                  |
| SQLAlchemy (Postgres/Python) (raw)| :star::star::star:  | :star::star::star:      |
| Mongoengine (MongoDB/Python)(ORM) | :star::star:        | :star::star::star:      |
| pgxx (Postgres/C++) (raw)         | :star::star::star:  | :star::star::star:      |

***
Benchs statistics
--

_Config n°1 (poc_006.py)_
* Model : Sample & Variant
* SQLAlchemy using raw sql query
* Parsing with PySam on main thread
* SQL query exec asynch on multithread

| vcf file            |  Duration (s) |  DB size (MB) | DB entries    | Req 1 (s) | Req 2 (s) | Req 3 (s) | Req 4 (s) | Req 5 (s) |
| ------------------- | ------------: | ------------: | ------------: | --------: | --------: | --------: | --------: | --------: |
| WG1.vcf.gz 878.7Mo  | 747           | 2735          | 20676686      | 210       | 5         | 0.265     | 21        | 6         |
| WG2.vcf.gz 936.6Mo  | 773           | 5665          | 42710407      | 498       | 10        | 0.389     | 41        | 12        |
| WG3.vcf.gz 879.7Mo  | 748           | 8542          | 63368679      | 806       | 15        | 0.577     | 373       | 18        |
| WG4.vcf.gz 865.2Mo  | 744           | 11256         | 83871824      | 1133      | 20        | 0.723     | 511       | 24        |
| WG5.vcf.gz 881.2Mo  | 782           | 14024         | 104450307     | 1494      | 25        | 2.268     | 641       | 30        |
