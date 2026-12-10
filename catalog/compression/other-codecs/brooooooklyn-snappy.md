# snappy 7+ (Snappy compression for Node.js, against snappy 6)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> The npm snappy package since version 7, a napi-rs binding of BurntSushi's rust-snappy that compressed 2.1x faster than the C++ binding it replaced.

| | |
|---|---|
| **Beats** | snappy 6 (kesla/node-snappy, the node-gyp binding of Google's C++ Snappy) that version 7 replaced on npm; node:zlib gzip, deflate and Brotli for scale |
| **Claimed result** | AMD Ryzen 9 5950X, Windows 11, async API on one file: compress 4 220 ops/s against snappy 6 2 018 ops/s, gzip 233, deflate 235 and Brotli 7; decompress 8 528 ops/s against 6 357, gzip 1 406, deflate 1 435 and Brotli 1 208. That is 2.09x and 1.34x over snappy 6 and 18x and 6.1x over gzip (derived from page data) |
| **Workload** | Async compress and uncompress of the repository's yarn.lock with each library (node:zlib at default levels), many calls in flight |
| **Metric** | operations per second (benny) |
| **Hardware** | AMD Ryzen 9 5950X (16 cores), 32 GB |
| **OS** | Windows 11 (10.0.22000) |
| **Toolchain** | snappy 7.1.1 (rust-snappy via napi-rs), snappy@6 as legacy-snappy, benny; Node.js version not stated |
| **Measured** | 2021-12-22 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Node.js addon (napi-rs) with 18 prebuilt targets across Windows, macOS, Linux, FreeBSD, Android and OpenHarmony, plus wasm32-wasi for browsers |
| **Install** | npm install snappy |
| **Links** | [repository](https://github.com/Brooooooklyn/snappy) · [documentation](https://www.npmjs.com/package/snappy) · [benchmark](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md) |

## Verdict

On a Ryzen 9 5950X in December 2021, the rust-snappy rewrite compressed 2.1x and decompressed 1.3x as many times per second as the C++ snappy 6 binding through the async API, and was 18x/6x faster than gzip. The README itself says snappyjs is faster for small inputs.

**Why tier C:** First-party benny run with hardware and OS stated and the script in the repository at that commit; no Node.js version, one input file, and the numbers are five years old.

## Use it when

- You already depend on snappy (Kafka, Parquet, LevelDB-style formats) and are on snappy 6 or a JavaScript port
- You compress many medium or large buffers asynchronously on a server

## Skip it when

- Your buffers are small and you need no async API: the README says snappyjs is faster there and it also runs in browsers
- You need a good compression ratio rather than speed: gzip or zstd shrink data far more

## How it is fast

rust-snappy implements the same Snappy block format as Google's C++ library with similar hash-table match finding and unaligned word copies, so the codec itself is not where a 2x comes from. Version 7 runs each call as a Node-API async task on the libuv thread pool and hands the output back as a Buffer; the project does not break down how much of the gap over the old NAN-based binding is binding overhead versus codec speed.

## What it costs

- A native addon per platform; the browser build needs cross-origin isolation for SharedArrayBuffer

## Problems with the evidence

- The comparison is from December 2021 with snappy 7.1.1; the package is now 7.4.x and the benchmark was moved to tinybench without republishing
- One input file (yarn.lock) and Windows only; Node.js version not recorded
- The baseline is another native binding, not pure JavaScript; snappyjs is not in the table
- An independent run in the lz4-napi README (as of December 2026, Apple M4 Pro, benny, async API on lz4-napi's own yarn.lock, snappy 7.3.3) found compression at 7,384 ops/s against 444 for node:zlib gzip and 6 for Brotli, and decompression at 14,424 against 2,442 for gzip, about 16.6x and 5.9x over gzip, in line with the first-party ratios; snappy 6, the main baseline, was not in that run (ratios derived from page data).

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> Fastest Snappy compression library in Node.js, powered by [napi-rs](https://napi.rs) and [rust-snappy](https://github.com/BurntSushi/rust-snappy).
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> > For small size data, [snappyjs](https://github.com/zhipeng-jia/snappyjs) is faster, and it support browser. But it doesn't have async API, which is important for Node.js program.
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> OS: Windows 11 x86_64
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> CPU: AMD Ryzen 9 5950X (32) @ 3.400GHz
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> Running "Compress" suite... Progress: 100%    snappy:     4 220 ops/s, ±0.66%   | fastest    snappy-v6:     2 018 ops/s, ±0.84%   | 52.18% slower    gzip:     233 ops/s, ±0.52%     | slowest, 94.48% slower    deflate:     235 ops/s, ±0.45%     | 94.43% slower    brotli:     7 ops/s, ±0.51%       | slowest, 99.85% slower
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> Running "Decompress" suite... Progress: 100%    snappy:     8 528 ops/s, ±1.03%   | fastest    snappy-v6:     6 357 ops/s, ±1.76%   | 25.46% slower    gzip:     1 406 ops/s, ±1.80%   | slowest, 83.51% slower    deflate:     1 435 ops/s, ±1.88%   | 83.17% slower    brotli:     1 208 ops/s, ±1.50%   | slowest, 86.99% slower
>
> — [github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5ae…](https://github.com/Brooooooklyn/snappy/blob/16966564a6bb87059d42f7e476bc5aea48fe3e73/README.md)

> "legacy-snappy": "npm:snappy@6",
>
> — [github.com/Brooooooklyn/snappy/blob/d957a83e86ac22b432c70451171e8ec…](https://github.com/Brooooooklyn/snappy/blob/d957a83e86ac22b432c70451171e8eca4bf70ae1/package.json)

> const FIXTURE = readFileSync(join(__dirname, '..', 'yarn.lock'))
>
> — [github.com/Brooooooklyn/snappy/blob/d957a83e86ac22b432c70451171e8ec…](https://github.com/Brooooooklyn/snappy/blob/d957a83e86ac22b432c70451171e8eca4bf70ae1/benchmark/bench.ts)

> | Processor | M4 Pro        |
>
> — [raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d…](https://raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> | `snappy`   | **7,384 ops/s** | ±0.53% | **Fastest**                 | | `gzip`     |       444 ops/s | ±0.50% | 93.99% slower               | | `deflate`  |       442 ops/s | ±0.62% | 94.01% slower               | | `brotli`   |         6 ops/s | ±0.73% | **Slowest · 99.92% slower** |
>
> — [raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d…](https://raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> | `snappy`   |     14,424 ops/s | ±0.50% | 24.46% slower               | | `gzip`     |      2,442 ops/s | ±0.60% | 87.21% slower               | | `deflate`  |      2,467 ops/s | ±0.61% | 87.08% slower               | | `brotli`   |      1,659 ops/s | ±0.43% | **Slowest · 91.31% slower** |
>
> — [raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d…](https://raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d4e937d6ced271153ed22/README.md)

> "snappy": "^7.3.3",
>
> — [raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d…](https://raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d4e937d6ced271153ed22/package.json)

> b.add('snappy', () => {       return snappy.compress(FIXTURE)     }),
>
> — [raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d…](https://raw.githubusercontent.com/antoniomuso/lz4-napi/f40ed54fe9f97712c29d4e937d6ced271153ed22/benchmark/bench.mjs)

</details>
