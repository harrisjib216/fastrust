# ofilter (Bloom filters, including thread-safe and streaming)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Bloom filter crate with thread-safe and streaming (aging) variants, about 2.9x faster than bloomfilter 1.0 per insert-and-check in a one-off snapshot.

| | |
|---|---|
| **Beats** | The bloomfilter crate (1.0.x at the time) and the bloom crate, each sized for 100,000 items at a 1% false-positive rate |
| **Claimed result** | set + check of one isize, filter sized for CAPACITY items at 1% FP: ofilter Bloom 81 ns/iter, SyncBloom 101 ns/iter vs bloomfilter 232 ns/iter, bloom 287 ns/iter, std HashSet 199 ns/iter |
| **Workload** | Insert then query one sequential isize per iteration into a filter sized for 100,000 items |
| **Metric** | time per iteration (libtest bench, ns/iter) |
| **Hardware** | unnamed CI runner |
| **Toolchain** | nightly libtest #[bench] |
| **Measured** | 2023-01-17 |
| **Last commit** | 2024-03-17 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ofilter |
| **Links** | [repository](https://gitlab.com/liberecofr/ofilter) · [documentation](https://docs.rs/ofilter) · [benchmark](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md) |

## Verdict

One libtest snapshot shows ofilter's Bloom at 81 ns/iter per set-and-check vs 232 ns/iter for bloomfilter, but the author calls it 'a random snapshot', the win comes partly from using 2 hash functions and roughly twice the bits of an optimal filter, and the baseline is bloomfilter 1.0 from January 2023, since rewritten through 3.x.

**Why tier C:** First-party; the bench crate is public, but the numbers are from an unnamed CI machine.

## Use it when

- You want a ready-made thread-safe or self-aging (streaming) Bloom filter and can spare memory

## Skip it when

- Memory is the constraint: the default sizing trades bits for fewer hashes
- You need a current comparison: bloomfilter 3.x and newer filters were not measured

## How it is fast

By default it uses only 2 hash functions and compensates with a larger bit array, so each operation touches 2 bits instead of the 7 an optimally sized 1% filter would probe.

## What it costs

- About 19 bits per item at 1% FP with 2 hashes, versus about 9.6 for an optimal filter (derived from page data)

## Problems with the evidence

- Self-described random CI snapshot, January 2023, unknown hardware
- Baseline is bloomfilter 1.0; the crate is now at 3.x
- SipHash is fixed as the hash function and cannot be replaced

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> test tests::bench_extern_crate_bloom       ... bench:         287 ns/iter (+/- 37)
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> test tests::bench_extern_crate_bloomfilter ... bench:         232 ns/iter (+/- 7)
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> test tests::bench_ofilter_bloom            ... bench:          81 ns/iter (+/- 5)
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> test tests::bench_ofilter_sync_bloom       ... bench:         101 ns/iter (+/- 1)
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> test tests::bench_standard_hashset         ... bench:         199 ns/iter (+/- 54)
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> This is not the result of extensive, thorough benchmarking, just a random snapshot at some point in development history.
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/README.md)

> const CAPACITY: usize = 100_000;
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/bench/src/lib.rs)

> let params = Params::with_nb_items_and_fp_rate(CAPACITY, 0.01);
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/bench/src/lib.rs)

> assert_eq!("{ nb_hash: 2, bit_len: 1899, nb_items: 100, fp_rate: 0.009992, predict: false }", format!("{}", p));
>
> — [gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb…](https://gitlab.com/liberecofr/ofilter/-/raw/9dc87efea80131aa7a66fbf17f863fb7907f1f48/src/params.rs)

</details>
