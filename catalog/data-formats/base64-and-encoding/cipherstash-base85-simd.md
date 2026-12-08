# base85-simd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD RFC 1924 base85 codec, a drop-in for the base85 crate, that decodes about 9-10x and encodes 1.6-2.7x faster on buffers of 1 KiB and up.

| | |
|---|---|
| **Beats** | The base85 crate 2.0.0 (RFC 1924 alphabet, scalar), which base85-simd matches byte for byte; the much more downloaded z85 crate uses ZeroMQ's different alphabet and is not compared |
| **Claimed result** | Criterion medians against base85 2.0.0. Apple M-series, NEON: decode 2.28 ms vs 217.6 µs at 1 MiB (10.49×) and 32.4 ns vs 14.8 ns at 16 B (2.18×); encode 356 µs vs 222 µs at 1 MiB (1.61×) and 17.4 ns vs 16.3 ns at 16 B (1.07×). AMD EPYC 7763, AVX2: decode 4.14 ms vs 431.6 µs at 1 MiB (9.59×) and 70.2 ns vs 61.2 ns at 16 B (1.15×); encode 1.31 ms vs 482.9 µs at 1 MiB (2.71×), but 41.0 ns vs 57.8 ns at 16 B (0.71×, slower). |
| **Workload** | Criterion, one thread: encode and decode of a counting byte pattern (byte i = i mod 256) at 16 B, 64 B, 256 B, 1 KiB, 16 KiB, 256 KiB and 1 MiB, each call returning a newly allocated String or Vec<u8>. |
| **Metric** | time (criterion median) |
| **Hardware** | Apple M-series (model not stated) for aarch64; AMD EPYC 7763 (Zen 3) GitHub Actions hosted runner for x86_64 |
| **OS** | x86_64 run on a GitHub Actions hosted Ubuntu runner; aarch64 OS not stated |
| **Toolchain** | Rust stable, version not stated (the bench workflow installs the current stable); cargo bench with the default bench profile; criterion 0.6 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-02 |
| **Platforms** | NEON on all aarch64; AVX2 on x86_64 chosen at runtime with scalar fallback; scalar elsewhere; MSRV 1.85 |
| **Install** | cargo add base85-simd |
| **Links** | [repository](https://github.com/cipherstash/base85-simd) · [documentation](https://docs.rs/base85-simd) · [benchmark](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md) |

## Verdict

The README's criterion tables put decoding at 10.1x to 10.9x the base85 crate from 256 bytes up on Apple M-series (NEON) and 9.0x to 9.9x from 1 KiB up on an AMD EPYC 7763 (AVX2, 6.4x at 256 bytes), and large-buffer encoding at 1.6x (NEON) and 2.7x (AVX2). The claim holds for buffers of 64 bytes and more; at 16 bytes the AVX2 build falls back to scalar code and encodes slower than base85 (57.8 ns against 41.0 ns). The baseline is a small scalar crate, not a tuned codec.

**Why tier C:** First-party criterion benchmarks with the code in the repository and the CPUs named (an unspecified Apple M-series chip, and an EPYC 7763 GitHub Actions runner), but no rustc version and one run each, published with the crate's first release.

## Use it when

- You already use the base85 crate and encode or decode buffers of hundreds of bytes or more, especially decoding
- You want decode errors with byte positions and overflow rejected instead of wrapped

## Skip it when

- You need ZeroMQ Z85 (the z85 crate) or Ascii85/btoa: the alphabet here is RFC 1924's
- Inputs are a few dozen bytes on x86_64, where the gain is small or negative
- Code pattern-matches on base85::Error: the error type differs

## How it is fast

Works on four (NEON) or eight (AVX2) 4-byte blocks at once. Encoding replaces the serial divide-by-85 chain with lane-wise multiply-by-magic-constant divisions by 85 and 85 squared, then maps digits to characters with byte shuffles; decoding maps ASCII to digit values with table lookups (one 64-entry vqtbl4q_u8 on NEON, several 16-entry PSHUFBs on x86) instead of a per-character match, checking range and u32 overflow lane-wise.

## What it costs

- Uses unsafe SIMD intrinsics
- Only whole-buffer encode and decode into new allocations; no streaming or into-buffer API
- Decoding rejects 5-character blocks above u32::MAX, which the base85 crate silently wraps in release builds

## Problems with the evidence

- First-party numbers from the release week, one run per platform; the README itself puts GitHub runner noise at 5-15%
- The Apple chip is not named and no rustc version is given
- The baseline is the base85 crate's scalar code, whose decode the README describes as a branchy per-character match; no other base85 or Z85 implementation is measured
- Times include allocating the output String or Vec

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Output is byte-for-byte compatible with the [`base85`](https://crates.io/crates/base85) crate.
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> `cargo bench --bench encode`, criterion, release profile, single-threaded. Times are the criterion-reported median; throughput computed from it.
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 16 B  | 17.4 ns  | 16.3 ns              | 1.07×   | ~940 MiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 1 MiB | 356 µs   | 222 µs               | 1.61×   | 4.40 GiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 16 B  | 32.4 ns  | 14.8 ns              | 2.18×   | ~1.0 GiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 1 MiB | 2.28 ms  | 217.6 µs             | 10.49×  | 4.49 GiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> ### x86_64 (AMD EPYC 7763, Zen 3)
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> Numbers from a GitHub Actions hosted Ubuntu runner — shared/virtualised hardware so noise is higher than aarch64 (~5–15% variance), but the relative speedups are stable.
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 16 B  | 41.0 ns  | 57.8 ns              | 0.71×   | (scalar fallback; chunk doesn't fit) |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 1 MiB | 1.31 ms  | 482.9 µs             | 2.71×   | 2.07 GiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 16 B  | 70.2 ns  | 61.2 ns              | 1.15×   | (scalar fallback) |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> | 1 MiB | 4.14 ms  | 431.6 µs             | 9.59×   | 2.32 GiB/s |
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> driven by SIMD-accelerated ASCII → digit table lookup replacing the reference's per-character branchy match.
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> the `base85` crate **silently wraps the value in release builds** and **panics in debug builds**.
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/README.md)

> (0..len).map(|i| i as u8).collect()
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/benches/encode.rs)

> base85 = "2.0.0"
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/Cargo.toml)

> uses: dtolnay/rust-toolchain@stable
>
> — [github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e…](https://github.com/cipherstash/base85-simd/blob/83e663f2172e1850f069972ce1e60d10f27919c5/.github/workflows/bench.yml)

</details>
