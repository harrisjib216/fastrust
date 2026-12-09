# pidna (Rust drop-in replacement for Python's idna)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> IDNA 2008/UTS #46 encoding for Python in Rust, roughly 50x faster on ASCII domains and 10-16x on Unicode ones than the idna package.

| | |
|---|---|
| **Beats** | idna (pure Python; version not stated) |
| **Claimed result** | x86-64: api.github.com 50k encodes 408.97 ms vs 6.02 ms (68.0x); UTS #46 ASCII 466.38 vs 9.54 ms (48.9x); 8-label ASCII domain 1501.13 vs 3.59 ms (418.1x); münchen.de UTS #46 243.33 vs 24.59 ms (9.9x); CJK 179.37 vs 10.93 ms (16.4x) |
| **Workload** | Encoding fixed ASCII, Unicode and CJK domain names in a loop of 20k-50k calls |
| **Metric** | median of 5 timed loops |
| **Hardware** | Unnamed x86-64 machine (AVX2); Apple M4 |
| **Last commit** | 2026-11-28 |
| **Platforms** | cp39-abi3 wheels for Linux, macOS and Windows |
| **Install** | pip install pidna |
| **Links** | [repository](https://github.com/gatewaytofredom/pidna) · [documentation](https://pypi.org/project/pidna/) · [benchmark](https://github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a521b500406f/README.md#performance) |

## Verdict

The benchmark is a simple single-threaded loop calling both libraries on the same domain with no result caching on either side, and the gains are plausible for moving idna's per-code-point Python validation into Rust: 49-68x on typical ASCII domains and 7-16x on Unicode ones. The 418x headline is one long synthetic domain (8 hyphenated labels), where idna's per-character checks scale worst. Hardware and idna version are not stated.

**Why tier C:** First-party; the benchmark script is public, but the x86-64 machine, idna version and Python version are not given (an Apple M4 is named for the second column).

## Use it when

- Code that normalizes or validates many hostnames (crawlers, URL parsing, email handling)

## Skip it when

- You encode a handful of domains: idna's tens of microseconds per call rarely matter

## How it is fast

Label validation, UTS #46 mapping and Punycode run in Rust with an all-ASCII fast path checked by SIMD (AVX2/SSE2/NEON), instead of idna's per-code-point Python checks and table lookups.

## What it costs

- Reimplementation; differential fuzzing against idna is the main correctness check

## Problems with the evidence

- 418x comes from one long synthetic domain
- No hardware or idna version for the x86 numbers

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> up to 418x faster on ASCII domains and 10–16x faster on Unicode domains
>
> — [github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a…](https://github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a521b500406f/README.md)

> | Workload | `idna` (x86-64) | `pidna` (x86-64 AVX2) | `pidna` (Apple M4 NEON) |
>
> — [github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a…](https://github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a521b500406f/README.md)

> | Small ASCII (`api.github.com`, 50k) | 408.97 ms | 6.02 ms (**68.0x**) | 5.78 ms (**47.0x** vs M4 `idna`) | | Medium ASCII UTS #46 (`API.GitHub.COM`, 50k) | 466.38 ms | 9.54 ms (**48.9x**) | 8.81 ms (**31.3x** vs M4 `idna`) | | Long ASCII (8 labels, 20k) | 1501.13 ms | 3.59 ms (**418.1x**) | 3.45 ms (**286.2x** vs M4 `idna`) | | Unicode UTS #46 (`münchen.de`, 20k) | 243.33 ms | 24.59 ms (**9.9x**…
>
> — [github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a…](https://github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a521b500406f/README.md)

> ASCII_LONG = ".".join(["sub-domain-label-01"] * 8) + ".example.com"
>
> — [github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a…](https://github.com/gatewaytofredom/pidna/blob/98afdade0ef057e734d0ec005ed3a521b500406f/benchmarks/bench.py)

</details>
