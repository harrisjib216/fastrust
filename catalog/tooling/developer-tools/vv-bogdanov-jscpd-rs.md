# jscpd-rs (copy-paste detector, against jscpd)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Native port of the jscpd copy-paste detector with its CLI flags, config and report formats; 53-58x faster than upstream on React, Next.js and Prometheus.

| | |
|---|---|
| **Beats** | Upstream jscpd (Node.js), the common copy-paste detector in CI quality gates, run with the same flags |
| **Claimed result** | Average wall time, Rust vs upstream jscpd, June 3, 2026: React (JavaScript) 0.197325s vs 10.413453s (52.77x); Next.js (TypeScript) 0.270786s vs 14.983243s (55.33x); Prometheus (Go) 0.083162s vs 4.842499s (58.23x); vscode 1.464358s vs still running after more than nine minutes |
| **Workload** | Whole-repository duplicate detection (min 20 tokens, 3 lines) on shallow clones of facebook/react, vercel/next.js and prometheus/prometheus, reports compared for coverage |
| **Metric** | wall time (average of the configured runs) |
| **Toolchain** | Rust 1.93+ release build; upstream jscpd checked out from its repository and run with node |
| **Measured** | 2026-06-03 |
| **Last commit** | 2026-06-03 |
| **Platforms** | Prebuilt Linux, macOS and Windows binaries via npm; cargo install elsewhere |
| **Install** | npm install -g jscpd-rs (or cargo install jscpd-rs) |
| **Links** | [repository](https://github.com/vv-bogdanov/jscpd-rs) · [documentation](https://docs.rs/jscpd-rs) · [benchmark](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/docs/public-benchmark-suite.md) |

## Verdict

On shallow clones of React, Next.js and Prometheus it ran 52.77x-58.23x faster than upstream jscpd with the same options, and a coverage gate checks that it reports every duplicated line jscpd does. Part of the gap is parallelism (jscpd-rs scans files with rayon, jscpd is single-threaded Node) and the machine and core count are not stated; on vscode upstream ran more than nine minutes against 1.46 s.

**Why tier C:** First-party; the benchmark and compatibility scripts are in the repository and a release gate fails below 45x, but the recorded numbers do not say which machine produced them, and averages are over a few runs.

## Use it when

- CI duplication gates with jscpd that take tens of seconds or minutes per run
- Large monorepos where upstream jscpd runs out of memory or time

## Skip it when

- You need jscpd's exact pairs and token totals: only line coverage is gated, and extra findings are allowed
- Plugins or reporters of upstream jscpd that the port does not cover

## How it is fast

Files are tokenized and hashed in parallel in native code rather than in one Node.js process, and the rolling-hash clone detection runs without JavaScript object overhead; upstream also ran out of memory on Kubernetes with the default Node heap.

## What it costs

- A reimplementation that must track jscpd's detector and report formats

## Problems with the evidence

- Hardware and core count not stated; jscpd-rs is multithreaded and jscpd is not
- Benchmarks on shallow clones at one commit each, three repositories
- Single author; no release since June 2026
- Upstream has since been rewritten: jscpd's own author, now a direct competitor, timed jscpd-rs (npm v0.1.12) at 111 ms against 84 ms for the Rust-based jscpd v5 on upstream's 547-file, 21,645-line fixtures directory (one wall-clock run, Apple Silicon); that benchmark does not include the Node.js jscpd v4 this project compares against, so it neither confirms nor refutes the 53-58x figure.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> Recorded public benchmark baselines show 50x+ speedups over upstream on the covered repositories. The compatibility gate is coverage-first: on the same inputs and options, `jscpd-rs` must not miss duplicated source lines reported by upstream `jscpd`.
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/README.md)

> | `react` | `f0dfee3` | `javascript` | 0.197325s | 10.413453s | 52.77x | pass | | `next` | `2bbb67b9` | `typescript` | 0.270786s | 14.983243s | 55.33x | pass | | `prometheus` | `a0524ee` | `go` | 0.083162s | 4.842499s | 58.23x | pass |
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/docs/public-benchmark-suite.md)

> Recorded release-candidate measurements on June 3, 2026:
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/docs/public-benchmark-suite.md)

> On May 31, 2026, Rust completed the timing run in `1.464358s` at commit `e4074382`, while upstream was still running after more than nine minutes
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/docs/public-benchmark-suite.md)

> `kubernetes` was also checked as a Go stress case, but upstream `jscpd` ran out of memory with the default Node heap
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/docs/public-benchmark-suite.md)

> Extra Rust duplicates are allowed while compatibility converges
>
> — [github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb8…](https://github.com/vv-bogdanov/jscpd-rs/blob/42ecfa75610520db11a5b29ac53cb80d145d8054/README.md)

> Six copy/paste detection tools were benchmarked against the `fixtures/` directory (547 files, 21,645 lines across 150+ language formats).
>
> — [raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf32…](https://raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> **Hardware:** Apple Silicon (Darwin arm64)
>
> — [raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf32…](https://raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> | jscpd@5 | 84ms | 347 | 212 | 9,133 | | jscpd-rs | 111ms | 360 | 222 | 10,317 |
>
> — [raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf32…](https://raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

> - **jscpd-rs** (npm v0.1.12) reports 222 clones and 10,317 duplicate lines
>
> — [raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf32…](https://raw.githubusercontent.com/kucherenko/jscpd/a3fb4a40ee9e4142da1bbf321fc9d50d0687c6a3/benchmark/BENCHMARK.md)

</details>
