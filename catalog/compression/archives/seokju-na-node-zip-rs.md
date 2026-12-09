# node-zip-rs (zip reading and writing for Node.js on the Rust zip crate via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Archives (zip, tar)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> A napi-rs zip reader that reads a whole archive about 1.9x faster than yauzl in its one benchmark.

| | |
|---|---|
| **Beats** | yauzl (through yauzl-promise 4), the standard streaming zip reader for Node.js, which inflates with Node's built-in zlib |
| **Claimed result** | Reading all entries of nextjs.zip: mean 5.8551 ms vs yauzl 11.1716 ms (1.91x faster; 170.79 vs 89.5126 hz) |
| **Workload** | Opening a Next.js zip fixture and reading every file entry into a Buffer |
| **Metric** | vitest bench mean time per iteration |
| **Hardware** | MacBook Pro 16 (M1 Max, 2021) |
| **OS** | macOS |
| **Toolchain** | Rust 1.91.0 (rust-toolchain.toml); zip crate 8.1.0; vitest 2.1.8; Node version not stated |
| **Last commit** | 2026-03-06 |
| **Platforms** | Prebuilt napi-rs binaries for common desktop and server platforms |
| **Install** | npm install node-zip-rs |
| **Links** | [repository](https://github.com/seokju-na/node-zip-rs) · [documentation](https://www.npmjs.com/package/node-zip-rs) · [benchmark](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/README.md) |

## Verdict

A modest, plainly reported result. Reading every entry of one fixture archive (nextjs.zip) into buffers takes 5.86 ms mean against yauzl's 11.17 ms, 1.91x in vitest bench, on an M1 Max. Both sides inflate with native code (zlib in Node, Rust's deflate backend in the zip crate), so the gain comes from fewer JS stream and promise hops per entry, not from decompression speed.

**Why tier C:** First-party vitest bench output with hardware and the bench file committed; one fixture, no Node version.

## Use it when

- You extract many small entries from zips in Node and want fewer stream objects

## Skip it when

- You need streaming reads of huge entries without buffering them whole

## How it is fast

The central directory and each entry are read and inflated in Rust, and each file comes back as one Buffer. yauzl builds a readable stream and promise chain per entry.

## What it costs

- A native addon per platform

## Problems with the evidence

- One fixture, one machine
- No Node version

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

>    · yauzl        89.5126  9.9123  13.7344  11.1716  11.5436  13.7344  13.7344  13.7344  ±2.52%       45    · node-zip-rs   170.79  5.4248  13.6432   5.8551   5.7539  13.6432  13.6432  13.6432  ±4.23%       86   fastest
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/README.md)

> 1.91x faster than yauzl
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/README.md)

> Tested with MacBook Pro 16 (M1 Max, 2021).
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/README.md)

> const filepath = path.join(dirname, '..', 'tests', 'fixtures', 'nextjs.zip');
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/benchmarks/archive.bench.ts)

> zip = "=8.1.0"
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/Cargo.toml)

> "license": "MIT"
>
> — [github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141…](https://github.com/seokju-na/node-zip-rs/blob/8bcd2ba25c1546144c5dfd5ffa141cb1ac4be9cb/package.json)

</details>
