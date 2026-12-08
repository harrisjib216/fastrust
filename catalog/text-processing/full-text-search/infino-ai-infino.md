# infino (BM25 search over Parquet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust search library storing BM25 and vector indexes inside Parquet files; 1.9x to 2.4x faster than Lucene 10.6 on top-k in its own run of the search-benchmark-game.

| | |
|---|---|
| **Beats** | Apache Lucene 10.6.0, plain and with recursive-graph-bisection document reordering (-bp), on the search-benchmark-game harness; tantivy 0.27 and the C++ iresearch 26.10.3 in the same run |
| **Claimed result** | README: "2× faster than Lucene" on the search-benchmark-game, with a chart putting infino's top-k latency at 0.42 of Lucene's and tantivy's at 1.13. Infino's 2026-12-08 nightly, mean latency per query in µs over 962 queries, infino 0.13.5 vs Lucene 10.6.0 vs Lucene 10.6.0-bp: TOP_10 399 vs 1083 vs 825, TOP_100 656 vs 1590 vs 1233, TOP_1000 999 vs 2194 vs 1679, TOP_100_COUNT 1316 vs 4458 vs 4047 and COUNT 658 vs 1321 vs 1103, so infino is 2.0x to 3.4x faster than plain Lucene and 1.7x to 3.1x faster than reordered Lucene, or 2.4x and 1.9x averaged over the top-k shapes (derived from page data). The C++ iresearch 26.10.3 took 545 µs on TOP_10, 1028 µs on TOP_1000 and 596 µs on COUNT: 1.37x and 1.03x slower than infino on those top-k shapes and 1.10x faster on COUNT (derived from page data). |
| **Workload** | search-benchmark-game as forked by Infino: an English Wikipedia corpus of 5,032,104 documents (no stemming) and 962 queries derived from the AOL query log, run as intersections, unions and phrase queries plus a few term queries. Each runs with five collectors: COUNT, TOP_10, TOP_100, TOP_1000 (BM25 top-k) and TOP_100_COUNT (top-100 plus an exact count). Single-threaded, after a warm-up, 10 timed runs per query, timed as wall time over each engine's stdin/stdout. The figures here are the dashboard's average row: the mean of all ten runs over all queries. |
| **Metric** | latency |
| **Hardware** | GCP c3-highcpu-8: Intel Xeon Platinum 8481C @ 2.70 GHz (Sapphire Rapids), 8 vCPU, 16 GiB RAM |
| **OS** | Rocky Linux 9 |
| **Toolchain** | Rust 1.95.0, RUSTFLAGS='-C target-cpu=native', release profile with lto = true, opt-level = 3 and codegen-units = 1; Lucene on Adoptium Temurin 21.0.8+9 with the incubating Vector API module |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS (no Windows builds yet); tables on local disk, S3, GCS or Azure; Python and Node bindings; MSRV 1.95 |
| **Install** | cargo add infino |
| **Links** | [repository](https://github.com/infino-ai/infino) · [documentation](https://docs.rs/infino) · [benchmark](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json) |

## Verdict

In Infino's 2026-12-08 nightly of the search-benchmark-game, infino 0.13.5 answered every query shape 2.0x to 3.4x faster than Lucene 10.6.0, and 1.7x to 3.1x faster than Lucene with the same kind of document reordering infino always applies. Averaged over the three top-k shapes that is 2.4x and 1.9x, so the README's "2× faster than Lucene" holds on this benchmark (derived from page data). The run is Infino's own, though, and the C++ engine iresearch was within 1.4x of infino on top-k and faster on plain counting.

**Why tier A:** First-party, but the fork of the benchmark, its engine builds and the raw per-query timings are public. The cloud instance, CPU, OS, rustc, JDK and build flags are stated, and infino is built from the published crate pinned to 0.13.5.

## Use it when

- Single-node BM25 top-k or counting over a large text corpus, where it beat Lucene 10.6.0 by 1.7x to 3.4x across every collector in its authors' run
- You want full-text and vector search over the same Parquet files that DuckDB, DataFusion or pyarrow read, on local disk or object storage
- You need document reordering without Lucene's slow offline pass: Lucene with reordering took 721 s to index the corpus against infino's 156 s

## Skip it when

- You need fuzzy matching, highlighting, geo queries or many language analyzers, which its README lists as Lucene features it lacks
- You run on Windows, which has no builds yet
- You want a small or settled dependency: it pulls in DataFusion, Arrow, Parquet, Tokio and object_store (about 500 crates in its lockfile), and has shipped several releases a week since May 2026

## How it is fast

Postings are PFOR-delta encoded with a skip table, and documents are reordered by recursive graph bisection so that documents sharing terms sit together, which makes blocks compress better and lets more of them be skipped. Top-k picks a strategy per query shape: block-max WAND for single terms and conjunctions, and WAND, block-max WAND, MaxScore or block-max MaxScore for disjunctions, with SIMD scoring four terms at a time. Before walking postings it computes a lower bound on the k-th score, so pruning starts from the first block instead of waiting for the threshold to rise, and per-document length norms are precomputed at build time. In the benchmark every segment is preloaded into an in-memory reader tier and queries run synchronously.

## What it costs

- A heavy dependency tree (DataFusion, Arrow, Parquet, Tokio, object_store clients for AWS, Azure and GCP) and long compile times
- unsafe in its SIMD kernels, mmap I/O, an arena lifetime extension and bounds-check elisions in the index builder, each documented and run under miri and ASan
- Young and fast-moving: 0.11 to 0.13 in a few weeks, so expect breaking changes; the index takes about as much disk as Lucene's (2.63 GB vs 2.81 GB, 2.51 GB reordered)

## Problems with the evidence

- First-party: Infino's team runs the nightly on its own fork of the benchmark, and the README chart shows only plain Lucene and tantivy, not reordered Lucene or iresearch, the two engines closest to infino
- Infino's engine preloads every segment into an in-memory reader tier, while Lucene and tantivy read their indexes through mmap; with a warm page cache this should matter little, but it is not the same access path
- No independent run yet: the upstream benchmark added an infino engine (0.11.29) in November 2026 but has published no results for it
- The fork's README says only the best of 10 runs is kept, while the dashboard (and the chart) average all ten
- Nightly results are overwritten; the numbers here are from the 2026-12-08 run pinned above, and runs before 2026-10-06 used a different machine (AWS c7i.2xlarge), so absolute times aren't comparable across that date
- Single-threaded latency on a 5-million-document corpus that fits in memory; concurrency, indexing throughput under load and object-storage reads are not measured here

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> **Full-text: 2× faster than Lucene.** Top-k latency relative to Lucene on
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/README.md)

> Lucene still has features Infino lacks: fuzzy matching, highlighting, geo queries and a wider set of language analyzers.
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/README.md)

> **Linux and macOS.** No Windows builds yet; use WSL2 or Infino Cloud.
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/README.md)

> ("Infino", 0.42, True),     ("Lucene", 1.00, False),     ("Tantivy", 1.13, False),
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/scripts/readme_charts/bench_data.py)

> "subtitle": "Search Benchmark, the Game · top-k latency vs Lucene = 1.00 · lower is faster",
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/scripts/readme_charts/bench_data.py)

> | Instance | GCP **c3-highcpu-8** (8 vCPU, 16 GiB RAM), us-central1-a | | CPU | Intel Xeon Platinum 8481C @ 2.70 GHz (Sapphire Rapids) | | OS | Rocky Linux 9 (tracks the `rocky-linux-9` image family) | | Rust | 1.95.0 | | JDK | Adoptium Temurin 21.0.8+9 |
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/README.md)

> Test are run in a single thread. Out of 10 runs, we only retain the best score, so Garbage Collection likely does not matter.
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/README.md)

> "run": {"started_utc": "2026-12-08T08:49:05+00:00", "queries": {"name": "queries-full.txt", "count": 962}, "commands": ["TOP_10", "TOP_100", "TOP_1000", "TOP_100_COUNT", "COUNT"]
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "TOP_10": {"infino-0.13.5": [{"query": "the", "tags": ["term"], "count": 1, "duration": [82, 83, 86, 109, 110, 110, 111, 111, 111, 111]}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "lucene-10.6.0": [{"query": "the", "tags": ["term"], "count": 1, "duration": [1222, 1231, 1242, 1261, 1279, 1280, 1288, 1294, 1314, 1324]}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "lucene-10.6.0-bp": [{"query": "the", "tags": ["term"], "count": 1, "duration": [720, 729, 731, 732, 734, 734, 738, 738, 741, 741]}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "index_sizes": {"infino-0.13.5": 2630491073, "infino-main": 2630487358, "tantivy-0.27": 3030920779, "lucene-10.6.0": 2806735558, "lucene-10.6.0-bp": 2509108242, "iresearch-26.10.3": 2596071366}, "index_times": {"infino-0.13.5": 155.865, "infino-main": 145.698, "tantivy-0.27": 138.364, "lucene-10.6.0": 168.105, "lucene-10.6.0-bp": 721.457, "iresearch-26.10.3": 80.45}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> All segments preloaded into an in-memory reader tier; queries are fully synchronous (no per-query async/tokio overhead).
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> Doc IDs are reordered using recursive graph bisection. Unlike Lucene's offline BP pass, the reordering is maintained under real-time updates.
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> Top-k uses BlockMaxWAND (single-term, AND) and WAND/BlockMaxWAND vs MaxScore/Block-Max-MaxScore (OR). SIMD-accelerated scoring (4 terms at a time).
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> @RUSTFLAGS='-C target-cpu=native' cargo build --release --bin build_index --bin do_query
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/engines/infino-0.13.5/Makefile)

> infino = { version = "=0.13.5", features = ["test-helpers"] }
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/engines/infino-0.13.5/Cargo.toml)

> ENGINES ?= tantivy-0.26 lucene-10.4.0 lucene-10.4.0-bp pisa-0.8.2 iresearch-26.03.1 infino-0.11.29-bp
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/Makefile)

</details>
