# std str::from_utf8 word-at-a-time ASCII fast path (Rust 1.7)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Since Rust 1.7, std's UTF-8 validation skips ASCII runs two machine words at a time: 7-14x faster on ASCII input, unchanged on Japanese text.

| | |
|---|---|
| **Beats** | std::str::from_utf8 before Rust 1.7, which pulled one byte at a time from a slice iterator and checked each code point, with no shortcut for runs of ASCII |
| **Claimed result** | Pure ASCII, 2.5 kB: 140 ns vs 1,932 ns (18221 MB/s vs 1320 MB/s); enwik8, 100 MB of English Wikipedia XML: 7000 MB/s vs 1000 MB/s; dewik10, 10 MB of German Wikipedia XML: 1740 MB/s vs 891 MB/s; Cyrillic text with ASCII spaces: 511 MB/s vs 468 MB/s; jawik10, 10 MB of Japanese Wikipedia XML: 340 MB/s both. Release notes: faster by a factor of between 7 and 14x for ASCII input. |
| **Workload** | str::from_utf8 on five inputs: 2.5 kB of ASCII, 5 kB of Cyrillic with ASCII spaces, and 10 MB or 100 MB slices of the German, English and Japanese Wikipedia XML dumps; libtest #[bench] loops. |
| **Metric** | throughput (MB/s); time per call |
| **Hardware** | x86-64 Sandy Bridge (model not stated) |
| **Toolchain** | Rust nightly with the PR vs without it (January 2016), -C opt-level=3 |
| **Measured** | 2016-01 |
| **Platforms** | All targets (portable code, no SIMD intrinsics) |
| **Install** | built into std since 1.7 |
| **Links** | [documentation](https://doc.rust-lang.org/std/str/fn.from_utf8.html) · [benchmark](https://github.com/rust-lang/rust/pull/30740) |

## Verdict

The pull request's benchmarks show UTF-8 validation of pure ASCII going from 1,932 ns to 140 ns on a 2.5 kB input and from 1000 MB/s to 7000 MB/s on the 100 MB enwik8 Wikipedia dump, while Japanese text, which has almost no ASCII runs, stayed at 340 MB/s. The release notes' 7-14x for ASCII input matches that data. The same two-words-at-a-time ASCII skip is still in core's validator today, so the gain is part of every String::from_utf8 and str::from_utf8 call.

**Why tier C:** The change's authors measuring their own change: the CPU generation (Sandy Bridge) and -C opt-level=3 are stated, but the CPU model is not and no benchmark code is linked; one table of results from 2016.

## Use it when

- Already the default for str::from_utf8, String::from_utf8 and everything built on them; no code change needed
- Mostly-ASCII input such as source code, logs, JSON and English text, where the fast path covers most bytes

## Skip it when

- Validation is hot on large or mostly non-ASCII input: core cannot use runtime SIMD detection, and the simdutf8 crate claims up to 23 times faster than std on valid non-ASCII text (see that record)
- Text in scripts with few ASCII bytes (CJK, for example), where this change gave no speedup

## How it is fast

When the validator meets an ASCII byte at a word-aligned position, it reads two usize words per iteration and tests them against a mask of the 0x80 bits, so 16 bytes of ASCII (on 64-bit targets) are accepted with two loads and two ANDs instead of 16 decode steps. It drops back to the byte-by-byte decoder at the first word containing a non-ASCII byte. The rewrite also switched from a slice iterator to indexed access whose bounds checks LLVM removes.

## What it costs

- Portable word-at-a-time code, not SIMD: on pure ASCII it is several times slower than SSE2 or AVX2 validators

## Problems with the evidence

- The numbers are from January 2016, on a Sandy Bridge CPU, against the iterator-based validator of the time; nothing in the PR has been re-measured since
- The fast path only starts at word-aligned positions, so short strings and text that alternates between ASCII and non-ASCII see little of it
- No benchmark code is linked from the PR description

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> Benchmark results suggest that on purely ASCII input, we can improve throughput (megabytes verified / second) by a factor of 13 to 14 (smallish input).
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> Benchmark results on x86-64 (Sandy Bridge) compiled with -C opt-level=3.
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> ascii is just ASCII (2.5 kB)
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_ascii_fast        ... bench:         140 ns/iter (+/- 4) = 18221 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_ascii_regular     ... bench:       1,932 ns/iter (+/- 19) = 1320 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_cyr_fast          ... bench:      10,025 ns/iter (+/- 245) = 511 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_cyr_regular       ... bench:      10,944 ns/iter (+/- 795) = 468 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_dewik10_fast      ... bench:   6,017,909 ns/iter (+/- 105,755) = 1740 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_dewik10_regular   ... bench:  11,669,493 ns/iter (+/- 264,045) = 891 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_enwik8_fast       ... bench:  14,085,692 ns/iter (+/- 1,643,316) = 7000 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_enwik8_regular    ... bench:  93,657,410 ns/iter (+/- 5,353,353) = 1000 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_jawik10_fast       ... bench:  29,154,073 ns/iter (+/- 4,659,534) = 340 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> test from_utf8_jawik10_regular   ... bench:  29,112,917 ns/iter (+/- 2,475,123) = 340 MB/s
>
> — [github.com/rust-lang/rust/pull/30740](https://github.com/rust-lang/rust/pull/30740)

> [Validating UTF-8 is faster by a factor of between 7 and 14x for ASCII input][1.7utf8].
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/RELEASES.md)

> fn run_utf8_validation_iterator(iter: &mut slice::Iter<u8>)
>
> — [github.com/rust-lang/rust/blob/c30b771ad9d44ab84f8c88b80c25fcfde243…](https://github.com/rust-lang/rust/blob/c30b771ad9d44ab84f8c88b80c25fcfde2433126/src/libcore/str/mod.rs)

> // When the pointer is aligned, read 2 words of data per iteration             // until we find a word containing a non-ascii byte.
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/core/src/str/validations.rs)

> let zv = contains_nonascii(*block.add(1));
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/core/src/str/validations.rs)

> x86-64: Up to 23 times faster than the std library on valid non-ASCII, up to four times faster on ASCII
>
> — [github.com/rusticstuff/simdutf8/blob/main/README.md](https://github.com/rusticstuff/simdutf8/blob/main/README.md)

</details>
