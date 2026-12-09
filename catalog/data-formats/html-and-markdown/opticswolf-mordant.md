# mordant (CommonMark/GFM Markdown for Python on the rushdown Rust parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, rushdown)` · `MIT` · 🟢 active

> A Rust-backed Markdown renderer for Python that its own results file puts at 2-5x faster than mistune and markdown-it-py, not the README's 10x+.

| | |
|---|---|
| **Beats** | python-markdown, mistune and markdown-it-py (pure Python) |
| **Claimed result** | README (single thread): medium 0.155 ms vs mistune 2.448 ms and python-markdown 6.455 ms; 202 KB 2.763 ms vs mistune 38.152 ms and python-markdown 621.295 ms; 'up to 55x faster than python-markdown'. Committed results file: medium 0.993 ms vs mistune 2.464 ms (2.48x); 202 KB 22.210 ms vs mistune 41.941 ms (1.89x) and python-markdown 651.026 ms (29.31x) |
| **Workload** | markdown_to_html on four fixtures (400 B, 5.4 KB, 26.7 KB, 202 KB) |
| **Metric** | average ms over 50 iterations |
| **Last commit** | 2026-11-22 |
| **Platforms** | CPython wheels; also a Rust crate |
| **Install** | pip install mordant |
| **Links** | [repository](https://github.com/opticswolf/mordant) · [documentation](https://pypi.org/project/mordant/) · [benchmark](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/mordant-py/benchmarks/README.md) |

## Verdict

The README's single-thread table (e.g. medium 5.4 KB: 0.155 ms vs mistune 2.448 ms, about 16x) does not match the results file committed with the benchmark suite, which has mordant 6x slower on the same fixtures (0.993 ms medium, 3.727 ms large, 22.21 ms on 202 KB) and summarizes it as 2-5x faster than mistune and markdown-it-py and 6-30x faster than python-markdown. The headline 'up to 55x' matches neither. The QUICKREF multi-thread table also shows pure-Python python-markdown scaling 4.35x on 4 threads, which contradicts the suite's own GIL results (about 1x). No machine is stated for any figure.

**Why tier D:** First-party; scripts and a results file are public, but the published tables disagree with that file and with each other, and no hardware or versions are given.

## Use it when

- Rendering many Markdown documents from Python, especially across threads

## Skip it when

- You need python-markdown's extension ecosystem or exact output
- You expect the README's 10x+ over mistune: the committed measurements show 2-5x

## How it is fast

Parsing and HTML rendering run in Rust (rushdown, a goldmark port) and release the GIL, so documents render without Python-level tokenization and can be processed in parallel threads.

## What it costs

- Output follows CommonMark/GFM, not python-markdown's dialect

## Problems with the evidence

- README and committed results disagree by about 6x on mordant's own times
- Multi-thread table shows implausible 4x scaling for pure-Python parsers
- No hardware, Python or library versions

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> up to 55x faster than python-markdown on large documents
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/README.md)

> | Medium (5.4KB) | **0.155ms** | 2.448ms | 3.940ms | 6.455ms | | Large (26.7KB) | **0.410ms** | 8.611ms | 16.743ms | 31.304ms | | Data (202KB) | **2.763ms** | 38.152ms | 65.736ms | 621.295ms |
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/README.md)

> | **mordant** | **0.993** | **1.00x** | | mistune | 2.464 | 2.48x |
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/mordant-py/benchmarks/README.md)

> | **mordant** | **22.210** | **1.00x** | | mistune | 41.941 | 1.89x | | markdown-it-py | 71.450 | 3.22x | | python-markdown | 651.026 | 29.31x |
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/mordant-py/benchmarks/README.md)

> Mordant is consistently **2-5x faster** than Python-native alternatives and **6-30x faster** than python-markdown.
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/mordant-py/benchmarks/README.md)

> "name": "medium/total",           "library": "mordant",           "fixture": "total",           "iterations": 50,           "total_seconds": 0.0497,           "per_second": 1006.82,           "avg_ms": 0.993,
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/mordant-py/benchmarks/results_final.json)

> | python-markdown | ~59 docs/s | ~257 docs/s | 4.35x |
>
> — [github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0…](https://github.com/opticswolf/mordant/blob/8dc63c7ca5c8df03f75bd70a3c6bbfc0b7905e89/docs/QUICKREF.md)

</details>
