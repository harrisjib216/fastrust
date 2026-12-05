# bytecount (byte and UTF-8 char counting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/MIT` · 🟡 stale

> Counts a byte or UTF-8 chars in a slice; 5x to 8x faster than a naive count on 2016 rustc, but memchr's count beat it on x86_64 in 2026.

| | |
|---|---|
| **Beats** | A naive iter().filter(\|&&c\| c == b'\n').count() newline count on a 2016 nightly rustc; for chars, str::chars().count() |
| **Claimed result** | Core i5-4200M, newline counting: 10,901 vs 67,856 ns on pseudo-random bytes, 716 vs 5,698 ns on all newlines, 712 vs 3,704 ns on no newlines, 12 vs 31 ns on a short string (about 6.2x, 8.0x, 5.2x and 2.6x). Rebar record, 594,933-byte Sherlock haystack: 14.35us for bytecount vs 8.07us for memchr_iter().count() on x86_64 (0.56x), 6.33us vs 13.38us on aarch64 (2.1x) (ratios derived from page data) |
| **Workload** | newlinebench: counting b'\n' in 10,000 newlines, 10,000 non-newline bytes, 100,000 pseudo-random bytes, and a 41-byte string. Rebar: counting 'a' in the 594,933-byte sherlock/huge.txt haystack (memchr/sherlock/common/huge1). |
| **Metric** | time per iteration |
| **Hardware** | Intel Core i5-4200M (2016 run); rebar records: x86_64 and aarch64, CPU models not stated |
| **Toolchain** | 2016 nightly rustc with #[bench] (version not stated); rebar engines built with --release, fat LTO, codegen-units = 1, bytecount pinned to 0.6.4 without runtime-dispatch-simd |
| **Measured** | 2016-09-26 |
| **Last commit** | 2025-06-03 |
| **Platforms** | Any target (SWAR fallback); aarch64 NEON and wasm32 simd128 by default; x86/x86_64 SSE2 and AVX2 only with the runtime-dispatch-simd feature; generic-simd feature needs nightly; no_std unless runtime-dispatch-simd |
| **Install** | cargo add bytecount (add --features runtime-dispatch-simd on x86_64) |
| **Links** | [repository](https://github.com/llogiq/bytecount) · [documentation](https://docs.rs/bytecount) · [benchmark](https://github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacfe78d7d178/README.md) |

## Verdict

The only numbers against the naive loop are from 2016: the hyperscreaming algorithm bytecount adopted was 5x to 8x faster on 10,000-byte and larger inputs, on a rustc of that year. In BurntSushi's independent 2026 x86_64 record, bytecount with default features was slower than memchr's memchr_iter().count(); it won only on aarch64. No published comparison against std's chars().count(), rewritten in Rust 1.60, exists for num_chars.

**Why tier C:** First-party libtest results with the CPU stated but no rustc version or flags. The newer independent record compares bytecount only with memchr, not with the naive default.

## Use it when

- Counting a byte in large buffers on aarch64, where its NEON path ran 2.1x faster than memchr's count in the rebar record
- Counting newlines on x86_64 with runtime-dispatch-simd enabled (not measured in the sources above)

## Skip it when

- x86_64 builds with default features: memchr::memchr_iter(needle, haystack).count() was faster and memchr is usually already a dependency
- Counting chars in a &str: std's chars().count() uses the same word-at-a-time continuation-byte count since Rust 1.60
- Mostly short strings, where the crate's own docs say the naive versions are faster

## How it is fast

The hyperscreaming algorithm compares a usize at a time against a splatted needle, accumulates up to 255 per-byte match counts in each word before reducing, and folds the bytes with a multiply-and-shift, so the expensive horizontal sum happens once per 2 KB instead of once per byte. SSE2, AVX2, NEON and wasm SIMD kernels do the same with vector registers. num_chars counts bytes that are not UTF-8 continuation bytes the same way.

## What it costs

- Unsafe unaligned loads and SIMD intrinsics
- On x86_64 the SIMD paths need the runtime-dispatch-simd feature, which also pulls in std

## Problems with the evidence

- The numbers against the naive loop are from 2016, on an unstated nightly rustc, and measure the SWAR precursor in newlinebench, not the current crate with SIMD kernels
- No current comparison against filter().count() was found; LLVM's auto-vectorization has changed a lot since 2016
- The rebar x86_64 numbers use default features, so bytecount ran its SWAR path, not SSE2 or AVX2
- The aarch64 record is from 2023 with memchr 2.7.1; the x86_64 record is from 2026 with memchr 2.8.3

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-05</summary>

> Benchmark results on my machine (Core i5-4200M):
>
> — [github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacf…](https://github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacfe78d7d178/README.md)

> test test_hyperscreaming_newlines     ... bench:         716 ns/iter (+/- 90) test test_hyperscreaming_nonewlines   ... bench:         712 ns/iter (+/- 239) test test_hyperscreaming_random       ... bench:      10,901 ns/iter (+/- 492) test test_hyperscreaming_somenewlines ... bench:          12 ns/iter (+/- 2)
>
> — [github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacf…](https://github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacfe78d7d178/README.md)

> test test_slow_newlines               ... bench:       5,698 ns/iter (+/- 814) test test_slow_nonewlines             ... bench:       3,704 ns/iter (+/- 797) test test_slow_random                 ... bench:      67,856 ns/iter (+/- 2,345) test test_slow_somenewlines           ... bench:          31 ns/iter (+/- 2)
>
> — [github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacf…](https://github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacfe78d7d178/README.md)

> s.as_bytes().iter().filter(|&&c| c == b'\n').count()
>
> — [github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacf…](https://github.com/llogiq/newlinebench/blob/5224b46c3ce5355a727eca348d9bacfe78d7d178/src/lib.rs)

> This uses the "hyperscreamingcount" algorithm by Joshua Landau to count bytes faster than anything else.
>
> — [github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595…](https://github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595abf8c2/README.md)

> Those are also faster if used on //! predominantly small strings.
>
> — [github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595…](https://github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595abf8c2/src/lib.rs)

> #[cfg(all(feature = "runtime-dispatch-simd", target_arch = "x86_64"))]
>
> — [github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595…](https://github.com/llogiq/bytecount/blob/f06647f90a45ab302d9423dbe85019d595abf8c2/src/lib.rs)

> memchr/sherlock/common/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/bytecount/memchr/oneshot,0.6.4,,594933,208056,4.56s,14.35us,20.00ns,14.38us,1.37us,14.14us,563.71us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/common/huge1,count-bytes,0.1.0 (rev 463d00f318),rust/memchr/memchr/onlycount,2.8.3,,594933,369292,4.61s,8.07us,10.00ns,8.08us,474.00ns,7.98us,285.03us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/x86_64/2026-07-30.csv)

> memchr/sherlock/common/huge1,count-bytes,0.0.1 (rev f4d84cfc42),rust/bytecount/memchr/oneshot,0.6.4,,594933,468249,4.76s,6.33us,0.00ns,6.36us,242.00ns,6.21us,38.38us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/aarch64/2023-12-29.csv)

> memchr/sherlock/common/huge1,count-bytes,0.0.1 (rev f4d84cfc42),rust/memchr/memchr/onlycount,2.7.1,,594933,223313,4.69s,13.38us,0.00ns,13.38us,472.00ns,13.21us,39.88us
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/record/aarch64/2023-12-29.csv)

> shared::run(b, || Ok(memchr::memchr_iter(needle, haystack).count()))
>
> — [github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b04…](https://github.com/BurntSushi/memchr/blob/bd6068c30e9074a90c285e47912fa0b047d07597/benchmarks/engines/rust-memchr/main.rs)

> To count the number of characters, we can just count the number of bytes in //! the string which are not continuation bytes, which can be done many bytes at //! a time fairly easily.
>
> — [github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e8…](https://github.com/rust-lang/rust/blob/30119d71a057502ea1764176bd2c104679e80f2f/library/core/src/str/count.rs)

</details>
