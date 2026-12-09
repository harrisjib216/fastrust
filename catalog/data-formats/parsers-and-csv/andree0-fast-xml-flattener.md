# fast-xml-flattener (Rust XML-to-flat-dict/JSON/CSV/Parquet for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, quick-xml)` · `MIT` · 🟡 stale

> A Rust XML flattener about 4.5-7x faster than xmltodict, but only 1.8-2.5x faster than lxml, with a gap that narrows as files grow.

| | |
|---|---|
| **Beats** | xmltodict and lxml.etree, each followed by a Python flatten function |
| **Claimed result** | flat dict 11 / 225 / 1 089 ms vs lxml 27 / 407 / 2 108 ms and xmltodict 63 / 997 / 4 952 ms (0.5, 5.4, 27 MB); flat JSON 13 / 164 / 884 ms vs xmltodict 93 / 1 147 / 5 374 ms; claimed '4–7× faster than `xmltodict`, 2–2.5× faster than `lxml`' |
| **Workload** | Flatten synthetic nested-record XML (0.5, 5.4 and 27 MB) to a flat dict or JSON string |
| **Metric** | ms, median of 7 runs |
| **Hardware** | Dell Vostro, Intel i7-1260P, 64 GB RAM |
| **OS** | Linux |
| **Toolchain** | CPython 3.13 |
| **Last commit** | 2026-05-28 |
| **Platforms** | CPython wheels |
| **Install** | pip install fast-xml-flattener |
| **Links** | [repository](https://github.com/andree0/fast-xml-flattener) · [documentation](https://pypi.org/project/fast-xml-flattener/) · [benchmark](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/benches/benchmark.py) |

## Verdict

The tables put fast-xml-flattener against xmltodict and lxml, each followed by a hand-written Python flattening walk in benches/benchmark.py (median of 7 after 2 warm-ups). Against xmltodict the flat-dict gap is 63 vs 11 ms, 997 vs 225 ms and 4 952 vs 1 089 ms: about 5.7x, 4.4x and 4.5x (derived from page data). Against lxml it is about 2.45x at 0.5 MB but only about 1.8x at 5.4 MB and 1.9x at 27 MB (derived from page data). That contradicts the README's '2–2.5× faster than `lxml`' and its statement that 'the gap widens with document size'; the gap narrows. The baselines pay for a Python recursion that the Rust path does in one native walk, so the comparison is fair for this task. The input is synthetic XML of uniform records, and no raw results are committed.

**Why tier C:** First-party; public script and stated hardware, but no committed raw output.

## Use it when

- You flatten record-shaped XML into dicts, JSON, CSV or Parquet from Python

## Skip it when

- You need the XML tree itself (lxml)

## How it is fast

Streams XML with a zero-copy parser and builds flat output in one native walk, without a DOM or Python recursion.

## What it costs

- Fixed flattening scheme (dotted keys, [i] for repeated tags)

## Problems with the evidence

- Synthetic uniform XML
- lxml gap narrower than claimed at larger sizes
- No raw results

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | **fast-xml-flattener** | **11 ms** | **225 ms** | **1 089 ms** | | `lxml` + manual flatten | 27 ms | 407 ms | 2 108 ms | | `xmltodict` + manual flatten | 63 ms | 997 ms | 4 952 ms |
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

> | **fast-xml-flattener** | **13 ms** | **164 ms** | **884 ms** | | `xmltodict` + `json.dumps` | 93 ms | 1 147 ms | 5 374 ms |
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

> ### XML → flat dict (median of 7 runs, CPython 3.13)
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

> | Library | 0.5 MB | 5.4 MB | 27 MB |
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

> *Dell Vostro i7-1260P, 64 GB RAM, Linux, CPython 3.13.
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

> **4–7× faster than `xmltodict`, 2–2.5× faster than `lxml`** across all tested sizes. The gap widens with document size
>
> — [github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf24…](https://github.com/andree0/fast-xml-flattener/blob/0939d7f31c242f095c87bf2456f6a9e658f7a588/README.md)

</details>
