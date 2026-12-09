# zerobrew (Homebrew client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> A Rust client for Homebrew's bottles; installed 100 formulae 7.8x faster than brew from a cold cache and 25x faster warm on an M3 Pro.

| | |
|---|---|
| **Beats** | Homebrew 7.0.10 (brew install), installing the same bottles from Homebrew's build farm |
| **Claimed result** | 100 packages, Homebrew vs zerobrew: cold 852.82s vs 108.73s (7.84x), warm 755.53s vs 29.91s (25.26x). Median package 7.5x faster cold and 62x faster warm; cold ranged from 1.7x (go) to 27x (certifi), warm from 4.0x (fontconfig) to 275x (p11-kit). python@3.14 17.85s vs 1.86s cold (9.61x), 17.10s vs 624ms warm (27.40x); node 32.46s vs 2.08s cold (15.58x); llvm 17.09s vs 6.09s cold (2.81x). On an ~80 Mbit/s connection the overall cold speedup was 3.7x |
| **Workload** | Installing each of 100 Homebrew formulae (with all dependencies) from an empty state: cold = package and dependencies uninstalled and download cache empty; warm = uninstalled but downloads from the cold run cached. Run with just bench --full on a machine with nothing installed in Homebrew. |
| **Metric** | install wall time |
| **Hardware** | MacBook Pro (M3 Pro, 18 GB RAM), wired, ~436 Mbit/s download bandwidth |
| **OS** | macOS 26.6.2 |
| **Toolchain** | Rust 1.96 (rust-toolchain.toml); release profile opt-level 3, lto = "fat", codegen-units = 1, panic = "abort" |
| **Measured** | 2026-10-23 |
| **Last commit** | 2026-12-03 |
| **Platforms** | macOS and Linux |
| **Install** | curl -fsSL https://zerobrew.rs/install \| bash (or brew install zerobrew) |
| **Links** | [repository](https://github.com/zerobrewhq/zerobrew) · [benchmark](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md) |

## Verdict

On 100 popular formulae zerobrew 0.4.2 installed the set 7.8x faster than Homebrew from a cold cache and 25x faster warm, with the median package 7.5x cold and 62x warm and no package slower. Both tools install the same bottles, so the gain is in what happens after download; cold installs are bandwidth-bound (3.7x overall on an ~80 Mbit/s link) and the warm figure partly reflects zerobrew keeping unpacked kegs in its store.

**Why tier A:** First-party, but the benchmark is a repository recipe (just bench --full), the machine, macOS version, both tool versions and bandwidth are stated, the toolchain is pinned to Rust 1.96 with a fat-LTO release profile, and raw per-run results are committed under results/.

## Use it when

- Installing many bottled formulae, especially in CI or fresh machines where brew's per-package overhead dominates
- Reinstalling packages whose bottles are already cached, where the warm path is 4x to 275x faster
- You want Homebrew's packages without Homebrew's Ruby runtime on the install path

## Skip it when

- You need formulae built from source, casks or Homebrew features zerobrew does not implement; the README calls it experimental and recommends running it alongside Homebrew
- Your installs are limited by a slow network link, where the cold gain shrinks toward the download time
- Disk space is tight: zerobrew keeps both the bottle and the unpacked keg after an uninstall

## How it is fast

It installs the same pre-built bottles but skips Homebrew's per-install Ruby formula evaluation: downloads go into a content-addressed store, binaries are relocated in process rather than by running install_name_tool and re-signing one at a time, and packages are linked from the store, so a repeated install pays for the download once. Since 0.4.2 it also builds the ca-certificates bundle in process instead of running the post-install step.

## What it costs

- Extra disk use for the content-addressed store of unpacked kegs
- Depends entirely on Homebrew's formulae and bottle build farm; source builds fall back to Homebrew's Ruby DSL

## Problems with the evidence

- First-party benchmark on one laptop and network; cold numbers depend heavily on bandwidth (3.7x overall at ~80 Mbit/s two days earlier)
- Warm installs compare zerobrew reusing an unpacked keg from its store against brew re-extracting a cached bottle, so part of the warm gain is a storage-for-time trade
- Post-install steps zerobrew has not ported (fontconfig's fc-cache) run at Homebrew speed and cap fontconfig, harfbuzz, cairo and pango under 10x warm
- The repository moved from lucasgelfond/zerobrew to zerobrewhq/zerobrew

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | **Overall (100 packages)** | 852.82s | 108.73s | **7.84x** | 755.53s | 29.91s | **25.26x** |
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> The median package was 7.5x faster cold and 62x faster warm. Per package, cold ranged from 1.7x (go) to 27x (certifi) and warm from 4.0x (fontconfig) to 275x (p11-kit).
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> | python@3.14 | 17.85s | 1.86s | 9.61x | 17.10s | 624ms | 27.40x |
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> | node | 32.46s | 2.08s | 15.58x | 31.18s | 889ms | 35.07x |
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> | llvm | 17.09s | 6.09s | 2.81x | 10.51s | 172ms | 61.10x |
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> Measured on 2026-10-23 with zerobrew 0.4.2 and Homebrew 7.0.10 on macOS 26.6.2, MacBook Pro (M3 Pro, 18 GB RAM), wired, ~436 Mbit/s download bandwidth.
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> came out at 3.7x cold overall, with go and llvm at the speed of the download, while the median package was still 6.2x.
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> Warm installs use more disk. After an uninstall brew keeps the bottle, we keep the bottle and the unpacked keg in the store.
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> zerobrew **does the relocation in-process** and links from a content-addressed store, so it pays for the download once and almost nothing after.
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> To reproduce, run `just bench --full results/` on a machine with nothing installed in Homebrew.
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

> channel = "1.96"
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/rust-toolchain.toml)

> [profile.release] opt-level = 3 lto = "fat" codegen-units = 1 panic = "abort"
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/Cargo.toml)

> The same run on a ~80 Mbit/s connection two days earlier
>
> — [github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4…](https://github.com/zerobrewhq/zerobrew/blob/52094783e2cc45fc01a3bdcf417f7c4a28bf0813/README.md)

</details>
