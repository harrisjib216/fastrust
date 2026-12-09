# RBS Sentinel (Rust RBS signature generator for Rails, shipped as a gem)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust binary wrapped in a Ruby gem` · `MIT OR Apache-2.0` · 🟢 active

> A Rust replacement for rbs-inline that generated one app's 174 RBS files in 306 ms vs 2.54 s (about 8x) in a single, start-up-heavy run.

| | |
|---|---|
| **Beats** | rbs-inline, the standard Ruby tool that generates RBS signatures from inline annotations |
| **Claimed result** | README: inline-rbs 174 files 2.540s 76.8 MB vs sentinel 174 files 306ms 9.7 MB; '~8x faster, ~8x less memory, identical output'. |
| **Workload** | Generate RBS signatures for the 174 annotated files of a 5,000+ file production Rails application. |
| **Metric** | wall time and peak memory |
| **Last commit** | 2026-10-04 |
| **Platforms** | Prebuilt binaries in the gem for Linux and macOS (x86_64, aarch64) and Windows x86_64 |
| **Install** | gem 'rbs-sentinel' in the Gemfile development group |
| **Links** | [repository](https://github.com/andygauge/rbs-sentinel) · [documentation](https://andygauge.github.io/rbs-sentinel/) · [benchmark](https://github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0cd3a40a3aad2b/README.md) |

## Verdict

One unrepeated run on a private Rails app: 174 files generated in 306ms with 9.7 MB peak memory against rbs-inline's 2.540s and 76.8 MB, about 8x (8.3x derived from page data). With only 174 files, much of rbs-inline's time is likely Ruby and Bundler start-up, and the project's own docs present the same two numbers once as a one-shot generation and once as a per-save watcher comparison. No hardware, Ruby or rbs-inline version is given.

**Why tier C:** First-party, single run on a closed-source app with no hardware, versions or benchmark script.

## Use it when

- You regenerate RBS often (on save or in CI) and Ruby start-up dominates
- You want signatures without adding a magic header to every file

## Skip it when

- You need exact rbs-inline semantics for annotations it does not cover
- Generation time is not a bottleneck for you

## How it is fast

A native binary parses Ruby source and annotations itself, so there is no Ruby VM or Bundler boot and no Ruby object allocation per file; a built-in watcher avoids spawning a Ruby process per save.

## What it costs

- A native binary in the gem instead of a pure-Ruby tool
- Separate implementation of the annotation grammar that can drift from rbs-inline

## Problems with the evidence

- Single run on a private codebase; no hardware, Ruby or rbs-inline version
- Only 174 files, so process start-up is a large share of rbs-inline's time
- The docs describe the same numbers as both a one-shot and a watcher comparison

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | inline-rbs | 174 | 2.540s | 76.8 MB | yes | | sentinel | 174 | 306ms | 9.7 MB | no |
>
> — [github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0c…](https://github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0cd3a40a3aad2b/README.md)

> ~8x faster, ~8x less memory, identical output.
>
> — [github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0c…](https://github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0cd3a40a3aad2b/README.md)

> Benchmarked on a production Rails app (5,000+ files):
>
> — [github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0c…](https://github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0cd3a40a3aad2b/README.md)

> | inline-rbs (external fswatch) | 2.540s | 76.8 MB | | Sentinel (built-in watcher) | 306ms | 9.7 MB |
>
> — [github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0c…](https://github.com/andygauge/rbs-sentinel/blob/51c8f5702ce8de1730bc2cf7dc0cd3a40a3aad2b/book/src/how-it-works.md)

</details>
