# @ndqp/bun-rusty-opus (Bun/Node binding of the pure-Rust rusty-opus codec, against @discordjs/opus on libopus)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A drop-in @discordjs/opus replacement on the pure-Rust rusty-opus codec: encode about 1.5x faster than libopus, decode about 10% slower, 1.3x overall.

| | |
|---|---|
| **Beats** | @discordjs/opus 0.11.0 (the libopus C binding discord.js voice uses), with bitrates matched at 64 kbps |
| **Claimed result** | Shared 1.5-CPU x86_64 VM, 10 s of 48 kHz stereo, 20 ms frames, 64 kbps: encode ~60 ms against @discordjs/opus's ~89 ms (1.49–1.52x faster), decode ~25 ms against ~22 ms (0.89–0.93x), overall ~84 ms against ~111 ms (1.31–1.35x) |
| **Workload** | Encoding and decoding 10 s of a 48 kHz stereo sine in 500 20 ms frames, bitrate matched at 64 kbps |
| **Metric** | wall time (best of 3 rounds) |
| **Hardware** | Shared 1.5 vCPU x86_64 Linux VM |
| **OS** | Linux |
| **Toolchain** | Portable (non-native) release build with fat LTO; rusty-opus 1.2.1 (vendored fork); @discordjs/opus 0.11.0 |
| **Measured** | 2026-11-13 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Node.js and Bun via a napi-rs addon with portable prebuilt binaries |
| **Install** | npm install @ndqp/bun-rusty-opus |
| **Links** | [repository](https://github.com/nemesisqp/bun-rusty-opus) · [documentation](https://www.npmjs.com/package/@ndqp/bun-rusty-opus) · [benchmark](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md) |

## Verdict

Measured through Node, encode is 1.49-1.52x faster than libopus, as the rusty-opus crate claims, but decode is 0.89-0.93x (slower), so a full encode-plus-decode run is only 1.31-1.35x. The binding's own docs warn: 'Do not quote "1.5x faster" as an overall figure.' The author also labels the package a personal test project, not production ready.

**Why tier C:** The binding's author is independent of rusty-opus's authors and commits the bench script, but runs it on a shared 1.5-CPU VM, best of 3, and calls the numbers indicative.

## Use it when

- You mostly encode Opus (a Discord bot sending voice, a TTS pipeline) and want a no-C-toolchain drop-in for @discordjs/opus

## Skip it when

- You need a production binding: the author says use @discordjs/opus
- Your workload is mostly decoding, where libopus is faster

## How it is fast

Encode speed comes from rusty-opus itself, a from-scratch Rust port of libopus 1.6 with runtime-dispatched SIMD kernels. The binding adds SIMD f32-to-i16 conversion and allocation-free encodeInto/decodeInto paths; the remaining decode gap is the codec, which decodes the test audio in 28.3 ms against libopus's ~22 ms.

## What it costs

- A native addon per platform
- Decode slower than libopus

## Problems with the evidence

- Shared 1.5-CPU VM; the doc calls the numbers indicative
- Default bitrates differ between the two packages; the bench matches them at 64 kbps
- Personal test project, not production ready

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> **Personal project — quick test, not production ready.**
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/README.md)

> Bun/Node bindings to [rusty-opus](https://crates.io/crates/rusty-opus) — a **pure-Rust Opus codec** (RFC 6716/8251, no C, no libopus, no FFI)
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/README.md)

> - **encode ~1.51x faster** than @discordjs/opus (libopus)
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/README.md)

> Measured with `bench/bench.mjs` (10 s of 48 kHz stereo sine, 20 ms frames, 500 frames, best of 3 rounds).
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> Host: the assistant's Linux VM, shared 1.5 CPU, x86_64, portable (non-native) release build. Numbers are indicative, not a general claim
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> | @ndqp/bun-rusty-opus (v0.2.5) | ~60 ms | ~25 ms | ~84 ms | | @discordjs/opus 0.11.0 (libopus) | ~89 ms | ~22 ms | ~111 ms |
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> Across runs: **encode 1.49–1.52x faster, decode 0.89–0.93x (slower), overall 1.31–1.35x**.
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> Do not quote "1.5x faster" as an overall figure.
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> The bench matches bitrates explicitly (both at 64000 bps) because the defaults differ
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> | rusty-opus `OpusDecoder::decode` (pure Rust, no napi) | 28.3 ms | the codec itself; libopus decodes the same audio in ~22 ms |
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> | codec (bitrate matched at 64 kbps) | encode | decode | total |
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> "license": "MIT",
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/package.json)

</details>
