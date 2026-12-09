# column (derive-based columnar Vec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> #[derive(Column)] struct-of-arrays storage that ran single-field loops over 64-byte structs 5.9x to 8.6x faster than a Vec of structs in its own benchmark.

| | |
|---|---|
| **Beats** | A plain Vec of 64-byte structs (array of structs), iterated field by field |
| **Claimed result** | 1 << 20 elements of a struct of eight 64-bit words: doubling one usize field, column 1,949,104 ns (4303 MB/s) vs Vec of structs 16,817,910 ns (498 MB/s); adding one f64 field of two inputs into a third, 5,495,641 ns (4579 MB/s) vs 32,581,004 ns (772 MB/s); the same with a bitmap filter, 13,178,990 vs 39,891,687 ns. That is 8.6x, 5.9x and 3.0x faster (derived from page data). |
| **Workload** | Loops over 1 << 20 (or 1 << 21 for the bitmap case) elements of a 64-byte struct (id: usize, val: f64, six padding words) that read or write only id or val |
| **Metric** | time per pass (ns/iter) and MB/s of touched fields |
| **Toolchain** | rustup run nightly cargo bench (version not stated) |
| **Measured** | 2017-10 |
| **Last commit** | 2017-10-27 |
| **Platforms** | Any Rust target (nightly at the time) |
| **Install** | cargo add column column_derive |
| **Links** | [repository](https://github.com/antiguru/column-rs) · [documentation](https://docs.rs/column) · [benchmark](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/README.md) |

## Verdict

For loops that touch one or two 8-byte fields of a 64-byte struct, the column layout was 8.6x faster (in-place doubling) and 5.9x faster (three-input add) than a Vec of structs, which matches the bandwidth saved. The author limits the claim to exactly that case and says the gain may vanish or reverse when all fields are read.

**Why tier C:** First-party libtest benchmark with public code; no hardware or rustc version stated (nightly).

## Use it when

- Hot loops over many wide structs read only one or two fields

## Skip it when

- Each pass touches most fields, where the author expects no gain or a loss
- You need a maintained crate: use soa_derive or soa-rs for the same layout

## How it is fast

The derive stores each field in its own Vec, so a loop that reads or writes one 8-byte field streams 8 bytes per element from memory instead of a whole 64-byte cache line.

## What it costs

- Accessing a whole element touches one cache line per field
- A derived container type instead of Vec<T>

## Problems with the evidence

- Best case by construction: the struct is padded to a full cache line and only one or two fields are touched
- No hardware or toolchain; 0.0.1 release from 2017, never updated
- Converting from a row Vec into columns costs time that the benchmark leaves out

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> test data_bitmap_column_add_assign   ... bench:  13,178,990 ns/iter (+/- 405,043) = 1909 MB/s test data_bitmap_vec_add_assign      ... bench:  39,891,687 ns/iter (+/- 714,537) = 630 MB/s test data_column                     ... bench:   1,949,104 ns/iter (+/- 79,882) = 4303 MB/s test data_column_add_assign          ... bench:   5,495,641 ns/iter (+/- 203,841) = 4579 MB/s test data_row             …
>
> — [github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c24…](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/README.md)

> Take the performance numbers with a grain of salt. The speedup from using a columnar representation originates from loading less and more dense data into memory.
>
> — [github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c24…](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/README.md)

> However, when all data is touched, i.e. all columns have to be loaded, the speedup may be negligible or even negative.
>
> — [github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c24…](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/README.md)

> // The data for the benchmark, consiting of 8x64b=512b which is a cache line on most architectures
>
> — [github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c24…](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/benches/columnar.rs)

> let size = 1 << 20;
>
> — [github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c24…](https://github.com/antiguru/column-rs/blob/1ca02ad7afcc5a083142405ad0d25c240c66e43b/benches/columnar.rs)

</details>
