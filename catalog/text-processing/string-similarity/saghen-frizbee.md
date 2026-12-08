# frizbee (SIMD fuzzy matcher with typo tolerance)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> SIMD Smith-Waterman fuzzy matcher, about 4x faster than nucleo on Chromium paths and 17x to 46x on Arabic and Korean text in its author's benchmarks, with optional typo tolerance.

| | |
|---|---|
| **Beats** | nucleo 0.5.0 / nucleo-matcher 0.3.1 (Atom::match_list single-threaded; the Nucleo worker with 8 threads), the fuzzy matcher used by Helix |
| **Claimed result** | Chromium file paths (1,406,941, needle 'linux'), nucleo vs frizbee: single thread 90.53 vs 22.36 ms (4.05x faster), 8 threads 36.78 vs 3.48 ms (10.58x faster). Arabic sentences: 119.61 vs 2.60 ms (46.07x), 8 threads 9.49 ms vs 480.86 us (19.74x). Korean: 104.00 vs 2.53 ms (41.11x), 8 threads 8.48 ms vs 477.78 us (17.74x). Synthetic lists of 100,000 haystacks, needle 'deadbeef', median length 16 to 128: 5% matching 3.67x to 4.99x faster, all matching 2.67x to 6.54x, none matching 4.43x to 11.50x. With typo tolerance on Chromium: 1 typo 60.76 ms (1.49x faster), 2 typos 99.15 ms (1.10x slower), 3 typos 142.39 ms (1.57x slower) |
| **Workload** | Filter and sort a list of strings for one fuzzy needle: all file paths in the Chromium repository (needle 'linux'), Arabic and Korean sentence datasets (two-character needles), and synthetic lists of 100,000 random haystacks with 0%, 5% and 100% matching at median lengths 16 to 128. Nucleo runs case-insensitive with normalization off. |
| **Metric** | time per match_list call (criterion) |
| **Hardware** | AMD Ryzen 9 9950X3D |
| **OS** | NixOS 26.11.0 |
| **Toolchain** | cargo 1.98.0-nightly (2026-06-20), release profile with lto = true |
| **Measured** | 2026-07-02 |
| **Last commit** | 2026-11-18 |
| **Platforms** | x86_64 (SSE2, SSE4.1, AVX2, AVX-512 chosen at runtime), aarch64 NEON, wasm32 simd128, scalar fallback; no_std with alloc |
| **Install** | cargo add frizbee |
| **Links** | [repository](https://github.com/saghen/frizbee) · [documentation](https://docs.rs/frizbee) · [benchmark](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md) |

## Verdict

The README's ~4x over nucleo matches its benchmark table: 4.05x single-threaded on 1.4 million Chromium paths and 2.7x to 11.5x on synthetic lists, and 10.6x at 8 threads. The Unicode gap (about 41x to 46x single-threaded) is inflated because nucleo's match_list converts every haystack to UTF-32 on each call, but the 8-thread runs, where nucleo holds pre-converted items, still show 17.7x to 19.7x. The lead is for exact fuzzy matching; with typo tolerance on, frizbee falls to 1.49x faster at one typo and is slower than nucleo at two or three.

**Why tier A:** Criterion benchmark code and download script for the datasets are in the repository, and the page states the CPU, OS and exact nightly toolchain. It is a first-party run by the frizbee author, and the FZF column is copied from fzf's own --bench output rather than measured in the harness.

## Use it when

- You filter large lists (file paths, history, completions) on every keystroke and want the fastest exact fuzzy matching on x86_64 or ARM
- Your haystacks are non-ASCII text, where frizbee matched UTF-8 directly and was 17x to 46x faster than nucleo
- You want typo-tolerant matching (max_typos), which nucleo and fzf do not offer

## Skip it when

- You need Unicode normalization or accent folding: frizbee will not match a against á, nucleo and fzf do
- You run under AddressSanitizer or need strictly in-bounds reads: enable the safe_read feature, which costs about 15% to 30% without AVX-512
- You rely on typo tolerance at two or more typos for speed: on Chromium paths that mode was slower than nucleo's exact matching

## How it is fast

The prefilter loads each haystack chunk once per SIMD register and masks out the already-matched prefix for each needle character, instead of one memchr scan per character as nucleo does. Scoring is Smith-Waterman with affine gaps computed row-wise across SIMD lanes (16 to 64 bytes wide), switching to u8 scores when the maximum possible score fits, which doubles the lanes. It matches UTF-8 bytes directly rather than converting haystacks to UTF-32, and match_list_parallel splits work across threads with work stealing and a k-way merge of per-thread sorted results.

## What it costs

- Large amount of unsafe SIMD intrinsics, isolated in backend modules and tested under Miri
- Binary size: about 470 KB of code on x86-64 with the default typos feature, about 160 KB without it
- Over-reads haystacks within page boundaries by default; MSRV 1.89 and frequent breaking releases (0.9 to 0.13 within 2026)

## Problems with the evidence

- First-party benchmark on one high-end desktop CPU with AVX-512; gains on machines with only SSE or NEON were not published
- Measured on frizbee 0.9.0 in July 2026; 0.13.0 and later perf commits are not reflected in the table
- nucleo's single-threaded path goes through Atom::match_list, which converts every haystack to UTF-32 on every call; for ASCII that is a cheap check, but for Arabic and Korean it dominates nucleo's time, so the 41x to 46x figures overstate the gap against an application that keeps nucleo's pre-converted Utf32String items
- The 'All Scores' mode (max_typos None) was 2x to 7.6x slower than nucleo on lists where few items match
- Matching semantics differ from nucleo (scoring constants, no normalization, typos), so result order is not identical

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-08</summary>

> In the included benchmark, with typo resistance disabled, it outperforms [Nucleo](https://github.com/helix-editor/nucleo) by ~4x and [FZF](https://github.com/junegunn/fzf) by ~5x and supports multithreading
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> When matching against unicode, it outperforms Nucleo and FZF by 20x.
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> Benchmarks were run on a Ryzen 9950x3D and the following environment:
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> cargo 1.98.0-nightly (a595d0da2 2026-06-20)
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> os: NixOS 26.11.0 (zokor) [64-bit]
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> - **Nucleo**: Runs with normalization disabled, case insensitivity enabled and fuzzy matching enabled
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> List of all file paths in the chromium repository, with a median length of 67 characters.
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> haystack_size: 1406941
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Sequential`**    | `90.53 ms` (**1.00x**) | `120.84 ms` (*1.33x slower*)   | `22.36 ms` (**4.05x faster**) | `24.68 ms` (**3.67x faster**) | `84.64 ms` (**1.07x faster**) | `60.76 ms` (**1.49x faster**) | `99.15 ms` (**1.10x slower**) | `142.39 ms` (*1.57x slower*)    |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Parallel (x8)`** | `36.78 ms` (**1.00x**) | `16.36 ms` (**2.25x faster**)  | `3.48 ms` (**10.58x faster**) | `N/A`                           | `13.81 ms` (**2.66x faster**) | `9.50 ms` (**3.87x faster**)  | `15.58 ms` (**2.36x faster**) | `20.29 ms` (**1.81x faster**)   |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Sequential`**    | `119.61 ms` (**1.00x**) | `165.94 ms` (*1.39x slower*)   | `2.60 ms` (**46.07x faster**)   | `2.98 ms` (**40.10x faster**) | `15.13 ms` (**7.90x faster**) | `11.46 ms` (**10.43x faster**) | `14.92 ms` (**8.02x faster**) | `15.39 ms` (**7.77x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Parallel (x8)`** | `9.49 ms` (**1.00x**)   | `22.15 ms` (*2.33x slower*)    | `480.86 us` (**19.74x faster**) | `N/A`                           | `2.65 ms` (**3.58x faster**)  | `1.97 ms` (**4.81x faster**)   | `2.61 ms` (**3.64x faster**)  | `2.70 ms` (**3.51x faster**)   |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Sequential`**    | `104.00 ms` (**1.00x**) | `114.52 ms` (**1.10x slower**) | `2.53 ms` (**41.11x faster**)   | `3.46 ms` (**30.07x faster**) | `15.51 ms` (**6.70x faster**) | `10.07 ms` (**10.32x faster**) | `15.10 ms` (**6.89x faster**) | `15.65 ms` (**6.64x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`Parallel (x8)`** | `8.48 ms` (**1.00x**)   | `15.59 ms` (*1.84x slower*)    | `477.78 us` (**17.74x faster**) | `N/A`                           | `2.61 ms` (**3.25x faster**)  | `1.66 ms` (**5.09x faster**)   | `2.57 ms` (**3.29x faster**)  | `2.68 ms` (**3.16x faster**)   |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> haystack_size: 100000
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`16`**  | `3.23 ms` (**1.00x**) | `879.17 us` (**3.67x faster**) | `1.05 ms` (**3.08x faster**) | `7.78 ms` (*2.41x slower*)    | `1.39 ms` (**2.33x faster**) | `1.82 ms` (**1.77x faster**) | `3.07 ms` (**1.05x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`128`** | `8.89 ms` (**1.00x**) | `1.78 ms` (**4.99x faster**)   | `1.95 ms` (**4.55x faster**) | `18.50 ms` (*2.08x slower*)   | `2.66 ms` (**3.34x faster**) | `3.37 ms` (**2.64x faster**) | `5.07 ms` (**1.75x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`16`**  | `22.91 ms` (**1.00x**)  | `8.57 ms` (**2.67x faster**)  | `9.24 ms` (**2.48x faster**)  | `7.64 ms` (**3.00x faster**)  | `11.90 ms` (**1.92x faster**) | `12.43 ms` (**1.84x faster**) | `14.06 ms` (**1.63x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`128`** | `118.71 ms` (**1.00x**) | `18.15 ms` (**6.54x faster**) | `18.40 ms` (**6.45x faster**) | `18.27 ms` (**6.50x faster**) | `21.05 ms` (**5.64x faster**) | `22.13 ms` (**5.36x faster**) | `26.43 ms` (**4.49x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`16`**  | `1.55 ms` (**1.00x**) | `140.28 us` (**11.02x faster**) | `262.80 us` (**5.88x faster**) | `7.57 ms` (*4.89x slower*)    | `223.39 us` (**6.92x faster**) | `300.68 us` (**5.14x faster**) | `923.12 us` (**1.67x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`32`**  | `1.59 ms` (**1.00x**) | `137.86 us` (**11.50x faster**) | `262.32 us` (**6.04x faster**) | `7.61 ms` (*4.80x slower*)    | `221.39 us` (**7.16x faster**) | `297.90 us` (**5.32x faster**) | `961.37 us` (**1.65x faster**)  |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`64`**  | `1.85 ms` (**1.00x**) | `416.57 us` (**4.43x faster**)  | `584.90 us` (**3.16x faster**) | `11.02 ms` (*5.97x slower*)   | `576.75 us` (**3.20x faster**) | `682.34 us` (**2.70x faster**) | `1.26 ms` (**1.47x faster**)    |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> | **`128`** | `2.39 ms` (**1.00x**) | `462.27 us` (**5.17x faster**)  | `668.34 us` (**3.57x faster**) | `18.14 ms` (*7.60x slower*)   | `716.41 us` (**3.33x faster**) | `897.33 us` (**2.66x faster**) | `1.58 ms` (**1.51x faster**)    |
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/BENCHMARKS.md)

> b.iter(|| atom.match_list(black_box(haystack.iter()), &mut matcher))
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/benches/match_list/mod.rs)

> nucleo = "0.5.0"
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/Cargo.toml)

> Unlike FZF/Nucleo, Frizbee will not match `a` against `á`.
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> Frizbee will over-read haystacks when safe to do so (within page-boundary) which will trigger the `AddressSanitizer`.
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> Used by [blink.cmp](https://github.com/saghen/blink.cmp), [atuin](https://github.com/atuinsh/atuin), [television](https://github.com/alexpasmantier/television), [skim](https://github.com/skim-rs/skim)
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> license = "MIT"
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/Cargo.toml)

> A rust program matching `&[&str]` pulls in about ~470KB of code (ignoring std library) on x86-64 and ~100KB on ARM64. Disabling the (default on) `typos` feature drops the build down to ~160KB on x86-64.
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> Without AVX512, performance regresses by ~15-30% with `safe_read` enabled
>
> — [github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9…](https://github.com/saghen/frizbee/blob/a9d87a9e8d1516202c9115381e82fb6a21c9c34e/README.md)

> version = "0.9.0"
>
> — [github.com/saghen/frizbee/blob/899c473cdf620e72ccd35184a1db7ca0051f…](https://github.com/saghen/frizbee/blob/899c473cdf620e72ccd35184a1db7ca0051f2877/Cargo.toml)

> self.score(Utf32Str::new(item.as_ref(), &mut buf), matcher)
>
> — [github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c…](https://github.com/helix-editor/nucleo/blob/8c16d47cdfa9607d3e44df5f81c635c6f43c65ee/matcher/src/pattern.rs)

</details>
