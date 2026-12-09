# MPEE (Rust routing + VRP engine: dijeng contraction hierarchies and brooom solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings, wasm, CLI and HTTP server)` · `MIT` · 🟢 active

> A single-process Rust router + VRP solver that streams fleet-sized distance matrices through a fixed memory budget; its 'vs OSRM' wins at scale are not measured against OSRM.

| | |
|---|---|
| **Beats** | OSRM (contraction hierarchies, /table and point-to-point queries) and the OSRM + VROOM router-plus-solver split |
| **Claimed result** | Matrix 50k x 50k: 27 s / 29.5 s at 453 MB peak vs OSRM 'OOM' (not run); 100k x 100k: 128 s (500 MB) / 88 s (1 GB); single point-to-point query 19.9 µs vs OSRM ~30 µs; CH preprocessing 4.0 s vs ~37 s |
| **Workload** | Duration+distance matrices and point-to-point queries on the Greater London car network (1.16 M nodes) with contraction hierarchies |
| **Metric** | wall time and peak RSS of the matrix build; per-call latency for single queries |
| **Hardware** | Apple M3 Pro, ~36 GB RAM, 11 threads |
| **OS** | macOS |
| **Measured** | 2026-06-10 |
| **Last commit** | 2026-09-12 |
| **Platforms** | macOS, Linux, Windows; GPU local search via Metal/Vulkan/DX12 |
| **Install** | pip install mpee |
| **Links** | [repository](https://github.com/punnerud/mpee) · [documentation](https://pypi.org/project/mpee/) · [benchmark](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/benchmarks/london-scale/summary.txt) |

## Verdict

MPEE's own matrix numbers are backed by committed raw logs (100k x 100k in 128 s at a 500 MB budget, 88 s at 1 GB, 11 threads on an M3 Pro), but the OSRM column is not a measurement: 10k x 10k is 'impractical' and 50k x 50k 'OOM' because OSRM would be asked for the whole matrix in one /table request, although a client can split it with OSRM's sources/destinations parameters. The other OSRM figures are approximate ('~30 µs', '~37 s', '~0.8 s'), and the 1000 x 1000 row compares MPEE in-process (~0.4 s) with OSRM over HTTP. The 50k x 50k time is 27 s in one table and 29.5 s in the intro and the dijeng README, with no committed log.

**Why tier C:** First-party; machine and thread count stated and raw logs committed for the 100k/200k runs, but the OSRM side is rounded or not run.

## Use it when

- You need 50k-200k-point matrices on one machine without holding them in RAM
- You want routing and VRP solving in one process

## Skip it when

- You need an independently benchmarked OSRM replacement: the OSRM numbers are approximate or not run
- Your matrices fit OSRM's /table, or you can split requests with sources/destinations

## How it is fast

Contraction hierarchies with stall-on-demand and edge-difference ordering; many-to-many matrices computed in chunks under a memory budget and streamed straight to the solver in the same address space.

## What it costs

- Young 0.1.0 codebase covering routing, solving, GUI and compression

## Problems with the evidence

- OSRM 'OOM'/'impractical' entries are not measured runs
- 1000 x 1000 compares MPEE in-process with OSRM over HTTP
- Some dijeng matrix rows are older 'pre-stall' numbers

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | 10k × 10k | 1.44 s | streamed | impractical — no chunked many-to-many | | **50k × 50k** | **27 s** | **453 MB measured (500 MB budget)** | **OOM** — the matrix alone is ~10 GB |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/README.md)

> (**≈20× less**) yet still solves the whole fleet — in **29.5 s** where OSRM runs
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/README.md)

> | 100k × 100k | 500 MB | 296 | 128 s | 456 MB | 77.9M cells/s | 1.00× | | 100k × 100k | 1 GB | 694 | 88 s | 810 MB | 113.7M cells/s | 1.46× |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/README.md)

> RESULT n=100000 budget_mb=500 exit=0 peak_rss_mb=456,0 100000x100000 [chunked, chunk=296]: 128.31 s (77937140 cells/s)
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/benchmarks/london-scale/summary.txt)

> | p2p distance query (internal) | **19.9 µs** | ~30 µs |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/crates/dijeng/README.md)

> | Preprocessing time | **4.0 s** | ~37 s |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/crates/dijeng/README.md)

> | /table 1000×1000 over HTTP | ~0.4 s (local, internal) | ~0.8 s |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/crates/dijeng/README.md)

> | /table 50k×50k dur+dist | 29.5 s (chunked, 500 MB) | n/a (RAM OOM) |
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/crates/dijeng/README.md)

> Maskin: Apple M3 Pro, ~36 GB RAM, 11 tråder
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/benchmarks/london-scale/report.md)

> <sub>†Speedup vs same N at 500 MB budget. 98 % finite cells. Re-measured 2026-06-10
>
> — [github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91…](https://github.com/punnerud/mpee/blob/63b01e3363ce72b15e6fd07b0db353f37ed91a99/README.md)

</details>
