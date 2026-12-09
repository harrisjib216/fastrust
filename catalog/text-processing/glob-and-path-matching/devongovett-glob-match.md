# glob-match

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Allocation-free glob matcher that interprets the pattern in place; beats globset only when globset recompiles each pattern, and is 2-4x slower than a compiled globset matcher.

| | |
|---|---|
| **Beats** | globset 0.4 (Glob::new(..).compile_matcher() rebuilt inside the timed loop in glob-match's own benchmark) and the glob crate 0.3; an independent benchmark in fast-glob also times globset with the matcher compiled once |
| **Claimed result** | glob-match README, pattern some/**/needle.txt: globset 35.200 µs, glob 339.94 ns, glob_match 179.96 ns (globset compiled per call). fast-glob README, pattern some/**/n*d[k-m]e?txt: globset compiled per call 30.942 µs, globset_pre_compiled 103.22 ns, glob_match 224.57 ns; brace pattern: globset 38.684 µs, globset_pre_compiled 103.35 ns, glob_match 383.12 ns. That is 196x faster than per-call globset in its own benchmark but 2.2x and 3.7x slower than a compiled globset matcher (derived from page data) |
| **Workload** | Match one glob against one path, such as some/**/needle.txt against some/a/bigger/path/to/the/crazy/needle.txt, in a Criterion loop |
| **Metric** | time per match (Criterion median) |
| **Toolchain** | fast-glob's benchmark: rust-toolchain channel 1.88.0; glob-match's own run: not stated |
| **Measured** | 2023-02 |
| **Last commit** | 2023-02-07 |
| **Platforms** | Any Rust target; no_std-compatible matching with no allocation |
| **Install** | cargo add glob-match |
| **Links** | [repository](https://github.com/devongovett/glob-match) · [documentation](https://docs.rs/glob-match) · [benchmark](https://github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6526dba66417a/README.md) |

## Verdict

glob-match's 180 ns against globset's 35.2 µs only measures globset recompiling its regex on every call. In fast-glob's later benchmark, which also times a globset matcher compiled once, glob-match (224.57 ns and 383.12 ns) is 2.2x and 3.7x slower than precompiled globset (103.22 ns and 103.35 ns); it wins only when each pattern is matched about once (derived from page data).

**Why tier B:** The author's own numbers have public Criterion code but no hardware or toolchain; the decisive comparison with a precompiled globset comes from fast-glob's README, a separate project with public bench code and a pinned rust-toolchain, but no stated hardware.

## Use it when

- Each glob is matched against only one or a few paths, so a compile step would dominate
- You need captures of the wildcard spans without building a regex

## Skip it when

- The same patterns are matched against many paths; compile them once with globset (or match many patterns at once with a GlobSet)
- Invalid patterns must be reported: glob-match gives unspecified results for unclosed braces or brackets

## How it is fast

There is no compile step: the matcher walks the pattern and path together with a small backtracking state for the last wildcard and globstar, expanding braces in place, so a one-off match costs no regex construction and no allocation.

## What it costs

- No validation of malformed patterns
- One pattern per call; no multi-pattern set matching like globset's GlobSet

## Problems with the evidence

- The README benchmark puts globset's Glob::new(..).compile_matcher() inside the timed closure, so it times regex compilation, not matching
- No hardware, OS or rustc version is given for the README numbers, which date from the 0.2.1 release in February 2023
- The comparison with a precompiled globset comes from fast-glob, a competing matcher

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> globset                 time:   [35.176 µs 35.200 µs 35.235 µs] glob                    time:   [339.77 ns 339.94 ns 340.13 ns] glob_match              time:   [179.76 ns 179.96 ns 180.27 ns]
>
> — [github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6…](https://github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6526dba66417a/README.md)

> let pat = globset::Glob::new(pat).unwrap().compile_matcher();   pat.is_match(s)
>
> — [github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6…](https://github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6526dba66417a/benches/bench.rs)

> const GLOB: &'static str = "some/**/needle.txt";
>
> — [github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6…](https://github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6526dba66417a/benches/bench.rs)

> An extremely fast glob matching library with support for wildcards, character classes, and brace expansion.
>
> — [github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6…](https://github.com/devongovett/glob-match/blob/d5a6c671b73ffdd3b5c5ea5777b6526dba66417a/README.md)

> const GLOB: &'static str = "some/**/n*d[k-m]e?txt";
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> globset                    time:   [30.919 µs 30.942 µs 30.976 µs] glob_match                 time:   [224.16 ns 224.57 ns 225.03 ns] glob_pre_compiled          time:   [78.929 ns 79.362 ns 79.801 ns] globset_pre_compiled       time:   [103.17 ns 103.22 ns 103.27 ns]
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> const GLOB: &'static str = "some/**/{tob,crazy}/?*.{png,txt}";
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> globset                    time:   [38.565 µs 38.684 µs 38.841 µs] glob_match                 time:   [381.81 ns 383.12 ns 384.43 ns] globset_pre_compiled       time:   [103.29 ns 103.35 ns 103.42 ns]
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/README.md)

> let matcher = globset::Glob::new(GLOB).unwrap().compile_matcher();         b.iter(|| matcher.is_match(PATH))
>
> — [github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8…](https://github.com/oxc-project/fast-glob/blob/2575bd2aba8a87791676ae6c505a8bfba78774ab/benches/bench.rs)

> channel = "1.88.0"
>
> — [github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b794…](https://github.com/oxc-project/fast-glob/blob/9bc88566f7273aaf609e08c26b79478925aa2010/rust-toolchain.toml)

</details>
