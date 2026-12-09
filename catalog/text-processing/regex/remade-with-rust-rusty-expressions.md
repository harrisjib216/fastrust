# rusty_expressions (pure-Rust Oniguruma regex engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Safe-Rust reimplementation of the archived Oniguruma regex engine, match-equivalent on 5M differential cases and about 3x faster than libonig on its 23-case suite.

| | |
|---|---|
| **Beats** | Oniguruma 6.9.10 (libonig, C) through the onig crate, the usual choice in Rust when look-around, backreferences or Ruby-style syntax are needed |
| **Claimed result** | 64 KB corpora, medians of 11 ABBA rounds, ours/onig time: 0.32 overall, 23 of 23 cases faster; email [\w.]+@[\w.]+\.\w+ 53 µs vs 2644 µs (0.02), \w+ 1186 µs vs 2518 µs (0.47), backref 1841 µs vs 3429 µs (0.54), (?i)THE QUICK 350 µs vs 405 µs (0.87); compile 0.50 |
| **Workload** | Find-all searches of 23 patterns (literals, classes, captures, Unicode properties, look-around, atomic groups, backreferences, case-insensitive) over 64 KB text corpora |
| **Metric** | time per search (median of 11 interleaved rounds), ratio to libonig |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target; no_std + alloc; runs on wasm32-unknown-unknown |
| **Install** | cargo add rusty_expressions |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_expressions) · [documentation](https://docs.rs/rusty_expressions) · [benchmark](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md) |

## Verdict

Against live libonig in the same process it searched faster on all 23 benchmark cases, 0.32x libonig's time overall (about 3x), ranging from 0.02x on an email pattern its literal prefilter handles well to 0.87x on case-insensitive literals, with match results checked against libonig on over 5 million differential cases. The suite is the author's own and the machine is unnamed; fancy-regex, the other Rust backtracking engine, is not compared.

**Why tier C:** First-party; the bench harness (tools/onig-bench) is in the repository and the method is interleaved with a null arm, but no hardware or toolchain is stated and the 23 patterns were chosen by the author.

## Use it when

- You use the onig crate (for TextMate grammars, Ruby-compatible syntax, or look-around and backreferences) and want to drop the archived C library
- wasm32 or no_std targets that need Oniguruma semantics

## Skip it when

- Your patterns fit the regex crate, which guarantees linear-time matching
- You depend on one of the twelve documented differences from libonig

## How it is fast

The backtracking VM is the same kind as Oniguruma's, but it skips impossible start positions with a whole-program first-byte set, a required-literal filter that searches for a literal every match must contain and works backwards, and a line-start filter; it runs one engine per search with inline capture storage, and greedy runs only try lengths that leave the next required byte in place.

## What it costs

- Backtracking engine: pathological patterns can still be exponential, as in Oniguruma

## Problems with the evidence

- Benchmark patterns and corpora are the author's; no hardware stated
- The default rusty_alloc global allocator contributes about 21% of the gain
- Oniguruma upstream is archived, so libonig 6.9.10 will not get faster

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured against **live `libonig`** in the same process, 64 KB corpora, ABBA-interleaved, medians of 11 rounds, with a null arm establishing the noise floor (**0.0 % arm skew, 1 % p10-p90 spread**).
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> **`ours/onig = 0.32` overall — 23 of 23 cases ours-faster. libonig does not win a single one.**
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> | structure | `[\w.]+@[\w.]+\.\w+` | 53 µs | 2644 µs | **0.02** |
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> | class | `\w+` | 1186 µs | 2518 µs | **0.47** |
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> backref | 1841 µs | 3429 µs | **0.54** |
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> | icase | `(?i)THE QUICK` | 350 µs | 405 µs | **0.87** |
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> **Compile is ~2x faster too** (`0.50`).
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> It is **match-equivalent to Oniguruma 6.9.10** — verified on a harvested > corpus and on **over 5 million differential cases** run against live > `libonig`
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

> **`rusty_alloc`** as the global allocator (default on) is worth a further   ~21 %.
>
> — [github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f…](https://github.com/remade-with-rust/rusty_expressions/blob/281c8d0d51c3522f5537f148131803bb88bf5a01/README.md)

</details>
