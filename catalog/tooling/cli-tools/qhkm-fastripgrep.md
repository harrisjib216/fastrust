# fastripgrep (frg, sparse n-gram indexed regex search, against ripgrep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Cursor-style sparse n-gram index for regex search: 1.5-5x faster than ripgrep per query once a ~23 s index exists, which takes hundreds of queries to pay back.

| | |
|---|---|
| **Beats** | ripgrep scanning the same 9,000-file codebase without an index |
| **Claimed result** | openclaw (9,000 files), warm cache: renderUsage 53ms vs 10ms (5.3x); useState\|useEffect 54ms vs 13ms (4.2x); .* 197ms vs 74ms (2.7x); function 75ms vs 51ms (1.5x); ^\s*export\s 72ms vs 68ms (1.06x). Index build ~23s one-time for 9K files |
| **Workload** | Eight regex searches over the openclaw repository (about 9,000 files), case-sensitive, output to /dev/null, after the index is built |
| **Metric** | wall time per search (method not stated) |
| **Hardware** | Unstated |
| **Last commit** | 2026-03-25 |
| **Platforms** | macOS and Linux (Homebrew, install script, cargo) |
| **Install** | cargo install fastripgrep (binary frg); run frg index once per tree |
| **Links** | [repository](https://github.com/qhkm/fastripgrep) · [benchmark](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md) |

## Verdict

frg's 1.06x-5.3x wins over ripgrep are searches through a prebuilt sparse n-gram index, timed warm, against ripgrep scanning from scratch; the ~23 s index build is excluded. At the best case (10 ms vs 53 ms) the build takes about 535 searches to repay, and about 960 for the broad `function` search (derived from page data), not 'a few searches' as the README says, and the index must be rebuilt with frg update after changes. The two non-indexed patterns are within 1.06-1.7x of ripgrep. No machine, ripgrep version or run count is given.

**Why tier D:** First-party table with no hardware, tool versions, run counts or harness for the ripgrep comparison (benches/bench.rs measures frg only).

## Use it when

- Agents or editors issuing hundreds of searches against a large, slowly changing tree

## Skip it when

- Ad-hoc searches or frequently changing trees, where ripgrep needs no index and the build cost dominates
- Broad or anchored patterns, where the gain is 1.06-1.5x

## How it is fast

An on-disk sparse n-gram index narrows selective patterns to a handful of candidate files before regex verification; patterns the index cannot use fall back to a rayon-parallel memchr scan with streaming output.

## What it costs

- Disk space and maintenance for the index

## Problems with the evidence

- Index build time is excluded from per-search figures
- No machine, ripgrep version or repetition count
- Index must be rebuilt (frg update) after changes

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Faster than ripgrep. Every pattern. Every time.**
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

> Tested on openclaw (9,000 files), case-sensitive, warm cache, output to `/dev/null`:
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

> | `renderUsage` | selective | 1,553ms | 53ms | **10ms** | **5.3x** | | `useState\|useEffect` | alternation | 962ms | 54ms | **13ms** | **4.2x** | | `.*` | wildcard | — | 197ms | **74ms** | **2.7x** |
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

> | `function` (24K hits) | broad | 398ms | 75ms | **51ms** | **1.5x** | | `^\s*export\s` | anchored | — | 72ms | **68ms** | **1.06x** |
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

> - **Index build**: ~23s one-time cost for 9K files, pays for itself after a few searches
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

> # Rebuild index frg update [path]
>
> — [github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285…](https://github.com/qhkm/fastripgrep/blob/5f954d8813a3cea151013e12f448853285b34715/README.md)

</details>
