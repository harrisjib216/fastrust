# semver_rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Regex-based port of node-semver that parses npm ranges 3.9x faster than node-semver but 30x slower than the semver crate.

| | |
|---|---|
| **Beats** | node-semver (npm semver package) and the semver crate (steveklabnik/semver, used by Cargo) |
| **Claimed result** | Average per range: semver_node 32.68025751072961 µs, semver_rs 8.454935622317597 µs, steveklabnik/semver 0.27682403433476394 µs (semver_rs 3.9x faster than node-semver and 31x slower than semver, derived from page data) |
| **Workload** | Parse each npm version range collected from random packages and test whether 3.0.0 satisfies it |
| **Metric** | average time per range (µs) |
| **Toolchain** | cargo run --release |
| **Measured** | 2021-11 |
| **Last commit** | 2021-11-22 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add semver_rs |
| **Links** | [repository](https://github.com/gngeorgiev/semver_rs) · [documentation](https://docs.rs/crate/semver_rs) · [benchmark](https://github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640f45735753f/README.md) |

## Verdict

Parsing npm ranges and testing them against 3.0.0 averaged 8.45 µs with semver_rs against 32.68 µs for node-semver, but 0.277 µs for the semver crate, so it is about 30x slower than the Rust default (derived from page data). Its own README says it is slower than semver. The node-semver figure times each range once after a single warm-up call, so it mostly measures cold JIT code, and the Rust harness times single calls with SystemTime truncated to whole microseconds.

**Why tier C:** First-party script and results in the repository; hardware and toolchain aren't stated.

## Use it when

- You need npm-compatible range semantics that the semver crate rejects

## Skip it when

- You parse Cargo-style versions or performance matters: the semver crate was 30x faster

## How it is fast

It ports node-semver's regex-driven parser to Rust, so it runs compiled regexes instead of JavaScript; the semver crate is faster still because it uses a hand-written parser without regexes or per-token allocations.

## What it costs

- Regex-heavy parsing with many allocations

## Problems with the evidence

- Single-call timings truncated to whole microseconds
- node-semver measured mostly before JIT warm-up
- Hardware not stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> │    0    │     'semver_node'     │    14     │      451      │   1    │  32.68025751072961  │ │    1    │      'semver_rs'      │    14     │      451      │   1    │  8.454935622317597  │ │    2    │ 'steveklabnik/semver' │    11     │      445      │   10   │ 0.27682403433476394 │
>
> — [github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640…](https://github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640f45735753f/README.md)

> In conclussion `semver_rs` is faster than `semver_node` and slower than `steveklabnik/semver`.
>
> — [github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640…](https://github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640f45735753f/README.md)

> now.elapsed().unwrap().as_micros()
>
> — [github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640…](https://github.com/gngeorgiev/semver_rs/blob/90cf64d0049ef716211e15cfad3640f45735753f/bench/src/main.rs)

</details>
