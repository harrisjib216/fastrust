# rs-minimatch (regex-free Rust glob matcher with minimatch's API, via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust glob matcher with minimatch's API and no regex compilation: 2.6x faster matching and 3.4x faster compiling than minimatch, on one directional run.

| | |
|---|---|
| **Beats** | minimatch 10 (isaacs' glob matcher that compiles patterns to JavaScript regular expressions) |
| **Claimed result** | Apple Silicon (arm64), best-of-5: match 10,000 paths 11.7 ms against minimatch's 31.0 ms (2.6x); compile 1,000 patterns 2.2 ms against 7.4 ms (3.4x); 11 chained globstars over 30 segments ~1x |
| **Workload** | Matching generated paths against a pattern and compiling generated patterns, with the same data for both libraries in one process |
| **Metric** | best-of-5 wall time |
| **Hardware** | Apple Silicon (arm64) dev machine (model not stated) |
| **OS** | macOS |
| **Toolchain** | cargo build --release; minimatch ^10.0.0 (v10.2.5 cited); Node.js version not stated |
| **Measured** | 2026-07-20 |
| **Last commit** | 2026-07-21 |
| **Platforms** | napi-rs addon for Node.js; Rust crate (rs-minimatch-core) and CLI |
| **Install** | npm install rs-minimatch |
| **Links** | [repository](https://github.com/dilukangelosl/rs-minimatch) · [documentation](https://www.npmjs.com/package/rs-minimatch) · [benchmark](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md) |

## Verdict

The README's comparison supports its modest claims: matching 10,000 paths takes 11.7 ms against minimatch's 31.0 ms (2.6x) and compiling 1,000 patterns 2.2 ms against 7.4 ms (3.4x). It also corrects its own premise: the 11-globstar ReDoS shape it was designed around now runs in about 1.3ms on minimatch 10.2.5, and it reports a 5.2-second extglob blowup it introduced and fixed.

**Why tier C:** First-party, comparison script committed, but one run (best-of-5) on an unnamed Apple Silicon machine, which the README calls directional.

## Use it when

- You compile many glob patterns or match large path lists with minimatch in Node.js
- You want glob matching with no exponential worst case

## Skip it when

- You need makeRe()/.regexp, '..' segment resolution or exact behaviour on the ~16 minimatch test cases it does not pass

## How it is fast

Patterns are parsed into a hand-written matcher evaluated by memoized dynamic programming over index pairs instead of being compiled to JavaScript regular expressions, which makes compilation cheap and rules out exponential backtracking by construction.

## What it costs

- A native addon per platform
- No regex export

## Problems with the evidence

- One run on one unnamed Apple Silicon machine; the README calls it directional
- About 180 of minimatch's 196 pattern test cases pass
- Version 0.1.1

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **A drop-in, Rust-powered replacement for [`minimatch`](https://www.npmjs.com/package/minimatch)**
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> backed by a hand-written matcher instead of compiled regex.
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> Measured on a single Apple Silicon (arm64) dev machine, one run each, `cargo build --release`. Not a controlled, multi-machine, statistically rigorous benchmark suite — treat these as directional
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> (`benchmarks/compare.js`, same generated data for both, best-of-5, identical process)
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> | Match 10,000 paths | 11.7 ms | 31.0 ms | **2.6x** | | Compile 1,000 patterns | 2.2 ms | 7.4 ms | **3.4x** | | 11 chained globstars / 30 segments (the PRD's ReDoS example) | 0.00 ms | 0.00 ms | **~1x** |
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> On the actual current package (v10.2.5) it runs in about 1.3ms
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> took **5.2 seconds at just 35 characters** before this fix
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> roughly 180 of 196 cases pass.
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/README.md)

> "minimatch": "^10.0.0"
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/benchmarks/package.json)

> license = "MIT"
>
> — [github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3…](https://github.com/dilukangelosl/rs-minimatch/blob/e8b97973537c0016de0deff3ca63510d362cd967/Cargo.toml)

</details>
