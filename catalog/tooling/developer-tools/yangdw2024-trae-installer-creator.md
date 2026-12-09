# ForgePack / trae-installer-creator (Rust Windows installer builder for Inno Setup .iss scripts)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Win32)` · `MIT` · 🟢 active

> A Rust Inno Setup-compatible installer builder that makes smaller installers and builds faster; like-for-like compression gains are about 1.0x-1.3x.

| | |
|---|---|
| **Beats** | Inno Setup 7 (ISCC.exe) |
| **Claimed result** | Tier 0 build 5.5 ms vs 389.8 ms (brotli vs lzma2); 500 MiB build brotli/4 2.51 s vs lzma2/fast 11.06 s, zlib/6 6.61 s vs zip/6 8.83 s; 5 GiB span store 407.57 s vs 515.24 s, zlib/1 577.41 s vs zip/1 590.13 s; 500 MiB uninstall 7.64 s vs 1.36 s (slower) |
| **Workload** | Build, silently install and uninstall installers for payloads from one 16 B file to 10 x 512 MiB files with 1.5 GB disk spanning |
| **Metric** | wall time per build, install and uninstall; output size |
| **Hardware** | Windows 11 x64 machine (CPU and disk not stated) |
| **OS** | Windows 11 x64 |
| **Toolchain** | ForgePack (forgecc) v3.1 vs Inno Setup 7 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Windows x64; distributed via npm and PyPI |
| **Install** | pip install trae-installer-creator |
| **Links** | [repository](https://github.com/yangdw2024/trae-installer-creator) · [documentation](https://pypi.org/project/trae-installer-creator/) · [benchmark](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md) |

## Verdict

The biggest build-time gaps compare different compressors or fixed start-up costs. In tiers 0-3, ForgePack's brotli or zlib runs against Inno's lzma2, and ISCC takes 389.8 ms even to package a 16 B file, so 5.5 ms vs 389.8 ms reflects compiler start-up, not packaging speed. With the same algorithm on 500 MiB, the gap is smaller: zlib/6 6.61 s vs Inno zip/6 8.83 s. On 5 GiB spanning: store 407.57 s vs 515.24 s, and zlib/1 577.41 s vs zip/1 590.13 s. Inno uninstalls the 500 MiB single file much faster (1.36 s vs 7.64 s). ForgePack's installers are smaller (714,586 B vs 2,089,156 B minimum) and it uninstalls the 5 GiB case faster. No CPU or disk is named, and the .iss support covers core sections only (no [Code] Pascal Script).

**Why tier C:** First-party with a committed benchmark script, but only 'Windows 11 x64' as hardware and no committed results.

## Use it when

- You build simple .iss installers and want small stubs or multi-GB spanned payloads

## Skip it when

- Your .iss uses [Code] Pascal Script
- You need fast uninstall of single large files

## How it is fast

A small native stub with streaming solid compression (brotli, zlib or store) and constant-memory disk spanning, instead of Inno's compiler and lzma2 defaults.

## What it costs

- Core .iss sections only

## Problems with the evidence

- Small-tier comparisons are brotli/zlib vs lzma2 and dominated by ISCC start-up
- Hardware not stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **Tier 0** (`1 file, 16 B`) | **ForgePack `brotli`** | **5.5 ms** | **714,586 B** (~0.68 MiB) | **70.6 ms** | **99.7 ms** | | | Inno Setup 7 `lzma2` | 389.8 ms | 2,089,156 B (~1.99 MiB) | 355.1 ms | 781.5 ms |
>
> — [github.com/yangdw2024/trae-installer-creator/blob/598f70c24b0239730…](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md)

> | **Tier 4** (`25 files, 500.0 MiB`) | **ForgePack `brotli/4`** | **2.51 s** | **200.69 MiB** | 8.80 s | 7.64 s | | *(300 MiB JSONL + 200 MiB bin)* | **ForgePack `zlib/6`** | **6.61 s** | 201.74 MiB | **6.89 s** | 7.46 s | | | Inno Setup 7 `lzma2/fast` | 11.06 s | 202.05 MiB | 10.77 s | **1.36 s** | | | Inno Setup 7 `zip/6` | 8.83 s | 203.09 MiB | 12.03 s | **1.23 s** |
>
> — [github.com/yangdw2024/trae-installer-creator/blob/598f70c24b0239730…](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md)

> | **ForgePack `store + 1.5G span`** | **407.57 s** | **5.00 GiB** (4 vols) | **519.93 s** | **160.0 ms** | | Inno Setup 7 `none + 1.5G span` | 515.24 s | 5.00 GiB (4 vols) | 663.15 s | 953.0 ms | | **ForgePack `zlib/1 + 1.5G span`** | **577.41 s** | 3.51 GiB (3 vols) | **483.93 s** | **224.2 ms** | | Inno Setup 7 `zip/1 + 1.5G span` | 590.13 s | **3.51 GiB** (3 vols) | 576.18 s | 1,396.2 ms |
>
> — [github.com/yangdw2024/trae-installer-creator/blob/598f70c24b0239730…](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md)

> All numbers below were measured end-to-end on Windows 11 x64 (`forgecc.exe` v3.1 vs Inno Setup 7 `ISCC.exe`)
>
> — [github.com/yangdw2024/trae-installer-creator/blob/598f70c24b0239730…](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md)

> | **`.iss` Script Compatibility** | Core sections + constants + CLI + GUI | Full `.iss` + `[Code]` Pascal Script | N/A (`.spec` / Python CLI) |
>
> — [github.com/yangdw2024/trae-installer-creator/blob/598f70c24b0239730…](https://github.com/yangdw2024/trae-installer-creator/blob/598f70c24b02397305ab1ca79d97b370eab686db/README.md)

</details>
