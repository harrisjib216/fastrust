# tantivy (full-text search library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Full-text search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Lucene-style full-text search library in Rust; its README claims 2x faster than Lucene, but the current runs of its own benchmark have Lucene 10 ahead on top-k.

| | |
|---|---|
| **Beats** | Apache Lucene (Java), the engine inside Elasticsearch, OpenSearch and Solr: Lucene 10.4.0 in the benchmark's committed May 2026 run, 10.3.0 on the live results page, 10.6.0 in Infino's December 2026 run, and 9.6.0 in 2023 |
| **Claimed result** | README: "Tantivy is approximately 2x faster than Lucene" on the search-benchmark-game. The benchmark's committed May 2026 run, mean latency per query in µs over 962 queries, tantivy 0.26 vs Lucene 10.4.0: TOP_10 814 vs 579, TOP_100 978 vs 826, TOP_1000 1331 vs 1184, COUNT 772 vs 726 and TOP_100_COUNT 1644 vs 2438, so tantivy is 1.41x, 1.18x, 1.12x and 1.06x slower and 1.48x faster (derived from page data). Lucene 10.4.0 with document reordering (-bp) averaged 400 µs on TOP_10, 2.0x faster than tantivy (derived from page data). The live page the README links to (March 2026, tantivy 0.25 vs Lucene 10.3.0) has TOP_10 at 991 vs 635 µs, 1.56x slower (derived from page data). Infino's 2026-12-08 nightly, tantivy 0.27 vs Lucene 10.6.0: TOP_10 1331 vs 1083 µs (1.23x slower), COUNT 1341 vs 1321 µs, TOP_100_COUNT 2661 vs 4458 µs (1.68x faster) (derived from page data), and Infino's README chart puts tantivy at 1.13 on top-k with Lucene at 1.00. In September 2023, tantivy 0.21 vs Lucene 9.6.0, the claim held: TOP_10 1038 vs 2014 µs (1.94x faster) and COUNT 1166 vs 2836 µs (2.43x faster) (derived from page data). |
| **Workload** | search-benchmark-game: an English Wikipedia corpus (about 5 million articles, no stemming) and 962 queries derived from the AOL query log, run as intersections, unions and phrase queries plus a few term queries. Each query is run with five collectors: COUNT, TOP_10, TOP_100, TOP_1000 (BM25 top-k) and TOP_100_COUNT (top-100 plus an exact count). Single-threaded, warmed up first, 10 timed runs per query, measured by a Python driver as wall time over the engine's stdin/stdout. The figures here are the dashboard's average row: the mean of all ten runs over all queries. |
| **Metric** | latency |
| **Hardware** | AMD Ryzen 7 9800X3D (May 2026 run, per the README); Infino's run used a GCP c3-highcpu-8 (Intel Xeon Platinum 8481C, 8 vCPU, 16 GiB) |
| **OS** | Manjaro Linux, kernel 7.0.3 (Infino's run: Rocky Linux 9) |
| **Toolchain** | Rust 1.96.0, RUSTFLAGS='-C target-cpu=native', release profile with lto = true and opt-level = 3; Lucene on OpenJDK 21.0.11 with the incubating Vector API module (Infino's run: Rust 1.95.0, Temurin 21.0.8) |
| **Measured** | 2026-05-30 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows; mmap-backed indexes by default, with a RAM directory for other targets; MSRV 1.88 for the published 0.27.0 |
| **Install** | cargo add tantivy |
| **Links** | [repository](https://github.com/quickwit-oss/tantivy) · [documentation](https://docs.rs/tantivy) · [benchmark](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/results.json) |

## Verdict

The README still says tantivy is "approximately 2x faster than Lucene" on the benchmark its own team runs. That was true in 2023 (1.9x on top-10, 2.4x on count against Lucene 9.6.0). In the team's May 2026 run, tantivy 0.26 is slower than Lucene 10.4.0 on top-10, top-100, top-1000 and count, by 1.06x to 1.41x. It wins only on top-100-plus-count, by 1.48x, and Lucene with document reordering is twice as fast on top-10. Infino's December 2026 run of the same harness shows the same with tantivy 0.27 against Lucene 10.6.0 (derived from page data).

**Why tier A:** The benchmark harness, query set, engine builds and raw per-query timings are public. The CPU, OS, kernel, rustc, JDK and build flags (LTO, target-cpu=native) are stated. It is run by tantivy's maintainers, and a second run of the same harness by a competing engine's team agrees.

## Use it when

- You want an embedded full-text index inside a Rust program, with no JVM or search server to run
- Your queries count every match (TOP_100_COUNT) or are phrase queries, where tantivy was 1.48x faster than Lucene 10.4.0 and level on top-10 phrases
- Fast indexing matters: Infino's run built tantivy's index in 138 s against Lucene's 168 s, and 721 s for Lucene with document reordering

## Skip it when

- You are choosing it over Lucene, Elasticsearch or OpenSearch for raw top-k latency: in the current runs Lucene 10 was faster on top-10, top-100 and top-1000, and 2.3x to 2.5x faster on top-10 unions (derived from page data)
- You need a distributed search server out of the box: tantivy is a library, and the cluster is Quickwit or something you build
- You need Lucene features tantivy lacks or does differently, such as its full analyzer catalogue; tantivy's tokenizer also handles apostrophes differently, so result counts differ slightly

## How it is fast

Like Lucene, it is an inverted index read through mmap and searched doc-at-a-time. Doc-ID deltas, frequencies and positions are bit-packed in blocks of 128 (FOR-delta, through the bitpacking crate), with one level of skip data every 128 docs that also carries each block's best (term frequency, norm) pair. Top-k queries use block-max WAND and block-max AND to skip blocks that can't reach the current threshold, and disjunctions count matches with bit sets over windows of 4,096 docs. Lucene 10 now has two skip levels, impacts stored as Pareto-optimal pairs, vectorized block-max MaxScore and optional document reordering, which is where it pulls ahead on top-k unions.

## What it costs

- Still 0.x: minor releases can break the API, and a release reads only a few older index formats (format 7 reads back to 4), so old indexes eventually need rebuilding; 0.11, 0.13 and 0.14 each required a full reindex
- A library, not a server: replication, sharding and an HTTP API are left to you (or to Quickwit)
- MSRV 1.88 (1.91 on main), and a sizeable dependency tree with compression codecs and stemmers on by default

## Problems with the evidence

- The README's FAQ answer was added in March 2022 and has not been updated, while the benchmark it links to now shows tantivy behind Lucene 10 on most collectors
- The benchmark is maintained and run by tantivy's own team (the May 2026 run is by a tantivy maintainer); the December 2026 cross-check is Infino's, a competing engine whose README chart shows tantivy at 1.13 and its own engine at 0.42 of Lucene's latency
- The live page the README links to still serves the March 2026 results (tantivy 0.25, Lucene 10.3.0), not the newer May run committed to the repository
- The README says only the best of 10 runs is kept, but the dashboard averages all ten; with the per-query minimum the gaps are about the same (derived from page data)
- The benchmark environment in the README was rewritten in July 2026, after the May results were committed; it names Rust 1.96.0, released days before that run, so it most likely describes it, but the run itself does not record its machine
- Lucene's averages include JIT-compiled Java after a warm-up, single-threaded; neither engine's multi-threaded search or indexing throughput is measured
- tantivy 0.27, the current release, appears only in Infino's run; the upstream Makefile has an engine for it but no published results

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> According to our [search latency benchmark](https://tantivy-search.github.io/bench/), Tantivy is approximately 2x faster than Lucene.
>
> — [github.com/quickwit-oss/tantivy/blob/f2bc2d5037ed207f0a95a3b12d190d…](https://github.com/quickwit-oss/tantivy/blob/f2bc2d5037ed207f0a95a3b12d190d3ceeca251a/README.md)

> Your mileage WILL vary depending on the nature of queries and their load.
>
> — [github.com/quickwit-oss/tantivy/blob/f2bc2d5037ed207f0a95a3b12d190d…](https://github.com/quickwit-oss/tantivy/blob/f2bc2d5037ed207f0a95a3b12d190d3ceeca251a/README.md)

> Test are run in a single thread. Out of 10 runs, we only retain the best score, so Garbage Collection likely does not matter.
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/README.md)

> - Processor AMD Ryzen 7 9800X3D  - Manjaro Linux (rolling)  - Kernel `7.0.3-1-MANJARO`  - Rust 1.96.0  - OpenJDK 21.0.11
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/README.md)

> Tantivy returns slightly more results because its tokenizer handles apostrophes differently.
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/README.md)

> ENGINES ?= tantivy-0.26 lucene-10.4.0 lucene-10.4.0-bp pisa-0.8.2 iresearch-26.03.1 infino-0.11.29-bp
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/Makefile)

> "TOP_10": {"tantivy-0.26": [{"query": "the", "tags": ["term"], "count": 1, "duration": [679, 681, 692, 692, 695, 698, 699, 708, 708, 709]}
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/results.json)

> "lucene-10.4.0": [{"query": "the", "tags": ["term"], "count": 1, "duration": [666, 693, 702, 712, 712, 718, 723, 729, 737, 756]}
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/results.json)

> Implements block-max WAND / block-max AND for top-k commands.
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/results.json)

> Implements vectorized variants of block-max MAXSCORE and block-max AND for top-k commands.
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/results.json)

> @RUSTFLAGS='-C target-cpu=native' cargo build --release --bin $(notdir $@)
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/engines/tantivy-0.26/Makefile)

> [profile.release] lto = true opt-level = 3
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/engines/tantivy-0.26/Cargo.toml)

> average: total / timings.length,
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18b…](https://github.com/quickwit-oss/search-benchmark-game/blob/4c3b748649d7d18bcc53aff1d8f350f4fa11779f/web/src/index.js)

> "TOP_10": {"tantivy-0.25": [{"query": "the", "tags": ["term"], "count": 1, "duration": [666, 675, 682, 685, 686, 687, 695, 703, 731, 750]}
>
> — [tantivy-search.github.io/bench/results.json](https://tantivy-search.github.io/bench/results.json)

> "lucene-10.3.0": [{"query": "the", "tags": ["term"], "count": 1, "duration": [886, 890, 891, 891, 894, 897, 897, 907, 907, 911]}
>
> — [tantivy-search.github.io/bench/results.json](https://tantivy-search.github.io/bench/results.json)

> "tantivy-0.21": [{"query": "the", "tags": ["term"], "count": 1, "duration": [1579, 1580, 1582, 1605, 1637, 1655]}
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/a5c7b9932266933a…](https://github.com/quickwit-oss/search-benchmark-game/blob/a5c7b9932266933a6e5bc0bb2461ada85f06af82/results.json)

> "lucene-9.6.0": [{"query": "the", "tags": ["term"], "count": 1, "duration": [757, 763, 764, 769, 772, 792]}
>
> — [github.com/quickwit-oss/search-benchmark-game/blob/a5c7b9932266933a…](https://github.com/quickwit-oss/search-benchmark-game/blob/a5c7b9932266933a6e5bc0bb2461ada85f06af82/results.json)

> "tantivy-0.27": [{"query": "the", "tags": ["term"], "count": 1, "duration": [1523, 1525, 1525, 1531, 1534, 1536, 1538, 1539, 1540, 1543]}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "lucene-10.6.0": [{"query": "the", "tags": ["term"], "count": 1, "duration": [1222, 1231, 1242, 1261, 1279, 1280, 1288, 1294, 1314, 1324]}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> "index_times": {"infino-0.13.5": 155.865, "infino-main": 145.698, "tantivy-0.27": 138.364, "lucene-10.6.0": 168.105, "lucene-10.6.0-bp": 721.457, "iresearch-26.10.3": 80.45}
>
> — [github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addc…](https://github.com/infino-ai/search-benchmark-game/blob/b334c1396055599addcb1b68941d7c9250eb3127/results-full.json)

> ("Infino", 0.42, True),     ("Lucene", 1.00, False),     ("Tantivy", 1.13, False),
>
> — [github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763…](https://github.com/infino-ai/infino/blob/227992e452ecc1c626fb00ee38718cf763be3fc9/scripts/readme_charts/bench_data.py)

</details>
