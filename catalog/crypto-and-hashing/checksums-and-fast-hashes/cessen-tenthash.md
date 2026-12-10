# TentHash (160-bit non-cryptographic fingerprint hash)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · ⚪ finished

> Simple, conservatively designed 160-bit non-cryptographic hash for data fingerprints; 9.0 GB/s vs 1.9 GB/s for SHA2-256, but far slower than xxHash3.

| | |
|---|---|
| **Beats** | SHA2-256 (and Blake2b/Blake3) used as content fingerprints where cryptographic security isn't needed |
| **Claimed result** | Single-threaded data throughput in SMHasher3 on an AMD Ryzen 5 7640U: TentHash 9.0 GB/s vs SHA2-256 1.9 GB/s, Blake2b 1.0 GB/s and Blake3 (SSE4) 2.6 GB/s; non-cryptographic xxHash3 (128-bit) 56.4 GB/s and Murmur3 (x64 128-bit) 9.1 GB/s. The README notes the official Blake3 can reach up to 7 GB/sec. TentHash is 4.7x SHA2-256 and 3.5x the SSE4 Blake3 (derived from page data). |
| **Workload** | Bulk hashing throughput on large inputs (SMHasher3 speed test); small-input performance is excluded |
| **Metric** | throughput (GB/s, single thread) |
| **Hardware** | AMD Ryzen 5 7640U |
| **Toolchain** | SMHasher3 (C/C++ builds of each hash; Blake3 with SSE4 only) |
| **Last commit** | 2025-05-05 |
| **Platforms** | Any Rust target; no_std; portable code with no SIMD intrinsics |
| **Install** | cargo add tenthash |
| **Links** | [repository](https://github.com/cessen/tenthash) · [documentation](https://docs.rs/tenthash) · [benchmark](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md) |

## Verdict

At 9.0 GB/s it is about 4.7x SHA2-256 and 3.5x Blake3 (SSE4 build) in the same SMHasher3 run, which is the comparison it claims. It does not try to beat fast non-cryptographic hashes: xxHash3-128 ran at 56.4 GB/s, and Blake3's official build reaches up to 7 GB/s, which narrows the gap.

**Why tier C:** First-party, measured with the public SMHasher3 tool on a named CPU, but it times SMHasher3's builds of each hash rather than the Rust crate, and no compiler flags are given.

## Use it when

- You fingerprint or content-address data (deduplication, caches, change detection) where collisions must be negligible but nobody is attacking the hash
- You want a hash simple enough to port to other languages with identical output

## Skip it when

- Inputs can be adversarial (signatures, untrusted content addressing): use a cryptographic hash
- You hash small keys for hash maps: TentHash is relatively slow on small inputs
- Throughput is all that matters and 128-bit xxHash3 quality is acceptable

## How it is fast

A small ARX-style state of four 64-bit lanes mixed per 256-bit block with full diffusion every block, so it needs no SIMD and far fewer rounds than a cryptographic hash, which must also resist deliberate attacks.

## What it costs

- Not cryptographically secure
- Slower than speed-focused non-cryptographic hashes, by design

## Problems with the evidence

- Measured on SMHasher3's builds, not this Rust crate (the author says a straightforward C implementation performs essentially identically)
- Blake3 was SSE4-only in SMHasher3; the official build can reach up to 7 GB/sec
- No date given for the measurements
- A third party (zaquestion's questionabletenthash, undated, hardware not stated) benchmarked the tenthash 0.4.0 crate with Criterion code copied from the crate's own benches and got about 7.5 GiB/s on 10 KB to 1 MB messages and 556 MiB/s on 10-byte messages, the same order as the README's 9.0 GB/s, but measured no SHA2, Blake2b or Blake3 baseline.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> Data throughput was measured single-threaded on an AMD Ryzen 5 7640U with [SMHasher3](https://gitlab.com/fwojcik/smhasher3).
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md)

> | Name                  | Output size  | Data throughput[^2] | Blocks per full diffusion[^1] | Documented design rationale | |-----------------------|--------------|---------------------|-------------------------------|-----------------------------| | TentHash              | 160 bits[^3] | 9.0 GB/s            | 1 block                       | Yes                         | | -                     |…
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md)

> | Murmur3 (x64 128-bit) | 128 bits     | 9.1 GB/s            | ~6 blocks                     | No                          |
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md)

> | SHA2-256              | 256 bits     | 1.9 GB/s            | -                             | Yes                         | | Blake2b               | 256 bits     | 1.0 GB/s            | -                             | Yes                         | | Blake3 (SSE4)         | 256 bits     | 2.6 GB/s[^6]        | -                             | Yes                         |
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md)

> [^6]: This is the speed of Blake3 in SMHasher3, which by default only builds it with SSE4.  The official implementation of Blake3 can reach up to 7 GB/sec, depending on build flags.  Those higher speeds are achieved via wider SIMD instructions and hand-written assembly.
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/README.md)

> TentHash is also benchmarked here with its main Rust implementation, but in TentHash's case that doesn't make much difference because a straightforward C implementation has essentially identical performance.
>
> — [github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860…](https://github.com/cessen/tenthash/blob/bdfa45bd86fb3a68d7032c44e121989e860f704b/supplemental/benchmarks/README.md)

> The benchmark code is ripped off from [TentHashs benchmark logic](https://github.com/cessen/tenthash/tree/main/tenthash-rust/benches)
>
> — [raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab010…](https://raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab01084fb6b5631df59092d5e67796728ffe/README.md)

> tent_hash_nathan/1mb_message                         time:   [123.52 µs 124.09 µs 124.68 µs]                         thrpt:  [7.4699 GiB/s 7.5051 GiB/s 7.5396 GiB/s]
>
> — [raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab010…](https://raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab01084fb6b5631df59092d5e67796728ffe/README.md)

> tent_hash_nathan/10b_message                         time:   [17.078 ns 17.141 ns 17.222 ns]                         thrpt:  [553.76 MiB/s 556.37 MiB/s 558.44 MiB/s]
>
> — [raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab010…](https://raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab01084fb6b5631df59092d5e67796728ffe/README.md)

> tenthash = "0.4.0"
>
> — [raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab010…](https://raw.githubusercontent.com/zaquestion/questionabletenthash/2ccfab01084fb6b5631df59092d5e67796728ffe/Cargo.toml)

</details>
