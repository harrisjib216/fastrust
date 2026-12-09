# nodejs-semver (npm-compatible SemVer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> npm-style semver version and range parser for Rust package tooling; 2x to 25x faster than the node-semver crate it forked from, and 1.2x to 2.5x faster than vlt's semantic-versions.

| | |
|---|---|
| **Beats** | The node-semver crate 2.2.0 (felipesere/node-semver-rs, nom-based), the Rust crate nodejs-semver was forked from; vlt's semantic-versions 1.0.0 in a second table |
| **Claimed result** | nodejs-semver 7.0.0 vs node-semver 2.2.0, Criterion slope estimates: parse version "1.2.3" 9.40 ns vs 239.25 ns (25.46×); prerelease-and-build version 217.90 ns vs 501.74 ns (2.30×); range "^1.2.3" 150.72 ns vs 859.02 ns (5.70×); a two-set \|\| range 713.99 ns vs 1426.52 ns (2.00×). nodejs-semver 8.0.0 vs semantic-versions 1.0.0 on vlt's benchmark: parse a range 99.0 ns vs 244.6 ns (2.47×), select the highest matching version 707.9 ns vs 1,072.4 ns (1.51×), parse a version 18.3 ns vs 21.8 ns (1.19×). |
| **Workload** | Micro-benchmarks of Version::parse and Range::parse on fixed strings; and vlt's corpus of 5,398 published versions and 1,996 ranges (parse, clone-and-sort, 15,604 satisfaction checks, 116 max-satisfying queries) |
| **Metric** | time per operation (ns) |
| **Hardware** | Apple M4 |
| **OS** | macOS 15.7.5 (aarch64) |
| **Toolchain** | Rust 1.98.1, Cargo bench profile, Criterion 0.5.1 (100 samples, 1 s warm-up, 3 s measurement) |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; MSRV 1.85; serde optional |
| **Install** | cargo add nodejs-semver |
| **Links** | [repository](https://github.com/cijiugechu/nodejs-semver) · [documentation](https://docs.rs/nodejs-semver) · [benchmark](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md) |

## Verdict

In the same Criterion setup, nodejs-semver 7.0.0 parsed versions and ranges 2.0x to 25.5x faster than node-semver 2.2.0, and 8.0.0 beat vlt's semantic-versions on all five workloads of vlt's own benchmark (1.19x to 2.47x). Both runs state machine, OS, Rust version and method.

**Why tier A:** First-party, but with hardware, OS, Rust 1.98.1, Criterion settings and the benchmark code (vlt's upstream benchmark pinned to a commit, plus benches/ in the repo) all given.

## Use it when

- You parse or match many npm package.json ranges in Rust, for example in a package manager or bundler
- You need max_satisfying/min_satisfying or inc/diff, which node-semver 2.2.0 lacks

## Skip it when

- You need Cargo-style requirements: use the semver crate, as npm and Cargo semantics differ
- You rely on node-semver's rich miette diagnostics for parse errors; nodejs-semver returns a lightweight error

## How it is fast

Hand-written parsers with fast paths for common inputs replace node-semver's nom combinators, and versions and single comparator sets use compact storage; prerelease identifiers are validated up front but materialized lazily on first access.

## What it costs

- Parse errors carry a fixed message rather than source spans
- Breaking API changes across major versions (8.0 changed wildcard range handling)

## Problems with the evidence

- Both tables are first-party, run on one Apple M4 machine
- The node-semver comparison uses nodejs-semver 7.0.0; the current 8.x was only compared with semantic-versions
- Per-operation micro-benchmarks; real tools also pay for I/O and registry metadata parsing

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> The following compares the Rust crates **`nodejs-semver` 7.0.0** and **`node-semver` 2.2.0**, their latest stable releases on crates.io as of 2026-10-04 ([nodejs-semver](https://crates.io/crates/nodejs-semver), [node-semver](https://crates.io/crates/node-semver)).  Measured on an Apple M4, macOS 15.7.5 (aarch64), with Rust 1.98.1 and Cargo's optimized bench profile. Each case uses Criterion 0.5.1 …
>
> — [github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806…](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md)

> | Workload | `nodejs-semver` 7.0.0 | `node-semver` 2.2.0 | Speedup | | --- | ---: | ---: | ---: | | `Version::parse("1.2.3")` | 9.40 ns | 239.25 ns | 25.46× | | `Version::parse("1.2.3-rc.4+build.7")` | 217.90 ns | 501.74 ns | 2.30× | | `Range::parse("1.2.3")` | 71.57 ns | 766.80 ns | 10.71× | | `Range::parse("^1.2.3")` | 150.72 ns | 859.02 ns | 5.70× | | `Range::parse(">=1.2.3 <2.0.0")` | 280.56 n…
>
> — [github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806…](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md)

> `nodejs-semver` 8.0.0 and `semantic-versions` 1.0.0 were measured in the same executable on an Apple M4 running macOS 15.7.5 and Rust 1.98.1. Times are the median of three full runs of vlt's benchmark at commit `91fc266`. Each run uses 15 samples of 250 ms after warm-up. Speedup is
>
> — [github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806…](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md)

> | Workload | `nodejs-semver` 8.0.0 | `semantic-versions` 1.0.0 | Speedup | | --- | ---: | ---: | ---: | | Parse a version | 18.3 ns | 21.8 ns | 1.19× | | Clone and sort, per version | 52.9 ns | 80.7 ns | 1.53× | | Parse a range | 99.0 ns | 244.6 ns | 2.47× | | Match a parsed version and range | 4.1 ns | 5.8 ns | 1.41× | | Select the highest matching version | 707.9 ns | 1,072.4 ns | 1.51× |
>
> — [github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806…](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md)

> The corpus has 5,398 published versions and 1,996 ranges accepted by both libraries. Parsing measures whether the operation succeeds and drops the result. `nodejs-semver` validates the complete suffix and materializes typed identifiers on first access. The matching workload performs 15,604 checks on parsed values. Each of the 116 selection queries parses its range and scans the package's already p…
>
> — [github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806…](https://github.com/cijiugechu/nodejs-semver/blob/76df6a0410d79932641009e806063a04ce75763e/README.md)

</details>
