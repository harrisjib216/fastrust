# fast-ignore-rs (Rust/napi-rs reimplementation of the fast-ignore gitignore matcher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> fast-ignore's gitignore matcher in Rust: up to 4.5x faster with many patterns or long paths, but slower than the JavaScript original on small rule sets unless you batch.

| | |
|---|---|
| **Beats** | fast-ignore 2.0.0 (the pure-JavaScript .gitignore matcher whose API it reimplements) |
| **Claimed result** | Neoverse-N1 arm64, Node.js v22.22.3, median of seven samples: many patterns (161 patterns, 3,000 paths) 515,413 against 115,028 paths/s (4.48×); long paths 2.32×; small patterns 0.77× and directory rules 0.67×; batch API 5.31× (many patterns) down to 0.63× (directory rules) |
| **Workload** | Matching relative paths against .gitignore pattern sets (4 to 161 patterns, 7 to 10,000 paths), individually and in batches, plus matcher creation |
| **Metric** | paths per second; median matcher-creation time |
| **Hardware** | Arm Neoverse-N1 (arm64) |
| **OS** | Debian GNU/Linux 12 (glibc 2.36) |
| **Toolchain** | Node.js v22.22.3; Rust 1.99.0; napi build --release; fast-ignore 2.0.0 |
| **Measured** | 2026-10-09 |
| **Last commit** | 2026-10-09 |
| **Platforms** | Native addons for Linux x64/arm64 (glibc and musl), macOS Intel and Apple silicon, and Windows x64; Node.js 18+ |
| **Install** | npm install fast-ignore-rs |
| **Links** | [repository](https://github.com/DrunkTrader/fast-ignore-rs) · [documentation](https://www.npmjs.com/package/fast-ignore-rs) · [benchmark](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md) |

## Verdict

The README reports mixed results and they are what the tables show: individual matching is 4.48x faster with 161 patterns and 2.32x with long paths, but 0.67x to 0.86x on small pattern sets and short paths because of the native-call boundary; a batch API recovers most cases (1.09x to 5.31x) except directory rules (0.63x). Matcher creation is 19-35% faster except recursive classes (31.7% slower).

**Why tier A:** Benchmark script committed (tasks/benchmark.mjs) with CPU, OS, Node.js and Rust versions, sample counts, warm-ups, rotation of implementation order, and correctness checked before timing. First-party.

## Use it when

- You test many paths against large .gitignore rule sets (monorepos, file watchers)
- You can call ignore.batch() over many paths at once

## Skip it when

- Your ignore files are short and you match paths one at a time: the original is faster
- You lean on directory-only rules with negation, where both modes were slower

## How it is fast

Patterns compile to a Rust matcher and paths are passed as reused UTF-16 buffers; with many patterns or long paths the native matching dominates, but for a handful of short patterns each JavaScript-to-native call costs more than the JavaScript matcher's whole check, which is what the batch method amortizes.

## What it costs

- A native addon per platform

## Problems with the evidence

- One arm64 machine
- Memory was not measured
- The directory scenario's sub-0.1 ms timings are noise-sensitive, as the README says

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> `fast-ignore-rs` is a Rust and NAPI-RS implementation of the `fast-ignore` matching API for Node.js and TypeScript projects.
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> benchmarked against the original `fast-ignore@2.0.0` package on 2026-10-09.
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> | Small patterns | 4 patterns, 32 paths | 2,423,760 paths/s | 1,873,027 paths/s | 0.77× | **−22.7%** |
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> | Many patterns | 161 patterns, 3,000 paths | 115,028 paths/s | 515,413 paths/s | 4.48× | **+348.1%** | | Directory rules and negation | 4 patterns, 7 paths | 2,927,429 paths/s | 1,948,558 paths/s | 0.67× | **−33.4%** | | Long paths | 5 patterns, 10,000 paths | 464,282 paths/s | 1,077,232 paths/s | 2.32× | **+132.0%** |
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> | Many patterns | 116,326 paths/s | 617,254 paths/s | 5.31× | **+430.6%** | | Directory rules and negation | 2,986,245 paths/s | 1,888,032 paths/s | 0.63× | −36.8% |
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> - Rust matcher creation was **19–35% faster** for most workloads. Recursive/class   creation improved substantially but remained **31.7% slower**
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> - Debian GNU/Linux 12 (bookworm), Linux arm64 with glibc 2.36 on a   Neoverse-N1 CPU; - Node.js v22.22.3; - Rust 1.99.0;
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> - seven measured samples per metric after two full warm-up runs;
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> The native boundary still makes short individual calls slower than direct JavaScript calls
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/README.md)

> "license": "MIT"
>
> — [github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e18107…](https://github.com/DrunkTrader/fast-ignore-rs/blob/0cbbf8b9b097c86f47e181072219b81775eec7a4/package.json)

</details>
