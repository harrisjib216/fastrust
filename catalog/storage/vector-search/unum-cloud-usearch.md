# USearch (HNSW-style vector index, Rust bindings to a C++ core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `C++ (Rust bindings over its C ABI)` · `Apache-2.0` · 🟢 active

> Embeddable HNSW-style vector index with Rust bindings; its crate README claims 10x faster than FAISS, but the authors' 2026 reruns show 1.9-4.4x faster builds and level to 3.7x faster search.

| | |
|---|---|
| **Beats** | FAISS's HNSW index (Meta, C++): FAISS 1.7.4 from conda with MKL, called from Python, in the 2023 blog post the README's 10x claim links to; FAISS 1.12 and 1.15.1 through the faiss Rust crate (0.13) in the authors' RetriEval harness in 2026, on the Graviton5 host built from source with SVE kernels and OpenBLAS |
| **Claimed result** | Claimed (README of the published 2.26.6 crate): "10x faster HNSW implementation than FAISS", with indexing 100 million 96d vectors in 2.6 h (FAISS) vs 0.3 h (USearch), 9.6x for f32, and 100 million 1536d vectors in 5.0 h vs 2.1 h (2.3x). The blog post the claim links to: indexing 157.6 vs 16.4 minutes; at 100 million entries FAISS searched ~600 vectors per second vs ~115,000 (189x); at 1536 dimensions, searching took 32.6 vs 0.14 hours (233x). RetriEval, SIFT 100M u8 at about 99% 1-recall@10, November 2026: Graviton5, USearch 3.0 161.952 k vs FAISS 1.15.1 84.536 k insertions per second and 173.823 k vs 178.600 k queries per second ("USearch builds 1.9 times faster, and FAISS answers 3% more queries per second"); Graviton4, 185.046 k vs 41.917 k insertions and 208.835 k vs 93.549 k queries per second; SpaceV 100M i8 on Graviton4, 38.713 k vs 14.975 k insertions and 57.971 k vs 15.773 k queries per second. April 2026, SIFT 10M on a dual-socket Xeon 6, USearch 2.25 vs FAISS 1.12: 35.405 k vs 26.374 k insertions and 80.729 k vs 38.278 k queries per second. Graviton4 builds 4.4x and searches 2.2x faster, SpaceV 2.6x and 3.7x, Xeon 6 1.34x and 2.1x (derived from page data). |
| **Workload** | Approximate k-nearest-neighbour search over BigANN files: building an HNSW-style index on all rows (2023: the first 100M of Deep1B, 96 dimensions, f32/f16/i8, and synthetic 1536-dimensional vectors; 2026: SIFT 100M u8 and SpaceV 100M i8 under L2, SIFT 10M), then searching 10,000 queries for the top 10 (top 1 in 2023). In 2026 each engine's construction and search expansions are tuned until 1-recall@10 reaches 99%, keeping the first configuration that searches at least as fast as it builds; links per vector matched except on Graviton5, where USearch keeps 32 and FAISS 64. |
| **Metric** | throughput (insertions and queries per second at matched recall) |
| **Hardware** | 2026: AWS m9g.48xlarge (one Graviton5 socket, 192 Neoverse V3 cores, 768 GiB), a single-socket Graviton4 host with 84 cores, and a dual-socket Intel Xeon 6 with 96 cores; 2023: dual Intel Xeon Platinum 8480+ (224 vCPUs, 1 TB DDR5) on Gcore |
| **Toolchain** | RetriEval pins Rust 1.100 and calls USearch 3.0 and FAISS through their Rust crates; C++ compiler and flags not stated. 2023: FAISS 1.7.4 with MKL 2021 from conda, Python bindings |
| **Measured** | 2026-11-13 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux, macOS, Windows, FreeBSD, iOS, Android and WASI; x86 and Arm SIMD through NumKong, plus CUDA, Metal and AMD GPU backends in 3.0. The 3.0 crate needs Rust 1.100, a C++23 compiler and CMake 4.3 to build |
| **Install** | cargo add usearch (2.26.6 on crates.io; 3.0.0-rc.1 on main) |
| **Links** | [repository](https://github.com/unum-cloud/USearch) · [documentation](https://docs.rs/usearch) · [benchmark](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md) |

## Verdict

The README of the published 2.26.6 crate still says "10x faster" than FAISS, from a 2023 run where FAISS 1.7.4 built 9.6x-10.8x slower and searched 189x-557x slower, gaps the post itself calls "challenging to account for". The authors' own 2026 reruns with current FAISS, at matched ~99% recall on 100M-vector SIFT and SpaceV sets, show USearch building 1.9x to 4.4x faster and searching between level and 3.7x faster, depending on the CPU and dataset. On Graviton5, FAISS answered 3% more queries per second. USearch is still faster to build, but not 10x, and its search lead depends on the machine.

**Why tier B:** Mostly first-party: the 2026 numbers come from RetriEval, a public Rust harness by USearch's author with hardware, engine versions, dataset, recall target and build settings stated per run, and the 2023 post names the CPU and the FAISS build but has its numbers mostly in charts. Two competing vector stores have compared search through Python with unpinned versions and disagree: Proxicord, at matched recall on SIFT-1M and DEEP-1M with 16 workers, found USearch 19x to 25x slower than FAISS HNSW (derived from page data), while MoteDB's single-query run found it about 1.5x faster at higher recall.

## Use it when

- Index construction time dominates: in the 2026 reruns USearch built 100M-vector indexes 1.9x to 4.4x faster than FAISS HNSW at the same recall
- You want an embeddable vector index in a Rust program without BLAS or OpenMP, with quantized (bf16, i8, binary) storage and user-defined metrics
- Graviton4 or Xeon hosts, where USearch also searched 2.1x to 3.7x faster than FAISS in its author's runs

## Skip it when

- You expect the README's 10x: on Graviton5 at matched recall FAISS answered 3% more queries per second
- You need FAISS's other index families (IVF-PQ, OPQ, GPU IVF) or its tooling: USearch is graph-only
- Your toolchain can't meet 3.0's build requirements (Rust 1.100, a C++23 compiler, CMake 4.3), or you need a pure-Rust dependency

## How it is fast

USearch builds a proximity graph (HNSW in 2.x, a single-layer graph in 3.0) with lock-light concurrent insertion, so construction scales across many cores where FAISS's HNSW slowed as the index grew in the 2023 run. Distances come from NumKong (formerly SimSIMD) kernels dispatched at runtime for the CPU, with native f16, bf16, i8 and binary storage, and 1 GiB huge pages cut TLB misses on large graphs (the authors measured 29% faster builds and 20% faster search from huge pages alone on Sapphire Rapids).

## What it costs

- Not pure Rust: the crate compiles the C++ engine with CMake, and 3.0 needs a C++23 compiler
- Approximate search: recall depends on connectivity and expansion settings, and the defaults differ from FAISS's and hnswlib's
- 3.0 breaks the 2.x API and index format, and the published crate lags the repository

## Problems with the evidence

- The published crate's README (2.26.6, October 2026) still carries the 2023 "10x faster" claim, while the repository's 3.0 README replaced it with the RetriEval numbers.
- The 2023 run used FAISS 1.7.4 from conda with MKL, called from Python; its search rate falling to ~600 queries per second at 100M on 224 vCPUs, which the authors couldn't explain, points to a FAISS threading or configuration problem rather than the algorithm.
- Apart from Proxicord's and MoteDB's runs, every benchmark is by USearch's author; RetriEval's README says its numbers "mostly guide the design of USearch".
- On Graviton5 USearch kept 32 links per vector against FAISS's 64 at layer 0, and dispatched NEON kernels while FAISS used SVE. A cheaper FAISS build (128 / 192 expansions) built at 166,868 vectors per second, faster than USearch, but searched at 139,310.
- FAISS 1.12 was killed after 9 hours on SIFT 100M on the Xeon 6 host in April, so there is no Xeon 100M comparison.
- The 2026 numbers are for USearch 3.0, still a release candidate (3.0.0-rc.1) that isn't on crates.io; the published 2.26.6 is a different engine (multi-layer HNSW).
- An outside run by the makers of the competing Proxicord vector index in 2026 (Intel Core Ultra 7 255H, 16 query workers, Python 3.12 on Windows, usearch 2.20 or later and faiss-cpu 1.9 or later from pip, both in-process) found USearch far slower at search: on SIFT-1M at about 0.999 recall@10 it answered 273 queries per second against 6,922 for FAISS HNSW, and on DEEP-1M 304 against 5,703; a gap that size, the opposite way to every first-party run and to MoteDB's, may come from how the Python harness drives USearch, and build times were not compared.
- The makers of the competing MoteDB, in an October 2026 single-query Python run on macOS over 220,000 clustered 384-dimensional vectors (engine versions not stated), found the opposite of Proxicord: USearch answered at a 0.252 ms median with 0.994 recall@10 against 0.38 ms and 0.9605 recall for FAISS HNSW at ef 256.

## Evidence

<details>
<summary>39 quotes from the sources, checked 2026-12-10</summary>

> ✅ __[10x faster][faster-than-faiss]__ [HNSW][hnsw-algorithm] implementation than [FAISS][faiss].
>
> — [github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae814…](https://github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae81480bb3c30/README.md)

> | 100 Million 96d `f32`, `f16`, `i8` vectors | 2.6 · 2.6 · 2.6 h | 0.3 · 0.2 · 0.2 h | __9.6 · 10.4 · 10.7 x__ |
>
> — [github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae814…](https://github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae81480bb3c30/README.md)

> | 100 Million 1536d `f32`, `f16`, `i8` vectors | 5.0 · 4.1 · 3.8 h | 2.1 · 1.1 · 0.8 h | __2.3 · 3.6 · 4.4 x__ |
>
> — [github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae814…](https://github.com/unum-cloud/USearch/blob/a985f77553d2d58d5ef1516eafaae81480bb3c30/README.md)

> For benchmarks, the most recent “1.7.4” version of FAISS was used, complemented by the most recent Math Kernels Library.
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> Dual Intel Xeon 8480+ Platinum CPUs with 56 cores, totaling 224 vCPUs.
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> Indexing 32-bit floating-point vectors 157.6 minutes 16.4 minutes 9.6x
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> FAISS was searching at ~600 vectors per second. USearch was searching at ~115,000 vectors per second, marking a 189x speed advantage
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> Searching 32-bit floating-point vectors 32.6 hours 0.14 hours 233x
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> The significant difference in performance is challenging to account for.
>
> — [unum.cloud/blog/scaling-vector-search-with-intel](https://www.unum.cloud/blog/scaling-vector-search-with-intel)

> On 192 AWS Graviton5 cores, it builds at __161,952 vectors/s__ & searches at __173,823 QPS__, while [FAISS][faiss] HNSW builds at __84,536__ & searches at __178,600__.
>
> — [github.com/unum-cloud/USearch/blob/8122c932bb012caff9fdbad0c2d289dd…](https://github.com/unum-cloud/USearch/blob/8122c932bb012caff9fdbad0c2d289ddeffc8f12/README.md)

> These numbers were measured for reference on DGX-B300 and DGX-H100 class nodes, the main drivers of AI neoclouds, on dual-socket Intel Xeon 6 hosts, and on single-socket AWS Graviton4 and Graviton5 hosts, and mostly guide the design of USearch.
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton5, 192 cores, 192 threads, 2 domains | `apple-m2` | USearch 3.0 | `u8` | 32 | 512 / 160 | 161.952 k IPS | 173.823 k QPS | 99.250% | 33.8 GB | 2026-11-09 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton5, 192 cores, 192 threads, 2 domains | - | FAISS 1.15.1 | `u8` | 64 | 256 / 128 | 84.536 k IPS | 178.600 k QPS | 99.170% | 56.9 GB | 2026-11-09 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton4, 84 cores | - | USearch 3.0 | `u8` | 64 | 128 / 128 | 185.046 k IPS | 208.835 k QPS | 99.210% | 46.7 GB | 2026-11-13 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton4, 84 cores | - | FAISS 1.15.1 | `u8` | 64 | 256 / 128 | 41.917 k IPS | 93.549 k QPS | 99.120% | 42.3 GB | 2026-11-13 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton4, 84 cores | - | USearch 3.0 | `i8` | 64 | 512 / 384 | 38.713 k IPS | 57.971 k QPS | 99.340% | 45.1 GB | 2026-11-13 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | AWS Graviton4, 84 cores | - | FAISS 1.15.1 | `i8` | 64 | 512 / 640 | 14.975 k IPS | 15.773 k QPS | 99.120% | 39.5 GB | 2026-11-13 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | Intel Xeon 6, 2 sockets, 96 cores, 192 threads | - | USearch 2.25 | `u8` | 32 | 128 / 256 | 35.405 k IPS | 80.729 k QPS | 99.380% | 4.4 GB | 2026-04-18 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> | Intel Xeon 6, 2 sockets, 96 cores, 192 threads | - | FAISS 1.12 | `u8` | 32 | 128 / 256 | 26.374 k IPS | 38.278 k QPS | 99.520% | 5.9 GB | 2026-04-18 |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> FAISS 1.12 was killed after 9 hours, past the memory shown.
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> USearch on Graviton5 keeps 32 links, half the 64 the methodology matches, and FAISS there was built from source with its SVE kernels and OpenBLAS.
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/README.md)

> Both engines on AWS `m9g.48xlarge`: one Graviton5 socket of 192 Neoverse V3 cores without SMT, two NUMA nodes, 768 GiB, all 192 threads, at connectivity 32.
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/CHANGELOG.md)

> On SIFT the two engines search at parity once both build slower than they search: USearch builds 1.9 times faster, and FAISS answers 3% more queries per second.
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/CHANGELOG.md)

> | SIFT 100M | FAISS 1.15.1 | `u8` | 128 / 192 | 0.9927 | 0.9833 | 166,868 | 139,310 | 56.9 GB | 10.0m |
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/CHANGELOG.md)

> faiss = { version = "0.13", optional = true }
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/Cargo.toml)

> channel = "1.100"
>
> — [github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9a…](https://github.com/ashvardanian/RetriEval/blob/294f3f2cc3cae446031a180b6b9ade06d4201394/rust-toolchain.toml)

> Graph traversal is bound by memory latency, and on a dual-socket Sapphire Rapids huge pages alone were worth 29% of build throughput and 20% of search throughput at connectivity 32.
>
> — [github.com/unum-cloud/USearch/blob/8122c932bb012caff9fdbad0c2d289dd…](https://github.com/unum-cloud/USearch/blob/8122c932bb012caff9fdbad0c2d289ddeffc8f12/bench/README.md)

> All results come from a unified harness running **real wall-clock concurrent execution** — every engine is measured on the same machine, the same dataset, the same queries, and the same ground truth. Test machine: **Intel Core Ultra 7 255H · AVX2 · 16 cores** (laptop-class consumer silicon, no datacenter hardware).
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/README.md)

> | FAISS HNSW | `M=32 efC=256 efSearch=400` | `0.9994` | `0.9986` | `6,922` | `12.44` | `2,019` |
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/README.md)

> | usearch | `HNSW conn=32 expansion_search=400` | `0.9990` | `0.9985` | `273` | `147.92` | `2,621` |
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/README.md)

> | FAISS HNSW | `M=32 efC=256 efSearch=400` | `0.9989` | `0.9967` | `5,703` | `15.47` | `4,089` |
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/README.md)

> | usearch | `HNSW conn=32 expansion_search=400` | `0.9947` | `0.9932` | `304` | `105.81` | `4,635` |
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/README.md)

> Library engines (`proxicord`, `faiss_hnsw`, `faiss_ivfpq`, `faiss_ivfpq_refine`, `usearch`) run in-process.
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/docs/BENCHMARKS.md)

> benchmark host (Python 3.12, Windows).
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/scripts/requirements-bench.txt)

> usearch>=2.20
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/scripts/requirements-bench.txt)

> faiss-cpu>=1.9
>
> — [github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00…](https://github.com/biforax/proxicord/blob/4a0c9b2b69f7643291ca2714ea2e49b00c3362aa/scripts/requirements-bench.txt)

> | faiss_hnsw16_ef256 | 0.9605 | 0.38 | 0.616 | 0.672 | 4.495 | — | — | 2463.6 |
>
> — [github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2…](https://github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2109/docs/benchmark_report_2026-10-21.md)

> | usearch_l2_n220000_d384 | 0.994 | 0.252 | 0.476 | 0.513 | 0.0 | 6.9 | — | 3834.0 |
>
> — [github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2…](https://github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2109/docs/benchmark_report_2026-10-21.md)

> env: /Library/Frameworks/Python.framework/Versions/3.13/bin/python3, 2026-10-21
>
> — [github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2…](https://github.com/motedb/motedb/blob/240a91de07c50c04f3385303eefabf55a83f2109/docs/benchmark_report_2026-10-21.md)

</details>
