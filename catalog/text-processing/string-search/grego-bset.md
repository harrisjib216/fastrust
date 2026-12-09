# bset (const byte and ASCII sets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Const-constructible byte and ASCII sets packed as bitmasks; the stacked byte-set variant beat std's is_ascii_* by 1.7-2.5x in a 2021 run, while the plain ASCII set was slower than std for letters.

| | |
|---|---|
| **Beats** | u8::is_ascii_* methods and match on byte ranges (std) |
| **Claimed result** | Per 1 KiB of random bytes: alphanumeric byte stack 620 ns vs is_ascii_alphanumeric 1,574 ns; lowercase byte stack 451 ns vs is_ascii_lowercase 752 ns; URI reserved byte stack 610 ns vs match 1,294 ns; but letter ascii set 1,027 ns vs is_ascii_alphabetic 820 ns and lowercase ascii set 1,197 ns vs 752 ns |
| **Workload** | Count bytes of a 1024-byte random buffer that belong to a set (lowercase, alphabetic, alphanumeric, URI reserved) |
| **Metric** | ns per iteration (libtest #[bench]) |
| **Toolchain** | nightly (libtest #[bench]); version not stated |
| **Last commit** | 2021-03-14 |
| **Platforms** | no_std; any Rust target |
| **Install** | cargo add bset |
| **Links** | [repository](https://github.com/grego/bset) · [documentation](https://docs.rs/bset) · [benchmark](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md) |

## Verdict

The 2021 nightly #[bench] results have the stacked byte set testing alphanumerics in 620 ns per 1 KiB against 1,574 ns for is_ascii_alphanumeric, and lowercase in 451 ns against 752 ns. But the plain ASCII set, the variant most people would pick, is slower than std for letters (1,027 vs 820 ns) and lowercase (1,197 vs 752 ns), and the README's 'consistently outperforms' applies only to the stacked byte version. The numbers are from one undated run with no hardware or compiler, on random bytes rather than text. The crate has had no commit since March 2021, and LLVM's vectorisation of simple range checks has improved since, so the std side may have closed the gap.

**Why tier C:** Runnable nightly #[bench] code in the repository; no hardware, toolchain or date; first-party.

## Use it when

- Custom byte classes (URI reserved, delimiters) that std has no method for
- Several classes tested on the same bytes, where a stack shares one table

## Skip it when

- Standard ASCII classes: is_ascii_* is as fast or faster for letters and lowercase in the crate's own numbers
- You need maintained code

## How it is fast

Membership is one table load and a bit test (up to eight sets share one 256-byte table in a stack), replacing chains of range comparisons.

## What it costs

- A ByteStack costs 256 bytes versus 32 for a single ByteSet

## Problems with the evidence

- Random-byte input, one undated nightly run, no hardware
- Plain AsciiSet loses to std in two of the four classes
- Unmaintained since March 2021

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Stacked full byte set version consistently outperforms both `match`ing and `std` `is_ascii_*` functions. For some simple sets, the set version can be a bit slower.
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test alnum_byte_stack       ... bench:         620 ns/iter (+/- 33) = 1651 MB/s test alnum_is_alnum         ... bench:       1,574 ns/iter (+/- 70) = 650 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test letter_ascii_set       ... bench:       1,027 ns/iter (+/- 42) = 997 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test letter_is_alphabetic   ... bench:         820 ns/iter (+/- 42) = 1248 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test lowercase_ascii_set    ... bench:       1,197 ns/iter (+/- 52) = 855 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test lowercase_byte_stack   ... bench:         451 ns/iter (+/- 14) = 2270 MB/s test lowercase_is_lowercase ... bench:         752 ns/iter (+/- 33) = 1361 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> test uri_byte_stack         ... bench:         610 ns/iter (+/- 35) = 1678 MB/s test uri_match              ... bench:       1,294 ns/iter (+/- 45) = 791 MB/s
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/README.md)

> let mut input = [0_u8; SAMPLE_SIZE];     thread_rng().fill(&mut input);
>
> — [github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8…](https://github.com/grego/bset/blob/9ef793321b22d6793ab6eab47f762f97279f30f8/benches/main.rs)

</details>
