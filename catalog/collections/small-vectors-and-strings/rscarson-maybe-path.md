# maybe_path (const-constructible Path wrapper)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> A Path wrapper that can be built in a const; its Cow<Path> replacement runs within a nanosecond of Cow either way, and the faster read-only type cannot own data.

| | |
|---|---|
| **Beats** | std::borrow::Cow<'_, Path> holding a borrowed Path |
| **Claimed result** | MaybePath vs Cow<Path>: read 798.20 ps vs 1.5002 ns, clone 811.02 ps vs 2.3745 ns. MaybePathBuf vs Cow<Path>: read 1.5958 ns vs 1.6596 ns, clone 3.8059 ns vs 3.2304 ns, AsRef x1000 2.1066 µs vs 3.2081 µs |
| **Workload** | Criterion microbenchmarks: dereferencing to &Path, cloning, and reading 1,000 paths into a Vec, for a short relative path |
| **Metric** | time per operation |
| **Measured** | 2024-12 |
| **Last commit** | 2025-04-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add maybe_path |
| **Links** | [repository](https://github.com/rscarson/maybe-path) · [documentation](https://docs.rs/maybe_path) · [benchmark](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/README.md) |

## Verdict

The read-only MaybePath read in 798.20 ps against 1.5002 ns for Cow<Path> and cloned in 811.02 ps against 2.3745 ns, but it is a borrowed, Copy-like type compared with an enum that can own. MaybePathBuf, the type actually meant to replace Cow<Path>, matched it on reads (1.5958 vs 1.6596 ns), was slower to clone (3.8059 vs 3.2304 ns) and faster over 1,000 reads (2.1066 vs 3.2081 µs). The differences are a nanosecond or less per operation.

**Why tier C:** First-party Criterion benchmarks in the repository (benches/vs_cow.rs), but no hardware, rustc version or date beyond the commit, and the timings are sub-nanosecond microbenchmarks.

## Use it when

- You need Path constants or statics built at compile time

## Skip it when

- You want speed: Cow<Path> is within a nanosecond for reads and faster to clone than MaybePathBuf
- You need owned, mutable paths, which MaybePath does not hold

## How it is fast

MaybePath stores a pointer, length and one-byte discriminant in a union rather than an enum, so dereferencing to Path is a field read without a match; this mostly matters because it lets a Path be built in a const or static, which Path::new cannot.

## What it costs

- A union with unchecked accessors (as_path_unchecked, as_str_unchecked) inside
- Another type to thread through APIs instead of &Path or Cow<Path>

## Problems with the evidence

- The MaybePath rows compare a borrow-only type with Cow, which can also own
- Sub-nanosecond Criterion results are close to measurement overhead and depend on inlining
- No hardware or toolchain given

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks show that `MaybePath` is faster than `Cow<Path>` for most operations:   - Read: `798.20 ps` vs `1.5002 ns` - Clone: `811.02 ps` vs `2.3745 ns`
>
> — [github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775…](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/README.md)

> - Read: `1.5958 ns` vs `1.6596 ns` - Clone: `3.8059 ns` vs `3.2304 ns` - AsRef x1000: `2.1066 µs` vs `3.2081 µs`
>
> — [github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775…](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/README.md)

> A Near-Zero-Overhead read-only `Path` wrapper that can also hold a `str`.   The primary usecase is static initialization of a `Path` at compile-time.
>
> — [github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775…](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/README.md)

> This implementation uses a union internally, since this method yields significant performance gains over using an enum.
>
> — [github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775…](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/README.md)

> fn cow_path_read_many<'a>(paths: &'a Vec<Cow<'a, Path>>) -> Vec<&'a Path> {
>
> — [github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775…](https://github.com/rscarson/maybe-path/blob/5f6e56b8b2cc4bc724f53634f5ac775a234cf384/benches/vs_cow.rs)

</details>
