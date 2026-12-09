# sdr-heatmap (rtl_power CSV to heatmap image)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Plotting and charts](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0-or-later` · 🟡 stale

> Rust renderer for rtl_power sweeps that is 12-14x faster than heatmap.py but does not yet draw its frequency header or palettes.

| | |
|---|---|
| **Beats** | keenerd's heatmap.py (Python/PIL), the reference renderer for rtl_power output, plus rtl-gopow (Go) |
| **Claimed result** | 14 MB: 396.0 ms vs heatmap.py 4839.4 ms ('12.22 ± 1.03') and gopow 2043.2 ms; 829 MB: 18836.9 ms vs 268466.3 ms and 141555.7 ms; Raspberry Pi 3B+, 44 MB: 17 s vs 801 s; peak memory on 829 MB 611 MB vs 427 MB |
| **Workload** | Render an rtl_power CSV sweep (14 MB and 829 MB files, plus 44 MB on a Raspberry Pi) to a PNG heatmap |
| **Metric** | Wall-clock time (hyperfine mean, 1 warmup) and peak memory |
| **Hardware** | Not stated for the main runs (Windows paths); Raspberry Pi 3B+ for the 44 MB rows |
| **OS** | Windows (implied by the hyperfine commands) |
| **Measured** | 2020-04 |
| **Last commit** | 2021-07-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo install sdr-heatmap |
| **Links** | [repository](https://github.com/j2ghz/sdr-heatmap) · [documentation](https://docs.rs/sdr-heatmap) · [benchmark](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/README.md) |

## Verdict

hyperfine with a warmup gives 396.0 ms for sdr-heatmap against 4839.4 ms for heatmap.py on a 14 MB capture (12.22x) and 18.8 s against 268.5 s on 829 MB. The README's summary table shows the same ratios plus a 44 MB Raspberry Pi run, 17 s against 801 s. But the README's own roadmap says it does not yet draw the frequency header or palettes, so it renders less than heatmap.py. heatmap.py also used less peak memory on 829 MB (427 MB against 611 MB). The project has been inactive since 2021.

**Why tier C:** Raw hyperfine export and the script that produced it are in the repository; machine and versions are not stated.

## Use it when

- You render large rtl_power captures, especially on a Raspberry Pi, and only need the signal heatmap

## Skip it when

- You need heatmap.py's frequency/time labels or palettes
- Memory is tighter than time: heatmap.py peaked lower on the 829 MB file

## How it is fast

Streams the CSV once with a compiled parser and writes pixels directly, where heatmap.py parses with Python loops and draws through PIL; gzip input is decompressed on the fly.

## What it costs

- Single-threaded
- Higher peak memory than heatmap.py on the largest input

## Problems with the evidence

- Draws less than heatmap.py (no frequency header or palettes per its roadmap)
- Machine, Python and Go versions not stated; numbers from v0.1.2 in 2020

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> |         14 MB |      375 ms |          4558 ms |          1995 ms |                                                    |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/README.md)

> |         44 MB |        17 s |            801 s |            141 s | Raspberry Pi 3B+                                   |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/README.md)

> |        829 MB |      611 MB |           427 MB |          5164 MB | _Peak memory, using `time -v`, single run, v0.1.3_ |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/README.md)

> - [ ] Produce image like `heatmap.py`   - [x] Signal values   - [ ] Frequency header   - [ ] Palettes
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/README.md)

> | `.\target\release\sdr-heatmap.exe .\samples\0.csv` | 396.0 ± 22.2 | 378.8 | 444.5 | 1.00 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> | `python .\samples\heatmap.py .\samples\0.csv .\samples\0.csv-py.png` | 4839.4 ± 304.7 | 4619.9 | 5441.4 | 12.22 ± 1.03 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> | `.\samples\gopow.exe -i .\samples\0.csv -o .\samples\0.csv-go.png` | 2043.2 ± 62.8 | 2005.5 | 2219.6 | 5.16 ± 0.33 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> | `.\target\release\sdr-heatmap.exe .\samples\1-huge.csv` | 18836.9 ± 241.0 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> | `python .\samples\heatmap.py .\samples\1-huge.csv .\samples\1-huge.csv-py.png` | 268466.3 ± 11084.9 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> | `.\samples\gopow.exe -i .\samples\1-huge.csv -o .\samples\1-huge.csv-go.png` | 141555.7 ± 406.1 |
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.md)

> hyperfine --export-markdown bench.md -L file 0.csv,1-huge.csv --warmup 1
>
> — [github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8…](https://github.com/j2ghz/sdr-heatmap/blob/07041d4052b775a6814d0cc9bd363abe8dcbbafc/bench.ps1)

</details>
