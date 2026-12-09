# std [u8]::is_ascii and str::is_ascii word-at-a-time and SIMD checks (Rust 1.46, 1.85, 1.95)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Ships with Rust · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> std's is_ascii went from a byte loop to usize-at-a-time (1.46) to SIMD (1.85, fixed in 1.95): about 11x, then 3x, faster; 1.95 undid a 22x AVX-512 regression.

| | |
|---|---|
| **Beats** | <[u8]>::is_ascii before Rust 1.46, which was self.iter().all(\|b\| b.is_ascii()), testing one byte at a time; for the later steps, the std version each change replaced |
| **Claimed result** | Word-at-a-time vs the byte loop, in-tree benchmarks on a 2.9 GHz Core i9 MacBook: long input 16 ns vs 174 ns, medium 2 ns vs 12 ns, short (7 bytes) 4 ns vs 3 ns. Auto-vectorized loop vs word-at-a-time: long 6.78 vs 22.25 per iteration, unaligned long 5.78 vs 26.59, but unaligned_head_medium 7.05 vs 3.69. Explicit SSE2 vs the auto-vectorized loop on a Ryzen 5 7500F: with -C target-cpu=native ~3 GB/s became ~67 GB/s (22x); default SSE2 build, 8 B +81%, 32 B -11%, 64 B -12%, large inputs unchanged. Follow-up on a Ryzen 9 9950X: SSE2 1.5-2x faster and AVX-512 34-48x faster than before the fix. |
| **Workload** | 1.46 and 1.85: libcore's ascii benches, which call is_ascii on the 7-byte "Alice's", the 32-byte "Alice's Adventures in Wonderland", a 6,990-byte list of Lewis Carroll titles, and misaligned slices of those. 1.95: the author's criterion benchmark on pure-ASCII inputs from 4 B to 1 MiB, plus inputs with an early or late non-ASCII byte. |
| **Metric** | time per call; throughput (GB/s) |
| **Hardware** | 1.46: 2.9 GHz Intel Core i9 MacBook (6 cores); 1.85: not stated; 1.95: AMD Ryzen 5 7500F (Zen 4, AVX-512) and AMD Ryzen 9 9950X |
| **OS** | 1.46: macOS; others not stated |
| **Toolchain** | Nightly std with and without each PR (July 2020, December 2024, January 2026); the 1.95 benchmark crate uses the latest stable toolchain from its Nix flake, with and without RUSTFLAGS="-C target-cpu=native" |
| **Measured** | 2026-01 |
| **Platforms** | All targets; the explicit SIMD paths are x86-64 (SSE2), aarch64 (NEON) and loongarch64, with a usize-at-a-time fallback elsewhere |
| **Install** | built into std; usize-at-a-time since 1.46, explicit SSE2 since 1.95 |
| **Links** | [documentation](https://doc.rust-lang.org/std/primitive.slice.html#method.is_ascii) · [benchmark](https://github.com/rust-lang/rust/pull/151259) |

## Verdict

Three std changes each came with measurements. Rust 1.46 switched to a usize-at-a-time scan, about 11x faster than the byte loop on the in-tree long benchmark (174 ns to 16 ns) though slightly slower on a 7-byte string. Rust 1.85 restructured it so LLVM emits pmovmskb, about 3x faster again on long input (22.25 to 6.78 per iteration), but it regressed a misaligned 31-byte slice and, on AVX-512 CPUs built with -C target-cpu=native, fell to about 3 GB/s. Rust 1.95 replaced it with explicit SSE2 code: about 22x faster than 1.85 under target-cpu=native on a Zen 4 CPU, with a public criterion benchmark, and 1.5-2x faster than 1.85 on larger inputs with default flags. The net result for today's std is a large gain over the byte loop on x86-64.

**Why tier A:** The Rust 1.95 fix, which sets today's behavior, comes with a public criterion benchmark repository, the CPU (Ryzen 5 7500F, and a Ryzen 9 9950X for the follow-up) and the RUSTFLAGS used; the earlier 1.46 and 1.85 steps are first-party libtest numbers with less detail, and all three are measured by the people who wrote the change.

## Use it when

- Already the default for <[u8]>::is_ascii and str::is_ascii; no code change needed
- Code built with -C target-cpu=native on AVX-512 machines: upgrade to Rust 1.95 or later, since 1.85 to 1.94 ran about 22x slower there

## Skip it when

- You need the position of the first non-ASCII byte, or UTF-8 validation rather than an ASCII yes/no; is_ascii only answers yes or no

## How it is fast

Every version tests the high bit of many bytes at once. 1.46 reads one aligned usize per step and ANDs it with 0x80 repeated across the word. 1.85 wrote the loop so LLVM vectorizes it into pmovmskb, which collects the high bits of 16 bytes into an integer. Since 1.95 x86-64 uses explicit SSE2: four 16-byte loads ORed together and one movemask per 64-byte chunk, with the usize scan for inputs under 64 bytes. This avoids the AVX-512 code LLVM produced for the 1.85 loop, which pulled out mask bits one at a time with about 31 kshiftrd instructions.

## What it costs

- More target-specific code paths in core, each needing its own tests

## Problems with the evidence

- The in-tree 'long' input contains a non-ASCII en dash at byte 366 of 6,990, so is_ascii returns early there: the 1.46 and 1.85 long timings measure a scan of a few hundred bytes, and their MB/s figures, which count all 6,990 bytes, overstate throughput about 19x (derived from page data)
- 1.46 was slightly slower than the byte loop on the 7-byte input (4 ns vs 3 ns), and 1.85 was slower than 1.46 on a misaligned 31-byte slice (7.05 vs 3.69)
- Rust 1.85 through 1.94 regressed to about 3 GB/s on AVX-512 CPUs when built with -C target-cpu=native; the 1.95 fix is described by its author as a workaround for an LLVM codegen issue
- With default flags on x86-64 the 1.95 change made 32-64 B inputs about 11-12% slower and 4-16 B inputs 11-81% faster than 1.85

## Evidence

<details>
<summary>31 quotes from the sources, checked 2026-12-08</summary>

> Rhyme? And Reason? (1883) – shares some contents with the 1869 collection,
>
> — [github.com/rust-lang/rust/blob/04488afe34512aa4c33566eb16d8c912a3ae…](https://github.com/rust-lang/rust/blob/04488afe34512aa4c33566eb16d8c912a3ae04f9/src/libcore/benches/ascii.rs)

> test ascii::long_readonly::is_ascii_slice_iter_all              ... bench:         174 ns/iter (+/- 79) = 40172 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> test ascii::long_readonly::is_ascii_slice_libcore               ... bench:          16 ns/iter (+/- 5) = 436875 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> test ascii::medium_readonly::is_ascii_slice_iter_all            ... bench:          12 ns/iter (+/- 3) = 2666 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> test ascii::medium_readonly::is_ascii_slice_libcore             ... bench:           2 ns/iter (+/- 0) = 16000 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> test ascii::short_readonly::is_ascii_slice_iter_all             ... bench:           3 ns/iter (+/- 0) = 2333 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> test ascii::short_readonly::is_ascii_slice_libcore              ... bench:           4 ns/iter (+/- 0) = 1750 MB/s
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> (Taken on a x86_64 macbook 2.9 GHz Intel Core i9 with 6 cores)
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> Where is_ascii_slice_iter_all is the old version, and is_ascii_slice_libcore is the new.
>
> — [github.com/rust-lang/rust/pull/74066](https://github.com/rust-lang/rust/pull/74066)

> ascii::is_ascii_slice::long::case00_libcore                             22.25/iter  +/- 1.09
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> ascii::is_ascii_slice::long::case04_while_loop                           6.78/iter  +/- 0.92
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> ascii::is_ascii_slice::unaligned_both_long::case00_libcore              26.59/iter  +/- 0.66
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> ascii::is_ascii_slice::unaligned_both_long::case04_while_loop            5.78/iter  +/- 0.16
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> ascii::is_ascii_slice::unaligned_head_medium::case00_libcore             3.69/iter  +/- 0.54
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> ascii::is_ascii_slice::unaligned_head_medium::case04_while_loop          7.05/iter  +/- 0.32
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> case00_libcore is the current implementation, case04_while_loop is this PR.
>
> — [github.com/rust-lang/rust/pull/130733](https://github.com/rust-lang/rust/pull/130733)

> On affected systems, the current implementation achieves only ~3 GB/s for large inputs, compared to ~60–70 GB/s previously (≈20–24× regression).
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> CPU: AMD Ryzen 5 7500F (Zen 4 with AVX-512)
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> When is_ascii is compiled with AVX-512 enabled, LLVM's auto-vectorization generates ~31 kshiftrd instructions to extract mask bits one-by-one, instead of using the efficient pmovmskb
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> SSE2 (default): Small inputs (4-16 B) 11-81% faster; 32-64 B ~11% slower; large inputs unchanged
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> +81%
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> -12%
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> This change is intended as a temporary workaround for upstream LLVM poor codegen.
>
> — [github.com/rust-lang/rust/pull/151259](https://github.com/rust-lang/rust/pull/151259)

> | Default (SSE2) | ~73 GB/s | ~74 GB/s | No regression |
>
> — [github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a7…](https://github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a75f2e615d1a1bd6e77a07/README.md)

> | `-C target-cpu=native` | ~3 GB/s | ~67 GB/s | **22x** |
>
> — [github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a7…](https://github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a75f2e615d1a1bd6e77a07/README.md)

> RUSTFLAGS='-C target-cpu=native' cargo bench --bench is_ascii -- --save-baseline new_avx512
>
> — [github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a7…](https://github.com/bonega/is-ascii-fix-validation/blob/9b0039e59577a7a5b6a75f2e615d1a1bd6e77a07/bench/bench.sh)

> Improves slice::is_ascii performance for SSE2 target roughly 1.5-2x on larger inputs.
>
> — [github.com/rust-lang/rust/pull/151611](https://github.com/rust-lang/rust/pull/151611)

> AVX-512: 34-48x faster
>
> — [github.com/rust-lang/rust/pull/151611](https://github.com/rust-lang/rust/pull/151611)

> SSE2: 1.5-2x faster
>
> — [github.com/rust-lang/rust/pull/151611](https://github.com/rust-lang/rust/pull/151611)

> Benchmarked on AMD Ryzen 9 9950X (AVX-512 capable).
>
> — [github.com/rust-lang/rust/pull/151611](https://github.com/rust-lang/rust/pull/151611)

> let combined = _mm_or_si128(_mm_or_si128(a1, a2), _mm_or_si128(b1, b2));
>
> — [github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2…](https://github.com/rust-lang/rust/blob/3839a756d1176bb00e7013adf66e7319e3a2e0e4/library/core/src/slice/ascii.rs)

</details>
