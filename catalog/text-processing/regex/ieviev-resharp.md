# resharp (RE#, derivative-based regex engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Derivative-based regex engine with intersection, complement and lookarounds; the author measures it ahead of regex on many workloads, but it has no captures and compiles slower.

| | |
|---|---|
| **Beats** | regex 1.13.1 (find_iter and is_match) in the README's criterion run; regex 1.12.2 in the author's rebar fork |
| **Claimed result** | README (resharp 0.8.0 development tree vs regex 1.13.1, AMD Ryzen 7 5800X, 1 MiB haystack): \s+ 374.28 MiB/s vs 148.93 MiB/s; .* 2.3 GiB/s vs 180.81 MiB/s; [A-Z] 2.03 GiB/s vs 412.46 MiB/s; slower on the literal test (12.92 GiB/s vs 18.04 GiB/s) and on \d+\.\d+\.\d+ (2.21 GiB/s vs 3.09 GiB/s); is_match on ^$ 2.8 ns vs 20.31 ns, the email validator 41.83 ns vs 42.53 ns. Author's rebar fork (resharp 0.8.0 vs regex 1.12.2, lower is better): search geometric mean 1.08 over 28 benchmarks vs 1.81 over 38; compile geometric mean 2.52 over 6 vs 1.01 over 14. Per benchmark: literal sherlock-en 44.5 GB/s vs 33.4 GB/s; words all-russian 181.8 MB/s vs 16.5 MB/s; quadratic largest input 56.3 MB/s vs 1532.7 KB/s; cloud-flare-redos simplified-long 25.2 GB/s vs 84.7 GB/s (slower). Blog post: case-insensitive dictionary 505 MiB/s vs 0.03 MiB/s (16,833x). |
| **Workload** | README: find_all (resharp) against find_iter (regex) over a 1 MiB haystack built by repeating 19 short lines, for 19 of the patterns most used by crates.io dependents of regex, plus is_match on six short validation inputs. rebar fork: the curated rebar suite restricted to benchmarks RE# supports (count, count-spans and grep models). |
| **Metric** | throughput; latency for is_match |
| **Hardware** | AMD Ryzen 7 5800X (README run); not stated for the rebar fork or the blog post |
| **Toolchain** | README run: release profile with lto = true, codegen-units = 1, opt-level = 3; rebar engine built with lto = "fat", codegen-units = 1; rustc version not stated |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-06 |
| **Platforms** | All Rust targets; SIMD prefix search on x86_64 (AVX2), aarch64 (NEON) and wasm32 (simd128) |
| **Install** | cargo add resharp |
| **Links** | [repository](https://github.com/ieviev/resharp) · [documentation](https://docs.rs/resharp) · [benchmark](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md) |

## Verdict

The author's numbers show RE# ahead of regex on many workloads: 2.5x on \s+ and about 13x on .* over a 1 MiB haystack, and a rebar search geometric mean of 1.08 against 1.81, with its largest wins where regex's lazy DFA gives up (case-insensitive dictionaries, Unicode words, quadratic inputs). But every number is first-party, the upstream rebar does not include it, the rebar comparison covers only the 28 benchmarks RE# can run (no captures or single-match find), it uses leftmost-longest semantics, regex still wins some workloads (cloud-flare-redos simplified-long 84.7 vs 25.2 GB/s), and building a regex is slower (compile geometric mean 2.52 vs 1.01).

**Why tier A:** The README run is reproducible: public criterion code (examples/popular-crates.rs), the CPU, and a release profile with LTO and codegen-units = 1 in the workspace Cargo.toml; the rustc version is not stated. Everything, including the rebar fork, was measured by the crate's author.

## Use it when

- You need intersection, complement or lookarounds with a linear-time guarantee; fancy-regex backtracks on the same lookaround patterns (7.72 GiB/s vs 38.91 MiB/s on one README pattern)
- Case-insensitive dictionaries or large alternations, where regex falls back to its NFA (505 MiB/s vs 0.03 MiB/s in the author's blog post)
- Unicode word classes on non-ASCII text: rebar's words/all-russian ran at 181.8 MB/s vs 16.5 MB/s

## Skip it when

- You need capture groups or the first match only: RE# offers is_match and find_all, with captures behind an experimental feature
- Your patterns rely on leftmost-first (Perl) semantics or lazy quantifiers: RE# is leftmost-longest and rejects *? and +?
- Programs that build many regexes and run each briefly: compile geometric mean 2.52 vs 1.01 for regex, and the dictionary pattern took 35.92ms vs 9.89ms to build

## How it is fast

It compiles patterns with symbolic Brzozowski-style derivatives into a lazily built DFA whose states can represent intersection, complement and lookarounds, so none of them needs backtracking. Case-insensitivity is folded into the DFA, so it does not fall back to an NFA where regex's lazy DFA exhausts its cache. Matches are found with forward and reverse DFA passes, and literal prefixes are skipped to with SIMD byte search before the DFA runs. State IDs are 16 bits to keep transition tables in cache.

## What it costs

- Large unions cost memory for DFA states, and exceeding capacity or lookahead limits returns an error rather than falling back to a slower engine
- find_all returns a Vec of all matches rather than an iterator
- Different syntax for some constructs: a bare _ matches any byte, so literal underscores must be escaped
- unsafe SIMD code for prefix search

## Problems with the evidence

- Every number comes from the crate's author; BurntSushi's upstream rebar does not include RE#
- The README haystack is 19 lines repeated to 1 MiB, which keeps a lazy DFA's working set tiny
- Leftmost-longest matching means the engines do not always find the same matches; rebar's counts differ slightly on some benchmarks
- The rebar geometric means cover different benchmark sets: RE# skips the capture-based ones (ruff-noqa, lexer-veryl, unicode-character-data, unstructured-to-json, noseyparker), and no hardware is stated for that run
- The blog figures are from an earlier release; the author has since said the two literal workloads it lost are now within noise of regex
- 0.x crate with releases every few weeks, so results move quickly

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-08</summary>

> On standard patterns RE# matches [`regex`](https://crates.io/crates/regex) throughput.
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> CPU: AMD Ryzen 7 5800X 8-Core Processor
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `\s+` | **374.28 MiB/s (1.00x)** | 148.93 MiB/s (2.51x) | 133.58 MiB/s (2.80x) | 160.68 MiB/s (2.33x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `.*` | **2.3 GiB/s (1.00x)** | 180.81 MiB/s (13.02x) | 178.09 MiB/s (13.22x) | 798.55 MiB/s (2.95x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `[A-Z]` | **2.03 GiB/s (1.00x)** | 412.46 MiB/s (5.05x) | 383.75 MiB/s (5.42x) | 1.15 GiB/s (1.77x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `test` | 12.92 GiB/s (1.40x) | **18.04 GiB/s (1.00x)** | 14.36 GiB/s (1.26x) | 6.14 GiB/s (2.94x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `\d+\.\d+\.\d+` | 2.21 GiB/s (1.40x) | **3.09 GiB/s (1.00x)** | 2.96 GiB/s (1.04x) | 399 MiB/s (7.94x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `^$` | **2.8 ns (1.00x)** | 20.31 ns (7.24x) | 14.59 ns (5.20x) | 19.05 ns (6.80x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9....` | 41.83 ns (1.16x) | 42.53 ns (1.18x) | 39.05 ns (1.08x) | **36.13 ns (1.00x)** |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> | `(?<!_)deleted_at(?!_)` \* | **7.72 GiB/s (1.00x)** | 38.91 MiB/s (203.23x) | 6.34 GiB/s (1.22x) |
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> RE# supports `is_match` and `find_all`. No single-match `find`/`captures`, apart from a few special cases like `find_anchored`.
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> **Leftmost-longest, not leftmost-first.** `y|yes` on `"yes"` matches `yes`. Branch order is irrelevant.
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> fail-loud behavior: capacity / lookahead overflow returns `Err` instead of silently degrading
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/README.md)

> [profile.release] opt-level = 3 lto = true codegen-units = 1
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/Cargo.toml)

> name = "regex" version = "1.13.1"
>
> — [github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bc…](https://github.com/ieviev/resharp/blob/ea15b4554a9c14de5f9c8f27accf9c8b46bcd97d/Cargo.lock)

> | resharp | 0.8.0 | 1.08 | 28 |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 1.12.2 | 1.81 | 38 |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 1.12.2 | 1.01 | 14 |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | 0.8.0 | 2.52 | 6 |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | **44.5 GB/s** | **14.2 GB/s** | **44.7 GB/s** | **13.8 GB/s** | **64.6 GB/s** |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 33.4 GB/s | 9.7 GB/s | 32.8 GB/s | 7.8 GB/s | 43.6 GB/s |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | **121.5 MB/s** | **181.8 MB/s** | 643.7 MB/s | **505.3 MB/s** |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 87.2 MB/s | 16.5 MB/s | **732.6 MB/s** | 27.6 MB/s |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | **53.0 MB/s** | **54.8 MB/s** | **56.3 MB/s** |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 12.6 MB/s | 6.9 MB/s | 1532.7 KB/s |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | **1020.4 MB/s** | 1080.8 MB/s | 25.2 GB/s |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 463.8 MB/s | **1389.6 MB/s** | **84.7 GB/s** |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | resharp | **649.9 MB/s** | - | 35.92ms | - |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> | rust/regex | 639.5 MB/s | **171.6 MB/s** | **9.89ms** | **17.38ms** |
>
> — [github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe20…](https://github.com/ieviev/rebar/blob/f6e6f569cc847c16eb654d8349ca8fcb28fe2012/README.md)

> dictionary (?i) 505 MiB/s 0.03 MiB/s 0.03 MiB/s 16,833x faster
>
> — [iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/](https://iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/)

> update: since publishing this post, both literal performance gaps above have closed.
>
> — [iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/](https://iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/)

> the core ideas are the same (minterms, lazy DFA, bidirectional matching)
>
> — [iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/](https://iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/)

> the engine skips over most of the input with SIMD-accelerated byte search and only runs the DFA when something interesting shows up.
>
> — [iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/](https://iev.ee/blog/symbolic-derivatives-and-the-rust-rewrite-of-resharp/)

</details>
