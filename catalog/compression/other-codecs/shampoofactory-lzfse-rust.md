# lzfse_rust (pure Rust LZFSE codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure Rust LZFSE encoder and decoder; its author's benchmark has Apple's C reference 1.07-1.28x slower at decoding and 1.11-5.10x slower at encoding on the Snappy corpus.

| | |
|---|---|
| **Beats** | lzfse_ref: Apple's reference C LZFSE library (lzfse/lzfse), built -O3 -march=native and called through FFI |
| **Claimed result** | Relative time, 1.00 = fastest: decode html lzfse_ref 1.24 (816.8 MB/sec) vs lzfse_rust 1.07 (945.7 MB/sec) and ring engine 1.00 (1014.9 MB/sec); decode gaviota 1.28 vs 1.09 and 1.00; decode jpg 1.07 vs 1.00; encode html4 5.10 (89.7 MB/sec) vs 1.00 (457.2 MB/sec); encode jpg 1.11 (55.4 MB/sec) vs 1.00 (61.5 MB/sec) |
| **Workload** | Encode and decode of the Snappy test corpus files (html, urls, jpg, pdf, html4, four text files, protobuf, gaviota) from and into preallocated buffers |
| **Metric** | Mean time per call and throughput (Criterion, formatted with critcmp) |
| **Hardware** | 8GB Intel i5-2500K |
| **OS** | Ubuntu 18.04 (64 bit) |
| **Toolchain** | RUSTFLAGS -C opt-level=3 -C target-cpu=native -C codegen-units=1; reference library CFLAGS -O3 -march=native (compiler versions not stated) |
| **Last commit** | 2026-04-14 |
| **Platforms** | Any Rust target; pure Rust |
| **Install** | cargo add lzfse_rust (CLI: cargo install lzfoo) |
| **Links** | [repository](https://github.com/shampoofactory/lzfse_rust) · [documentation](https://docs.rs/lzfse_rust) · [benchmark](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md) |

## Verdict

On the Snappy corpus the author's Criterion table has the reference C library 1.07-1.28x slower than lzfse_rust at decoding and 1.11-5.10x slower at encoding, with the ring-buffer engine close to the buffer engine. Both sides are built for the native CPU and the harness is in the repository. Two things make the lead look bigger than it is. The C encoder is called with a null scratch buffer, so it allocates its working state on every call, while the Rust encoder is reused across iterations. And the numbers come from a 2011 i5-2500K on Ubuntu 18.04, with no rustc or compiler versions given. The decode lead and most of the encode lead are still credible.

**Why tier A:** Criterion harness in the repository, with the RUSTFLAGS and the C CFLAGS for the reference build documented and the machine stated; first-party and undated.

## Use it when

- You need LZFSE (Apple's format) without linking a C library
- Streaming LZFSE through Read/Write with bounded memory (the ring engine)

## Skip it when

- You are free to pick the format: zstd or lz4 have larger ecosystems
- You already link the system liblzfse on Apple platforms and it is fast enough

## How it is fast

A from-scratch implementation of LZFSE's LZ77 match finding and finite-state-entropy coding with its own hash-chain match finder, plus a ring-buffer engine for streaming that avoids holding the whole input in memory.

## What it costs

- Encoder output is valid LZFSE but not byte-identical to the reference encoder
- Only LZFSE; no LZVN-only or raw modes beyond what the format needs

## Problems with the evidence

- The C reference is called with a null scratch buffer, so it allocates its state on every call while the Rust encoder is reused, which favours Rust on the encode side
- Measured on a 2011 Sandy Bridge desktop; no rustc or C compiler version, and no date
- First-party numbers

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> As a library and with the stated test machine, `lzfse_rust` outperforms `lzfse_ref`. However results will vary with different machines.
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> The machine is an 8GB Intel i5-2500K running [Ubuntu](https://ubuntu.com/) 18.04 (64 bit).
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> decode/snap_uflat00_html       1.24    119.6±0.11µs   816.8 MB/sec    1.07    103.3±0.03µs   945.7 MB/sec    1.00     96.2±0.04µs  1014.9 MB/sec
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> decode/snap_uflat02_jpg        1.07    353.7±0.05µs   331.9 MB/sec    1.00    330.7±0.91µs   355.0 MB/sec
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> decode/snap_uflat11_gaviota    1.28    486.0±0.05µs   361.7 MB/sec    1.09    413.2±0.05µs   425.4 MB/sec    1.00    379.5±0.03µs   463.1 MB/sec
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> encode/snap_uflat02_jpg        1.11      2.1±0.01ms    55.4 MB/sec    1.00   1910.0±5.33µs    61.5 MB/sec
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> encode/snap_uflat05_html4      5.10      4.4±0.00ms    89.7 MB/sec    1.00    854.4±0.08µs   457.2 MB/sec
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/README.md)

> RUSTFLAGS="-C opt-level=3 -C target-cpu=native -C codegen-units=1" cargo bench snap --manifest-path bench/Cargo.toml
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/bench/README.md)

> CFLAGS := -O3 -march=native -Wall
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/lzfse_sys/README.md)

> src.len() as size_t,             ptr::null_mut::<c_void>(),
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/lzfse_sys/src/lib.rs)

> let mut encoder = LzfseEncoder::default();
>
> — [github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b0…](https://github.com/shampoofactory/lzfse_rust/blob/9919a0bf3cec5c16a784422b002b22ee830efd50/bench/src/bench.rs)

</details>
