# emlop (Gentoo emerge.log parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Rust replacement for genlop and qlop; in its own harness 1.1-3x faster than qlop and 12-860x faster than genlop on common queries.

| | |
|---|---|
| **Beats** | genlop (Perl) and qlop from portage-utils (C), the standard Gentoo emerge.log tools |
| **Claimed result** | genlop / qlop / emlop in ms: genlop -l; qlop -m; emlop l 629 / 51 / 30; with -lut/-muUvt/-smu 861 / 83 / 48; gcc filter 556 / 13 / 11; date range 540 / 27 / 9; ongoing merge 747 / 50 / 45; emerge -p ETA genlop vs emlop 596 vs 24 (gcc), 3419 vs 26 (qt), 20740 vs 24 (kde). That is about 1.1-3x over qlop and 12-60x over genlop for log queries, up to about 860x for the kde ETA (derived from page data) |
| **Workload** | Common log, stats and ETA queries over benches/emerge.log (~10K merges) and three emerge -p outputs |
| **Metric** | latency (95th percentile of 50 runs, wall time) |
| **Hardware** | Ryzen 7 4700U with an SSD |
| **OS** | Gentoo Linux |
| **Toolchain** | release profile with lto = true, codegen-units = 1 (rustc version not stated) |
| **Measured** | 2025-02 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Gentoo and other Portage-based systems |
| **Install** | emerge app-portage/emlop, or cargo install emlop |
| **Links** | [repository](https://github.com/vincentdephily/emlop) · [documentation](https://docs.rs/emlop) · [benchmark](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md) |

## Verdict

A maintained comparison with a public harness (95th percentile of 50 runs, CPU governor pinned) shows emlop ahead of both tools on every command: 1.1-3x faster than the C qlop and 20-60x faster than genlop for log queries, and 25-860x faster than genlop for emerge -p ETAs. The commands are not identical (the doc lists the differences), and qlop is already fast enough that terminal time dominates.

**Why tier C:** First-party; the benchmark script and log are public and the CPU is named, but the rustc version and the genlop/qlop versions are not stated on the page.

## Use it when

- You run genlop for emerge -p ETAs, where it takes seconds to tens of seconds on large merge lists
- You want merge-time predictions with the speed of qlop plus richer output

## Skip it when

- You only use qlop for quick log listings: the gap to qlop is tens of milliseconds

## How it is fast

Parses emerge.log in a single streaming pass with byte-level field splitting in a compiled binary, keeps per-package history in hash maps for predictions, and reads Portage resume data directly instead of shelling out per package as genlop does for emerge -p estimates.

## What it costs

- GPL-3.0
- Different CLI from genlop and qlop

## Problems with the evidence

- Commands are comparable but not identical; the doc notes emlop always shows merge time and version and looks up resume data
- Tool versions of genlop and qlop are not recorded on the page
- Single laptop CPU; terminal rendering is part of the wall time

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Here are timings for some common commands (in milliseconds, 95th centile of 50 runs, see `benches/stdcomp.sh`) on a Ryzen 7 4700U with an SSD and the `benches/emerge.log` file with ~10K merges.
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -l; qlop -m; emlop l` | 629 | 51 | 30 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -lut; qlop -muUvt; emlop l -smu` | 861 | 83 | 48 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop gcc; qlop -m gcc; emlop l -e gcc` | 556 | 13 | 11 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -r --date 2020-10-08; qlop -stl; emlop l -ss -n` | 540 | 27 | 9 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `emerge dummybuild&;genlop -c;qlop -r;emlop p` | 747 | 50 | 45 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -p < emerge-p.gcc.out; emlop p < emerge-p.gcc.out` | 596 | n/a | 24 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -p < emerge-p.qt.out; emlop p < emerge-p.qt.out` | 3419 | n/a | 26 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> | `genlop -p < emerge-p.kde.out; emlop p < emerge-p.kde.out` | 20740 | n/a | 24 |
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/docs/COMPARISON.md)

> codegen-units = 1
>
> — [github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe…](https://github.com/vincentdephily/emlop/blob/24f254f77590f8f171861b120cb0fe434f4e7036/Cargo.toml)

</details>
