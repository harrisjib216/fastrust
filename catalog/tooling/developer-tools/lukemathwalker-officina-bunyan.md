# bunyan-rs (bunyan log pretty-printer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust port of the bunyan log viewer, 'roughly 5x' faster than npx bunyan on a 4,092-line file, mostly Node and npx start-up.

| | |
|---|---|
| **Beats** | The Node.js bunyan CLI (npm bunyan) |
| **Claimed result** | "roughly 5x faster" on the bundled benchmark log file |
| **Workload** | Pretty-print a 4,092-line bunyan JSON log file piped on stdin |
| **Metric** | wall-clock time of the whole script (time) |
| **Measured** | 2020-10 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install bunyan |
| **Links** | [repository](https://github.com/LukeMathWalker/officina) · [documentation](https://crates.io/crates/bunyan) · [benchmark](https://github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23dc1106b6ab8e8/bunyan/README.md) |

## Verdict

The README calls bunyan-rs 'roughly 5x faster' and itself labels the benchmark 'very non-scientific and highly inaccurate'. The script pipes a 4,092-line log into `npx bunyan` and times the whole shell script, so npx package resolution and Node start-up are inside the measurement. No timings, hardware or versions are given. The speed-up is believable for this short a file, but it is not a measure of formatting throughput.

**Why tier D:** Directional first-party statement with the scripts and log file in the repository but no published numbers beyond 'roughly 5x'.

## Use it when

- Reading bunyan-format logs (e.g. from tracing-bunyan-formatter) without installing Node.js

## Skip it when

- You need file arguments, -c/--condition filtering, DTrace snooping (-p) or output formats other than long, which the README lists as unsupported

## How it is fast

A native binary with no Node.js or npx start-up, parsing each line with serde_json and writing formatted output.

## What it costs

- Subset of the bunyan CLI: stdin input, long format and UTC times only

## Problems with the evidence

- Measures npx and Node start-up together with formatting
- No numbers beyond 'roughly 5x'
- Author calls the benchmark highly inaccurate

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> On my system `bunyan-rs` is roughly 5x faster on this very non-scientific and highly inaccurate benchmark - your mileage may vary.
>
> — [github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23…](https://github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23dc1106b6ab8e8/bunyan/README.md)

> time ./benchmark_js.sh benchmark_logs.txt
>
> — [github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23…](https://github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23dc1106b6ab8e8/bunyan/README.md)

> cat $1 | npx bunyan
>
> — [github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23…](https://github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23dc1106b6ab8e8/bunyan/benchmark_js.sh)

> cat ${1} | ./target/release/bunyan
>
> — [github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23…](https://github.com/LukeMathWalker/officina/blob/0521f24422cc316af21b4c87a23dc1106b6ab8e8/bunyan/benchmark_rs.sh)

</details>
