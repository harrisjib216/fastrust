# highway (HighwayHash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Keyed HighwayHash with AVX2, SSE4.1 and NEON: 19.5 GB/s on 64 KiB, 3.1x std's SipHash, but 3.9x slower than SipHash on 1-byte inputs.

| | |
|---|---|
| **Beats** | std's DefaultHasher (SipHash-1-3) for keyed 64-bit hashes; the sha2 crate's SHA-256 and BLAKE3 for 256-bit checksums |
| **Claimed result** | README: > 10 GB/s with SIMD on x86 and aarch64, and at max the 64bit hash computes 33% faster than the 256bit output. 2026 criterion data, 64-bit output: 19.51 GB/s (AVX2) vs 6.27 GB/s for std's DefaultHasher at 64 KiB (3.1x), 22.2 ns vs 46.4 ns at 256 bytes, 11.9 ns vs 15.2 ns at 64 bytes, but 22.5 ns vs 8.1 ns at 16 bytes and 24.4 ns vs 6.3 ns at 1 byte (derived from page data). 256-bit output at 64 KiB: 19.40 GB/s vs 2.38 GB/s for sha2 SHA-256 and 6.02 GB/s for BLAKE3 (8x and 3.2x, derived from page data). |
| **Workload** | One fresh hasher per hash over a zero-filled buffer of 1 B to 64 KiB, 64-bit and 256-bit outputs, single-threaded criterion; the SIMD implementations are forced (AvxHash, SseHash) rather than picked by HighwayHasher. |
| **Metric** | throughput |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native", LTO, codegen-units=1, criterion 0.8; rustc version not stated |
| **Measured** | 2026-07 |
| **Last commit** | 2026-07-23 |
| **Platforms** | x86_64 (SSE4.1, AVX2 with runtime detection), aarch64 NEON, Wasm SIMD128 (opt-in at build time), portable safe fallback; no_std without runtime detection |
| **Install** | cargo add highway |
| **Links** | [repository](https://github.com/nickbabcock/highway-rs) · [documentation](https://docs.rs/highway) · [benchmark](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md) |

## Verdict

The README's figure of over 10 GB/s holds: the 2026 data has the AVX2 path at 19.51 GB/s on 64 KiB, 3.1x std's SipHash DefaultHasher and 8x sha2's SHA-256. But the README itself warns against inputs under about 100 bytes. On those, SipHash was faster: 3.9x faster at 1 byte and 2.8x at 16 bytes, which covers most hash map keys. Unkeyed hashes in the same run (t1ha, ahash, farmhash) were faster still.

**Why tier C:** First-party. The benchmark code, RUSTFLAGS and raw criterion CSV are in the repository, but neither the CPU nor the rustc version is stated.

## Use it when

- Keyed hashing of untrusted inputs of a few hundred bytes or more, where SipHash is the bar and SHA-256 or BLAKE3 would be too slow
- Checksums or content addresses that must be identical on every platform, with 64-, 128- or 256-bit output
- Wasm builds that can enable SIMD128

## Skip it when

- Hash map keys and other inputs under about 64 bytes, where SipHash was faster in the same run
- A cryptographic hash or MAC is required: HighwayHash has had far less cryptanalysis than SipHash, BLAKE3 or SHA-256
- Unkeyed in-memory hashing, where t1ha, ahash and farmhash ran faster on large inputs and far faster on small ones

## How it is fast

HighwayHash keeps a 1024-bit state in four 256-bit lanes and absorbs 32 bytes per round using 32x32-to-64-bit multiplies and byte permutations that map directly onto SSE4.1, AVX2 and NEON vector instructions. Throughput grows with input size. The fixed cost of initialising and finalising that state (more permutation rounds for 256-bit output) dominates short inputs, which is where SipHash's few scalar rounds win.

## What it costs

- unsafe SIMD intrinsics on the SSE4.1, AVX2, NEON and Wasm paths; the portable path has no unsafe code
- Output differs from SipHash, so it is not a drop-in where hashes are persisted
- A key must be kept secret for HashDoS resistance; BuildHasherDefault<HighwayHasher> uses a fixed default key

## Problems with the evidence

- The CPU is not named; the README only notes that newer machines handle AVX payloads better
- The README's charts and table are images; the numbers here are means of the raw samples in assets/highway.csv, which match the table image
- Inputs are zero-filled buffers
- SipHash is timed through DefaultHasher::new() (fixed zero keys), which costs the same as RandomState's hashers but skips RandomState setup
- The forced AvxHash path skips HighwayHasher's dispatch; the dispatcher's cost is in the separate builder benchmarks, which have no published results

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> > 10 GB/s with SIMD (SSE 4.1 AVX 2, NEON) aware instructions on x86 and aarch64 architectures
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> At max, the 64bit hash can be computed 33% faster than the 256bit output
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> `HighwayHash` may not be a good fit if the payloads trend small (< 100 bytes) and speed is up of the utmost importance, as HighwayHash hits its stride at larger payloads.
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> `HighwayHash` (the algorithm) has not undergone extensive cryptanalysis like SipHash (the default hashing algorithm in Rust)
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> (cd compare && cargo clean && RUSTFLAGS="-C target-cpu=native" cargo bench)
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> Keep in mind, benchmarks will vary by machine. Newer machines typically handle AVX payloads better than older.
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> group,function,value,throughput_num,throughput_type,sample_measured_value,unit,iteration_count
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

> let parameters = vec![1, 4, 16, 64, 256, 1024, 4096, 16384, 65536];
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> let mut hasher = DefaultHasher::new();
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> b.iter(|| unsafe { AvxHash::force_new(key) }.hash64(&data))
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> lto = true codegen-units = 1
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/Cargo.toml)

</details>
