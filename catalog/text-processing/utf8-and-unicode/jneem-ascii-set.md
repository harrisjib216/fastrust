# ascii_set

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense` · 🔴 abandoned

> 128-bit bitmask for ASCII character-class membership; faster than std's Unicode char methods only for sets of three or more ranges in its 2015 benchmark.

| | |
|---|---|
| **Beats** | std's char::is_alphanumeric, is_alphabetic and is_lowercase, and a match on character ranges |
| **Claimed result** | Alphanumeric set: 2,962 ns/iter (345 MB/s) vs 3,763 ns for char::is_alphanumeric and 4,043 ns for a match. Letters: 4,132 vs 3,421 ns (is_alphabetic) and 3,406 ns (match). Lowercase: 6,077 vs 5,660 ns (is_lowercase) and 5,257 ns (match) |
| **Workload** | Testing membership of random alphanumeric ASCII characters in three sets (alphanumeric, letters, lowercase) |
| **Metric** | time per iteration (ns/iter) and MB/s |
| **Toolchain** | Nightly rustc of September 2015 (version not stated) |
| **Measured** | 2015-09 |
| **Last commit** | 2015-09-16 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add ascii_set (0.1.0, September 2015) |
| **Links** | [repository](https://github.com/jneem/ascii-set) · [documentation](https://docs.rs/ascii_set) · [benchmark](https://github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81ac698b/README.md) |

## Verdict

The author's own table shows the 128-bit bitmask winning only for the three-range alphanumeric set (1.27x over char::is_alphanumeric, 1.37x over a match) and losing by 7-21% for letters and lowercase. The std methods it was measured against are the Unicode-aware char methods; since Rust 1.24 std has u8/char::is_ascii_alphanumeric and friends, which were not compared. The crate has had one release, in 2015.

**Why tier C:** First-party cargo bench output with benchmark code in the repository; no hardware or compiler version.

## Use it when

- You test membership in an arbitrary ASCII set (punctuation lists, custom token classes) that a few range checks can't express.

## Skip it when

- The set is a standard class: u8::is_ascii_alphanumeric and the other is_ascii_* methods are in std.
- The set is one or two ranges: a match or comparison was as fast or faster in the author's own table.

## How it is fast

The set is two u64 masks; membership is a compare to pick the mask, a shift and an AND, with no branches per range. Simple ranges compile to one or two comparisons anyway, which is why it loses on them.

## What it costs

- ASCII only: anything at or above 128 is never in the set.

## Problems with the evidence

- The comparison is with Unicode-aware char methods, which do more work than an ASCII-only test; std's is_ascii_* methods were not available then and weren't measured.
- The random input contained only alphanumeric characters, which favours branch prediction in all three methods.
- 2015 nightly, no hardware stated.

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> The benchmarks show that `ascii_set` is not always the most efficient implementation of character membership testing. When the set is very simple (e.g. just a range, or the union of two ranges) then other methods are slightly better. Once we get to the union of three ranges, however, then `ascii_set` is faster.
>
> — [github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81a…](https://github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81ac698b/README.md)

> test alnum_ascii_set        ... bench:       2,962 ns/iter (+/- 152) = 345 MB/s test alnum_is_alnum         ... bench:       3,763 ns/iter (+/- 490) = 272 MB/s test alnum_match            ... bench:       4,043 ns/iter (+/- 414) = 253 MB/s test letter_ascii_set       ... bench:       4,132 ns/iter (+/- 381) = 247 MB/s test letter_is_alphabetic   ... bench:       3,421 ns/iter (+/- 486) = 299 MB/s …
>
> — [github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81a…](https://github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81ac698b/README.md)

> This is implemented as a bitset, and will therefore always use 16 bytes, no matter how many /// characters the set contains.
>
> — [github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81a…](https://github.com/jneem/ascii-set/blob/e8ced657c92807959d12168cf6f9848c81ac698b/src/lib.rs)

</details>
