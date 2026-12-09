# hors (howdoi in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟡 stale

> Rust rewrite of the howdoi Stack Overflow CLI with concurrent fetching and caching; its speed comparison is three network-bound runs with different arguments.

| | |
|---|---|
| **Beats** | howdoi, the Python command-line tool it reimplements |
| **Claimed result** | Wall time over 3 runs: hors 2.55, 3.68, 2.55 secs vs howdoi 3.48, 3.65, 3.34 secs; user time hors 232.71-252.02 millis vs howdoi 303.67-319.07 millis |
| **Workload** | Search 'mysql create table with column comment' via Bing and print full Stack Overflow answers, with the local cache cleared before each run |
| **Metric** | Wall-clock and user CPU time (fish `time`) |
| **OS** | macOS (implied by ~/Library/Caches) |
| **Measured** | 2020-10 |
| **Last commit** | 2024-03-07 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install hors |
| **Links** | [repository](https://github.com/WindSoilder/hors) · [documentation](https://docs.rs/hors) · [benchmark](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md) |

## Verdict

Three timed runs each put hors at 2.55, 3.68 and 2.55 s and howdoi at 3.48, 3.65 and 3.34 s, a mean of about 2.9 s against 3.5 s (derived from page data), and hors uses less CPU (about 0.24 s user vs 0.30 s). But the commands differ (hors asked for 10 answers, howdoi for 4 with colour on), each run hits Bing and Stack Overflow over the network, and the author notes it 'highly depends on network information'. Three runs of a network-bound command cannot separate a 20% difference from noise.

**Why tier D:** Three first-party runs of a network-bound command with different arguments for each tool; no hardware, versions or date.

## Use it when

- You want howdoi-style answers without a Python install

## Skip it when

- You need a measured speedup: the published comparison is within network noise

## How it is fast

A native binary with no interpreter start-up, fetches several answers concurrently with tokio, and caches answers locally.

## What it costs

- Depends on scraping search engines and Stack Overflow HTML, which breaks when they change

## Problems with the evidence

- hors was run with -n 10 and howdoi with -n 4 -c, so the workloads differ
- Three runs each, dominated by network latency to Bing and Stack Overflow
- No versions, hardware or date; howdoi itself has not had a release since 2022

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> time hors mysql create table with column comment -a -n 10 --paging never -e bing
>
> — [github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b…](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md)

> Executed in    2.55 secs   fish           external    usr time  232.71 millis  150.00 micros  232.56 millis    sys time   16.68 millis  562.00 micros   16.12 millis  Executed in    3.68 secs   fish           external    usr time  252.02 millis  125.00 micros  251.90 millis    sys time   19.18 millis  550.00 micros   18.63 millis  Executed in    2.55 secs   fish           external    usr time  237.…
>
> — [github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b…](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md)

> time howdoi mysql create table with column comment -a -n 4 -e bing -c
>
> — [github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b…](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md)

> Executed in    3.48 secs   fish           external    usr time  303.67 millis  127.00 micros  303.54 millis    sys time   52.53 millis  601.00 micros   51.93 millis  Executed in    3.65 secs   fish           external    usr time  305.37 millis  111.00 micros  305.26 millis    sys time   53.16 millis  549.00 micros   52.61 millis  Executed in    3.34 secs   fish           external    usr time  319.…
>
> — [github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b…](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md)

> But please note that this simple benchmark is not precise, it highly depends on network information.
>
> — [github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b…](https://github.com/WindSoilder/hors/blob/9d649ff04470fafdf6175d23dfe5718b1b438147/README.md)

</details>
