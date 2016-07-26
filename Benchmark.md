We did some benchmarks to choose the best technologies that fit to our needs


Benchs resume
--
_VCF file Parser_

| Name      | Techno       | Speed     | Friendly | Conclusion |
| --------- | :----------: | --------- | -------- | :--------: |
| pyVCF     |    python    |    **     | ***      |            |
| pySAM     |    python    |    ***    | ***      | use it     |
| vcflib    |     C++      |    *      | **       |            |



_Database_

|  Techno        |  Strategy  | Conclusion   |
| -------------- | ---------- | ------------ |
| PostgreSQL 9.5 | Link (SQL) | __to be decide__ |
| MongoDB        | NoSql      | __to be decide__ |



_ORM / DAL_

|  Techno                     |  Speed     | Friendly | Conclusion |
| --------------------------- | ---------- | -------- | ---------- |
| SQLAlchemy (Postgres/Python) (ORM)| **   | *        | __to be decide__ |
| SQLAlchemy (Postgres/Python) (raw)| ***  | ***      | __to be decide__ |
| Mongoengine (MongoDB/Python)(ORM) | **   | ***      | __to be decide__ |
| pgxx (Postgres/C++) (raw)         | ***  | ***      | __to be decide__ |


Benchs statistics
--

_Config n°1 (poc_006.py)_
* Model : Sample & Variant
* SQLAlchemy using raw sql query
* Parsing with PySam on main thread
* SQL query exec asynch on multithread

| vcf file              |  Duration (s) |  DB size (MB) | DB entries      | Req 1 (s) | Req 2 (s) | Req 3 (s) | Req 4 (s) | Req 5 (s) |
| --------------------- | ------------: | ------------: | --------------: | --------: | --------: | --------: | --------: | --------: |
| WG1.vcf.gz   | 747           | 2 735         | 20 676 686      | 210.161   | 5.043  | 0.265 | 21.468 | 6.029 |
| WG2.vcf.gz   | 773           | 5 665         | 42 710 407      | 498.088   | 10.616 | 0.389 | 41.008 | 12.366 |
| WG3.vcf.gz   | 748           | 8 542         | 63 368 679      | 806.312   | 15.528 | 0.577 | 373.498 | 18.396 |
| WG4.vcf.gz   | 744           | 11 256        | 83 871 824      | 1 133.354 | 20.284 | 0.723 | 511.548 | 24.178 |
| WG5.vcf.gz   | 782           | 14 024        | 104 450 307     | 1 494.771 | 25.669 | 2.268 | 641.11 | 30.162 |
