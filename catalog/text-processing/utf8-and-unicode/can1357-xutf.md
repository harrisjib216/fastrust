# xutf (UTF-8/16/32 transcoding and terminal text)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Branchless pext/pdep UTF transcoder plus terminal text primitives; 10x+ std's per-char transcoding, but only sometimes ahead of simdutf and encoding_rs.

| | |
|---|---|
| **Beats** | std's char-by-char transcoding (str::chars / encode_utf16), encoding_rs, the simdutf crate, unicode-segmentation for grapheme clusters and textwrap for word wrap |
| **Claimed result** | UTF-8 -> UTF-16, ~1 MiB, GB/s (xutf / simdutf / encoding_rs / std-chars): Xeon ascii 25.6 / 22.2 / 27.2 / 2.1; Xeon cjk-3b 8.1 / 6.7 / 2.6 / 2.6; Xeon emoji-4b 6.6 / 4.6 / 2.3 / 2.4; M4 Max ascii 48.7 / 41.2 / 6.9 / 2.0; M4 Max emoji-4b 5.5 / 5.1 / 3.1 / 3.1. UTF-16 -> UTF-8 emoji M4 Max 10.7 vs simdutf 3.5; UTF-32 -> UTF-8 emoji Xeon 30.5 vs 3.2. Graphemes 3.3–12.6× over unicode-segmentation, wrap 6.4–27× over textwrap. README headline: 1.5–2× ahead of simdutf on typical text and 3–10× on emoji-heavy input |
| **Workload** | Transcode, compare, measure width of, segment and wrap ~1 MiB inputs of ASCII, CJK and emoji text; best of 7 samples |
| **Metric** | throughput (GB/s of source bytes) |
| **Hardware** | Apple M4 Max; Intel Xeon w9-3495X |
| **Toolchain** | nightly (rust-toolchain.toml), RUSTFLAGS="-C target-cpu=native" |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; AVX-512, AVX2 and NEON kernels, built with nightly core::simd |
| **Install** | cargo add xutf |
| **Links** | [repository](https://github.com/can1357/xutf) · [documentation](https://docs.rs/xutf) · [benchmark](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md) |

## Verdict

Against std's per-char loops the gap is an order of magnitude (UTF-8 to UTF-16 ASCII: 25.6 GB/s against 2.1 GB/s on Xeon, 48.7 against 2.0 on M4 Max), and grapheme iteration is 3x to 12x unicode-segmentation. The headline against simdutf is overstated: encoding_rs beat xutf on Xeon UTF-8 to UTF-16 ASCII (27.2 against 25.6 GB/s), simdutf tied or won several ASCII cells, and the "3-10x on emoji" holds only for the UTF-16/32 to UTF-8 directions; UTF-8 to UTF-16 emoji was 1.08x (M4) and 1.43x (Xeon) (derived from page data).

**Why tier C:** First-party benchmarks with public scripts, two named CPUs and RUSTFLAGS=-C target-cpu=native stated, but an unversioned nightly toolchain and no independent run.

## Use it when

- You transcode between UTF-8, UTF-16 and UTF-32 in bulk and std's char loops show up in profiles
- Terminal code needs grapheme segmentation, display width, truncation or wrapping without allocation

## Skip it when

- You are on stable Rust only: the crate builds with nightly's core::simd
- Strict validation is required; decoding is deliberately permissive and never fails
- Your input is mostly ASCII UTF-8 to UTF-16 on x86, where encoding_rs and simdutf were as fast or faster

## How it is fast

UTF-8 is treated as a bit permutation: one mask table drives both directions, with pext gathering payload bits on decode and pdep scattering them on encode, so there are no shuffle tables or per-codepoint branches. Bulk paths use core::simd plus hand-written AVX-512 and NEON kernels, and text scanners work in 64-unit blocks turned into bitmasks.

## What it costs

- Permissive decoding maps malformed input to replacement output instead of reporting errors
- Nightly-only toolchain

## Problems with the evidence

- First-party numbers from target-cpu=native builds on two high-end CPUs
- simdutf's validation-skipping entry points are excluded from the comparison
- The headline "3-10x on emoji" applies to some transcoding directions only

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> The result: beats `simdutf` across nearly the entire grid, ASCII included, roughly 1.5–2× ahead on typical text, and **3–10×** ahead on emoji-heavy input.
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> ~1 MiB inputs, best of 7 samples, GB/s of source bytes, both hosts in each figure.
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | ascii    | 25.6 GB/s (1.00x)    | 22.2 GB/s (▼ +15.5%) | **27.2 GB/s (▲ -6.3%)** | 2.1 GB/s (▼ +1125.8%) |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | cjk-3b   | **8.1 GB/s (1.00x)** | 6.7 GB/s (▼ +20.1%)  | 2.6 GB/s (▼ +211.5%)    | 2.6 GB/s (▼ +206.1%)  |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | emoji-4b | **6.6 GB/s (1.00x)** | 4.6 GB/s (▼ +42.2%)  | 2.3 GB/s (▼ +191.1%)    | 2.4 GB/s (▼ +171.6%)  |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | ascii    | **48.7 GB/s (1.00x)** | 41.2 GB/s (▼ +18.2%) | 6.9 GB/s (▼ +605.9%) | 2.0 GB/s (▼ +2378.0%) |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | emoji-4b | **5.5 GB/s (1.00x)**  | 5.1 GB/s (▼ +7.3%)   | 3.1 GB/s (▼ +77.9%)  | 3.1 GB/s (▼ +78.3%)   |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | emoji-4b | **10.7 GB/s (1.00x)** | 3.5 GB/s (▼ +208.8%) | 3.1 GB/s (▼ +243.1%)  | 2.9 GB/s (▼ +265.0%)  |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> | emoji-4b | **30.5 GB/s (1.00x)** | 3.2 GB/s (▼ +853.9%) | 3.5 GB/s (▼ +767.8%)  |
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> Highlights: graphemes 3.3–12.6× over `unicode-segmentation` (width included for free), wrap 6.4–27× over `textwrap`
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> **Intel Xeon w9-3495X**
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> **UTF-8 -> UTF-16** (GB/s)
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> **UTF-16 -> UTF-8** (GB/s)
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> **UTF-32 -> UTF-8** (GB/s)
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> ### Apple M4 Max
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/README.md)

> RUSTFLAGS="-C target-cpu=native"
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/scripts/bench_hosts.sh)

> channel = "nightly"
>
> — [github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3b…](https://github.com/can1357/xutf/blob/92be7bfb228d9a337621393c5b52f514036f3bbd/rust-toolchain.toml)

</details>
