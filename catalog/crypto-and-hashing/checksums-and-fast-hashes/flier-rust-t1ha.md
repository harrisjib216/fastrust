# t1ha (Fast Positive Hash, Rust port)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Zlib` · 🟡 stale

> Rust port of the t1ha hash: 106.59 GB/s against 6.27 GB/s for std's SipHash in an independent run, but only with target-cpu=native enabling its AES path.

| | |
|---|---|
| **Beats** | std's DefaultHasher (SipHash-1-3) |
| **Claimed result** | README: in most cases up to 15% faster than xxHash and other portable hash functions, with no figures in text. Independent 2026 highway-rs criterion data with -C target-cpu=native, t1ha0 vs std's DefaultHasher: 106.59 GB/s vs 6.27 GB/s at 64 KiB (17x), 5.3 ns vs 46.4 ns at 256 bytes, 2.8 ns vs 8.1 ns at 16 bytes and 2.6 ns vs 6.3 ns at 1 byte (derived from page data). |
| **Workload** | One-shot 64-bit hash of a zero-filled buffer of 1 B to 64 KiB, single-threaded criterion; t1ha0 is called directly, SipHash through DefaultHasher::new(), write and finish. |
| **Metric** | throughput |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native", LTO, codegen-units=1, t1ha 0.1, criterion 0.8; rustc version not stated |
| **Measured** | 2026-07 |
| **Last commit** | 2024-02-19 |
| **Platforms** | Any target; tuned for 64-bit little-endian; the x86 AES-NI, AVX and AVX2 paths are compiled in only when those target features are enabled at build time |
| **Install** | cargo add t1ha |
| **Links** | [repository](https://github.com/flier/rust-t1ha) · [documentation](https://docs.rs/t1ha) · [benchmark](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md) |

## Verdict

In highway-rs's independent 2026 run, t1ha0 hashed 64 KiB at 106.59 GB/s against 6.27 GB/s for std's DefaultHasher, and 1- to 16-byte inputs 2.4x to 2.9x faster. That run used -C target-cpu=native, which compiles in t1ha's AES-NI/AVX2 path. In a default build the crate's runtime selection falls back to the portable t1ha1, which no published benchmark measures. The README's own claim, up to 15% faster than xxHash and others, comes from the C library and has no numbers in text.

**Why tier B:** highway-rs's author, independent of t1ha, published the benchmark code, RUSTFLAGS and raw criterion CSV; the CPU and rustc version are not stated.

## Use it when

- Fast non-cryptographic hashing of byte buffers in programs built with -C target-cpu=native for a known x86 CPU
- t1ha2 when you need a stable, portable 64-bit or 128-bit hash

## Skip it when

- Hash maps fed untrusted keys: T1haHasher has a fixed zero seed and no HashDoS resistance
- Hashes that are persisted or shared between machines when using t1ha0: it picks a different algorithm depending on CPU features and build flags
- Default builds without target-cpu or AES/AVX2 target features, where you get the unmeasured t1ha1 path; foldhash, ahash or rapidhash are maintained and measured alternatives

## How it is fast

t1ha0 is a dispatcher. Its x86 AES-NI variants mix 128-byte blocks with single AES rounds, which modern cores pipeline. The portable t1ha1 runs 64-bit multiplies and rotations over 32-byte blocks. Both do far less work per byte than SipHash's add-rotate-xor rounds, and neither has a secret key.

## What it costs

- Not cryptographic and unkeyed by default
- unsafe code for unaligned reads and AES intrinsics
- Pulls in lazy_static for runtime dispatch

## Problems with the evidence

- The only text numbers are third-party raw criterion samples in highway-rs's assets/highway.csv; the means here match that repository's table image
- The CPU is not named, and inputs are zero-filled
- t1ha0 is called as one function, while SipHash goes through the Hasher API with new, write and finish, which adds per-hash overhead to the baseline
- The README's benchmark link points to a Reddit thread, not to published results
- No commit since February 2024

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> In most cases up to 15% faster than StadtX hash, xxHash, mum-hash, metro-hash, etc. and all others portable hash-functions (which do not use specific hardware tricks).
>
> — [github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeea…](https://github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeeab2668/README.md)

> `rust-t1ha` provide [a rough performance comparison](https://www.reddit.com/r/rust/comments/ayla9m/rust_implementation_for_t1ha_fast_positive_hash/) to other `Rust` implemenation of non-cryptographic hash functions
>
> — [github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeea…](https://github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeeab2668/README.md)

> #[cfg(not(target_feature = "avx2"))]             pub use self::t1ha0_fallback as t1ha0_ia32aes_avx2;
>
> — [github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeea…](https://github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeeab2668/src/lib.rs)

> pub use super::t1ha1 as t1ha0_fallback;
>
> — [github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeea…](https://github.com/flier/rust-t1ha/blob/21d08feddaa41394fd37abc5960700fdeeab2668/src/lib.rs)

> (cd compare && cargo clean && RUSTFLAGS="-C target-cpu=native" cargo bench)
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

> b.iter(|| t1ha::t1ha0(&data, 1234))
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> let mut hasher = DefaultHasher::new();
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> t1ha = "0.1"
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/Cargo.toml)

> group,function,value,throughput_num,throughput_type,sample_measured_value,unit,iteration_count
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

</details>
