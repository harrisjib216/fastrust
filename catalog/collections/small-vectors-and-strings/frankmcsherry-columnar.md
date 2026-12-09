# columnar (columnar containers and #[derive(Columnar)])

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Columnar containers (struct-of-arrays for tuples, enums, Vecs and Strings) that store String-heavy records about 21x faster than cloning them into a Vec, but no faster for plain integers.

| | |
|---|---|
| **Beats** | Pushing clones of the same records into a Vec<T> (Vec::push(record.clone())) |
| **Claimed result** | Pushing a record 1024 times: 1024 copies of a 10-byte String, clone into Vec 54,043,895.80 ns vs copy into columnar 2,546,083.40 ns; vec_u_s 57,849,700.00 vs 2,755,285.40 ns; u64 668,677.09 vs 693,802.61 ns; u32x2 683,007.81 vs 1,046,524.47 ns. That is about 21x faster for strings and nested vectors, level for u64 and 1.5x slower for (u32, u32) pairs (derived from page data). |
| **Workload** | For each type, push the same record 1024 times into a container cleared each iteration: a Vec<T> via clone, or a columnar container via push(&record); records range from () and u64 to Vec<String> and nested Vec<(u64, String)> |
| **Metric** | time per 1024 pushes (ns/iter) |
| **Toolchain** | cargo bench (version not stated) |
| **Measured** | 2024-09 |
| **Last commit** | 2026-10-29 |
| **Platforms** | Any Rust target; no_std supported |
| **Install** | cargo add columnar |
| **Links** | [repository](https://github.com/frankmcsherry/columnar) · [documentation](https://docs.rs/columnar) · [benchmark](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md) |

## Verdict

The README's benchmark copies records into a reused columnar container 21x faster than cloning them into a Vec when they hold Strings or nested Vecs, because the Vec side allocates every string again. For plain data it is level (u64) or 1.5x slower ((u32, u32) pairs), and the author lists lost locality and conversion cost as real downsides.

**Why tier C:** First-party libtest benchmark with public code; no hardware or rustc version.

## Use it when

- You buffer or ship large batches of records that contain strings, vectors or enums (for example in a dataflow system) and can work with borrowed views
- You want zero-copy serialization of such batches

## Skip it when

- Records are small plain-old-data, where the benchmark showed no gain or a loss
- You mutate records in place or need to resize inner lists

## How it is fast

A container for String or Vec<T> keeps one byte or element buffer plus an offsets array, so storing a record appends bytes to buffers that keep their capacity across clears instead of allocating a heap object per string, and the result can be borrowed or serialized without copying.

## What it costs

- Removes locality: fields of one record live in different buffers
- Limited in-place mutation (cannot change an enum variant or resize a list)

## Problems with the evidence

- The Vec side allocates every String afresh while the columnar side reuses buffers cleared between iterations, so the 21x is mostly allocation avoided
- Synthetic identical records; no hardware or toolchain stated
- The columnar crate itself dates from 2014; its derive crate, columnar_derive, was first published in October 2017

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> test option_clone     ... bench:   3,789,695.85 ns/iter (+/- 562,651.67) test option_copy      ... bench:   2,277,087.50 ns/iter (+/- 55,481.30) test string10_clone   ... bench:  54,043,895.80 ns/iter (+/- 678,803.32) test string10_copy    ... bench:   2,546,083.40 ns/iter (+/- 86,534.62)
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md)

> test u32x2_clone      ... bench:     683,007.81 ns/iter (+/- 114,579.60) test u32x2_copy       ... bench:   1,046,524.47 ns/iter (+/- 57,854.81) test u64_clone        ... bench:     668,677.09 ns/iter (+/- 158,279.31) test u64_copy         ... bench:     693,802.61 ns/iter (+/- 458,044.64)
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md)

> test vec_u_s_clone    ... bench:  57,849,700.00 ns/iter (+/- 1,467,152.48) test vec_u_s_copy     ... bench:   2,755,285.40 ns/iter (+/- 53,676.63)
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md)

> The `_clone` numbers amount to cloning the typed vector, as you might if you needed to store it in a `Vec`. The `_copy` numbers copy a reference into a columnar representation, also capturing the data but changing its layout.
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md)

> Columnar containers **may remove locality**.
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/README.md)

> fn string10_copy(bencher: &mut Bencher) { _bench_copy(bencher, vec![format!("grawwwwrr!"); 1024]); }
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/benches/bench.rs)

> arena.push(record.clone());
>
> — [github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d…](https://github.com/frankmcsherry/columnar/blob/c12a911b942f4615b325bc30ac1d61076686f55a/benches/bench.rs)

</details>
