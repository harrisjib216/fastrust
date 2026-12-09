# array-bytes (Hexify / Dehexify)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/GPL-3.0` · 🟢 active

> Hex and byte-array helpers from the Substrate ecosystem; hex encoding 7.8x and decoding 4.8x faster than the hex crate, but well behind const-hex at encoding.

| | |
|---|---|
| **Beats** | hex 0.4 (hex::encode and hex::decode) |
| **Claimed result** | Encoding the same input: array_bytes::Hexify::hexify 10.997 µs vs hex::encode 85.524 µs, rustc_hex::to_hex 47.009 µs, faster_hex::hex_string 11.498 µs and const_hex::encode 946.55 ns. Decoding: array_bytes::Dehexify::dehexify 19.156 µs vs hex::decode 91.481 µs, hex::decode_to_slice 32.553 µs, faster_hex::hex_decode 28.545 µs, faster_hex::hex_decode_unchecked 11.799 µs and const_hex::decode 14.276 µs. That is 7.8x faster than hex at encoding and 4.8x at decoding, but 11.6x slower than const-hex at encoding (derived from page data). |
| **Workload** | Hex-encoding the 35,141-byte GPL-3.0 license text bundled in the repository (LICENSE-GPL3) to a String, and decoding that hex string back to a Vec<u8>, once per iteration |
| **Metric** | time per call (Criterion median) |
| **Hardware** | Apple M4 Max, 64 GB |
| **OS** | macOS 15.2 (24C101) |
| **Toolchain** | cargo bench (Criterion); rustc version not stated |
| **Measured** | 2025-01-03 |
| **Last commit** | 2025-12-08 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add array-bytes |
| **Links** | [repository](https://github.com/hack-ink/array-bytes) · [documentation](https://docs.rs/array-bytes) · [benchmark](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/README.md) |

## Verdict

Against the default hex crate the README's Criterion run holds up: hexify was 7.8x faster than hex::encode and dehexify 4.8x faster than hex::decode. But the same table shows const-hex encoding 11.6x faster than array-bytes and decoding 1.3x faster, and faster-hex ahead on decoding, so it is not the fast choice its own benchmark points to.

**Why tier C:** First-party; the Criterion benchmark is public and the machine, OS build and date are stated, but the rustc version and build flags are not.

## Use it when

- You already use array-bytes for its fixed-size array and prefixed-hex conversions (common in Substrate/Polkadot code) and want to know it is not slow
- You are replacing hex 0.4 and only need a moderate speedup without SIMD dependencies

## Skip it when

- Hex throughput matters: const-hex encoded the same input 11.6x faster in this very benchmark, and faster-hex's unchecked decoder was faster at decoding
- You need a permissive single license: the crate is Apache-2.0/GPL-3.0

## How it is fast

Encoding is a plain 16-entry lookup per nibble written through a raw pointer into a pre-sized SmallVec, and decoding uses a 256-entry lookup table; hex 0.4 builds its output through a generic char iterator.

## What it costs

- Uses unsafe set_len and pointer writes in the encoder
- Slower than SIMD hex crates on large inputs

## Problems with the evidence

- One input size (about 35 KB), one Apple M4 Max machine, no rustc version
- The README's numbers date from January 2025; hex, const-hex and faster-hex have released since
- faster_hex::hex_decode_unchecked skips input validation, so its decode figure is not like-for-like with dehexify

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> The following benchmarks were run on a `Apple M4 Max 64GB - macOS 15.2 (24C101)`.
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/README.md)

> Fri, Jan 3rd, 2025
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/README.md)

> array_bytes::Hexify::hexify      time: [10.978 µs 10.997 µs 11.021 µs] const_hex::encode                time: [941.68 ns 946.55 ns 951.44 ns] faster_hex::hex_string           time: [11.478 µs 11.498 µs 11.519 µs] faster_hex::hex_encode_fallback  time: [11.546 µs 11.563 µs 11.580 µs] hex::encode                      time: [85.347 µs 85.524 µs 85.751 µs] rustc_hex::to_hex                time: [46.26…
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/README.md)

> array_bytes::Dehexify::dehexify  time: [19.143 µs 19.156 µs 19.173 µs] array_bytes::dehexify_slice_mut  time: [20.245 µs 20.274 µs 20.307 µs] const_hex::decode                time: [13.861 µs 14.276 µs 14.975 µs] faster_hex::hex_decode           time: [28.499 µs 28.545 µs 28.593 µs] faster_hex::hex_decode_unchecked time: [11.775 µs 11.799 µs 11.828 µs] faster_hex::hex_decode_fallback  time: [11.81…
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/README.md)

> const DATA: &[u8] = include_bytes!("../LICENSE-GPL3");
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/benches/bench.rs)

> hex_crate  = { package = "hex", version = "0.4" }
>
> — [github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d…](https://github.com/hack-ink/array-bytes/blob/3878777645924f798c8ec02f9ad64d32a5feee73/Cargo.toml)

</details>
