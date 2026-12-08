# fast-glob (glob matching without a compile step)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Glob matcher with no compile step, from the oxc project; hundreds of times faster than compiling a globset per call, but not faster than a globset matcher compiled once.

| | |
|---|---|
| **Beats** | globset ^0.4.15, both Glob::new(..).compile_matcher() on every call and a matcher compiled once; also glob 0.3, glob-match 0.2.1 and wax 0.6.0 |
| **Claimed result** | Pattern some/**/n*d[k-m]e?txt against some/a/bigger/path/to/the/crazy/needle.txt, criterion median: fast-glob 84.548 ns; globset compiled per call 30.942 µs, compiled once 103.22 ns; glob compiled once 79.362 ns; glob-match 224.57 ns; wax compiled once 43.679 ns. Brace pattern some/**/{tob,crazy}/?*.{png,txt}: fast-glob 188.40 ns; globset compiled per call 38.684 µs, compiled once 103.35 ns; glob-match 383.12 ns; wax compiled once 43.764 ns. Against globset that is 366x and 205x with compilation, but 1.22x faster and 1.82x slower against a compiled matcher; the glob crate's compiled Pattern is 1.07x and wax's 1.94x and 4.3x faster than fast-glob (derived from page data) |
| **Workload** | Matching one glob pattern against one path, two patterns (a simple one with ** and a character class, and one with two brace groups); each library measured both parsing the pattern inside the timed loop and, where it has a compile step, with the pattern compiled beforehand. |
| **Metric** | time per match (criterion) |
| **Toolchain** | rust-toolchain.toml pinned 1.88.0 at the benchmark commit; default cargo bench profile |
| **Measured** | 2025-06-28 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target; no SIMD, no unsafe intrinsics; one dependency (arrayvec) |
| **Install** | cargo add fast-glob |
| **Links** | [repository](https://github.com/oxc-project/fast-glob) · [documentation](https://docs.rs/fast-glob) · [benchmark](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md) |

## Verdict

fast-glob is far faster than globset only when globset has to compile the pattern on every call (366x and 205x in the README). Against a globset matcher compiled once it is 1.22x faster on the simple pattern and 1.8x slower on the brace pattern, and the glob crate's and wax's compiled matchers beat it. The numbers are a June 2025 run of fast-glob 0.4.5; the matcher has been reworked through 1.1.2 since.

**Why tier C:** First-party criterion results in the README with the benchmark code in the repository and the toolchain pinned by rust-toolchain.toml (1.88.0 at the time), but no CPU or OS stated and no lockfile at that commit, so the globset version is not recorded.

## Use it when

- Patterns change per call or are used once or a few times, so compiling a globset or glob::Pattern would dominate
- You want a dependency-light matcher for JavaScript-tooling-style globs, with braces, negation and **

## Skip it when

- You match many paths against the same patterns: compile them once with globset (or glob or wax), which were as fast or faster per match in the README
- You test each path against many patterns at once; globset's GlobSet matches a whole set in one pass, while fast-glob needs one call per pattern
- You need errors for malformed patterns at match time; glob_match returns an unspecified result and validation is a separate call

## How it is fast

fast-glob, a fork of devongovett's glob-match, interprets the pattern lazily while walking the path, with a small fixed-size backtracking state (arrayvec) instead of building a regex or automaton. Nothing is allocated or compiled up front, so a one-off match costs about as much as a compiled match does in other crates. Brace groups are expanded on the fly, which is why the brace pattern takes about twice as long as the simple one.

## What it costs

- No up-front validation: malformed patterns (unclosed braces, trailing backslash, more than 10 brace groups) silently give an unspecified result unless you call validate
- Brace patterns are limited to 10 groups nested at most 10 levels deep
- Wildcards follow different rules from globset's defaults: in fast-glob * and ? never cross a /, while in globset they do unless literal_separator is enabled, so swapping one library for the other can change what matches

## Problems with the evidence

- The numbers are from fast-glob 0.4.5 (June 2025). The crate has reached 1.1.2 with matcher changes and bug fixes (validate API, brace depth tracking, character classes kept within path segments) and the README was not re-run
- Only two patterns and one path, and no CPU, OS or globset version stated; the README labels fast-glob as 'mine' while the bench code calls it 'fast-glob'
- The headline gap over globset comes from timing Glob::new and compile_matcher inside the loop, a cost real programs pay once per pattern
- wax was measured at 0.6.0; wax 0.7.0 (January 2026) has not been measured

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Up to 60% performance improvement.
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> const GLOB: &'static str = "some/**/n*d[k-m]e?txt"; const PATH: &'static str = "some/a/bigger/path/to/the/crazy/needle.txt";
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> mine                       time:   [84.413 ns 84.548 ns 84.661 ns] glob                       time:   [398.63 ns 399.36 ns 400.10 ns] globset                    time:   [30.919 µs 30.942 µs 30.976 µs] glob_match                 time:   [224.16 ns 224.57 ns 225.03 ns] glob_pre_compiled          time:   [78.929 ns 79.362 ns 79.801 ns] globset_pre_compiled       time:   [103.17 ns 103.22 ns 103.27 ns…
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> const GLOB: &'static str = "some/**/{tob,crazy}/?*.{png,txt}";
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> mine                       time:   [188.01 ns 188.40 ns 188.79 ns] globset                    time:   [38.565 µs 38.684 µs 38.841 µs] glob_match                 time:   [381.81 ns 383.12 ns 384.43 ns] globset_pre_compiled       time:   [103.29 ns 103.35 ns 103.42 ns] wax                        time:   [107.04 µs 107.38 µs 107.78 µs] wax-pre-compiled           time:   [43.665 ns 43.764 ns 43.918 ns…
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> `glob_match` does not report invalid patterns. For example, an unclosed `{` or `[`, a trailing `\`, more than 10 brace groups, or brace expansions nested deeper than 10 levels have an unspecified result (typically no match).
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> `fast-glob` has no compile step and interprets the pattern lazily while matching
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> Matches zero or more characters, except for path separators (e.g. `/`).
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> globset::Glob::new(GLOB).unwrap().compile_matcher().is_match(PATH);
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/benches/bench.rs)

> let matcher = globset::Glob::new(GLOB).unwrap().compile_matcher();         b.iter(|| matcher.is_match(PATH))
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/benches/bench.rs)

> version = "0.4.5"
>
> — [github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b794…](https://github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b79478925aa2010/Cargo.toml)

> globset = "0.4.15"
>
> — [github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b794…](https://github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b79478925aa2010/Cargo.toml)

> channel = "1.88.0"
>
> — [github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b794…](https://github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b79478925aa2010/rust-toolchain.toml)

> * matches zero or more characters. (If the literal_separator option is enabled, then * can never match a path separator.)
>
> — [docs.rs/globset/0.4.22/globset/index.html](https://docs.rs/globset/0.4.22/globset/index.html)

</details>
