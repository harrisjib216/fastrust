# Bürli (burli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (#![forbid(unsafe_code)])` · `MIT` · 🟢 active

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

**Why tier D:** First-party; the comparison numbers exist only as plotted chart marks, though the harness is in the repository with documented commands.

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

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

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

</details>
