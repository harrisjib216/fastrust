# compression-rspack-plugin (Rust parallel gzip/brotli asset compression for Rspack, against compression-webpack-plugin)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A drop-in Rust replacement for compression-webpack-plugin in Rspack: 3x faster compression phase and 2.2x faster build on a 1,400-asset production app.

| | |
|---|---|
| **Beats** | compression-webpack-plugin (webpack's official plugin, compressing through Node.js zlib), which it replaces as a drop-in |
| **Claimed result** | Apple M3 Pro 14-core, production Rspack build of ~1,400 assets: build 37.3s against 82.7s (2.2x), compression phase 20.3s against 61.1s (3.0x); gzip-6 on 1 MB 3.30 GiB/s against 0.66 GiB/s (5.0x), on 1 KB 143 against 106 MiB/s (1.4x); deflate-6 1 MB 2.9x |
| **Workload** | A production Rspack build of about 1,400 assets compressed to .gz and .br; plus per-input-size gzip-6 and deflate-6 throughput |
| **Metric** | build wall time (average of 3); compression phase time from RsDoctor; throughput |
| **Hardware** | Apple M3 Pro (14-core) |
| **OS** | macOS |
| **Toolchain** | Rust flate2 1.1 with zlib-ng and brotli 8.0 on rayon; Node.js version not stated |
| **Measured** | 2026-03-30 |
| **Last commit** | 2026-03-30 |
| **Platforms** | Rspack plugin; prebuilt binaries for macOS (arm64, x64) and Linux (x64 glibc, arm64 glibc, x64 musl); no Windows binary |
| **Install** | npm install compression-rspack-plugin |
| **Links** | [repository](https://github.com/ramon-villain/compression-rspack-plugin) · [documentation](https://www.npmjs.com/package/compression-rspack-plugin) · [benchmark](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md) |

## Verdict

On the author's production Rspack build (~1,400 assets) build time fell from 82.7s to 37.3s (2.2x) and the compression phase from 61.1s to 20.3s (3.0x); per-call gzip-6 throughput is 1.4x on 1 KB inputs up to 5.0x on 1 MB. The claim is modest and matches the table.

**Why tier C:** First-party, one production build averaged over 3 runs on a stated machine (Apple M3 Pro 14-core), no benchmark script committed and no Node.js version given.

## Use it when

- You build with Rspack and compression-webpack-plugin is a large part of production build time
- You build on macOS or Linux

## Skip it when

- You rely on compression-webpack-plugin's compilation cache, which this plugin does not have yet
- You build on Windows: no binary ships

## How it is fast

Built-in algorithms run in Rust (flate2 on zlib-ng, and the brotli crate) in one napi-rs call, parallel across all cores with rayon, where compression-webpack-plugin compresses serially through Node.js zlib; zlib-ng also gives the per-call gzip gain on large inputs.

## What it costs

- No compilation cache yet, so incremental rebuilds recompress
- A native addon per platform

## Problems with the evidence

- One production build on one machine, average of 3
- No benchmark script in the repository
- Custom algorithm callbacks fall back to Node.js zlib

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Rust-native parallel compression plugin for [Rspack](https://rspack.dev). Drop-in replacement for [compression-webpack-plugin](https://github.com/webpack/compression-webpack-plugin).
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> Tested on a production Rspack build (~1,400 assets, Apple M3 Pro 14-core).
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> | **Build time** (avg of 3) | 82.7s | **37.3s** (2.2x faster) | | **Compression phase** (RsDoctor) | 61.1s | **20.3s** (3.0x faster) |
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> | gzip-6 / 1 KB | 106 MiB/s | 143 MiB/s (1.4x) | | gzip-6 / 100 KB | 0.66 GiB/s | 2.77 GiB/s (4.2x) | | gzip-6 / 1 MB | 0.66 GiB/s | 3.30 GiB/s (5.0x) | | deflate-6 / 1 MB | 0.69 GiB/s | 2.03 GiB/s (2.9x) |
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> | Compression | Node.js zlib (serial) | Rust rayon (parallel) + zlib fallback | | Compilation cache | Yes | Not yet |
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> Prebuilt binaries are available for macOS (arm64, x64), Linux (x64 glibc, arm64 glibc, x64 musl).
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/README.md)

> flate2 = { version = "1.1", features = ["zlib-ng"], default-features = false }
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/Cargo.toml)

> "license": "MIT",
>
> — [github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b…](https://github.com/ramon-villain/compression-rspack-plugin/blob/13fff65ec6b7528a4ae1bd5c1d5ed1381f5d3202/package.json)

</details>
