# reld (fork of the wild linker with lld bridges for Windows and macOS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Linkers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Linker fork of wild with lld bridges for Windows/macOS; links Clang 40% faster than LLD and 15% faster than mold on Linux, about the same as wild.

| | |
|---|---|
| **Beats** | GNU ld (bfd) and LLD, the usual Linux linkers (rust-lld is Rust's default on x86_64 Linux); mold and wild also measured |
| **Claimed result** | Median link time / peak RSS: GNU bfd 3.643 s / 894.660 MiB; LLD 0.417 s / 753.797 MiB; mold 0.295 s / 760.838 MiB; Wild 0.262 s / 529.902 MiB; reld candidate 0.250 s / 530.344 MiB. Link-time reduction vs LLD 38.7–42.1%, vs mold 13.3–16.8%, vs Wild 2.2–5.6%. |
| **Workload** | Final link of a prebuilt LLVM/Clang C++ object corpus (compilation excluded), x86_64 Linux |
| **Metric** | median wall time (s) and peak RSS (MiB) over 12 trials |
| **Hardware** | GitHub Actions Linux runner (CPU not stated) |
| **OS** | Linux (x86_64-unknown-linux-gnu) |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux ELF native (x86_64, aarch64 verified); Windows and macOS through lld bridges; MSRV 1.98.1 |
| **Install** | Release binaries from GitHub Releases (manifest at zackees.github.io/reld) |
| **Links** | [repository](https://github.com/zackees/reld) · [documentation](https://zackees.github.io/reld/) · [benchmark](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md) |

## Verdict

Linking a frozen LLVM/Clang 22.1.8 corpus on Linux, reld took a median 0.250 s and 530.344 MiB peak RSS against 3.643 s for GNU bfd, 0.417 s for LLD and 0.295 s for mold; the paired 95% intervals put it 38.7-42.1% faster than LLD and 13.3-16.8% faster than mold with about 30% less memory. It is essentially wild (0.262 s): the README itself says the data do not support claiming reld is much better than Wild. On Windows and macOS it currently delegates to lld, so the native speed applies to Linux ELF only.

**Why tier C:** First-party but rigorous: a public prebuilt link corpus, 12 trials per linker in balanced Williams blocks after warmups, bootstrap confidence intervals, output-identity checks and raw samples in a hosted CI run; the runner's CPU is not stated.

## Use it when

- Link time dominates your Linux incremental build loop and you want a linker that also runs (via lld) on Windows and macOS from one configuration

## Skip it when

- You only target Linux and can use wild directly, which measured within 2.2-5.6%
- You need its speed on Windows or macOS, where it currently runs lld

## How it is fast

Inherits wild's highly parallel ELF linker core, which spreads symbol resolution, relocation and output writing across threads with low memory use; on other platforms it dispatches to lld.

## What it costs

- Linker flags the native engine cannot honor fall back to the lld bridge

## Problems with the evidence

- One workload (Clang final link) on a hosted runner
- Native engine is Linux ELF only; Windows and macOS figures are lld's
- Young fork (0.2.x)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **A fork of the [`wild`](https://github.com/wild-linker/wild) linker** — with Windows, Linux, and macOS as co-equal targets
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

> It links a frozen LLVM/Clang C++ corpus that was compiled in advance, so **compilation is excluded** and only the final linker invocation is timed. Bars are medians from 12 measured trials in two balanced six-linker Williams blocks after two warmups
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

> | GNU bfd | 3.643 s | 894.660 MiB | | LLD | 0.417 s | 753.797 MiB | | mold | 0.295 s | 760.838 MiB | | Wild | 0.262 s | 529.902 MiB | | reld baseline | 0.247 s | 530.152 MiB | | **reld candidate** | **0.250 s** | **530.344 MiB** |
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

> bfd (93.0–93.2% and 40.6–40.8%), LLD (38.7–42.1% and 29.5–29.8%), and mold (13.3–16.8% and 30.1–30.5%). Against Wild, reld is 2.2–5.6% faster on wall time but statistically tied on RSS
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

> **does not support claiming that reld is way better than Wild or that this candidate is a performance breakthrough over its baseline**
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

> | Windows | PE/COFF | **Bridge** — delegates to `lld-link` (`rust-lld`) | Future (issue #7) |
>
> — [github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df…](https://github.com/zackees/reld/blob/365dcfb453d71fb08595501ff7f50e3d0dd9df28/README.md)

</details>
