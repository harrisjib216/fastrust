# rsdict (compressed rank/select bitmap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Succinct data structures (rank/select, wavelet trees)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Compressed rank/select bitmap after Navarro and Providel; much faster select than binary search over succinct's Rank9 (29.9 us vs 255.8 us per 1,000 queries), with rank between Jacobson and Rank9.

| | |
|---|---|
| **Beats** | The succinct crate (succinct-rs): JacobsonRank and Rank9 for rank, BinSearchSelect over Rank9 for select |
| **Claimed result** | Batch of random queries on a random bitmap: rank 10.488 us (rsdict) vs 18.335 us (Jacobson) and 7.0768 us (Rank9); select1 29.918 us vs 255.84 us (Rank9 binary search); select0 37.505 us vs 231.54 us. That is about 1.75x faster rank than Jacobson, 0.67x of Rank9, and 8.6x faster select1 (derived from page data) |
| **Workload** | 1,000 random rank queries, and 1,000 select0/select1 queries, over a 1,000,000-bit random bitmap |
| **Metric** | Time per batch of 1,000 queries (Criterion) |
| **Hardware** | 2018 MacBook Pro |
| **OS** | macOS (implied by the machine) |
| **Toolchain** | -C target-cpu=native (rustc version not stated) |
| **Last commit** | 2024-04-15 |
| **Platforms** | Any Rust target; popcnt/SSSE3 paths on x86_64, optional nightly simd feature |
| **Install** | cargo add rsdict |
| **Links** | [repository](https://github.com/sujayakar/rsdict) · [documentation](https://docs.rs/rsdict) · [benchmark](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md) |

## Verdict

In the README's Criterion run 1,000 rank queries take 10.488 us against 18.335 us for succinct's Jacobson and 7.0768 us for its Rank9, as the text says: faster than Jacobson, slower than Rank9. Select is where rsdict wins: 29.918 us for 1,000 select1 calls against 255.84 us for binary search over Rank9, about 8.6x. The comparison is narrow. succinct has no constant-time select, it has been unmaintained since 2019, and newer crates such as sucds and vers-vecs offer constant-time select. The benchmark also drops the rank and select results without black_box, which is risky but applies to both sides.

**Why tier A:** Criterion benchmark in the repository, with the machine and the -C target-cpu=native flag stated; first-party.

## Use it when

- Select queries matter, for example mapping dense indices back to sparse positions
- You want a compressed bitmap with both rank and select

## Skip it when

- Rank-only workloads, where succinct's Rank9 was faster in the same run
- You can use newer succinct crates (sucds, vers-vecs) with constant-time select and active maintenance

## How it is fast

A port of the Go rsdic implementation: the bitmap is stored as enumerative-coded (RRR-style) small blocks with large-block rank samples, and the rank and select indices add about 28% over the raw bitmap. Sampled select positions let select start its scan at the right large block instead of binary-searching the rank directory; in-word rank uses popcnt and in-word select a tzcnt loop.

## What it costs

- Compressed blocks cost decoding work on each access compared with plain bitvectors
- Build-time binomial coefficient tables

## Problems with the evidence

- The baseline crate, succinct, is unmaintained and only offers binary-search select, so the select comparison is against its weakest point
- Rank and select results are not passed through black_box in the benchmark loop
- First-party run on a 2018 laptop; undated

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Here's some results from running the benchmark on my 2018 MacBook Pro with `-C target-cpu=native`.
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rsdict::rank            time:   [10.330 us 10.488 us 10.678 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> jacobson::rank          time:   [17.958 us 18.335 us 18.740 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rank9::rank             time:   [6.8907 us 7.0768 us 7.2940 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rsdict::select0         time:   [37.124 us 37.505 us 37.991 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rsdict::select1         time:   [29.782 us 29.918 us 30.067 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rank9::binsearch::select0                         time:   [229.64 us 231.54 us 233.87 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> rank9::binsearch::select1                         time:   [253.69 us 255.84 us 258.19 us]
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> So for rank queries, this implementation is faster than `succinct-rs`'s Jacobson and slightly slower than its Rank9.
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/README.md)

> for &ix in &indices {                 rank(&r, black_box(ix as u64));             }
>
> — [github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757…](https://github.com/sujayakar/rsdict/blob/3babab529171bc4bba2e70366a7a040757beb9fc/benches/rank_select.rs)

</details>
