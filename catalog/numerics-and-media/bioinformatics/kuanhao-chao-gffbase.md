# gffbase (DuckDB-backed GTF/GFF3 annotation database with a Rust ingest core; gffutils successor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust ingest producer (PyO3) with DuckDB and Arrow` · `Apache-2.0` · 🟢 active

> A gffutils-compatible annotation database that ingests human GTF/GFF3 files 1.9-3.6x faster via a Rust producer and DuckDB, with batched Arrow output for ML.

| | |
|---|---|
| **Beats** | gffutils 0.14 (Python + SQLite) |
| **Claimed result** | Ingest: GENCODE v49 GTF 3 min 36 s vs 6 min 54 s (1.92×), GFF3 3.03×, RefSeq 3.13×, CHESS 37.0 s vs 2 min 14 s (3.62×), MANE 15.6 s vs 45.1 s (2.89×); thread scaling 1 to 10 threads only 1.05x-1.25x |
| **Workload** | Ingest five human genome annotations (0.5 M to 6.1 M lines, GTF and GFF3) into a queryable database |
| **Metric** | wall time of one ingest run per corpus |
| **Hardware** | AMD EPYC 7702 64-Core Processor, 128 cores, 1 TB RAM (gffbase capped at 8 threads) |
| **OS** | Linux 5.14 (EL9) |
| **Toolchain** | Python 3.11.16; gffbase 0.3.0, duckdb 1.5.5, pyarrow 25.0.1, gffutils 0.14 |
| **Measured** | 2026-09-27 |
| **Last commit** | 2026-09-27 |
| **Platforms** | CPython 3.11+ wheels |
| **Install** | pip install gffbase |
| **Links** | [repository](https://github.com/kuanhao-chao/gffbase) · [documentation](https://pypi.org/project/gffbase/) · [benchmark](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md) |

## Verdict

The README tables are generated from a committed measurement file, and a test fails if they drift. Speedups are published only after both engines' correctness signatures match. Ingest is 1.92× (GENCODE GTF, 3 min 36 s vs 6 min 54 s) to 3.62× (CHESS, 37.0 s vs 2 min 14 s) faster, into a smaller database. gffbase caps DuckDB at 8 threads while gffutils is single-threaded, but the project's own thread sweep shows only 1.05x-1.25x from threading, so the gain is mostly not parallelism. Each figure is one run on a 128-core EPYC. A per-id Python loop of db.children(i) is slower than gffutils, which the README states.

**Why tier A:** Committed raw results JSON and generator, stated CPU (AMD EPYC 7702), OS, Python 3.11.16 and all library versions, commit and run time; first-party.

## Use it when

- You build gffutils databases for large annotations
- You extract features in bulk for ML pipelines

## Skip it when

- Your code loops db.children(i) over your own id list (slower than gffutils; use the batched API)

## How it is fast

A Rust producer parses and deduplicates features and streams batches into DuckDB, building a banded R-tree during ingest instead of row-by-row SQLite inserts from Python.

## What it costs

- DuckDB file instead of SQLite

## Problems with the evidence

- One run per corpus
- Peak RSS includes exhaustive validation and is large on big corpora

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | **GENCODE v49** (basic) | GTF | 6,068,892 | **3 min 36 s** | 6 min 54 s | **1.92×** |
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> | **GENCODE v49** (basic) | GFF3 | 6,066,054 | **3 min 13 s** | 9 min 45 s | **3.03×** |
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> | **RefSeq GRCh38.p14** | GFF3 | 4,932,571 | **2 min 5 s** | 6 min 31 s | **3.13×** |
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> | **CHESS 3.1.3** | GFF3 | 2,761,061 | **37.0 s** | 2 min 14 s | **3.62×** |
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> | **MANE v1.5** (Ensembl) | GFF3 | 524,834 | **15.6 s** | 45.1 s | **2.89×** |
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> **Measured on** AMD EPYC 7702 64-Core Processor · 128 cores · 1007.22 GB RAM
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> **Versions:** Python 3.11.16 · gffbase 0.3.0 · duckdb 1.5.5 · pyarrow 25.0.1 · gffutils 0.14
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

> **Commit:** `b5aacca33cb0` · **Run:** 2026-09-27T15:07:53Z
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/README.md)

>    * - MANE v1.5      - 41.6 s      - 36.0 s      - 1.16x
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/docs/source/content/methodology.rst)

>    * - CHESS 3.1.3      - 99.1 s      - 94.6 s      - 1.05x
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/docs/source/content/methodology.rst)

>    * - RefSeq GRCh38.p14      - 425.4 s      - 340.9 s      - 1.25x
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/docs/source/content/methodology.rst)

> The comparator is single-threaded, so neither engine's figure should be read as a parallel result.
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/docs/source/content/methodology.rst)

> gffbase uses at most **8**
>
> — [github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c3…](https://github.com/kuanhao-chao/gffbase/blob/05d220f348c78091b44f18e375c8c38444dbe5f4/docs/source/content/tuning.rst)

</details>
