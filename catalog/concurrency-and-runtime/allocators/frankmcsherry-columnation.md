# Columnation (columnar arena for owned Rust types, against cloning into a Vec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Arena that stores owned Strings and Vecs in a few big regions; refilling it is 7-23x faster than cloning nested records into a Vec.

| | |
|---|---|
| **Beats** | Cloning each record into a reused Vec<T>, so every String/Vec inside a record is a fresh heap allocation from the system allocator |
| **Claimed result** | 1024 records per iteration, copy vs clone: string10 4,654,702 ns vs 108,914,118 ns; u64 234,412 vs 1,951,842 ns; vec_u_vn_s 8,580,739 vs 134,171,625 ns; empty 3,103 vs 835 ns (copy slower); README example 21ms versus 198ms |
| **Workload** | Pushing 1,024 copies of records holding about a thousand inner allocations (strings, nested vectors, tuples) into a container that is cleared and refilled each iteration |
| **Metric** | ns per iteration (libtest bench) |
| **Toolchain** | nightly Rust (libtest bench) |
| **Last commit** | 2026-10-15 |
| **Platforms** | Any Rust target |
| **Install** | cargo add columnation |
| **Links** | [repository](https://github.com/frankmcsherry/columnation) · [documentation](https://docs.rs/columnation) · [benchmark](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md) |

## Verdict

Copying 1,024 nested records into a ColumnStack ran 7-23x faster than cloning them into a Vec in the README's bench run (e.g. string10 4,654,702 ns vs 108,914,118 ns per 1,024 copies; u64 234,412 vs 1,951,842 ns), and the README's own example measures 21 ms vs 198 ms (ratios derived from page data). The author is explicit about why: the region keeps and reuses all of its large allocations across iterations, while the Vec side frees and re-allocates every inner String and Vec, so this is allocation reuse rather than faster copying, and the trivial empty-record case is about 3.7x slower. The numbers are from an old nightly `cargo bench` run on an unnamed machine, and the crate presents unsafe, possibly unsound code behind a safe-looking API.

**Why tier C:** First-party; the libtest benchmarks are in the repository, but no hardware, toolchain or date is given for the printed results.

## Use it when

- Batches of records with many small inner allocations that are built, read immutably, and cleared repeatedly, as in differential dataflow

## Skip it when

- You need to mutate or move records after copying them in
- You cannot accept unsafe code that may be unsound; the README suggests columnar or flatcontainer

## How it is fast

Copies each record's inner allocations into a few large typed regions and rewrites the record's pointers to them, so refilling a cleared stack reuses memory instead of calling malloc per String or Vec.

## What it costs

- Records are only available through shared references

## Problems with the evidence

- Gain comes from reusing allocations across iterations
- Old benchmark run, no hardware stated
- The README warns the crate may be unsound

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> // The copying above is substantially faster than cloning the // data, 21ms versus 198ms, when cloned like so:
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> test empty_clone      ... bench:         835 ns/iter (+/- 114) test empty_copy       ... bench:       3,103 ns/iter (+/- 346) test string10_clone   ... bench: 108,914,118 ns/iter (+/- 7,864,343) test string10_copy    ... bench:   4,654,702 ns/iter (+/- 312,409)
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> test u64_clone        ... bench:   1,951,842 ns/iter (+/- 129,288) test u64_copy         ... bench:     234,412 ns/iter (+/- 25,186)
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> test vec_u_vn_s_clone ... bench: 134,171,625 ns/iter (+/- 18,599,137) test vec_u_vn_s_copy  ... bench:   8,580,739 ns/iter (+/- 451,180)
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> This makes some sense, as we are able to re-use all of the allocations across runs in the `_copy` case and only the vector's spine in the `_clone` case
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> Columnation presents unsafe code as if it were safe, which means it has the potential to be unsound.
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/README.md)

> bencher.iter(|| {         arena.clear();         for _ in 0 .. 1024 {             arena.push(record.clone());
>
> — [github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c467…](https://github.com/frankmcsherry/columnation/blob/fdcc45de463c1b26c7f67c4675746d9fc0a1a071/benches/bench.rs)

</details>
