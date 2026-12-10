# zrip (pure-Rust zstd codec, levels -7 to 4)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Safe pure-Rust zstd for levels -7 to 4; its charts put it level with C zstd, not ahead, and about 4x faster than ruzstd.

| | |
|---|---|
| **Beats** | C zstd (libzstd 1.6.0, what the zstd crate binds) and ruzstd 0.8.3, the established pure-Rust zstd crate; structured-zstd, mzstd and rusty_zstd also charted |
| **Claimed result** | README: "Negative levels beat C zstd's speed at the same ratio on most files" and "On 512 B to 8 KiB inputs, round trips beat C zstd at every level." Summary chart, 12-file Silesia, geomean over L-7 to L4 of compress + decompress + transfer at 100 MB/s, read from the SVG bar heights (derived from page data): C zstd about 7.2 s/GB (3.1 compute), zrip 6.8 (2.9 compute), ruzstd 27.8 (at L1). Changelog, small messages with a dictionary: "a reused context encodes 29% faster at L1 (4.9 us, C zstd 4.7 us) and 23% faster at L3 (6.9 us, C zstd 5.7 us)". |
| **Workload** | Compress and decompress each of the 12 Silesia corpus files at levels -7 to 4 (ruzstd at L1), adding the time to send the compressed output at 100 MB/s; geometric mean, seconds per GB of input. Other charts sweep 512 B to 1 MiB slices and dictionaries. |
| **Metric** | time (seconds per GB of input, compress + decompress + modelled transfer; read from charts) |
| **Hardware** | Intel Core i7-8700B @ 3.20GHz (2018 Mac Mini), Linux VM, performance governor, turbo off; aarch64 charts on an Apple M5 VM |
| **OS** | Linux (VM) |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; no_std + alloc; WebAssembly (JSR and npm); forbid(unsafe_code) in its own crates |
| **Install** | cargo add zrip |
| **Links** | [repository](https://github.com/paddor/zrip) · [documentation](https://docs.rs/zrip) · [benchmark](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/README.md) |

## Verdict

The README's case is charts only, and the summary chart's bar heights show near parity with C zstd rather than a lead: about 6.8 s/GB of pipeline time against 7.2 for C zstd, and 2.9 against 3.1 s/GB for compress plus decompress, differences of one or two pixels. The changelog's own small-message timings have C zstd ahead (4.9 µs against 4.7 µs at L1, 6.9 µs against 5.7 µs at L3 with a dictionary). Against ruzstd, the pure-Rust default, the chart does show a large gap (about 27.8 s/GB at its L1, 4x zrip), but ruzstd is charted at L1 only.

**Why tier D:** First-party SVG charts with no numbers on the bars; values here are read from the bar geometry in the SVG source. Machine stated (a Linux VM), toolchain not.

## Use it when

- You need a zstd encoder and decoder without C or unsafe code, for example on WebAssembly or in a hardened service
- You compress many small messages with a dictionary and want them in pure Rust at roughly C zstd speed

## Skip it when

- You need levels above 4 for storage-grade ratios
- You need a measured speed advantage over libzstd: the published charts show parity on the Silesia geomean

## How it is fast

It implements only the fast end of zstd (levels -7 to 4) with fast and double-fast hash match finders tuned per level, keeps literals raw at the fastest levels so frames carry no Huffman tables, and reuses dictionary entropy tables across frames for small messages. SIMD comes from fearless_simd, so the crates themselves stay free of unsafe code.

## What it costs

- No levels above 4; the decoder reads any level
- Young crate (first release June 2026) with frequent format-affecting releases

## Problems with the evidence

- Every comparison is a chart; the summary chart was redrawn on 2026-11-27, after level changes
- Values in this entry are read from bar heights with about 0.13 s/GB resolution per pixel
- Benchmarks run in a VM on a 2018 Mac Mini with turbo off
- First-party; no independent benchmark found
- An independent decode-only measurement in the draco-rust project's performance log (a Rust Draco and KTX2 port that does not compete with zrip; Windows 11 laptop with a Ryzen AI 7 350, October 2026; four KTX2 Zstd textures, 3.2 MB decompressed, against C zstd 1.5.6 built without its assembly Huffman loops) had zrip 0.8.11's one-shot decoder at 0.76x to 0.82x C's time and its streaming decoder at 2.1x to 2.7x, against about 3x for ruzstd; zrip 0.8.8 had been at 1.49x about two weeks earlier. It does not test compression or the README's negative levels.

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> - **Speed.** Negative levels beat C zstd's speed at the same ratio on most   files.
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/README.md)

> - **Small inputs.** Tuned for hot loops of small messages. On 512 B to 8 KiB   inputs, round trips beat C zstd at every level.
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/README.md)

> ![zstd pipeline benchmark](https://raw.githubusercontent.com/paddor/zrip/main/doc/charts/x86_64/summary.svg)
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/README.md)

> 12-file Silesia: Pipeline @100 MB/s geomean, L-7..L4 (ruzstd L1)
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> Linux VM on a 2018 Mac Mini, Intel Core i7-8700B @ 3.20GHz, performance governor, turbo off
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> <polyline fill="none" opacity="1" stroke="#21262D" stroke-width="1" points="70,235 680,235 "/> <text x="62" y="235" dy="0.5ex" text-anchor="end" font-family="sans-serif" font-size="8.870967741935484" opacity="1" fill="#7D8590"> 10.0 </text>
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> <polyline fill="none" opacity="1" stroke="#30363D" stroke-width="2" points="70,313 680,313 "/> <rect x="90" y="293" width="72" height="20" opacity="1" fill="#60A5FA" stroke="none"/> <rect x="90" y="261" width="72" height="32" opacity="1" fill="#4680C4" stroke="none"/> <rect x="90" y="257" width="72" height="4" opacity="1" fill="#60A5FA" stroke="none"/>
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> <rect x="190" y="295" width="71" height="18" opacity="1" fill="#F87171" stroke="none"/> <rect x="190" y="265" width="71" height="30" opacity="1" fill="#C45050" stroke="none"/> <rect x="190" y="260" width="71" height="5" opacity="1" fill="#F87171" stroke="none"/>
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> <rect x="589" y="160" width="71" height="153" opacity="1" fill="#4ADE80" stroke="none"/> <rect x="589" y="126" width="71" height="34" opacity="1" fill="#3AAF60" stroke="none"/> <rect x="589" y="96" width="71" height="30" opacity="1" fill="#4ADE80" stroke="none"/>
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> libzstd v1.6.0 (C, <tspan fill="#F85149">unsafe</tspan>)
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> ruzstd v0.8.3 (safe)
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> bright = compress + decompress
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/doc/charts/x86_64/summary.svg)

> a reused context encodes 29% faster at L1 (4.9 us, C zstd   4.7 us) and 23% faster at L3 (6.9 us, C zstd 5.7 us).
>
> — [github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f…](https://github.com/paddor/zrip/blob/a1e5d84184ab6e67b55c0b7dea66d2c18ab615f2/CHANGELOG.md)

> 2026-09-24, `draco-texture`, Windows. The transcode rounds above exclude Zstd supercompression
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> over the four Zstd fixtures (3.2 MB decompressed)
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> C zstd 1.5.6 is built from `_refs/zstd` without its assembly Huffman loops, as Windows builds are.
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> | `zrip` 0.8.8 one-shot | `1.49x` | ~50 |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> 2026-10-10, same laptop. A re-run of
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> over the four Zstd fixtures, against C zstd 1.5.6, outputs checked first, best of seven, two runs:
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> | `zrip` 0.8.11 one-shot | `0.76-0.82x` | 37 |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> | `zrip` 0.8.11 streaming | `2.1-2.7x` | 0-37 |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> | this crate's `ruzstd` 0.7.3 block loop | `3.02-3.17x` | ~35 |
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

> 2026-10-01, `draco-core` and `draco-io`, Windows 11, Ryzen AI 7 350
>
> — [github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8…](https://github.com/Filyus/draco-rust/blob/6677f9271a7073388aefe96f8426177a8b58bfa3/PERFORMANCE-LOG.md)

</details>
