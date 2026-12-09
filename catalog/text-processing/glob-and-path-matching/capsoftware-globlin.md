# Globlin (Rust napi-rs drop-in replacement for the glob v13 npm package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Glob and path matching](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> A glob v13 drop-in in Rust that is 2-3x faster than glob but no faster than the pure-JS fast-glob on recursive patterns.

| | |
|---|---|
| **Beats** | glob v13 (isaacs/node-glob, the most-installed file globbing package); fast-glob is also measured |
| **Claimed result** | 100,000 files, Apple M1 Pro: **/*.js 150ms vs glob 318ms (2.1x) and fast-glob 132ms (0.9x); *.js 9ms vs 30ms (3.4x); level0/**/*.js 1.7x; static patterns 5.6x; overall 2.8x faster than glob |
| **Workload** | Globbing generated fixture trees of 303, 20,003 and 100,000 files with static, simple, recursive and brace patterns |
| **Metric** | time per glob call |
| **Hardware** | Apple M1 Pro, SSD |
| **OS** | macOS |
| **Toolchain** | napi-rs; Node version not stated |
| **Last commit** | 2026-02-11 |
| **Platforms** | Prebuilt napi-rs binaries for macOS, Linux and Windows |
| **Install** | npm install globlin |
| **Links** | [repository](https://github.com/CapSoftware/globlin) · [documentation](https://www.npmjs.com/package/globlin) · [benchmark](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md) |

## Verdict

The tables support "2-3x faster than glob v13": 1.7x to 3.4x on a 100,000-file tree (**/*.js 150 ms against 318 ms), and 5.6x to 7.5x on static patterns. The same tables show that fast-glob, which is pure JavaScript, is level with Globlin on recursive patterns (**/*.js 132 ms against 150 ms, 0.9x). So the gain is over glob's implementation, not something only Rust can deliver. The README sums this up itself: "competitive with fast-glob".

**Why tier C:** First-party; benchmark scripts are in the repository (npm run bench:*), and the machine (Apple M1 Pro, SSD) is stated, but not Node version or run counts.

## Use it when

- You depend on glob v13's exact API and options and want a 2-3x faster drop-in

## Skip it when

- You can use fast-glob, which matches it on recursive patterns without a native addon

## How it is fast

Patterns are compiled once in Rust and the walk is pruned by literal prefixes and depth limits, so fewer directories are read. Static patterns become direct stat lookups with no traversal.

## What it costs

- Native addon per platform
- Beta version

## Problems with the evidence

- First-party, no Node version
- Glob is I/O-bound; gains depend on the filesystem

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks comparing globlin vs glob v13 vs fast-glob (Apple M1 Pro, SSD):
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> | `**/*.js` | 318ms | 132ms | 150ms | **2.1x** | 0.9x |
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> | `*.js` | 30ms | 12ms | 9ms | **3.4x** | **1.4x** | | `level0/**/*.js` | 231ms | 126ms | 134ms | **1.7x** | 0.9x | | Static patterns | 0.05ms | 0.02ms | 0.01ms | **5.6x** | **2.2x** |
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> | Static (`package.json`) | **7.5x** | **3.2x** |
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> **Overall: 2.8x faster than glob, competitive with fast-glob.**
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> ### Large Directory (100,000 files)
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/README.md)

> "license": "MIT"
>
> — [github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f…](https://github.com/CapSoftware/globlin/blob/ee017cecaf20ef79492ce98eb19439f21ee343cf/package.json)

</details>
