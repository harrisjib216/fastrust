# kompressor (rANS entropy coder for CompressAI, against its Python/C++ coder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Byte-exact Rust port of CompressAI's rANS coder: about 4x faster on one thread, 56x on 24; no Python bindings yet.

| | |
|---|---|
| **Beats** | CompressAI's reference rANS entropy coder (C++ called from Python) for the mbt2018_mean learned image codec |
| **Claimed result** | RTX PRO 6000 Blackwell host, 24 cores, mbt2018_mean at 1920x1080: encode y (1.57M symbols) ~68 ms reference vs 18.4 ms on 1 thread vs 2.3-2.8 ms on 24 threads; decode y ~100 ms vs 22.3 ms vs 1.7-2.1 ms; y encode + decode 168ms vs 4ms; full pipeline 273ms vs 15ms (summed stages). Headline: ~56x faster entropy coding, ~18.7x end-to-end |
| **Workload** | Entropy coding the y and z latents of CompressAI's mbt2018_mean (quality 3) on a 1080p image, from symbols and CDFs exported from a real forward pass |
| **Metric** | latency per encode or decode |
| **Hardware** | 24 CPU cores with an NVIDIA RTX PRO 6000 Blackwell (CPU model not stated) |
| **Measured** | 2026-08 |
| **Last commit** | 2026-08-26 |
| **Platforms** | Any Rust target; Rust API only (no Python bindings yet) |
| **Install** | cargo add kompressor |
| **Links** | [repository](https://github.com/npow/kompressor) · [documentation](https://docs.rs/kompressor) · [benchmark](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md) |

## Verdict

The ~56x is 24 threads against CompressAI's single-threaded coder; on one thread the byte-identical port encoded the 1.57M-symbol y latent in 18.4 ms against ~68 ms and decoded in 22.3 ms against ~100 ms, about 3.7x and 4.5x (derived from page data), largely from skipping Python list marshaling. The 18.7x end-to-end figure sums separately measured GPU and Rust stages, and there are no Python bindings yet, so CompressAI users cannot drop it in.

**Why tier C:** First-party; the Rust benchmark binary asserts byte-exact output before timing and the Python profiling scripts are in the repository, but reference numbers are approximate, the pipeline figure is not one measured run, and the toolchain is not stated.

## Use it when

- You serve mbt2018_mean-style learned image compression from Rust and the entropy coder dominates latency

## Skip it when

- You call CompressAI from Python: there are no bindings yet, so data must be exported to files
- Models with spatial autoregression, where the chunked parallel coding does not apply

## How it is fast

It works on exported buffers instead of converting tensors to Python lists on every call, replaces the decoder's linear CDF scan with a binary search, and, because mean-scale hyperprior symbols have no spatial dependency, splits the latent into chunks coded in parallel with rayon.

## What it costs

- Validated against one CompressAI model (mbt2018_mean)

## Problems with the evidence

- 56x requires 24 cores; single-thread gains are about 4x
- The end-to-end number adds separately measured stages
- Reference timings are approximate (~68 ms, ~100 ms); single author, one release

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> <i>Byte-exact Rust replacement for CompressAI's entropy coder. ~56x faster.</i>
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> - ~56x faster entropy coding, ~18.7x faster end-to-end on `mbt2018_mean` at 1080p.
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> RTX PRO 6000 Blackwell, 24 cores, real `mbt2018_mean` (quality=3) weights, 1920x1080.
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> reference   ████████████████████████████████████████  273ms kompressor  ██                                          15ms
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> reference   ████████████████████████████████████████  168ms kompressor  █                                            4ms
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> | encode `y` (1.57M symbols) | ~68 ms | 18.4 ms | 2.3-2.8 ms | | decode `y` | ~100 ms | 22.3 ms | 1.7-2.1 ms |
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> Conv and entropy stages were benchmarked separately (PyTorch/CUDA and standalone Rust) and summed, not yet measured as one integrated run.
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> 1. **PyO3 bindings** — call kompressor directly from Python instead of exporting to intermediate files
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/README.md)

> ~25% of the cost is marshaling overhead that's unrelated to the entropy-coding algorithm itself.
>
> — [github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6…](https://github.com/npow/kompressor/blob/fc6421168b61af161997821ca6fe64efff6c0436/python/BENCHMARKS.md)

</details>
