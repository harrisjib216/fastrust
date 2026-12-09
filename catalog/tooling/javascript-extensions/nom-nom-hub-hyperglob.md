# hyperglob (parallel Rust file discovery with glob, gitignore and content filters for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (rayon traversal, ignore, oxc for AST selectors) with N-API bindings` · `MIT` · 🟢 active

> A Rust N-API globber that lists paths about 1.4-1.5x faster than fast-glob and filters by file content 12-13x faster than glob-then-readFile in JavaScript.

| | |
|---|---|
| **Beats** | fast-glob 3.3, the usual npm globber (also glob 13) |
| **Claimed result** | README, 22k files src/**/*.ts: pathsOnly 33.9 ms vs fast-glob 52.1 ms; entries + stats 103.9 vs 345.5 ms; :contains vs glob + readFile + includes 253.9 vs 3,296.6 ms (13x). 110k files: 237.4 vs 324.9 ms; entries + stats 451.5 vs 1,263.0 ms; :contains 1,266.1 vs 15,518.3 ms (12x). glob v13: 28.9 ms vs 138.1 ms (async) / 69.2 ms (sync); full scan with ignore list 41.0 ms vs 718.3 ms. |
| **Workload** | Synthetic directory trees of 22k and 110k files, pattern src/**/*.ts (13,336 and 66,668 matches): path listing, entries with stats, gitignore-aware full scan, and a content filter; 2 warmups then 7 interleaved rounds, medians. |
| **Metric** | wall time (median) |
| **Hardware** | Shared 2-core Linux VM with an overlay filesystem |
| **OS** | Linux |
| **Last commit** | 2026-11-10 |
| **Platforms** | Node.js 18+ on Linux, macOS and Windows (prebuilt binaries downloaded at install) |
| **Install** | npm install @blazeinstall/hyperglob |
| **Links** | [repository](https://github.com/nom-nom-hub/hyperglob) · [documentation](https://www.npmjs.com/package/@blazeinstall/hyperglob) · [benchmark](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md) |

## Verdict

For plain globbing the gain over fast-glob is modest: 33.9 vs 52.1 ms on a 22k-file tree and 237.4 vs 324.9 ms on 110k files (about 1.4-1.5x, derived from page data), rising to about 3x when stat data is returned. The headline 12-13x rows compare hyperglob's single-pass parallel content filter with fast-glob followed by sequential readFile and includes in JavaScript, a different workload from globbing. All numbers come from a noisy 2-core VM on synthetic trees.

**Why tier C:** First-party; interleaved median-of-7 method and bench script in the repository, but a shared 2-core VM with an overlay filesystem, synthetic trees, and no CPU, Node or rustc version.

## Use it when

- You glob and then read or parse many files (content or import/export filters) in one pass
- You need stats for many matched files

## Skip it when

- You only need path lists on small trees: the gain over fast-glob is about 1.5x
- You cannot download a native binary at install time

## How it is fast

Directory traversal fans out across threads with a custom rayon work-stealing walker, results come back over N-API as one NUL-joined string plus packed numeric columns instead of per-entry objects, files are only stat-ed when stats are requested, and content or AST selectors run in Rust during the crawl.

## What it costs

- Native addon fetched by a postinstall script
- Its selector syntax is not a drop-in for fast-glob options

## Problems with the evidence

- Noisy shared 2-core VM; absolute numbers and possibly ratios differ on real hardware
- The content-filter comparison pits a parallel native pass against sequential JavaScript reads
- No Node, fast-glob or rustc versions beyond package ranges

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Methodology: synthetic trees (22k and 110k files), 2 warmups, then 7 **interleaved** rounds per head-to-head
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> Numbers below are from a noisy shared 2-core Linux VM with an overlay filesystem — absolute values will be far better on real hardware; the *ratios* are the point.
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> | `pathsOnly` vs paths | **33.9 ms** | 52.1 ms | | | entries + stats (like-for-like) | **103.9 ms** | 345.5 ms | |
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> | Path + content `:contains` vs glob + `readFile` + `includes` | **253.9 ms** | 3,296.6 ms | **13x** |
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> | `pathsOnly` vs paths | **237.4 ms** | 324.9 ms | | | entries + stats | **451.5 ms** | 1,263.0 ms | | | `:contains` single pass vs glob + read | **1,266.1 ms** | 15,518.3 ms | **12x** |
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> Against the classic `glob` package (v13) it is not close either: 28.9 ms vs 138.1 ms (async) / 69.2 ms (sync) on `src/**/*.ts`, and 41.0 ms vs 718.3 ms on the full scan with an ignore list
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/README.md)

> "fast-glob": "^3.3.3",
>
> — [github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c56614…](https://github.com/nom-nom-hub/hyperglob/blob/568698d6108e866c46b4883c5661493806b2c84a/package.json)

</details>
