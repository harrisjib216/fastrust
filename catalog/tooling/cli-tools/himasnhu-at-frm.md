# frm / fast_delete (parallel file deletion, against rm -rf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `BSD-3-Clause` · 🟡 stale

> 'Faster' rm -rf alternative whose only published evidence is 0.276 s vs 0.285 s from single runs on 1,687 files.

| | |
|---|---|
| **Beats** | rm -rf on the same directory |
| **Claimed result** | rm -rf 0m0.285s vs frm 0m0.276s; frm summary: 1687/1687 files, 267.32ms |
| **Workload** | Deleting a generated directory of 1,687 files in 9 directories |
| **Metric** | wall time (single run) |
| **Last commit** | 2024-12-11 |
| **Platforms** | Linux, macOS |
| **Install** | cargo install fast_delete |
| **Links** | [repository](https://github.com/Himasnhu-AT/frm) · [documentation](https://docs.rs/crate/fast_delete) · [benchmark](https://github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9a5505/Readme.md) |

## Verdict

The crate's description promises 'Faster file deletion', but the README's evidence is one timing of each tool deleting 1,687 files: 0.285 s for rm -rf and 0.276 s for frm, a 3% difference from single runs, which is within run-to-run noise for a filesystem operation. The repository's hyperfine script writes to performance.md, but that file is empty, and the crate has seen a single 0.0.1 release in December 2024.

**Why tier C:** First-party; a hyperfine script and data generator exist, but the published figure is a single unrepeated timing with no hardware or filesystem stated.

## Skip it when

- Anywhere rm -rf works; no measured advantage

## How it is fast

Walks the tree with walkdir and deletes files from a thread pool, then removes the directories.

## What it costs

- Progress bar output; fewer safety checks than rm

## Problems with the evidence

- Single unrepeated timings
- Tiny workload

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> description = "Faster file deletion written in Rust, alternative to rm"
>
> — [github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9…](https://github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9a5505/Cargo.toml)

> | rm -rf  | 0m0.285s | | frm     | 0m0.276s |
>
> — [github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9…](https://github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9a5505/Readme.md)

> Files processed: 1687/1687 Directories removed: 9 Time taken: 267.32ms
>
> — [github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9…](https://github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9a5505/Readme.md)

> hyperfine --export-markdown performance.md \
>
> — [github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9…](https://github.com/Himasnhu-AT/frm/blob/e3392f955a37e5f1bbb15a735802cfe3cf9a5505/bench.sh)

</details>
