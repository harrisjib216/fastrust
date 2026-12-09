# fastdedup (exact and MinHash dataset deduplication CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Single-machine Rust deduplicator for LLM training data: 2.7x faster than a DuckDB query for exact dedup of FineWeb-10BT, against a baseline query that isn't the fast way to do it in DuckDB.

| | |
|---|---|
| **Beats** | DuckDB with a SHA-256 window-function query for exact dedup; Hugging Face datatrove (the FineWeb pipeline) run with one task for fuzzy dedup |
| **Claimed result** | Exact dedup, FineWeb sample-10BT: fastdedup 2m 55s on 1 core vs DuckDB + SHA-256 7m 55s on 4+ cores, peak RAM 688 MB vs 21.9 GB, both removing 51,392 duplicates ("2.7× faster, 32× less RAM"). Fuzzy dedup: fastdedup 36m 44s (23 GB peak) vs datatrove 3h 50m+ incomplete (1.1 GB). |
| **Workload** | Deduplicate the text field of FineWeb sample-10BT merged into one 29 GB Parquet file (14,868,862 records): exact duplicates, then near-duplicates with character 3-gram MinHash (128 hashes, 16 bands of 8 rows). |
| **Metric** | wall-clock time; peak RSS |
| **Hardware** | Hetzner CCX43: 16 dedicated AMD EPYC Milan vCPUs, 64 GB RAM |
| **OS** | Ubuntu 24.04 |
| **Measured** | 2026-02-20 |
| **Last commit** | 2026-02-24 |
| **Platforms** | Linux (single machine); reads and writes JSONL, gzipped JSONL and Parquet |
| **Install** | git clone https://github.com/wapplewhite4/data-dedup && cargo install --path crates/cli (the crates.io crate named fastdedup is an unrelated project) |
| **Links** | [repository](https://github.com/wapplewhite4/data-dedup) · [documentation](https://wapplewhite4.github.io/fastdedup/) · [benchmark](https://wapplewhite4.github.io/fastdedup/) |

## Verdict

On FineWeb sample-10BT (14.8 million records, 29 GB) exact dedup took 2m 55s on one core against 7m 55s for DuckDB, finding the same 51,392 duplicates. But the DuckDB baseline in the repository is a row_number() window over sha256 of every row rather than a hash aggregate, and its only committed log shows it running out of memory, so the 7m 55s run isn't reproducible from the repo. The fuzzy comparison has no baseline time at all: datatrove was stopped after 3h 50m running single-task, which the post itself says is not datatrove's intended use.

**Why tier C:** First-party with the machine and dataset named and baseline scripts committed, but the committed DuckDB log is an out-of-memory failure rather than the reported run, and there is no rustc version.

## Use it when

- You deduplicate tens of millions of text records on one machine and want a streaming, low-memory exact pass
- You want MinHash near-duplicate removal without setting up datatrove's distributed pipeline

## Skip it when

- You already have DuckDB or Polars and can write the dedup as a hash aggregate (SELECT DISTINCT ON or GROUP BY on a hash) rather than a window function
- You need cryptographic-strength exact matching: it keeps only 64-bit AHash values, where the baseline compared SHA-256 digests
- RAM is limited and you do fuzzy dedup: it held 23 GB against datatrove's 1.1 GB

## How it is fast

Exact dedup streams the Parquet file once, hashes each text with AHash into a 64-bit value, and checks a Bloom filter before an in-memory hash set of seen hashes, so memory holds 8 bytes per unique record rather than rows. Fuzzy dedup computes character-3-gram MinHash signatures in parallel and keeps the LSH index in memory instead of spilling stages to disk as datatrove does.

## What it costs

- Exact dedup trusts 64-bit hashes: a collision silently drops a unique record
- Fuzzy dedup holds the whole LSH index in memory

## Problems with the evidence

- The DuckDB baseline uses row_number() OVER (PARTITION BY sha256(text)) and keeps every column, an expensive formulation; its committed log ends in an out-of-memory error after 1:15, while the committed fastdedup log shows 3:02.88 rather than the reported 2m 55s
- datatrove did not finish and ran with tasks=1, outside its intended distributed setup, so the fuzzy comparison has no ratio
- The blog's install command, cargo install fastdedup, fetches a different crate of the same name

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> Tested on [FineWeb sample-10BT](https://huggingface.co/datasets/HuggingFaceFW/fineweb)
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | Wall clock | **2m 55s** | 7m 55s |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | Peak RAM | **688 MB** | 21.9 GB |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | CPU cores used | 1 | 4+ |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | Duplicates found | 51,392 | 51,392 ✓ |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> 2.7× faster, 32× less RAM, on a single core.
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | Wall clock | **36m 44s** | 3h 50m+ (incomplete) |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> | Peak RAM | 23 GB | 1.1 GB |
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> — 14.8 million records, 29 GB on disk — on a Hetzner CCX43 (16 vCPU AMD EPYC Milan, 64 GB RAM).
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/README.md)

> Hardware: Hetzner CCX43 — 16 dedicated AMD EPYC Milan vCPUs, 64GB RAM, Ubuntu 24.04.
>
> — [wapplewhite4.github.io/fastdedup/](https://wapplewhite4.github.io/fastdedup/)

> 14,868,862 records
>
> — [wapplewhite4.github.io/fastdedup/](https://wapplewhite4.github.io/fastdedup/)

> fastdedup uses character 3-grams + 128 MinHash signatures with 16 bands of 8 rows
>
> — [wapplewhite4.github.io/fastdedup/](https://wapplewhite4.github.io/fastdedup/)

> Running it with tasks=1 on a single machine is not its intended use case
>
> — [wapplewhite4.github.io/fastdedup/](https://wapplewhite4.github.io/fastdedup/)

> cargo install fastdedup
>
> — [wapplewhite4.github.io/fastdedup/](https://wapplewhite4.github.io/fastdedup/)

> PARTITION BY sha256({field}::VARCHAR)
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/benchmarks/benchmark-output/results_exact/python_exact_baseline.py)

> _duckdb.OutOfMemoryException: Out of Memory Error: failed to pin block of size 256.0 KiB (49.0 GiB/49.0 GiB used)
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/benchmarks/benchmark-output/results_exact/python_exact.time.txt)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 1:15.43
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/benchmarks/benchmark-output/results_exact/python_exact.time.txt)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 3:02.88
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/benchmarks/benchmark-output/results_exact/rust_exact.time.txt)

> Date: 2026-02-20T00:01:20Z
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/benchmarks/benchmark-output/results_exact/system_info.txt)

> seen_hashes: AHashSet<u64>,
>
> — [github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a…](https://github.com/wapplewhite4/data-dedup/blob/d2c461402e1269fe4ccb8a1892a1f70819b824e0/crates/core/src/exact_dedup.rs)

> https://github.com/RaphaelRibes/FastDedup
>
> — [crates.io/api/v1/crates/fastdedup](https://crates.io/api/v1/crates/fastdedup)

</details>
