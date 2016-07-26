We did some benchmarks to choose the best technologies that fit to our needs

Benchs resume
--
__ VCF file Parser __
| Name      |    Techno    |    Speed  | Friendly |
| --------- |: -----------:| ----------|----------|
| pyVCF     |    python    |    **     | ***      |
| pySAM     |    python    |    ***    | ***      |
| vcflib    |     C++      |    *      | **       |


__ Database __
|  Techno        |  Strategy  | Conclusion   |
| ---------------|------------| -------------|
| PostgreSQL 9.5 | Link (SQL) | __to be decide__ |
| MongoDB        | NoSql      | __to be decide__ |

__ ORM / DAL __
|  Techno                     |  Speed     | Friendly | Conclusion |
| ----------------------------|------------| ---------|------------|
| SQLAlchemy (Postgres/Python)| (ORM) **   | *        | __to be decide__ |
| SQLAlchemy (Postgres/Python)| (raw) ***  | ***      | __to be decide__ |
| Mongoengine (MongoDB/Python)| (ORM) **   | ***      | __to be decide__ |
| pgxx (Postgres/C++)         | (raw) ***  | ***      | __to be decide__ |


Benchs statistics
--

