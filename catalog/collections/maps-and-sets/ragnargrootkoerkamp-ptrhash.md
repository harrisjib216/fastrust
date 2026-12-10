# PtrHash (minimal perfect hash function)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Minimal perfect hash function built for query throughput: at least 2.1x faster to query than PTHash and other MPHFs on 300 M keys, and near one memory access per lookup.

| | |
|---|---|
| **Beats** | Other minimal perfect hash functions in the MPHF-Experiments benchmark, the next-fastest to query being PTHash (its fastest configuration, PTHash-HEM) |
| **Claimed result** | 300 million string keys: at least 2.1x faster to query than other MPHFs and 3.3x with streaming queries; 10^9 integer keys: 12 ns/key in a for loop, 8 ns/key streaming, against 7.4 ns per random memory access. Crate README (DefaultPtrHash, 3.00 bits/key, NoHash): 1.7 ns/key at 100k keys and 8.5 ns/key at 100 M. |
| **Workload** | Construct a minimal perfect hash function over 300 million string keys or 10^9 integer keys and query every key, one by one in a loop or streamed with prefetching. |
| **Metric** | query time (ns/key); construction time; bits per key |
| **Hardware** | Intel Core i7-10750H, 6 cores, hyper-threading disabled, frequency pinned to 2.6 GHz, 64 GiB DDR4-3200 |
| **Measured** | 2025-05 |
| **Last commit** | 2026-11-16 |
| **Platforms** | 64-bit targets; edition 2024; optional unstable feature on nightly |
| **Install** | cargo add ptr_hash |
| **Links** | [repository](https://github.com/RagnarGrootKoerkamp/ptrhash) · [documentation](https://docs.rs/ptr_hash) · [benchmark](https://arxiv.org/abs/2502.15539) |

## Verdict

In a peer-reviewed SEA 2025 evaluation on 300 million string keys, PtrHash is at least 2.1x faster to query than every other MPHF and 3.3x faster with streaming queries, while being as fast or faster to build; on 10^9 integer keys queries reach 12 ns per key in a loop and 8 ns streamed, near the cost of one random memory access.

**Why tier B:** An independent survey by other MPHF researchers re-measured PtrHash's queries and construction against the same field on a stated machine, though several of them author competing methods; the first-party SEA 2025 paper gives the headline numbers.

## Use it when

- Static sets of millions to billions of keys that need a compact key-to-index map with the fastest possible lookups
- Batch lookups that can use the streaming API with prefetching

## Skip it when

- Small key sets (the README suggests under about a million), where its fixed overheads dominate
- You need the smallest structure: methods such as Consensus-RecSplit go well below 2 bits/key
- Dynamic sets, or lookups of keys that may not be in the set without a separate membership check

## How it is fast

Keys map to buckets that each store a fixed-width 8-bit pilot, found during construction by a cuckoo-hashing-style search, so a query is one hash, one pilot load and one slot computation with no compressed decoding. Parts share one bucket and slot layout, a single Elias-Fano remap table per cache line handles the few slots beyond n, and streaming queries prefetch 32 keys ahead to keep memory busy.

## What it costs

- Larger than space-optimised MPHFs (2 to 3 bits/key against under 1.5 for the smallest)
- Like any MPHF, it returns an index for keys outside the set; membership needs the keys stored or fingerprinted elsewhere

## Problems with the evidence

- The arXiv abstract gives 2.0 bits/key for the default parameters, the paper body 2.4 and the crate README 3.00 for DefaultPtrHash; the paper evals ran on the v1.0 evals branch, while the crate is now at 2.1.5
- The comparison is with C++ MPHF libraries in MPHF-Experiments, not with Rust's phf or boomphf crates
- Authored by the crate's author; no rustc version or flags given
- An independent survey (Lehmann, Mueller, Pagh, Pibiri, Sanders, Vigna and Walzer, arXiv 2506.06536 v3, February 2026; i7-11700 pinned at 2.5 GHz) found PtrHash's queries far faster than most MPHFs but behind the later PHast, which it calls almost three times faster than most competitors with only PtrHash close; several of its authors build competing MPHFs, PHast and PTHash among them.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> On 300 million string keys, PtrHash is as fast or faster to build than other MPHFs, and at least $2.1\times$ faster to query.
>
> — [arxiv.org/abs/2502.15539](https://arxiv.org/abs/2502.15539)

> When streaming multiple queries, this improves to $3.3\times$ speedup over the fastest alternative, while also being significantly faster to construct.
>
> — [arxiv.org/abs/2502.15539](https://arxiv.org/abs/2502.15539)

> query times are as low as 12 ns/key when iterating in a for loop, or even down to 8 ns/key when using the streaming approach, just short of the 7.4 ns inverse throughput of random memory accesses.
>
> — [arxiv.org/abs/2502.15539](https://arxiv.org/abs/2502.15539)

> With default parameters, PtrHash takes 2.0 bits per key.
>
> — [arxiv.org/abs/2502.15539](https://arxiv.org/abs/2502.15539)

> All experiments are run on an Intel Core i7-10750H CPU with 6 cores and hyper-threading disabled. The frequency is pinned to 2.6 GHz.
>
> — [arxiv.org/html/2502.15539v2](https://arxiv.org/html/2502.15539v2)

> | DefaultPtrHash | 3.00 | NoHash | 1.7 | 2.6 | 3.3 | 8.5 |
>
> — [github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8b…](https://github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8bf426611db451fa1fe/readme.md)

> The paper evals were done on the `evals` branch (which is v1.0 with GxHash added
>
> — [github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8b…](https://github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8bf426611db451fa1fe/readme.md)

> PtrHash is primarily intended to be used on large sets of keys
>
> — [github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8b…](https://github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8bf426611db451fa1fe/readme.md)

> | method | bits/key | hash | 100k | 1M | 10M | 100 M |
>
> — [github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8b…](https://github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8bf426611db451fa1fe/readme.md)

> For `n=10^9` integer keys with `FxHash`, we get the following on my `i7-10750H`
>
> — [github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8b…](https://github.com/RagnarGrootKoerkamp/ptrhash/blob/cc5d92317cad545053e9e8bf426611db451fa1fe/readme.md)

> PHast (Beling and Sanders, 2025) is the clear winner in terms of query performance. It is almost three times faster than most other competitors, and only PtrHash (Groot Koerkamp, 2025) gets close.
>
> — [arxiv.org/html/2506.06536v3](https://arxiv.org/html/2506.06536v3)

> PtrHash (Groot Koerkamp, 2025), an extension of PTHash and PHOBIC, achieves significantly faster construction, allthough at a larger space consumption.
>
> — [arxiv.org/html/2506.06536v3](https://arxiv.org/html/2506.06536v3)

> We run most of our experiments on an Intel i7 11700 processor with 8 cores (16 hardware threads), pinned to its base clock speed of 2.5 GHz
>
> — [arxiv.org/html/2506.06536v3](https://arxiv.org/html/2506.06536v3)

</details>
