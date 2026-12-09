# UltraFastFileSearch (UFFS, NTFS file search engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Mixed licensing · `Rust` · `MPL-2.0` · 🟢 active

> A Rust NTFS search engine that reads the Master File Table into a compact index served by a daemon, answering filename queries about 2.8x faster than Everything at the median.

| | |
|---|---|
| **Beats** | Everything (voidtools) 1.4.1.1032 driven through es.exe 1.1.0.30, the de facto standard instant file search on Windows (and UFFS's own legacy C++ version) |
| **Claimed result** | p50 over 10 rounds, UFFS vs Everything: C: exact 20 ms vs 69 ms (0.29x); C: prefix 80 vs 102 ms (0.78x); C: ext_dll 96 vs 237 ms (0.41x); C: substring 39 vs 105 ms (0.37x); C+D+F+G ext_dll 181 vs 456 ms (0.40x); C+D+F+G substring 69 vs 154 ms (0.45x); 30 of 30 cells faster, median ratio 0.36x (~2.8x faster). p95 tails: D: exact 131 ms vs 74 ms and F: exact 126 ms vs 80 ms (UFFS slower). Full-scan export of 23.3 M rows to CSV in 12.0 s, which Everything's CLI could not do at that scale |
| **Workload** | Interactive filename queries in six pattern classes (exact, prefix, rare extension, .dll extension, regex alternation, substring) against warm indexes of four NTFS volumes (12.8M records: two NVMe, one HDD, one small removable volume), results written to a file, 10 rounds per cell; plus a full export of all seven volumes. |
| **Metric** | query latency (p50/p95) |
| **Hardware** | AMD Ryzen 9 3900XT, 64 GB DDR4-3600, NVMe and HDD volumes |
| **OS** | Windows 11 Pro 24H2 (build 26100) |
| **Toolchain** | UFFS v0.5.120 built with the pinned Rust nightly (nightly-2026-11-10 in the current tree) |
| **Measured** | 2026-06-11 |
| **Last commit** | 2026-11-10 |
| **Platforms** | Windows (live NTFS); offline MFT analysis on Linux and macOS |
| **Install** | Release ZIPs with the engine, daemon, CLI and MCP server; the full TUI and GUI are commercial (a capped demo is bundled) |
| **Links** | [repository](https://github.com/skyllc-ai/UltraFastFileSearch) · [benchmark](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md) |

## Verdict

In the June 2026 run on four NTFS volumes UFFS had the lower p50 in all 30 query cells against an isolated Everything instance indexing the same drives, with a median ratio of 0.36x (about 2.8x faster) and the narrowest win on prefix queries (0.78x); its p95 is worse than Everything's in several cells, and the six zero-match G: cells only measure process overhead.

**Why tier A:** First-party, but the cross-tool harness is in the repository, the report names both tools' exact versions, the machine, OS build, drive mix, rounds per cell and the toolchain pin, and raw CSVs are committed; regressions are published alongside.

## Use it when

- Scripted or agent-driven filename search over large NTFS drives on Windows
- Bulk exports of every file record, which Everything's CLI cannot do at tens of millions of rows

## Skip it when

- Non-NTFS file systems on a live machine
- You rely on Everything's GUI or ecosystem; UFFS's own GUI and full TUI are commercial
- Tail latency matters more than the median: several p95 cells were slower than Everything's

## How it is fast

It reads the NTFS Master File Table directly instead of walking directories, keeps a compact persisted index in a background daemon, and answers each CLI query from that hot index, so a query costs a lookup plus process start rather than any disk access.

## What it costs

- Needs a resident daemon and an index on disk
- The open-source part is the engine, daemon, CLI and MCP server; the full TUI and GUI are paid

## Problems with the evidence

- One machine; first-party snapshot
- Both tools were measured hot (indexes already built); UFFS's cold MFT read and index build took 68.5 s for seven drives in an earlier capture
- The G: cells have zero matches and only measure dispatch and process overhead
- Everything was run in a private -instance scoped to the same drives, within a negotiated RAM budget

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> **Against** Everything (voidtools) 1.4.1.1032 (engine, private `-instance` sandbox) driven via `es.exe` 1.1.0.30
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> **Tested on** AMD Ryzen 9 3900XT · 64 GB DDR4-3600 · Windows 11 Pro 24H2 (build 26100)
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> **Measured** 2026-06-11 · UFFS v0.5.120 · HOT phase, file sink, p50/p95 over 10 rounds per cell
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | C: | exact | **20 ms** | 72 ms | 69 ms | 77 ms | **0.29×** | 30 | | C: | prefix | **80 ms** | 124 ms | 102 ms | 105 ms | **0.78×** | 38 285 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | C: | ext_dll | **96 ms** | 114 ms | 237 ms | 242 ms | **0.41×** | 166 684 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | C: | substring | **39 ms** | 53 ms | 105 ms | 132 ms | **0.37×** | 25 320 | | D: | exact | **20 ms** | 131 ms | 67 ms | 74 ms | **0.30×** | 3 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | F: | exact | **19 ms** | 126 ms | 62 ms | 80 ms | **0.31×** | 30 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | C+D+F+G: | ext_dll | **181 ms** | 239 ms | 456 ms | 492 ms | **0.40×** | 363 797 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | C+D+F+G: | substring | **69 ms** | 112 ms | 154 ms | 174 ms | **0.45×** | 56 534 |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> **Median p50 ratio ≈ 0.36× across all 30 cells (0.38× excluding G) — UFFS is ~2.8× faster on the median interactive query.**
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> UFFS streams the complete **23.3 M-row** estate (all 7 volumes) to CSV in **12.0 s ≈ 1.95 M records/sec**
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> those cells measure pure dispatch + process overhead for both tools
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/docs/benchmarks/2026-06-v0.5.120-vs-everything.md)

> | **COLD** | Raw MFT read, parse, compact index build, cache write | 68.5 s | 7.7 s |
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/README.md)

> channel = "nightly-2026-11-10"
>
> — [github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9d…](https://github.com/skyllc-ai/UltraFastFileSearch/blob/435f13068866692356b9dc11fd1408337b62ab8d/rust-toolchain.toml)

</details>
