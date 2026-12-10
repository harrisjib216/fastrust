# Readyset (SQL query cache for Postgres and MySQL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `BUSL-1.1` · 🟢 active

> Rust caching proxy for Postgres and MySQL that keeps query results fresh from replication; 2x Postgres on all-hit key lookups, 6x-26x on heavy GitLab queries.

| | |
|---|---|
| **Beats** | PostgreSQL 16 (also behind pgbouncer) and Percona MySQL 8.4 answering the same sysbench primary-key lookups directly on the same server; Azure Database for PostgreSQL 18.3 answering GitLab's queries directly |
| **Claimed result** | Homepage: "outruns MySQL by 3x and Postgres by 2x on the same hardware, with p95 latency under 2.3 ms". Throughput run (stable-260827, AMD EPYC 9454, 100% cache hits): Readyset 4,379,212 q/s at 6,720 connections vs PostgreSQL 16 2,181,981 q/s, PostgreSQL + pgbouncer 1,797,759 q/s and Percona MySQL 8.4 1,573,565 q/s; CPU per query 21.7 µs vs 42.9 and 60.1 µs. Readyset is 2.0x Postgres and 2.8x MySQL at their peaks (derived from page data). GitLab on Azure Postgres 18.3, shallow (TTL) caches: orderby_issues 85.16 ms to 3.24 ms (26.3x), issue_count_open 2.41 ms to 0.42 ms (5.7x), but "the median speedup is roughly 1x" over all 92 cache-eligible queries. Blog: "100x faster queries" (no measurement given). |
| **Workload** | Throughput: sysbench 1.0.20 primary-key lookups through server-side prepared statements over the MySQL binary protocol, every query a cache hit, ten concurrency levels from 140 to 8,960 connections for two minutes each, the same sysbench run pointed at Readyset or at the database. GitLab: GitLab CE 18.11.2 against Azure Postgres with six hand-picked staleness-tolerant queries cached, each query run 100 times after warm-up through Postgres directly and through a Readyset cache. |
| **Metric** | queries per second and p95 latency (throughput run); median per-query latency (GitLab test) |
| **Hardware** | Throughput run: AMD EPYC 9454 (48 cores, 96 threads), 251 GiB RAM, 10 GbE, 35 eight-vCPU load generators. GitLab test: Azure D8ds_v5 Postgres (8 vCores, 32 GiB) and a D2s v3 Readyset VM (2 vCPU, 8 GiB) |
| **OS** | Linux 6.8 (throughput run); Ubuntu 24.04 (GitLab test) |
| **Toolchain** | Readyset stable-260827 (throughput run) and latest-nightly Docker image (GitLab test); PostgreSQL 16, Percona MySQL 8.4, Azure PostgreSQL 18.3 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux binaries and Docker images; speaks the PostgreSQL and MySQL wire protocols and sits between the application and the database |
| **Install** | bash -c "$(curl -sSL https://launch.readyset.io)", the Docker image, or Readyset Cloud; then point the application at Readyset and run CREATE CACHE FROM <query> |
| **Links** | [repository](https://github.com/readysettech/readyset) · [documentation](https://readyset.io/docs) · [benchmark](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node) |

## Verdict

The homepage's "outruns MySQL by 3x and Postgres by 2x" matches Readyset's own September 2026 run, 4.38M against 2.18M and 1.57M queries per second, but only for primary-key lookups that are all cache hits, pushed to saturation from 35 load generators. Its GitLab field test on Azure is the more useful picture: the heaviest cached queries were 5.7x to 26.3x faster at the median, while across all 92 cache-eligible queries the median speedup was about 1x because Postgres already answers primary-key lookups in under a millisecond. The "100x faster queries" line on its blog has no measurement behind it.

**Why tier C:** First-party. Both posts state hardware, versions and method (the GitLab test's scripts are in a public demo repository and the throughput run has a methodology PDF). The one independent comparison found, Percona's 2025 sysbench test on small cloud instances, measures a mixed OLTP workload rather than the all-hit lookups behind the 2x claim.

## Use it when

- A few expensive, repeated reads (counts, ORDER BY ... LIMIT, aggregation rollups) dominate database CPU and can tolerate eventual consistency
- You would otherwise add read replicas or a larger instance only to absorb repeated reads, and want no application changes beyond a connection string

## Skip it when

- Most queries are primary-key lookups the database already answers in about a millisecond: in the GitLab test these came out even, and Postgres won on raw QPS
- A read must see the user's own write immediately and you cannot route it around the cache
- Your queries rarely repeat with the same parameters, or use shapes such as UNION or recursive CTEs that push-based caches do not support

## How it is fast

A cached query is a materialized result kept in a lock-free reader map (left-right): a cache hit is one hash lookup and a protocol write, skipping the database's planner, executor, transaction handling and concurrency control. Results stay fresh by applying the database's binlog or WAL through an incremental dataflow graph (derived from MIT's Noria), or, for shallow caches, by refreshing on a TTL. The September 2026 release reached 4.38M QPS mainly by spreading connections over several Tokio runtimes instead of one shared I/O driver, and by replacing SipHash with ahash on hot maps.

## What it costs

- Cached reads are eventually consistent; read-your-own-writes needs per-query configuration
- Readyset holds cached results in memory, and a deep cache needs a replication slot or binlog access, with a full snapshot again after a Postgres failover
- Business Source License: free production use is limited (2 GB of RAM across instances) until each release converts to Apache-2.0 after four years

## Problems with the evidence

- The 2x/3x figures are a ceiling for one path, all cache hits on in-memory primary-key lookups, as the post itself says; misses, writes and replication were not measured
- Postgres and MySQL peaked at 1,120 connections in that run; at that concurrency Readyset served 3,189,412 q/s, about 1.5x Postgres's peak (derived from page data)
- The GitLab test used shallow (TTL-based, 10 s by default) caches on six hand-picked queries; deep caches fed by the replication stream were not tested there
- Both posts are first-party; the "100x faster" claim on Readyset's blog cites no benchmark
- Independently, Fernando Laudares Camargos of Percona (a database consultancy that does not sell a query cache) tested Readyset in front of PostgreSQL in July 2025 on 4-vCPU, 4 GB cloud instances with sysbench, caching only the primary-key SELECTs: Readyset averaged 1,425.70 QPS read-only and 1,358.73 read-write against 971.68 and 1,074.33 on the primary alone (about 1.47x and 1.26x, derived from page data), but ProxySQL routing the same queries to a standby replica did better (1,565.14 and 1,913.08) and HAProxy load balancing reached 2,139.74.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> Readyset now outruns MySQL by 3x and Postgres by 2x on the same hardware, with p95 latency under 2.3 ms.
>
> — [readyset.io/](https://readyset.io/)

> Readyset 4,379,212 q/s 6,720 conns 99.1% 21.7 µs PostgreSQL 16 2,181,981 q/s 1,120 conns 97.6% 42.9 µs PostgreSQL + pgbouncer 1,797,759 q/s 5,460 conns 98.9% 52.8 µs Percona MySQL 8.4 1,573,565 q/s 1,120 conns 98.5% 60.1 µs
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> roughly twice the peak we measured with PostgreSQL, and almost three times what we measured with MySQL on the same server.
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> These improvements are available now in stable-260827
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> One Readyset node running on an AMD EPYC 9454 with 48 cores / 96 threads, 251 GiB of RAM, a Broadcom 10 GbE NIC, and Linux 6.8. Load came from 35 separate machines running sysbench 1.0.20, each with 8 vCPUs, issuing primary-key lookups through server-side prepared statements over the MySQL binary protocol.
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> The workload is primary-key lookups with a 100% cache-hit ratio and everything needed to answer them already in memory.
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> Read these numbers as the ceiling for that path, not as what Readyset will do on every workload.
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> 1,120 636,771 3,189,412 5.0x 2.81 ms 0.49 ms
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> Both databases peaked at 1,120 connections, and adding concurrency past that reduced throughput.
>
> — [readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-an…](https://readyset.io/case-studies/how-we-reached-43-million-qps-for-mysql-and-postgresql-workloads-on-a-single-readyset-node)

> orderby_issues 85.16 ms 12 3.24 ms 308 26.3x
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> issue_count_open 2.41 ms 407 0.42 ms 2,347 5.7x
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> If you replay every cache-eligible query (92 of them, after excluding the read-your-own-writes set), the median speedup is roughly 1x.
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> The database wins on raw QPS for those because there is no protocol round trip beyond the index lookup.
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> Readyset shallow caching serves cached results for a bounded TTL window (10 seconds by default), refreshed asynchronously.
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> General Purpose D8ds_v5 (8 vCore, 32 GiB), 128 GiB Premium SSD P10, PostgreSQL 18.3
>
> — [readyset.io/blog/readyset-azure-postgres-gitlab-field-test](https://readyset.io/blog/readyset-azure-postgres-gitlab-field-test)

> its heaviest queries ran 5.7x to 26.3x faster at the median, while per-query latency on primary-key lookups came out roughly even.
>
> — [readyset.io/blog/readyset-vs-read-replicas-which-should-you-use-to-…](https://readyset.io/blog/readyset-vs-read-replicas-which-should-you-use-to-scale-reads)

> 100x Faster Queries - Transform slow queries into near-instant results by caching query responses at the SQL level.
>
> — [readyset.io/blog/readyset-scale-postgresql-and-mysql-performance-by…](https://readyset.io/blog/readyset-scale-postgresql-and-mysql-performance-by-100x-without-code-changes)

> Change License:       Apache License, Version 2.0
>
> — [github.com/readysettech/readyset/blob/75aee99fba429e03ded9d26aecdf6…](https://github.com/readysettech/readyset/blob/75aee99fba429e03ded9d26aecdf66141fef1777/LICENSE)

> The test environment is composed of small cloud instances, as indicated in the table below:
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

> Primary 10.128.0.84 4 4 PostgreSQL
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

> ReadySet 10.128.0.113 4 4 ReadySet
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

> I have limited the target SELECTs to the simplest ones from the Sysbench OLTP workload, which happen to also be the most frequently executed queries
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

> haproxy-ro 2139.74 proxysql-rw 1913.08 proxysql-ro 1565.14 readyset-ro 1425.70 readyset-rw 1358.73 primary-rw 1074.33 primary-ro 971.68
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

> ProxySQL is performing better than Readyset, but more so for the read-write traffic than for the read-only traffic, where the differences are much smaller.
>
> — [percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-…](https://www.percona.com/blog/testing-readyset-as-a-query-cacher-for-postgresql-plus-proxysql-and-haproxy-part-2-test-results/)

</details>
