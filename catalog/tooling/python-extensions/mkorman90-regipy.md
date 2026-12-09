# regipy-rs (Rust REGF backend for the regipy Windows-registry parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) behind regipy's Python API` · `MIT` · 🟢 active

> An opt-in Rust backend for regipy that parses Windows registry hives about 7-17x faster and decodes full hives with values 40x to 2,000x faster, with identical output.

| | |
|---|---|
| **Beats** | regipy's own pure-Python parser (regipy.registry, built on construct) |
| **Claimed result** | Full traversal + values: NTUSER.DAT 173 ms vs 5 ms (38x), SYSTEM 23.1 s vs 91 ms (253x), SOFTWARE 745.6 s vs 292 ms (2,550x); newer run 78.9x-1,975.0x; traversal without values 6.8x-16.5x |
| **Workload** | Load a registry hive and recurse all subkeys, with and without decoding values, on six real hives from 0.8 MB to 36 MB |
| **Metric** | best of 3 runs (newer run: median of 7 for Rust, 3 for Python, fresh process per cell) |
| **Hardware** | Linux x86_64 (CPU not stated) |
| **OS** | Linux (Fedora 42 kernel 6.19 in the first run) |
| **Toolchain** | Python 3.11.9 (first run), Python 3.12 (second run) |
| **Measured** | 2026-09-13 |
| **Last commit** | 2026-10-18 |
| **Platforms** | CPython wheels |
| **Install** | pip install regipy[rust] |
| **Links** | [repository](https://github.com/mkorman90/regipy) · [documentation](https://pypi.org/project/regipy-rs/) · [benchmark](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md) |

## Verdict

This is a drop-in backend checked 1:1 against the Python parser over the test-hive corpus, and the big ratios hold in both committed runs. Full traversal with value decoding is 38x (NTUSER, 173 ms vs 5 ms) to 2,550x (SOFTWARE, 745.6 s vs 292 ms) in the README, and 78.9x to 1,975.0x in the newer 2026-09-13 run. The ratios grow with hive size because the Python value-decoding path slows down per key on large hives; without values, the parser alone is 6.8x-16.5x faster. The README table comes from the older 2026-07-11 run, and the two runs' Python baselines differ widely (NTUSER 173 ms vs 681.3 ms), so treat any single ratio as approximate. The CPU is not named.

**Why tier C:** First-party (in the regipy repository); a committed harness and dated raw tables, but only 'Linux x86_64' as hardware, and the two runs disagree on Python baselines.

## Use it when

- You run regipy over large SYSTEM or SOFTWARE hives in forensic pipelines

## Skip it when

- You only load hives and look up a few keys (gains are small in absolute terms)

## How it is fast

REGF cells are parsed from an mmap in Rust with lazy iterators and zero-copy names, replacing per-record construct parsing; only the returned dataclasses are built in Python.

## What it costs

- Separate wheel (regipy-rs) to install

## Problems with the evidence

- Alpha backend
- Largest ratios reflect superlinear slowdown in the Python value path
- README table is from the older of two runs, whose Python baselines differ

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | NTUSER.DAT | 1,812 | 173 ms | 5 ms | **38x** | | UsrClass.dat | 6,205 | 948 ms | 17 ms | **55x** | | amcache.hve | 2,105 | 837 ms | 12 ms | **67x** | | SYSTEM | 30,756 | 23.1 s | 91 ms | **253x** | | SYSTEM (Win10 1709) | 43,211 | 118.7 s | 111 ms | **1,068x** | | SOFTWARE | 117,488 | 745.6 s | 292 ms | **2,550x** |
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/README.md)

> | NTUSER.DAT (0.8 MB) | full traversal + values (as_json) | 681.3 ms | 9.8 ms | 8.6 ms | 1.13x | 78.9x |
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> | SOFTWARE (36.0 MB) | full traversal + values (as_json) | 962,343 ms | 544.3 ms | 487.3 ms | 1.12x | 1,975.0x |
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> | amcache.hve (0.9 MB) | full traversal + values (as_json) | 1,815.5 ms | 21.7 ms | 18.4 ms | 1.18x | 98.6x | | | full traversal, no values | 40.7 ms | 6.8 ms | 6.0 ms | 1.14x | 6.8x |
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> | full traversal, no values | 733 ms | 45 ms | **16.5x** |
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> ## 2026-09-13 — quality pass (lazy iterators, mmap, zero-alloc names)
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> - Machine: Linux-6.19.14-108.fc42.x86_64-x86_64-with-glibc2.41 / Python 3.11.9
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/regipy-rs/BENCHMARKS.md)

> Full traversal with values (`recurse_subkeys`), best of 3 runs:
>
> — [github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db63…](https://github.com/mkorman90/regipy/blob/c6de929abc37d8315d1c31aba5e937db636f3303/README.md)

</details>
