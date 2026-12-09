# PyNanoID (NanoID generator in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust (PyO3/maturin)` · `MIT` · 🟢 active

> NanoID generator implemented in Rust for Python; drop-in generate()/non_secure_generate() with a pure-Python fallback.

| | |
|---|---|
| **Beats** | The package's own pure-Python NanoID implementation (same algorithm as the nanoid PyPI package) |
| **Claimed result** | README: 2-3 times faster; chart medians at size 300: 682 ns (Rust generate) vs 20108 ns (Python generate), 952 ns vs 15919 ns for non-secure; about 29x for the secure path (derived from page data) |
| **Workload** | Generating one 300-character NanoID per call with the default alphabet |
| **Metric** | Median time per call (ns) |
| **Last commit** | 2026-11-20 |
| **Platforms** | PyPI abi3 wheels (Python 3.10+) |
| **Install** | pip install pynanoid |
| **Links** | [repository](https://github.com/arunanshub/pynanoid) · [documentation](https://pypi.org/project/pynanoid/) · [benchmark](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/tests/benchmark.py) |

## Verdict

The README says 2-3x faster, and the checked-in pytest-benchmark chart shows a much bigger gap at size 300: median 682 ns for the Rust generate() against 20,108 ns for the Python fallback (about 29x, derived). The non-secure variants are 952 ns vs 15,920 ns. The baseline is the project's own Python port, not the popular nanoid package itself, and IDs are 300 characters rather than the default 21. At the default size, per-call overhead weighs more and the gap is probably closer to the README's 2-3x. Generating an ID takes microseconds either way, so this only matters for bulk generation.

**Why tier D:** The numbers appear only in a checked-in chart (SVG tooltips) made with a public pytest-benchmark script; no hardware, Python version or date is given.

## Use it when

- You generate large numbers of NanoIDs in Python and per-ID cost shows up in profiles

## Skip it when

- You generate a handful of IDs per request: either version takes microseconds

## How it is fast

Random bytes are drawn in a batch from rand's thread-local CSPRNG and masked into the alphabet in a compiled loop, instead of a per-character Python loop over os.urandom output.

## What it costs

- Secure mode uses rand's userspace CSPRNG (seeded from the OS) rather than calling os.urandom for each ID

## Problems with the evidence

- Baseline is the project's own Python port, not the nanoid package
- Benchmark uses 300-character IDs, not the default 21
- README's 2-3x and the chart's ~29x disagree

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> - **Fast.** 2-3 times faster than Python based generator.
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/README.md)

> <text x="96.75961538461537" y="297.0"
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> test_rust_generate[300]
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> Min: 610.9999 Q1-1.5IQR: 641.9996 Q1: 672.0001 Median: 682.0001
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> Min: 870.9999 Q1-1.5IQR: 871.9999 Q1: 931.9997 Median: 952.0004
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> Min: 15158.0002 Q1-1.5IQR: 15569.0000 Q1: 15839.9998 Median: 15919.9999
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> Min: 19596.9997 Q1-1.5IQR: 19716.9998 Q1: 20018.0002 Median: 20108.0002
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/assets/benchmark.svg)

> @pytest.mark.parametrize("size", [300])
>
> — [github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fb…](https://github.com/arunanshub/pynanoid/blob/f8a71d3630dc5812a2df5f4d42977fba69b2544d/tests/benchmark.py)

</details>
