# std branchless ASCII case conversion, make_ascii_lowercase and friends (Rust 1.35)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.35, std's ASCII case conversion uses a branchless bit trick instead of a lookup table, which LLVM vectorizes: about 5x faster on a 6.8 kB string.

| | |
|---|---|
| **Beats** | u8::to_ascii_uppercase and to_ascii_lowercase before Rust 1.35, which looked each byte up in a 256-entry table (and the slice and str make_ascii_* methods that call them) |
| **Claimed result** | Lowercasing a copy of a string, lookup table (old) vs mask_shifted_bool_match_range (shipped): 6830 bytes 339 ns vs 1,766 ns (20619 MB/s vs 3958 MB/s); 32 bytes 16 ns vs 24 ns; 7 bytes 19 ns vs 16 ns. Each figure includes allocating the copy (alloc_only: 112 ns, 15 ns, 14 ns). Release notes: up to 4× faster. |
| **Workload** | libcore ascii benches: copy a string of 6,830, 32 or 7 bytes into a new buffer and lowercase it in place with each candidate algorithm; libtest #[bench]. |
| **Metric** | time per call; throughput (MB/s) |
| **Hardware** | Intel Core i7-7700K |
| **OS** | Linux x86_64 |
| **Toolchain** | ./x.py bench src/libcore on the PR branch (March 2019); flags not stated |
| **Measured** | 2019-03 |
| **Platforms** | All targets |
| **Install** | built into std since 1.35 |
| **Links** | [documentation](https://doc.rust-lang.org/std/primitive.slice.html#method.make_ascii_lowercase) · [benchmark](https://github.com/rust-lang/rust/pull/59283) |

## Verdict

On a 6,830-byte string, the replacement for the lookup table converted a buffer in 339 ns instead of 1,766 ns on an i7-7700K, because the branchless arithmetic form lets LLVM auto-vectorize the loop; the release notes call it up to 4x faster, and the PR title says more than 4x. On a 32-byte string the gain was 24 to 16 ns, and on a 7-byte string it was 3 ns slower. The arithmetic form is still what core uses today, so long ASCII case conversions keep this speed by default.

**Why tier C:** The change's author running a libcore benchmark that compares many candidate implementations, with the CPU and OS stated; the benchmark code is in the PR's commits rather than a standalone repository, and the toolchain is not given.

## Use it when

- Already the default for u8, char, [u8] and str to_ascii_* and make_ascii_* methods; no code change needed
- Lowercasing or uppercasing ASCII buffers of more than a few dozen bytes, such as header names, identifiers or keys

## Skip it when

- Very short strings, where the PR measured no gain (32 bytes) or a 3 ns loss (7 bytes) and allocation dominates
- Unicode case mapping: str::to_lowercase and to_uppercase are a different code path

## How it is fast

to_ascii_lowercase now ORs in the 0x20 bit when the byte is in 'A'..='Z' (computed as a 0-or-1 bool times the mask), and to_ascii_uppercase XORs it out for 'a'..='z'. With no table load and no branch per byte, LLVM auto-vectorizes loops such as [u8]::make_ascii_lowercase into SIMD compares and ORs, while a table lookup per byte cannot be vectorized.

## What it costs

- None for callers; the arithmetic version is also smaller than a 256-byte table per direction

## Problems with the evidence

- One run of a microbenchmark on one CPU in 2019; every figure includes allocating the output copy, which is most of the time for the short strings
- The 4x headline comes from the long string; per-byte work for short strings did not improve
- The libcore row in the same table, which measured an intermediate version of the PR, ran at 367 ns on the long string; the shipped variant is the mask_shifted_bool_match_range row

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> Make ASCII case conversions more than 4× faster
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> Benchmark results on Linux x64 with Intel i7-7700K
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> lookup has code (effectively) identical to that before this PR, and branchless mask_shifted_bool_match_range after this PR.
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> This is because LLVM auto-vectorizes the latter
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> 6830 bytes string:
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> 32 bytes string:
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> 7 bytes string:
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> alloc_only                          ... bench:    112 ns/iter (+/- 0) = 62410 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> lookup_table                        ... bench:  1,766 ns/iter (+/- 11) = 3958 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> libcore                             ... bench:    367 ns/iter (+/- 1) = 19046 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> mask_shifted_bool_match_range       ... bench:    339 ns/iter (+/- 1) = 20619 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> alloc_only                          ... bench:     15 ns/iter (+/- 0) = 2133 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> lookup_table                        ... bench:     24 ns/iter (+/- 4) = 1333 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> mask_shifted_bool_match_range       ... bench:     16 ns/iter (+/- 0) = 2000 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> alloc_only                          ... bench:     14 ns/iter (+/- 0) = 500 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> lookup_table                        ... bench:     16 ns/iter (+/- 0) = 437 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> mask_shifted_bool_match_range       ... bench:     19 ns/iter (+/- 0) = 368 MB/s
>
> — [github.com/rust-lang/rust/pull/59283](https://github.com/rust-lang/rust/pull/59283)

> [In place ASCII case conversions are now up to 4× faster.][59283]
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> ASCII_LOWERCASE_MAP[*self as usize]
>
> — [github.com/rust-lang/rust/blob/91856ed52c58aa5ba66a015354d1cc69e977…](https://github.com/rust-lang/rust/blob/91856ed52c58aa5ba66a015354d1cc69e9779bdf/src/libcore/num/mod.rs)

> *self | (self.is_ascii_uppercase() as u8 * ASCII_CASE_MASK)
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/core/src/num/mod.rs)

</details>
