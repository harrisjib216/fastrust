# qwt (Quad Wavelet Tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Succinct data structures (rank/select, wavelet trees)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust wavelet tree on a 4-ary layout that halves cache misses, answering access, rank and select about 2x faster than sdsl-lite and sucds in less space.

| | |
|---|---|
| **Beats** | The wavelet tree in sdsl-lite 2.1.1 (C++); sucds 0.8.1 and simple-sds 0.3.1 in Rust |
| **Claimed result** | 10 million dependent queries on a 4 GiB text, latency in ns (access / rank / select) and space: Qwt256 584 / 613 / 1623, 4616 MiB; sdsl-lite 2.1.1 1178 / 1223 / 2900, 6089 MiB; sucds 0.8.1 1078 / 1136 / 3088, 5376 MiB; simple-sds 0.3.1 1000 / 1123 / 2879, 6383 MiB; with rank prefetching Qwt256Pfs rank 434; Huffman-compressed HQwt256Pfs 334 / 263 / 952 in 2713 MiB |
| **Workload** | 10 million random access, rank and select queries, each depending on the previous answer, over the first 4 GiB of the Gutenberg "Big English" corpus (168 distinct symbols), single thread |
| **Metric** | query latency (ns per query), space (MiB) |
| **Hardware** | Intel Core i9-9900KF (8 cores, 3.60 GHz base), 64 GiB RAM |
| **OS** | Ubuntu 23.04, Linux 6.2.0-36 |
| **Toolchain** | Rust 1.73.0, --release, RUSTFLAGS="-C target-cpu=native" |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; the fast paths use x86_64 and aarch64 popcount and prefetch instructions |
| **Install** | cargo add qwt |
| **Links** | [repository](https://github.com/rossanoventurini/qwt) · [documentation](https://docs.rs/qwt) · [benchmark](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md) |

## Verdict

On a 4 GiB English text with 168 symbols, the uncompressed Qwt256 answers access, rank and select in 584, 613 and 1623 ns against 1178, 1223 and 2900 ns for sdsl-lite and 1078, 1136 and 3088 ns for sucds, about 2x faster while using less space (4616 MiB vs 6089 and 5376). The Huffman-compressed HQwt variants are faster still. The result is also published in two peer-reviewed papers by the authors.

**Why tier A:** The benchmark examples, dataset and exact command (with -C target-cpu=native) are in the repository, and the README states the CPU, OS, kernel and rustc version. First-party (the authors' own structure), backed by their DCC 2024 and SPE 2025 papers.

## Use it when

- Building compressed full-text indexes (FM-index, backward search) or other structures dominated by rank/select over a sequence
- Large alphabets where binary wavelet trees take many levels and cache misses

## Skip it when

- Small sequences that fit in cache, where the authors note structures perform about the same
- Plain bit vectors: you need a rank/select bit vector, not a wavelet tree

## How it is fast

A 4-ary (quad) wavelet matrix halves the tree height, so each query takes half as many cache misses; 256- or 512-symbol blocks with precomputed counts keep each level's rank cheap, and an optional small model prefetches the next level's cache lines for rank.

## What it costs

- The prefetching (Pfs) variants spend extra space on the prediction model
- Read-only: the structure is built once from the sequence

## Problems with the evidence

- Benchmark by the structure's authors, on one machine
- No benchmark date; Rust 1.73.0 and Ubuntu 23.04 place it in late 2023 or 2024
- The rank results depend on choosing query symbols by their frequency in the text, as the README explains

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> An experimental evaluation shows that the quad wavelet tree improves the latency of access, rank, and select queries by a factor of $\approx$ 2 compared to other implementations of wavelet trees (e.g., the implementation in the widely used C++ Succinct Data Structure Library ([SDSL](https://github.com/simongog/sdsl-lite))).
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> The experiments use a single thread on a server machine with 8 Intel i9-9900KF cores with base frequencies of 3.60 GHz running Ubuntu 23.04 LTS kernel version 6.2.0-36. The code is compiled with Rust 1.73.0.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> The text has an alphabet with 168 distinct symbols.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> The prefix of size 4 GiB was used.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | Implementation                                  | *access* (ns) | *rank* (ns) | *select* (ns) | space (MiB) | Language |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | [SDSL 2.1.1](https://github.com/simongog/sdsl-lite) |          1178 |         1223 |          2900 |        6089 | C++ |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | [Sucds 0.8.1](https://github.com/kampersanda/sucds) |         1078   |      1136    |       3088    |        5376 | Rust |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | [Simple-SDS 0.3.1](https://github.com/jltsiren/simple-sds) |       1000      |      1123     |       2879    |        6383 | Rust |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | Qwt256                                       |      584     |   613       |      1623     |       4616 | C++/Rust |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | Qwt256Pfs                                    |       581    |      434    |     1625      |        4621 | Rust |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> | HQwt256Pfs                                   |        334   |      263    |       952    |    2713     | Rust |
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo run --release --example perf_wavelet_tree -- --input-file big_english.4GiB --access --rank --select --qwt256 --qwt512 --qwt256pfs --qwt512pfs
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> The code measures the *latency* of the queries by forcing the input of each query to depend on the output of the previous one.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> The following command builds the wavelet trees (QWT 256 and 512 with or without prefetching support) on this input text and runs 10 million random *access*, *rank*, and *select* queries.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

> a shared L3 cache of size 16 MiB, and 64 GiB of RAM.
>
> — [github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b284…](https://github.com/rossanoventurini/qwt/blob/cd79c1ad24d3558d0c2b8be488b28442ad3a3931/README.md)

</details>
