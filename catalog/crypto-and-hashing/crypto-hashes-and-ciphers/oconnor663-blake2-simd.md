# blake2b_simd and blake2s_simd (SIMD BLAKE2)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Cryptographic hashes and ciphers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SIMD BLAKE2b/BLAKE2s: 2.81 cycles/byte against 5.11 for OpenSSL SHA-512 on a CPU without SHA-NI, but slower than the sha2 crate in an independent 2026 run.

| | |
|---|---|
| **Beats** | The RustCrypto sha2 crate (SHA-256, with SHA-NI when the CPU has it) and the RustCrypto blake2 crate (portable code only); the README itself compares against libsodium BLAKE2b and OpenSSL SHA-1 and SHA-512 |
| **Claimed result** | 1 MB inputs on an i5-8250U: BLAKE2b 2.81 cpb vs 3.07 cpb for libsodium BLAKE2b and 5.11 cpb for OpenSSL SHA-512, BLAKE2bp 1.44 cpb, BLAKE2sp 1.32 cpb, BLAKE3 0.95 cpb (lower is better). 16 KiB on Cascade Lake: BLAKE2b 1312 MiB/s vs 484 MiB/s for OpenSSL SHA-256 and 720 MiB/s for SHA-512 (2.7x and 1.8x, derived from page data). Older README: AVX2 BLAKE2b 1.008 GB/s vs 0.812 GB/s for the crate's portable code. Independent 2026 highway-rs run: 1.49 GB/s vs 2.38 GB/s for sha2 0.11 SHA-256 at 64 KiB, and 193 ns vs 59 ns per 64-byte hash (derived from page data). |
| **Workload** | Hashing 1 MB inputs in memory, averaged over 100 worker processes and 512 buffer offsets (bench_multiprocess); 16 KiB single-threaded inputs for the BLAKE3 paper chart; keyed 32-byte BLAKE2b over zero-filled buffers of 1 B to 64 KiB in highway-rs's criterion run. |
| **Metric** | throughput |
| **Hardware** | Intel Core i5-8250U (Kaby Lake Refresh) for the README; AWS c5.metal, Cascade Lake-SP 8275CL for the 16 KiB chart; not stated for the highway-rs run |
| **OS** | Arch Linux for the chart and the older README; not stated for the current README table |
| **Toolchain** | rustc 1.40.0, cargo run --release, clang 9.0.1, libsodium 1.0.18, OpenSSL 1.1.1d; chart BLAKE2 rows with RUSTFLAGS="-C target-cpu=native"; highway-rs run with -C target-cpu=native, LTO and codegen-units=1 |
| **Measured** | 2020-01 |
| **Last commit** | 2026-08-20 |
| **Platforms** | x86/x86_64 with SSE4.1 and AVX2 paths chosen at runtime; portable safe code elsewhere (no NEON path); no_std without runtime detection |
| **Install** | cargo add blake2b_simd (or blake2s_simd) |
| **Links** | [repository](https://github.com/oconnor663/blake2_simd) · [documentation](https://docs.rs/blake2b_simd) · [benchmark](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md) |

## Verdict

On the author's Kaby Lake laptop BLAKE2b ran at 2.81 cycles per byte against 5.11 for OpenSSL SHA-512, and on a Cascade Lake server it hashed 16 KiB 2.7x faster than OpenSSL SHA-256. Neither CPU has SHA extensions. In highway-rs's independent 2026 run, the sha2 crate's SHA-256 was 1.6x faster than blake2b_simd at 64 KiB and 3.3x faster at 64 bytes. Against portable BLAKE2b code, the SIMD single-stream gain was about 1.24x. The large wins come from the parallel BLAKE2bp and BLAKE2sp variants, and BLAKE3 beats those.

**Why tier A:** The bench_multiprocess benchmark code is in the repository, and the README states the CPU (i5-8250U), rustc 1.40.0 and library versions. The contradicting sha2 numbers are third-party raw criterion data on an unnamed CPU.

## Use it when

- A format or protocol already specifies BLAKE2b, BLAKE2s, BLAKE2bp or BLAKE2sp (Argon2 internals, libsodium generichash, Zcash, WireGuard-style BLAKE2s)
- Hashing many independent inputs at once with the many module, or large files with BLAKE2bp or BLAKE2sp
- x86 CPUs without SHA extensions, where BLAKE2b beat OpenSSL's SHA-256 and SHA-512

## Skip it when

- You are free to pick the algorithm: BLAKE3 was faster than BLAKE2bp in the author's own table
- CPUs with SHA extensions, where the sha2 crate's SHA-256 beat blake2b_simd at every size in highway-rs's run
- aarch64 or other non-x86 targets, where the crate falls back to portable code

## How it is fast

The AVX2 and SSE4.1 code is a port of Samuel Neves' blake2-avx2: each row of the 4x4 BLAKE2 state sits in one vector register, so the G function runs on four columns, then four diagonals, at once. That gives single-stream BLAKE2b only about a quarter more speed than portable code. The larger gains come from BLAKE2bp, BLAKE2sp and the many module, which transpose four or eight independent states across vector lanes so every lane does useful work.

## What it costs

- unsafe SIMD intrinsics behind runtime feature detection
- A different digest from SHA-256, so it is not a drop-in where hashes are stored or exchanged
- Own API, not the RustCrypto digest traits

## Problems with the evidence

- The README table is from January 2020 (rustc 1.40.0), and its baselines are C libraries, not the RustCrypto crates
- Both first-party CPUs lack SHA extensions, which favours BLAKE2 over SHA-256
- The highway-rs machine is not named. Its sha2 rate of 2.38 GB/s points to SHA extensions, but that is an inference, not something the run states
- highway-rs times keyed BLAKE2b through Params::new().to_state(), which adds a little setup per hash; it matters only for short inputs
- No published comparison against the RustCrypto blake2 crate; the portable-path number is the crate's own portable code from a 2019 README

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> - Intel Core i5-8250U (Kaby Lake Refresh)
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> - rustc 1.40.0
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> Here are the results from my laptop for `cargo run --release` (lower is better):
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ BLAKE3                  │ 0.95 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ blake2s_simd BLAKE2sp   │ 1.32 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ blake2b_simd BLAKE2bp   │ 1.44 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ blake2b_simd BLAKE2b    │ 2.81 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ libsodium BLAKE2b       │ 3.07 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> │ OpenSSL SHA-512         │ 5.11 cpb │
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/README.md)

> const BENCH_LEN: usize = 1_000_000;
>
> — [github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a83…](https://github.com/oconnor663/blake2_simd/blob/47714dc3c424e82213d7f2eb4a833e3843017be5/benches/bench_multiprocess/src/main.rs)

> │ blake2b_simd BLAKE2b    │ 1.008 GB/s │
>
> — [github.com/oconnor663/blake2_simd/blob/92be4ac624303e40b8346c180d63…](https://github.com/oconnor663/blake2_simd/blob/92be4ac624303e40b8346c180d63e09e0298226e/README.md)

> │ blake2b_simd portable   │ 0.812 GB/s │
>
> — [github.com/oconnor663/blake2_simd/blob/92be4ac624303e40b8346c180d63…](https://github.com/oconnor663/blake2_simd/blob/92be4ac624303e40b8346c180d63e09e0298226e/README.md)

> ("BLAKE2b", 1312),
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> ("SHA-512", 720),
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> ("SHA-256", 484),
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> plot.set_title("Performance on AWS c5.metal, 16 KiB input, 1 thread")
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> SHA-1, SHA-2, and SHA-3 are all provided by OpenSSL. BLAKE2b and BLAKE2s are
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> provided by the `blake2b_simd` and `blake2s_simd` crates.
>
> — [github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2…](https://github.com/BLAKE3-team/BLAKE3-specs/blob/ac784c9f22a48327782f042ec2f4d8126b3b1744/benchmarks/bar_chart.py)

> sha2 = "0.11"
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/Cargo.toml)

> b.iter(|| Sha256::digest(&data))
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/compare/benches/bench_hashes.rs)

> group,function,value,throughput_num,throughput_type,sample_measured_value,unit,iteration_count
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/assets/highway.csv)

> (cd compare && cargo clean && RUSTFLAGS="-C target-cpu=native" cargo bench)
>
> — [github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b3…](https://github.com/nickbabcock/highway-rs/blob/72c05958f75afdf99be6425531b38139d4fb4d5d/README.md)

</details>
