# @electron-internal/extract-zip (Rust zip extraction for Electron's tooling, against extract-zip)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Electron's Rust replacement for the extract-zip npm package, about 1.9x faster on archives with many entries and up to 9.4x on large compressible files.

| | |
|---|---|
| **Beats** | extract-zip 2.0.1 (max-mapper's pure-JavaScript extractor on yauzl and node:zlib), which it replaces as a drop-in |
| **Claimed result** | Apple M-series, Node 24, median of 5: Electron's darwin-arm64 release zip (112 MB) 441 ms against extract-zip's 817 ms (1.9x); 2000 small text files 199 ms against 372 ms (1.9x); node_modules 37 ms against 68 ms (1.9x); 200 incompressible files 22 ms against 40 ms (1.8x); 8 x 4 MB compressible files 3 ms against 24 ms (9.4x) |
| **Workload** | Extracting zips built with the system zip from synthetic corpora, a node_modules tree and an Electron release archive, to a fresh directory each time |
| **Metric** | wall time per extraction (median of 5 after a warm-up) |
| **Hardware** | Apple M-series Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Node.js 24; zip crate 9 with the zlib-ng inflate backend through napi-rs 3; extract-zip 2.0.1 as the baseline |
| **Measured** | 2026-05-26 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Node.js addon with prebuilt binaries for macOS, Linux (glibc and musl) and Windows on x64 and arm64 |
| **Install** | npm install @electron-internal/extract-zip |
| **Links** | [repository](https://github.com/electron/extract-zip) · [documentation](https://www.npmjs.com/package/@electron-internal/extract-zip) · [benchmark](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md) |

## Verdict

The README's table shows the claimed ~2x on every archive with many entries (1.8x to 1.9x, including Electron's own 112 MB release zip) and 9.4x on a few large compressible files, with the comparison script in the repository.

**Why tier C:** First-party run with the benchmark script committed and Node.js 24 stated, but the machine is given only as 'Apple M-series' and each number is a median of 5.

## Use it when

- You maintain Electron tooling that extracts Electron release archives
- You extract trusted zips with many entries or large compressible files and can live with the fixed options

## Skip it when

- You are not part of the Electron project: the README says use from other packages is not supported and the API may change
- You need extract-zip's onEntry, defaultDirMode or defaultFileMode options, or entries compressed with anything but Deflate or Store
- You extract untrusted archives: the security model is scoped to trusted Electron distribution archives

## How it is fast

Inflation runs in Rust with the zip crate's zlib-ng backend, which the project's Cargo.toml credits with about 2x over the default miniz_oxide, and file writes are spread over min(cpus, 8) workers off the event loop. extract-zip walks entries through yauzl in JavaScript and streams each through node:zlib in turn. For Electron's own zip the README notes the time is bounded by one 182 MB framework binary that can't be split across workers.

## What it costs

- A native addon per platform (about 2 MB gzipped for all prebuilt binaries in one package)
- Only Deflate and Store entries are supported, and most of extract-zip's options are dropped

## Problems with the evidence

- The machine is described only as 'Apple M-series'; there are no Linux or Windows numbers
- The 8 x 4 MB row prints 24 ms against 3 ms but 9.4x, so its ratio was computed from unrounded times
- Package internal to Electron; outside bug reports may be closed

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> **Internal to the Electron project.** This package exists to serve Electron's > own tooling. Use from non-Electron packages is not supported
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> Fast, safe, native zip extraction for Node.js. Drop-in replacement for [`extract-zip`](https://github.com/max-mapper/extract-zip).
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> - **Fast**: ~2x faster on entry-heavy archives, never slower. See [benchmarks](#benchmarks).
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> `yarn bench` (Apple M-series, Node 24, median of 5):
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> | electron-v42.2.0-darwin-arm64 | 112 MB | 817 ms | 441 ms | 1.9x | | 8 x 4 MB compressible | 0.1 MB | 24 ms | 3 ms | 9.4x | | 2000 small text files | 0.4 MB | 372 ms | 199 ms | 1.9x | | 200 incompressible files | 6.2 MB | 40 ms | 22 ms | 1.8x | | `node_modules` | 2.9 MB | 68 ms | 37 ms | 1.9x |
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> and writes are parallelised across `min(cpus, 8)` workers.
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> The Electron number is gated by its single 182 MB framework binary, which can't be split further.
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/README.md)

> # deflate-zlib-ng: SIMD-accelerated inflate, ~2× over the default miniz_oxide.
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/Cargo.toml)

> "extract-zip": "2.0.1",
>
> — [github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb…](https://github.com/electron/extract-zip/blob/888a90ebb61579a1a76c1faf325aeb31ebe199b8/package.json)

</details>
