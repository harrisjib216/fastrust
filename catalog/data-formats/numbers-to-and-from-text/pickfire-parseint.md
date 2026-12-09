# parseint (Rust port of the faster-integer-parsing tricks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (SSE intrinsics for the SIMD variants)` · `MIT OR Apache-2.0` · 🔴 abandoned

> Demo of fixed-width integer parsing tricks: 16 digits in 1-6 ns vs 17-23 ns for str::parse, by skipping validation and assuming exactly 16 digits.

| | |
|---|---|
| **Beats** | std's str::parse::<u64> |
| **Claimed result** | Parsing a fixed 16-digit timestamp. i7-2620M, Linux, rustc 1.46.0-nightly: str::parse 23 ns vs trick 6 ns. AMD Ryzen 5 4500U, target-cpu=native (2021-04-04 update): str::parse 17 ns vs trick 3 ns and trick_simd 1 ns; about 3.8x to 17x (ratios derived from page data) |
| **Workload** | Parsing the 16-digit microsecond timestamp "1585201087123789" into a u64 (libtest #[bench]) |
| **Metric** | latency (ns per parse) |
| **Hardware** | Intel Core i7-2620M (2.70 GHz); AMD Ryzen 5 4500U for the 2021 update |
| **OS** | Linux |
| **Toolchain** | rustc 1.46.0-nightly (2020-07-04); cargo 1.52.0-nightly (2021-03-16) with target-cpu=native for the update |
| **Measured** | 2021-04 |
| **Last commit** | 2021-04-04 |
| **Platforms** | x86_64 only as written (the crate imports core::arch::x86_64 unconditionally); SIMD variants need SSSE3 and SSE4.1 |
| **Install** | Not published; copy the function you need from src/lib.rs (or use atoi_simd, which packages the technique) |
| **Links** | [repository](https://github.com/pickfire/parseint) · [documentation](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html) · [benchmark](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html) |

## Verdict

For exactly 16 ASCII digits the byte-twiddling trick took 6 ns against 23 ns for str::parse on an i7-2620M, and with target-cpu=native on a Ryzen 5 4500U the SSE version took 1 ns against 17 ns. The comparison is the narrow case the post itself calls not fair: the tricks assume a fixed length and valid digits, while str::parse validates input of any length. The 1 ns results sit at the resolution of libtest's bench harness, and on the Ryzen even the plain unrolled safe loop reached 3 ns. The repository is a demonstration, not a crate; atoi_simd and atoi_radix10 package the same ideas.

**Why tier A:** Public benchmark code (benches/bench.rs) with CPUs, OS and the exact nightly toolchains stated for both runs.

## Use it when

- You parse a firehose of fixed-width, already-validated numeric fields such as timestamps

## Skip it when

- Input may vary in length, carry a sign or contain non-digits: str::parse validates and these tricks do not
- You want a maintained crate: use atoi_simd or atoi_radix10 instead of copying demo code

## How it is fast

Reads the 16 digits as two u64 words (or one 128-bit SSE register), subtracts '0' from every byte at once, and combines adjacent digits, then pairs, then quads, with masked multiplies (pmaddubsw/pmaddwd in the SIMD version) in log2(16) steps instead of one multiply-add per digit. No length or digit validation is done.

## What it costs

- Garbage output, not an error, on malformed input
- Fixed to 16 digits; other widths need new code

## Problems with the evidence

- The author calls the comparison with str::parse not fair
- 1-3 ns results are at the resolution limit of the libtest bench harness
- Results swing with target-cpu: on the older i7 without it, the SIMD version (8 ns) was slower than the scalar trick (6 ns)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Note that comparing it to str::parse with the other functions is not fair since it is design to validate and handle numbers with different length.
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_str_parse ... bench: 23 ns/iter (+/- 1) = 695 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_trick ... bench: 6 ns/iter (+/- 0) = 2666 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_trick_simd ... bench: 8 ns/iter (+/- 1) = 2000 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> All benchmarks ran on a 2.70 GHz Intel(R) Core(TM) i7-2620M, on Linux, compiled with rustc 1.46.0-nightly (0cd7ff7dd 2020-07-04).
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> New result with target-cpu=native ran on AMD Ryzen 5 4500U, on Linux, compiled with cargo 1.52.0-nightly (90691f2bf 2021-03-16) for 2021-04-04 update.
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_str_parse ... bench: 17 ns/iter (+/- 0) = 941 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_trick ... bench: 3 ns/iter (+/- 0) = 5333 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_trick_simd ... bench: 1 ns/iter (+/- 0) = 16000 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> test bench_unrolled_safe ... bench: 3 ns/iter (+/- 0) = 5333 MB/s
>
> — [rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html](https://rust-malaysia.github.io/code/2020/07/11/faster-integer-parsing.html)

> This repository is the rust port of @KholdStare experimentation in https://kholdstare.github.io/technical/2020/05/26/faster-integer-parsing.html
>
> — [github.com/pickfire/parseint/blob/b75bf5e47a3b2fdc1934bab046e677e03…](https://github.com/pickfire/parseint/blob/b75bf5e47a3b2fdc1934bab046e677e033173e18/README.md)

</details>
