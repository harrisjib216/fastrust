# rust_ASC (on-demand APK/DEX decompiler and cross-reference search, against JADX)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Stateless APK decompiler answering one cross-reference or single-class query in about 0.05-0.14 s where JADX takes seconds to minutes, though its largest-app speedups compare different APKs.

| | |
|---|---|
| **Beats** | JADX, the standard Java DEX-to-Java decompiler, which loads and indexes the whole APK before answering a query |
| **Claimed result** | Global string xref search, rust_ASC vs JADX: TelegramX (59 MB) 55 ms vs 20 s; WhatsApp (130 MB) 67 ms vs 32 s; 'TencentQQ (318 MB)' 136 ms vs 8m2s (JADX's time on Lark, 352 MB, where it ran out of memory). Single-class decompile: 79 ms vs 6 s; 70 ms vs 15 s. README totals 364x to 3,544x and 76x to 780x. Python ASC (same author) took 322 ms and 157 ms on TelegramX |
| **Workload** | Searching every code reference to the string https:// and decompiling one named class, directly from commercial APKs of 59-352 MB, from a cold start |
| **Metric** | CLI wall time per query and peak RSS |
| **Toolchain** | cargo build --release; Python ASC measured with 10 threads; JADX version not stated |
| **Last commit** | 2026-10-28 |
| **Platforms** | Linux, macOS and Windows (built from source); MCP server over stdio |
| **Install** | git clone --recurse-submodules https://github.com/MG1937/rust_ASC.git && cargo build --release |
| **Links** | [repository](https://github.com/MG1937/rust_ASC) · [benchmark](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md) |

## Verdict

rust_ASC's README says it is 364x-3,544x faster than JADX at string cross-reference search and 76x-780x at decompiling one class, but its JADX figures are copied from the Python ASC suite, whose largest target was a different app (Lark, 352 MB) on which JADX ran out of memory about halfway through the search; rust_ASC's largest target is TencentQQ (318 MB). The two smallest apps match: 55 ms vs 20 s and 79 ms vs 6 s, still a gap of hundreds of times, which comes from answering one query without JADX's whole-APK load rather than from the language.

**Why tier D:** First-party; the baseline numbers come from a different project's run, the largest column compares different APKs, and no hardware, JADX version or run count is given for either tool.

## Use it when

- An agent or script needs to answer targeted questions (who uses this string, decompile this class) across many APKs
- Machines with little memory, where JADX's multi-gigabyte footprint is impractical

## Skip it when

- You want to browse and navigate a whole decompiled app interactively; JADX's index pays off over many queries
- You need JADX's decompilation quality and deobfuscation features rather than pseudocode

## How it is fast

It memory-maps the APK, inflates only the DEX entries a query needs, scans DEX files in parallel and jumps to candidate offsets in R8's structured output instead of building a global cross-reference index; on a hit it rebuilds a minimal DEX in memory and decompiles just that class. JADX loads, decompiles and indexes the whole app first.

## What it costs

- Each query starts from scratch, so many queries on one APK repeat work an index would amortize
- Pseudocode output, tuned for R8-compiled apps

## Problems with the evidence

- JADX figures were not rerun for rust_ASC; they come from the Python ASC suite
- The largest column labels TencentQQ (318 MB) for rust_ASC but reuses JADX's Lark (352 MB) numbers, where JADX ran out of memory at about 49% of the search
- No hardware or run counts stated
- The README's '10x faster than the Python version' is 5.9x-6.8x on the three apps both list (derived from page data)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | rust_ASC | 55 ms | 67 ms | 118 ms | 136 ms | | JADX | 20 s | 32 s | 2m14s | 8m2s |  rust_ASC is 364x to 3,544x faster than JADX for global string xref search.
>
> — [github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673d…](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md)

> | rust_ASC | 79 ms | 70 ms | 111 ms | 118 ms | | JADX | 6 s | 15 s | 37 s | 1m32s |  rust_ASC is 76x to 780x faster than JADX for single-class decompile.
>
> — [github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673d…](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md)

> | | TelegramX (59 MB) | WhatsApp (130 MB) | Grab (228 MB) | TencentQQ (318 MB) |
>
> — [github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673d…](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md)

> Same workloads. JADX figures come from the ASC benchmark suite.
>
> — [github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673d…](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md)

> | Tool | TelegramX (59MB) | WhatsApp (130MB) | Grab (228MB) | Lark (352MB) | | --- | --- | --- | --- | --- | | ASC | 322ms | 418ms | 806ms | 1.597s | | JADX | 20s | 32s | 2m14s | 8m2s |
>
> — [github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b…](https://github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b/README.md)

> | ASC | 157ms | 141ms | 165ms | 303ms |
>
> — [github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b…](https://github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b/README.md)

> Note: JADX runs out of memory on the largest target (Lark) during the global search (~49% searched), while ASC completes every target.
>
> — [github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b…](https://github.com/MG1937/ASC/blob/7f25520ee8b3ff9b089d881b1e2d01480910e97b/README.md)

> On the CLI workloads below it is approximately **10× faster** than the Python version.
>
> — [github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673d…](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/README.md)

</details>
