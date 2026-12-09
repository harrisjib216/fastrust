# logq (SQL/PartiQL query engine for log files)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR BSD-3-Clause` · 🟢 active

> Columnar, multi-core SQL (PartiQL) CLI for log files; 2-8x faster than the DuckDB CLI on 100-220 MB files, largely because DuckDB pays about 47 ms of start-up and schema detection per run.

| | |
|---|---|
| **Beats** | DuckDB 2.0.1 CLI querying the same JSONL/CSV files with read_ndjson_auto (default threads) |
| **Claimed result** | README, 1,200,000 log rows on an Apple M4 Pro 12-core: JSONL WHERE + GROUP BY + Top-10 logq 31.0 ms (178.1 ms on one thread) vs DuckDB 2.0.1 83.5 ms, '2.69× faster'; SELECT * WHERE status >= 500 52.0 ms vs 397.2 ms, '7.64× faster'; JSONL .gz 114.2 ms vs 429.4 ms, '3.76× faster'. The project's report: at 100 MB '2.1–3.1× faster' on 13 of 15 queries, at 1 GB '1.33–1.76× slower' on the same 13; on 1 GB SELECT * returning all rows logq 1,276 ms vs DuckDB 694 ms |
| **Workload** | Synthetic web-server logs (JSONL, CSV, gzip, zstd) queried end to end from the command line: filters, GROUP BY, top-N, joins and SELECT *, at 100 MB to 1 GB |
| **Metric** | Wall-clock time per CLI invocation (hyperfine median of 5 runs after warmup, warm page cache) |
| **Hardware** | Apple M4 Pro (8 performance + 4 efficiency cores), 24 GB |
| **OS** | macOS 27.0.1 |
| **Toolchain** | rustc 1.97.0, release build |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Prebuilt binaries for macOS (Apple Silicon and Intel), x86-64 musl Linux and x86-64 Windows; elsewhere cargo install (Rust 1.85+) |
| **Install** | cargo install logq |
| **Links** | [repository](https://github.com/MnO2/logq) · [documentation](https://docs.rs/logq) · [benchmark](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/README.md) |

## Verdict

The README's 2.28-7.64x leads over DuckDB are real end-to-end CLI timings on 1,200,000-row (about 100-220 MB) files, but the project's own 15-query study found that most of the lead on files that size is DuckDB's fixed cost: about 18 ms of start-up and about 29 ms of JSON schema detection. With an explicit schema DuckDB took 34.8 ms against logq's 25.6 ms, and on query work alone logq was slower. On the 1 GB file the picture is mixed: in late November logq was 1.33-1.76x slower on 13 aggregation queries; December changes made it 1.5-2x faster on SELECT * queries that return few rows, but it is still slower on ones that return most of the table.

**Why tier A:** Public scripts and data generator with a fixed seed, answers checked against DuckDB, hyperfine medians, with hardware, OS, rustc version and commit stated. All of it is first-party and measured within days of publication.

## Use it when

- You run many ad hoc queries over individual log files of tens to a few hundred MB, where per-invocation start-up dominates
- You need a bounded memory footprint (--max-memory spills) on large group-bys or sorts
- Your logs are in ELB/ALB/S3/CLF formats that DuckDB does not parse natively

## Skip it when

- Files are gigabytes and queries return most of the rows: DuckDB was faster there in the project's own runs
- You already keep DuckDB open in a session or pass an explicit schema, which removes most of its fixed cost
- You need full SQL or a persistent database rather than PartiQL over files

## How it is fast

Vectorized batch execution over typed columns on all cores, native JSON/CSV/ELB scanners that skip schema inference, late materialization for SELECT *, gzip/zstd decoding in-process, and a small binary that starts in about 2 ms. Memory-hungry operators spill LZ4-compressed runs to disk under --max-memory.

## What it costs

- PartiQL dialect, not DuckDB's SQL, and no persistent storage
- Peak RSS can exceed DuckDB's on high-cardinality group-bys (2.9 GiB vs 670 MiB on a unique key at 1 GB in November)

## Problems with the evidence

- All numbers are the author's, on one Apple M4 Pro laptop, measured within days of publication
- The README's JSONL row (219 MiB, 31.0 vs 83.5 ms) differs from the same-day row in docs/benchmarks.md (213.5 MiB, 38.7 vs 81.4 ms, 2.10x)
- DuckDB runs used read_ndjson_auto, so every DuckDB time includes about 29 ms of schema detection
- The 1 GB aggregation comparison (logq 1.33-1.76x slower) predates the December optimizations and was not repeated for those queries
- logq spent 2.2x DuckDB's user CPU on the same rows in the November profile; its wall-clock lead relies on using more cores

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Answer-checked end-to-end CLI benchmarks on 1,200,000 log rows (Apple M4 Pro 12-core, warm filesystem cache, median of 5 runs after warmup; identical answers verified against DuckDB 2.0.1; lower is better):
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/README.md)

> | JSONL plain (219 MiB): `WHERE status >= 400` + `GROUP BY` + Top-10 | 178.1 ms | **31.0 ms** | 83.5 ms | **2.69× faster** |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/README.md)

> | JSONL plain (219 MiB): `SELECT * WHERE status >= 500` (225K NDJSON rows) | 208.4 ms | **52.0 ms** | 397.2 ms | **7.64× faster** |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/README.md)

> | JSONL `.gz` (24.8 MiB): `WHERE status >= 400` + `GROUP BY` + Top-10 | 293.7 ms | **114.2 ms** | 429.4 ms | **3.76× faster** |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/README.md)

> | JSONL plain (213.5 MiB) | 209.2 ms | **38.7 ms** | 5.41× | 81.4 ms | **2.10× faster** |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/benchmarks.md)

> **Summary.** With default threads at 100 MB, logq is 2.1–3.1× faster than DuckDB on 13 of the 15 queries. Most of that lead is DuckDB's fixed cost: about 18 ms of startup and about 29 ms of schema detection per query. At 1 GB, logq is 1.33–1.76× slower on the same 13 queries, 2.9× slower on DISTINCT, and 5.9× slower on a query that groups by a unique key. logq keeps more cores busy than DuckDB, so…
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-11-30-duckdb-comparison.md)

> with an explicit schema takes 34.8 ms against logq's 25.6 ms. Most of logq's lead on small files therefore comes from DuckDB's start-up and detection costs, not from faster scanning. On query work alone, after startup, logq is slower: about 23 ms against about 16 ms.
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-11-30-duckdb-comparison.md)

> | Host | Apple M4 Pro (8 performance + 4 efficiency cores), 24 GB, macOS 27.0.1 |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-11-30-duckdb-comparison.md)

> release build from a clean worktree, rustc 1.97.0
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-11-30-duckdb-comparison.md)

> | `select * from it` (all rows) | 6,013 ms | 1,276 ms | 694 ms |
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-12-05-select-star-late-materialization.md)

> Queries that return few rows are 33–36× faster than before and 1.5–2× faster than DuckDB. Queries that return a large share of the table are 5–13× faster than before and still slower than DuckDB
>
> — [github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/…](https://github.com/MnO2/logq/blob/f367088c24023a93d5d9087e41d46784a6d0873b/docs/performance/2026-12-05-select-star-late-materialization.md)

</details>
