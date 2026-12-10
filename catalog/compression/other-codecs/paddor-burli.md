# Bürli (burli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (#![forbid(unsafe_code)])` · `MIT` · 🟢 active

> Pure-Rust, unsafe-free Brotli codec with a q0-q5 encoder that its charts show ahead of Google's C Brotli on small inputs, with no numbers given in text.

| | |
|---|---|
| **Beats** | Google Brotli C 1.1.0 (also rust-brotli 8.0.4 and mbrotli 0.5.19) at qualities 0-5 |
| **Claimed result** | Directional: the README says it encodes and decodes small inputs, from 512 B, faster than Google's C library, and charts a 14-file web-corpus q0..q5 pipeline geomean in which it leads; no numeric ratio is given in text |
| **Workload** | Compress and decompress a 14-file web corpus (JavaScript, CSS, JSON, HTML) and 64 slices of Silesia files per input size from 512 B to 1 MB, qualities 0-5 |
| **Metric** | seconds per GB of compress + decompress (and transfer at 100 MB/s); encode and decode MB/s for small inputs |
| **Hardware** | Linux VM on a 2018 Mac Mini, Intel Core i7-8700B @ 3.20GHz, performance governor, turbo off |
| **OS** | Linux (VM) |
| **Last commit** | 2026-11-19 |
| **Platforms** | Any Rust target; also published to JSR as @paddor/burli compiled to WebAssembly |
| **Install** | cargo add burli |
| **Links** | [repository](https://github.com/paddor/burli) · [documentation](https://docs.rs/burli) · [benchmark](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/README.md#performance) |

## Verdict

The claim to beat Google's C library is stated only in words and in SVG charts with axis ticks but no data labels, so no ratio can be read off as text. It covers only the q0-q5 encoder (Bürli doesn't encode above q5), was measured in a Linux VM on a 2018 Mac Mini with turbo off, and uses Google Brotli 1.1.0 rather than the current 1.2.0.

**Why tier B:** Independent text tables exist: the mbrotli authors (a competitor) publish per-quality medians of Burli 0.3.3 against Google C Brotli 1.2.0 with method and confidence intervals; Bürli's own comparison exists only as plotted chart marks.

## Use it when

- You compress small web payloads at low Brotli qualities and want a pure-Rust, unsafe-free codec
- You need a Brotli decoder for streams from any quality level without C dependencies

## Skip it when

- You need qualities 6-11 to encode: Bürli's encoder stops at q5
- You need a measured speed ratio against current Google Brotli before switching

## How it is fast

The encoder targets only the fast end of Brotli (q0-q5): it samples input and stores incompressible data or skips through it instead of matching in full, encodes q0 in one pass like Google's fast-fragment encoder, and keeps per-call setup low for small buffers.

## What it costs

- Encoder limited to qualities 0-5
- Bounds-checked safe Rust everywhere, which the project accepts over unsafe fast paths

## Problems with the evidence

- Numbers are only plotted in SVG charts; the text gives no ratio against Google's C library
- Baseline is Google Brotli C 1.1.0, not the current 1.2.0
- Measured in a VM on a 2018 Intel Mac Mini with turbo off; compiler flags are not shown with the charts
- Raw benchmark results stay in a local cache and are not committed
- An independent comparison by the authors of mbrotli, a competing Rust Brotli crate, recorded 2026-10-30 on one pinned vCPU of an AMD Ryzen 9 7950X VDS (Burli 0.3.3 against Google C Brotli 1.2.0, cold API calls including setup, medians over eight corpora from empty and 44 bytes to 1 MiB), put Burli's decoding at 2.5-3.4x C's speed for streams of every source quality, but its encoding at only 0.79-1.20x C at q1-q5 and 2.01x at q0.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> **Fast on small inputs.** Encodes and decodes small inputs, from 512 B, faster than rust-brotli, mbrotli, and Google's C library.
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/README.md)

> The encoder currently supports qualities 0 through 5.
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/README.md)

> 14-file web corpus: q0..q5 pipeline geomean @100 MB/s (lower is better)
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Linux VM on a 2018 Mac Mini, Intel Core i7-8700B @ 3.20GHz, performance governor, turbo off
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Google Brotli C 1.1.0
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/summary.svg)

> Encode Throughput vs Input Size (64 distinct Silesia slices per size)
>
> — [github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a…](https://github.com/paddor/burli/blob/c227f575c2c0e37677c32ea89c9139770ad82a5c/doc/charts/x86_64/small_encode.svg)

> The complete **384-case** run `dec-2026-10-30-amd` compares Google C Brotli 1.2.0, the local mbrotli 0.5.19 checkout, Rust brotli 9.0.0 and Burli 0.3.3.
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> | Source quality | Google C | mbrotli | Rust brotli | Burli | mbrotli / Burli | | --- | ---: | ---: | ---: | ---: | ---: | | q0 | 1.000× | 3.059× | 0.446× | 2.873× | 1.036× | | q1 | 1.000× | 3.196× | 0.445× | 3.129× | 1.020× | | q2 | 1.000× | 3.325× | 0.570× | 3.362× | 1.056× | | q3 | 1.000× | 2.548× | 0.563× | 2.536× | 0.986×…
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> One process ran at a time on logical CPU 1 of an AMD Ryzen 9 7950X Linux VDS with two KVM vCPUs.
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/decoder-comparison.md)

> | Google C | 1.000× | 1.000× | 8 | | mbrotli | 1.349× | 1.000× | 8 | | Rust brotli | 0.090× | 1.095× | 8 | | SIMD Brotli | 0.100× | 1.095× | 8 | | Burli | 2.011× | 1.000× | 8 |
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoders/q0.md)

> | Burli | 0.793× | 1.000× | 8 |
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoders/q2.md)

> | Burli | 0.942× | 1.000× | 8 |
>
> — [raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc2343…](https://raw.githubusercontent.com/m-compressors/mbrotli/f0ba888cc15fbbc234359fa713606072f10a6c30/docs/benchmarks/encoders/q5.md)

</details>
