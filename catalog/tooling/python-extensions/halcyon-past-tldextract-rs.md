# tldextract-rs (Rust drop-in replacement for Python's tldextract)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3, rayon)` · `MIT` · 🟢 active

> tldextract with the Public Suffix List compiled into a Rust trie: about 6x faster per call, 100x faster only at cold start.

| | |
|---|---|
| **Beats** | tldextract 5.4.0 (pure Python, bundled Public Suffix List snapshot) |
| **Claimed result** | Cold start + 1st extract 88.34 ms vs 0.83 ms (106.35x); single-URL loop 1M URLs 2.061 s vs 0.330 s (6.25x), 100k 6.33x; 5M URLs extract_domains_many (8 cores) vs loop 10.761 s vs 0.719 s (14.96x); 8-thread crawler 0.412 s vs 0.017 s (23.64x) |
| **Workload** | Splitting URLs into subdomain, domain and public suffix, from cold start, in single-call loops, in batches and from 8 threads |
| **Metric** | wall time |
| **Hardware** | Apple M3 (8 cores) |
| **OS** | macOS |
| **Toolchain** | maturin develop --release; Python 3.12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython wheels |
| **Install** | pip install tldextract-rs |
| **Links** | [repository](https://github.com/halcyon-past/tldextract-rs) · [documentation](https://pypi.org/project/tldextract-rs/) · [benchmark](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md) |

## Verdict

'100x+ faster' is the cold-start figure (import plus first call: 88.34 ms vs 0.83 ms), where tldextract parses the suffix list at runtime and tldextract-rs compiles it in. Per call the gain is about 6.3x (single-URL loops of 100k and 1M URLs). The 14.96x and 23.64x rows compare rayon batches or GIL-free threads on 8 cores with tldextract's single-threaded loop. The baseline is set up fairly (no network fetch of the list).

**Why tier A:** First-party, but the subprocess-isolated benchmark and stress-test scripts are public, with machine (Apple M3, 8 cores), Python 3.12, a release build and the baseline versions stated.

## Use it when

- Crawlers and log pipelines splitting millions of URLs
- Short-lived processes and serverless functions where tldextract's start-up cost matters

## Skip it when

- You need an up-to-date suffix list fetched at runtime: the list is fixed at build time
- A few lookups per request: per-call gain is ~6x on a sub-microsecond operation

## How it is fast

The Public Suffix List is compiled into a trie at build time, so there is no runtime list parsing, and lookups walk labels in Rust; batch calls release the GIL and spread URLs across cores with rayon, optionally returning plain strings instead of result objects.

## What it costs

- Suffix list updates need a new release

## Problems with the evidence

- Batch and threaded figures use 8 cores against single-threaded tldextract
- Headline 100x is cold start, not throughput

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Extract subdomains, domains, and public suffixes 100x+ faster
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/README.md)

> Measured on **Apple M3 (8 cores, macOS, Python 3.12)** using `python benchmarks/bench_tldextract.py`:
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md)

> | **Cold start + 1st extract** | 88.34 ms | **0.83 ms** | **106.35x faster** |
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md)

> | **Single-URL loop (100k)** | 0.205 s (488,449 URLs/s) | **0.032 s (3,090,784 URLs/s)** | **6.33x faster** | | **Single-URL loop (1M)** | 2.061 s (485,164 URLs/s) | **0.330 s (3,032,873 URLs/s)** | **6.25x faster** |
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md)

> | **5M diverse URLs (`extract_domains_many` vs loop)** | 10.761 s (464,634 URLs/s) | **0.719 s (6,950,948 URLs/s)** | **14.96x faster** | | **8-thread crawler (200k URLs)** | 0.412 s | **0.017 s** | **23.64x faster** (GIL-free) |
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md)

> | **`tldextract`** (`5.4.0`) | Loop | 2.058 s | 485,974 URLs/s | **17.90x faster** |
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/docs/benchmarks.md)

> py_extractor = tldextract.TLDExtract(suffix_list_urls=())
>
> — [github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da…](https://github.com/halcyon-past/tldextract-rs/blob/fde34ba7c146cef6d1fac8da1b209585467bdab6/benchmarks/bench_tldextract.py)

</details>
