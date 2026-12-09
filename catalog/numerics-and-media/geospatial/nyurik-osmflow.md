# osmflow (OpenStreetMap PBF reader, against osmpbf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parallel OpenStreetMap PBF reader that read files from a city extract to the planet 1.4x-1.7x as fast as osmpbf (with zlib-ng) and 4x-7x as fast as osmpbfreader on 16 Graviton4 cores.

| | |
|---|---|
| **Beats** | osmpbf 0.3.8 (with its fastest zlib-ng inflate), the most-used Rust OSM PBF reader, and osmpbfreader 0.19.1 |
| **Claimed result** | AWS m8gd.4xlarge (16 Graviton4 cores), parallel: District of Columbia 0.029 s vs osmpbf 0.049 s; Massachusetts 0.270 s vs 0.401 s; North America (22.5 GB) 17.9 s vs 25.6 s; planet (95.5 GB) 79.5 s vs 116.2 s (osmpbfreader 554.6 s). One thread: 0.252 s vs 0.421 s and 3.63 s vs 5.35 s. That is 1.46x-1.69x in parallel and 1.47x-1.67x on one thread (derived from page data) |
| **Workload** | Reading every node, way, relation, tag and member of Geofabrik extracts (District of Columbia, Massachusetts) and North America and planet cuts from 2026-10-19, from local NVMe with a cold page cache, and summarizing them |
| **Metric** | wall time and MB/s of PBF, one pass per reader |
| **Hardware** | AWS m8gd.4xlarge: 16 Graviton4 cores, 64 GiB, local NVMe (2.5 GB/s) |
| **OS** | Linux |
| **Toolchain** | rustc version and flags not stated; osmflow with zlib-rs, osmpbf 0.3.8 with zlib-ng, osmpbfreader 0.19.1 with miniz_oxide |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any 64-bit Rust target with std |
| **Install** | cargo add osmflow |
| **Links** | [repository](https://github.com/nyurik/osmflow) · [documentation](https://docs.rs/osmflow) · [benchmark](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md) |

## Verdict

On a 16-core Graviton4 machine, osmflow read every object, tag and member of files from 21 MB to the 95.5 GB planet 1.4x-1.7x as fast as osmpbf in parallel (planet 79.5 s vs 116.2 s) and 1.5x-1.7x as fast on one thread, with osmpbf given its fastest inflate backend. Both readers produced the same summaries, which the benchmark checks.

**Why tier C:** First-party; the benchmark packages are in the repository and the machine, data dates and library versions are stated in detail, but each figure is a single pass and no rustc version or build flags are given.

## Use it when

- You process country or planet extracts in Rust and reading the PBF is the bottleneck
- You read only some object types or fields; Select skips the rest

## Skip it when

- You need blocks in file order: par_ordered took 140.6 s on the planet, slower than osmpbf's unordered par_map_reduce at 116.2 s
- You depend on osmpbf's or osmpbfreader's API and data types and the files are small

## How it is fast

Blocks are decoded with a protobuf read projection that declares only the fields osmflow uses, so the rest is skipped unread; objects go straight into columns of IDs, locations and string indexes with the string table validated once; way node references stay packed until iterated; and a pool decompresses and decodes blobs with zlib-rs while one thread reads, with bounded bytes in flight.

## What it costs

- A different, column-oriented API from osmpbf's Element types
- Strict validation of sizes, indexes and UTF-8 rejects malformed files that lenient readers accept

## Problems with the evidence

- Single pass per reader per file (a second pass was within 5% except for osmpbfreader on large files)
- The inflate libraries differ (zlib-rs vs zlib-ng vs miniz_oxide), so part of the gap is decompression
- One Graviton4 machine; x86 was not reported
- The crate is new (first published November 2026, already 0.15)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured on an AWS m8gd.4xlarge (16 Graviton4 cores, 64 GiB of memory) with the PBF files on its local NVMe disk
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

> The inflate library differs: osmflow uses its default zlib-rs, `osmpbf` 0.3.8 its fastest option, zlib-ng, rather than its default `miniz_oxide`, and `osmpbfreader` 0.19.1 the default of `flate2`, `miniz_oxide`, as it has no option of its own.
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

> | File | PBF size | Nodes | Ways | Relations | Way node refs | Tags | |---|---:|---:|---:|---:|---:|---:| | District of Columbia | 21 MB | 1,958,977 | 285,566 | 5,284 | 2,507,044 | 2,165,560 | | Massachusetts | 312 MB | 37,868,785 | 4,163,209 | 38,056 | 44,049,684 | 14,924,497 | | North America | 22.5 GB | 2,631,813,110 | 239,690,445 | 2,596,205 | 3,032,615,039 | 925,100,962 | | Planet | 95.5 GB |…
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

>  | Reader | District of Columbia | Massachusetts | North America | Planet | |---|---:|---:|---:|---:| | osmflow, `par_unordered` | 0.029 s, 726 MB/s | 0.270 s, 1,154 MB/s | 17.9 s, 1,257 MB/s | 79.5 s, 1,201 MB/s | | osmflow, `par_ordered` | 0.044 s, 478 MB/s | 0.475 s, 656 MB/s | 31.5 s, 715 MB/s | 140.6 s, 679 MB/s | | osmpbf, `par_map_reduce` | 0.049 s, 429 MB/s | 0.401 s, 777 MB/s | 25.6 s, 87…
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

> Every time is from one pass of each reader, all on the same host the same day; a second pass of every reader but `osmpbfreader`'s on the large files was within 5%.
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

> * **osmflow reads 1.4 to 1.7 times as fast as `osmpbf` in parallel, and 1.5 to 1.7 times as fast on one thread;** in   parallel it is 4 to 7 times as fast as `osmpbfreader`.
>
> — [github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d859…](https://github.com/nyurik/osmflow/blob/45b4ceeec9c63fdd355cde15b3cfd041d8590f01/crates/osmflow/README.md)

</details>
