# itoap (SSE2 integer-to-string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> SSE2 integer formatter that writes straight into a Vec, String or raw pointer; chart-only claims of beating itoa and std, from an unmaintained crate.

| | |
|---|---|
| **Beats** | std's Display for integers via write!, and the itoa crate |
| **Claimed result** | No numbers in text. The README chart (Intel i5-8265U, rustc 1.70.0-nightly, 2023-02-28) shows every itoap function ahead of itoa::write and std::write! for each integer tested. |
| **Workload** | Formatting single integer values (0, i16::MIN, u32::MAX as u64, u64::MAX, 0 and u128::MAX) into a buffer; ns per call, per README chart. |
| **Metric** | latency |
| **Hardware** | Intel Core i5-8265U @ 1.60GHz (Skylake), glibc 2.35 |
| **OS** | Linux (glibc 2.35) |
| **Toolchain** | rustc 1.70.0-nightly (07e0e2ec2 2023-02-28) |
| **Measured** | 2023-03-05 |
| **Last commit** | 2024-03-13 |
| **Platforms** | portable; SSE2 path on x86/x86_64, scalar fallback elsewhere; no_std without the std feature |
| **Install** | cargo add itoap |
| **Links** | [repository](https://github.com/Kogia-sima/itoap) · [documentation](https://docs.rs/itoap) · [benchmark](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md) |

## Verdict

The README says itoap is generally faster than itoa and therefore than std's write!, but the only results are a chart image from a 2023 nightly on an i5-8265U laptop, so the size of the lead cannot be quoted. The crate's last release was in February 2021, and since Rust 1.98 std offers integer format_into into a stack NumBuffer, which skips the Formatter overhead that itoa and itoap avoid; nobody has compared the two.

**Why tier D:** First-party results published only as a chart image, though with CPU, libc and rustc stated.

## Use it when

- Appending many integers to a Vec<u8> or String in a hot loop on x86_64, after measuring against itoa and std's format_into

## Skip it when

- Rust 1.98 or later: try core::fmt::NumBuffer with {integer}::format_into first
- You want a maintained crate: itoa covers the same ground and is actively maintained
- You would need write_to_ptr: it is an unsafe fn that trusts you to size the buffer

## How it is fast

Uses the SSE2 algorithm from Milo Yip's itoa-benchmark, which converts eight digits at once in vector registers and emits them from the most significant digit, so it can write directly at the end of a Vec or String without a temporary buffer and copy.

## What it costs

- Unmaintained since 2021
- The fastest entry point, write_to_ptr, is unsafe

## Problems with the evidence

- Chart-only results; no text numbers to quote
- Measured in 2023 on a laptop CPU with a nightly compiler, against the itoa of that time
- The README itself warns that itoa's speed depends heavily on the CPU and libc
- std's format_into (stable since 1.98) was not measured
- Independent: the README of itoaaa 0.1.1 (March 2026, a competing integer formatter) charted u64 printing with itoa, itoap and itoaaa on an AMD EPYC 9754 with rustc 1.93.0 and found the three similar overall, with itoap showing spikes at 9 and 17 digits rather than a consistent lead over itoa; again chart-only, with no numbers in text and std not measured.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> both the [itoa](https://github.com/dtolnay/itoa) crate and the `itoap` crate shows nearly identical performance for certain types, although `itoap` is generally faster.
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> Consequently, `itoap` outperforms `itoa` due to the efficiency.
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> |CPU model name|Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz|
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> |rustc|rustc 1.70.0-nightly (07e0e2ec2 2023-02-28)|
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> |Standard libc implementation|glibc 2.35.0|
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> performance of `itoa` crate highly depends on the CPU architecture and libc implementation.
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/README.md)

> pub unsafe fn write_to_ptr<V: Integer>(buf: *mut u8, value: V) -> usize {
>
> — [github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d8…](https://github.com/Kogia-sima/itoap/blob/c9f9ed4f70f0aaf9e6f95429cc23ed02d813c846/src/lib.rs)

> #[stable(feature = "int_format_into", since = "1.98.0")]
>
> — [github.com/rust-lang/rust/blob/1.99.0/library/core/src/fmt/num.rs](https://github.com/rust-lang/rust/blob/1.99.0/library/core/src/fmt/num.rs)

> This presents the benchmark results for printing u64 values using three crates: `itoa`, `itoap`, and `itoaaa`.
>
> — [docs.rs/crate/itoaaa/0.1.1/source/README.md](https://docs.rs/crate/itoaaa/0.1.1/source/README.md)

> Overall, the three crates have similar performance.
>
> — [docs.rs/crate/itoaaa/0.1.1/source/README.md](https://docs.rs/crate/itoaaa/0.1.1/source/README.md)

> In contrast, `itoap` exhibits performance spikes at 9 and 17 digits due to its underlying implementation algorithm.
>
> — [docs.rs/crate/itoaaa/0.1.1/source/README.md](https://docs.rs/crate/itoaaa/0.1.1/source/README.md)

> - CPU: AMD EPYC 9754 128-Core Processor
>
> — [docs.rs/crate/itoaaa/0.1.1/source/README.md](https://docs.rs/crate/itoaaa/0.1.1/source/README.md)

> - rustc: 1.93.0 (254b59607 2026-01-19)
>
> — [docs.rs/crate/itoaaa/0.1.1/source/README.md](https://docs.rs/crate/itoaaa/0.1.1/source/README.md)

</details>
