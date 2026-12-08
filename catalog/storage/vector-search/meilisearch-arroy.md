# arroy (Annoy-style ANN index on LMDB)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (LMDB, a C library, through heed)` · `MIT` · 🟢 active

> Rust port of Spotify's Annoy onto LMDB; built its trees 1.3-1.5x faster than Annoy and fit more vectors in RAM, but only build time was compared and Meilisearch has moved to hannoy.

| | |
|---|---|
| **Beats** | Annoy, Spotify's C++ random-projection-forest library that arroy ports, building the same trees in its memory-mapped file; the comparison measured index build time only |
| **Claimed result** | Claimed: "Arroy is always faster!" Index build time, Annoy vs arroy: 96k vectors on 1 thread, 5min 38s vs 3min 45s; 96k on 12 threads, 1min 9s vs 54s; 10M on 12 threads, 5h 40min vs 4h 17min; 15.625M on 12 threads, Annoy could not finish vs arroy 7h 22min on a 63 GiB machine, where Annoy could "roughly index 10M vectors in five hours". Arroy builds 1.50x, 1.28x and 1.32x faster (derived from page data). For search, Meilisearch's later benchmark on 1M 768-dimensional vectors: arroy 2386.92 s to build, 16.19 GiB, recall@10 0.83, 190.84 ms per search, vs hannoy 506.41 s, 4.03 GiB, 0.94 and 29.89 ms. |
| **Workload** | Building a forest of random-hyperplane trees over 768-dimensional f32 embeddings (96k, 10M and 15.625M vectors) with 1 or 12 threads, until there are about as many tree nodes as vectors; Annoy driven from a small C++ program reading embeddings from stdin. The later hannoy comparison builds and searches 1M cosine vectors with Meilisearch's vector-store-relevancy-benchmark, reporting cold-start search latency. |
| **Metric** | time (index build); latency and recall in the follow-up |
| **Hardware** | A machine with 63 GiB of RAM, 12 threads used; CPU and OS not stated |
| **Measured** | 2023-12-16 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Anywhere LMDB and heed build: Linux, macOS and Windows |
| **Install** | cargo add arroy |
| **Links** | [repository](https://github.com/meilisearch/arroy) · [documentation](https://docs.rs/arroy) · [benchmark](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy) |

## Verdict

Meilisearch's CTO measured arroy building the same Annoy-style forest 1.28x to 1.50x faster than Annoy, and indexing 15.625M 768-dimensional vectors on a 63 GiB machine where Annoy managed about 10M. That holds, but it was "some small tests" of build time only, with no search speed or recall compared. Meilisearch has since replaced arroy with hannoy as its default vector store. In the benchmark announcing hannoy, arroy took 190.84 ms per search on 1M 768-dimensional vectors, with recall@10 of 0.83.

**Why tier C:** First-party blog post with a small results table; the machine's RAM and thread count are given, but not the CPU, OS or toolchain. The C++ program that drove Annoy is linked as a gist, but the dataset and arroy's side aren't packaged as a reproducible benchmark.

## Use it when

- You already store data in LMDB (through heed) and want an ANN index that lives in the same transactional store, readable by many processes
- You are replacing Annoy and need incremental updates or filtered search, which arroy added
- Build-time memory is the limit: arroy indexed about 1.56x as many 768-dimensional vectors as Annoy in 63 GiB (derived from page data)

## Skip it when

- You need fast, high-recall search on high-dimensional embeddings: graph indexes such as hannoy searched about 6x faster at higher recall in Meilisearch's benchmark (derived from page data)
- You are starting fresh with Meilisearch's stack: hannoy has been its default vector store since v1.29
- You want an in-memory index and don't need LMDB: hnswlib, FAISS or USearch avoid the B-tree and page-fault overhead

## How it is fast

Arroy reads item vectors straight out of LMDB's memory map by pointer, shared across threads without copying, and each rayon thread writes the tree nodes it generates to its own temporary file; the nodes are then copied into LMDB in one single-threaded pass. Annoy instead grows one shared memory-mapped file under a mutex and writes nodes into it, which keeps freshly written tree nodes in the page cache and evicts the item vectors the build still needs, so on large sets it ends up waiting on disk reads. Leaf descendant lists are RoaringBitmaps, which also makes filtered search an intersection.

## What it costs

- LMDB allows one writer at a time, so builds funnel through a single-threaded copy of all tree nodes into the database
- Random-projection trees degrade above about 20 dimensions: leaves hold as many vectors as there are dimensions, so every search does hundreds of distance computations per leaf
- On-disk size is large: 16.19 GiB for 1M 768-dimensional vectors against hannoy's 4.03 GiB

## Problems with the evidence

- Only index build time was compared with Annoy, in what the author calls "some small tests"; search latency and recall against Annoy weren't measured.
- The post says arroy "can index 36% more vectors on the same machine", but 15.625M against 10M is 56% more; 36% is how many fewer Annoy indexed (derived from page data).
- Annoy was driven by a small C++ program that ChatGPT wrote for the author (linked as a gist), not by Annoy's usual Python API.
- Measured in December 2023 on an early arroy; the hannoy follow-up, by a co-author of Meilisearch's vector store, reports arroy spending over 90% of some builds in I/O and page faults.
- The follow-up's chart claim that hannoy beats in-memory Annoy and is "competitive enough with Faiss' implementation" is a chart only, and compares hannoy rather than arroy.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Arroy was built by [@Kerollmops](https://github.com/Kerollmops) and [@irevoire](https://github.com/irevoire) with the help of [@dureuill](https://github.com/dureuill) in a week by porting the original C++ source code of Annoy.
>
> — [github.com/meilisearch/arroy/blob/f1b732701f9de96736cf0c6daa9162d77…](https://github.com/meilisearch/arroy/blob/f1b732701f9de96736cf0c6daa9162d779ea7db3/README.md)

> It will be a much shorter paragraph as I only did some small tests, but Arroy is always faster!
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> number of vectors number of threads building time Annoy 96k 1 5min 38s arroy 96k 1 3min 45s Annoy 96k 12 1min 9s arroy 96k 12 54s Annoy 10M 12 5h 40min arroy 10M 12 4h 17min Annoy 15.625M 12 -- arroy 15.625M 12 7h 22min
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> It can index 15.625M on a 63 GiB machine.
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> I discovered that it could roughly index 10M vectors in five hours.
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> So Arroy can index 36% more vectors on the same machine
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> I needed a small program to deserialize embeddings from stdin and give them to Annoy.
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> Our objective at Meilisearch is to support 100M embedding of around 768 dimensions.
>
> — [blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-…](https://blog.kerollmops.com/multithreading-and-memory-mapping-refining-ann-performance-with-arroy)

> which is already part of Meilisearch since v1.21 (Sept 15) as experimental and the default one since v1.29 (Dec 8)
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

> arroy 2386.92 s 16.19 GiB 0.96 0.83 0.87 0.90 190.84 ms
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

> hannoy 506.41 s 4.03 GiB 0.95 0.94 0.94 0.94 29.89 ms
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

> A widespread criticism of this type of approach is that search performance and latency degrade when the dimension of the embeddings exceeds about 20.
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

> in some builds, over 90% of the time is spent doing IO and in page faults
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

> we're still beating in-memory annoy (arroy but in C) and competitive enough with Faiss' implementation.
>
> — [blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-…](https://blog.kerollmops.com/from-trees-to-graphs-speeding-up-vector-search-10x-with-hannoy)

</details>
