# apkscope (Android APK decompiler, xref engine and MCP server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust APK decompiler with a native viewer, CLI and MCP server; opened TikTok in 12.4 s and under 1 GB where JADX-GUI took 2 min 18 s and 9.4 GB.

| | |
|---|---|
| **Beats** | JADX 1.5.6 (JADX-GUI with its official launcher, and its command-line project export), the standard DEX-to-Java decompiler |
| **Claimed result** | TikTok 47.2.41, JADX 1.5.6 vs apkscope: open in a GUI until fully loaded 2 min 18 s / 9.4 GB vs 12.4 s / 997 MB ('11x faster', '9x less RAM'); with -Xmx24g JADX took 2 min 01 s; full project export 48 min 58 s / 2.0 GB vs 11 min 31 s / 857 MB, about 4.3x (derived from page data). |
| **Workload** | Opening TikTok 47.2.41 (346 MB APK, 53 DEX files, 436k classes) in each tool's GUI until fully loaded, and exporting it as a full decompiled project |
| **Metric** | wall time and peak memory |
| **Hardware** | Intel Core i7-10850H (6 cores / 12 threads), 32 GB RAM |
| **OS** | Windows 11 |
| **Toolchain** | cargo build --release --no-default-features for the CLI comparisons; rustc version not stated |
| **Last commit** | 2026-12-09 |
| **Platforms** | Windows, Linux and macOS (x86_64 and aarch64); the GUI viewer is built from source on macOS |
| **Install** | curl -fsSL https://raw.githubusercontent.com/suffixing/apkscope/main/scripts/install.sh \| sh, or a release binary |
| **Links** | [repository](https://github.com/suffixing/apkscope) · [documentation](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/README.md) · [benchmark](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md) |

## Verdict

On TikTok (a 346 MB APK with 436k classes), apkscope opened fully in 12.4 s and 997 MB against 2 min 18 s and 9.4 GB for JADX-GUI (about 11x; about 9.8x against JADX with -Xmx24g), and exported a full project in 11 min 31 s against 48 min 58 s (about 4.3x) (derived from page data). Against rust_ASC, the other Rust tool it measures, results are mixed: apkscope wins manifest decoding and single-class decompiles but loses most string xrefs.

**Why tier C:** First-party; one machine (i7-10850H, 32 GB, Windows 11) and one APK for the JADX rows, and the scripts it names for those rows (open.ps1, tiktok.ps1) are not in the repository; the rust_ASC rows have a public script (bench/asc.ps1). No rustc version stated.

## Use it when

- You open or search very large APKs where JADX needs minutes and many gigabytes
- An AI agent queries the same APK many times through MCP

## Skip it when

- You depend on JADX's mature decompilation output and plugin ecosystem
- You only run single string-xref queries, where rust_ASC was usually faster (0.78-0.97x)

## How it is fast

A from-scratch Rust DEX parser, decompiler and resource decoder in one native binary: no JVM start-up or heap growth, indexes built for search and xrefs, and a warm MCP session that keeps the parsed APK across agent calls instead of reloading it per query.

## What it costs

- A young decompiler (0.x releases): output correctness on obfuscated code is less battle-tested than JADX's
- The viewer is a native egui app, without JADX's plugin system

## Problems with the evidence

- The JADX comparison is one APK on one Windows machine, and its scripts are not published in the repository
- JADX's export exited with code 3 (some classes failed) but still wrote its project
- JADX-GUI with its official launcher may use up to 70% of RAM; with -Xmx24g it took 2 min 01 s
- Decompiled output quality was not compared

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Every number on this page was measured on one machine (i7-10850H, 6 cores / 12 threads, 32 GB, Windows 11).
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

> TikTok 47.2.41: a 346 MB APK with 53 DEX files and 436k classes.
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

> | Open in a GUI until fully loaded | 2 min 18 s / 9.4 GB | no GUI | **12.4 s / 997 MB** | | Full project export | 48 min 58 s / 2.0 GB | not comparable | **11 min 31 s / 857 MB** |
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

> JADX-GUI ran with its official launcher (Java may use up to 70% of RAM); with `-Xmx24g` it took 2 min 01 s and about 10 GB. JADX's export ran with `-e -Xmx24g` and exited with code 3 (some classes failed), but still wrote its project. Scripts: `open.ps1`, `tiktok.ps1`, `asc.ps1`, `mcp.py`.
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

> | Task | JADX 1.5.6 | rust_ASC | **apkscope** |
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

> | **11x faster** than JADX to open TikTok, **9x less RAM** | 12.4 s / 997 MB vs 2 min 18 s / 9.4 GB |
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/README.md)

> rust_ASC still leads string xrefs (0.78-0.97x, 5-40 ms)
>
> — [github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421…](https://github.com/suffixing/apkscope/blob/a11618b9df234012e6939e4864c15421854c2a8a/BENCHMARKS.md)

</details>
