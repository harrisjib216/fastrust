# teju (Tejú Jaguá float-to-string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Numbers to and from text](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `LGPL-3.0` · 🟡 stale

> Rust port of Cassio Neri's Tejú Jaguá float printer: 3.2x-3.4x faster than std's float Display and 1.4x faster than ryu, but behind zmij.

| | |
|---|---|
| **Beats** | std's Display for f64 (format!, to_string, write!) |
| **Claimed result** | README: around 1.5–6× faster than ryu and 3–8× faster than std. dtoa-benchmark: 21.4 vs 68.8 ns per value (3.21x) on Threadripper 9975WX and 19.1 vs 63.9 ns (3.35x) on M4 Max; ryu 31.1 and 26.9 ns (1.45x and 1.41x slower than teju), zmij 8.5 and 5.9 ns (2.5x and 3.2x faster than teju) (ryu and zmij ratios derived from page data). |
| **Workload** | Random f64 bit patterns truncated to 1-17 significant digits, equal counts per precision; fastest of several passes per precision group, averaged over the 17 groups; one format_finite call per value. |
| **Metric** | latency |
| **Hardware** | AMD Ryzen Threadripper 9975WX; Apple M4 Max |
| **Toolchain** | Rust 1.97.0, --release, -C target-cpu=native (repo .cargo/config.toml); teju 0.1.1 |
| **Measured** | 2026-07-12 |
| **Last commit** | 2026-01-22 |
| **Platforms** | portable; no_std |
| **Install** | cargo add teju |
| **Links** | [repository](https://github.com/andrepd/teju-jagua-rs) · [documentation](https://docs.rs/teju) · [benchmark](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md) |

## Verdict

The README estimates 3-8x faster than std and 1.5-6x faster than ryu. The independent dtoa-benchmark on Rust 1.97.0 lands at the bottom of that range: 21.4 vs 68.8 ns per f64 against libcore on a Threadripper 9975WX (3.21x) and 19.1 vs 63.9 ns on an M4 Max (3.35x), and 1.41x-1.45x against ryu, just under the claimed floor. zmij is 2.5x-3.2x faster than teju in the same table.

**Why tier A:** Public benchmark with CPUs, Rust 1.97.0 and -C target-cpu=native stated, run by a third party (dtolnay), not teju's author.

## Use it when

- Replacing ryu with a drop-in that has the same Buffer API and is about 1.4x faster
- You need both forced decimal and forced scientific output (format_dec, format_exp)

## Skip it when

- Fastest float printing: zmij is 2.5x-3.2x faster in the same benchmark and is MIT-licensed
- LGPL-3.0 is a problem for your distribution model
- You need std's exact Display output

## How it is fast

Tejú Jaguá (Cassio Neri) computes the shortest round-trip decimal with multiply-and-shift arithmetic against a precomputed table, with no big-integer fallback, and the crate renders the digits two at a time from a lookup table into a stack Buffer instead of through core::fmt::Formatter.

## What it costs

- LGPL-3.0 licence, unlike the MIT/Apache-2.0 alternatives
- Young crate with 0.1 releases and little adoption

## Problems with the evidence

- The README's own ranges come from a chart and a handful of fixed inputs; the text numbers here are from dtoa-benchmark
- All libraries built with -C target-cpu=native
- The latest release, 0.1.1 (2025-06-02), predates a December 2025 fix titled "Fix out-of-bounds read UB", which widened an internal digit buffer from 20 to 40 bytes; the fix is on master only
- std's Display never uses exponent notation, so for extreme values it writes more characters, which inflates its time

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> As a ballpark estimate, this crate should be around 1.5–6× faster than `ryu` and 3–8× faster than `std`/`core`.
>
> — [github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b35123…](https://github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b3512311e35ba6a16/README.md)

> These are microbenchmarks so take them with a grain of salt.
>
> — [github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b35123…](https://github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b3512311e35ba6a16/README.md)

> The following results are measured on a 2025 AMD Ryzen Threadripper 9975WX and 2024 Apple M4 Max, each using Rust 1.97.0:
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://doc.rust-lang.org/std/fmt/trait.Display.html">libcore</a></td><td align="right">68.8</td><td align="right">1.00&times;</td><td align="right">63.9</td><td align="right">1.00&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://github.com/andrepd/teju-jagua-rs">teju</a></td><td align="right">21.4</td><td align="right">3.21&times;</td><td align="right">19.1</td><td align="right">3.35&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://github.com/dtolnay/ryu">ryu</a></td><td align="right">31.1</td><td align="right">2.21&times;</td><td align="right">26.9</td><td align="right">2.38&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> <tr><td><a href="https://github.com/dtolnay/zmij">zmij</a></td><td align="right">8.5</td><td align="right">8.09&times;</td><td align="right">5.9</td><td align="right">10.83&times;</td></tr>
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/README.md)

> teju = "0.1.1"
>
> — [github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc410…](https://github.com/dtolnay/dtoa-benchmark/blob/a1838f938c130c8cf8d0453dc4109164a0c80a87/Cargo.toml)

> let mut digits = [MaybeUninit::<u8>::uninit(); 20];
>
> — [github.com/andrepd/teju-jagua-rs/blob/43b3c9b7f700ffebb2800b835550b…](https://github.com/andrepd/teju-jagua-rs/blob/43b3c9b7f700ffebb2800b835550b72dd3d0d13a/src/teju/fmt.rs)

> let mut digits = [MaybeUninit::<u8>::uninit(); 40];
>
> — [github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b35123…](https://github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b3512311e35ba6a16/src/teju/fmt.rs)

> license = "LGPL-3.0"
>
> — [github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b35123…](https://github.com/andrepd/teju-jagua-rs/blob/b3afaaea1e6f38e494afdf2b3512311e35ba6a16/Cargo.toml)

</details>
