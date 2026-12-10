# logana (terminal and GUI log viewer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> A Rust log viewer whose headless filter ran about 11x faster than lnav on a 3.3 GB, 10M-line access log with a cold cache (1.0 s vs 11.2 s).

| | |
|---|---|
| **Beats** | lnav (the C++ terminal log navigator), version not recorded, filtering the same file with :filter-in in its headless -n mode |
| **Claimed result** | 3.3 GB / 10M+ line access log, cold cache, hyperfine 10 runs: logana --headless -i food 999.9 ms vs lnav -n -c ':filter-in food' 11.197 s ('~11× faster'; README table: 0.99 s vs 11.2 s). TUI open, filter and quit: logana 1.827 s vs lnav 11.819 s (README table 1.8 s vs 11.8 s; 6.5x derived from page data) |
| **Workload** | Filter a 3.3 GB web-server access log with over 10 million lines (a public Kaggle dataset) for the string 'food' and write matching lines to a file, with the page cache dropped before each run; plus a one-off timed TUI session that opens the file with the filter and quits once it is applied. |
| **Metric** | wall time |
| **Hardware** | AMD Ryzen 9 8945HS, 32 GB DDR5-5600, PCIe 4.0 x4 NVMe |
| **OS** | Linux |
| **Toolchain** | Release build of logana (Rust 2024 edition); lnav version not stated |
| **Measured** | 2026-03-29 |
| **Last commit** | 2026-11-06 |
| **Platforms** | Linux, macOS and Windows (terminal UI, plus a GPUI desktop app in later releases) |
| **Install** | cargo install logana, or the prebuilt installers from GitHub releases |
| **Links** | [repository](https://github.com/pauloremoli/logana) · [documentation](https://docs.rs/crate/logana) · [benchmark](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md) |

## Verdict

The headless numbers are hyperfine runs with the page cache dropped before each of 10 runs: logana filtered a 3.3 GB, 10M-line access log in 999.9 ms ± 2.9 ms against 11.197 s ± 0.140 s for lnav, about 11x. The gap is plausible for a parallel filter against lnav, which indexes and format-parses the whole file on one main thread (114% CPU). The TUI figure (1.8 s vs 11.8 s) is weaker: both are single `time` runs that end when the user quits, and lnav's line was not re-measured when logana's improved from 4.475 s to 1.827 s.

**Why tier C:** First-party, with exact hyperfine commands, cache-dropping prepare step, hardware and a public Kaggle dataset, but no lnav version, no logana version pinned to the numbers, and the comparison was dropped from the README in October 2026.

## Use it when

- Interactively filtering multi-gigabyte plain or structured logs where lnav's load time is the bottleneck
- Scripted grep-like filtering through the same log-format detection the viewer uses (--headless)

## Skip it when

- You rely on lnav's SQL queries, timeline/histogram views or its large library of log formats
- The logs are small enough that load time does not matter

## How it is fast

Memory-mapped reading with line indexing and filtering spread across cores (2.3 s user plus 3.1 s system time inside 1.0 s of wall time), versus lnav, which parses and indexes every line for its format and SQL features on roughly one core.

## What it costs

- GPL-3.0 licence
- Uses several cores to get its wall-time lead: total CPU time in the headless run is about 5.3 s

## Problems with the evidence

- lnav does more work per line (format detection, timestamp indexing for its SQL tables); the README itself says the difference may partly be features rather than speed
- The TUI comparison is a single `time` run per tool ending when the user quits; lnav's 11.819 s line is identical in the March and July READMEs while logana's own time was re-measured
- No lnav version is recorded; the lnav comparison was removed from the README on 2026-10-01 during a rewrite

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> 3.3 GB web server access log with 10 million+ lines
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> with a cold disk cache, measured on 10 runs
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> lnav ~/logs/access.log -c ":filter-in food" -n > filtered.log
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> Time (mean ± σ):     999.9 ms ±   2.9 ms    [User: 2277.7 ms, System: 3057.0 ms]
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> Time (mean ± σ):     11.197 s ±  0.140 s    [User: 14.177 s, System: 1.580 s]
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> logana is ~11× faster than lnav.
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> lnav ~/logs/access.log -c ":filter-in food"  12.14s user 1.37s system 114% cpu 11.819 total
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> Hardware: AMD Ryzen 9 8945HS · 32 GB DDR5 5600 MHz · PCIe NVMe 4.0 x4
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> lnav is a mature tool with a significantly broader feature set.
>
> — [github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7…](https://github.com/pauloremoli/logana/blob/ce851592fe3a124fe7186b37e45e7bb7cf71ff41/README.md)

> TUI — filter on launch, quit when ready
>
> — [github.com/pauloremoli/logana/blob/3efe293133dd1caf552bdc1f54f1a766…](https://github.com/pauloremoli/logana/blob/3efe293133dd1caf552bdc1f54f1a766eb6b8310/README.md)

> logana ~/logs/access.log -i food  4.70s user 3.01s system 421% cpu 1.827 total
>
> — [github.com/pauloremoli/logana/blob/3efe293133dd1caf552bdc1f54f1a766…](https://github.com/pauloremoli/logana/blob/3efe293133dd1caf552bdc1f54f1a766eb6b8310/README.md)

> | Headless (10-run avg) | 0.99 s | 11.2 s |
>
> — [github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e69…](https://github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e697657c4c0/README.md)

> | TUI, open → filter → quit | 1.8 s | 11.8 s |
>
> — [github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e69…](https://github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e697657c4c0/README.md)

> lnav offers features beyond filtering that may account for part of the difference — this compares filtering performance only.
>
> — [github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e69…](https://github.com/pauloremoli/logana/blob/acdf5a3b678e16eeb85e0ebdd88c3e697657c4c0/README.md)

</details>
