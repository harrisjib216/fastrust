# xgrep (xgrep-cli, indexed search of gzipped logs, against zgrep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Bloom-filter index plus a decompressed cache for gzipped logs: hundreds of times faster than zgrep on repeat queries, but only 1.4-2x faster than ripgrep -z on rare needles.

| | |
|---|---|
| **Beats** | zgrep run sequentially over each .gz file, with ripgrep -z as the secondary baseline |
| **Claimed result** | Cached repeated queries vs zgrep: HDFS 7.5GB block ID 30ms vs 27s (913x), INFO 23ms vs 28s (1,217x); BGL 655x; Spark 220x. First query (no cache) 2.4s, 18x faster than zgrep; index build ~2 min. Versus ripgrep -z on a 56MB corpus: rare needle 158ms vs 320ms (2.0x); selective 436ms vs 347ms (rg 1.25x); common 4,989ms vs 600ms (rg 8.3x) |
| **Workload** | Counting lines matching a fixed string across chunked, gzip-compressed LogHub logs (HDFS 743 MB gz / 7.5 GB raw, BGL, Spark) and a 56 MB synthetic NDJSON.gz corpus |
| **Metric** | wall time per query (best of 3 for xgrep) |
| **Hardware** | Unstated Windows 11 workstation |
| **OS** | Windows 11 |
| **Last commit** | 2026-05-07 |
| **Platforms** | Windows, Linux and macOS (cargo) |
| **Install** | cargo install xgrep-cli; run xgrep --build-index on the archive first |
| **Links** | [repository](https://github.com/HighpassStudio/xgrep) · [benchmark](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/ARCHITECTURE.md) |

## Verdict

The 100-1,200x headline compares xgrep's repeated, cached queries (after a ~2-minute index build that also stores the logs decompressed on disk, about 5x their compressed size) with a sequential zgrep loop that decompresses everything on every query. Against the modern baseline the README itself reports, ripgrep -z, xgrep is 2.0x faster for a one-hit needle, 1.4x for a JSON field lookup, and slower on everything else: 1.25x slower at ~3% selectivity and 8.3x slower on a common term. The first, uncached query is 18x faster than zgrep, largely from parallel decompression.

**Why tier C:** First-party; the datasets (LogHub) and procedure are documented and bench scripts are in the repository, but the hardware is only 'a single Windows 11 workstation', with no CPU, disk or tool versions.

## Use it when

- Incident forensics: many rare-needle queries (request IDs, trace IDs) against the same large gzipped archive

## Skip it when

- One-off searches or common terms, where ripgrep -z is faster and needs no index
- Disk is tight: the cache holds the decompressed logs

## How it is fast

A one-time pass decompresses the archives into a cache file and builds per-block bloom filters; later queries mmap the cache and scan only blocks whose filters may contain the term, so selective queries touch under 1% of the data.

## What it costs

- On-disk cache about 5x the compressed size

## Problems with the evidence

- Headline compares cached queries with a sequential zgrep loop
- Index build (~2 min) and the decompressed cache are excluded from per-query times
- No hardware details

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Search compressed logs **100x-1,200x faster** than zgrep.
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> | HDFS | 7.5GB | Block ID | 30ms | 27s | **913x** | | HDFS | 7.5GB | `INFO` | 23ms | 28s | **1,217x** | | BGL | 5.0GB | Node ID | 26ms | 17s | **655x** | | Spark | 2.8GB | `ERROR` | 2.7s | 10m | **220x** |
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> | `xgrep --build-index` | ~2 min | One-time cost | | First query (no cache) | 2.4s | Parallel decompress + scan. 18x faster than zgrep. |
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> | Rare needle (1 hit) | 158ms | 320ms | **xgrep 2.0x** | | `-j` rare field=value (1 hit) | 228ms | 314ms | **xgrep-j 1.4x** | | Selective (~3% of lines) | 436ms | 347ms | rg 1.25x | | Common (~70% of lines) | 4,989ms | 600ms | rg 8.3x |
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> Honest head-to-head on a 56MB / 10-shard synthetic NDJSON.gz corpus (~2.5M lines, ~250MB decompressed)
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> - Cache stores decompressed data (~5x compressed size on disk)
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/README.md)

> 3. Run zgrep baseline (sequential loop): `for f in <dir>/*.gz; do zgrep -c -F '<term>' "$f"; done`
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/ARCHITECTURE.md)

> 2. Run xgrep cached query (best of 3 runs)
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/ARCHITECTURE.md)

> Benchmarks were run on a single Windows 11 workstation.
>
> — [github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e57…](https://github.com/HighpassStudio/xgrep/blob/e8bd9ea0cfdfd4f6467d48a4598e572ed1ade126/ARCHITECTURE.md)

</details>
