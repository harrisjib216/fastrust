# ConnectorX (database-to-dataframe loader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust loader from SQL databases straight into Arrow or pandas; 13x faster than pandas.read_sql with 4 parallel partitions, 2x-5x without them (2021 numbers).

| | |
|---|---|
| **Beats** | pandas.read_sql over a single database connection (pandas of 2021, through SQLAlchemy and the database's Python driver), loading the TPC-H lineitem table at scale factor 10 |
| **Claimed result** | README: on the lineitem table at TPC-H scale factor 10 (8.6GB) from Postgres "with 4 cores parallelism", "ConnectorX uses up to **3x** less memory and **21x** less time (**3x** less memory and **13x** less time compared with Pandas.)". Benchmark page, against pandas: Postgres 13x less time and 3x less memory, MySQL 8x, SQLite 5x, Oracle 3x, MSSQL 14x less time |
| **Workload** | SELECT * FROM lineitem (TPC-H scale factor 10, about 60 million rows) from PostgreSQL, MySQL, SQLite, Oracle and SQL Server into a pandas DataFrame, ConnectorX with partition_on="l_orderkey" and partition_num=4; client and database on separate r5.4xlarge machines (SQLite on the same one). |
| **Metric** | time and peak memory |
| **Hardware** | AWS r5.4xlarge client (16 vCPU, 128 GB); databases on r5.4xlarge, db.m6g.4xlarge RDS or db.r5.4xlarge RDS |
| **Measured** | 2021-11 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS and Windows; Python package (connectorx) and Rust crate; sources PostgreSQL, MySQL/MariaDB, SQLite, SQL Server, Oracle, BigQuery, Trino, ClickHouse and Redshift; destinations pandas, Arrow, Polars and Modin/Dask |
| **Install** | cargo add connectorx --features src_postgres,dst_arrow (0.4.6), or pip install connectorx |
| **Links** | [repository](https://github.com/sfu-db/connector-x) · [documentation](https://docs.rs/connectorx) · [benchmark](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md) |

## Verdict

The README's 13x faster than pandas (21x against the slowest library) compares ConnectorX splitting the query into 4 partitions on 4 connections with pandas' single connection, in 2021. The authors' own VLDB 2022 paper puts the gain without partitioning at 2.3x-5.2x over pandas on TPC-H and finds partitioning slower for small results. The numbers are real but partly parallelism, and they predate pandas' own Arrow-based loaders.

**Why tier B:** The project's own numbers are first-party charts (the text gives rounded multiples, machine and command but no versions); an independent April 2022 run by Architecture & Performance compares ConnectorX with pandas.read_sql on PostgreSQL with versions and the best-of-5 method stated, on a laptop with no CPU named and a 1 million-row table rather than TPC-H.

## Use it when

- You load large query results (millions of rows) from a SQL database into pandas, Polars or Arrow
- The table has a numeric column you can partition on and the database can serve several connections, which is where most of the 13x comes from

## Skip it when

- Queries return few rows or are expensive on the server: the paper found partitioning up to 3.3x slower when the result is small
- You already load through an Arrow-native driver (ADBC, or the database's own Arrow export), which removes the same per-value Python overhead
- You need writes or transactions: ConnectorX only reads

## How it is fast

ConnectorX reads each database's binary or text wire format and writes values directly into preallocated columnar buffers (NumPy or Arrow), instead of building a Python object per value and converting rows to a DataFrame afterwards. It first fetches the schema and row counts so the destination is allocated once, then splits the query by ranges of a partition column and loads each range on its own connection and thread.

## What it costs

- Partitioned loads issue extra MIN/MAX and COUNT queries and read without a single consistent snapshot across partitions
- Read-only, and type support varies by database
- Most return types hold the whole result in memory; only the arrow_stream return type hands back batches as they load

## Problems with the evidence

- The benchmark is from 2021 and states no versions; pandas, its database drivers and ConnectorX have all changed since
- The 13x compares 4 partitions on 4 connections with pandas' single connection; the VLDB 2022 paper (https://www.vldb.org/pvldb/vol15/p2994-wang.pdf) reports 4.2x on PostgreSQL and 2.3x-5.2x across databases without partitioning
- All measurements are images; the README's 'up to 21x' is against whichever of the other libraries (pandas, Modin, Dask, Turbodbc) did worst, while the figure for pandas is 13x
- An independent run by Architecture & Performance (a French data-consulting firm, 20 April 2022; ConnectorX 0.2.5, pandas 1.4.1, PostgreSQL on the same laptop, best of 5) loaded a 1 million-row, 16-column table: pandas.read_sql over SQLAlchemy and psycopg2 took 9.14 s, ConnectorX into pandas 3.95 s on one connection (2.3x) and 1.94 s with 4 partitions (4.7x, derived from page data), in line with the paper's 2.3x-5.2x without partitioning and well below the README's 13x.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> We compared different solutions in Python that provides the `read_sql` function, by loading a 10x TPC-H lineitem table (8.6GB) from Postgres into a DataFrame, with 4 cores parallelism.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/README.md)

> In conclusion, ConnectorX uses up to **3x** less memory and **21x** less time (**3x** less memory and **13x** less time compared with Pandas.).
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/README.md)

> We load the lineitem table of TPC-H @ scale=10 into a r5.4xlarge EC2 machine on AWS for each database, and then run ConnectorX to download data from the database on another r5.4xlarge machine
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> cx.read_sql("connection string", "SELECT * FROM lineitem", partition_on="l_orderkey", partition_num=4)
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> Since Modin and Dask support parallel execution, we use the same number of cores (4) to run them.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> In conclusion, ConnectorX uses **3x** less memory and **13x** less time compared with Pandas.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> In conclusion, ConnectorX uses **3x** less memory and **8x** less time compared with Pandas.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> In conclusion, ConnectorX uses **2x** less memory and **5x** less time compared with Pandas.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> In conclusion, ConnectorX uses **3x** less memory and **3x** less time compared with Pandas.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> In conclusion, ConnectorX uses **3x** less memory and **14x** less time compared with Pandas.
>
> — [github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab5…](https://github.com/sfu-db/connector-x/blob/8479637b4c98bf132a6d57995bf1cab50cf274e1/Benchmark.md)

> Database 20 April 2022 7 min read Article in English Loading data from PostgreSQL to Pandas with ConnectorX
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> The table has a million rows and 16 columns.
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> Database server and client are on the same machine [my laptop].
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> connectorx: 0.2.5 turbodbc : 4.5.3 pyodbc : 4.0.32 pandas : 1.4.1
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> Basically, for each strategy, the loading process is repeated 5 times and only the best elapsed time is kept.
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> sqlalchemy_psycopg2 9.14140 0.00000 9.14140
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> cx_pandas 3.95265 0.00000 3.95265
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

> cx_pandas_4 1.93755 0.00000 1.93755
>
> — [architecture-performance.fr/en/blog/loading-data-from-postgresql-to…](https://architecture-performance.fr/en/blog/loading-data-from-postgresql-to-pandas-with-connectorx)

</details>
