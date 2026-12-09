# @yortyrh/tagpilot-lib (audio tag and cover-art reader/writer for Node.js on the lofty crate via napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Audio tag reading and writing for Node.js on Rust's lofty crate; claims 12.3x over music-metadata, with no environment stated and latency figures that do not match its throughput.

| | |
|---|---|
| **Beats** | music-metadata 11.8 (the standard pure-JavaScript audio metadata parser), parseFile with default options |
| **Claimed result** | Reading tags from 130 MP3/FLAC/OGG/OPUS/AIFF files: 383 ops/s vs music-metadata 31 ops/s (12.3x); README latency 28ms vs 338ms, which does not match the throughput |
| **Workload** | Reading metadata from a set of 130 audio files (MP3, FLAC, OGG, OPUS, AIFF), one pass per operation |
| **Metric** | tinybench throughput (ops/s) and mean latency |
| **Toolchain** | napi-rs addon on lofty 0.22.4; music-metadata ^11.8.3; tinybench; Node.js version not stated |
| **Last commit** | 2026-11-12 |
| **Platforms** | Prebuilt napi-rs binaries for Windows, macOS, Linux (glibc and musl, x64/arm64/armv7), Android and FreeBSD, plus a WASI build |
| **Install** | npm install @yortyrh/tagpilot-lib |
| **Links** | [repository](https://github.com/yortyrh/tagpilot-lib) · [documentation](https://www.npmjs.com/package/@yortyrh/tagpilot-lib) · [benchmark](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/README.md) |

## Verdict

The README's 12.3x (383 vs 31 ops/s) comes from a committed tinybench script, but its own latency figures do not match: 383 and 31 ops/s are about 2.6 and 32 ms per run, not the stated 28 and 338 ms (derived from page data). The README also gives no hardware or Node version, and each ops/s figure covers one pass over 130 files. The two calls also return different things: music-metadata's parseFile builds its full format and native-tag model, while readTags returns a fixed tag set. A sizeable gain is plausible; the exact figure is not established.

**Why tier D:** First-party summary with a chart image; benchmark script committed but the audio corpus is read from a benchmark-files directory outside the repo, and no hardware, Node version or raw output is published.

## Use it when

- You scan large music libraries from Node and only need common tags and cover art
- You also need to write tags, which music-metadata does not do

## Skip it when

- You need music-metadata's detailed format information or browser streaming support

## How it is fast

Tags are parsed natively by lofty, so the JavaScript side receives finished objects instead of running a byte-level parser in JS. It also reads a fixed tag set rather than building music-metadata's full format and native-tag model.

## What it costs

- A native addon per platform

## Problems with the evidence

- Latency and throughput figures in the README disagree by about 10x
- No hardware or Node version
- The calls return different amounts of information

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - **12.3x faster** than music-metadata for reading audio metadata - **383 ops/s** vs 31 ops/s throughput - **28ms** vs 338ms average latency - Tested on 130 audio files across multiple formats (MP3, FLAC, OGG, OPUS, AIFF)
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/README.md)

> const BENCHMARK_FILES_DIR = path.join(process.cwd(), '..', 'benchmark-files')
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/benchmark/bench.ts)

> bench.add('music-metadata: parseFile', async () => {     for (const filePath of testFiles) {
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/benchmark/bench.ts)

> "music-metadata": "^11.8.3"
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/benchmark/package.json)

> lofty       = "0.22.4"
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/Cargo.toml)

> "license": "MIT"
>
> — [github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468…](https://github.com/yortyrh/tagpilot-lib/blob/dab2a19094fe73ed7382bf09c8d468b3b6160f6c/package.json)

</details>
