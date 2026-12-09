# zopfli-rs (bindings to Google's C zopfli)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Deflate, zlib and gzip](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust bindings to C` · `MIT/Apache-2.0` · 🔴 abandoned

> 2018 bindings to Google's C zopfli; 1.04x to 2.06x faster than the then-current pure-Rust zopfli 0.3.7 on random bytes, a gap that shrinks with input size and has not been remeasured.

| | |
|---|---|
| **Beats** | The pure-Rust zopfli crate 0.3.7 (2018), gzip output with default options; zopfli is a maximum-compression encoder, so flate2 is not the comparison here |
| **Claimed result** | ns/iter, C zopfli via zopfli-rs vs pure-Rust zopfli 0.3.7, gzip: 1 B 2,439,766 vs 5,026,521; 10 B 3,299,515 vs 5,817,841; 100 B 14,146,432 vs 19,293,553; 1,000 B 209,671,685 vs 290,497,031; 10,000 B 29,229,623 vs 38,902,158; 100,000 B 289,308,248 vs 301,934,186. That is 2.06x, 1.76x, 1.36x, 1.39x, 1.33x and 1.04x faster (derived from page data) |
| **Workload** | Gzip-compressing random bytes (from rand::thread_rng) of 1, 10, 100, 1,000, 10,000 and 100,000 bytes with zopfli's default options (15 iterations) |
| **Metric** | time (ns/iter) |
| **Toolchain** | nightly cargo bench (#![feature(test)]); C built by the cc crate at opt_level(2); versions not stated |
| **Measured** | 2018-03 |
| **Last commit** | 2018-03-17 |
| **Platforms** | Targets with a C compiler and libclang (bindgen at build time) |
| **Install** | cargo add zopfli-rs |
| **Links** | [repository](https://github.com/dfrankland/zopfli-rs) · [documentation](https://docs.rs/zopfli-rs) · [benchmark](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/README.md) |

## Verdict

The README's own word is 'slightly': on random bytes the C zopfli bindings were 2.06x faster than the 2018 pure-Rust zopfli 0.3.7 at 1 byte, but only 1.33x at 10 KB and 1.04x at 100 KB (derived from page data). The input is incompressible random data, the timings are non-monotonic in size, and the Rust zopfli crate has been substantially reworked since (now 0.8.x), so the gap is unmeasured today; the bindings themselves are unmaintained since March 2018.

**Why tier C:** First-party libtest benches in the repository; no CPU, OS or rustc version is given, the C side is built at -O2 with debug info, and the inputs are random bytes.

## Use it when

- You specifically want Google's reference zopfli output byte for byte from Rust and can carry an unmaintained build

## Skip it when

- You just want zopfli from Rust: the maintained pure-Rust zopfli crate needs no C toolchain or libclang
- You need speed rather than the last percent of ratio: zopfli at any speed is orders of magnitude slower than flate2 or libdeflate

## How it is fast

It compiles Google's reference C zopfli (block splitter, squeeze, Katajainen length-limited Huffman codes) with the cc crate and calls it through bindgen-generated bindings, so the work is done by the original C code rather than by the 2018 Rust port of it.

## What it costs

- Needs a C compiler and libclang for bindgen at build time
- Builds the C code with debug info at -O2

## Problems with the evidence

- Random input is incompressible, so zopfli's match finding and block splitting, where real-world time goes, are barely exercised
- Timings are non-monotonic (1,000 B slower than 10,000 B for both), which the README notes but does not explain
- Measured against zopfli 0.3.7; the pure-Rust crate has had many releases since (0.8.x at this check) and the comparison was never rerun

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> In order to give better insights into the performance of the pure Rust library and to give a slightly faster alternative, `zopfli-rs` was made.
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/README.md)

> `zopfli-rs` just slightly inches ahead of `zopfli` when it comes to gzip compression. Both `zopfli-rs` and `zopfli` follow a strange performance curve that seem to be faster for certain sizes of data (in this case ~10KB is the sweet spot).
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/README.md)

> test bench_zopfli_1         ... bench:   5,026,521 ns/iter (+/- 547,023) test bench_zopfli_10        ... bench:   5,817,841 ns/iter (+/- 585,086) test bench_zopfli_100       ... bench:  19,293,553 ns/iter (+/- 2,106,929) test bench_zopfli_1000      ... bench: 290,497,031 ns/iter (+/- 32,570,971) test bench_zopfli_10000     ... bench:  38,902,158 ns/iter (+/- 6,040,615) test bench_zopfli_100000    …
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/README.md)

> test bench_zopfli_rs_1      ... bench:   2,439,766 ns/iter (+/- 644,219) test bench_zopfli_rs_10     ... bench:   3,299,515 ns/iter (+/- 359,117) test bench_zopfli_rs_100    ... bench:  14,146,432 ns/iter (+/- 1,505,380) test bench_zopfli_rs_1000   ... bench: 209,671,685 ns/iter (+/- 9,135,909) test bench_zopfli_rs_10000  ... bench:  29,229,623 ns/iter (+/- 3,060,932) test bench_zopfli_rs_100000 .…
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/README.md)

> zopfli = "0.3.7"
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/Cargo.toml)

> rand::thread_rng()         .gen_iter::<u8>()         .take(len)         .collect()
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/benches/speed.rs)

> static ref DATA_100000: Vec<u8> = get_rand_data(100_000);
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/benches/speed.rs)

> &zopfli_rs::Format::Gzip,
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/benches/speed.rs)

> .opt_level(2)
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/build.rs)

> iterations: 15,
>
> — [github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff0…](https://github.com/dfrankland/zopfli-rs/blob/c5462f74b119f4ff7c9302ec0acff07cee99707c/src/lib.rs)

</details>
