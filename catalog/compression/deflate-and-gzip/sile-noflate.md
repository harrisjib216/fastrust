# noflate (no_std sans-io DEFLATE/zlib/gzip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Dependency-free, no_std, safe-Rust DEFLATE/zlib/gzip codec; decodes 1.9x to 2.5x faster than flate2 (miniz_oxide), but encodes slower than flate2 on newer CPUs and on small inputs.

| | |
|---|---|
| **Beats** | flate2 1.x with its default miniz_oxide backend at Compression::default(), through write::DeflateEncoder and read::DeflateDecoder |
| **Claimed result** | DEFLATE on 1 MiB English text, MB/s, noflate vs flate2: decode 6652 vs 3557 (EPYC 7763), 7080 vs 3485 (EPYC 9V74), 7395 vs 2977 (M1); encode 427 vs 363, 390 vs 498, 600 vs 994. The README summarises decode as about 1.9× on EPYC 7763, 2.0× on EPYC 9V74 and 2.5× on macOS, encode as ~1.2× faster on EPYC 7763 but ~0.8× and ~0.6× on the others, 3–5× slower than flate2 near 1 KiB inputs, and CRC-32 at ~5× slower than crc32fast on x86_64 (2256 vs 12172 MB/s on EPYC 7763). |
| **Workload** | One-shot DEFLATE compress and decompress of 1 MiB of English text (plus 1 KiB, 64 KiB, zeros and random inputs in the full matrix), both libraries in the same binary; decode input is flate2's compressed output; CRC-32 and Adler-32 of 1 MiB |
| **Metric** | throughput (MB/s; encode of raw input, decode of decompressed output) |
| **Hardware** | GitHub Actions runners: AMD EPYC 7763 (Zen 3) and EPYC 9V74 (Zen 4) 4-vCPU Azure VMs; Apple M1 Virtual (3 vCPU) |
| **OS** | ubuntu-latest and macos-latest GitHub runners |
| **Toolchain** | rustc 1.95.0, --release, BENCH_REPEATS=30 (cargo run --release --example bench) |
| **Measured** | 2026-04 |
| **Last commit** | 2026-09-06 |
| **Platforms** | Any Rust target; no_std with alloc; #![forbid(unsafe_code)]; MSRV 1.88 |
| **Install** | cargo add noflate |
| **Links** | [repository](https://github.com/sile/noflate) · [documentation](https://docs.rs/noflate) · [benchmark](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/README.md) |

## Verdict

Decoding holds up: about 1.9x to 2.5x flate2's throughput on 1 MiB of English text on all three runner types. Encoding does not: noflate is ~1.2x faster on EPYC 7763 but ~0.8x and ~0.6x of flate2 on EPYC 9V74 and Apple M1, 3-5x slower near 1 KiB, and its CRC-32 is ~5x slower than crc32fast on x86_64. The README states all of this itself.

**Why tier A:** Public benchmark examples in the repo and a GitHub Actions workflow, rustc 1.95.0 --release, runner CPUs named, medians over 40 workflow runs with best-of-30 per run; first-party.

## Use it when

- You decompress large DEFLATE/gzip/zlib payloads and want a dependency-free, no_std, forbid(unsafe) codec
- You need sans-io streaming or WebSocket permessage-deflate without pulling in flate2

## Skip it when

- Compression speed matters on modern x86 or Apple silicon, where flate2 encoded faster
- You compress many small (around 1 KiB) messages, where noflate was 3 to 5 times slower
- You need fast CRC-32: noflate's portable CRC is about 5x slower than crc32fast

## How it is fast

A sans-io decoder written for throughput on long inputs, with no I/O adapter layer; the comparison runs flate2 through its Read/Write adapters. The encoder spends more effort on length-limited Huffman tables, which helps ratio on short text but not speed.

## What it costs

- No SIMD or CPU-specific intrinsics, by design, so checksums lag hardware-accelerated crates
- Young crate with a small user base compared with flate2

## Problems with the evidence

- The README calls the numbers rough indicators only; shared CI runners vary and the pool mixes CPU SKUs
- Only flate2's default miniz_oxide backend was compared, not the zlib-rs or zlib-ng backends
- Benchmarked at commit 7ef5eec (April 2026); the crate is 0.1.x

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> - Commit: [`7ef5eec`](https://github.com/sile/noflate/commit/7ef5eec) - Source: GitHub Actions, standard runners   - `ubuntu-latest`: AMD EPYC 7763 (Milan, Zen 3) or 9V74 (Genoa, Zen 4); rarely Intel Xeon Platinum 8370C (Ice Lake) — 4 vCPU x86_64 Azure VMs; the runner pool mixes SKUs   - `macos-latest`: Apple M1 Virtual (3 vCPU, arm64) - Toolchain: `rustc 1.95.0`, `--release` - Methodology: `BENCH…
>
> — [github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b…](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/README.md)

> **DEFLATE, 1 MiB English text** (MB/s):  | platform                    | noflate enc | flate2 enc | noflate dec | flate2 dec | |-----------------------------|------------:|-----------:|------------:|-----------:| | ubuntu — EPYC 7763 (Zen 3)  |         427 |        363 |        6652 |       3557 | | ubuntu — EPYC 9V74 (Zen 4)  |         390 |        498 |        7080 |       3485 | | macos — M1 (V…
>
> — [github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b…](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/README.md)

> **Checksums of 1 MiB** (MB/s):  | platform                    | noflate CRC-32 | crc32fast | noflate Adler-32 | adler32 crate | |-----------------------------|---------------:|----------:|-----------------:|--------------:| | ubuntu — EPYC 7763 (Zen 3)  |           2256 |     12172 |             3037 |          3007 |
>
> — [github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b…](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/README.md)

> - The DEFLATE **decoder** is consistently faster than `flate2` on text — about 1.9× on EPYC 7763, 2.0× on EPYC 9V74, and 2.5× on macOS for the 1 MiB case. Random data also favours noflate. See the raw workflow logs for the full matrix. - The DEFLATE **encoder** picture is CPU-dependent: on EPYC 7763 noflate is ~1.2× faster than `flate2` on 1 MiB English text, but on the newer EPYC 9V74 (~0.8×) and…
>
> — [github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b…](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/README.md)

> let mut e = flate2::write::DeflateEncoder::new(Vec::new(), flate2::Compression::default());
>
> — [github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b…](https://github.com/sile/noflate/blob/594302ab6b7f41f3ab7fbeb032b63969a0c35b7a/examples/bench.rs)

</details>
