# pjmespath (Rust JMESPath engine, drop-in for Python's jmespath)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> A Rust JMESPath evaluator for Python that runs jmespath.search about 8x faster on the same queries.

| | |
|---|---|
| **Beats** | jmespath (pure Python; version not stated) |
| **Claimed result** | Small search 2.38 µs vs 0.23 µs (10.25×); medium AWS search 473.23 vs 59.31 µs (7.98×); large 1k-item sort/filter 1747.77 vs 203.99 µs (8.57×) on x86-64; 7.16×-8.16× on Apple M4 |
| **Workload** | jmespath.search with three fixed expressions over in-memory Python data |
| **Metric** | mean microseconds per call |
| **Hardware** | Unnamed x86-64 machine; Apple M4 |
| **Last commit** | 2026-11-28 |
| **Platforms** | cp39-abi3 wheels for Linux, macOS and Windows |
| **Install** | pip install pjmespath |
| **Links** | [repository](https://github.com/gatewaytofredom/pjmespath) · [documentation](https://pypi.org/project/pjmespath/) · [benchmark](https://github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886545ec3670aca27b/README.md#performance) |

## Verdict

7-10x faster search() is plausible and the comparison is fair on caching: both pjmespath and jmespath keep a cache of parsed expressions, so the loop measures evaluation over Python dicts. Workloads are three fixed queries (a nested lookup, an AWS-style filter/projection, a sort over 1,000 items), single-threaded; hardware and versions are not stated.

**Why tier C:** First-party; the benchmark script is public but machine, Python and jmespath versions are not stated.

## Use it when

- boto3/AWS CLI-style tooling or APIs that run JMESPath queries over large responses in hot loops

## Skip it when

- Occasional queries over small documents

## How it is fast

Parsed expressions are cached (up to 512) and evaluated in Rust directly against Python objects, avoiding jmespath's Python tree-walking interpreter and visitor dispatch.

## What it costs

- Reimplementation of the JMESPath spec; jmespath's custom-function hooks may differ

## Problems with the evidence

- Three synthetic queries; no hardware or versions

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> a drop-in replacement for `jmespath` that runs **7–10× faster**
>
> — [github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886…](https://github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886545ec3670aca27b/README.md)

> | Workload | `jmespath` | `pjmespath` (x86-64) | `pjmespath` (Apple M4) |
>
> — [github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886…](https://github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886545ec3670aca27b/README.md)

> | Small (`search`) | 2.38 µs | 0.23 µs (10.25×) | 0.19 µs (7.16×) | | Medium AWS (`search`) | 473.23 µs | 59.31 µs (7.98×) | 41.20 µs (7.96×) | | Large 1k (`search`) | 1747.77 µs | 203.99 µs (8.57×) | 144.29 µs (8.16×) |
>
> — [github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886…](https://github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886545ec3670aca27b/README.md)

> const MAX_CACHE_SIZE: usize = 512;
>
> — [github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886…](https://github.com/gatewaytofredom/pjmespath/blob/557fcfa89f2516b4383743886545ec3670aca27b/src/parser.rs)

</details>
