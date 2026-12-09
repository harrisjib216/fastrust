# 16-byte alignment for u128/i128 on x86 (Rust 1.77/1.78)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build settings for faster binaries](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · ⚪ finished

> Rust 1.77/1.78 made u128/i128 16-byte aligned on x86 to match C; in a cache-line-straddling microbenchmark that made u128 reads 10-12% faster.

| | |
|---|---|
| **Beats** | rustc 1.76 and earlier on x86-32/x86-64, where u128 and i128 were 8-byte aligned (unlike C's 16-byte __int128) |
| **Claimed result** | u128 field reads over 8192 repr(C) structs, stock (8-byte) vs enforced 16-byte alignment: ordered access 280.4 µs vs 250.5 µs (+12%); reversed 279.8 µs vs 249.9 µs (+12%); randomized 241.5 µs vs 219.4 µs (+10%). Struct size 136 vs 144 bytes. Repositories bumping their toolchain to 1.78.0: gains up to 21%, not solely from the alignment change |
| **Workload** | Two arrays of 8192 structs whose u128 field sits after a 120-byte u8 offset, so with 8-byte alignment it spans two cache lines; criterion sums the field over the array with caches flushed before each batch, in ordered, reversed and random order. |
| **Metric** | time |
| **Hardware** | CodSpeed's virtualized CI runner (measures CPU instructions and converts them to time) |
| **OS** | Linux (CodSpeed runner) |
| **Toolchain** | Rust 1.76.0 (rust-toolchain.toml) with a manually aligned wrapper, then Rust 1.78.0; criterion through codspeed-criterion-compat 2.6 |
| **Measured** | 2024-05-08 |
| **Last commit** | 2024-05-09 |
| **Platforms** | x86-32 and x86-64 only; other architectures did not change |
| **Install** | Built into rustc since 1.77 (completed with LLVM 18 in 1.78); nothing to configure |
| **Links** | [repository](https://github.com/art049/rust-align-128) · [documentation](https://blog.rust-lang.org/2024/03/30/i128-layout-update/) · [benchmark](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix) |

## Verdict

In CodSpeed's microbenchmark, reading a u128 field placed to straddle a cache line got 10-12% faster once it was 16-byte aligned (280.4 to 250.5 µs ordered, 241.5 to 219.4 µs random), and moving that struct from Rust 1.76 to 1.78 gave the same improvement for free. The struct was built to straddle cache lines, it grew from 136 to 144 bytes, and the larger ecosystem gains CodSpeed saw on upgrading (up to 21%) are, in its own words, not solely due to the alignment fix.

**Why tier B:** Independent of the Rust project, with public benchmark code pinned to Rust 1.76.0; timings come from CodSpeed's instrumented runner (instruction counts turned into time), not a stated physical CPU.

## Use it when

- Code with many u128/i128 values in structs or arrays (hashes, IDs, fixed-point and big-number math) on x86: upgrading the toolchain past 1.78 is enough
- Before 1.77, wrapping a u128 in #[repr(align(16))] gets the same layout

## Skip it when

- Memory-bound code where the extra padding costs more than the split reads: the benchmark struct grew from 136 to 144 bytes
- Non-x86 targets, which were unaffected

## How it is fast

With 8-byte alignment a 16-byte integer can start 8 bytes before a 64-byte cache-line boundary and occupy two lines, so every read touches twice the memory. 16-byte alignment guarantees the value sits in one line, at the cost of padding in structs that hold it. The change was made for ABI compatibility with C; the speed is a side effect.

## What it costs

- Larger structs and arrays from extra padding
- Layout changed between toolchains, which mattered for code that assumed the old alignment or passed i128 over FFI

## Problems with the evidence

- A constructed microbenchmark where every value straddles a cache line; real layouts see the effect only on the fraction of values that did
- Instruction-count-based timings from CodSpeed's runner, not wall-clock on named hardware
- The ecosystem gains on the 1.78 upgrade mix this change with LLVM 18's optimizations

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> we allocate two arrays of 8192 elements
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> ordered access Changing from stock to enforced alignment CodSpeed Performance Gauge +12% 280.4 µs 250.5 µs
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> reversed access Changing from stock to enforced alignment CodSpeed Performance Gauge +12% 279.8 µs 249.9 µs
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> randomized access Changing from stock to enforced alignment CodSpeed Performance Gauge +10% 241.5 µs 219.4 µs
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> StockAlignment (size 136, alignment 8)
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> EnforcedAlignment (size 144, alignment 16)
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> The performance of stock align  increased by 10% and is now equal to enforced align since the alignments are the same.
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> with performance gains up to 21% depending on the benchmark. Those performance changes are not solely due to the alignment fix
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> Using the CodSpeed runner will execute the benchmark code on a virtualized CPU in a controlled CI environment, measuring the CPU instructions and turning them back into a human-readable time measurement.
>
> — [codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory…](https://codspeed.io/blog/rust-1-78-performance-impact-of-the-128-bit-memory-alignment-fix)

> channel = "1.76.0"
>
> — [github.com/art049/rust-align-128/blob/19ef5448fb5168d6868a94dae35d1…](https://github.com/art049/rust-align-128/blob/19ef5448fb5168d6868a94dae35d145df37f5ff5/rust-toolchain.toml)

> If your code makes heavy use of 128-bit integers, you may notice runtime performance increases at a possible cost of additional memory use.
>
> — [blog.rust-lang.org/2024/03/30/i128-layout-update/](https://blog.rust-lang.org/2024/03/30/i128-layout-update/)

</details>
