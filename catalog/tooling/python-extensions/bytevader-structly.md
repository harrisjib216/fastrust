# Structly (Rust log and WHOIS field extractor for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, Aho-Corasick, Rayon)` · `MIT` · 🟡 stale

> Rust key=value log and WHOIS parser for Python, about 4x faster than a compiled regex on synthetic firewall logs and 1.35x faster than construct.

| | |
|---|---|
| **Beats** | Python key=value extraction with the regex package, pygrok, pyparsing and construct; whois-parser for WHOIS |
| **Claimed result** | Firewall, 10,000 lines: 0.0159 s vs 0.0669 s (regex), 0.0574 s (pygrok), 0.0215 s (construct), 1.0422 s (pyparsing). WHOIS: 14.7 µs/run (parse_tuple) vs 326.3 µs (Python startswith+regex); 22.0 vs 122224.4 µs/run vs whois-parser |
| **Workload** | Extracting key=value fields from 10k-line synthetic DNS/DHCP/IPAM/firewall/router logs; parsing WHOIS records |
| **Metric** | Mean seconds per 10k lines; µs per WHOIS record |
| **Last commit** | 2025-11-14 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install structly |
| **Links** | [repository](https://github.com/bytevader/structly) · [documentation](https://pypi.org/project/structly/) · [benchmark](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md) |

## Verdict

The recorded runs back the ~4x: on 10,000 synthetic firewall lines Structly's inline mode takes 0.0159 s against 0.0669 s for a compiled `regex` key=value pattern and 0.0574 s for pygrok, with every parser populating the same 80,000 fields. The closest Python-side option, a construct adapter, is only about 1.35x slower (0.0215 s), so the gap over a well-written baseline is modest. Against whois-parser the difference is huge (22 µs vs 122,224 µs per record), but whois-parser does far more pattern matching. No hardware or versions are given.

**Why tier C:** First-party; benchmark scripts and recorded output are in the repository, but no machine, Python or library versions.

## Use it when

- Bulk extraction of known key=value fields from security or network logs in Python

## Skip it when

- Free-form logs without a fixed key set, where grok-style patterns are needed

## How it is fast

Inline mode finds configured keys with Aho-Corasick and delimiter scans over raw bytes instead of regex backtracking, and batches can be spread across cores with Rayon.

## What it costs

- Field sets must be declared up front

## Problems with the evidence

- Synthetic 10k-line datasets only
- No hardware or versions stated

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks show Structly parsing synthetic DNS and firewall workloads ~4× faster than libraries such as `pygrok`, `pyparsing`, `regex`, or `logparser3`
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/README.md)

> | structly_inline   |   0.0159 |  0.0022 | 630,604 |    80,000 | ok     | | construct_adapter |   0.0215 |  0.0005 | 465,145 |    80,000 | ok     |
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md)

> | pygrok            |   0.0574 |  0.0003 | 174,354 |    80,000 | ok     | | regex             |   0.0669 |  0.0006 | 149,372 |    80,000 | ok     | | pyparsing         |   1.0422 |  0.0126 |   9,595 |    80,000 | ok     |
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md)

> | Rust parse_tuple       | 10,000 |   0.1472 |  0.1472 |  0.000 MiB |  0.003 MiB |   14.7 | ok     |
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md)

> | Py SW→Regex            | 10,000 |   3.2633 |  3.2629 |  0.391 MiB |  0.009 MiB |  326.3 | ok     |
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md)

> | Structly parse     |  100 |   0.0022 |  0.0022 | 0.000 MiB | 0.003 MiB |     22.0 | ok     | | whois-parser parse |  100 |  12.2224 | 12.2188 | 1.438 MiB | 0.322 MiB | 122224.4 | ok     |
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/README.md)

> pattern = regex.compile(r"(?P<key>[\w:/-]+)=(?P<value>[^\s,;|]+)")
>
> — [github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf…](https://github.com/bytevader/structly/blob/81a3b32d76849f559fcab27fa3e59cbf192c5047/benchmarks/benchmark_structly_vs_kv_parsers.py)

</details>
