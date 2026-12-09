# FastPSL (Rust Public Suffix List domain splitter for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> Rust Public Suffix List parser for Python claiming ~4x over tldextract, backed only by a one-URL timeit script with no published results.

| | |
|---|---|
| **Beats** | tldextract |
| **Claimed result** | Approximately 4× faster than tldextract (no timings published) |
| **Workload** | Splitting one URL into subdomain, registered domain and public suffix, 100,000 times |
| **Metric** | Microseconds per extract() call |
| **Last commit** | 2025-07-26 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install fastpsl |
| **Links** | [repository](https://github.com/ssrtw/fastpsl) · [documentation](https://pypi.org/project/fastpsl/) · [benchmark](https://github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a9dd/test/benchmark.py) |

## Verdict

The ~4x over tldextract is stated without any published timings, and the benchmark script times a single URL (http://foo:bar@home.arpa:12345) 100,000 times with timeit, so 'typical workloads' is one input. No hardware, versions or results are given, and the project has had no commits since July 2025.

**Why tier D:** First-party claim with a one-input script and no recorded results.

## Use it when

- Splitting very large numbers of hostnames where tldextract shows up in profiles, after measuring on your own data

## Skip it when

- You need tldextract's caching, offline snapshot or private-domain options exactly

## How it is fast

Suffix matching against the cached Public Suffix List runs in Rust rather than tldextract's Python trie lookups and URL handling.

## What it costs

- Downloads the PSL on first use

## Problems with the evidence

- One test URL; no published numbers

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked against [`tldextract`](https://github.com/john-kurkowski/tldextract), FastPSL is approximately **4× faster** under typical workloads.
>
> — [github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a…](https://github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a9dd/README.md)

> testcase = "http://foo:bar@home.arpa:12345"
>
> — [github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a…](https://github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a9dd/test/benchmark.py)

> number=100_000
>
> — [github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a…](https://github.com/ssrtw/fastpsl/blob/4f285acddb1247de40043160b665ac462341a9dd/test/benchmark.py)

</details>
