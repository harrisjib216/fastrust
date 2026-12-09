# lz4-napi (LZ4 for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> napi-rs binding of lz4_flex whose 'fastest LZ4 in Node.js' claim is untested; its benchmark only shows LZ4 is 8x-17x faster than gzip and level with snappy.

| | |
|---|---|
| **Beats** | node:zlib gzip and deflate (the built-in compressors); no other LZ4 package (lz4, lz4js, lz4-wasm) is measured |
| **Claimed result** | M4 Pro, async API on one file: compress lz4 7,355 ops/s, snappy 7,384, gzip 444, deflate 442, Brotli 6; decompress lz4 19,095 ops/s, snappy 14,424, gzip 2,442, deflate 2,467, Brotli 1,659. That is 16.6x and 7.8x over gzip and 1.00x and 1.32x against snappy (derived from page data) |
| **Workload** | Async compress and uncompress of the repository's yarn.lock with lz4-napi (block format), snappy 7 and node:zlib at default levels |
| **Metric** | operations per second (benny) |
| **Hardware** | Apple M4 Pro (12 cores), 24 GB |
| **Toolchain** | lz4-napi 2.x (lz4_flex), snappy ^7.3.3, benny; Node.js version not stated |
| **Measured** | 2026-08-18 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Windows, macOS, Linux (glibc and musl), FreeBSD, Android and OpenHarmony |
| **Install** | npm install lz4-napi |
| **Links** | [repository](https://github.com/antoniomuso/lz4-napi) · [documentation](https://www.npmjs.com/package/lz4-napi) · [benchmark](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md) |

## Verdict

The package calls itself the fastest LZ4 library in Node.js, but its benchmark never runs another LZ4 implementation. What it shows is a codec comparison on an M4 Pro: LZ4 compressed 16.6x and decompressed 7.8x as many times per second as node:zlib gzip, tied snappy on compression and was 1.3x faster on decompression.

**Why tier C:** First-party benny run with the script in the repository and the CPU stated (M4 Pro); no OS or Node.js version, one input file, and no LZ4 competitor in the run.

## Use it when

- You need LZ4 block or frame format in Node.js (interop with Kafka, ClickHouse or other LZ4 producers) without node-gyp
- You want a much faster compressor than gzip and can accept a lower ratio

## Skip it when

- You picked it because it is 'the fastest LZ4': no other LZ4 package was benchmarked
- Compression ratio matters: gzip, Brotli or zstd produce much smaller output

## How it is fast

lz4_flex is a pure-Rust LZ4 codec (used here with its default safe encoder and decoder), and the binding runs it on the libuv thread pool. LZ4 trades ratio for speed (no entropy coding), so most of the gap to gzip is the codec, not the implementation.

## What it costs

- A native addon per platform
- LZ4 output is larger than gzip or zstd output for the same input

## Problems with the evidence

- No other LZ4 implementation appears in the benchmark, so 'fastest lz4' is unsupported by the project's own data
- The README's M4 Pro numbers were added in an August 2026 README rewrite; OS and Node.js version are not stated
- One input file (yarn.lock); ratios for other data will differ

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> "description": "Fastest lz4 compression library in Node.js, powered by napi-rs and lz4-flex."
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/package.json)

> | Processor | M4 Pro        | | CPU cores | 12            | | Memory    | 24 GB         |
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> | `lz4`      |     7,355 ops/s | ±1.73% | 0.39% slower                | | `lz4 dict` |     6,375 ops/s | ±0.29% | 13.66% slower               | | `snappy`   | **7,384 ops/s** | ±0.53% | **Fastest**                 | | `gzip`     |       444 ops/s | ±0.50% | 93.99% slower               | | `deflate`  |       442 ops/s | ±0.62% | 94.01% slower               | | `brotli`   |         6 ops/s | ±0.73% …
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> | `lz4`      | **19,095 ops/s** | ±1.51% | **Fastest**                 | | `lz4 dict` |     17,644 ops/s | ±1.51% | 7.6% slower                 | | `snappy`   |     14,424 ops/s | ±0.50% | 24.46% slower               | | `gzip`     |      2,442 ops/s | ±0.60% | 87.21% slower               | | `deflate`  |      2,467 ops/s | ±0.61% | 87.08% slower               | | `brotli`   |      1,659 ops/s | ±…
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> const FIXTURE = readFileSync(join(fileURLToPath(import.meta.url), '..', '..', 'yarn.lock'))
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/benchmark/bench.mjs)

> "snappy": "^7.3.3",
>
> — [github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced…](https://github.com/antoniomuso/lz4-napi/blob/f40ed54fe9f97712c29d4e937d6ced271153ed22/package.json)

</details>
