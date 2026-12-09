# Apache SedonaDB (single-node spatial query engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (on Apache Arrow and DataFusion), with Python and R bindings` · `Apache-2.0` · 🟢 active

> A DataFusion-based single-node engine with geospatial types built in; on SpatialBench it finishes spatial and KNN joins DuckDB 1.4 can't, ties on simple filters, loses on spatial aggregation.

| | |
|---|---|
| **Beats** | DuckDB 1.4.0 with its spatial extension (GeoPandas 1.1.1 with Shapely 2.1.1 also in the table) |
| **Claimed result** | SpatialBench v0.1, seconds, SedonaDB 0.1.0 vs DuckDB 1.4.0 (GeoPandas 1.1.1). SF1: q1 0.66 vs 0.96 (12.78); q5 5.10 vs 1.80 (47.08); q9 0.23 vs 50.15 (0.28); q10 18.79 vs 207.84 (46.13); q11 32.98 vs TIMEOUT (51.01); q12 14.55 vs ERROR (TIMEOUT). SF10: q2 8.89 vs 8.26; q5 50.81 vs 14.40; q9 0.38 vs 942.98 (0.49); q10 42.02 vs ERROR; q11 97.52 vs ERROR; q12 145.66 vs ERROR; GeoPandas errors or times out on every SF10 query except q9 |
| **Workload** | SpatialBench queries 1-12 (spatial filters, area and distance computations, intersection/IoU, spatial joins with aggregation, KNN joins) over generated trip, building, zone and customer tables at scale factors 1 and 10, read as GeoParquet (WKB) directly from S3; each query ends in COUNT, with a 1200 s timeout. |
| **Metric** | time |
| **Hardware** | AWS EC2 m7i.2xlarge (8 vCPUs, 32 GB RAM) |
| **Toolchain** | SedonaDB 0.1.0, DuckDB 1.4.0 (enable_external_file_cache = false), GeoPandas 1.1.1, Shapely 2.1.1, NumPy 2.3.3, all default settings otherwise |
| **Measured** | 2025-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows through the Python package; Rust crates in the repository |
| **Install** | pip install "apache-sedona[db]" (Python), or build the Rust workspace from the repository |
| **Links** | [repository](https://github.com/apache/sedona-db) · [documentation](https://sedona.apache.org/sedonadb/) · [benchmark](https://sedona.apache.org/spatialbench/single-node-benchmarks/) |

## Verdict

On SpatialBench SedonaDB 0.1.0 wins the hard cases outright, the spatial joins and KNN joins (q10-q12) where DuckDB 1.4.0 takes 11x longer, times out or errors, and the intersection query q9 (0.23 vs 50.15 s at SF1); but on the six filter and basic queries the two are within about 1.5x of each other, and DuckDB is 2.8-3.5x faster on spatial aggregation (q5) (derived from page data). The benchmark comes from the Sedona project itself and compares the first SedonaDB release; both engines have moved on since.

**Why tier A:** The SpatialBench code and data generator are public, the instance type and every software version are stated, and runtimes include data loading from S3; it is first-party (Apache Sedona), but reproducible.

## Use it when

- Spatial joins and nearest-neighbour joins between large tables on one machine
- You want SQL or a DataFrame API over GeoParquet without running Spark or PostGIS

## Skip it when

- Spatial aggregation (q5-style GROUP BY over geometry), where DuckDB 1.4 was about 3x faster
- Simple spatial filters, where DuckDB is as fast and already in your stack
- You need formats SedonaDB doesn't read natively yet, such as FlatGeobuf or GeoPackage

## How it is fast

Geometry is a first-class Arrow type with spatial statistics, so the optimizer can pick a spatial join algorithm per partition (an 'adaptive spatial join'), build spatial indexes for joins and KNN, and spill large joins to disk. Execution is vectorized and multi-threaded through DataFusion, where GeoPandas runs single-threaded with no optimizer.

## What it costs

- Younger engine with narrower function and format coverage than PostGIS or DuckDB spatial
- Single-node only; distributed workloads go to SedonaSpark or SedonaFlink

## Problems with the evidence

- Benchmark designed and run by the Apache Sedona/SedonaDB team
- Compares SedonaDB's first release (0.1.0) with DuckDB 1.4.0; SedonaDB is now 0.6.0 and DuckDB has had several releases, and the table has not been rerun
- The GeoPandas implementation is a straightforward single-threaded port, as the page itself says
- Runtimes include reading Parquet from S3, so network variance is part of each number

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> This benchmark was run on an AWS EC2 m7i.2xlarge instance, which has 8 CPUs and 32 GB of RAM.
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> GeoPandas: 1.1.1 Shapely: 2.1.1 NumPy: 2.3.3 DuckDB: 1.4.0 SedonaDB: 0.1.0
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> For DuckDB, we explicitly set enable_external_file_cache to false to focus on the cold start queries runtime, consistent with the other engines.
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> A query timeout of 1200 seconds was applied.
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q1 0.66 0.96 12.78
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q5 5.10 1.80 47.08
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q9 0.23 50.15 0.28 q10 18.79 207.84 46.13 q11 32.98 TIMEOUT 51.01 q12 14.55 ERROR TIMEOUT
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q2 8.89 8.26 ERROR
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q5 50.81 14.40 ERROR
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> q9 0.38 942.98 0.49 q10 42.02 ERROR ERROR q11 97.52 ERROR ERROR q12 145.66 ERROR TIMEOUT
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> However, SedonaDB faces challenges with spatial aggregation (Q5), where DuckDB performs significantly better.
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> For this benchmark, we did a straightforward Python implementation that mirrors the SQL queries run on other engines.
>
> — [sedona.apache.org/spatialbench/single-node-benchmarks/](https://sedona.apache.org/spatialbench/single-node-benchmarks/)

> This is a performance benchmark comparing SedonaDB 0.1.0, DuckDB 1.4.0, and GeoPandas 1.1.1 using SpatialBench Queries 1-12 at Scale Factors 1 and 10.
>
> — [github.com/apache/sedona-db/blob/4711e4f60722a5c2446b830d3b9cf4f957…](https://github.com/apache/sedona-db/blob/4711e4f60722a5c2446b830d3b9cf4f9576b14b2/README.md)

</details>
